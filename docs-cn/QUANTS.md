# Unsloth 的 K-quant 与 Q8_0：格式、内核与质量

> 译自 [docs/QUANTS.md](../docs/QUANTS.md)｜基线 commit `233fe3b3`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

本页覆盖 Qwen3.8-Flash-Next 的 Unsloth 文件（[unsloth/Qwen3.8-Flash-Next-GGUF](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF)，
revision `38bb39e`；仓库头部 `766911a` 有逐字节相同的文件）：每个文件在每层存什么、
Strata 的哪些内核在哪种硬件上运行那些格式，以及每个文件离 Q8_0 参考有多近。setup 与逐文件
细节：[UD-Q4_K_XL](UNSLOTH_Q4.md)、[UD-Q6_K_XL](UNSLOTH_Q6.md)、
[MODELS.md](MODELS.md)。**Qwen4-35B-A3B** GGUF 构建——包括 ISTA-DASLab 的 GSQ-RCO K 构建（`Q3_K_XXS`、`Q3_K`、`Q3_K_XL`、`Q4_K_S`）与 Unsloth 的完整 `UD-*` / `Q8_0` 目录——见 [QWEN4_35B.md](QWEN4_35B.md)。

## 每个文件存什么

仅用 `terminal/tools/quant_formats.py --hf unsloth/Qwen3.8-Flash-Next-GGUF 38bb39ee... <dir>` 从
GGUF 头读出（HTTP 范围请求，不下载别的；本地分片：`terminal/tools/quant_formats.py <分片通配>`）。

路由专家（gate、up、down；每层 512 个、每 token 用 10 个）是文件之间不同的地方：

| 文件 | 下载 | 路由 gate / up | 路由 down | 路由专家 | 每 token（10 专家 x 48 层） |
|---|---:|---|---|---:|---:|
| UD-IQ4_XS | 93.7 GB | IQ3_S（第 2 层 IQ4_XS） | IQ4_NL（层 2、4、30、46、47 Q8_0） | 55.4 GiB | 1.16 GB |
| UD-Q4_K_XL | 111.3 GB | Q4_K（第 2 层 Q5_K） | Q5_1（层 2、4、30、46、47 Q8_0） | 71.7 GiB | 1.50 GB |
| UD-Q5_K_XL | 158.3 GB | Q5_K（第 2 层 Q6_K） | Q8_0 | 91.6 GiB | 1.92 GB |
| UD-Q6_K_XL | 169.2 GB | Q6_K（第 2 层 Q8_0） | Q8_0 | 101.7 GiB | 2.13 GB |
| Q8_0 | 188.2 GB | Q8_0 | Q8_0 | 119.5 GiB | 2.51 GB |

其他一切在五个文件中都相同：注意力、SSM、hyper-connection 与共享专家投影、
PLE key/value 与 token 嵌入是 Q8_0（小向量、norm 与路由器 F32；QSA indexer BF16），
输出头是 Q8_0（UD-IQ4_XS 中 Q6_K）。PLE 表（`per_layer_token_embd`）在 UD-IQ4_XS
与 UD-Q4_K_XL 中是 IQ4_NL（26.8 GiB），在 UD-Q5_K_XL、UD-Q6_K_XL 与 Q8_0 中是
Q8_0（50.7 GiB）。GPU 每个验证窗口读一次的稠密部分在每个文件里约 4.8 GB。

UD-Q5_K_XL、UD-Q6_K_XL 与 Q8_0 的分片 2（输出头）与 3（PLE 表）逐字节相同
（同一 SHA-256），所以有其中之一的 PC 可以链接那两个分片而不必重新下载。

## 每种格式与后端的内核

