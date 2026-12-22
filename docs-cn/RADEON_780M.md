# Radeon 780M / 760M (Ryzen 7040 / 8040, gfx1103)：在 Linux 上从源码构建

> 译自 [docs/RADEON_780M.md](../docs/RADEON_780M.md)｜基线 commit `dcdffb0`（2026-12-22 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

Radeon 780M（Phoenix / Hawk Point、RDNA3、`gfx1103`）通过与 [AMD_HIP.md](AMD_HIP.md) 中 Radeon
卡相同的 HIP 后端运行 Strata。**状态：实验性且选择性开启**（`STRATA_EXPERIMENTAL_GFX1103=1`）：
这个移植在一台机器上测过（下面的数字），维护者没有跑过，而且这颗芯片不是 Strix Halo。
这里的一切都在如下配置上测得：Ryzen 7 8745HS（8 核、AVX-512）、Radeon 780M（12 个 CU）、
60 GB DDR5、GTT 50 GiB、Ubuntu 内核 7.0.0-38、`cwsr_enable=0`、引擎 0.1.43 由这棵树手工构建、
Qwen3.8-Flash-Next GSQ-RCO Q2_0 配 MTP 草稿层、32K 上下文、Int8 KV。

## 1. 这个移植改了什么

- **原生 dot4。**gfx1103 原先在 `hip_compat/intrinsics.hpp` 的 `dp4a` 守卫之外，于是每个量化点积
  都跑四步字节循环而不是 `v_dot4_i32_iu8`。gfx1103 现在编译原生指令
  （解码 +55% 实测：32K 提示词下 8.70 -> 13.44 tok/s，贪心 token id 与之前相同）。
- **gfx11 WMMA 内核。**gfx1103 原先不在提示词注意力、块打分器、提示词 GEMM 与提示词专家的
  `__gfx11xx__` 列表里，于是它们回退到 hipBLAS / portable 内核。它现在在列表里，
  一致性测试在它上面运行（`hip_prefill_wmma_gemm_parity`、`hip_prompt_attn_wmma`、
  `hip_prefill_fused_moe`、`hip_prefill_fused_iq`、`qsa_*`、`hip_gemm_f16_io_parity`、
  `hip_prefill_mmq_parity`）。
- gfx1103 + hipBLASLt `100401` 的 **hipBLASLt 表**：
  `terminal/tools/hip/gfx1103-hipblaslt-100401.txt`（第 3 节）。
- **gfx1103 的精确速度开关**（第 4 节），选择性开启安装时由 setup 写进配置的 `env`
  （引擎把 gfx1103 排除在它的精确开关架构默认之外（第 5 节的提示词集是另一回事），
  如同对 gfx1150 一样）。这颗芯片是否走出 `STRATA_EXPERIMENTAL_GFX1103=1` 的选择性开启
  由维护者决定；这里的数字就是他们做决定所需的。

## 2. 工具链与构建

ROCm 10.1（`rocm/dev-ubuntu-24.04:10.1.0-full`）是这个构建与该表测试所用的版本：HIP
7.16.26385、hipBLASLt 1.4.1（`100401`）、clang 24。它的 hipBLASLt 带有 gfx1103 内核。
setup 为 `gfx110X-all` 用的 TheRock index 没有 10.x（它最新的是 7.14.0a20260612）；
gfx1103 的选择性开启保留 setup 的 nightly 固定版本，而下面的数字没有走过 wheel 路线——
它们来自手工构建。

手工构建时，按 [STRIX_HALO.md](STRIX_HALO.md) 的步骤改架构与路径：

```sh
cmake -S engine -B build-780m -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF \
  -DCMAKE_HIP_ARCHITECTURES=gfx1103 \
  -DCMAKE_HIP_COMPILER=/opt/rocm/lib/llvm/bin/clang++ -DCMAKE_HIP_COMPILER_ROCM_ROOT=/opt/rocm \
  -DCMAKE_PREFIX_PATH=/opt/rocm \
  "-DCMAKE_HIP_FLAGS=--rocm-path=/opt/rocm --rocm-device-lib-path=/opt/rocm/lib/llvm/amdgcn/bitcode"
cmake --build build-780m -j 12
ctest --test-dir build-780m
```

