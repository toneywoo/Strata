# Inkling-2-Mini：K/V 缓存类型（`--kv`）

> 译自 [docs/INKLING_KV.md](../docs/INKLING_KV.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

Inkling-2-Mini 的对话记忆（K/V 缓存）以 FP16、FP8（一半字节）或按要求 int8 / 4-bit 存储。
`--kv auto`（默认）按后端决定；一条规则（`engine/include/strata/core/ink_kv_rule.hpp`，
在 `engine/tests/core/ink_kv_rule_test.cpp` 中有单元测试）被每个后端调用，且每个后端打印
一行带选择与原因的启动信息。

| 后端 | `--kv auto`（0.2.24） | 原因 |
|---|---|---|
| CUDA (NVIDIA) | **FP8**，任何卡与槽数 | 对 FP16 的 KL 0.005、top-1 95 到 98%、needle 结果与质量套件相同；一半字节（16 GB 卡能在显存里多留缓存：A4000 上 32K 解码 x2.5，5070 / 5060 Ti 上 64 槽 +24 到 +27%）；在没有原生 FP8 的卡上（RTX A6000）最多慢 1 到 3% |
| HIP (AMD) | FP16；36 GiB 及以下的卡从 16 槽起 FP8（0.2.23 的规则，未变） | FP8 在 Radeon AI PRO R9700 上更慢：解码 4K 时 -7%、32K 时 -17%，prefill 32K 时 -8% |
| Metal (Mac) | FP16（选择性开启的 M5 Max 快速集保留它选的 FP8） | M5 Max 上 FP8 把 K/V 减半，但在 4K 到 16K 上解码损失 10 到 12% |
| SYCL (Intel) | 见 `phaseA-tests/rel0224/ink-kv/RESULTS.md` 的 A750 行 | |

| `--kv` | 存什么 | 在哪里存在 |
|---|---|---|
| `auto` | 按上表 | 全部 |
| `fp8` | E4M3，每位置每头一个 scale，FP16 的一半字节 | CUDA、HIP、SYCL、Metal (#6983) |
| `fp16` | 无损缓存 | 全部 |
| `k8v8` | int8 K 与 int8 V，每 64 一个 scale；FP8 的字节数 | CUDA、CPU（HIP、SYCL 与 Metal 拒绝它；启动器把它变成 `fp8`） |
| `k8v4` | int8 K 与 4-bit V | CUDA、CPU；仅选择性开启：它的 KL 是 FP8 的十倍 |

显式的 `--kv` 总是优先。`k8v8` 与 `k8v4` 永远不会被 `auto` 选中。

## 启动行

```
[kv] cuda: K/V cache fp8 (auto: default)
[kv] cuda: K/V cache fp16 (--kv given)
[kv] hip: K/V cache fp16 (auto: AMD default: FP16 (FP8 from 16 slots on a card of 36 GiB or less; --kv fp8 asks for it))
[kv] hip: K/V cache fp8 (auto: --parallel 32 >= 16)
[kv] metal: K/V cache fp16 (auto: Mac default)
```

启动器在你不要求时不写 `--kv`（`strata launch --kv fp16` 或 `--kv fp8`），所以由引擎的规则
决定。内存计划（`strata_control/inkling_fit.py`、`auto_fp8_kv`）以同样方式定缓存大小：CUDA 上
FP8（8 次全局访问上每 token 16 KiB），Metal 与 SYCL 上 FP16（32 KiB），HIP 上 0.2.23 的规则。

## 显存紧张卡上的长上下文（0.2.24、#6770）

一块 NVIDIA 卡上一个请求槽时，8 个全局层的 K/V（以及草稿器的上下文）是整个上下文的一段地址
范围，其后的显存随上下文增长而映射：什么都不拷贝。以前，一次增长步骤会新配一个更大的缓冲、
拷贝并释放旧的，于是卡额外需要一个旧缓冲，长请求在距计划上下文差 1.2 到 1.8 GB 处停下
（"VRAM exhausted growing elastic global KV cache"，503）。现在：

- 增长用每一个空闲字节达到计划的上下文（留 256 MiB 空闲）；日志写
  `Elastic global KV grown (virtual memory, no copy)`；
- 草稿器取走它的内存后，启动时把上下文设为卡真正装得下的量（`max_ctx A -> B`），从不超过你
  用 `--max-context` 要求的量，所以默认启动不会计划超过装得下的量（过于保守的计划会被抬到
  装得下的量）；
- `--kv-prealloc`（或 `STRATA_INK_KV_PREALLOC=1`）在启动时映射卡装得下的整个上下文（至多
  `--max-context`）：请求运行期间什么都不增长，映射失败时启动带消息拒绝；
- 如果卡后来空间变少（另一个程序占了显存）且 `--kv-offload` 是 `auto`，上下文的其余部分去
  主机 RAM；带 `--kv-offload off` 时那一个请求以一条说明剩余多少、该怎么办消息结束，引擎
  保持运行；
- 多槽、层拆分和没有虚拟内存的卡保持先前的增长方式；`STRATA_INK_KV_VMM=0` 在任何卡上
  把它收回。

## 弹性专家池（0.2.25）

在有虚拟内存的 NVIDIA 卡、单个槽上，专家住在一个虚拟地址范围里（`d_sec4`，或混合引擎的槽池），
按包自己的顺序打包，3x-loop 的核心层在前，1x 层在后。全局 K/V 不预留它的全尺寸，卡不够时也
不去主机 RAM：它经自己的虚拟内存增长，当卡少于 K/V 所需（留 256 MiB 空闲）时，最冷专家的
整块 2 MiB 片段让给 K/V。离开的专家先被拷到锁页主机 arena，然后在拷入之后由卡自己计算
（精确车道：与它在卡上时相同的位），在解码图内部 staged；带 `STRATA_INK_EXACT=0` 时由 CPU
计算它，回答可能在舍入上不同。对话结束时 K/V 回到起始大小，专家回来。
对 0.2.24 行为（K/V 在主机 RAM）的实测，解码 token/秒、草稿器关、SQ-10、FP8 K/V：
RTX 4060 Ti 16 GB 200K 深 8.3 -> 27.0；RTX 5070 12 GB 128K 深 8.1 -> 42.7、262K 深
4.1 -> 27.8；短上下文不变。混合负载（包装不下）128K 时 4.5 -> 20.5，但它们的提示词处理与
旧放置不是逐位相同（不同放置之间从来不是：批量的冷专家路径取决于哪些专家是冷的）。
128K 上对全常驻运行的教师强制 KL：旧放置 0.0032，弹性放置 0.0032（两者之间 0.0002）。

一个活的守卫（`STRATA_INK_VRAM_GUARD=0` 关掉它）盯着卡的空闲内存（Windows 上还经适配器计数器
盯其他程序的内存）：当另一个程序取走内存时池把专家交还 OS（shed），交还时专家回来。
`STRATA_INK_ELASTIC_EXPERTS=0` 回到一次分配和旧的 K/V 放置；
`STRATA_INK_ELASTIC_MIN_EXP_MIB`（默认 1536）是留在卡上的专家下限；
`STRATA_INK_VRAM_LOW_MIB` / `_HIGH_MIB`（192 / 512）是守卫的水位线。
RTX 50 16 GB COMPACT、多槽、层拆分、AMD 与 Intel 保持它们先前的行为（覆盖了什么见各备注）。

## 默认上下文是 128K（0.2.25）

不点名上下文的启动在任何机器上都得到 128K（131072 token），8 GB 卡包括在内：128K 的 K/V
装不下卡时它去主机 RAM（FP8 时 128K 为 2.15 GB，FP16 为 4.3 GB），如同在 12 GB 卡上一样。
任何类型的机器都没有更小的默认；你在应用里（模型的上下文选择）或 TUI 里改上下文
（`strata launch --context 64k`、Context 步骤），你点名或存在预设里的上下文永远不会被改。

默认只在负载在 128K 下真会失败时才降档：一个槽的 K/V 无处可去（卡里没有、RAM 里也没有），
例如 8 GB 卡配 6 GB RAM。那一行会说明（`Context set to 32K because 128K cannot be loaded in
this machine's memory ...`）。128K 能加载但模型的一部分从 SSD 流式的地方（16 GB Mac）它保持
128K，那一行说明什么慢、哪个尺寸装得下。点名的或保存的上下文只在引擎根本启动不了它时才被拒，
并给出装得下的数字；能加载、只是慢的，带着同样诚实的一行被接受。0.2.24 里跑得起来的一切
都不会被拒。

128K 对 32K 的代价：在 Arc A750 8 GB（SQ-10）上 K/V 占卡上 4,256 MiB（32K 时 1,184 MiB），
3,072 个专家中 70 个留在卡上（32K 时 1,180），解码低 5%、提示词读取低 32%；在 RTX 5070
12 GB 上 K/V 是主机 RAM 的 2,112 MiB（32K 时 528 MiB），卡上专家相同。每个槽为整个上下文
预留 K/V，所以"适配你的卡"给出的槽数在 128K 时更低（24 GB 卡：32K 给 2 的地方 128K 给 1）。

## 冷专家车道（0.2.25）

在装不下每个专家的卡上，不在卡上的专家要么在它们所在的 CPU 上计算，要么拷进卡里由它的内核
计算（精确车道：与全常驻运行相同的位）。启动时为每条车道跑一小段解码步并保留更快的那条；
`STRATA_INK_EXACT=1` 或 `0` 强制某条车道。探测有噪声，旧规则除非拷入车道快 10% 就保留 CPU
车道：在 RTX 5070 12 GB 上测得 9.1 对 8.7 ms/token，它保留了更慢的那条（解码 65-68 tok/s、
4K 文档上 34，对拷入车道的 73 和 56）。现在探测跑三次、交替车道、各取中位数，除非 CPU 车道
明显（10%）更快就保留精确车道；平局给精确车道。`STRATA_INK_LANE_PROBE_OLD=1` 把旧规则找回来。

0.2.26 在一台租来的 RTX 3070 8 GB（SQ-20、容器 CPU 配额为 32 个可见 CPU 上的 15.36 个 CPU）
显示 0.2.25 规则在边缘之后改了三件事：CPU 车道读 67 到 72 ms，对拷入车道的 79 ms（比值
0.87 到 0.91，对着 0.9 的线），八次启动有一次越过它、解码 11.7 tok/s 而不是 16，且 CPU 车道的
16 个自旋工作线程超出容器配额。 (1) CPU 车道的工作池保持在容器 CPU 配额之下（给主线程留一个
CPU；没有配额的 PC 什么都不变；`STRATA_INK_THREADS` 仍然优先）：同一张卡读 57 到 63 ms、
解码 18.3 tok/s 而不是 16。 (2) 规则比较每条车道三轮的最好值（有噪声的启动只会让读数更慢），
并给有噪声的车道多三轮。 (3) CPU 车道的用时低于拷入车道的 0.95 时就保留它（此前是 0.9）：
安静的 RTX 5070 读 1.03 到 1.10、保留拷入车道，3070 读 0.87 到 0.89、保留 CPU 车道，各自有
6 到 10% 的余量。引擎日志现在带一行含所有轮次的信息。

## 设置

`STRATA_HIP_KV_FP8_SMALL=1`（0.2.23）仍然给 13 GiB 及以下的离散 AMD 卡 FP8 缓存；
见 [SETTINGS.md](SETTINGS.md)。

测量在 `phaseA-tests/rel0224/ink-kv/RESULTS.md`：4K、32K 与 128K 文档上对 FP16 缓存的教师强制
KL、32K 与 128K 的 needle、SQ-20 v2 上的 FASTQ 子集，以及每卡速度。