| 格式（角色） | CUDA 解码（分组专家） | CUDA 提示词 | CPU 池 | AMD (HIP) 解码 | AMD 提示词 | Intel (SYCL) 解码 | Intel 提示词 |
|---|---|---|---|---|---|---|---|
| Q4_K (gate/up) | 是 | FP16 路径；`STRATA_MMQ_KQ=1` 时 MMQ；UD-Q4_K_XL 的专家（Q4_K 或 Q5_K gate/up 配 Q5_1 或 Q8_0 down）在 RTX A6000、RTX 3090 与 RTX PRO 5000 级卡上由 Strata 自己的内核读取，在 RTX A4000 与 RTX 5070 级卡上对 Strata stage 的启动亦然，在 DGX Spark 上亦然（它的默认表设了开关）；`STRATA_PF_FUSED_KQ=0` 交还 MMQ | ggml AVX2 点积；多 token AVX2（`STRATA_KQ256=1`） | 是（CUDA 布局；`STRATA_EXPERT_V2K=1` 逐位） | FP16 路径；`STRATA_MMQ_KQ=1` 时 MMQ；gfx11 融合（`STRATA_PF_FUSED_KQ=1`） | 内核已构建，未用这些文件运行 | FP16 路径 |
| Q5_K (gate/up) | 是 | 同 Q4_K | ggml AVX2 点积 | 同 Q4_K | 同 Q4_K | 内核已构建，未用这些文件运行 | FP16 路径 |
| Q6_K (gate/up) | 是（自本次改动；此前为 `-DSTRATA_Q6K_EXPERTS=ON`） | FP16 路径；`STRATA_MMQ_KQ=1` 时 MMQ | ggml AVX2 点积 | 是（CUDA 布局） | FP16 路径；`STRATA_MMQ_KQ=1` 时 MMQ | 内核已构建，未用这些文件运行 | FP16 路径 |
| Q5_1 (down) | 是 | 同 Q4_K | ggml AVX2 点积；多 token AVX2（`STRATA_KQ256=1`） | 是（CUDA 布局；V2K） | 同 Q4_K | 内核已构建，未用这些文件运行 | FP16 路径 |
| Q8_0 (gate/up、down) | 是 | MMQ | ggml AVX2 点积；多 token AVX2 down（`STRATA_KQ256=1`） | 是（CUDA 布局；V2K down） | MMQ | 内核已构建，未用这些文件运行 | FP16 路径 |

- "FP16 路径"：提示词的专家反量化到 FP16、由 BLAS 库相乘。它对上面每种格式都有效，
  但把每个专家按约 10 MB 的 FP16 读取。
- **格式不用就不花成本。**引擎启动时加载它自己二进制的每个内核（这样之后、提示词中途
  没有内核需要显存），这就是为什么模型没有的格式的内核过去会从每个模型扣专家
  槽。Q6_K 专家内核现在是每个构建的一部分：每个分组内核多一个实例、
  sm_60 代码 +19 KB，实测专家缓存槽数不变（IQ3_XXS：P100 上 6,028 槽，R9700 上
  15,878 与 1,980）。Q4_K、Q5_K、Q5_1 与 Q6_K 专家在其覆盖到某层的地方用 Strata 的融合
  提示词内核，其余地方用 FP16 路径。0.2.16 移除了单独的 K-quant 库
  （`libstrata_kq.so` / `strata_kq.dll`）。
- `STRATA_MMQ_KQ=1` 是选择性开启的，因为 MMQ 对提示词乘积的舍入与 FP16 路径不同
  （输出在舍入层面有差异）；它的速度与 KL 在成为默认之前先实测。

## 质量：量尺

`terminal/tools/quant_quality.py` 在一个固定的文本集上对 Q8_0 给量化打分
（`terminal/data/quant_quality/v1`：代码、文档、英文散文、德/法/日/中、一份 agent 记录；
`set.ids.json` 中 5 x 1,000 token）。每个 token 经解码窗口读取（教师强制），专家在 CPU 上
（一个显存槽）、无专家自适应、无 PCIe 份额、无 route tail skip、FP16 K/V；每个位置引擎写出
文本下一个 token 的对数概率与它最可能的 64 个 token（`STRATA_LOGPOS`、
`STRATA_LOGPOS_TOPK=64`）。Top-1 一致：与 Q8_0 相同的最可能 token。KL：Q8_0 的 64 个最可能
token 上的 KL(Q8_0 || 量化)。

```sh
python terminal/tools/quant_quality.py run --config strata-<quant>.json --out <quant>.tsv
python terminal/tools/quant_quality.py compare q8_0.tsv <quant>.tsv --segments
```