这台机器上的 `ctest`：57 通过、2 跳过（`hip_prefill_hcd_exact_parity`、
`hip_prefill_hipblaslt_gemm`——设了表它们能跑并通过）、2 个环境性失败（`ple_parity` 需要
`engine/bench/micro` 的 fixture，`platform_memory_test` 需要高于 8 MiB 的 memlock 限制；
这台主机的硬限制是 8 MiB）。

模型：一个 GSQ-RCO Q2_0 包（`terminal/tools/iq_pack.py`，专家按原地从 GGUF 读取）、PLE 表在
SSD 上（`--ple-io direct`）、`--mmap-experts --expert-cache 24576`、`--prefill auto`、MTP 来自
`terminal/tools/mtp_fetch.py` + `mtp_pack.py` + `mtp_rt.py`。这个模型必须调高 GTT
（`ttm.pages_limit`；setup 不改任何主机设置）。

## 3. hipBLASLt 表

```sh
export STRATA_HIPBLASLT_TUNING=$PWD/tools/hip/gfx1103-hipblaslt-100401.txt
```

当已安装的 hipBLASLt 报告 1.4.1 且 Linux `amdgpu.cwsr_enable=0` 生效时 setup 自动交出它
（#6132、#6574）。内核命令行上没有 `amdgpu.cwsr_enable=0` 时，`gfx1103` 上的 hipBLASLt 预热
可能触发 KFD/MES `REMOVE_QUEUE` 复位，所以自动选择跳过该表、回退到普通 hipBLAS，直到
设了 `amdgpu.cwsr_enable=0`（或 `STRATA_HIPBLASLT_TABLE=on` 强制）。在 hipBLASLt 1.2.0
（`100200`）的 `gfx1103` 上，覆盖 3 个主要提示词 GEMM 形状（f16/bf16）的 6 行零工作区最小子集
就能拿到几乎全部的整模型提示词加速（冷 56K 提示词约 217-225 tok/s，对普通 hipBLAS 的
165-212 tok/s；#6574）。

随附的 `gfx1103-hipblaslt-100401.txt` 表用 `tools/hip/tune_hipblaslt` 在 gfx1150 表的 144 个
GEMM 用例上、T = 64..16384 校准（与 890M 运行相同的用例列表），两遍、32 MiB 工作区，
每行取六次重复中中位数最低的解：143 行（`bf16 N=1 K=2560 T=64` 形状没有比hipBLAS更快的候选，
被留出去）、每个 GEMM 1.05-23.30 倍、几何平均 4.95 倍。`hip_prefill_hipblaslt_gemm` 报告
`fallbacks=0`；`hip_prefill_hcd_exact_parity` 跳过，因为该表没有为 HC down GEMM 选 1176 / 1177
（gfx1150 表得到同样的跳过）。

## 4. 精确的速度开关

带 `STRATA_EXPERIMENTAL_GFX1103=1` 时 setup 把下面 17 个精确开关写进配置的 `env`，方式与写
hipBLASLt 表相同；关掉选择性开启又把它们移除。引擎把 gfx1103 排除在它的精确开关架构默认之外
（`arch_default_env("gfx1103")` 保持为空，由 `arch_defaults_test` 检查）。在 780M 上实测：
带表提示词 +13% 到 +15%（4K 时 183-186 -> 211-212 tok/s）、解码 +3.2%（16.63 -> 17.17 tok/s，
640 个贪心 token，3 对 3），贪心 token id 不变。它们是 gfx1151 表减去 `STRATA_HCD_EXACT`
（那需要 hipBLASLt 解 1176 / 1177；gfx1103 表选了别的）。

| 开关 | 作用 |
|---|---|
| `STRATA_GDN_HEAD`、`STRATA_GDN_PP=2`、`STRATA_GDN_CONVL2`、`STRATA_GDN_NOY`、`STRATA_CVEC_FUSE` | 提示词的 gated-delta-net 循环与转向层的融合写 |
| `STRATA_PF_PAD` | 加垫的 GEMM 行跨距（与 `STRATA_PF_GEMM` 同起作用；没有它时无效） |
| `STRATA_Q8_PACKED`、`STRATA_Q6_PACKED`、`STRATA_MMVF_ROWS`、`STRATA_ATTN_LANECELL` | 解码布局与内核（打包的 Q8_0 / Q6_K 权重、4 行 BF16 GEMV、一线程一格的注意力分数） |
| `STRATA_EXPERT_V2`、`STRATA_TSUM`、`STRATA_LFUSE`、`STRATA_GDN_SPLIT`、`STRATA_QFUSE`、`STRATA_PLE_BATCH`、`STRATA_SH_STREAM` | 分组解码专家、蝶形 warp 求和、更少启动、每头四块的 GDN 步、生产者写的激活镜像、批量的 PLE 投影、共享专家走自己的流 |

