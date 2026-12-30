# Strix Halo（Ryzen AI Max，gfx1151）

> 译自 [docs/STRIX_HALO.md](../docs/STRIX_HALO.md)｜基线 commit `60ae5d10`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

这一页给带 Ryzen AI Max "Strix Halo" 电脑的人（Radeon 8060S / 8050S，RDNA 3.5，`gfx1151`，
CPU 与 GPU 共享一个 LPDDR5X 池子）。Strata 在那上面经由与 [AMD_HIP.md](AMD_HIP.md) 中 Radeon 卡
相同的 HIP 后端运行。**状态：实验性。**

> **本页内容：** [快速开始](#快速开始) · [引擎有什么不一样](#引擎有什么不一样) ·
> [1. 工具链](#1-工具链无需-root) · [2. 引擎](#2-引擎) · [3. 调优表](#3-提示词表以及运行) ·
> [4. 默认值](#4-gfx1151-上默认开启什么) · [5. 选择性开启](#5-默认不开什么它会改变比特) ·
> [5b. 桌面与内存](#5b-桌面内存以及-strix-halo-旁边的独显linux) · [6. 实测](#6-实测) ·
> [History](#history--older-measurements)

## 快速开始

使用[当前发布版](https://github.com/Niko1221/Strata/releases/latest)。打包安装不需要你为 ROCm 做构建。

| 系统 | 安装什么 | 引擎变体 |
| --- | --- | --- |
| Linux | `Strata-0.2.46-linux-x86_64.AppImage`（首次启动时下载引擎），或 `strata launch` | `linux-x86_64-hip-halo` |
| Windows | `Strata-0.2.46-windows-x64-setup.exe`（首次启动时下载引擎），或 `strata launch` | `windows-x86_64-hip-rdna3` |

打包的引擎带有 gfx1151 匹配的 hipBLASLt 调优表并自行选中它。设置能识别 `gfx1151` 与
PCI ID `1002:1586`；其他集成 Radeon 芯片有各自独立的支持限制。统一内存只计一次。设置不会
更改 BIOS 或内核设置。下面的手工 Linux 工具链用于复现与构建，不是应用的先决条件。不支持 WSL：AMD 引擎在那上面会挂起。

Windows 上，[STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md) 有 0.2.7 配 Qwen IQ3_S 实测的速度、内存的用法
以及陷阱。

## 引擎有什么不一样

- **统一内存。** GPU 的"显存"是同一块 RAM 的 GTT 池。`device_free_bytes()`（`--expert-cache auto`
  与内存计划使用的数字）对 Linux 上任何集成 GPU（包括 DGX Spark）计算 Linux 能交回的量
  （`MemAvailable` 减去留给系统的 6 GiB；`STRATA_UMA_HEADROOM_GIB`
  改动这个 6）。
- **gfx11 矩阵核心。**提示词注意力、块打分器、提示词 GEMM 与提示词专家为
  gfx1100 / 1101 / 1102 / 1103 / 1150 / 1151 / 1152 提供 WMMA 内核。这个列表之外的 gfx11 部件（gfx1153, ...）
  走可移植路径。
- **hipBLASLt 表。**`terminal/tools/hip/gfx1151-hipblaslt-100401.txt` 对应 ROCm 7.14.1 的 hipBLASLt（`100401`），
  包括 `--prefill 16384` 下的提示词
  形状。设置自带的 gfx1151 ROCm（7.14.0a20260608 wheels，hipBLASLt 1.4.0）使用
  `terminal/tools/hip/gfx1151-hipblaslt-100400.txt`，针对那个库校准。
- **专家缓存与 RAM 预算共享 RAM。**对有 RAM 预算的模型（UD-IQ4_XS、UD-Q4_K_XL），设置为
  `--expert-cache` 写一个数字（RAM 减去 24 GB 再减去预算），而不是 `auto`，因为 `auto` 按启动时
  OS 能交回的全部内存计数，可能拿走 OS 需要的空间。这个数字在配置的 `args` 里。手动运行的引擎也应该传一个。
- **Windows。**引擎不向 GPU 驱动注册专家 arena。arena 留在 RAM 里、由
  工作集锁定持有，专家缓存得到它的常规槽位。`STRATA_ARENA_PIN_GIB=N`（或 `0`）或 `STRATA_UMA_REGISTER=1`
  会注册它。Linux 默认注册整个 arena。

## 1. 工具链（无需 root）

来自 AMD TheRock 构建、面向 gfx1151 的 ROCm 7.14.1，解压到你自己的文件夹：

```sh
mkdir -p ~/rocm && cd ~/rocm
curl -LO https://repo.amd.com/rocm/tarball-multi-arch/therock-dist-linux-gfx1151-7.14.1.tar.gz   # 1.7 GB
sha256sum therock-dist-linux-gfx1151-7.14.1.tar.gz   # c40e8f2bd6630a7d11557c762b99c6fa8afb04c9bd0e51ed1675ee1ca24afb00
mkdir install && tar -xzf therock-dist-linux-gfx1151-7.14.1.tar.gz -C install
export SDK=$HOME/rocm/install
export ROCM_PATH=$SDK HIP_PATH=$SDK HIP_PLATFORM=amd
export PATH=$SDK/bin:$SDK/lib/llvm/bin:$PATH
export LD_LIBRARY_PATH=$SDK/lib:$SDK/lib/rocm_sysdeps/lib:$SDK/lib/llvm/lib:${LD_LIBRARY_PATH:-}
```

你还需要 CMake 3.24+、Ninja、git 与带 libstdc++ 头文件的 C++ 宿主工具链
（`sudo apt install build-essential cmake ninja-build git`）。如果系统没有编译器，
在 `CMAKE_HIP_FLAGS` 里用 `--gcc-toolchain=<dir>/usr` 把 ROCm 的 clang 指向用户态 gcc。

GPU 一侧需要内核的 amdgpu 驱动与 `/dev/kfd` 访问权限（你的用户在 `render` 与 `video` 组里）。
要让 GPU 用上一台 128 GB 机器的大部分，维护者的机器以
`ttm.pages_limit=29360128 ttm.page_pool_size=29360128`（112 GiB 的 GTT；
默认约为内存的一半）与 `amd_iommu=off` 启动。两者都是宿主设置，引擎运行不需要它们，只需要有空间。

## 2. 引擎

引擎构建不需要 llama.cpp 检出。

```sh
git clone https://github.com/Niko1221/Strata.git && cd Strata
cmake -S engine -B build-halo -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF \
  -DCMAKE_HIP_ARCHITECTURES=gfx1151 \
  -DCMAKE_HIP_COMPILER=$SDK/lib/llvm/bin/clang++ -DCMAKE_HIP_COMPILER_ROCM_ROOT=$SDK \
  "-DCMAKE_PREFIX_PATH=$SDK;$SDK/lib/rocm_sysdeps;$SDK/lib/llvm" \
  "-DCMAKE_HIP_FLAGS=--rocm-path=$SDK --rocm-device-lib-path=$SDK/lib/llvm/amdgcn/bitcode"
cmake --build build-halo --target strata -j 8        # about 25 minutes the first time
```

构建会警告 `gfx1151` 是"unvalidated"（未经充分验证）。引擎构建时不带 llama.cpp 的 MMQ 内核：
提示词专家在 Strata 自己的内核覆盖到某层的地方用它，其余地方走 FP16 路径。测试方法：
`cmake --build build-halo -j 8` 构建测试，`ctest --test-dir build-halo` 运行它们。
`hip_prefill_hcd_exact_parity` 与
`hip_prefill_hipblaslt_gemm` 需要那张表（下一节），没有时会跳过。

## 3. 提示词表，以及运行

打包的引擎自己找到它的表。手工构建的引擎要手动把表递给它，因为没有它时提示词的稠密矩阵
乘积用普通 hipBLAS、更慢：

```sh
export STRATA_HIPBLASLT_TUNING=$PWD/tools/hip/gfx1151-hipblaslt-100401.txt
```

引擎只接受第二行指名的架构与 hipBLASLt 版本的表
（`STRATA_HIPBLASLT_TUNING_V1 gfx1151 100401`：ROCm 7.14.1），并在启动时说明（`prefill gemm: hipBLASLt tuning enabled (90 rows,
gfx1151, version 100401)`）。然后用与任何其他卡相同的参数运行 `strata`（模型包、`--serve`、
[DETAILS.md](../docs/DETAILS.md) 里的设置）。下面的数字用的是 Unsloth UD-IQ4_XS 或 UD-Q4_K_XL GGUF 的包。

## 4. gfx1151 上默认开启什么

启动时引擎看 GPU 0。在 gfx1151 上，除非你自己设置了，它会设置下面的开关。
`STRATA_GFX1151_DEFAULTS=0` 关掉整张表，启动行会点名设置了什么。它们在维护者的机器上都给出
逐字节相同的输出（4K / 32K / 64K 与四个模型上相同的 token id，外加每个内核的按位校验装置）：
它们改变速度，不改变答案。这里的一切都不适用于 CUDA 或其他 AMD 架构。

| 开关 | 作用 |
| --- | --- |
| `STRATA_GDN_HEAD`、`STRATA_GDN_PP=2`、`STRATA_GDN_CONVL2`、`STRATA_GDN_NOY` | 提示词的 gated-delta-net 递推：每列四条通道、每通道两列，卷积与归一化融合。 |
| `STRATA_HCD_EXACT` | 用 WMMA 内核做超连接下投影（N 320，K 10240），复现 hipBLASLt solution 1176 / 1177 的求和顺序（`hip_prefill_hcd_exact_parity` 逐位检查它）。它只在表让 hipBLASLt 选中那两个之一时运行，不能时说明一次。 |
| `STRATA_CVEC_FUSE`、`STRATA_PF_PAD` | 被引导层的写入、控制向量与下一个归一化合并为一遍；GEMM 行步长填充。 |
| `STRATA_TOPK_REG_MIN_BLOCKS=4096` | 提示词的 QSA top-k 从 16K 单元的上下文起用寄存器内核，而不是 28K。选中的单元相同（`qsa_topk_parity`）。 |
| `STRATA_Q8_PACKED`、`STRATA_Q6_PACKED`、`STRATA_MMVF_ROWS`、`STRATA_ATTN_LANECELL` | decode 布局与内核：打包的 Q8_0 / Q6_K 权重、4 行 BF16 GEMV、一线程一单元的注意力分数。 |
| `STRATA_EXPERT_V2`、`STRATA_TSUM`、`STRATA_LFUSE` | 分组 decode 专家（IQ3_S / IQ4_NL）、单蝴蝶 warp 求和、共享专家与 KV 追加周围更少的启动。 |
| `STRATA_GDN_SPLIT`、`STRATA_QFUSE`、`STRATA_PLE_BATCH` | GDN 步按每头四个块、激活图像由其生产者写出、一次做完一个验证窗口的 PLE key / value 投影。 |
| `STRATA_SH_STREAM=1` | 共享专家在第二条流上、与被路由的专家并行。其他 AMD 卡上默认关闭，但在 Linux gfx1151 上划得来（8K 时 decode +1.8% UD-IQ4_XS、+6.7% UD-Q4_K_XL）。**自 0.2.7 起在 Windows gfx1151 上默认关闭：**那里测得它慢 6.9%、token id 相同（[STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md)）。`STRATA_SH_STREAM=1` 把它找回来。 |

还有两个默认值会改变比特。`STRATA_HC_Q8` 把超连接权重按 8-bit 读取（`STRATA_HC_Q8=0` 恢复 BF16
读取），Windows 上提示词按 8192 token 的块读取（`STRATA_GFX1151_CHUNK=0` 保留 6144）。关于 `STRATA_HC_Q8`：它
把超连接权重字节减半（每次读取 13.29 -> 7.15 MB），在 `json_extract` 上带来 +8.4% 的 decode，代价是回答
与 BF16 读取不逐位相同。它们偏移多远：见 [AMD_HIP.md](AMD_HIP.md)（"Strix Halo: 8-bit hyper-connection weights"）。

## 5. 默认不开什么（它会改变比特）

这些在 gfx1151 上更快，但与默认路径的舍入方式不同（不同的求和顺序或半精度
中间量），所以是选择性开启的。维护者用对默认路径的 KL 给它们把关。`STRATA_PF_SWITCH_MIN_T=4096` 让
短提示词留在默认数值上，因为这些只在长提示词上划得来。维护者的快速配置把它们全部设上：

```sh
export STRATA_PF_FUSED=1        # the prompt experts on the matrix cores (IQ2 / IQ3 / IQ4_XS gate/up, Q2_0 / IQ4_NL / Q8_0 down)
export STRATA_PF_GEMM=1         # the prompt's FP16 projections on the 128 x 256 WMMA GEMM
export STRATA_HC_UPMIX=1        # the hyper-connection up projection with its epilogue
export STRATA_PA_FAST=1         # the prompt attention with single FP16 q and p
export STRATA_HIP_WMMA=1        # the prompt attention on matrix cores
export STRATA_SELECT_WMMA=1     # the block scorer on matrix cores
export STRATA_PF_SWITCH_MIN_T=4096
export STRATA_PREFILL_STREAM_MIN=128   # prompt reads of 128-1,023 tokens on the fused experts too
```

`STRATA_PF_GEMM`、`STRATA_HC_UPMIX`、`STRATA_PA_FAST`、`STRATA_HIP_WMMA` 与 `STRATA_SELECT_WMMA` 合起来
在集成 Radeon 上是一个选择性开关：`STRATA_IGPU_PROMPT_SET=1`（[AMD_HIP.md](AMD_HIP.md)，"Integrated GPUs"），只在
Radeon 780M 上测过，那里它是默认值。`STRATA_PF_SWITCH_MIN_T` 与 `STRATA_PREFILL_STREAM_MIN` 也保持选择性开启。
`STRATA_PF_FUSED` 在 Linux 的集成 Radeon 上自行开启（只在 780M 上测过；Strix Halo 按同样规则接受它，但没在那上面跑过）；
`STRATA_PF_FUSED=0` 在带 MMQ 的构建里保留 MMQ（0.2.16 及以后的发布构建都没有：那里的 `=0`
让提示词专家跑原生 int8 内核，#6251）。

**在 Windows 上 Strix Halo 是例外**（引擎 0.1.52 及以后）：`gfx1151` 自行接受矩阵核心集合——
`STRATA_HIP_WMMA`、`STRATA_PF_GEMM`、`STRATA_PA_FAST`、`STRATA_HC_UPMIX` 与 `STRATA_PF_FUSED`，不带 `STRATA_SELECT_WMMA`
（那里测得 x1.003）——并且提示词保留自己的缓冲区而不是借用专家缓存的槽位。在 Qwen3.8-Flash-Next
IQ3_S 上、4K 到 64K 的提示词测得：相对 0.2.7 为 x1.59 到 x1.72。整块可用 `STRATA_GFX1151_DEFAULTS=0` 关掉；
那个集合用 `STRATA_IGPU_PROMPT_SET=0`、缓冲区用 `STRATA_PREFILL_BORROW=1`
（[STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md#4-默认开启什么)）。Linux `gfx1151` 保持上面的选择性开启，直到
在那里测过为止。

| 开关 | 作用 |
| --- | --- |
| `STRATA_PREFILL_STREAM_MIN=N` | `STRATA_PF_FUSED=1` 只达到 N 个 token 或更多的块（默认 1,024，在独显上测得的下限）。Windows 上 UD-Q4_K_XL 集合自行把低于 1,024 token 的片段从融合内核的分阶段入口读（96 到 1,000 token 的片段比旧路径快 3.8 到 5.2 倍；`STRATA_PF_STAGED_FO=0` 改为让长提示词路径从 64 token 起，快 3.6 到 4.5 倍）；其他集合保留 1,024，更小的 N 是选择性开启。 |
| `STRATA_PF_FUSED_KQ=1` | UD-Q4_K_XL 或其他 K-量化包也要这个才走融合专家。 |
| `STRATA_PF_F16=1`（仅 gfx11） | 让覆盖到的提示词专家跑 F16 矩阵核心而不是 int8 核心。它与 int8 内核的舍入方式不同。 |
| `STRATA_REFILL_PARTS=1`（精确；HIP 与 CUDA，就地读 GGUF） | 提示词借走的专家缓存槽位直接从 GGUF 映射补回，而不是经由为每名专家组装的 4 MB 拷贝。只有 gfx1151 测过它。 |
| `--mtp-window 8192` | 不是 Strix 特有：草稿层注意最后 8,192 个单元。 |
| `--spec`、`--lookup-chain`、`--mtp-q4` | 见 [DETAILS.md](../docs/DETAILS.md)。 |

## 5b. 桌面、内存，以及 Strix Halo 旁边的独显（Linux）

Strix Halo 芯片通常负责画你的桌面，它的显存就是你的内存。引擎把两者都考虑在内。

- **一份内存，只计一次。**自动专家缓存大小取 GPU 报告的空闲量与 OS 报告的
  可用量中较小者，减去给桌面的预留（8 GiB 与内存 8% 中较大者；改动大小时启动行会说明）。
  `STRATA_UMA_RESERVE_GIB=N` 设置预留（`0` = 不留）。`--expert-cache N` 永远不会被改动。
- **缓存之后的开销也计入。**在共享 RAM 的 GPU 上，自动大小还给加载在缓存之后分配的东西
  （验证窗口的 capture 与提示词路径）留出空间，2,560 MiB，在一块 Radeon 890M 上测得它是
  2.4 到 2.5 GiB。`STRATA_UMA_LATE_MIB=N` 设置它。
- **芯片旁边有一张自己的卡**（例如 Radeon AI PRO R9700）。那张卡是推荐的 Main 卡，芯片
  在卡角色里保持 Off。如果你偏要在层拆分里指名芯片（`--gpus 0,1`，或配置的 `"gpu": [0, 1]`），
  拆分会照办：芯片拿前面的层、永远不拿最后一程，图片读取器在那张自己的卡上启动，
  启动时打印一行平实的说明。`"gpu_order": "as_given"` 与手工 `layer_split` 保留你的顺序。
  存在两张各自的卡时，`setup --gpus all` 把芯片排除在外；要用它就按编号指名。
- **CPU。**Linux 上带内置 Radeon 显卡时，引擎以 nice +5 启动，让桌面保有它的 CPU 份额。
  `STRATA_ENGINE_NICE=0` 关掉它，`STRATA_ENGINE_NICE=N` 设另一个值。

尚不清楚的：同一芯片上长时间计算任务造成多大程度的画面卡顿，以及把整个专家 arena
注册给驱动（gfx1151 上 Linux 的默认）在 GTT 小时是否有害。`STRATA_ARENA_PIN_GIB=none` 在任何
OS 上运行未注册的 arena。欢迎附 `amdgpu_top` 与 `dmesg` 的报告。

## 6. 实测

**Measured on：**一台 Strix Halo 电脑（gfx1151，Windows），IQ3_S 模型，Strata 0.2.3（引擎 0.1.48），
3 对对比 0.2.2，来自
[release-notes-0.2.3.md](../docs/release-notes-0.2.3.md)。回答速度 +6% 到 +19%（工具调用 +19%、代码 +18%、
64K 提示词 +13%、8K 提示词
+12%、4K 提示词 +8%、JSON +6%、代理聊天 +9%）。提示词速度 +5% 到 +14%（8K +14%、64K +5%、4K 不变，因为它是一个块）。
4K、8K 与 64K 的提示词速度为每秒 685、783 与 749 个 token。这是特定证据，不是对每款 APU 或
量化的验证。

维护者的 Ryzen AI Max+ 395（128 GB，Ubuntu 26.04，内核 7.0，ROCm 7.14.1）上的 Linux 数字在下面的
history 一节。

## History / older measurements

<a id="measured"></a>

**Measured on：**Ryzen AI Max+ 395，128 GB，gfx1151，Linux，Strata 0.1.40 代码，第 5 节的维护者快速配置
叠加在第 4 节的默认值之上，`--spec 4`、`--mtp`、`--lookup-chain 3`、`--mtp-q4 all`、`--prefill 16384`、int8 KV、全部专家
在统一内存里。提示词 tok/s 为（提示词 token 数 - 1）/ 提示词时间。3 轮的中位数，每轮一个全新进程，两个引擎
交替运行，每对打印的 token id 相同。"Before" 是维护者较早的引擎分支、相同开关手动设好。

| 模型 | 上下文 | 提示词 before -> 现在 | 输出 before -> 现在 |
| --- | --- | --- | --- |
| UD-IQ4_XS | 8K | 1,212 -> 1,293 (+6.7%) | 51.7 -> 53.8 (+4.0%) |
| UD-IQ4_XS | 128K | 1,241 -> 1,320 (+6.4%) | 49.3 -> 51.4 (+4.2%) |
| UD-Q4_K_XL | 8K | 1,136 -> 1,169 (+2.9%) | 50.6 -> 52.6 (+3.9%) |
| UD-Q4_K_XL | 128K | 1,220 -> 1,248 (+2.4%) | 41.6 -> 43.3 (+3.9%) |
| IQ3_S | 8K | 1,202 -> 1,242 (+3.4%) | 56.2 -> 59.7 (+6.3%) |
| IQ3_S | 128K | 1,254 -> 1,312 (+4.6%) | 40.6 -> 42.8 (+5.5%) |
| IQ3_XXS | 8K | 1,237 -> 1,238 (+0.1%) | 48.8 -> 51.5 (+5.6%) |
| IQ3_XXS | 128K | 1,259 -> 1,252 (-0.6%) | 48.4 -> 50.9 (+5.1%) |

UD-IQ4_XS 在 4K / 32K / 64K（5-6 对交替）：提示词 +9.2% / +6.0% / +5.3%，输出 +5.0% / +3.9% / +4.6%。

**同一台机器、合并的 0.1.40 代码、无环境变量开关（仅架构默认）。**每格 4 对交替，中位数。"j" 是
上表的构建，"merged" 是 0.1.40 发布代码。每轮打印的 token id 相同。8K 的提示词数字摆幅
大于差异本身，因为有其他任务共享这台机器，所以把它们读作不变。

| 模型 | 上下文 | 提示词 j -> merged | 输出 j -> merged |
| --- | --- | --- | --- |
| UD-IQ4_XS | 8K | 1,260 -> 1,159 | 53.94 -> 53.14 (-1.5%) |
| UD-IQ4_XS | 128K | 1,317 -> 1,299 (-1.4%) | 51.38 -> 50.72 (-1.3%) |
| UD-Q4_K_XL | 8K | 1,163 -> 1,104 | 52.66 -> 50.47 (-4.2%) |
| UD-Q4_K_XL | 128K | 1,252 -> 1,211 (-3.3%) | 43.28 -> 42.64 (-1.5%) |
| IQ3_S | 8K | 1,283 -> 1,265 (-1.4%) | 59.81 -> 59.10 (-1.2%) |
| IQ3_S | 128K | 1,311 -> 1,310 (-0.1%) | 42.74 -> 42.09 (-1.5%) |
| IQ3_XXS | 8K | 1,127 -> 1,212 (+7.6%) | 51.64 -> 50.95 (-1.3%) |
| IQ3_XXS | 128K | 1,252 -> 1,250 (-0.1%) | 50.88 -> 50.22 (-1.3%) |

带共享专家流（`STRATA_SH_STREAM=1`，Linux 上的默认；Windows 自 0.2.7 起关掉它）在 8K、4 对：UD-IQ4_XS 输出
53.1 -> 54.05 (+1.8%)，UD-Q4_K_XL 49.5 -> 52.8 (+6.7%)，提示词不变。

**其他开关测量**（Measured on：同一台 Ryzen AI Max+ 395）

| 开关 | 结果 |
| --- | --- |
| `STRATA_HC_Q8`（IQ3_S，2026-10-21，MTP 4 草稿，min-p 0.5） | `json_extract` 53.55 -> 58.03 tok/s (+8.4%)；250 个输出 token 中 94 个与 BF16 读取不同（第一个在第 60 个）；冷读 93.8 -> 20.3 us（142 -> 352 GB/s） |
| `STRATA_PF_F16=1`，一层，16,384 token | Q4_K / Q5_1 85.3 -> 53.5 ms；IQ3_S / IQ4_NL gate/up 11.65 -> 9.87 ms、down 6.11 -> 4.71 ms |
| `STRATA_PF_F16=1`，对不开开关的首 token KL，12 条 1.5K-24K token 提示词，top-1 在 12 条中全部相同 | UD-Q4_K_XL 平均 0.0068（中位 0.0021）对比不开时的 0.0031（0.0024）；UD-IQ4_XS 0.0085（0.0036）对比 0.0068（0.0032） |
| `STRATA_REFILL_PARTS=1`，UD-Q4_K_XL 与 UD-IQ4_XS | 4K-8K 提示词 +2.3% 到 +3.5%，32K +1.1% |
| `--mtp-window 8192` | 64K 输出 +3.5%，32K -0.4% |
| 12 轮代理重放，`STRATA_PREFILL_STREAM_MIN=128`，C2T8，`--no-prefill-borrow` | 每轮 3.4 -> 2.1 s |
| 默认值关掉，IQ3_XXS 8K | 提示词低 8%（1,137） |