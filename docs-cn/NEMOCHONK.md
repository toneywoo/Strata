# Mistral 5 NemoChonk（`strata-nemochonk`）

> 译自 [docs/NEMOCHONK.md](../docs/NEMOCHONK.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-21 译｜[索引与约定](INDEX.md)

## 一块 NVIDIA GPU 上的并发文本请求

使用支持并发请求的、版本匹配的服务器与 CUDA ncx 引擎。默认是一个请求。
要让四个客户端同时生成，在应用里选择**并发请求**，或者用已安装的 NemoChonk 包
配合 `--parallel 4`。其他选项是 1、2 与 3。装好 Ultra 包并选中兼容的引擎后，运行

```sh
strata launch --family nemochonk --model Ultra --parallel 4
```

每个槽有自己的上下文与采样状态。更长的上下文要预留更多 GPU 内存。
并发请求在 GPU 上增长它们的键值缓存。需要 `--no-kv-grow` 或正的 `--kv-resident`
设置时就用一个请求。
当一次读取在其它回答解码的同时越过 4,096 token 检查点时，活跃回答
通常以至多 512 token 的块之间推进。没有其它活跃解码器的单独读取
可以借专家缓存的空间、以至多 4,096 token 的检查点窗口推进，
更短的轮次可以用与单请求相同的 prefill 窗口。
若有槽空闲，等待中的提示词可以在块边界开始，条件是它需要的读取量至多是
当前提示词剩余量的一半。缓存的对话只计它的新 token。
长提示词从停下处恢复。它在读完之前最多让出两次。
图片请求等所有文本槽结束，然后单独运行。

每个活跃回答通常在块之间得到一步。想试两步或四步，设
`NCX_BATCH_BURST=2` 或 `NCX_BATCH_BURST=4`。这可能推迟长提示词。引擎
在步与步之间检查让出或取消，超过 32 ms 不再启动额外的步。

多槽且视觉关着时，引擎通常保留至多 512 行的工作区。
加载视觉包不改变卡的常规大小，因为图片请求直接使用那个工作区。
显式的 `--tmax` 或 `NCX_TMAX` 仍设定大小，受内存限制约束。
对于能进行到下一个检查点为止的轮次，或没有活跃解码器的长读取，
引擎可以借专家缓存的空间、以至多 4,096 token 的窗口读取。这
避免了可能改变生成文本的额外拆分，并让单独的提示词保持快。当其它
槽在解码时，长读取回落到 512 token 的块。设 `NCX_PP_CHUNK=512` 限制
这些停顿，或设 `NCX_PP_CHUNK=4096` 让并发长读取也允许更大的窗口。
更大的窗口可能推迟其它请求。引擎在运行其它槽之前归还空间。
不同的内存限制与 prefill 边界仍可能产生不同的回答。

在不同长度的提示词里比较同一前缀时，在 NVIDIA Ampere 或更新的 GPU 上设
`NCX_PREFILL_NO_SPLIT_K=1`。两次运行都要设。
这使 BF16 prefill 期间每个 cuBLASLt 点积保持单次归约。
提示词长度变化时，拆分求和可能改变舍入。该选项适用于
单请求与并发请求，也适用于 `ncx golden`。八行或更少的内核
保持不变。
该选项默认关。它可能改变生成文本，且不保证在不同块边界、GPU 型号或
CUDA 版本之间结果相同。

两个或更多槽时，ncx 关掉投机解码，对话停放默认关。
传递 `--conversation-cache-mib N` 可选装独立槽后面的共享主机 RAM 对话缓存。
当一个槽被逐出或被另一个提示词替换时，ncx 把它的 KV 与检查点状态
停放在主机 RAM，之后匹配时经 PCIe 恢复到任何槽上。
一个槽可以复用它自己的先前前缀，即使下一轮省略了空的思考块。
该检查点在 Nano 上每槽用约 27 MiB 系统内存。
选一个槽可保持起草与自动停放可用。
该设置适用于带虚拟内存支持的单个 CUDA GPU 上的 ncx 包。
其它 NemoChonk 后端与多 GPU 运行仍用一个请求。

在 CUDA 与 HIP 上，用 `--kv bf16`、`--kv q8_0` 或 `--kv q4_0` 选缓存格式。
不设它就让引擎选。内存计划在所有格式里都包含 indexer 键。
在带虚拟内存支持的 CUDA 上，卡随提示词增长按块映射内存。
取消一次读取会释放它的块。有压力时引擎先把尾部热专家借出
降到 75% 下限，让缓存的上下文留在内存里，需要更多空间时再释放
最近最少使用的空闲槽，并把多释放的内存归还热专家
池。它保留活跃与暂停的请求。

要诊断采样，启动前设 `NCX_BATCH_SAMPLE=0`，让采样 token
一次一个请求地选择。贪心解码仍一起选 token。`NCX_GDP_FUSE=0`
控制单流递推。批处理 CUDA 解码总是用融合
递推，这样每一行更新自己槽的状态。

## 引擎概览

面向 Mistral 5 NemoChonk 架构的 Strata 原生多 SM CUDA + 跨 ISA CPU 推理引擎，加载 Hugging Face 分片 safetensors（`params.json`、`tekken.json`、`consolidated-*.safetensors`）与多分片原生 GGUF 两者，全部 19 种量化格式（`Q4_K`、`Q6_K`、`Q5_K`、`Q3_K`、`Q2_K`、`Q8_0`、`Q4_0`、`Q4_1`、`Q5_0`、`Q5_1`、`IQ1_S`、`IQ1_M`、`IQ2_XXS`、`IQ2_XS`、`IQ2_S`、`IQ3_XXS`、`IQ3_S`、`IQ4_NL`、`IQ4_XS`，外加 `MXFP4`、`F16`、`BF16`、`F32`）都直接加载，零外部运行时依赖。

两种预览规模都从 `params.json` 或 GGUF 元数据原生支持：
- **`mistralai/NemoChonk-Nano-95B-A7B-Preview`**（95.2B 总参、6.7B 激活：63.33 GB 原生 BF16 + MXFP4 safetensors，49.72 GiB Unsloth `UD-Q4_K_XL` 原生 MXFP4 + 动态 K-quant GGUF + 独立 `mtp-Q8_0.gguf` + `mmproj-BF16.gguf`，或 55.00 GiB `Q4_K_M` GGUF）
- **`mistralai/NemoChonk-Flash-422B-A24B-Preview`**（422B 总参、24B 激活，含混合精度 FP8-block32 + MXFP4 + Strata `S4_K`/`S3_K`/`S2_K` 检查点）

作者：Ruben Torney

完整 `512 -> 256K` RTX 3090（`PL 280W`）基准报告：[2026-12-17-nemochonk-nano-95b-rtx3090-pl280w.md](../docs/benchmarks/2026-12-17-nemochonk-nano-95b-rtx3090-pl280w.md)。

---

## 多 GPU、多 SM CUDA 与跨 CPU 兼容性矩阵

`strata-nemochonk` 按 Strata 的惯例构建统一的 6-SM 发布 fatbin，**在全部 6 个架构上 0 字节栈、0 字节本地内存、0 寄存器溢出**：

| GPU 系列 | SM 架构 | Tensor Core 路径 | CUDA Toolkit | 状态 |
|---|---|---|---|---|
| RTX 2060 / 2070 / 2080 / 2080 Ti / T4（Turing） | `sm_75` | 自动 FP16-TC（`CUDA_R_16F` + FP32 acc）+ 逐位精确 BF16 ALU | 11.8、12.x、13.x | 已验证 fatbin（0 溢出） |
| A100 / A30（Ampere DC） | `sm_80` | 原生 BF16-TC（`CUDA_R_16BF` + FP32 acc）+ WMMA MXFP4 分组 prefill | 11.8、12.x、13.x | 已验证 fatbin（0 溢出） |
| RTX 3060 / 3080 / 3090 / A6000（Ampere） | `sm_86` | 原生 BF16-TC + WMMA MXFP4 分组 prefill（`3.80x` 饱和） | 11.8、12.x、13.x | 实卡验证（1x 与 2x RTX 3090，PL 280W） |
| RTX 4060 Ti / 4070 / 4080 / 4090 / L4 / L40S（Ada） | `sm_89` | 原生 BF16-TC + WMMA MXFP4 分组 prefill（`3.82x` 饱和） | 11.8、12.x、13.x | 实卡验证（RTX 5080 + 4060 Ti peer） |
| H100 / H200（Hopper） | `sm_90` | 原生 BF16-TC + WMMA MXFP4 分组 prefill | 12.x、13.x | 已验证 fatbin（0 溢出） |
| RTX 5070 / 5080 / 5090 / RTX PRO 6000（Blackwell） | `sm_120a` | 原生 BF16-TC + WMMA MXFP4 分组 prefill（`4.39x` 饱和） | 12.8+、13.x | 实卡验证（RTX 5080，0 溢出） |

其他平台与拓扑兼容性：
- **CUDA 11.8 / 12.x / 13.x 自动选择**：独立 CMake 在 CUDA >= 12.8 上自动选 `75;80;86;89;90;120a`，CUDA 12.0-12.7 上选 `75;80;86;89;90`，CUDA 11.8 上选 `75;80;86;89`，除非用 `-DCMAKE_CUDA_ARCHITECTURES` 或 `CUDAARCHS` 覆盖。
- **Windows / MSVC**：链接 `CUDA_RUNTIME_LIBRARY Shared`（与 Strata `#585` 一致），为内置 HTTP+SSE 服务器链接 `ws2_32`，按翻译单元应用 `/arch:AVX2` 并带 MSVC FMA 守卫（`defined(__AVX2__) && (defined(__FMA__) || defined(_MSC_VER))`），并调用 `strata_utf8_manifest`。
- **三种多 GPU 拓扑**：
  - **1 块 GPU（`--gpus 1`）**：完整 trunk、KV 与热 LRU VRAM 专家在 GPU 0 上，冷专家在多线程 CPU AVX2/NEON 上。
  - **对称流水线（`--gpus 2`）**：跨 GPU 的块拆分流水线（Base `20/20` 或 MTP `21/19`），100% 动态 LRU VRAM 专家分布在两块 GPU 上，50/50 拆分的 KV 缓存支持 256K+ 上下文。
  - **非对称三路并行 Peer-Direct（`--gpus 1 --peer-device 1 --peer-direct 1`）**：全部 dense 层、KV 缓存与动态 LRU 专家在主 GPU 0；第二级 VRAM 专家层在 peer GPU 1，经硬件系统作用域映射标志信号接入（`nc_peer_copy_and_signal` + `nc_wait_flag_ge`，零每层 `cudaStreamSynchronize`）；冷专家在 CPU AVX2 上重叠。宿主主存专家用量降低约 44%（`Q4_K_M` 上 `29.09 GiB` 对 `51.89 GiB`，`BF16+MXFP4` 上 `21.79 GiB`）。
- **弹性 CUDA VMM（`--elastic 1`）与专家 profile（`--expert-profile`）**：经 `cuMemCreate`/`cuMemMap` 动态借用未使用的长上下文 KV VRAM 充当额外 MoE 专家槽，并跨运行缓存热专家 profile，在 GPU 0 与 peer GPU 1 之间 1:1 均衡放置。
- **跨 CPU 冷专家 ISA**：基线 ISA 协调器（`nc_cpu_mxfp4.cpp`）带 3 级混合等待（`0%` 空闲 CPU）与零 SIGILL 的运行时 CPUID 分派，到隔离的 `nc_cpu_mxfp4_avx2.cpp`（`AVX2+FMA+F16C`，零静态初始化器）、原生 **ARM64 NEON** 与可移植标量回退。

---

## 架构覆盖

| 部件 | Nano-95B | Flash-422B | Strata 原生实现 |
|---|---:|---:|---|
| 混合层模式 | 72 个子层（40 个融合块：32 GDP、8 DSA、28 MoE、4 Dense） | 92 个子层（52 个融合块） | 从 `params.json` 或 GGUF `nemochonk.*` 元数据动态解析（按 VRAM 余量自动缩放 `--chunk 256..4096`） |
| 宽残差 | 3 条流，`max_forget=0.1` | 3 条流，`max_forget=0.1` | 单遍 `float4` 寄存器缓存读+RMSNorm（带融合 Q8_1 尾声）与向量化 `float4` 折扣写 |
| 门控 Delta 积（GDP） | 24 头，`dk=128`、`dv=64`、`conv_k=4`、`num_householder=3` | 40 头，`dk=128`、`dv=64`、`decay_lower_bound=-20.0` | 融合 6 合 1 堆叠输入投影、3 合 1 融合 `conv1d+SiLU` QKV、高占用率 `128x8` Householder-3 递推、带 `T<=6` Q8_1 尾声的 `RMSNormGated(norm_before_gate=False)`、设备端 4 槽 MTP 回滚历史 |
| DeepSeek 稀疏注意力（DSA） | 16 Q / 1 KV（MQA、NoPE、`d=256`）、4 个索引器头、top-2048 | 32 Q / 1 KV（MQA、NoPE、`d=256`）、8 个索引器头、top-2048 | 融合 5 合 1 堆叠输入投影、128 位向量化 Lightning Indexer、256 线程并行 11 位基数 top-2048（干净支持 256K+ 上下文）、16 warp Shared-KV MQA decode + Split-KV prefill |
| Latent Shortcut MoE | 512 专家、top-10、`latent=768`、`inter=4096`、`scale=3.16`、偏置在 `score` 空间 | 512 专家、top-10、`latent=1536`、`inter=7168`、偏置在 `logit` 空间 | 256 线程并行 `NORMALIZED_SIGMOID` top-10 路由、精确 `ClampedReLU2(16.0)`、0B-smem `uint4` + `sm_120a` `mxf8f6f4` / WMMA TC MXFP4 与融合 W1 `ReLU^2+Q8_1` 的 19 量化 GGUF GPU 内核、异步页锁定环 `copy_stream` LRU、亲和感知的 0% 空闲持久 CPU 重叠池 |
| Dense 线性精度 | 原生 BF16 或量化 GGUF（19 种量化格式）保持量化留在 VRAM | 原生 BF16 或 FP8-E4M3 block-32 UE8M0 | 统一 `NcLinearWeight`：`M<=6` DP4A / `uint4` decode GEMV + Tensor Core prefill GEMM + 机会性 BF16 dense prefill 缓存 |
| 投机解码 | MTP 深度 1..5（`d=2` 最优，`--mtp-adaptive`）+ `--lookup` N-gram 后缀起草器 | 深度 1..5 + `--lookup` | 内嵌 GGUF NextN MTP（`--mtp 1`）、外部 Safetensors/GGUF MTP（`--mtp-dir` / `--mtp-gguf`）、后缀 lookup（`--lookup 3`）、逐位精确贪心 + `--temp > 0` 的精确投机采样（`--mtp-sample 1`） |
| 视觉、KV 与采样 | Pixtral `mmproj` GGUF（`--mmproj` / `--image`）、`--kv bf16\|q8_0\|q4_0`、GPU 采样 | Pixtral `mmproj` GGUF、量化 DSA KV、GPU 采样 | 零永久 VRAM 的 Pixtral 视觉编码器（`--mmproj` + CLI `--image` + HTTP `data:image/`）、block-32 量化 DSA K/V 缓存（至多小 `3.55x`）、GPU Gumbel-Max / 紧凑 `min_p` 采样（`4 B` D2H 对 `1 MiB/tok`） |
| 分词器与服务 | Tekken v15（262,144 词表） | Tekken v15（262,144 词表） | 原生 `tekken.json` 与内嵌 GGUF 元数据分词器两者；Strata `--serve` 协议（`terminal/serve/nemochonk_kind.py`）+ 带 `tools`/`tool_calls` 与 Prefix Cache 的 OpenAI HTTP+SSE `--port` 服务器 |

---

## 构建

独立构建（为 CUDA 11.8 / 12.x / 13.x 自动选择多 SM 架构）：

```sh
cmake -S engine/src/nemochonk -B build-nemochonk -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-nemochonk -j
./build-nemochonk/nc_unit_test
```

带 CUDA 13 的 DGX Spark（GB10）上，为 `121a-real` 构建 `ncx`，可在解码期间用原生指令解包成对的 MXFP4 专家权重。
权重在 FP16 中是精确的。点积仍在 FP32 中累加。通用的 `121-real` 构建用可移植解包器。

```sh
cmake -S engine/src/nemochonk -B build-ncx-gb10 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=121a-real
cmake --build build-ncx-gb10 --target ncx -j
```

显式 6-SM fatbin，带 `ptxas` 寄存器/溢出校验：

```sh
cmake -S engine/src/nemochonk -B build-nemochonk -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES="75;80;86;89;90;120a" -DNEMOCHONK_PTXAS_VERBOSE=ON
cmake --build build-nemochonk -j
```

或集成进主 Strata 引擎构建（`-DSTRATA_BUILD_NEMOCHONK=ON`）。

---

## 快速使用

### 1. 原生 GGUF（`Q4_K_M`，55 GiB）配 2x RTX 3090 Peer-Direct、弹性 VMM 或流水线

```sh
# 2x GPU Asymmetric Peer-Direct + Elastic VMM + MTP (lowest Host RAM: 30.7 GiB, up to 147.6 tok/s @ ctx 256K)
./build-nemochonk/strata-nemochonk \
  --model /path/to/NemoChonk-Nano-95B-Uncensored-Q4_K_M \
  --mtp-dir /path/to/NemoChonk-Nano-95B-A7B-Preview --mtp-depth 2 \
  --gpus 1 --peer-device 1 --peer-direct 1 --ctx 262272 --elastic 1 --promote 3 \
  --chat "Explain Gated Delta Product recurrence in three bullets." --gen 256

# 2x GPU Symmetric Pipeline Base (94.70 tok/s sustained at full 256K context)
./build-nemochonk/strata-nemochonk \
  --model /path/to/NemoChonk-Nano-95B-Uncensored-Q4_K_M \
  --gpus 2 --ctx 262272 --promote 3 \
  --chat "Write a Python LRU cache." --gen 512
```

### 2. 内置 OpenAI HTTP+SSE 服务器与 Strata Web 界面

`strata-nemochonk --port` 提供 `/v1/chat/completions`（流式 SSE，`[THINK]...[/THINK]` -> `reasoning_content`，OpenAI `tools`/`tool_calls`，配 `--mmproj` 的 `data:image/` 多模态输入，多轮 Prefix Cache，UTF-8 边界缓冲，`usage` 与 `timings`）、`/v1/models`、`/props` 与 `/health`，零第三方依赖：

```sh
./build-nemochonk/strata-nemochonk \
  --model /path/to/NemoChonk-Nano-95B-Uncensored-Q4_K_M \
  --mtp-dir /path/to/NemoChonk-Nano-95B-A7B-Preview --mtp-depth 2 \
  --gpus 1 --peer-device 1 --peer-direct 1 --ctx 32768 --elastic 1 --promote 3 \
  --port 8081 --host 127.0.0.1 --served-model-name nemochonk-nano-95b-q4km
```

JSON 模式请用 Strata 的 Python 服务器（`strata serve`）。独立的 `--port` 端点接受工具调用，
但对 `response_format` 类型 `json_object` 与 `json_schema` 返回 HTTP 400。Python 服务器
校验生成的输出；这不是受限解码。

在 **Strata Web 界面**里，添加一个指向 `http://127.0.0.1:8081/v1` 的 OpenAI 兼容连接（或经 Strata TUI / `strata serve` 启动，它讲 `terminal/serve/nemochonk_kind.py` 接入的原生 `--serve` stdin/stdout 协议）。

### 3. 在 Peer-Direct 里选主 GPU

Peer-Direct 里主卡跑每个 dense 层、持有 KV 缓存、承担 LRU 晋升并支付每层路由读取，peer 只持有静态专家层。当两块卡接在速度不同的宿主链路上时（M.2 或 x16 槽挨着 Thunderbolt / USB4 eGPU 或 x4 扩展槽），更快链路上的卡应当当主卡。`--peer-auto 1` 在启动时测两条链路（锁页 64 MiB H2D、4 KiB D2H 往返），当 peer 的链路明显更快（带宽 >= 1.4x、延迟至多高 10%、连续两次）且两卡 SM 相同、VRAM 相差在 5% 内时交换两者。没有它就用给定的顺序。

2x RTX 3090（一块在 M.2 PCIe 4.0 x4：6.1 GB/s、6 us；一块在 Thunderbolt PCIe 3.0 x4：2.4 GB/s、14 us），i7-12700H，Windows 11，AtomicChat `MXFP4_MOE` GGUF，`--gpu-ids 0 --peer-device 1 --peer-direct 1 --ctx 8192 --mtp-dir <官方> --mtp-depth 2 --vram-reserve-gb 0.5 --promote 16`，每次运行用同一专家 profile，`--bench --pp 512,4096 --tg 256 --repeats 2`：

| 主卡 | pp 512 / 4096（tok/s） | tg（tok/s） |
|---|---:|---:|
| Thunderbolt 卡 | 839-1,160 / 1,473-1,475 | 79.6-87.7 |
| Thunderbolt 卡在前，`--peer-auto 1`（已交换） | 911-1,395 / 1,728-1,739 | 103.6-119.2 |
| M.2 卡 | 902-1,417 / 1,723-1,738 | 104.3-123.0 |

---

## 验证与质量门

- **单元测试（`nc_unit_test`）**：**33/33 套件通过**，覆盖 MXFP4、GDP Householder-3 + 精确 FP32 WY 分块 prefill（`cos=1.0000000`）、tile 化 `cp.async` + BF16 `mma.sync` MQA prefill（`cos=1.0000000`）、DSA 256K 并行基数 top-2048（65,536 个分数上 `bad=0`）、FP8-E4M3 block-32、BF16/F16 prefill 一致性、Strata `S4_K`/`S3_K`/`S2_K` CUDA DP4A（`cos=1.0000000`）、全部 19 种 GGUF 量化格式（`cos=0.999983-1.000000`）、`T<=6` 融合 Q8_1 尾声（7 个内核，`0` 字节差）、MQA-16 Shared-KV（`cos=0.9999987`）、AVX2 `f32->bf16` Peer 暂存（`bad=0`）、Peer Direct Signal（`L=768` 与 `L=4096`，超时/中止）、Q8_1 次正规数守卫、非有限路由器 top-k、Prefix KV 失效、弹性 CUDA VMM 借用/归还、1:1 Peer 均衡放置、GPU 侧采样、WMMA TC 分组 MXFP4（`cos=1.0000000`，RTX 3090 上 `3.81x`）、DSA Indexer WMMA TC（`2.95x`）、Dense BF16 prefill 缓存、DSA KV 量化一致性、MTP 投机采样、Tekken v15 归一化、HTTP UTF-8 JSON 净化，以及 `mmproj` 守卫。
- **TUI 与服务单元测试**：`PYTHONPATH=terminal python3 -m unittest tests.test_setup_nemochonk -v` -> **23/23 通过**。
- **精确数值与 KL 一致性**：`block_00..04` 真实权重抽头对 FP32 NumPy 验证于 `cos = 0.9999943 - 0.9999951`；精确内核刷新（`a31f10fdb` 对 `baf8bbfc0`，192-tok 提示词）验证于 `KL = 2.11e-08`（`Q4_K_M`）与 `KL = 4.33e-08`（`BF16+MXFP4`），`top1` token 相同；逐位精确贪心一致性（`0` 差）对 `eprof=0` 与 `eprof=1`、`1x` 与 `2x` Peer-Direct、Base 与 MTP 均已验证。
- **实拍 Pixtral 视觉与 HTTP `tools` / Prefix Cache**：在 `UD-Q4_K_XL` + `mmproj-BF16.gguf` 上验证了实拍多模态输出（`54 个视觉 token，nans=0`）、`finish_reason: "tool_calls"`，以及 `10,818` token 多轮提示词上 `71.4x` 的 prefill 加速。
- **Strata CI 门**：`check_no_ggml.py`（源码 + 两个二进制 CLEAN）、`check_no_mmq.py`（2,154 个设备函数上 CLEAN）、`check_isa_guard.py`（`0` 个宽 ISA 违规）、`check_links.py`（142 个页面 CLEAN），以及 **`sm_75;80;86;89;90;120a` 上 0 寄存器溢出**（外加 CUDA 12.x 上选装的 Pascal `sm_61` FP32-SIMT prefill）。

---

## 基准摘要（1x 与 2x RTX 3090，PL 280W）

全部测量在 2x NVIDIA GeForce RTX 3090（`sm_86`，**每卡强制功率上限 `PL 280W`**）、AMD Ryzen Threadripper PRO 3945WX（22 个 AVX2 线程，`0%` 空闲 CPU）、125 GiB DDR4、CUDA 13.2.86、驱动 `595.112.07` 上进行。完整上下文表（`512 -> 262,144`）与命令在 [docs/benchmarks/2026-12-17-nemochonk-nano-95b-rtx3090-pl280w.md](../docs/benchmarks/2026-12-17-nemochonk-nano-95b-rtx3090-pl280w.md)。

### 1x 与 2x RTX 3090（`PL 280W`）完整摘要（`--ctx 262272`，512 -> 256K）

| 模型与配置（`PL 280W`） | 硬件 | 宿主主存 | pp 16K | pp 256K | tg 2K | tg 64K | tg 128K | tg 256K |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `Q4_K_M` Peer MTP `d=2` + 弹性（`eprof=1`） | 2x RTX 3090 | 30.71 GiB | 1,144.4 | 609.3 | **141.30** | **102.70** | 95.60 | 69.80 |
| `Q4_K_M` 流水线 MTP `d=2`（`--gpus 2 --mtp-dir`） | 2x RTX 3090 | 53.48 GiB | 813.8 | 551.4 | 127.55 | 100.02 | 94.87 | 73.35 |
| `Q4_K_M` 流水线 Base（`--gpus 2`） | 2x RTX 3090 | 51.89 GiB | 892.5 | 585.7 | 100.47 | 98.38 | **97.16** | **94.70** |
| `Q4_K_M` Peer-Direct Base（`eprof=1` / 冷） | 2x RTX 3090 | 29.09 GiB | **1,176.8** | 661.8 | 108.38 | 93.24 | 90.87 | 89.54 |
| `Q4_K_M` 单 GPU MTP `d=2`（`--gpus 1 --mtp-dir`） | 1x RTX 3090 | 53.48 GiB | 474.3 | 393.3 | **80.19** | 65.45 | 67.03 | 53.23 |
| `Q4_K_M` 单 GPU Base（`--gpus 1`） | 1x RTX 3090 | 51.89 GiB | 565.9 | 448.0 | 66.91 | 60.01 | 59.10 | **58.42** |
| `BF16+MXFP4` Peer-Direct MTP `d=2`（`--mtp 1`） | 2x RTX 3090 | 23.38 GiB | 1,023.5 | 609.5 | 91.06 | 87.13 | 67.87 | 68.13 |
| `BF16+MXFP4` Peer-Direct Base（`eprof=1` / 冷） | 2x RTX 3090 | **21.79 GiB** | 1,151.5 | **662.3** | 69.28 | 64.76 | 63.87 | 62.93 |

峰值亮点（`PL 280W`，commit `a31f10fdb`，`--ctx 32768`，`eprof=1`）：
- **`unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF`（`UD-Q4_K_XL`，49.72 GiB，原生 MXFP4 专家 + `mtp-Q8_0.gguf`）**：
  - **2x RTX 3090 Peer-Direct**：**`1,948.69 tok/s` pp4K** / **`105.39 tok/s` Base decode**（VRAM 命中 `99.9%`，宿主主存 `21.88 GiB`）与 **`1,885.47 tok/s` pp4K** / **`148.77 tok/s` MTP `d=2` decode**（VRAM 命中 `99.4%`，宿主主存 `23.47 GiB`）。
  - **1x RTX 3090**：**`758.65 tok/s` pp4K Base**（`72.50 tok/s` Base decode）与 **`96.35 tok/s` MTP `d=2` decode**（`678.94 tok/s` pp4K，VRAM 命中 `85.6%`）。
- **官方 `BF16 + MXFP4`（63.33 GB safetensors，2x RTX 3090 Peer-Direct）**：**`1,955.99 tok/s` pp4K Base**（宿主主存 `21.88 GiB`）与 **`1,850.55 tok/s` pp4K / `1,844.47 tok/s` pp16K MTP `d=2`**（decode `105.71 - 110.73 tok/s`，82.7% 接受率下至多 `121.60 tok/s`）。
- **`AtomicChat Q4_K_M`（55.00 GiB GGUF）**：**2x RTX 3090 Peer-Direct** **`1,631.32 tok/s` pp4K Base** 与 **`1,502.03 tok/s` pp4K / `147.84 tok/s` MTP `d=2` decode**（16K 时 `146.21 tok/s`）；**1x RTX 3090** **`617.67 tok/s` pp2K / `92.37 tok/s` MTP `d=2` decode**。
- **多轮 HTTP Prefix Cache（`10,818` token 上下文）**：**prefill 快 `71.4x`**（`9,521 ms -> 133 ms`，整轮墙钟时间快 `24.8x`）。