## 5. 矩阵核提示词集（780M 上默认开启；它改变位）

在 Radeon 780M（`gfx1103`、集成、Linux）上默认开启（AMD_HIP.md，"集成 GPU (mini PC)"）：
引擎自己设 `STRATA_HIP_WMMA`、`STRATA_PF_GEMM`、`STRATA_PA_FAST`、`STRATA_SELECT_WMMA` 和
`STRATA_HC_UPMIX`。`STRATA_IGPU_PROMPT_SET=0` 关掉整套，`NAME=0` 关单个开关。880M / 890M
（`gfx1150`）和 Windows 保持关（没有硬件 / 没测过）；`STRATA_IGPU_PROMPT_SET=1` 在那里打开它。
`STRATA_PF_FUSED`（提示词专家用 Strata 自己的 int8 内核而不是 llama.cpp 的 MMQ）在 Linux 的
780M 上自己就是开的；`STRATA_PF_FUSED=0` 在有它的构建里保留 MMQ（0.2.16 及之后的发布构建
没有它：在那里 `=0` 改为让提示词专家跑原生 int8 内核，#6251）。Q2_0、3 个交错轮：提示词在
2K token 时 x1.30、8K 时 x1.13，300 和 1,000 token 无变化；对 FP16 路径的强制 token KL 为
0.0060，MMQ 为 0.0054（24 条提示词、每条 64 token，比值 1.10，95% CI 0.93 到 1.37）。

实测（021-minipc、P2006、Q2_0、每次运行全新引擎、10 个交错轮、6 个完整对）：提示词 1K
98.5 -> 157.3 tok/s（x1.60，6/6 对更快），4K 115.1 -> 233.3（x2.03，6/6），解码 22.02 -> 21.99
（代码）与 15.09 -> 15.05（故事）（x0.999），贪心 token id 在 6 对 6 中相同。

16-bit 提示词 GEMM 在 Linux 的 780M 上自己以 FP16 进出（`STRATA_HIP_PROMPT_F16`；
AMD_HIP.md 有数字和对 FP16 路径的检查）；`STRATA_HIP_PROMPT_F16=0` 保留 BF16 路线。

**GPU 复位。**780M 当前的 Ubuntu 固件（gc 11.0.1 MES）有时仍会复位 GPU，无论有没有这套：
当内核移动 GPU 已注册的内存时，进程的队列被逐出，此刻停在障碍处的内核永远不应答。引擎能恢复
（"device wedged, but recovered through reset"）但运行中的请求失败。在同样的运行中默认引擎
10 次崩 4 次、这套 10 次崩 0 次，所以它没有增加复位。在 AMD 修好固件之前 mini PC 可能仍会
见到复位；引擎不碰固件。可以试更新的 `linux-firmware`。
提示词杠杆需要表才划算：带表时 WMMA 套在 4K 读 248 tok/s，对不带表的 186；32K 时 272 对 178。
这颗芯片上没有测 KL。

```sh
export STRATA_HIP_WMMA=1      # prompt attention on matrix cores
export STRATA_PF_GEMM=1       # the prompt's FP16 projections on the WMMA GEMM
export STRATA_PA_FAST=1       # prompt attention with single FP16 q and p
export STRATA_SELECT_WMMA=1   # the block scorer on matrix cores
export STRATA_PF_FUSED=1      # the prompt experts on the fused int8 kernels (on by default; =0 keeps MMQ where a build has it, the native int8 kernels in the release builds)
export STRATA_HC_UPMIX=1      # the hyper-connection up projection with its epilogue
```

