# 较旧的 GPU（实验性）

> 译自 [docs/OLDER_GPUS.md](../docs/OLDER_GPUS.md)｜基线 commit `233fe3b3`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

这一页给带比 RTX 20 系列更旧的 NVIDIA 卡、较旧 AMD 卡，或想调优的 Turing 卡的人。
常规安装请用适配你硬件的应用安装器或 [Terminal](INSTALL.md#terminal)。Pascal 与 Volta 用
CUDA 12 引擎包。下面的 `--cuda`、`--gpus`、`START-HERE.bat` 与 `UPDATE.bat` 例子是
[源码设置](SOURCE_INSTALL.md)选项，不是 Terminal launch 的 flag。

Strata 支持的卡是 NVIDIA RTX 20 / 30 / 40 / 50 与 [AMD_HIP.md](AMD_HIP.md) 里的 AMD 卡。下面的卡经由
社区成员编写并测量的选择性开启、实验性路径运行。维护者拥有其中一张卡，一块 Tesla
P100，并在它上面测试。其余每条路径都经过编译检查与单元测试，现成引擎及其输出
不变。数字都是报告者自己的、各在一台机器上，除非文中说明是维护者测的。

> **本页内容：** [支持矩阵](#支持矩阵) · [CUDA 12 引擎](#nvidiacuda-12-引擎) ·
> [Tesla P100](#tesla-p100-sm_60) · [GP100 Q8_0 内核](#pascal-gp100q8_0-decode-内核选择性开启) ·
> [Tesla P40](#tesla-p40-sm_61测到了什么改了什么) · [Turing 开关](#quadro-rtx-8000-与其他-turing-卡) ·
> [AMD](#amd构建-gfx906-与-gfx1012) · [History](#history--older-measurements)

## 支持矩阵

### NVIDIA

| 卡 | 计算能力 | 怎么跑 | 它上面有什么不同 |
| --- | --- | --- | --- |
| Quadro M6000、GTX 900 系列（Maxwell） | 5.2 | 带 CUDA 12.x 的源码构建 | 选择性开启，一位报告者，[见下](#maxwell-sm_52)。没有原生半精度算术。不在现成的 CUDA 12 引擎里 |
| Tesla P100 | 6.0 | CUDA 12 引擎 | `__dp4a` 被模拟（逐位精确）；BF16 投影走 fp32；七个调度开关默认开启（[见下](#tesla-p100-sm_60)）；选择性开启的 `STRATA_Q8_SM60=1`（[见下](#pascal-gp100q8_0-decode-内核选择性开启)） |
| Tesla P40 / P4、GTX 10 系列 | 6.1 | CUDA 12 引擎 | BF16 投影走 fp32（那里 cuBLAS 没有 BF16 GEMM）；稠密权重由宽内核反量化；专家模式 8 与它自己的交错 matvec 表；选择性开启的 `STRATA_DENSE_F32=1`（[见下](#tesla-p40-sm_61测到了什么改了什么)） |
| Tesla V100、Titan V | 7.0 | CUDA 12 引擎 | BF16 投影在 FP16 张量核心上；提示词注意力在 `mma.m8n8k4` 上；一个更精简的注意力内核。见 [NVIDIA_V100.md](NVIDIA_V100.md) |
| RTX 20（Turing） | 7.5 | **受支持**，现成引擎 | 每块可见 NVIDIA 卡都是 RTX 20 时 `STRATA_BF16_TC=1` 默认开（`STRATA_BF16_TC=0` 或 `STRATA_SM75_PERF=0` 恢复 cuBLAS BF16 路径） |

一张卡需要足够的显存才有用。与所有卡一样，建议 12 GB 或更多。2 GB 的 GT 1030 也是计算能力 6.1，
但装不下模型的任何部分。

### AMD

| 卡 | 架构 | 怎么跑 |
| --- | --- | --- |
| RX 6800 / 6900 系列 | gfx1030 | 设置（`--backend hip`），未验证。#540 注意力内核在那里是默认（`STRATA_ATTN_PRE75=0` 跑标准内核）。见 [AMD_HIP.md](AMD_HIP.md#rdna2-gfx1030) |
| RX 6700 XT | gfx1031 | 设置（`--backend hip`），未验证；它的报告者在一张卡上日常使用 |
| RX 6600 / 6600 XT / 6650 XT | gfx1032 | 现成的 RX 6000 引擎（自 0.2.16），未验证：构建过、没在真实 RX 6600 上测过。一块 RX 6650 XT 8 GB 在自建引擎上跑过模型（#1375）。见 [AMD_HIP.md](AMD_HIP.md#rdna2-gfx1030) |
| RX 5500 XT（RDNA1） | gfx1012 | 手工构建：`-DCMAKE_HIP_ARCHITECTURES=gfx1012`（HIP 5.7 或 7） |
| RX 5700 XT（RDNA1） | gfx1010 | 手工构建：ROCm 7.14 的 `gfx101X-dgpu` wheels 上 `-DCMAKE_HIP_ARCHITECTURES=gfx1010`；在也带 AMD 核显的电脑上需要 `ROCR_VISIBLE_DEVICES=0` |
| RX 5700、6 GB RX 5600（RDNA1） | gfx1010 | 同上；6 GB 的卡剩下约 50 个专家槽位 |
| Radeon PRO V520 / Pro 5600M（RDNA1） | gfx1011 | 手工构建：`-DCMAKE_HIP_ARCHITECTURES=gfx1011`；构建零错误，未在硬件上测过 |
| Instinct MI50 / MI60、Radeon VII | gfx906（wave64） | 手工构建：`-DSTRATA_HIP_GFX906=ON` |

### Maxwell (sm_52)

一位报告者在两块 Quadro M6000 24 GB（Ubuntu，驱动 580）上用 Qwen3.8-Flash-Next IQ1 跑了
Strata v0.1.44.1，看到约每秒 22 个 token。还没人在这些卡上核对过回答文本，而且 Maxwell 没有原生半精度算术，
所以把它当作测试。现成的 CUDA 12 引擎不含 sm_52 代码；用 CUDA 12.x toolkit 从源码构建（CUDA 13
不能为 Maxwell 编译）：

```
cmake -S engine -B build -G Ninja -DSTRATA_EXPERIMENTAL_SM60=ON -DCMAKE_CUDA_ARCHITECTURES=52
cmake --build build -j
```

CMake 对 sm_52 打印一条警告并继续。发布构建仍需要 sm_75 或更新，且不带 `STRATA_EXPERIMENTAL_SM60=ON`
时构建照常停止。`setup.py` 不会为 Maxwell 卡安装引擎，因为没有现成引擎携带
它的代码。在只有 Maxwell 卡的电脑上，它把该卡列为不支持、把这个配方打印为警告并停止。如果你
尝试了这个构建，请贴一段简短聊天与一个代码回答。

## NVIDIA：CUDA 12 引擎

CUDA 13 抛弃了 Pascal 与 Volta，不能为它们编译。因此设置保留第二个引擎，用 CUDA 12.9 与
`-DSTRATA_EXPERIMENTAL_SM60=ON` 构建，放在自己的文件夹（`engine-cuda12\`，在 `engine\` 旁边）。每个模型运行一个引擎，所以
选择按模型做出，由该模型运行的最旧的卡决定：

- 模型用的每张卡都是 RTX 20 或更新：现成的 CUDA 13 引擎。
- 有卡是 Pascal 或 Volta：CUDA 12 引擎。设置会说明（`CUDA 12: sm_70 is older than CUDA 13 supports ...`）。

发布构建经签名源（`strata update`）交付引擎组件。对源码检出，`--build` 用
CUDA 12.x toolkit 编译（[源码安装](SOURCE_INSTALL.md)）。

### 选择性开启

旧卡只在你选择它时才被使用。带新卡的电脑仍推荐新的那张。

| 你 | 设置 |
| --- | --- |
| 只有 Pascal / Volta NVIDIA 卡（且没有它能用的 AMD 卡） | 用它们，配 CUDA 12 引擎 |
| 指名这张卡：`START-HERE.bat --setup --gpu 1`，或与一张新卡一起 `--gpus 0,1` | 用它；模型得到 CUDA 12 引擎 |
| `--cuda 12`（或 `STRATA_CUDA=12`） | 任何卡上，这个模型都用 CUDA 12 引擎 |
| `--cuda 13` | 即使有旧卡也用 CUDA 13 引擎（警告：它没有那张卡的代码） |
| `STRATA_EXPERIMENTAL_SM60=1` | 旧卡被列为可用 |

这个选择保存在模型的配置里（`"cuda": 12`）。启动与 `UPDATE.bat` 保留它，其他模型保留自己的引擎。
重新设置模型会重新选择（加 `--cuda 12` 保留强制选择）。启动时（`--gpus`）给模型加入 Pascal 或 Volta 卡
会把那个模型挪到 CUDA 12 引擎。

`--cuda 12` 也是用低于 580 的 NVIDIA 驱动运行 Strata 的办法。CUDA 12 引擎能运行的最旧驱动是
它包的 `min_driver`（目前是 575.51 或更新，如 Docker 的 `cuda12` 镜像，[DOCKER.md](DOCKER.md)）。设置从
已安装的包或签名更新源读取它，并在"驱动太旧"的停止处说明；`strata update` 强制同一个数字。NVIDIA 自己的
表允许 CUDA 12 程序在更旧的驱动上启动（Linux 上 525、Windows 上 527），但这些包用 CUDA 12.9 构建、
没在这种驱动上测过，所以 Strata 不承诺那个范围。

### 混牌

与 RTX 30 / 40 卡共享一块 V100 的模型都在 CUDA 12 引擎上运行（sm_60 到 sm_89 的代码，加 PTX）。CUDA 12 引擎里的 RTX
50 卡（sm_120）是警告而不是停止：用 12.8 构建的引擎在那里于长提示词上崩溃过（#220、
#224）。让 RTX 50 卡待在自己的模型上（`--gpu N`），那里它跑 CUDA 13 引擎。

你自己用 CUDA 12.8 为 RTX 50 / RTX PRO Blackwell 卡（计算能力 12.0）构建的引擎，现在启动时提示词路径的批量 PLE 后处理是**关的**，
并说明一次（`STRATA_PLE_BATCH=1` 照样打开它们；CMake 在配置时照常警告）。这是唯一一个
默认随 toolkit 不同的地方：同样的源码用 CUDA 13.0 或更新构建（发布的 cuda13 引擎）保持它们开启，提示词快约 23%，且没有
其他卡或 toolkit 的变化。RTX 50 卡请用 CUDA 13.0 或更新。

### 自己构建

```sh
# Linux (Windows: the same with the toolkit's nvcc.exe)
cmake -S engine -B build-cuda12 -DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_TESTS=OFF -DSTRATA_EXPERIMENTAL_SM60=ON \
      -DCMAKE_CUDA_ARCHITECTURES="61;70" -DCMAKE_CUDA_COMPILER=/usr/local/cuda-12.9/bin/nvcc
cmake --build build-cuda12 --target strata -j
```

设置编译时做同样的事：它找最新的 CUDA 12.x toolkit。`STRATA_NVCC=<path to nvcc>` 挑一个。在
glibc 2.43 上用 12.8（[TROUBLESHOOTING.md](TROUBLESHOOTING.md)）。在 GCC 12.3 配 nvcc（openEuler 24.03、CUDA 12.8）上，一份报告
需要给宿主 flag 加 `-D_BITS_OPT_RANDOM_H`（#1074，此处未复现）。

### 这个 flag 改变什么

`-DSTRATA_EXPERIMENTAL_SM60=ON` 把运行时下限降到计算能力 6.0，并且只把旧卡的代码路径编进
那个构建：Volta 提示词注意力、#540 注意力内核（sm_75 以下使用）与 Pascal BF16 路径。
现成的 CUDA 13 引擎没有其中任何一样，所以它的内核与输出不变。

BF16 投影的 FP16 路径在每个构建里。它默认在 sm_75 以下运行，自 v0.2.37 起在每块可见 NVIDIA 卡
都是 RTX 20 的电脑上也运行（sm_75；混合世代配置除外）。设 `STRATA_BF16_TC=0`（或 `STRATA_SM75_PERF=0`
关掉整个 Turing 预设）回到 cuBLAS 的 BF16 内核，或设 `STRATA_BF16_TC=1` 在混合卡配置里启用它。
它与 cuBLAS 的 BF16 内核不逐位相同，因为 FP16 张量核心的求和舍入不同。

### 按卡的开关

| 变量 | 卡 | 默认 | 作用 |
| --- | --- | --- | --- |
| `STRATA_SM60_PERF=0` | P100 | 7 个开启的一套 | 关掉下面的七个调度开关。 |
| `STRATA_Q8_SM60=1` | GP100 | 关 | Q8_0 稠密投影与头用 GP100 内核。 |
| `STRATA_IQ_STAGE_TABLES=1` | Pascal | 关 | IQ3_XXS / IQ3_S 表放进共享内存（逐位相同的输出）。 |
| `STRATA_DEQUANT_WIDE=0` | sm_61 | 开 | 回到旧的反量化。 |
| `STRATA_SM61_TABLE=0` | sm_61 | 开 | 回到 CUDA 专家布局与 `native_mmvq`。 |
| `STRATA_DENSE_F32=1` | Pascal | 关 | 大稠密 GEMM 用 `cublasSgemm`。 |
| `STRATA_BF16_TC=0\|1` | sm_7x | sm_75 以下开，全 RTX 20 电脑上也开（`STRATA_SM75_PERF=0` 关掉 RTX 20 预设） | BF16 投影在 FP16 张量核心上（`=0` 恢复 cuBLAS BF16）。 |
| `STRATA_PROMPT_ATTN_OLD=1` | Volta | 关 | 提示词用 decode 内核而不是 Volta 内核。 |
| `STRATA_ATTN_PRE75=0` | sm_70、gfx103x | 开 | 关掉 #540 注意力内核。`=1` 为另一块 wave32 AMD 卡打开它。 |

[NVIDIA_V100.md](NVIDIA_V100.md) 有 V100 的构建、它的开关与校验测试。

## Tesla P100 (sm_60)

在 Tesla P100 上，引擎打开七个只改变工作调度方式的开关，回答保持逐位相同：
`STRATA_ADAPT_NOWAIT=1`、`STRATA_ADAPT_LAG=2`、`STRATA_SIDE_MIXER=2`、`STRATA_FUSE_WAIT=2`、`STRATA_B6_MMVQ_ROWS=1`、
`STRATA_FUSE_DECODE=1` 与 `STRATA_GR_UP75=1`。`STRATA_SM60_PERF=0` 关掉整套，你自己设置的开关（
任何值）会保留。当每张可见卡都是计算能力 6.0 时使用这套。完整列表与每开关的结果
在 [DETAILS.md](../docs/DETAILS.md#rtx-30-series-sm_86-and-tesla-p100-sm_60-bitwise-decode-switches-on-by-default)。

## Pascal GP100：Q8_0 decode 内核（选择性开启）

GP100（P100、PH402）是唯一没有 `__dp4a` 的 Pascal 芯片。它的稠密投影以约 730 中的 40-80 GB/s
读取权重，decode 的 K-量化与 i-量化块一次一个 int。六个选择性开启的改动，全部只在 PH402 上测过：

- **`STRATA_Q8_SM60=1`** 把每个 Q8_0 稠密矩阵与头打包进 `STRATA_Q8_PACKED` 的平面，并在
  `engine/src/kernels/cuda/q8_sm60.cuh` 上运行：一行一个 warp、16 字节的权重加载、激活每工作组合
  拷入共享内存一次、点积在 `STRATA_DP4A` 上、没有每行的屏障。它拒绝的形状保留常规内核。它不是逐位精确的内核。
  打包拷贝在显存里花掉与自身等大的量（Flash-Next：各程稠密投影共 2.9 GiB、头 0.6 GiB）。
- GSQ-RCO 包没有 Q8_0 稠密矩阵，所以这个内核需要一份稠密投影与头为 Q8_0 的拷贝：
  `python terminal/tools/q8_dense_gguf.py <model>-00001-of-00002.gguf <新文件夹>` 写一份（+3.5 GiB；专家保留它们的偏移，
  所以原生包被复用）。把 `--native` 与 `--ple-gguf` 指向新文件夹。
- **`STRATA_IQ_STAGE_TABLES=1`** 在分组专家内核里把 IQ3_XXS 与 IQ3_S 码本放进共享内存。逐位
  相同的输出。Tesla P100 上的交错 A/B 没有显示端到端变化，所以默认关闭。在 RTX 3090 Ti 上强制开启，
  同样的层多花 3-13% 时间。
- **`STRATA_DOWN_WS=1`**（仅计算能力 6.0，带 `STRATA_EXPERIMENTAL_SM60` 的 CUDA 构建）：验证窗口的 IQ4_NL / Q2_0
  专家 down 行（n_ff 640）走 `native_down_ws_kernel`。它以 16 字节加载把一个块的行放进共享内存，然后
  在其上跑专家模式 0 的行点积，所以输出逐位是模式 0 的（以及与之相等的模式 8 的）。作者的数字
  在一颗 PH402 芯片上、Swift 1.5 IQ3_S、单 token 窗口：IQ4_NL 72.6 us（模式 8，cc 6.0 默认）与 54.5 us（模式 0）变为
  42.3 us；Q2_0 53.5 / 65.4 us 变为 38.6 us。它在任一种专家模式下都替换 down 步。这里没有在
  单卡上做过端到端测量。
- **`STRATA_PATTN_SM60=1`**（int8 K/V 的提示词读取，带 `STRATA_EXPERIMENTAL_SM60` 的 CUDA 构建，计算能力 6.x）：sm_70 以下
  提示词经 decode 内核读每个 QSA 层的注意力，每次调用 32 个 query，带每 query 817 KB 的部分结果与
  一个合并内核。这个开关跑一个分数内核与一个在折叠时合并的值内核
  （`engine/src/kernels/cuda/qsa_pattn.cu`），用同样的暂存、以同样的顺序做同样的算术，所以输出与
  decode 内核逐位匹配。如果某次启动失败或形状放不下，常规循环运行。作者在一颗 GP100 芯片上测得 26K 上下文、
  1,536-query 块的注意力每 QSA 层 43.3 -> 30.8 ms，四颗芯片上 8K-150K token 提示词少 2-3% 时间；
  我们这里没有测过，也没人测过计算能力 6.1。`qsa_pattn_parity`（随
  这个构建的测试构建）在随机数据上核对字节。
- **`STRATA_SELECT_LONG=1`**（decode，任何 CUDA 构建；它的两半在计算能力 6.x 上默认开启）：超过
  `STRATA_SELECT_LONG_AT` 单元（默认 65,536）后，decode 窗口的 QSA select 对每 query 跑多个 CTA 上的 top-k（六个内核）
  与不用 warp shuffle 的 decode 块打分器，代替每 query 一个 CTA。它们返回相同的 id 与相同的分数比特
  （`qsa_select_long_parity` 在随机数据上核对这一点）。每个多花每次调用几个内核，只有长上下文
  才付得回，所以校验器为它保留第二套窗口图：预期显存里多些图的空间，阈值以下
  没有任何变化。`STRATA_TOPK_MULTI=0` 与 `STRATA_SCORES_DX=0` 关掉其中一半。作者测得：四颗 GP100 芯片、
  每名专家常驻、`--pipeline-windows 3`，115K 上下文 decode 400 token 51.0 -> 52.5 tok/s (+2.9%)，64K 以下
  无变化；我们没有测过。HIP 构建没有这样的内核，忽略这个开关并给出警告。

这些改动没有在计算能力 6.1 上测过，它有 `__dp4a`。GP100 卡的两条实用提示：默认
应用时钟是 759 MHz，而层拆分让每颗芯片在一个窗口的大部分时间闲置，所以锁定时钟
（管理员身份 `nvidia-smi -i <dies> -ac 715,1050`）。而且钉在相同逻辑 CPU 上的第二个引擎会让这一个的
decode 减半；两个引擎放在不同的逻辑 CPU 上。

`terminal/tools/q8_sm60_check.cu` 在这些形状（1-8 列）上对照 CPU 参考核对内核。

### Pascal GP100：4-bit gate/up 专家槽位（选择性开启，`STRATA_EXPERT_NIBBLE=1`）

在一颗 GP100 芯片上，验证窗口的 gate/up 专家内核等的是每个块的串行链（权重、每四个权重两次码本
查找、模拟的 dp4a、归约），而不是内存带宽。IQ2_S、IQ3_XXS 与 IQ3_S 的网格里
只有 3 或 8 个量级，所以每个权重至多是 16 个有符号值之一：`STRATA_EXPERT_NIBBLE=1`
把那些层的 gate/up 专家在显存里存为每 32 个权重 16 字节的 4-bit 编码（一次 16 字节加载），
每块的整数缩放与 fp16 `d` 照旧保留，并用 1-4 条整数指令解码四个权重。
down 行保持 GGUF 块。宿主拷贝、包及其工具不变：转换在 GPU 上进行，
同时槽位被填充。只有带 `STRATA_EXPERIMENTAL_SM60` 的 CUDA 构建有这个内核。

- **回答意在逐位等于默认的。**4-bit 内核按生产顺序跑生产整数链与浮点尾
  （`native_gu_multi_kernel` 的 sub-16 行），SwiGLU、q8_1 步与 down 投影是
  该布局自己的（GP100 上是模式 8）。每次启动，每一项都用生产加载器解码、编码、
  从写出的编码解码并比较，且 GGUF 块从每个槽位重建、与
  blob 逐字节比较；任何差异拒绝启动并点名该层。提示词路径的 MMQ 收集从槽位重建的 GGUF
  块（它今天做的拷贝，改为读 4-bit 编码）：相同的字节。此改动之前
  存在的内核在 sm_60 构建里带与不带它 SASS 相同（`iq_kernels.cu` 中比较了 446 个内核）。
  `iq_nibble_parity --synthetic-only` 不需要模型文件，就在每种格式对的随机专家上核对编解码器、
  重建的块与专家步；`iq_nibble_parity <model shard>` 在模型的层上做同样的事，对照模式 8 与
  CUDA 布局（`STRATA_SM60_TABLE=0`）的 GGUF blob。两者都需要 GP100。
- **它要求运行其层的卡上每名专家都在显存里**：一份给每对排名的 profile、放得下
  更大槽位空间（每层 512 名专家：IQ3_S +175 MiB、IQ3_XXS +250 MiB、IQ2_S +350 MiB），以及带自己缓冲区的提示词
  路径、不借缓存槽位（单 GPU 上 `--no-prefill-borrow`；层拆分的各程在卡有富余时保留
  自己的，#340）。`STRATA_EXPERT_NIBBLE_SKIP=<layers>` 让某些层留在它们的 GGUF 槽位；
  `STRATA_EXPERT_NIBBLE_FMTS=22,18,21` 挑选格式。
- **它不与服务不了的东西一起启动。**设了开关、构建不带 `STRATA_EXPERIMENTAL_SM60`、卡不是
  计算能力 6.0、`--peer-device`、`--expert-cache-device1..3`、`--kv-grow`、`--vram-elastic`、无 `--expert-profile`、
  `--expert-cache 0`、`STRATA_MMQ_DIRECT`、`STRATA_PREFILL_MMQ=0`、`STRATA_PF_FUSED=1`、`STRATA_FS_SLOTS`、`STRATA_EXPERT_V2=1` 或
  `STRATA_EXP_MODE` 不是 0 或 8 时，引擎用一条警告说明并用常规 GGUF 槽位启动。只有后来
  才知道的事（某层有专家不在显存里、借了缓存槽位、提示词块与不带开关的运行
  读的不同）仍会带着原因拒绝启动。自适应层随这个开关关闭。`STRATA_EXPERT_NIBBLE_RECHECK=1`（调试）
  在每个请求后重新哈希每个 4-bit 槽位。
- **选择性开启的 `STRATA_NIB_GU_PROTO=1`**（配 `STRATA_EXPERT_NIBBLE=1`）：4-bit gate/up 跑 `nibx_gu_kernel`
  （`nib_gu_proto.cuh`），相同的行点积，组的激活由 16 字节
  加载每两个行块暂存一次。作者在一颗 GP100 芯片上测得，单 token 时一层的 gate/up 为 54-57 us 而不是 67-72 us（x1.24-1.27），
  两到四个 token 时 x1.22-1.39。
- 作者在一块 PH402 SKU 200（两块板、四颗 48 SM 与 32 GB 的 GP100 芯片、时钟锁定 715 /
  1050 MHz）、Windows 11、CUDA 12.9、引擎 0.1.45.3、Swift 1.5 IQ3_S（abliterated）包、层拆分 12,24,36、
  `--trim-stage-weights`、MTP 配 `--spec-min-p 0.85`、`--pipeline-windows 2`、1M 上下文、每名专家常驻下测了这个开关：48 层中 47 层
  被转换（四颗芯片显存 +12.7 GiB、启动 +3.1 s）。八条提示词（8K、26K 与 88K-token 上下文）的 decode，
  按 token 加权：47.3 -> 51.9 tok/s (+9.7%；每条提示词 +9.5..+10.9%)。提示词读取慢 2.3..3.0%（收集器重建
  GGUF 块）。15 个请求的回答（含一次 260K-token 读取）与不带开关的引擎匹配。我们
  没有在这份代码上测过。

## Tesla P40 (sm_61)：测到了什么、改了什么

三件事在计算能力 6.1 上默认不同 way，第四件是选择性开启的。每件给出的比特与它
替换的相同。

| 改动 | 它替换什么 | 开关 |
| --- | --- | --- |
| Q4_K / Q5_K / Q6_K / IQ4_XS 的宽反量化（一线程 8 个值、16 位加载、16 字节存储） | 一线程 32 个值、字节加载 | 开；`STRATA_DEQUANT_WIDE=0` |
| 显存中专家的专家模式 8（decode 与验证窗口） | CUDA 布局 | 开；`STRATA_SM61_TABLE=0`（或 `STRATA_EXP_MODE=0`） |
| 带 P40 表的交错小批 matvec（`kIlRows_61`） | `native_mmvq` | 开；`STRATA_SM61_TABLE=0`（或 `STRATA_MMVQ_IL=0`） |
| 大稠密 GEMM 在 FP16 操作数的 FP32 拷贝上用 `cublasSgemm` | cuBLAS 的 FP16 操作数内核（多数块大小下 4.3 而不是 7.6 TFLOPS） | **选择性开启**，`STRATA_DENSE_F32=1` |

GEMM 路线是选择性开启的，因为它的相等性是 cuBLAS 构建的属性、不是代码的属性。它只用 cuBLAS
12.4.5.8 测过。设置之前，用你的 toolkit 的库运行 `gemm_f32_parity`（带 `-DSTRATA_BUILD_TESTS=ON` 的构建；
退出 0 = 每个尺寸逐位相同）。

`STRATA_GR_FAST=1` 在 P40 上低于 5 个 token 时更慢，`STRATA_PREFILL_CPU_SHARE=auto` 与 `STRATA_ADAPT_OVERLAP=1` 在那里
没有带来任何东西。

在这种卡上测量时要知道两件事：

- **温度。**P40 没有自己的风扇。89 C 时驱动报告 `SW Thermal Slowdown: Active`、时钟从
  1,531 降到约 1,300 MHz（`nvidia-smi -q -d PERFORMANCE`）。A/B 的每个臂都在相同温度开始，否则后面的臂输。
- **在没有 AVX-512 的 CPU 上，贪婪回答逐次运行不相同**，即使带 `--prompt-cache 0 --adapt-swaps 0
  --pcie-frac 0`。加上 `STRATA_IQ_MT_MIN=1`（以及 `STRATA_PREFILL_CPU_SHARE=0`、`STRATA_ROUTE_TAIL_SKIP=0`）才能逐字节比较两个构建的
  回答。

剖析开关：`STRATA_PREFILL_TIMING=1`、`STRATA_DECODE_TIMING=1`、`STRATA_VERIFY_PROFILE=1`。

## Quadro RTX 8000 与其他 Turing 卡

Turing（sm_75）有 FP16 张量核心，但没有原生 BF16 或 TF32 张量核心。三个现成的、选择性开启的开关值得
在你自己的负载上比较：

- `STRATA_BF16_TC=1` 把 BF16 投影操作数转为 FP16，用 FP16 张量核心配 FP32 累加。自 v0.2.37 起，
  每块可见 NVIDIA 卡都是 RTX 20 时它默认开（混合世代配置里仍为关）；`STRATA_BF16_TC=0` 或
  `STRATA_SM75_PERF=0` 恢复 cuBLAS BF16 路径。超出 FP16 范围的值钳制到 +-65504，不同顺序的求和可能
  舍入不同。
- `STRATA_SELECT_SIMT=1` 在 sm_80 之前的 CUDA 路径上用 tiled FP32 QSA 块打分器而不是 warp 打分器。`=0` 保留
  warp 打分器。它不启用 TF32，求和顺序也不同。
- `STRATA_Q8_V70=1` 把 2-4 列的稠密 Q8_0 GEMV（投机解码的验证窗口）的块循环展开来跑，
  如在 V100 上那样（[NVIDIA_V100.md](NVIDIA_V100.md)）。与默认内核逐位相同。不与 `STRATA_TSUM=1` 同用。

在启动引擎之前或在模型配置的 `env` 对象里设置这些变量，然后重启。把这些字段合并进
已有配置；这不是一份完整的运行配置：

```json
{
  "env": {
    "STRATA_BF16_TC": "1",
    "STRATA_SELECT_SIMT": "1"
  }
}
```

`STRATA_BF16_TC=1` 在一块 Quadro RTX 8000 上把提示词吞吐量提高了 20-34%，并在 9 对成对请求中的 3 对改变了回答，所以
只在可接受不同舍入时才用它。它没有改善 decode。数字在 history 一节。这些开关是
现成代码（[gemm.cu](../engine/src/prefill/gemm.cu)、[qsa_select.cu](../engine/src/kernels/cuda/qsa_select.cu)），不是新内核。

## AMD：构建 gfx906 与 gfx1012

设置不构建这些。手工构建并带一份配置运行 `terminal/serve/server.py`，与任何其他卡一样。

- **gfx906**（MI50 / MI60 / Radeon VII，wave64）：一个单独的选择性开启构建，`-DSTRATA_HIP_GFX906=ON
  -DCMAKE_HIP_ARCHITECTURES=gfx906`（不是 `STRATA_ENABLE_HIP`）。当前的 ROCm 不再发布 gfx906 库；报告者用了
  社区 ROCm 7.14 镜像。配方、内核与测量：
  [AMD_HIP.md](AMD_HIP.md#gfx906-instinct-mi50--mi60-radeon-vii-wave64-built-from-source)。
- **gfx1012**（RX 5500 XT）：wave32 后端，`-DSTRATA_ENABLE_HIP=ON -DCMAKE_HIP_ARCHITECTURES=gfx1012`。HIP 5.7（Ubuntu 的
  包）可用：较旧的 hipBLAS 经 rocBLAS 使用，legacy HIP 名与缺失的 `__syncwarp` 有版本门控，
  RDNA1 缺失的有符号 dot4 用 llama.cpp 的 SDWA 序列（`-DSTRATA_GFX1012_PORTABLE_DOT=ON`：可移植的那个）。

## 欢迎报告

这些路径保持实验性，直到更多人跑过它们。在 issue 里附上卡、驱动或 ROCm 版本、模型与
引擎日志（`strata-<model>.log`）的报告有帮助。[COMMUNITY_BENCHMARKS.md](../docs/COMMUNITY_BENCHMARKS.md) 有格式。

## History / older measurements

有日期的数字。每行是一台机器与一个引擎版本，如所标注。它们不是对你卡的承诺。

**按卡的社区报告**

| 卡 | Measured on | 结果 |
| --- | --- | --- |
| 2x Tesla P100 | IQ3_S，引擎 0.1.39（[报告](../docs/bench-results/2026-10-06-community-2x-p100/README.md)，#1157） | 提示词 526-532 tok/s；128K 提示词 token 上 decode 28-32 tok/s；122K 处 3 次大海捞针检查 3 中 |
| PH402（4 颗 GP100 芯片） | IQ3_XXS，引擎 0.1.40.2 | `STRATA_Q8_SM60=1` 配 Q8_0 稠密分片时 decode 28.3 -> 38.9 tok/s |
| Tesla P40 | IQ3_S，引擎 0.1.30 (#395) | 提示词 217-374 tok/s；decode 30-33 tok/s |
| Tesla P40 | IQ3_S，引擎 0.1.43.1 带 sm_61 改动 | 565 token 时提示词 255 tok/s（原为 205）；decode 37-38 tok/s（原为 34-35）；`STRATA_DENSE_F32=1` 时 7K token 464-474 tok/s（原为 360-432） |
| V100-PCIE-32GB | UD-IQ4_XS (#600) | 提示词 1,123-1,251 tok/s |
| V100 32GB | IQ2_XS (#540) | 提示词 +22% |
| RTX 2080 Ti | Q2_0 (#655) | `STRATA_BF16_TC=1` 时提示词 +15-18% |
| RX 6900 XT | IQ3_S（[报告](../docs/bench-results/2026-10-04-rdna2-pre75-attention/README.md)） | 提示词单独 +4-6%，带 #835 +7-12% |
| RX 5500 XT、8 GB | IQ3_S，8K 提示词 (#442) | decode 15.3 tok/s |
| RX 5700 XT、8 GB | Coder IQ1_M，32K 上下文 | 4K / 16K / 30K 上提示词 115 / 144 / 149 tok/s、decode 18.0 / 20.3 / 23.3 tok/s；6 次大海捞针检查 6 中；12,288 名专家中 607 在显存 |
| 2x MI50 | Coder IQ1_M，128K 上下文 (#677) | 4K / 32K / 128K 上 decode 50.1 / 47.8 / 45.7 tok/s；提示词约 520 tok/s |

**Tesla P100 默认开关套。**Measured on：Tesla P100 16 GB，IQ3_XXS，默认 flag，引擎 0.1.45.3，
8 对全新引擎交替：decode 36.56 -> 41.76 tok/s (+14.2%，8 对 8 中都快)，专家缓存槽位数相同。恒等门槛
（10 条提示词与 4K / 20K 提示词 dump）在套装开启时相同。

**GP100 Q8_0 内核。**Measured on：PH402 SKU 200（两块板、四颗 GP100 芯片、各 48 SM 与 32 GB HBM2）、应用时钟
锁定 1050 MHz、Windows 11、驱动 581.80（TCC）、CUDA 12.9、引擎 0.1.40.2、Flash-Next IQ3_XXS、32K、`--layer-split
12,24,36 --prefill 2048`、贪婪、256 token、2-3 次交替启动的中位数、decode tok/s。

| | 约 10.7K-token 文档 | 同样的，已缓存 | 短推理 | 代码 | 平均 |
| --- | ---: | ---: | ---: | ---: | ---: |
| GSQ-RCO 分片，精确内核 | 28.8 | 29.4 | 28.4 | 26.8 | 28.3 |
| Q8_0 稠密分片，`STRATA_Q8_PACKED=1` | 27.5 | 31.0 | 34.4 | 31.8 | 31.1 |
| Q8_0 稠密分片，`STRATA_Q8_SM60=1` | 37.5 | 38.4 | 41.2 | 38.5 | 38.9 |

每验证窗口的 GPU 时间：稠密投影 19.2 -> 11.2 ms、头 4.25 -> 2.1 ms。提示词读取不变（10.7K 时 437-438 tok/s）。
把时钟锁在 1050 MHz 让一个用例在 10.7K 上下文从 25.0 变为 29.1 tok/s。

**Tesla P40 sm_61 内核。**Measured on：一台 20-vCPU VM（Xeon E5-2695 v4、98 GB 内存）里的一块 Tesla P40 24 GB、CUDA 12.4（cuBLAS
12.4.5.8）、IQ3_S 配 MTP（`--spec 4`）、int8 KV、`--max-context 262144`、引擎 0.1.43.1（[报告](../docs/bench-results/2026-10-12-p40-sm61-kernels/README.md)）。

| 改动 | P40 上的结果 |
| --- | --- |
| 宽反量化 | Q6_K 10240 x 2560：7.2 -> 0.33 ms（10 -> 227 GB/s）；Q4_K 5.2x、Q5_K 3.8x、IQ4_XS 3.6x |
| 专家模式 8 | 2 token 的 18 专家调用：IQ3_S 390 -> 255 us、IQ3_XXS 345 -> 252、IQ2_S 290 -> 238、IQ4_XS 328 -> 261 |
| 交错 matvec 表 | IQ4_XS 2560 x 10240 在 2 列时 112 -> 65 us；Q6_K 12288 x 2560 在 4 列时 189 -> 127 us |
| `STRATA_DENSE_F32=1` | 从 512 token 起每个尺寸 8.4-9.8 TFLOPS；7,041 token 的 qkv 85 -> 45 ms |

经服务器，3 个请求的中位数，每个构建两轮交替，卡在 65 C。默认：565-token 提示词 203 / 205
-> 256 / 255 tok/s，decode 35.0 / 34.2 -> 38.2 / 37.2 tok/s。`STRATA_DENSE_F32=1` 时：7,047-token 提示词
430 / 364 -> 474 / 473 tok/s。7K-token 提示词中，36% 是稠密投影的 GEMM、28% 是专家、13% 是超连接读取、12% 是
注意力。

**Quadro RTX 8000 (sm_75)。**Measured on：一块 48 GiB Quadro RTX 8000、260 W 限制、Xeon W-2295、CUDA 12.4、GCC 13、2026-10-07、
基于 v0.1.40.3 带其他本地改动的源码构建；IQ3_S 配 MTP（`--spec 4`）、`--max-context 262144`、INT8 KV 配
`--kv-resident 32768`、`--pcie-frac 0.20`、`--expert-cache 19000`、`--prefill auto`、提示词缓存与自适应换页关闭。每个尺寸三条
带种子的合成提示词、128 个输出 token、引擎报告速率的中位数。

| 开关 | 537 token：提示词 / decode tok/s | 4,057 token | 32,057 token |
| --- | --- | --- | --- |
| BF16_TC=0、SELECT_SIMT=0 | 493 / 86.8 | 1,055 / 79.9 | 1,135 / 70.6 |
| BF16_TC=1、SELECT_SIMT=0 | 661 / 83.7 | 1,262 / 75.4 | 1,416 / 68.4 |
| BF16_TC=1、SELECT_SIMT=1 | 679 / 87.1 | 1,290 / 78.2 | 1,501 / 71.6 |

`SELECT_SIMT` 在仅 BF16_TC 之上给 32K 提示词速率加了约 6%。`--prefill auto:16384` 在 32K 多赚约 0.6%、
多 3 GiB 提示词缓存贷款，`STRATA_PREFILL_CPU_SHARE=auto` 没有收益，所以两者都不推荐。每个臂里五项基本算术与
JSON 检查都通过；那是冒烟检查，不是质量研究。