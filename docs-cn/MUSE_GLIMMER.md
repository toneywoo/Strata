# Meta Muse-Glimmer 1.5 30B（`strata-glimmer`）

> 译自 [docs/MUSE_GLIMMER.md](../docs/MUSE_GLIMMER.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 新译）｜2027-01-02 译｜[索引与约定](INDEX.md)

本指南覆盖在 Strata 中运行 **Meta Muse-Glimmer 1.5 30B**：受支持的显卡、全部 41 个内置量化、
KV 缓存格式、DFlash-2 起草规则（包括 12 GB 卡）、Elastic GPU Vision 与默认采样行为。

## 快速开始

```sh
strata launch --family glimmer --model GSQ-RCO-IQ3_S
```

或在 Strata 桌面应用的 **Models** 屏幕里选 **Meta Muse-Glimmer 1.5 30B**。Strata 自动下载钉住的
GGUF 构建，连同 **DFlash-2** 起草器（`1.53 GiB`）与 **Vision**（`mmproj-Q8_0`，`1.91 GiB`）伙伴文件，
校验每个文件的 SHA-256 校验和，并为你的硬件挑选合适的 KV 格式与放置位置，无需任何环境变量。

## 架构概览

Muse-Glimmer 1.5 30B 在它专用的 Strata 形状引擎（`strata-glimmer`，形状 `glimmer`，
架构 `muse-glimmer`）上运行：

| 属性 | 值 |
| --- | --- |
| 总层数 | 52（39 个局部滑窗层 + 13 个全局注意力层） |
| 滑窗 | 39 个局部层上 2,048 token（留在固定大小的环里） |
| 隐藏 / FFN 尺寸 | 6,656 隐藏 · 19,968 FFN 中间 |
| 注意力几何 | 32 个查询头 · 2 个 KV 头（GQA-16）· 128 头维度 |
| 词表 | 202,048 token |
| 上下文长度 | 默认 131,072 · 支持 4,096 到 1,048,576（1M） |
| 并发槽 | `--parallel 1..64`（默认 `1`） |
| 视觉编码器 | ViT-G/14（`mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf`，1.91 GiB；选装 `BF16`，3.59 GiB） |
| 投机起草器 | DFlash-2（`dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf`，1.53 GiB）+ 零显存 Suffix lookahead |
| 许可证 | Apache-2.0（+ Meta Muse Glimmer 1.5 `USAGE_POLICY.md`） |

## 受支持的 GPU 与平台

| 厂商 | 硬件 | 操作系统 | 备注 |
| --- | --- | --- | --- |
| **NVIDIA（CUDA 13）** | RTX 20 / 30 / 40 / 50 系列，RTX PRO Blackwell，L4/L40S/A100/H100（`sm_75`–`sm_120`） | Windows，Linux x86-64 | 单与多 GPU（`--gpus 2+`）；Blackwell 上 NVFP4 原生 Tensor Cores |
| **NVIDIA（CUDA 12）** | GTX 10 系列（`sm_61`），Tesla P40，Tesla V100（`sm_70`），或驱动 575–579 | Windows，Linux x86-64 | 用 CUDA 12 引擎包（[更老的 NVIDIA GPU](OLDER_GPUS.md)） |
| **NVIDIA DGX Spark** | GB10（`sm_121`，128 GB UMA） | Linux ARM64 | 统一内存池，完整 GPU + DFlash-2 + GPU Vision |
| **AMD Radeon（ROCm / HIP）** | RX 9060 / 9070 与 AI PRO R9700（`RDNA 4`），RX 7600–7900（`RDNA 3`），RX 6700–6900（`RDNA 2`），Ryzen AI Max / Strix Halo（`RDNA 3.5`） | Windows，Linux x86-64 | Linux 包随附已验证的 ROCm 库（[AMD 设置](AMD_HIP.md)） |
| **Intel Arc（SYCL）** | Arc Pro B70 / B580（`Battlemage`） | Windows，Linux x86-64 | 带 packed KV 支持的原生 SYCL 内核（[Intel Arc 设置](INTEL_ARC.md)） |
| **Apple Silicon（Metal）** | M1 / M2 / M3 / M4 / M5 Mac（macOS 15+） | macOS ARM64 | 统一内存，带 Metal GPU Vision（[Mac 设置](MAC.md)） |

在小于所选模型文件的独显上（例如 8–10 GB 的卡），`strata-glimmer` 把 `--tier-hot N` 之后的 FFN 层
从钉住的主机 RAM 流式读取，模型仍能干净地启动。

## 全部 41 个内置量化

Strata 的提供方顺序为 **ISTA-DASLab (GSQ-RCO) → Unsloth → Meta 官方 → Kujirachan CHiPS-Abliterated**。
每个内置文件都钉住确切的仓库 commit、字节大小与 SHA-256 摘要。

### 1. ISTA-DASLab GSQ-RCO（4 个构建——推荐）

来源：[ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF)
（Apache-2.0，也托管默认的 `dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf` 与
`mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf` 伙伴文件）。

| 构建 ID | 别名 | 大小 | 推荐硬件 | 备注 |
| --- | --- | ---: | --- | --- |
| `GSQ-RCO-IQ2_XS` | `2.5`、`IQ2_XS` | 10.23 GiB | 12 GB GPU（或 8–10 GB 混合） | 2.50 bpw（95.9% 恢复率）；带 DFlash-2 放进 12 GB GPU |
| `GSQ-RCO-IQ2_S` | `2.75`、`IQ2_S` | 10.99 GiB | 12–16 GB GPU | 2.75 bpw（98.1% 恢复率）；紧凑的高精度构建 |
| `GSQ-RCO-IQ3_XXS` | `3.0`、`IQ3_XXS` | 11.76 GiB | 16 GB GPU | 3.00 bpw（99.7% 恢复率）；16 GB 卡上完整 GPU + DFlash-2 |
| `GSQ-RCO-IQ3_S` *（默认）* | `3.25`、`IQ3_S` | 12.52 GiB | 16–24 GB GPU | 3.24 bpw（98.8% 恢复率）；带 DFlash-2 的全能默认 |

### 2. Unsloth Dynamic 与 Standard（16 个构建：7 主要 + 9 扩展）

来源：[unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)（Apache-2.0）。

| 构建 ID | 层级 | 别名 | 大小 | 推荐硬件 |
| --- | --- | --- | ---: | --- |
| `NVFP4` | 主要 | — | 15.24 GiB | 20–24 GB Blackwell（原生 FP4 Tensor Cores） |
| `UD-Q4_K_XL` | 主要 | `UD-Q4_K_M`、`Q4_K_M` | 14.61 GiB | 20–24 GB GPU |
| `UD-IQ4_XS` | 主要 | — | 14.60 GiB | 16–24 GB GPU |
| `UD-Q5_K_XL` | 主要 | — | 20.28 GiB | 24–32 GB GPU |
| `UD-Q6_K_XL` | 主要 | — | 24.44 GiB | 32 GB+ GPU（30 GB+ 卡的推荐默认） |
| `Q8_0` | 主要 | `UD-Q8_K_XL`、`Q8_K_XL` | 27.58 GiB | 32 GB+ GPU 或 64 GB+ UMA |
| `BF16` | 主要 | — | 51.90 GiB | 64–128 GB UMA 或多 GPU |
| `UD-Q5_K_L` | 扩展 | — | 18.41 GiB | 24 GB GPU |
| `UD-Q5_K_M` | 扩展 | — | 17.88 GiB | 24 GB GPU |
| `UD-Q3_K_XL` | 扩展 | — | 13.15 GiB | 16–20 GB GPU |
| `UD-IQ3_M` | 扩展 | — | 12.44 GiB | 16 GB GPU |
| `UD-IQ3_XXS` | 扩展 | — | 12.22 GiB | 16 GB GPU |
| `UD-Q2_K_XL` | 扩展 | — | 11.58 GiB | 12–16 GB GPU |
| `UD-IQ2_M` | 扩展 | — | 11.41 GiB | 12–16 GB GPU |
| `UD-IQ2_XS` | 扩展 | — | 10.72 GiB | 12 GB GPU |
| `UD-IQ2_XXS` | 扩展 | — | 10.00 GiB | 12 GB GPU（或 8–10 GB 混合） |

### 3. Meta 官方（1 个构建）

来源：[meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)。

| 构建 ID | 大小 | 备注 |
| --- | ---: | --- |
| `INT4-Q4_K` | 14.61 GiB | 官方 Meta QAD INT4-Q4\_K 发布 |

### 4. Kujirachan CHiPS-Abliterated GSQ-RCO（4 个构建）

来源：[Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-GGUF](https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-GGUF)
（Apache-2.0；共享默认的 DFlash-2 与 Vision 伙伴文件）。

| 构建 ID | 别名 | 大小 |
| --- | --- | ---: |
| `GSQ-RCO-CHiPS-IQ2_XS` | `GSQ-RCO-CHIPS-ABLITERATED-IQ2_XS` | 10.23 GiB |
| `GSQ-RCO-CHiPS-IQ2_S` | `GSQ-RCO-CHIPS-ABLITERATED-IQ2_S` | 10.99 GiB |
| `GSQ-RCO-CHiPS-IQ3_XXS` | `GSQ-RCO-CHIPS-ABLITERATED-IQ3_XXS` | 11.76 GiB |
| `GSQ-RCO-CHiPS-IQ3_S` | `GSQ-RCO-CHIPS-ABLITERATED-IQ3_S` | 12.52 GiB |

### 5. Kujirachan CHiPS-Abliterated Unsloth（16 个构建：7 主要 + 9 扩展）

来源：[Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF](https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF)
（Apache-2.0；共享默认的 DFlash-2 与 Vision 伙伴文件）。

| 构建 ID | 层级 | 大小 |
| --- | --- | ---: |
| `CHiPS-NVFP4` | 主要 | 15.24 GiB |
| `CHiPS-UD-Q4_K_XL` | 主要 | 14.61 GiB |
| `CHiPS-UD-IQ4_XS` | 主要 | 14.60 GiB |
| `CHiPS-UD-Q5_K_XL` | 主要 | 20.28 GiB |
| `CHiPS-UD-Q6_K_XL` | 主要 | 24.44 GiB |
| `CHiPS-Q8_0` | 主要 | 27.58 GiB |
| `CHiPS-BF16` | 主要 | 51.90 GiB |
| `CHiPS-UD-Q5_K_L` | 扩展 | 18.41 GiB |
| `CHiPS-UD-Q5_K_M` | 扩展 | 17.88 GiB |
| `CHiPS-UD-Q3_K_XL` | 扩展 | 13.15 GiB |
| `CHiPS-UD-IQ3_M` | 扩展 | 12.44 GiB |
| `CHiPS-UD-IQ3_XXS` | 扩展 | 12.22 GiB |
| `CHiPS-UD-Q2_K_XL` | 扩展 | 11.58 GiB |
| `CHiPS-UD-IQ2_M` | 扩展 | 11.41 GiB |
| `CHiPS-UD-IQ2_XS` | 扩展 | 10.72 GiB |
| `CHiPS-UD-IQ2_XXS` | 扩展 | 10.00 GiB |

全部 16 个 `CHiPS-*` 构建也接受 `CHIPS-ABLITERATED-<QUANT>` 别名（例如
`CHIPS-ABLITERATED-UD-Q4_K_XL`）。

## KV 缓存格式与对话停放

因为 Muse-Glimmer 52 层里有 39 层用固定的 2,048 token 滑窗，只有 13 个全局层随上下文长度
线性增长。Strata 为全局 KV 存储支持七个 `--kv` 值（滑窗层用 `--kv-swa`）：

| 格式 | 说明 |
| --- | --- |
| `auto` *（默认）* | 挑选放得进你 GPU 显存与所请求上下文的最高精度格式 |
| `fp16` | 完整 16 位 KV 缓存（30 GB+ / UMA 至多 128K 且 `<= 4` 槽、以及 22–29 GB 卡至多 64K 时默认） |
| `q8_0` | 8 位量化 KV 缓存（22–29 GB 卡高于 64K 时、以及多槽/长上下文的非 Blackwell 大运行默认） |
| `q5_0` | 5 位 packed KV 缓存（很适合 Intel Arc SYCL 与吃紧的上下文） |
| `q4_1` | 带偏差的 4 位 packed KV 缓存（`<= 20 GB` 非 Blackwell 卡在 128K+ 时默认） |
| `nvfp4` | 原生 4 位 FP4 KV 缓存（`<= 20 GB` 的 Blackwell `sm_120+` GPU 与高槽数 Blackwell 运行默认） |
| `q4_0` | 紧凑对称 4 位 KV 缓存，换取最大的上下文余量 |

**主机 RAM 里的对话停放（`--slot-cache-mib`）：**当编码智能体在长聊天的轮次之间发短的旁路请求
（如标题生成）时，传递 `--slot-cache-mib 4096`（或在运行配置里设 `"slot_cache_mib": 4096`），
让 Strata 把被逐出的对话停放在主机 RAM 里并恢复它们，而不是重读整个提示词。

## DFlash-2 起草器规则（12 GB+ 卡）

Muse-Glimmer 一起用两种无损投机解码机制：

1. **DFlash-2 神经起草器**（`dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf`，`1.53 GiB`），启用时
   总是优先于可选缓存钉住。
2. **Suffix lookahead**（`--suffix`，零显存开销），从提示词与对话历史里提议匹配的 token 片段。

自动 DFlash-2 放置遵循严格的显存余量门槛（`terminal/strata_control/glimmer_fit.py`）：

| GPU 显存层级 | 默认 DFlash-2 行为 | 主机选择器（`--host-selector`） | 原因 |
| --- | --- | --- | --- |
| **统一内存 `>= 16 GiB`**（Mac、Strix Halo、DGX Spark） | 所有构建都**启用** | `0`（在 GPU 上） | 共享池装得下权重、KV 与起草器，无需 CPU 溢写 |
| **独显 `>= 15 GiB`**（16 GB、24 GB、32 GB+ 卡） | 所有构建都**启用** | 16 GB 上 `1`，`> 16.5 GB` 上 `0` | 完整模型 + DFlash-2 干净地放进显存 |
| **独显 `11.5–15 GiB`**（12 GB 卡，如 RTX 3060 / 4070 Ti / 5070） | **只对 `GSQ-RCO-IQ2_XS` 与 `GSQ-RCO-CHiPS-IQ2_XS` 启用**；更大的构建默认关 | `1`（主机侧选择器省显存） | 在 12 GB 卡上，把 `IQ3_S` 或 `Q4_K` 与 1.53 GiB 起草器配对会把约 11 个 FFN 层溢写到主机 RAM、损害净速度 |
| **独显 `< 11.5 GiB`**（6–10 GB 卡） | **禁用**（用零显存 Suffix lookahead） | `1` | 把最多的 FFN 层留在 GPU 上，同时从钉住的 RAM 流式读取溢出部分 |

要覆盖某次启动的自动起草：

```sh
strata launch --family glimmer --model GSQ-RCO-IQ2_XS --drafting on
strata launch --family glimmer --model GSQ-RCO-IQ3_S --drafting off
```

## Elastic GPU Vision

Muse-Glimmer 经它的 ViT-G/14 视觉伙伴文件读图（`mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf`，
`1.91 GiB`；选装 `BF16`，`3.59 GiB`）：

- **通用动态弹性 GPU Vision（`--vision-mode auto`，默认）：**按需、在 GPU 上编码图像——内存紧张时
  弹性借出非驻留或可扩展的显存——并**在编码结束后立即释放视觉显存**（空闲显存 `0 MiB`、
  文本解码回退 `0%`）。在空闲余量充足的卡上（所有权重驻留时空闲 >= ViT + 1 GiB），Strata 可以让
  编码器保持温热，迎接接连而来的图像轮次。
- **CPU 回退（`--vision-mode cpu`）：**显式可用，或在视觉编码器即使弹性卸载后也放不进 GPU 时自动启用。
- **高分辨率窗口注意力（`> 448×448`）：**大于 `448×448` 的图像用模型原生的 32×32 patch 窗口注意力
  （每第四层与最后一层带全局注意力），准确读取密集的截图与小字文本。
- **彻底关掉轮次视觉：**在 `strata launch` 里传 `--vision off`（或在桌面应用里关掉**读图**）。

## 默认采样（`temperature=1.0`）与思考用力度

Strata 逐字应用官方 Muse-Glimmer 1.5 模型卡的默认值：

| 设置 | 官方默认 | 备注 |
| --- | --- | --- |
| `temperature` | **`1.0`** | 真实聊天与智能体工作负载按 `temperature=1.0` 运行 |
| `top_p` | `0.95` | Nucleus 采样阈值 |
| `top_k` | `64` | Top-k token 过滤 |
| `reasoning_effort` | `xhigh` | 支持的层级：`low`（8）、`medium`（32）、`high`（256）、`xhigh`（512） |

**做基准或比较速度时很重要：**始终在 **`temperature=1.0` 与贪心 `temperature=0` 下都测量**。
Suffix 文本 lookup 只在 `temperature=0` 时触发，所以只在贪心下对重复提示词做基准，
会显著高估模型默认 `temperature=1.0` 下真实对话的速度。

**Control token（由 `strata serve` 自动处理）：**
- 停止 token：`<|eot|>`（`200008`）与 `<|end_of_text|>`（`200001`）。
- 通道分隔符：`<|eom|>`（`200007`）在思考、工具调用与最终用户输出之间切换，**绝不**被当作停止 token。

## 常用命令行选项

| 选项（`strata launch`） | 引擎 flag（`strata-glimmer`） | 用途 |
| --- | --- | --- |
| `--family glimmer --model <BUILD>` | `--model <PATH>` | 选择 41 个内置构建之一或本地 GGUF |
| `--context 128k` | `--ctx 131072` | 设定上下文长度（`4k` 到 `1m`，默认 `128k`） |
| `--kv auto\|fp16\|q8_0\|q5_0\|q4_1\|nvfp4\|q4_0` | `--kv <FMT>` | 选全局 KV 缓存格式 |
| `--drafting auto\|on\|off` | `--draft <PATH>` | 控制 DFlash-2 投机起草器 |
| `--vision on\|off\|gpu\|cpu` | `--mmproj <PATH> --vision-mode <MODE>` | 控制 Vision 伙伴文件与设备放置 |
| `--parallel N` | `--parallel N` | 并发请求槽（`1..64`） |
| `--gpu 0,1` | `--gpus 2` | 多 GPU 流水线 / 层拆分 |
| `--set slot-cache-mib=4096` | `--slot-cache-mib 4096` | 主机 RAM 对话停放预算（MiB） |
| `--set tier-hot=N` | `--tier-hot N` | 钉在 GPU 上的 FFN 层数（`N` 之后的层从钉住的主机 RAM 流式读取） |

完整的服务器 API 细节、工具调用选项与常规故障排查见[技术参考](../docs/DETAILS.md)、
[Terminal 启动](TERMINAL_LAUNCH.md)与[故障排查](TROUBLESHOOTING.md)。