**选择性开启：在 780M 上用 890M 的 PP890 提示词专家内核。**PP890 内核（`moe_pp890.cuh`、`STRATA_PP890_MOE`、0.2.34）只编译进
arch 列表带 gfx1150 的构建。gfx1103 构建用 `-DSTRATA_HIP_PP890_GFX1103=ON` 得到它们，然后运行
时 `STRATA_PP890_MOE=1 STRATA_PF_DM16=1` 把 GSQ-RCO i-quant 对的提示词专家放上它们（IQ3_S 对在 PP890 内核上，
其余对在 `native_h11p_kernel` 上）。没有这个选项时构建编译出与先前相同的代码（带选项而不带
`STRATA_PP890_MOE` 时，回答与 main 的逐 token 相同）。在一块 Radeon 780M 上测得
（Ryzen 7 255、64 GB DDR5、Linux、ROCm 10.1、Qwen4-35B-A3B GSQ-RCO-IQ3_XXS、32K 上下文、int8 K/V、MTP 开、`--prefill 8192`、server、2 轮交错）：
5.9K token 时提示词 427 / 433 -> 508 / 483 tok/s，20.5K 时 451 / 473 -> 613 / 566；贪婪代码与散文回答相同；三条 ~5K 提示词上
前 64 个 token 不同（共享前缀上的平均 KL 0.0008、top-1 484 中 481）。同批运行里散文 decode 读得 27.1 / 24.6，
对照 29.3 / 29.2 tok/s（相同 token；未解释）。

## 6. 引擎 flag

`--spec 2` 是这颗芯片上最好的 MTP 窗口：4K 提示词解码 15.65 tok/s，对 `--spec 4` 的 14.18 和
`--spec 6` 的 11.16（贪心、256 token、三次交错重启的中位数）。`--lookup-chain 4` 加 +2.3%
（3 对 3，贪心回答逐字节相同），而 setup 的 `--spec-min-p 0.5` 在这里比默认慢 4.5%；
`--mtp-q4` 中性，`--mtp-window 4096` 在两对中 32K 时实测 +2%（弱）。原始运行在 results 文件夹。

## 7. 实测

bench/bench_vs_llama.py，输出 256 token，温度 0 和 0.7，交错；每格一轮（中位数需要更多轮——
把这些当作单机样本）：

| 臂 | 格 | 提示词 tok/s | 解码 tok/s | TTFT s |
| --- | --- | ---: | ---: | ---: |
| plain（无表、无选择性开启） | 4K | 90 | 13.1 | 44.9 |
| plain（无表、无选择性开启） | 32K | 90 | 13.1 | 351 |
| 表 + 全部选择性开启 | 4K | 277 | 13.9 | 14.6 |
| 表 + WMMA 套 | 32K | 272 | 14.3 | 118 |

发布配置上的上下文阶梯（131K 上下文、`--spec 2 --lookup-chain 4`），提示词取自本检出自己的
文档、每条 128 个贪心 token：prefill 到 32K 保持约 310 tok/s（4K 276.7，8K / 16K 314.3 /
314.6，32K 308.7），然后 64K 258.2、96K 215.5、128K 两次运行 198.5-221.4——那是整个读取的
平均，128K 深度上最后约 14K token 在前缀已缓存时以约 206 tok/s 读取。解码到 32K 保持约
16 tok/s，然后 64K 12.1、96-128K 9.8-9.9（草稿接受率保持约 70%，所以是上下文代价，不是
草稿器）。内存保持平稳：131K 时 50 GiB GTT 中 38.1。原始数据：
[docs/bench-results/2026-10-12-community-gfx1103](../docs/bench-results/2026-10-12-community-gfx1103/README.md)。

## 8. 没测过

- gfx1103 的 TheRock-wheel 安装（上面测的是手工构建）。
- 选择性开启套装超过一轮；任何改变位的开关的 KL；其他模型；131K 以上的上下文。
- CUDA 与 SYCL 没有在这里构建（这台机器没有工具链）；新增的 gfx1103 宏对它们是未定义的。
- 复位稳定性看起来好，但只有一台机器：2 小时 07 分浸泡（`terminal/tools/serve_load.py`、
  924 个请求）和来自 7.10 的易复位组合（部分专家缓存 + `STRATA_IO_PREFETCH=1` + 自适应层）
  都在内核日志中零 `amdgpu` 复位地跑完。已知的 780M 问题（[DETAILS.md](../docs/DETAILS.md)）
  在 ROCm 7.10 上见到过；带 `cwsr_enable=0` 与本栈没有复现。