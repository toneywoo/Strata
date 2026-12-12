# NVFP4 路由专家

> 译自 [docs/NVFP4.md](../docs/NVFP4.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向运行、转换或测试路由专家为 NVFP4 的 Qwen3.8-Flash-Next 包的用户。它们需要一块
NVIDIA 卡。三个版本之间的选择见 [MODELS.md](MODELS.md#nvfp4)。

引擎可以服务路由专家为 NVFP4 的 Qwen3.8-Flash-Next，按 NVIDIA 的 ModelOpt 存它们的方式：
64 个值的块、E2M1 码、四个 UE4M3 子块缩放，外加每个专家与投影一个 FP32 `weight_scale_2`。
其他一切（注意力、GDN、共享专家、路由器、输出头）保持在原生路径已能读取的格式里。

## 快速开始

用 Terminal 选一个成品包。下面的手工转换需要源码检出。

```sh
strata launch --family nvfp4 --model NVFP4
```

| setup 与应用中的尺寸 | 名称 | 来源 |
| --- | --- | --- |
| `NVFP4` | NVFP4（Strata 的版本） | GPTQ 量化的包，`Maximilian228/Qwen3.8-Flash-Next-NVFP4-GPTQ-Strata` |
| `NVFP4-NVIDIA` | NVFP4（NVIDIA 的版本） | `nvidia/Qwen3.8-Flash-Next-NVFP4` 以同样方式量化路由专家（NVFP4、组 16；其他层 BF16、PLE 表 FP8、MTP 专家 FP8）。setup 以成品包 `Maximilian228/Qwen3.8-Flash-Next-NVIDIA-NVFP4-Strata` 提供它。 |
| `NVFP4-QAD` | NVFP4（NVIDIA，为 FP4 训练） | `nvidia/Qwen3.8-Flash-Next-FP4-Local`，在你的 PC 上转换（[下文](#nvidia-的-fp4-local-checkpoint)） |

三者都经 setup 随模型下载的原始模型读图文件读图
（[图像](#图像)）。除非另有说明，本页其他各节对三者都适用。当 RAM 低于 68 GB
专家加余量时，setup 以 RAM 预算模式运行包（`--resident-budget-gib`，RAM 减 17 GB，
与 Unsloth 的文件一样）。

## 手工获取模型

```sh
python terminal/tools/nvfp4_convert.py --model <ModelOpt NVFP4 checkpoint 目录> --outfile <model>.gguf
python terminal/tools/iq_pack.py --gguf <model>.gguf --out <包目录>
```

- `nvfp4_convert.py` 用引擎需要的类型策略运行 llama.cpp 自己的转换器
  （`third_party/llama.cpp`，setup 钉住的 commit）。专家无损重打包。
  `terminal/tools/nvfp4_verify.py` 逐位把它们与 checkpoint 比较，
  `terminal/tools/nvfp4_verify_gguf.py` 检查 GGUF。
  - 每个张量在转换时写入一个临时文件，所以转换需要约 3 GB RAM，以及 GGUF 两倍
    的空闲磁盘（Qwen3.8-Flash-Next 每个约 76 GB）。临时文件在 `--outfile` 旁边；
    `TMPDIR` 把它放到另一块盘。
  - BF16 内核读取的小投影（路由器、SSM 门、indexer、PLE 与 hyper-connection 投影）
    写为 BF16。
  - 一切原生提供的内容进 Q8_0：注意力、`ssm_out`、共享专家、输出头与 token
    嵌入。
  - 51.2e9 值的 PLE 表被留出去。
- `iq_pack.py` 为 NVFP4 GGUF 自己写 `experts.bin`。每个 blob 是 `[gate | up | down]` 加
  一个 16 字节尾部 `{s_gate, s_up, s_down, 0}`。GGUF 没有这些缩放的存放空间，所以
  引擎只从 `experts.bin` 读 NVFP4 专家。

像运行 IQ 包一样运行它，GGUF 作为它自己的稠密权重源，PLE 表来自某个 IQ GGUF 的 PLE
分片：

```sh
strata --pack <包目录> --native <model>.gguf --native-dense-gguf <model>.gguf \
       --ple-gguf <某个 IQ 模型的带 per_layer_token_embd 的分片> --mtp <mtp/rt> \
       --expert-profile terminal/data/expert-profile.bin --expert-cache auto --prefill auto --spec 4 ...
```

NVFP4 checkpoint 只改路由专家。因此原始模型的 PLE 表、MTP 层与专家 profile 照常工作。
转换已用 `jpezzulli/OrcaRouter-Qwen3.8-Flash-Next-Uncensored-ModelOpt-NVFP4` 端到端测过。
NVIDIA 的 checkpoint 走同一路径，但这里没有按下载原样运行过。

## 专家大小与 PCIe 份额

一个 NVFP4 专家 blob 是 2.76 MB，对比 IQ2_XS 的 1.51 MB。缓存装的专家少一半，一次未命中
在 PCIe 上花两倍的字节。因此 NVFP4 包的未命中专家 PCIe 份额是 0.25，不是通常的 0.55。
0.55 时拷贝内核占全部 GPU 内核时间的 40%（nsys、300-token 解码）。测量在
[History](#history--older-measurements)。

`STRATA_ROUTE_TAIL_SKIP` 对 NVFP4 专家是关的，因为它移动回答超过量化
本身（引擎自 0.1.44 起自己的规则；Strata 自 0.2.17 起对每个模型都设关）。
`STRATA_ROUTE_TAIL_SKIP=7` 打开它。

## 全局缩放去向何处

每个缩放乘它自己投影的 FP32 输出，如同 llama.cpp 应用 `.scale`：
`h = silu(s_gate * (G x)) * (s_up * (U x))`、`y = s_down * (D h)`。

缩放各约 1e-4。把 `s_down` 折进 up 在代数上相同，但它让 hidden 接近 1e-5。
hidden 随后被舍入到带 FP16 缩放的 Q8_0（CPU）或 q8_1（GPU）块，`amax / 127` 落进 FP16 的
次正规数深处。一个专家的输出曾偏差 2 到 12% 而不是 1.1%
（`nvfp4_avx512_parity --expert`）。FP16 提示词路径在它反量化后的 up 权重上有同样的问题
（约 1e-8）。任何将来的折叠都必须对照 FP16 的范围检查。

## 提示词路径精度

`STRATA_PREFILL_NVFP4` 挑选批量提示词路径如何乘专家：

| 模式 | 内核 | 激活 | 一次乘积对 FP64（`mmq_nvfp4_parity`） |
| --- | --- | --- | --- |
| `w4a8`（默认） | llama.cpp MMQ、int8 tensor core | q8_1、float 块缩放 | 0.53% |
| `w4a4` | llama.cpp MMQ、Blackwell FP4 MMA（仅 sm_120a） | NVFP4 | 8.6% |
| `w4a4x2` | Blackwell FP4 MMA | NVFP4 | 不在此表；首 token KL 在 [History](#history--older-measurements) |
| `fp16` | 反量化 + cuBLAS FP16 GEMM | FP16 | 参考 |

`src/prefill/mmq_nvfp4_w4a8.cu` 编译 mmq.cuh 的 int8 NVFP4 路径，Blackwell 的 FP4 MMA 对设备
代码与主机瓦片配置都隐藏，所以它在每个架构上相同。解码已经以这个精度相乘。
FP4 MMA 只存在于架构专属目标里，所以 `src/prefill/mmq_nvfp4_w4a4.cu`（FP4 x FP4 内核及其
FP4 激活量化器）是唯一用 `12x` 到 `12xa` 构建的单元（`strata_mmq_w4a4`）。引擎其余部分
保持给定的架构，也能在 sm_121 上运行。没有该单元镜像的卡（其他架构，或 120a 构建对 sm_121）
带一条说明回退到 `w4a8`。

> **Measured on：**对 `fp16` 的首 token KL 散度、8 条提示词（代码与散文、1K 到 8K token）。
> 硬件与 Strata 版本未记录。噪声底线是同一 `fp16` 路径切成 4096-token 块而不是 8192。

| 模式 | KL 平均 | KL 中位 | KL 最大 | Top-1 一致 | Prefill、4-8K 提示词 |
| --- | --- | --- | --- | --- | --- |
| 噪声底线 | 0.00023 | 0.00003 | 0.0016 | 8/8 | - |
| `w4a8` | 0.0018 | 0.0010 | 0.0096 | 8/8 | 2,503 tok/s |
| `w4a4` | 0.0080 | 0.0027 | 0.040 | 7/8 | 2,904 tok/s |
| `fp16` | 参考 | | | | 1,905 tok/s |

`w4a8` 是默认。它比 `w4a4` 离参考近 4.5 倍、速度是它的 86%，而且每个生成的 token
已经运行在这个精度上。必须精确读取提示词时选 `fp16`。

`STRATA_DUMP_MOE_INPUT` 配 `mmq_nvfp4_parity --real` 在真实提示词的行上测一次乘积：
第 20 层、它最忙的 12 个专家、max|x|/rms 中位 4、最多 9。

| 模式 | Gate/up 误差 | Down 误差（更重的 SwiGLU 尾部） |
| --- | ---: | ---: |
| `w4a8` | 0.46% | 0.90% |
| `w4a4` | 7.2% | 8.4% |
| `fp16` | 0.017% | 0.021% |

在 RTX 20 到 40 卡上，NVFP4 提示词乘积在 32K 时比 IQ3_S / IQ4_NL 的慢 1.35 到 1.6 倍，
因为 NVFP4 的 16 值缩放在每个 int8 步之后以 FP32 应用，只有 Blackwell 的 FP4 tensor core
避得开。

## CPU 专家

`engine/src/kernels/cpu/nvfp4_avx512.cpp` 以 512 位 lane 计算 CPU 池的 NVFP4 行。每个
64 值块为验证窗口的每个 token 解码一次：`vpdpbusd` 作用于 |E2M1| 码，符号移到激活上。
算术是 ggml-cpu 的 `ggml_vec_dot_nvfp4_q8_0`，float 加法顺序不同（最差 4.5e-7 相对，
`nvfp4_avx512_parity`）。`STRATA_NO_NVFP4_512=1` 回退到 ggml-cpu。

没有 AVX-512 的 CPU（Zen 1 到 3、Intel Core 第 4 到 10 与 12 到 14 代、Core Ultra、
Xeon E5 v3/v4）以 256 位 lane 运行同样的行（`engine/src/kernels/cpu/nvfp4_avx2.cpp`）：
逐步照搬 ggml 的 AVX2 算术，所以每行与 ggml-cpu 的逐位相等（`nvfp4_cpu_parity`，在
Ryzen 5 5600X、Ryzen 7 255 与 Core Ultra 7 265 上 1280x9 与 2560x9 行零差异）。
`STRATA_NO_NVFP4_256=1` 回退到 ggml-cpu。NVFP4 包是原生包（它的文件夹持有
`native_experts.txt`），所以引擎在这样的 CPU 上启动。AVX-512 要求只属于规范的 Q2_0 包；
没有 `native_experts.txt` 的 `--pack` 文件夹被读作那种包，引擎在拒绝之前说明。

> **Measured on：**一个专家的 gate+up（2560 的 1280 行、缓存常驻）、AVX-512 CPU，Strata
> 版本未记录。池本身受 DRAM 限制。

| Token | ggml-cpu | AVX-512 | 加速 |
| --- | --- | --- | --- |
| 1 | 0.102 ms | 0.058 ms | 1.76x |
| 4 | 0.410 ms | 0.125 ms | 3.29x |
| 7 | 0.719 ms | 0.196 ms | 3.66x |

> **Measured on：**按 DRAM 计的池（`nvfp4_avx512_parity --bw THREADS TOKENS`：1536 个专家、
> 4.2 GB），读取权重的 GB/s。Tokens 是一个专家在一个验证窗口里服务的 token 数
> （解码中 1 到 2）。

| CPU（线程） | 内核 | 1 线程、1 tok | 全核、1 tok | 2 tok | 4 tok |
| --- | --- | --- | --- | --- | --- |
| Ryzen 7 255、Zen 4 (8) | AVX-512 | 15.4 | 58.6 | 57.6 | 47.7 |
| | AVX2 行 | 13.9 | 58.9 | 58.1 | 42.1 |
| | ggml-cpu | 12.6 | 58.7 | 44.8 | 22.4 |
| Ryzen 5 5600X、Zen 3、DDR4-3200 (6) | AVX2 行 | 12.1 | 42.2 | 41.5 | 30.1 |
| | ggml-cpu | 10.4 | 42.9 | 30.9 | 15.5 |
| Core Ultra 7 265、DDR5-5600 (20) | AVX2 行 | 16.0 | 74.2 | 73.0 | 60.6 |
| | ggml-cpu | 10.3 | 74.1 | 62.7 | 37.1 |

没有 AVX-512 时一个核读得慢约 10%（13.9 对 15.4 GB/s）。读 DRAM 的池在每窗口两个 token
以内以相同时率运行，四个 token 时低约 12%。决定的是 CPU 的内存，不是它的向量宽度。

## 图像

这些包把 Qwen 的视觉塔保持未量化，所以原始的图像编码器为它们读图（`--vision`；
strata-vision 打开稠密 GGUF 取词表）。图片默认开启。setup 与应用在显存低于 24 GB 时选
CPU 阅读器、24 GB 起选 GPU 阅读器（`--vision cpu` 与 `--vision gpu` 更改它）。GPU 上的
编码器占约 1.1 GiB 显存。

## 其他 GPU

只有可选的 `w4a4` 需要 Blackwell。默认的 `w4a8` 是 ggml 的 int8 MMQ（sm_75 及以上），
解码用引擎自己的 q8_1 内核，它以软件解码 UE4M3/E2M1。引擎为 sm_75/86/89 以 PTX 构建，
并在一张 RTX 5090 上运行、由主机应答成那一代。在这些构建上 `mmq_nvfp4_parity` 与
`nvfp4_expert_gpu_parity` 给出与 sm_120 相同的结果。

HIP：解码内核不用任何 CUDA 专属内建函数。NVFP4 MMQ 实例与 W4A8 单元是 CUDA 专属的且有
守卫（`GGML_USE_HIP`）。两者都没有为 HIP 构建。setup 不在 AMD 与 Intel 上提供 NVFP4 包。

## 测试

- `nvfp4_expert_gpu_parity`：解码内核对 ggml 的参考。
- `nvfp4_avx512_parity`：CPU 行对 ggml-cpu（`--expert`：整个一个专家）。
- `mmq_nvfp4_parity`：提示词路径的乘积对 FP64（`--real`：`STRATA_DUMP_MOE_INPUT` dump 的
  行）。
- `terminal/tools/nvfp4_verify.py` 与 `terminal/tools/nvfp4_verify_gguf.py`：转换，逐位。

## NVIDIA 的 FP4-Local checkpoint

`nvidia/Qwen3.8-Flash-Next-FP4-Local`（setup 尺寸 **NVFP4-QAD**）是 NVIDIA 自己重训练的
4-bit 模型：ModelOpt 0.47 safetensors，专家经量化感知蒸馏重训练。Strata 经在用户 PC 上
转换它来读取。NVIDIA 的权重不重新分发（许可证：NVIDIA Open Model Agreement 与
Qwen Community License 1.0）。

checkpoint 里有什么，以及 `terminal/tools/nvfp4_local_pack.py` 拿它做什么：

| checkpoint 里 | 变成 |
| --- | --- |
| 路由专家：NVFP4（E2M1、每 16 一个 E4M3 缩放、每张量一个 F32 缩放）；缩放按 NVIDIA 的 "CSF" 形式存放（`.nvfp4_csf_fixed` U8 + `.nvfp4_csf_exceptions` U32） | 缩放到普通的 E4M3 矩阵被解码（逐字节精确；该格式是 vLLM 加载器记载的那个），然后像每个其他 NVFP4 包一样精确重打包：`experts.bin` 带同样的 36 字节超块与 16 字节缩放尾部。已核对：304 个完整专家与整个 `experts.bin`（SHA-256）等于走完整 GGUF 的路径。 |
| 注意力、GDN 投影、共享专家、indexer：MXFP8（E4M3 值、每 32 一个 E8M0 缩放） | 精确反量化，然后 Q8_0（同样的 32 值块；在 MXFP8 自身约 3% 之上 +0.6% RMS），或 BF16 内核读取的小投影用 BF16。 |
| N-gram（PLE）表、26.8 GiB：160 个值的 NVFP4 行 | 一个 90 字节行的单张量 GGUF（80 B 码 + 10 个 E4M3 缩放、表一个 F32），由 `ngram.cpp` 中的 PLE 格式 `NVFP4`（`strata.ple.format = nvfp4x16`）读取；行大小与 IQ4_NL 相同。 |
| MTP 头：NVFP4 专家、其余 BF16 | 用 `mtp_pack.py` / `mtp_rt.py` 构建的 Q2_0 草稿层（225 个测试请求上 88.7% 的草稿被接受）。 |
| 视觉塔 | 不转换。图片由原始模型的读图文件读（setup 下载的共享 `mmproj` 文件）；稠密 GGUF 提供词表。 |

`python terminal/tools/nvfp4_local_pack.py prepare --model <checkpoint> --out <目录>` 运行
每一步（setup 会做这些）：n-gram 表、稠密 GGUF（无专家）、包（专家直接从 checkpoint 写）
与草稿层。它需要约 110 GB 空闲磁盘，外加 102 GB 下载（之后可删）。在文件位于 NVMe 的
Threadripper PRO 上花了约 12 分钟。

> **Measured on：**RTX PRO 5000 72 GB（Blackwell）、128K 上下文、int8 KV、每个专家在显存里
> （`terminal/tools/strata_bench.py`）。Strata 版本未记录。

| 测量 | 结果 |
| --- | --- |
| 解码（聊天回答的中位数） | 159 tok/s (137 到 216) |
| 提示词、4K / 16K / 32K | 3,981 / 4,813 / 4,916 tok/s（32K 首 token：6.6 秒） |
| Agent 会话 | 151 tok/s |
| 内存 | 72 GB 显存之外 69 GB RAM |

质量（`terminal/tools/quant_quality.py`、set v1、对 Unsloth 的 Q8_0）：top-1 90.5%、平均 KL
0.085、困惑度 3.95（Q8_0：4.05）。这是一个重训练的模型，所以它到原始 Q8_0 的距离包含真实的
权重变化，不只是舍入。

## History / older measurements

### fork 作者的测量

> **Measured on：**Windows 11、RTX 5090 (32 GB)、Ryzen 9 9950X3D、128 GB DDR5-5600、64K
> 上下文、int8 K/V、`--vram-reserve-mib 1500`、fork 作者的引擎。

| | NVFP4 包 | IQ2_XS、同一引擎 |
| --- | ---: | ---: |
| RAM 中的专家 | 63.3 GiB | 33.0 GiB |
| 专家缓存槽 | 约 8,350 | 约 17,300 |
| 解码、400-token 回答 | 114 到 116 tok/s | 132 到 139 tok/s |
| 一条 32K 提示词 | 3,900 tok/s | 5,600 tok/s |

262K 上下文下的 PCIe 份额扫描（解码 tok/s）：

| PCIe 份额 | 短提示词 | 32K 提示词 |
| --- | ---: | ---: |
| 0.55 | 103 | 105 |
| 0.40 | 110 | 117 |
| 0.25 | 117 | 124 |
| 0.10 | 112 | 118 |

### 在 Strata 中测得（2026-10-13）

> **Measured on：**成品 GPTQ 包（`--family nvfp4 --model NVFP4`）、Strata 0.1.44 时代。质量在
> 一台 RTX 3060 机器上用 `terminal/tools/quant_quality.py`：代码、文档、英文、其他语言与一份
> agent 记录的 4,995 个教师强制位置，对 Unsloth 的 Q8_0。

| | 与 Q8_0 相同 top token | 平均 KL | KL p99 |
| --- | ---: | ---: | ---: |
| NVFP4 GPTQ、专家在 CPU 上 | 92.09% | 0.070 | 1.12 |
| NVFP4 GPTQ、1,500 个专家在 GPU 上 | 91.79% | 0.069 | 1.07 |
| 同样的带 `STRATA_ROUTE_TAIL_SKIP=7` | 88.59% | 0.118 | 1.76 |
| NVFP4 GPTQ 用 GSQ-RCO IQ4_NL n-gram 表代替 FP8 的 | 92.15% | 0.069 | 1.07 |
| 作对比，Unsloth UD-Q5_K_XL | 94.55% | 0.038 | 0.64 |
| Unsloth UD-Q4_K_XL | 93.09% | 0.056 | - |
| Unsloth UD-IQ4_XS | 88.91% | 0.101 | 1.60 |
| GSQ-RCO IQ3_S | 87.69% | 0.144 | 1.98 |

`STRATA_ROUTE_TAIL_SKIP=7` 在 RTX 3060 上给解码 +7 到 25%，在 RTX 5070（64 GB）上
+47 到 55%。

> **Measured on：**解码专家（`nvfp4_decode_bench`、每次调用 64 个不同的专家），括号内为卡
> DRAM 带宽的份额。

| 每专家 token 数 | RTX 5070 | RTX 3060 | Tesla P100 |
| --- | ---: | ---: | ---: |
| 1 | 0.294 ms (89%) | 0.554 ms (89%) | 0.910 ms |
| 2 | 0.298 ms (88%) | 0.596 ms | 1.247 ms |
| 4 | 0.335 ms (79%) | 0.766 ms | 1.954 ms |

每个权重为验证窗口的全部 token 解码一次，结果逐位相同。内核工作之前，RTX 3060 在 4 个
token 时花 2.26 ms。

> **Measured on：**RTX 5070 上的提示词专家（`mmq_expert_bench`、一次启动 16 个专家、每个
> 625 行、gate/up + down）；24 条 1.5K 到 8K token 提示词上对精确 FP16 路径的首 token KL。

| 模式 | 时间 | 首 token KL |
| --- | ---: | ---: |
| `w4a8`（默认） | 1.52 ms | 0.0068 |
| `w4a4x2`（`STRATA_PREFILL_NVFP4=w4a4x2`） | 1.13 ms | 0.0056 |
| `w4a4x2` 且 down 也走（`STRATA_PREFILL_X2_MIN_K=640`） | 0.995 ms | 0.0044 |
| UD-IQ4_XS 的专家 | 1.20 ms | - |

在 64 GB 的 PC 上提示词等的是从 SSD 读的专家，所以各模式在那里给出相同的提示词速度。
`w4a8` 保持默认，直到一台 96 GB 或更大的 RTX 50 PC 实测其他模式。

> **Measured on：**RTX 5070 与 RTX 3060、NVFP4 包的图像对 IQ3_XXS 在同一图片上的回答
> （图中读一个数、两个形状及其颜色与边数）。

回答匹配。3060 在 8K 上下文下带图像时缓存持有 1,293 个专家（GPU 编码器），对不带图像的
1,734 个。

映射专家（`--mmap-experts`）在 64 GB Windows PC 上填满了 RAM，这就是 setup 在 RAM 需求
以下使用 RAM 预算模式的原因。