在 AMD 机器上测得（EPYC 7452、R9700、HIP、引擎 0601072d；4,995 个位置；Q8_0 对自己在第二次
运行中：逐字节相同的行）：

| 量化 | 与 Q8_0 相同 top token | 平均 KL | KL p99 | 困惑度 (Q8_0: 4.052) |
|---|---:|---:|---:|---:|
| UD-Q6_K_XL | 94.61% | 0.033 | 0.494 | 4.020 |
| UD-Q5_K_XL | 94.55% | 0.038 | 0.636 | 4.024 |
| UD-Q4_K_XL | 93.09% | 0.056 | 0.829 | 4.068 |
| UD-IQ4_XS | 88.91% | 0.101 | 1.596 | 4.120 |
| IQ3_S | 87.69% | 0.144 | 1.975 | 4.097 |
| IQ3_XXS | 84.46% | 0.202 | 2.433 | 4.119 |
| Q2_0 | 80.60% | 0.315 | 3.643 | 4.475 |

同一文件在另一个后端上不是相同的回答：RTX A4000（CUDA、62 GB PC 的 RAM
预算模式）上的 UD-Q4_K_XL 对 R9700 上的 UD-Q4_K_XL 是 94.5% 相同 top token
（KL 0.038），多为接近平局。

**提示词路径：**`terminal/tools/quant_quality.py prompt` / `pcompare` 以同样方式给批量提示词
路径打分（集合中 20 条 256-1,000 token 的提示词、下一 token 分布的全词表 KL 对 Q8_0 的）：
上面每个量化在全部 20 条提示词后都选 Q8_0 的 top token。R9700 上 K-quant 的 MMQ 内核
（`STRATA_MMQ_KQ=1`）对 FP16 路径：UD-Q4_K_XL 平均 KL 0.095 / 中位 0.0027（FP16：
0.081 / 0.0047），UD-Q5_K_XL 0.038 / 0.00055（FP16：0.025 / 0.0016），UD-Q6_K_XL
0.028 / 0.00029（FP16：0.029 / 0.00069）——中位数处处更好、Q4/Q5 的平均更差
（少数几条提示词），所以它保持选择性开启。

## 速度与上界

在 AMD 机器上测得：一块 Radeon AI PRO R9700（32 GB，限 225 W）、EPYC 7452（32 核、
DDR4-2400 八通道：`rdbw` 32 线程读 106 GB/s）、每个专家在 RAM（setup 下面的新规则）、
`--expert-cache auto`、40K 上下文、8-bit K/V、MTP 草稿；`rbench.py` 的用例、两个请求中的
第二个；这台机器上提示词速度在各次运行之间最多差 2 倍（给出范围）。

| 文件 | 短故事 (tok/s) | 代码 (tok/s) | 一份 6K 文档之后 | 提示词 32K (tok/s) | llama.cpp 8bb3cf0d2（同卡，`-ngl 99 --n-cpu-moe 38-48`）：解码 / 提示词 4K |
|---|---:|---:|---:|---:|---:|
| IQ3_S（作对比） | 75 | 95 | 77 | 1,555 | - |
| UD-Q4_K_XL | 63-64 | 85-88 | 70-72 | 1,110-1,320 | 18-20 / 198-257 |
| UD-Q5_K_XL | 57-60 | 81-83 | 62 | 810-1,260 | 17-18 / 226-270 |
| UD-Q6_K_XL | 54 | 76 | 61 | 1,020 | - |
| Q8_0 | 53-57 | 66-74 | 54-55 | 1,230-1,300 | 16-18 / 186-225 |

