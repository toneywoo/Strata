# NVIDIA Tesla V100 / Titan V (Volta, sm_70)

> 译自 [docs/NVIDIA_V100.md](../docs/NVIDIA_V100.md)｜基线 commit `dcdffb0`（2026-12-22 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向在 V100 或 Titan V 上运行 Strata 的用户。Volta 使用实验性的 CUDA 12 引擎，当前版本通过
应用安装器或 Terminal 把它作为引擎组件提供（[INSTALL.md](INSTALL.md)）。CUDA 13 不能运行 Volta。
setup 如何选择 CUDA 12 引擎以及驱动要求见 [OLDER_GPUS.md](OLDER_GPUS.md)。下面的速度是在点名
的机器上报出的，不构成对另一套 V100 配置的保证。

> **本页内容：**[快速开始](#快速开始) · [Volta 上能跑什么](#volta-上能跑什么) · [选择性开启的开关](#选择性开启的开关) ·
> [检查内核](#检查与基准测试-volta-内核) · [限制](#限制) · [History](#history--older-measurements)

## 快速开始

1. 为你的系统安装应用或 Terminal（[INSTALL.md](INSTALL.md)）。当模型跑在 Volta 卡上时 setup 会
   选择 CUDA 12 引擎。
2. 要从源码检出手工选择它：`START-HERE.bat --setup --gpu 0 --cuda 12`（Linux：`./setup.sh`）。

### 从源码构建

CUDA 13 丢弃了 Volta，所以构建需要 CUDA 12.x toolkit（用的是 12.8）和该 toolkit 接受的主机 GCC。

```sh
cmake -S engine -B build -DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_TESTS=OFF \
      -DCMAKE_CUDA_ARCHITECTURES=70 -DSTRATA_EXPERIMENTAL_SM60=ON
cmake --build build --target strata -j
```

源码检出可以拉取或构建它的 CUDA 12 引擎；`--build` 请求用 toolkit 编译（见
[OLDER_GPUS.md](OLDER_GPUS.md)）。对一台有 V100 加一张更新卡的 PC，为两种架构都构建
（`-DCMAKE_CUDA_ARCHITECTURES="70;86"`）。只含 sm_70 的构建没有 Quadro RTX 4000（sm_75）这类卡
的代码；用 `CUDA_VISIBLE_DEVICES` 把它藏起来。

## Volta 上能跑什么

这个 flag 降低门槛（CMake 与运行时的设备检查），并替换 Volta 缺的两个内建函数。跑哪个内核
在构建引擎时按架构决定。

| 提示词路径的部分 | 在 sm_70 上 |
| --- | --- |
| MoE 专家 | 默认 MMQ。选择性开启 `STRATA_PF_WMMA=1`（仅当每张可见卡都是 compute capability 7 或更新）：`gemm_iq_f16_grouped`，每次启动一组专家，跑在 FP16 tensor core 上。激活用 FP16 而不是 MMQ 的 q8_1，所以回答不同。 |
| 稠密投影（反量化权重） | FP16 tensor-core GEMM（cuBLAS / CUTLASS `s884`） |
| BF16 投影（hyper-connection、路由器、indexer） | 转成 FP16 跑在 FP16 tensor core 上（`STRATA_BF16_TC=0`：cuBLAS BF16，Volta 上是 FP32 SIMT 内核） |
| 解码与验证窗口的 QSA 注意力 | #540 内核，更少 shuffle，逐位精确（`STRATA_ATTN_PRE75=0`：其他卡跑的那个） |
| QSA 提示词注意力，int8 / FP16 / K8V4 KV | `mma.m8n8k4` 上的 `prompt_attn_v70_kernel`（`STRATA_PROMPT_ATTN_OLD=1`：解码内核，一次一个 query） |
| QSA 提示词注意力，Q4_0 KV | 解码内核 |
| QSA 块分数 | warp 内核（tensor-core 打分器需要 sm_80） |

| 解码或验证窗口的部分 | 在 sm_70 上 |
| --- | --- |
| 显存里的路由专家 | expert 模式 8（码本网格与该组的激活在共享内存里，SwiGLU 融合）。经 `STRATA_SM70_TABLE=1` 默认开启。 |
| 稠密 2-4 列 GEMV 与输出头 | 带 Volta 行表的交错 `native_mmvq_il`（`STRATA_SM70_TABLE=1`），以及解耦的 6-token 启动（`STRATA_B6_MMVQ_ROWS=1`）。选择性开启 `STRATA_Q8_INPLACE=1` 原地把稠密 `Q8_0` 矩阵（显存 `+0.0 MiB`）转成拆分平面，pre-fill 反量化逐位精确，Volta 上 `6` 块/SM。 |
| Hyper-connection 读取 | 合并的 4 块 `Q8_0` down 投影（`STRATA_GR_Q8_DOWN_MODE=2`）、拆分 mid（`STRATA_GR_Q8_UP_COLS=16`）、预归一的 up 投影（`STRATA_GR_Q8_UP_MODE=2`）。与未融合的 `Q8_0` HC 内核逐位一致。 |

## 默认 `sm_70` 表与 `volta-forever` 检测

每个单 GPU 或全 `sm_70` 一致的运行默认启用 21 个逐位精确开关（`STRATA_SM70_PERF=0` 或
`STRATA_DEFAULTS=026` 关掉该表；你自己设的任何单个开关优先）：

- `STRATA_ADAPT_OVERLAP=1`、`STRATA_SM70_TABLE=1`、`STRATA_B6_MMVQ_ROWS=1`、`STRATA_TSUM=1`、`STRATA_SMALL_UNR=3`、`STRATA_GR_NORM_FAST=1`、`STRATA_SIDE_MIXER=2`、`STRATA_ARGMAX_ROWS_SM70=1`、`STRATA_LFUSE=1`、`STRATA_GDN_SPLIT=1`、`STRATA_SH_STREAM=1`、`STRATA_Q80_ROWS1=1`、`STRATA_NO_MMVQ_ROWS2=1`、`STRATA_CPU_IQ_ALL_EXACT1=1`、`STRATA_GR_Q8_DOWN_MODE=2`、`STRATA_GR_Q8_UP_COLS=16`、`STRATA_GR_Q8_UP_MODE=2`、`STRATA_SCORES_HALVE=1`、`STRATA_SCORES_THREAD=1`、`STRATA_TOPK_SAMPLE=1`、`STRATA_SELECT_LONG=1`。

`STRATA_GDN_SPLIT=1` 每线程持有一个 8 行窗口、没有批量提交，所以 8 行 CUDA 构建的 12-token
`--lookup-max-t` 默认值不能与它同跑（0.2.20 曾在第一个请求时以
`gdn_step_norm_multi: invalid arguments` 结束引擎）。自 0.2.21 起，当 lookup 窗口宽于构建的行数时
引擎会丢掉表里的 `STRATA_GDN_SPLIT=1`（启动时一行）；`-DSTRATA_WINDOW_MAX_T=16` 的构建则保留它。
你自己设的 `STRATA_GDN_SPLIT=1` 会保留，lookup 窗口带警告被钳到 8。

在 CUDA 13 下经 [nbald/volta-forever](https://github.com/nbald/volta-forever) 运行时，Strata 探测
`libcuda.so.1` 里的 `volta_forever_version`，把模拟的 `7.5` 上报重新映射回 Volta `(7, 0)` 供默认值
与内核选择使用，并保持 `CUDA_MODULE_LOADING=LAZY`，使 cuBLAS 初始化不会耗尽堆内存。

## 选择性开启的开关

这些开关是选择性开启的（要么绑定多 GPU 拓扑，要么是非逐位的 FP 舍入）：

| 开关 | 作用 |
| --- | --- |
| `STRATA_Q8_INPLACE=1` | 把符合条件的稠密 `Q8_0` 矩阵（`n_out >= STRATA_Q8_INPLACE_MIN_OUT`，默认 `640`）原地打包成拆分的 int8/fp16 平面，零额外显存（`q8_sm60.cuh`，Volta 上 `6` 块/SM），pre-fill 反量化逐位精确。改变 FP 累加顺序（约 `1e-7` 相对 RMS）。 |
| `STRATA_PEER_HEAD_SPLIT=1` | 把 `Q6_K` 输出 LM 头经 NVLink P2P（`cudaMemcpyDefault`）在 GPU 0 与 peer GPU 1 之间五五拆分，减少 LM 头时间并在 GPU 0 上释放约 248.7 MiB 给更多常驻专家。 |
| `STRATA_NUMA_ARENA=1` | 在用常驻专家 arena（`4 KiB` 页）的双路 Linux 主机上，`cudaHostRegister` 之前先在 NUMA 节点 0 和 1 上 first-touch 每个专家 `[gate \| up \| down]` 角色的 Slice 0 与 Slice 1，覆盖任何进程级 `MPOL_INTERLEAVE`（`numactl --interleave=all`）。 |
| `STRATA_FUSE_DECODE=1` | #1097 的解码 GEMV / MoE 融合。与未融合内核逐位一致。 |
| `STRATA_PF_WMMA=1` | FP16 tensor-core 提示词专家；也接 IQ4_NL down 投影。 |
| `STRATA_PF_WMMA2=1` | 面向 IQ2_S gate/up 与 IQ4_NL down 的第二个提示词专家内核（#2356）。 |
| `STRATA_ARGMAX_ROWS_SM70=1` | sm_7x 上的多块贪心选择（#2357），与单块选择逐位一致。 |
| `STRATA_GR_NORM_FAST=1` | 寄存器拆分的 hyper-connection norm（#2358）。 |
| `STRATA_GR_V70=1` | token 拆分的 hyper-connection 读取：down 与 up 投影每行每 token 一个 warp。与默认读取逐位一致；每张卡启动时在 1-8 个 token 上对照默认读取检查，任何输出不同就保留默认读取。 |
| `STRATA_Q8_GATHER_WIDE=0` | 关掉实验性构建在 compute capability 7.5 以下使用的 8 宽 int8 KV gather（#1095）。 |
| `STRATA_GDN_REC_WARP=2` | 提示词的链拆分 DeltaNet 循环（#1098）。改变 FP32 求和顺序，所以默认仍是流水线内核。`1` 是逐位精确的免同步变体；`STRATA_GDN_CHUNK=1` 是分块路径。 |
| `STRATA_Q8_V70=1` | 2-4 列的稠密 Q8_0 GEMV，块循环展开（`n_in` 是 1024 的倍数）。与默认内核逐位一致。不与 `STRATA_TSUM=1` 同用。Turing（sm_75）上也可用。 |

Volta 的 tensor core 只接受 FP16。模型的 BF16 权重会被转换，超出 FP16 范围的权重会饱和
（历史一节的检查中没有出现）。

### 受控的双 V100-SXM2（NVLink）验证

在双 Tesla V100-SXM2-16GB（`sm_70`、NVLink `NV6`）上测得，锁定 `200 W / 1020 MHz SM / 877 MHz HBM2`
（`ecc=0`，全部采样零节流事件），运行 `Qwen3.8-Flash-Next`（`512x56B`、`UD-IQ2_XS-v31-Q8`、
`--kv int8 --peer-device 1 --peer-reserve-mib 1600 --draft dflash2 --spec 6`、
`STRATA_ROUTE_TAIL_SKIP=0`、`STRATA_PF_PEER_STREAM=0`、`STRATA_P2P_DECODE_SCATTER=1`），
2 个交错轮（`A->B->C->D` 与 `D->C->B->A`）× 3 条带种子的提示词（`64K` 3-needle 检索 `256` token、
C++20 无锁环形缓冲 `384` token、技术散文 `384` token = 每个主臂 `6` 个解码采样；
`STRATA_PF_WMMA=1` 为 `1` 轮 `64K`）：

| 臂 | 配置 | GPU 0 / 1 槽位 | 64K pre-fill (tok/s) | 64K TTFT (s) | 解码中位数 n=6 (tok/s) | 64K / 代码 / 散文解码 (tok/s) | 窗口中位数 (ms/w) | 一致性与 64K needle |
| --- | --- | ---: | ---: | ---: | ---: | --- | ---: | --- |
| `base` | `origin/main`（`STRATA_PF_WMMA=0`） | 5357 / 8587 | 1,450.0 | 42.64 | 68.05 | 68.05 / 74.0 / 63.8 | 41.53 | 基线（`3/3` needle） |
| `stageb_default` | 无手工 Stage B flag（19 开关的 `sm_70` 默认） | 5357 / 8587 | 1,524.8 (+5.16%) | 40.56 | 84.60 (+24.32%) | 84.6 / 91.8 / 78.3 | 33.46 (-8.07) | **全部 3 条提示词 SHA 逐位一致**（`3/3`） |
| `stageb_optin` | `+ STRATA_PEER_HEAD_SPLIT=1 + STRATA_Q8_INPLACE=1` | 5508 / 8430 | 1,522.7 (+5.01%) | 40.61 | 90.65 (+33.21%) | 90.65 / 99.3 / 85.05 | 33.05 (-8.48) | 选择性开启的 FP 求和顺序 + `+151` GPU0 槽位（`3/3`） |
| `stageb_serving` | `+ draft_vocab_en.bin --draft-conf 0.45` | 5589 / 8425 | 1,522.7 (+5.01%) | 40.61 | 92.75 (+36.30%) | 92.75 / 97.85 / 87.0 | 31.39 (-10.15) | 跨轮自确定（`3/3`） |
| `stageb_pf_wmma` | `stageb_serving` + `STRATA_PF_WMMA=1`（`n=1`，仅 64K） | 5589 / 8425 | 1,644.1 (+13.39%) | 37.62 | 89.50 (+31.52%) | 89.5 / — / — | 37.65 | FP16 TC MoE pre-fill（`3/3`） |

## 检查与基准测试 Volta 内核

```sh
cmake -S engine -B build -DSTRATA_PARITY_PROMPT_ATTN=ON ... && cmake --build build --target qsa_prompt_attn_parity
CUDA_VISIBLE_DEVICES=0 ./build/qsa_prompt_attn_parity 32768 2048 5     # synthetic, no model; exit 0 = PASS
```

它把 tensor-core 注意力与 FP32 内核和一个 FP64 主机参考对比，并对两者计时。Q4_0 的例子在 sm_80
以下跳过。

## 限制

- 两块 V100 上的层拆分没有用这个内核测过。这些卡对单个请求轮流工作，所以拆分增加的是专家缓存
  空间，不是提示词速度。
- Pascal（sm_60）由同一个 flag 覆盖。它有社区运行记录；本页自己的内核测量只有 V100。

## History / older measurements

**提示词注意力内核。**Measured on：一块 V100-PCIE-32GB、i9-7960X、Unsloth UD-IQ4_XS、int8 KV、MTP
`--spec 2`、随机词提示词，有无 Volta 内核（`STRATA_PROMPT_ATTN_OLD=1`）时的提示词读取速度 tok/s。
每次运行解码都是 38-51 tok/s，不受影响。报告：[docs/bench-results/2026-10-03-v100-prompt-attn](../docs/bench-results/2026-10-03-v100-prompt-attn/README.md)。

| 提示词 token | 旧注意力路径 | `prompt_attn_v70_kernel` |
| --- | ---: | ---: |
| 7,194 | 1,010 | 1,164 |
| 28,650 | 1,063 | 1,251 |
| 114,338 | 973 | 1,123 |

对 FP64 参考，该内核的误差约 2-3e-6（它替换的 FP32 内核：2e-6）。15 个 needle 找到 15 个。
贪心输出在 28,650 与 114,338-token 提示词上相同，在 7,194-token 的上一条靠后才不同。

**其他测量**

| Measured on | 结果 |
| --- | --- |
| V100-SXM2，贡献者测量 | 解码内核（`STRATA_SM70_TABLE=1`）：每个验证窗口的 GPU 工作 22.8 -> 21.2 ms（[报告](../docs/bench-results/2026-10-07-v100-decode-kernels/README.md)） |
| V100，`STRATA_PF_WMMA=1` | 提示词对 MMQ +10%（[报告](../docs/bench-results/2026-10-07-v100-prompt-experts/README.md)） |
| V100，`STRATA_PF_WMMA2=1` | 提示词 +2.5-4.3% |
| V100，`STRATA_ARGMAX_ROWS_SM70=1` / `STRATA_GR_NORM_FAST=1` | 解码 +0.7-0.8% / +0.5-0.6% |
| V100，`STRATA_Q8_GATHER_WIDE=0` | gather 内核 +11% |
| V100，`STRATA_GDN_REC_WARP=2` | 循环 +6-9% |
| V100，`STRATA_FUSE_DECODE=1` | 每 token 省 4-16 us，端到端不可见 |
| Tesla P100 单独，以及带一张 RTX 2070 SUPER 作专家助手（#1069） | 单独 30.5 tok/s，带助手 35.8-38.4 |
| 两块 Tesla P40，层拆分（#1028） | [报告](../docs/bench-results/2026-10-05-community-2x-p40/README.md) |
| V100 + P100 组合（#1079） | P100 作助手缓存，引擎 0.1.39 到 0.1.40 解码 +6-11% |