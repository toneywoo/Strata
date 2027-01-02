# 选哪个模型？尺寸、版本与放得下的

> 译自 [docs/MODELS.md](../docs/MODELS.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

这一页帮你挑选模型、核对你的电脑能不能跑它。它覆盖 **Qwen4-35B-A3B**、**Mistral 5 NemoChonk Nano**、
**Qwen3.8-Flash-Next**（及其变体）、**Tencent Hy4.1-Flash**（外加老的 Hy4.0）、
**DeepSeek-V4.1-Flash-1214**、**Meta Muse-Glimmer 1.5 30B**、**Ling 3.2 Air**、**Inkling-2-Mini**，
以及次级目录条目（**Qwen3.6-35B-A3B** / **Ornith-1.5-35B-A3B**）。安装见 [INSTALL.md](INSTALL.md)。

> **本页内容：** [快速开始](#快速开始) · [按内存挑选](#按内存挑选) ·
> [Qwen4-35B-A3B](#qwen4-35b-a3b) · [Mistral 5 NemoChonk Nano](#mistral-5-nemochonk-nano) ·
> [Qwen3.8-Flash-Next](#qwen38-flash-next) · [Tencent Hy4.1-Flash](#tencent-hy4-flash) ·
> [DeepSeek-V4.1-Flash-1214](#deepseek-v41-flash-1214) · [Meta Muse-Glimmer 1.5 30B](#meta-muse-glimmer-15-30b) ·
> [Ling 3.2 Air](#ling-32-air) · [Inkling-2-Mini](#inkling-2-mini) ·
> [Qwen3.6-35B-A3B](#qwen36-35b-a3b) · [Ornith-1.5-35B-A3B](#ornith-15-35b-a3b) ·
> [添加或切换模型](#添加或切换模型) · [History](#history--older-measurements)

## 快速开始

1. 在[按内存挑选](#按内存挑选)里找到你的内存档，选第一个放得下的提供方。
2. 打印计划。什么都不下载、不改变：

   ```sh
   strata launch --plan --family qwen --model iq2_xs
   ```

3. 用 `strata launch` 启动（引导式），或跑同一条命令、去掉 `--plan` 加上 `--yes --no-tui`。

**提供方顺序：** ISTA-DASLab，然后 Unsloth，然后 Gyro，然后其他，用第一个与模型和你的
硬件兼容、且放得下的包。ISTA-DASLab 是默认推荐。Gyro 省内存、更慢。Swift 1.5、NVFP4
与 OrcaRouter 是别的选择。用户的显式选择永远赢。这个顺序在一个模型家族内适用：
Qwen3.6 只有 Unsloth 的包。这个顺序是推荐。它不说明哪个提供方在某次质量或速度对比里赢。

安装可能预选别的东西：低内存档的 Swift 或 Gyro 尺寸，或 Strix Halo 上的 Unsloth。
读计划，想要特定提供方时传 `--family` 与 `--model`。

## 按内存挑选

数字是模型的权重在内存加显存里的总量。给操作系统与其他应用留内存。统一内存只计一次。
它们是估计；给定的上下文可能仍放不下。

**Qwen3.8-Flash-Next，ISTA-DASLab 原始包**

| 尺寸 | 模型的内存 + 显存 | 速度 | 质量 |
| --- | ---: | --- | --- |
| Q2_0 | 37.6 GB | 最快 | 好 |
| IQ2_XS | 39.2 GB | 快 | 更好 |
| IQ3_XXS | 47.0 GB | 较慢 | 很棒 |
| IQ3_S | 54.8 GB | 最慢 | 最好；在发表的测试上与完整模型打平 |

- **内存更少、只写代码：** [Coder](#coder) 搭一块合适的 GPU 用约 32 GB 内存。
- **内存更少、通用：** 对比 Unsloth，然后 [Gyro](#gyro-s-与-gyro-magentionai)——它用最少的内存、更慢。
- **内存更多：** [Unsloth 的 4 到 8 位文件](#unsloth-的文件ud-iq4_xs-到-q8_0)全部专家进内存要 72 到 136 GB。
- **更小的模型：** [Qwen3.6-35B-A3B](#qwen36-35b-a3b)（32 到 52 GB 内存）或 [Inkling-2-Mini](#inkling-2-mini)（8 到 24 GB 显存 / 16 到 32 GB 内存）。
- **大型原生 MoE：** [Tencent Hy4-Flash](#tencent-hy4-flash)（64 到 128 GB 内存或统一内存，外加 SSD 上的 Engram 分片）。

内存不够时，安装可以改从 SSD 读专家（[下文](#放得下吗)）。这能工作、但慢很多。

<a id="qwen4-35b-a3b"></a>

## Qwen4-35B-A3B

[Qwen4-35B-A3B](QWEN4_35B.md) 在统一 `strata` 引擎（`q4_lite` 包形态）上跑，支持 NVIDIA（CUDA）、
AMD（HIP）、Intel Arc（SYCL）与 Apple Silicon（Metal）。它在所有显存大小上用动态弹性 GPU 视觉读图片，
用内置 MTP 块或 DFlash-2 起草，在匹配的 NVIDIA 卡上支持自动 2 GPU 张量并行（`TP=2`），
并默认启用逐位精确的 Blackwell（`sm_120`）`34_wide_steps` 优化（`STRATA_SM120_FILL`）。

**Strata 原生 `.strata` 包：**`Compact`（11.49 GB · 12 GiB 卡）、`Balanced`（22.64 GB · 24 GiB 卡）、
`Ultra`（28.08 GB · 32 GiB 卡）。

**ISTA-DASLab GSQ-RCO K 构建（推荐的 GGUF）**

| 构建 | 分片 1 大小 | 整个放进显存 | 备注 |
| --- | ---: | --- | --- |
| **GSQ-RCO-Q3_K_XXS** | 14.46 GB | 15–16 GB+ | 最小的 K 构建 |
| **GSQ-RCO-Q3_K** | 16.61 GB | 18–24 GB+ | ISTA 推荐的平衡 |
| **GSQ-RCO-Q3_K_XL** | 18.77 GB | 20–24 GB+ | 更高精度的 K 构建 |
| **GSQ-RCO-Q4_K_S** | 20.92 GB | 22–32 GB+ | ISTA 最接近原版 |

Strata 还支持 ISTA-DASLab 的 `GSQ-RCO-IQ2_S`、`Q2_K_XL`、`IQ3_XXS`、`IQ3_S`（外加 UkisAI Swift
与 abliterated 变体），以及 Unsloth Dynamic v3.5（`UD-IQ2_XS`、`UD-Q2_K_XL`、`UD-IQ3_XXS`、
`UD-IQ4_XS`、`UD-Q4_K_M`、`UD-Q4_K_XL`、`UD-Q5_K_XL`、`UD-Q6_K_XL`，与 dual v3.5 + v2 的
`UD-Q8_K_XL`，外加扩展的 `UD-*`/`Q8_0` 目录）。完整指南：[QWEN4_35B.md](QWEN4_35B.md)。

<a id="mistral-5-nemochonk-nano"></a>

## Mistral 5 NemoChonk Nano

[Mistral 5 NemoChonk Nano](NEMOCHONK.md)（`NemoChonk-Nano-95B-A7B`、`strata-nemochonk`、形状 `nemochonk`）
跑在 NVIDIA（Windows、Linux、DGX Spark GB10）、AMD（Windows、Linux、Strix Halo）、Intel Arc
（Windows、Linux）与 Apple Silicon（macOS 26+ Metal 4）上。它支持自动 2 GPU 张量并行（`TP=2`）、
单 GPU CUDA 连续文本批处理（`--parallel 1..4`）、`512K → 1M` DSA 长上下文 prefill、
Apple Silicon 上的原生 Metal GPU Pixtral Vision，以及每请求 CUDA Output LoRA。

| 提供方 | 构建 | 备注 |
| --- | --- | --- |
| **ISTA-DASLab · GSQ-RCO（推荐的 GGUF）** | `IQ2_XXS`（26.21 GiB）、`IQ2_XS`（28.95 GiB）、`IQ2_S`（31.71 GiB）、`IQ3_XXS`（34.47 GiB）、`IQ3_S`（37.22 GiB） | 统一 `ncx` 运行时；共享 DMTP-5 与 Pixtral Vision |
| **Strata 原生 `.strata`** | `Ultra`（47.22 GiB · MXFP4）、`Compact`（35.53 GiB），外加 `CHiPS-Ultra` / `CHiPS-Compact` | 8 GiB GPU 加 RAM 或 SSD 溢出即可启动 |
| **社区 GGUF / Safetensors** | Unsloth `UD-Q4_K_XL`（49.72 GiB 原生 MXFP4，在 24 GB Mac 上流式）、`Q4_K_M`、`MXFP4_MOE`、`Q8_0`、官方 BF16+MXFP4 | 经 `--model-path` 本地采用 |

```sh
strata launch --family nemochonk --model GSQ-RCO-IQ3_S
```

<a id="the-versions"></a><a id="the-sizes"></a>

## Qwen3.8-Flash-Next

四个 [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF) 尺寸是原始模型；
下面的版本是它的变体或其他提供方的包。安装菜单里的每个版本都读图片。[图片规则](#图片)。

### 放得下吗？

分片 1 在启动时装载：它的专家进**内存**，其余上显卡。第二个分片（一张 29 GB 的查找表）
留在 SSD 上。**内存至少要有专家量再加约 10 GB**（给操作系统与其他程序）模型就放得下。

| 尺寸 | 分片 1 里的专家 |
| --- | ---: |
| Q2_0 | 34 GB |
| IQ2_XS | 35.5 GB |
| IQ3_XXS | 43 GB |
| IQ3_S | 50 GB |
| Coder | 23 GB |

64 GB 内存每个尺寸都放得下（IQ3_S 基本不能再开别的）。48 GB 时 Q2_0 与 IQ2_XS 放得下。
更大的显卡让它更快、但不降低内存需求，低内存模式除外。

<a id="a-big-graphics-card-and-little-ram"></a>

**大显卡、小内存。** 内存放不下专家连同系统时，安装从模型文件映射它们、只在内存里留
卡放不下的部分。32 GB 内存配 24 GB 显卡的电脑用这个方式跑 Q2_0、IQ2_XS 与 Coder，
32 GB 内存配 12 到 16 GB 显卡的电脑跑 Coder。卡小时大多数专家来自 SSD、慢很多；
安装会这么说。源码检出可以用 `--low-ram on|off` 强制这个模式
（[SOURCE_INSTALL.md](SOURCE_INSTALL.md)）。`strata launch` 没有 `--low-ram` flag。

三个较小尺寸的下载是 66 到 76 GB（[细节](../docs/DETAILS.md#which-model)）。首次启动还会取
MTP 草稿层（约 6 GB，开图片再多 1 GB）。

### 图片

凡模型能读图片的地方图片默认开。卡不到 24 GB 时读取器在 CPU 上跑（每张几秒、不用显存），
24 GB 起在卡上跑（约 1 到 1.4 GB 显存、每张 0.1 到 0.5 秒）。NVIDIA 与 AMD 规则相同。

| 设置 | 效果 |
| --- | --- |
| `--vision off` | 没有图片（应用与 `strata launch` 里也是"No"） |
| `--vision cpu` / `--vision gpu` | 选读取器 |

- **AMD：** `strata-vision-hip` 是卡的读取器。它起不来时 Strata 用 CPU 读取器（[AMD_HIP.md](AMD_HIP.md)）。
- **Mac：** 图片在 GPU 上跑（[MAC.md](MAC.md)）。
- **Intel Arc：** 24 GB 或更多的 Arc 保留 CPU 读取器、除非你传 `--vision gpu`。Battlemage 卡（B580、B70）图片默认关、直到你传 `--vision on`（[INTEL.md](INTEL.md)）。

更多：[图像](../docs/DETAILS.md#images-vision)。

### Coder

**[Coder](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-Coder-GGUF)** 是 ISTA-DASLab 的编程版。
它每层 512 个专家里保留 256 个（按代码选出，带智能体与图像数据）、丢掉其余。它的作者
报告拿到完整模型 SWE-bench Verified 分数的 91%、LiveCodeBench 的 99%。只有一个尺寸，
IQ1_M（专家按 IQ3_S 的方式存）；分片 1 是 **29.6 GB**。32 GB 内存的电脑还需要足够
显存与缓冲的余地；读启动计划。

它在代码之外、以及英语/中文与其他 CJK 文本之外的语言里更弱。通用用途、或内存允许时，
选保留全部专家的尺寸。更多：[细节](../docs/DETAILS.md#or-the-coder-half-the-experts-for-code)。

```sh
strata launch --family coder --model IQ1_M
```

### Swift 1.5

**[Swift 1.5](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF)** 是 UkisAI 的微调，
回答前思考短得多、质量大致相同。每 token 速度与内存与原始模型的同尺寸一致。
它自己的许可证适用。更多：[细节](../docs/DETAILS.md#or-swift-15-a-fine-tune-that-thinks-shorter)。

```sh
strata launch --family swift --model IQ2_XS
```

<a id="unsloth-ud-iq4_xs"></a><a id="unsloth-ud-q4_k_xl-experimental"></a>

### Unsloth 的文件：UD-IQ4_XS 到 Q8_0

`--family unsloth` 是[同一模型的 Unsloth 4 到 8 位量化](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF)。
它们把专家保留在比上面尺寸更多的位数上，所以要更多内存。放得下且还剩 16 GB 余量时，
安装把每个专家都留在内存里。内存更少时它留放得下的那么多、其余从 SSD 读（慢很多），
更大的文件它先问。

| 尺寸 | 下载 | 专家 | 全部专家的内存 | 与 Q8_0 顶 token 相同 |
| --- | ---: | ---: | ---: | ---: |
| **UD-IQ4_XS**（安装的首选） | 94 GB | 55 GiB | 约 72 GB | 88.9% |
| **UD-Q4_K_XL** | 111 GB | 72 GiB | 约 88 GB | 93.1% |
| **UD-Q5_K_XL** | 158 GB | 92 GiB | 约 108 GB | 94.6% |
| **UD-Q6_K_XL** | 169 GB | 102 GiB | 约 118 GB | 94.6% |
| **Q8_0** | 188 GB | 120 GiB | 约 136 GB | 100%（参照） |

作为对比，IQ3_S 有 87.7% 的时间与 Q8_0 顶 token 相同。质量数字、速度界与
NVIDIA、AMD、Intel 的细节在 [QUANTS.md](QUANTS.md)；文件在
[UD-Q4_K_XL](UNSLOTH_Q4.md) 与 [UD-Q6_K_XL](UNSLOTH_Q6.md) 里描述。
旧的 AMD 速度在 [History](#history--older-measurements)。

```sh
strata launch --family unsloth --model UD-Q5_K_XL
```

<a id="gyro"></a>

### Gyro-S 与 Gyro-M（agentionai）

`--family gyro` 是 [agentionai 的 Gyro 量化](https://huggingface.co/agentionai/Qwen3.8-Flash-Next-Gyro-GGUF)：
旋转基下的 trellis 编码专家。它们是最小的选项、绝不是安装默认。下载含 28 GB 的
n-gram 表。内存数字是显存加内存的总量。

| 尺寸 | 下载 | 内存（显存 + 内存） | 平实说明 |
| --- | ---: | ---: | --- |
| **Gyro-S** | 58.5 GB | 27.6 GB | 最小的选项、给内存少的电脑；质量更低 |
| **Gyro-M** | 92.0 GB | 35 GB | 约 IQ3_XXS 的质量、显存少约 20% |

**放得下**标签把模型文件（不含 n-gram 表）与可用的内存加显存总量对比。安装对
"专家留内存"另做一个决定。系统内存放不下专家、还要给操作系统与其他缓冲留约
10 GiB 时，它可以选低内存模式。那个模式下，只有 GPU 缓存之外的专家放着仍留得下
那份余量时，Strata 才把专家留在内存里。否则它经操作系统文件缓存读它们，
可能意味着重复的 SSD 读。一个模型可以显示**放得下**、却仍从磁盘流式读专家。

Gyro 跑在 NVIDIA 与 AMD（实验性）、Linux 上的 Intel Arc、以及 Apple Silicon Mac 上。
它读图片。在 RTX 3060 12 GB 与一块 R9700 上，Gyro-M 解码比 Q2_0 慢 16 到 21%。
细节、测量与致谢：[GYRO.md](GYRO.md)。Intel Arc：[INTEL_ARC.md](INTEL_ARC.md)。
Mac：[MAC.md](MAC.md#gyro-s-与-gyro-magentionai-的-trellis-专家)。

```sh
strata launch --family gyro --model Gyro-S
```

<a id="nvfp4"></a><a id="nvfp4-qad"></a>

### NVFP4（NVIDIA 卡）

`--family nvfp4` 把专家保留在 NVIDIA 的 4 位 NVFP4 格式里。有三个版本：

| 应用名 | `--model` | 它是什么 | 下载 |
| --- | --- | --- | ---: |
| **NVFP4（Strata 的版本）** | `NVFP4` | Strata 自己的转换（GPTQ；成品包是 sergqwer 的 strata-nvfp4）。三者中质量最好 | 128 GB |
| **NVFP4（NVIDIA 的版本）** | `NVFP4-NVIDIA` | NVIDIA 自己的检查点（普通舍入），为 Strata 转换。与第一个同尺寸同速度 | 128 GB |
| **NVFP4（NVIDIA，为 FP4 训练）** | `NVFP4-QAD` | NVIDIA 重训的模型，短提示词上略快 | 102 GB（准备时外加 110 GB 磁盘） |

三个都要约 80 GB 内存才能把每个专家留在内存里，都只跑 NVIDIA 卡、都读图片。
RTX 50 卡有 FP4 张量核；其他 NVIDIA 卡以 8 位精度跑 NVFP4。细节与测量：
[NVFP4.md](NVFP4.md)。

**NVFP4-QAD** 是 NVIDIA 的 [Qwen3.8-Flash-Next-FP4-Local](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-FP4-Local)，
为 4 位专家重训（量化感知蒸馏）。安装原样下载 NVIDIA 的文件（102 GB）、在你的电脑上
一次性把它们变成 Strata 包（20 到 40 分钟，运行期间多占约 110 GB 磁盘；那 102 GB
之后可以删）。Strata 不再分发 NVIDIA 的权重。图片用原始模型的读取器文件，
安装随它下载。许可证：NVIDIA Open Model Agreement 与 Qwen 的 Community License。
更多：[NVFP4.md](NVFP4.md#nvidia-的-fp4-local-checkpoint)。

```sh
strata launch --family nvfp4 --model NVFP4
```

### OrcaRouter Uncensored IQ3_XXS

**OrcaRouter 的 Flash-Next Uncensored IQ3_XXS** 见[手动兼容安装](ORCA.md)。
它需要一次显式的打包转换、不是安装器菜单选项。

## Qwen3.6-35B-A3B

同一制造者的更小模型：[Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)
（350 亿参数、每 token 激活 30 亿、256 个专家、Apache 2.0）。Strata 在它自己的引擎
路径上跑 [Unsloth 的带 MTP 草稿层的 GGUF](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-MTP-GGUF)，
由文件选定。它在应用的模型列表与安装里（`--family qwen36`）。它跑在 NVIDIA 与 AMD
卡上；Intel Arc 引擎与 Mac 引擎不跑它。它读图片、同时服务多个请求。

| 尺寸 | 文件 | 安装为它规划的内存 | 平实说明 |
| --- | ---: | ---: | --- |
| **UD-Q4_K_XL** | 22.9 GB | 32 GB | 4 位（Unsloth Dynamic）、最小；见下面的注 |
| **UD-Q6_K_XL** | 32.6 GB | 44 GB | 6 位、更接近完整模型 |
| **Q8_0** | 37.8 GB | 52 GB | 8 位、最接近完整模型 |

图片读取器文件加 0.9 GB。引擎把它能放卡上的每个专家都放卡上、其余在 CPU 上算。
"安装为它规划的内存"数字是系统内存的规划尺寸。它们不是"每台有那么多内存的电脑
都跑得舒服那个尺寸"的承诺。在放不下大多数专家的卡上（例如 12 GB 或 16 GB 显存），
大的主机专家 arena 留在系统内存里。操作系统与其他程序之后真正空闲的物理内存
必须盖得住那个 arena；盖不住时，进程打开之后启动可能以 `no host memory for the
experts` 失败。下面的解码表测自一块 32 GB 显存的 Radeon AI PRO R9700、与一块
12 GB 显存、大多数专家在 CPU 上的 RTX 3060。那些行只是解码速度。它们不测启动
花多久、也不描述一块 16 GB 卡与别的大进程共享 32 GB 系统内存的情形。

**在以下环境测得：** UD-Q4_K_XL，仅解码。

| 硬件 | 解码 |
| --- | ---: |
| Radeon AI PRO R9700（32 GB） | 117.8 token/s |
| RTX 3060（12 GB），大多数专家在 CPU | 59.7 token/s |

图片、并行请求、完整测量与限制：[QWEN36.md](QWEN36.md)。

```sh
strata launch --family qwen36 --model UD-Q4_K_XL
```

## Ornith-1.5-35B-A3B

Ornith AI 的 [Ornith-1.5-35B-A3B](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B)（MIT）
与 Qwen3.6-35B-A3B 架构相同（`qwen35moe`：350 亿参数、激活 30 亿、256 个专家、
同一分词器与 MTP 块），所以它跑在同一条引擎路径上、同样的 flag、图片与并行请求。
Strata 列出[发布方 GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)的普通量化，
钉到一个 revision 并按 SHA-256 校验。它在应用的模型列表与安装里（`--family ornith`）。

| 尺寸 | 文件 | 安装为它规划的内存 |
| --- | ---: | ---: |
| **Q4_K_M** | 21.7 GB | 21.7 GB |
| **Q5_K_M** | 25.3 GB | 25.3 GB |
| **Q6_K** | 29.2 GB | 29.2 GB |
| **Q8_0** | 37.8 GB | 37.8 GB |

图片读取器（`mmproj-Ornith-1.5-35B-BF16.gguf`，0.9 GB）随模型下载。122B 的 Ornith
模型是别的尺寸、不属于这一条。Strata 在一张 RTX 3090（24 GB，引擎 0.1.69，
2026-11-27）上装载并用全部四个尺寸回答过；留在卡上的权重是 1.65 GiB（Q4_K_M）、
1.85 GiB（Q5_K_M）、2.06 GiB（Q6_K）与 4.40 GiB（Q8_0），上下文建议用这些。
别的显存数字是 Qwen3.6 的、没有在小卡上测过：那边引擎启动时说它真正放得下什么。
目录条目、它的测试与文件大小及哈希来自 eSPiYa 的补丁（PR #7140）。

```sh
strata launch --family ornith --model Q4_K_M
```

你已有这些文件之一时，`strata models import PATH --plan` 把 Ornith 文件读作
`--family ornith`（换个名字的文件读作 Qwen3.6 家族，架构相同）。

<a id="tencent-hy4-flash"></a>

## Tencent Hy4.1-Flash

[Tencent Hy4.1-Flash](https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF) 在它专用的双目标 Strata
形状引擎（`strata-hy4` + `strata-hy4-gguf`，形状 `hy4`）上跑，跨 NVIDIA（CUDA）、AMD（HIP）、
Intel Arc（SYCL）与 Apple Silicon（Metal），带内置 **DFly2.1** 起草器（`Q8_0`）、
**视觉**（`mmproj-Q8_0`，748 MiB），并经 `30×512` SWA 环形 KV 支持至多 1M 上下文。

| 提供方 | 构建 | Engram 表（SSD/RAM） |
| --- | --- | --- |
| **ISTA-DASLab · GSQ-RCO（推荐的 GGUF）** | `GSQ-RCO-IQ2_XXS`（41.36 GiB）、`IQ2_S`（50.38 GiB）、`Q2_K_XL`（54.88 GiB）、`Q3_K_S`（63.95 GiB） | 共享 BF16（118.0 GiB）或紧凑 `IQ4_NL`（33.19 GiB） |
| **AngelSlim GGUF** | `IQ2_CH`（58.43 GiB）、`IQ2_AH`（66.72 GiB）、`Q4_K_M`（97.78 GiB） | 共享 FP8 E4M3（59.01 GiB） |
| **Xylolabs GGUF** | `IQ2_M`（52.40 GiB）、`IQ3_XXS`（60.43 GiB）、`IQ3_S`（67.28 GiB）、`IQ4_XS`（80.97 GiB） | 共享 `IQ4_NL`（33.19 GiB） |
| **老的 Hy4.0 `.strata`** | 本地 `SQ-64`（62.0 GB）、`SQ-96`（89.6 GB）、`SQ-128`（113.7 GB） | `Hy4-Flash-Engram-Q8.strata`（67.6 GB） |

```sh
strata launch --family hy4-flash --model GSQ-RCO-IQ2_S
```

<a id="deepseek-v41-flash-1214"></a>

## DeepSeek-V4.1-Flash-1214

[DeepSeek-V4.1-Flash-1214](DEEPSEEK41.md)（`strata-dsv41`，形状 `dsv41`）直接从 5 分片
[ISTA-DASLab GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF)
构建（`GSQ-RCO-IQ1_S` 96.71 GiB、`IQ1_M` 112.73 GiB、`IQ2_XXS` 129.27 GiB）运行，带 3 格式 Engram
自动选择（`IQ4_NL` 103.0 GiB、`Q8_0`，或官方 1214 MXFP8 safetensors 189.1 GiB）、
**DSpark-3 MoE 起草器**（7.92 GiB）与**视觉**（`mmproj-Q8_0` / `BF16`）。见 [DEEPSEEK41.md](DEEPSEEK41.md)。

<a id="meta-muse-glimmer-15-30b"></a>

## Meta Muse-Glimmer 1.5 30B

**Meta Muse-Glimmer 1.5 30B**（`strata-glimmer`，形状 `glimmer`）跑在 NVIDIA、AMD、Intel Arc 与
Apple Silicon 上，带 **DFlash-2** 起草器（1.53 GiB）与**视觉**（`mmproj-Q8_0`，1.91 GiB）：
- **ISTA-DASLab · GSQ-RCO（推荐）：**`IQ2_XS`（10.23 GiB）、`IQ2_S`（10.99 GiB）、`IQ3_XXS`（11.76 GiB）、`IQ3_S`（12.52 GiB）
- **Unsloth：**`NVFP4`（15.24 GiB）、`UD-Q4_K_XL`（14.61 GiB）、`UD-IQ4_XS`（14.60 GiB）、`UD-Q5_K_XL`（20.28 GiB）、`UD-Q6_K_XL`（24.44 GiB）、`Q8_0`（27.58 GiB）、`BF16`（51.90 GiB），外加扩展的 `UD-*` 目录
- **Meta：**`INT4-Q4_K`（14.61 GiB）；**Kujirachan：**`CHiPS-Abliterated` GSQ-RCO 与 Unsloth 变体

全部 41 个内置量化、KV 格式、12 GB+ 的 DFlash-2 规则、Elastic GPU Vision 与 `temperature=1.0`
默认值见完整的 [Muse-Glimmer 1.5 指南](MUSE_GLIMMER.md)。

```sh
strata launch --family glimmer --model GSQ-RCO-IQ3_S
```

<a id="ling-32-air"></a>

## Ling 3.2 Air

**inclusionAI Ling-3.2-Air**（`strata-ling32`，形状 `ling32`）以单个 **Strata `SQ-96`** 包随附
（80.88 GiB，面向 96 GiB+ 内存或 128 GiB 统一内存，需要时把冷专家溢写到 SSD），带选装的
**MTP 起草器**（0.92 GiB）与**视觉**（0.81 GiB）。

```sh
strata launch --family ling-3.2-air --model SQ-96
```

## Inkling-2-Mini

Thinking Machines 的 [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
在它专用的 Strata 形状引擎（`strata-inkling`）上跑。Strata 提供五个构建、在所有地方
（Terminal、`strata launch` 与应用）按这个顺序：三个 [Strata 原生 `.strata` v1.1 包](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata)
（SQ-20、SQ-15、SQ-10），然后一个 [GSQ-RCO](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) GGUF（IQ3_S），
然后一个 [Unsloth](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) GGUF（UD-Q4_K_XL）。最大的焦点是 SQ-20：
它的质量与它的速度。GGUF 在同一引擎上受支持。每个构建都用 Vision 分片读图片
（`Inkling-2-Mini-Vision-v2.strata`，0.64 GB）、并支持 DFlash 2 起草（下文；在 NVIDIA、AMD、Intel 与 64 GB+ 的 M5 Max Mac 上）。

图片遵循与 Qwen3.8-Flash-Next 相同的规则（[图像（视觉）](../docs/DETAILS.md#images-vision)）：
不到 24 GB 的卡上引擎在 CPU 上读它们（每张几秒）、让专家保住卡；24 GB 起在卡上读
（每张约 0.1-0.5 秒、约 1.1 GB 显存由引擎在启动时留出；NVIDIA 单卡时读取器由第一张
图片放上卡、120 秒没有图片后取下）；Mac 总是用它的 GPU；Intel Arc 用 CPU、除非你要。
`--vision gpu` 或 `--vision cpu`（Terminal、`strata launch`、应用）选读取器并被保留，
`--vision no` 让图片保持关。

**Strata 原生 `.strata` 构建**

| 构建 | 文件大小 | 典型硬件 | 平实说明 |
| --- | ---: | --- | --- |
| **SQ-20** | 19.4 GB | 24 GB 显存或 32+ GB 统一 | 逐位无损的原生 SF4+MX8 构建（重调过的 16 KiB 布局文件，`Inkling-2-Mini-SQv2-20.strata`） |
| **SQ-15** | 14.3 GB | 16 GB 显存、24 GB Mac、或 12 GB 混合 | 旗舰质量 |
| **SQ-10** | 10.5 GB | 12 GB 显存、16 GB Mac、或 4–8 GB 混合 | 紧凑高速构建 |

**GSQ-RCO GGUF**（[ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF)，Apache-2.0）

| 构建 | 文件大小 | 典型硬件 | 平实说明 |
| --- | ---: | --- | --- |
| **GSQ-RCO-IQ3\_S** | 11.4 GB | 12–16 GB 显存或混合内存 | 每权重 3.50 位；模型卡测得基础模型任务平均分的 99.2% |

GSQ 与 RCO 是奥地利科学技术研究院 DASLab 的量化方法：GSQ 把每个张量舍入到给定的
低位宽类型，RCO 在尺寸预算下为每个张量选类型。文件保留 0.93 GB 的 BF16 token
嵌入，引擎把它持有在系统内存里。Strata 精确下载一个钉住的仓库提交的那个文件、
按大小与 SHA-256 校验。我们为速度调这个构建；卡上的数字是作者自己的、Strata
没有重测。许可证：Apache-2.0、承自基础模型，它的 Model Acceptable Use Policy
同样适用（模型卡，2026-11-26 核对）。致谢：*GSQ + RCO 由 IST Austria DASLab，Apache-2.0。*

**Unsloth Dynamic GGUF**（[unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)，Apache-2.0）

| 构建 | 文件大小 | 典型硬件 |
| --- | ---: | --- |
| **UD-Q4\_K\_XL** | 17.6 GB | 16–24 GB 显存或混合内存 |

基础支持：Strata 提供这一个量化、来自 2026-11-23 的刷新上传（`strata_control/inkling_family.py`
的钉住里点名的文件）。Strata 0.2.22 提供过的另外九个 Unsloth 量化（UD-Q8\_K\_XL、
UD-Q4\_K\_M、UD-IQ4\_XS、UD-Q3\_K\_XL、UD-IQ3\_XXS、UD-Q2\_K\_XL、UD-IQ2\_XXS、
UD-IQ1\_M、UD-IQ1\_S）不再提供下载。你已有的文件照常工作：模型留在列表里、
标记为已安装与*不再提供*，Strata 绝不删除它。任何构建的下载量：模型文件、
Vision 分片（0.64 GB）与 DFlash 2 文件（0.55 GB）。

```sh
strata launch --family inkling-2-mini --model SQ-15
```

Inkling-2-Mini 有自己的引擎包（`strata-inkling`），Strata 在你第一次选这个模型时下载。
若你手动解包（例如用下载管理器下载之后），正确的文件夹是
`components\shapes\inkling2\engine\<package>\`（Windows：`%LOCALAPPDATA%\Strata\components\...`；
Linux 与 Mac：`~/.local/share/strata/components/shapes/inkling2/engine/<package>/`），
`engine-component.json` 直接在包文件夹里；不在 Qwen 引擎的 `engine` 文件夹里、
也不在深一层的文件夹里。安装失败时，消息现在会说明原因并点名放错的包。

**起草器：DFlash 2，每种设备。** 每个 Inkling-2-Mini 构建都用 DFlash 2 起草、别无其他；
DSpark 不提供、也不为它下载任何东西。DFlash 2 是一个块扩散起草器、一个文件
（`dflash2.safetensors`，0.55 GB，按提交与校验和钉住），安装与 `setup --update`
把它下载在模型旁边（对包与对 GGUF 都是；你指给 Strata 的文件夹绝不被写入：
把文件放在你的模型旁边）。没有这个文件时模型不带起草器跑。起草开不开仍由
在你电脑上的测量决定：一次布置的首次启动时 Strata 带与不带它各跑一次短速度测试、
只在代码与聊天的混合上至少快 10% 的地方保留它（`strata launch ... --drafting dflash2`
总是开、`--drafting off` 总是关）。DFlash 2 的致谢归 tjm8874（DFlash 2 的移植，MIT）。
这个文件是 Strata 对原始 DFlash 2 权重的转换副本（Apache-2.0）：大矩阵以预量化
（Q8 与 SF4）存储、551,600,700 字节、托管在 `strata-engine/Inkling-2-Mini-DFlash2`
并按提交与 SHA-256 钉住；原始文件仍被接受、是最后一招的来源。带原始发布方致谢
与变更声明的通知是 `notices/INKLING-2-MINI-DFLASH2-APACHE-2.0.txt`；它不改变
Strata 的许可证（MIT）。引擎还会在加载它会把模型的一部分挪下卡的地方自己不带
DFlash 2（整体放得下的模型会以更慢的混合模式跑、或损失专家空间的可观部分）。
那时它打印一行 `DFlash 2 not loaded: it would move part of the model off the card (...)`，
Terminal 启动与应用的启动日志原样显示它、监控器的起草备注重复它。
`strata launch --draft on`（或 `--set draft=on`；手动启动用 `STRATA_INK_DFLASH2_FORCE=1`）
点名要它、照样加载。最初的测量（RTX 5090 与 RTX 5060 Ti，DFlash 2 通道的 11-26 结果）：
36 格中 24 格更快、5 格持平、7 格更慢。它的回答在几十个 token 后可能与普通解码不同
（检查通道用的算术不同）。

### Inkling-2-Mini：0.2.23 的钉住

每个 `.strata` 下载都钉到 `strata-engine/Inkling-2-Mini-Strata` 的提交
`5623ceb47d7a01db827460ce1c23e7818a75661b`（`terminal/strata_control/inkling_family.py`
里的 `STRATA_PACK_COMMIT`），它持有 `Inkling-2-Mini-SQv2-20.strata`
（19,374,768,128 字节，SHA-256 `429671f8eb5b50e593856e6eb82ebb7da9d1f07e99b553438b196f72cc86a6d6`）、
`Inkling-2-Mini-Vision-v2.strata`（636,551,168 字节，`34a176505276729b58744fc9ee40a5005bbff9a590d8e1f7dbe82baf33ef07d5`；
每个包都用它）以及 0.2.22 的那些文件。SQ-20 以与之前相同的名字与模型 id 显示；
只有文件变了。装有旧 `Inkling-2-Mini-SQ-20.strata` 或旧 `Inkling-2-Mini-Vision.strata`
的安装继续用它们、被告知有更新的文件、只在本人重新安装模型时才拿到；旧文件绝不被删。

**采样。** 不点名采样的请求以 temperature 1.0 运行、即模型卡 `generation_config.json`
里的值（那里没有给 top_p、top_k 或惩罚；引擎自己的 top_k 64 保留）。发送 `temperature`
（或 `"temperature": 0` 表示贪心）选别的；运行配置的 `sampling` 块与聊天设置也压过
模型卡。0.2.22 之前这样的请求是贪心的。

### Inkling-2-Mini：思考等级

Inkling-2-Mini 训练时带一个**数字**表示它该想多少：聊天模板在对话前写
`Thinking effort level: <n>`，`0` 表示不想。Strata 发送模型训练时用的数字、
并保留名字以方便：

| 你发送 | 写入的等级 | 备注 |
| --- | --- | --- |
| `"none"`、`"off"`、`0`、`"chat_template_kwargs": {"enable_thinking": false}`、Anthropic `"thinking": {"type": "disabled"}` | `0` | 没有思考通道；回答立即开始。 |
| `"minimal"` | `0.1` | |
| `"low"` | `0.2` | 没有点名等级时的**默认**：请求自己的等级赢，然后是与其他应用共享的聊天设置里设的等级，然后是运行配置里的 `reasoning_effort`（`none`、`low`、`medium` 或 `high`）；这些都没设时才落到 `low`（`STRATA_INKLING_EFFORT` 改最后这个回退）。 |
| `"medium"` | `0.7` | Anthropic `budget_tokens` 2K 到 8K。 |
| `"high"` | `0.9` | |
| `"xhigh"`、`"max"` | `0.99` | |
| 0 到 0.99 的数字（`"reasoning_effort": 0.5`） | 那个数字 | 原样传给模板；高于 0.99 按 0.99。 |

高于 0 的等级让模型在回答或工具调用前写它的思考。它出现在各 API 放思考的地方：
chat completions 的 `message.reasoning_content`（流式为 `delta.reasoning_content`）、
Anthropic messages 的 `thinking` 内容块、Responses API 带 `reasoning_text` 内容的
`reasoning` 输出项。思考 token 计入 `usage.completion_tokens_details.reasoning_tokens`
（Responses：`output_tokens_details.reasoning_tokens`）。

**思考不会跑飞。** 请求自己的 `reasoning_budget_tokens`（或 Anthropic `budget_tokens`）
是上限；没有时用它等级的默认：`none` 与 `minimal` 1,024 token、`low` 2,048、
`medium` 4,096、`high` 8,192、`xhigh` 与 `max` 16,384。`STRATA_INKLING_THINKING_BUDGET=<token 数>`
（配置 `inkling_thinking_budget`）为每个等级设一个数字，`0` 为无；请求的
`reasoning_budget_tokens: 0` 对那条请求关掉默认。Claude Code 自己的默认请求
（`/v1/messages` 上 `thinking.budget_tokens` 恰为 31,999、等级 high）被压到它等级的
默认 8,192 token，于是一步不会想上几分钟。客户端发的任何其他预算（任何其他
`budget_tokens`、`reasoning_budget_tokens`、带 `reasoning_effort` 与 `max_completion_tokens`
的预算）原样使用。运行配置里的 `"inkling_budget_cap": false`（或
`STRATA_INKLING_BUDGET_CAP=0`）让 Claude Code 的默认也用满 31,999。预算用完时服务器
以一段短收尾结束思考、模型回答。无论 `max_tokens` 是多少，它的四分之一（至少
512 token、但绝不超过它的一半）留给回答。仍以无文本无工具调用结束的回答被重试一次、
把回答放开，若仍产不出可见内容，回复如实说明（`[No answer: ...]`）、`finish_reason`
保持原样：绝不是空字符串。设置见 [DETAILS.md](../docs/DETAILS.md)。

## 添加或切换模型

- **在应用里：** Models 页列出每个模型、它的尺寸与放不放得下你的电脑。选一个、按安装按钮。
- **在 Terminal：** `strata launch` 有一个 Model 步骤、带同样的列表与"用我已有的模型文件"。
  `strata models list` 显示装了什么。`strata models import <文件夹或 .gguf> --plan` 显示
  你已有的一套文件会变成什么、什么都不改。
- **仅源码检出：** `SETUP.bat` 或 `./setup.sh --setup` 添加另一个模型（[SOURCE_INSTALL.md](SOURCE_INSTALL.md)）。

共享文件被复用。在 Terminal，在 `strata launch` 里选模型、传显式的家族与模型、
或用保存的 `--preset`。替换在跑的启动时加 `--restart`。生成的 `run-<model>` 脚本
属于源码检出、不属于已安装的应用。

## 你自己电脑上的速度

`--tune quick` 与 `--tune thorough` 为选定的模型测量设置，应用也提供调优。
结果取决于后端与机器。全部速度测量、长上下文数字与其他卡的估计在
[DETAILS.md](../docs/DETAILS.md#speed-measured)。AMD 每卡的测量在
[AMD_HIP.md](AMD_HIP.md#rdna4-gfx1201)。在你自己的电脑上测过 Strata？
见[社区基准结果](../docs/COMMUNITY_BENCHMARKS.md)。

<a id="how-fast-is-each-size"></a>

## History / older measurements

这些数字把各尺寸互相比较。更新的引擎在某些卡上更快，表格没有为当前发布版全量重测。

**在以下环境测得：** RTX 5070（12 GB）、Ryzen 5 7600、64 GB 内存；ISTA-DASLab 尺寸；
引擎 0.1.26（Q2_0 行：引擎 0.1.36）。

| 尺寸 | 写回答（短聊天） | 写回答（128K 上下文） | 读你的提示词（32K） |
| --- | ---: | ---: | ---: |
| **Q2_0** | 94 token/s | 76 token/s | 2,650 token/s |
| **IQ2_XS** | 79 token/s | 63 token/s | 2,090 token/s |
| **IQ3_XXS** | 62 token/s | 49 token/s | 1,750 token/s |
| **IQ3_S** | 53 token/s | 46 token/s | 1,620 token/s |
| **Coder**（IQ1_M） | 55 token/s | 43 token/s | 2,180 token/s |

**在以下环境测得：** AMD RX 9070 XT（16 GB）、Ryzen 9 3900X、47 GB 内存、Linux；
0.1.40 之前的引擎、2026-10-02。Q2_0 高于安装对 47 GB 的内存估计、是用
`--model Q2_0 --yes` 装的。

| 尺寸 | 写回答（短聊天） | 写回答（128K 上下文） | 读你的提示词（32K） |
| --- | ---: | ---: | ---: |
| **Q2_0** | 60 token/s | 48 token/s | 1,160 token/s |
| **IQ2_XS** | 52 token/s | 36 token/s | 1,110 token/s |
| **Coder**（IQ1_M） | 44 token/s | 33 token/s | 1,420 token/s |

- 一个 token 约等于四分之三词。RTX 5070 上 4K 提示词以 910 到 1,580 token/s 读；
  32K 提示词用 Q2_0 约需 15 秒。
- RTX 5070 电脑上旧的 NVIDIA `--calibrate` 运行把 Coder 速度提了 7%。

**在以下环境测得：** AMD Radeon AI PRO R9700（32 GB）、Unsloth 文件、0.1.45.3 之前的
引擎（条件在 [QUANTS.md](QUANTS.md)）。

| 尺寸 | 故事 | 代码 | 32K 提示词 |
| --- | ---: | ---: | ---: |
| **UD-Q4_K_XL** | 63 token/s | 87 token/s | 1,110 到 1,320 token/s |
| **UD-Q5_K_XL** | 57 到 60 | 82 | 810 到 1,260 |
| **UD-Q6_K_XL** | 54 | 76 | 1,020 |
| **Q8_0** | 53 到 57 | 66 到 74 | 1,230 到 1,300 |
| *IQ3_S，同卡* | 75 | 95 | - |