**一个解码窗口花在哪**（`STRATA_DECODE_TIMING=1 STRATA_VERIFY_PROFILE=1`、UD-Q4_K_XL、短故事、
每窗口 2.0 个 token、每窗口 34.3 ms）：窗口必须读取内容的带宽上界约 12.5 ms——显存里的路由
专家（644 GB/s 下约 2.7 GB：上界 4.2 ms、实测 6.0）、稠密 Q8_0 投影（2.84 GB：上界 4.4 ms、
实测 7.2）、hyper-connections（0.67 GB：上界 1.0 ms、实测 4.0）、路由器与共享专家（0.5 GB：
上界 0.8 ms、实测 3.7）、输出头（上界 1.05、实测 1.26）、按 RAM 带宽并行的 CPU 池专家
（1.2 ms），外加 MTP 草稿（实测 5.8 ms）。每个文件的解码都跑在那个上界的约 35-40%，IQ3_S
包括在内：各格式自己的内核接近它们的带宽（显存常驻专家约 70%、CPU 池为 RAM 带宽的 84-97%、
输出头 83%）；其余是小内核与草稿的每窗口延迟，对每个模型都一样。

CPU 池的专家行（`kq_cpu_bench`，引擎自己的调用、T 个线程跑 4 GB 专家）：

| 组合 | EPYC 7452、32 线程、每专家 1 token | 3 token | Ryzen 5600X、6 线程、1 token | 3 token | Xeon E5-2643 v3、12 线程、1 token | 3 token |
|---|---:|---:|---:|---:|---:|---:|
| Q4_K / Q5_1 | RAM 带宽的 97% | 80% | 100% | 85% | 94% | 36% |
| Q5_K / Q8_0 | 97% | 89% | 100% | 95% | 98% | 47% |
| Q6_K / Q8_0 | 97% | 93% | 100% | 100% | 99% | 63% |
| Q8_0 / Q8_0 | 96% | 90% | 100% | 100% | 99% | 64% |

每专家一个 token（解码的大头）在三台机器上都在 RAM 上界；较旧的 CPU 在每专家
多个 token 时落后（ggml 的点积每 token 解码一次权重；`STRATA_KQ256=1`，逐位精确，
在 3-4 个 token 时给 Q4_K 省 11-20%）。

**稠密 Q8_0 GEMV**（`q8_gemv_bench`，引擎的形状、2-4 列）：实测更快的地方每块一行、
与两块相同的位（R9700：2560 -> 10240 / 6144 / 12288 从 51-80% 提升到 644 GB/s 的 76-86%；
RTX A4000：+1-4%，且 6144 -> 2560 在 6 列时 70% -> 76%）。UD-Q4_K_XL 解码在 R9700 上
+1.0-2.7%，文本相同。

**带 RAM 预算的 NVIDIA**（RTX A4000 16 GB、Xeon E5-2643 v3、62 GB：UD-Q4_K_XL 的 39 GiB
专家在 RAM、其余从 2.1 GB/s 的 NVMe SSD 读取）：14-20 token/秒、4K 提示词 134-144 token/秒，
受 SSD 限制；同一 PC 与文件上的 llama.cpp 为 14.8-16.5 / 117-123。
`STRATA_PROMPT_DIRECT=1`（Linux、选择性开启）在解码保持文件缓存的同时无缓冲地读
提示词路径的专家：相同的输出（固定 flag 下 6 条提示词全同）、4K 提示词 152 -> 315 token/秒、
20K 提示词 217 -> 500、解码 +2-15%（5 个交错对、每次运行前丢弃页缓存）。在文件缓存余量更大的
第二台 PC 上（R9700 机器限 64 GB）结果好坏参半：一份 6K 文档的提示词 +8%、4K 提示词 -15%、
文档之后的回答 -38%，因为有缓冲的读取曾把文档的专家留在文件缓存里。所以它保持选择性开启。
全部无缓冲地读取（`STRATA_UNBUFFERED_LOAD=1`）也让提示词翻倍，但解码损失 9-13%；更大的或更小的
RAM 预算、更多抓取线程、更深的预读或更宽的前瞻都
没有用。

