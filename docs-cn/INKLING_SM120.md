# RTX 50 卡（sm_120）上的 Inkling 2：开关集与卡表

> 译自 [docs/INKLING_SM120.md](../docs/INKLING_SM120.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

CUDA 引擎为 RTX 50 家族与 RTX PRO Blackwell 卡（compute capability 12.0）设了一个快速模式。
**在有两行实测表项的卡上它是默认的：RTX 5090 与 RTX 5060 Ti 16 GB。**其他所有卡（8 GB 的
5060 Ti、5080、5070 Ti、5070、5060、5050、RTX PRO，以及每一张非 RTX 50 卡）在它自己那行被
实测之前跑旧路径。代码在 `engine/src/inkling2/cuda`（`ink_sm120_cfg.cuh`、`ink_rtx5090_*`、
`ink_rtx5060ti_opt.cuh`、`ink_5060ti_fp8.cuh`、`ink_moe_fp4_sm120.cu`）；
开关与每卡表在 `engine/include/strata/core/ink_sm120_table.hpp`（无 CUDA 依赖，单元测试
`ink_sm120_table_test`）。

## 每张卡的默认值

| 卡（按名字、SM 数、显存匹配） | 默认 | 该行的快速集 |
|---|---|---|
| RTX 5090 (32 GB) | 快速模式 | FP8 trunk（cublasLt，注意力与控制器权重的一份单独 FP8 副本，+641 MiB；副本放不下时不启动）、四个单遍层的 MX8 到 SF4 转码的 NVFP4 tensor-core MoE、FP16 累加的 prefill 注意力、融合稠密路径、深验证树、多用户草稿、长上下文下 tensor-core 拆分 K 的解码注意力（`TC_ATTN`，128K 解码 84 到 238 tok/s；`STRATA_INK_SM120_TC_ATTN=0` 把它拿掉） |
| RTX 5060 Ti 16 GB | 快速模式 | COMPACT（全部 3,072 个 SQ-20 专家进显存：层 20-23 的 MX8 到 SF4 转码、FP8 KV 缓存、单一 slab；注意力权重与 LM 头 Q8_ROW，嵌入在映射的主机内存里）、TC 小 M MoE、层打包、层主序 prefill、C1 核心图、提示词查找草稿、多用户草稿、L2 预取。没有 FP8 trunk。 |
| RTX 5060 Ti 8 GB、5080、5070 Ti、5070、5060、5050、RTX PRO、任何其他卡 | 旧路径 | 无（占位行，尚无实测） |

默认值生效时打印一行（`RTX 50 fast mode is the default on GPU 0 (...): STRATA_INK_SM120=0
turns it off ...`）。默认是一个常量，表头的 `kSm120FastDefault`，且只有有实测行的卡
才得到它。

**回退。**5060 Ti 的 COMPACT 默认在卡装不下时于转换任何东西之前就拒绝（卡上有桌面或另一个
程序、Windows WDDM 预留、同名但更小的卡、专家格式不是 SF4/MX8 的模型）：一行
`COMPACT refused: ...`，整个设备跑旧路径，与 `STRATA_INK_SM120=0` 时完全一样。5090 的 FP8
缓存用同样方式检查自己的空间，没有时就跑 BF16 / Q8_ROW GEMM。

**专家全在卡上的 COMPACT_HYBRID。**专家不全是 SF4 / MX8（SQ-15）的包会被 COMPACT 拒绝，但
`STRATA_INK_SM120_COMPACT_HYBRID=1` 仍构建紧凑 trunk，且 16 GB 卡上全部 3,072 个 SQ-15 专家
于是都装得下。单槽、FP8 K/V（`--kv fp8`）、`--kv-offload auto` 且无草稿器时，K/V 定大小随后
使用为该布局实测的预留（max_batch 256 时 519 MiB，`strata/core/ink_kv_reserve.hpp`）而不是
随附的那个，于是 K/V 大部分留在卡上；日志写
`compact sizing (compact trunk, all experts resident)`。RTX 5080、Windows、SQ-15、32K：
16K 提示词解码 56.7 -> 85.5 tok/s。

## 开关（环境变量，每卡读一次）

| 变量 | 作用 |
|---|---|
| `STRATA_INK_SM120=0` | 永远走旧路径（这也会关掉默认值）。旧名字 `STRATA_INK_RTX5090=0` 与 `STRATA_INK_RTX5060TI=0` 相同效果。 |
| `STRATA_INK_SM120=1` | 在有表行的卡上开快速模式，包括它不是默认的卡。 |
| `STRATA_INK_SM120_EXACT=1` | 给出与旧路径相同 token 的形式：只保留不改变回答的部分（5090：没有，精确形式不得改变草稿策略；5060 Ti 16 GB：仅 L2 预取）。与 `STRATA_INK_SM120=1` 同用或单独用。 |
| 不设 | 上表的默认值。 |
| `STRATA_INK_SM120_<PART>=0\|1` | 单个部件的开或关：`PF_ATTN FP8_TRUNK MOE_OPT DENSE_OPT DSPARK_OPT C64_SPEC COMPACT COMPACT_XCODE COMPACT_KV FP8_INPLACE TC_SMALLM PLD PACK PREFILL CORE_GRAPH L2PF TC_ATTN`。`=0` 把该部件从默认集里拿掉；显式 `=1` 在任何 cc 12.0 卡上打开它。 |
| `FP8_TRUNK`、`FP8_INPLACE` | `FP8_TRUNK` 在每张卡上是同一个实现：5090 的 cublasLt FP8，带注意力与循环控制器权重的一份单独 FP8 副本（+641 MiB）；卡上没有副本的空间时不启动，BF16 / Q8_ROW GEMM 运行。5060 Ti 交接时的原地转换（不留副本）在 2026-11-26 的 FASTQ 上失败（工具调用 26 中 6，对关闭时 23、`FP8_TRUNK=0` 时 24），只能经 `STRATA_INK_SM120_FP8_INPLACE=1` 到达；它不在任何快速集里。 |
| `COMPACT`、`COMPACT_XCODE`、`COMPACT_KV` | `COMPACT`（16 GB 卡上全部 3,072 个 SQ-20 专家进显存）是 5060 Ti 16 GB 默认值的核心。2026-11-26 的 FASTQ：开着原地 FP8 trunk 时它失败（工具调用 26 中 6 对 23），注意力用 Q8_ROW（默认集）时它在每个套件上都在旧路径之上或持平。它捆绑了有损步骤，其中两个可以单独点名：`COMPACT_XCODE=0` 把层 20-23 的 MX8 专家保持为 MX8（SQ-20 于是装不下、加载器回退），`COMPACT_KV=0` 把 KV 缓存保持为 FP16 而不是 FP8 E4M3。只要 `COMPACT=1` 且未点名，两者都开。无法拆出的部分：注意力权重与 LM 头变成 Q8_ROW，嵌入是映射的主机内存。 |
| `TC_ATTN` | 长上下文下 8 次全局访问的 tensor-core 拆分 K 解码注意力（仅快速：FP16 tensor core、FP16 概率；改变舍入，从不进精确集；在 5090 默认集里，其他行还没有）。每 KV 头一个块、键切片与至多 16 个验证行的组，每个 K/V tile 为组只读一次。内核测试对旧内核：相对 L2 4-8e-4（FP8 KV）/ 2.9e-4（FP16 KV），RTX 5070 上 128K、M = 5..16 行时每访问快 7-12 倍。A/B 旋钮：`STRATA_INK_TC_ATTN_NBUF=1\|2`、`STRATA_INK_TC_ATTN_DEPTH=1\|2\|3`。自 0.2.26 起，65536 位置或更多的 FP8 K/V 的单 token 解码步在集合不带 TC_ATTN 的卡上也默认经它运行（非 COMPACT、单槽、sm_80 或更新、未加载草稿器）：128K 到 255K 解码 +7 到 +9% 且 token 相同；`STRATA_INK_TC_ATTN_DEFAULT=0` 把该规则拿掉，K8V8 / K8V4 保持选择性开启（`STRATA_INK_TC_ATTN_KV8=1`）。K8V8 / K8V4 K/V、SWA 访问与 prefill 块回退到旧内核。 |
| `STRATA_INK_SM120_ROW=<id>` | 在没有实测行的卡上使用行 `<id>`（`5090`、`5060ti-16`、...），风险自负。 |
| `STRATA_INK_SM120_MOE_FORCE=<sf4>[,<mx8>]` | 为 A/B 运行强制一个 MoE 内核变体（`base bk128 direct tr128 tr128s tr128bk`）。 |
| `STRATA_INK_ELASTIC_1M=1` | 64K 到 1M token 的三层弹性 K/V 缓存（显存、主机 RAM、SSD）。一个独立功能：它不是快速模式的一部分。 |

旧名字仍作为别名有效（两者都设时新名字优先）：`STRATA_INK_RTX5090`、`STRATA_INK_RTX5090_EXACT`、
`STRATA_INK_RTX5060TI`、`STRATA_INK_RTX5060TI_EXACT`、
`STRATA_INK_5060TI_<PART>` 与数字形式的 `STRATA_INK_5060TI_{PCIE_SHARE,CHUNK,BEAM,MAX_NODES,PLD_MAX_M,SPEC_COST,SPEC_PLAIN,C64_DRAFT_K,C64_TAIL_MODE,MACRO_BF16}`
（新形式 `STRATA_INK_SM120_<同名>`）。

## 哪张卡得到什么

卡按设备名、SM 数与显存匹配，绝不只按 "cc 12.0"。行：5090 与 5060 Ti 16 GB 是**实测**的；
5080、5070 Ti、5070、5060 Ti 8 GB、5060、5050 与 RTX PRO 6000 / 5000 / 4500 / 4000 / 2000
是**占位**（它们的数字来自之后的租用）。

- 开关设在非 cc 12.0 的卡上（RTX 3090、4090、DGX Spark GB10）：stderr 一行，跑默认路径。
- 没有实测行的 cc 12.0 卡：stderr 一行，跑默认路径（除非 `STRATA_INK_SM120_ROW` 或显式的
  部件开关另有说法）。

每行持有：快速模式与精确形式中运行的部件；FP8 trunk 如何持有（32 GB 卡上 BF16 trunk 旁边的
一份缓存、16 GB 卡上原地转换）；
`ink_backend.h` 里那一个钩子背后是哪个多用户草稿实现；每批区间的 MoE 瓦片大小与内核变体；
C1 prefill 块；
工作区预留；多大显存的卡尝试"紧凑"（全部 3,072 个 SQ-20 专家进显存）；草稿的数字。
装不下的专家留在 CPU/RAM 路径
（混合引擎），如前；表只决定装得下多少个。

## 显存定大小

`ink_cuda_backend.cu` 顶部的 `plan_vram_reserve()` 与 `plan_prefill_chunk()` 是在放置专家之前
为 K/V、ShortConv 状态与工作区划出内存的唯一地点，也是随后选定 prefill 块的地方。
所有开关都关时它们返回随附的数字。