**多块卡**（R9700 机器、每个专家在 RAM、层拆分、各 2 次运行）：UD-Q4_K_XL 在 1 / 2 / 3 / 4
块卡上短故事写 63 / 64 / 55 / 52 token/秒、代码 88 / 96 / 123 / 96，32K 提示词读
1,110 / 1,275 / 1,987 / 2,381 token/秒；UD-Q5_K_XL 57 / 60 / 62 / 46 与 83 / 94 / 101 / 89，
提示词 1,264 / 1,177 / 1,767 / 2,067。llama.cpp 在 3 / 4 块卡上：UD-Q4_K_XL 为
24.5 / 28.2 token/秒与 497 / 800（4K 提示词）。更多的卡读提示词更快；对短回答，拆分
每阶段的代价超过它留在显存里的专家，因为一块每专家都在 RAM 的卡已经很快
（`--pipeline-windows 0` 在 3-4 块卡上帮助短回答、x1.3，代价是代码
-6-20%）。

**每个专家在 RAM 对旧的 RAM 预算**（setup 的新规则、R9700 机器、UD-Q4_K_XL、5 个交错对、
旧配置的 `--resident-budget-gib 71` 持有从 GGUF 原地读取的同样专家）：解码 x1.34-1.40
（短故事 39.5 -> 53.3 tok/s、代码 60.1 -> 80.4、6K 文档之后 49.0 -> 68.8、各 5/5），
提示词 4K x2.07、6K x1.58、32K x1.03。

**route tail skip**（`STRATA_ROUTE_TAIL_SKIP=7`：一个窗口的每 token 路由中排名 7 及以下的
未命中专家被跳过；0.1.42 到 0.1.62 的引擎默认、Strata 自 0.2.17 起默认关）对这些文件的
代价比 2-3-bit 包更大：每个专家在 RAM 时（R9700、auto 缓存）UD-Q4_K_XL 对 Q8_0 的量尺 KL
从 0.056 升到 0.086，RAM 预算模式（A4000、1,500 个 GPU 槽）从 0.053 升到 0.115，
解码在 RAM 中 +4-10%、预算模式中 +26-67%（各 5 对）。在 RTX 5090 上（UD-Q4_K_XL、
12,288 个强制 token 位置、对精确路由的 KL）每个专家在 RAM 时为 0.01260、
`--resident-budget-gib 40` 时为 0.01331，解码 x1.29 与 x1.24
（[DETAILS.md](../docs/DETAILS.md#route-tail-skip-strata_route_tail_skip-off-by-default-since-0217)）。
配置 `"env"` 里的 `STRATA_ROUTE_TAIL_SKIP=7` 打开它；`STRATA_ROUTE_TAIL_SKIP=0` 是默认。

**NVIDIA 上的 hyper-connections：**包里 `--compat-bf16` 的 Q8_0 HC 投影副本把它们舍入到
BF16（字节也翻倍）。对以 Q8_0 携带它们的文件（Unsloth 的 UD 文件），引擎在 NVIDIA 上
默认读文件自己的 Q8_0；`STRATA_HC_Q8=0` 恢复 BF16 读取。A4000 上 UD-Q4_K_XL 于是更接近
Q8_0（量尺 KL 0.0562 -> 0.0526、p99 0.925 -> 0.716），也更接近同一文件在
AMD 上（KL 0.038 -> 0.033）。

## 图像

每个 Unsloth 文件都用模型自己的编码器读图：setup 的
`mmproj-Qwen3.8-Flash-Next-BF16.gguf`（来自 ISTA-DASLab 的仓库）与 Unsloth 的
`mmproj-BF16.gguf` 有逐字节相同的 334 个张量。用一张测试图片（一行文字与三个彩色形状）、
经 `/v1/chat/completions` 的两个问题端到端运行：RTX A4000 带 GPU 编码器（UD-Q4_K_XL、
IQ3_XXS）与 R9700 带 CPU 编码器（UD-Q4_K_XL、UD-Q5_K_XL、IQ3_XXS），每个回答都对文字与
三个形状给出正确结果，llama.cpp 的 `mtmd-cli` 在同一 GGUF 与 mmproj 上亦然。GPU 编码器
留下约 1.3 GB 空闲显存（16 GB 上的 UD-Q4_K_XL：2,331 个专家槽而不是 2,741）；CPU
编码器不占。setup 对这些文件在 16 GB 或更大的 NVIDIA 卡上默认开图像，在每个专家
留在 RAM 的 AMD 上亦然（Linux、CPU 编码器）。