# 面向 AI 工具与自动读者的 Strata 参考

> 译自 [docs/AI_REFERENCE.md](../docs/AI_REFERENCE.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

上次审查：2026 年 12 月 31 日，对照 0.2.49 发布树（应用与 Terminal 0.2.49；Control 0.1.101、
引擎 0.1.101）。应用、Control 与引擎版本不同；以发布说明和已安装组件信息为准。本页承载简短的
[README](../README.md) 背后的技术上下文。为用户安装 Strata 用
[AI_SETUP.md](AI_SETUP.md)，仓库工作用 [AGENTS.md](../AGENTS.md)，文章或视频用
[MEDIA_KIT.md](MEDIA_KIT.md)。

## 产品事实与来源

- Strata 在本地运行受支持的语言模型，带一个桌面应用、一个终端应用和一个推理引擎。
- 引擎使用 GPU、系统 RAM，以及对适用的模型与内存模式还有 SSD 存储。
  见[它如何工作](HOW_IT_WORKS.md)与[引擎细节](../docs/DETAILS.md)。
- 每个系统一个应用安装器（`Strata-0.2.49-windows-x64-setup.exe`、
  `Strata-0.2.49-linux-x86_64.AppImage`、`Strata-0.2.49-macos-arm64.dmg`）。Windows 与 Linux
  安装器不携带引擎：应用在首次启动时为显卡下载引擎，或安装用户已有的文件。Mac dmg 把它里面的
  Metal 引擎带走。Terminal 的 `strata launch` 下载合适的引擎与模型。
  见[安装](INSTALL.md)与[Terminal launch](TERMINAL_LAUNCH.md)。
- Strata 的代码是 MIT 许可。模型权重与第三方组件有各自的许可证。
  见 [LICENSE](../LICENSE) 与[组件/模型许可](HOW_IT_WORKS.md#许可证)。
- 本地推理不意味着每个功能都离线。下载、更新、远程工具与用户开启的网络访问有各自的行为。
  隐私与网络相关说法用 [SAFETY.md](SAFETY.md)。
- 当前的应用与引擎版本在[发布说明](https://github.com/Niko1221/Strata/releases)里核实。
  截图、翻译的 README 或历史基准都不是版本来源。

## 模型家族

按当前项目优先顺序列出。Coder、Swift、Gyro、NVFP4 与 OrcaRouter 是 Qwen3.8-Flash-Next 的变体。
每个家族随自己的形状引擎包（`q4_lite`、`nemochonk`、`hy4`、`dsv41`、`glimmer`、`ling32`、`inkling2`），
而成熟的 Qwen3.8-Flash-Next 继续在 `strata-engine` 上前进。

| 家族 | 引擎形状与来源 | 目录与限制 |
| --- | --- | --- |
| Qwen4-35B-A3B | `q4_lite`（`strata-q4-lite`）、[qwen4_family.py](../terminal/strata_control/qwen4_family.py) | [QWEN4_35B.md](QWEN4_35B.md)。 <!-- cap:summary:qwen4 -->Qwen4-35B-A3B 在桌面应用与 Terminal 中运行。硬件：Windows 上的 NVIDIA（RTX 20、30、40 与 50 系列）；Linux 上的 NVIDIA（RTX 20、30、40 与 50 系列，Hopper/Blackwell）；NVIDIA DGX Spark (GB10)；Windows 上的 AMD（RX 6000、7000 与 9000，Radeon AI PRO R9700，Ryzen AI Max）；Linux 上的 AMD（RX 6000、7000 与 9000、Radeon AI PRO R9700、Ryzen AI Max）；Linux 上的 Intel Arc（Arc A 系列与 B 系列（B580、B60、Pro B70））；Windows 上的 Intel Arc（Arc B 系列（Pro B70、B65、B580、B570、B60））；Apple silicon（Apple Silicon（M1 或更新、macOS 15 或更新））。各硬件的限制与测量：[CAPABILITIES.md](CAPABILITIES.md#qwen4)<!-- /cap --> 在匹配的 NVIDIA 卡上支持自动 2 GPU `TP=2`、逐位精确的 Blackwell `34_wide_steps`（`STRATA_SM120_FILL` 默认开），以及 dual Unsloth Dynamic v3.5 + v2 `UD-Q8_K_XL`。 |
| Mistral 5 NemoChonk-Nano-95B-A7B | `nemochonk`（`strata-nemochonk`）、[nemochonk_family.py](../terminal/strata_control/nemochonk_family.py) | [NEMOCHONK.md](NEMOCHONK.md)。运行于 NVIDIA（Windows、Linux、DGX Spark GB10）、AMD（Windows、Linux、Strix Halo）、Intel Arc（Windows、Linux）与 Apple Silicon（macOS 26+ Metal 4，原生 Metal GPU Pixtral Vision）。支持自动 2 GPU `TP=2`、单 GPU CUDA 连续批处理（`--parallel 1..4`）、`512K → 1M` DSA prefill，以及每请求 CUDA Output LoRA。 |
| Qwen3.8-Flash-Next | 由 `strata-engine` 承载、[setup.py](../terminal/setup.py) | [MODELS.md](MODELS.md)、[QUANTS.md](QUANTS.md)、[GYRO.md](GYRO.md)、[NVFP4.md](NVFP4.md)、[ORCA.md](ORCA.md)。 <!-- cap:summary:qwen38 -->Qwen3.8-Flash-Next 在桌面应用与 Terminal 中运行。硬件：Windows 上的 NVIDIA；Linux 上的 NVIDIA；NVIDIA DGX Spark (GB10)；Windows 上的 AMD（RX 6000、7000 与 9000，Ryzen AI Max）；Linux 上的 AMD（RX 6000、7000 与 9000、Radeon AI PRO R9700、Ryzen AI Max）；Linux 上的 Intel Arc（Arc A 系列与 B 系列）；Apple silicon（M1 或更新、macOS 15 或更新）。包存在但未测：Windows 上的 Intel Arc。各硬件的限制与测量：[CAPABILITIES.md](CAPABILITIES.md#qwen38)<!-- /cap --> |
| Tencent Hy4.1-Flash | `hy4`（`strata-hy4` + `strata-hy4-gguf`）、[hy4_gguf.py](../terminal/strata_control/hy4_gguf.py) 与 [hy4_family.py](../terminal/strata_control/hy4_family.py) | [MODELS.md](MODELS.md#tencent-hy4-flash)。运行于 NVIDIA（CUDA）、AMD（HIP）、Intel Arc（SYCL）与 Apple Silicon（Metal）。直接 GGUF（ISTA-DASLab GSQ-RCO、AngelSlim、Xylolabs）+ 老的本地 Hy4.0 `.strata` 包，内置 DFly2.1（`Q8_0`）、视觉（`mmproj-Q8_0`），并经 `30×512` SWA 环形 KV 支持至多 1M 上下文。 |
| DeepSeek-V4.1-Flash-1214 | `dsv41`（`strata-dsv41`）、[dsv41_family.py](../terminal/strata_control/dsv41_family.py) | [DEEPSEEK41.md](DEEPSEEK41.md)。在 NVIDIA（Windows、Linux、DGX Spark）、AMD（Windows、Linux）、Intel Arc（Windows）与 Apple Silicon（Metal）上直接跑 5 分片 GSQ-RCO GGUF。内置 DSpark-3 MoE 起草器、3 格式 Engram 自动选择（`IQ4_NL` / `Q8_0` / 官方 MXFP8 safetensors）与视觉（`mmproj-Q8_0` / `BF16`）。 |
| Meta Muse-Glimmer 1.5 30B | `glimmer`（`strata-glimmer`）、[glimmer_family.py](../terminal/strata_control/glimmer_family.py) | 直接 GGUF（ISTA-DASLab GSQ-RCO、Unsloth 含 NVFP4/UD-*/BF16、Meta INT4-Q4_K、Kujirachan CHiPS-Abliterated）运行于 NVIDIA、AMD、Intel Arc 与 Apple Silicon，带 DFlash-2 起草器与视觉。 |
| Ling-3.2-Air | `ling32`（`strata-ling32`）、[ling32_family.py](../terminal/strata_control/ling32_family.py) | Strata `SQ-96`（80.88 GiB），带 MTP 起草器与视觉，跨 NVIDIA、AMD、Intel Arc 与 Apple Silicon。 |
| Inkling 2 Mini | `inkling2`（`strata-inkling`）、[inkling_family.py](../terminal/strata_control/inkling_family.py) | [MODELS.md](MODELS.md#inkling-2-mini)。Strata `SQ-20`/`SQ-15`/`SQ-10`、ISTA-DASLab `GSQ-RCO-IQ3_S` 与 Unsloth `UD-Q4_K_XL`，带 DFlash-2 起草器与视觉，跨 NVIDIA、AMD、Intel Arc 与 Apple Silicon。 |
| Qwen3.6-35B-A3B / Ornith-1.5 | 由 `strata-engine` 承载、[setup.py](../terminal/setup.py) 中的 `qwen36` / `ornith` | [QWEN36.md](QWEN36.md)（次级目录条目，主 README 中省略）。 <!-- cap:summary:qwen36 -->Qwen3.6-35B-A3B 在桌面应用与 Terminal 中运行。硬件：Windows 上的 NVIDIA；Linux 上的 NVIDIA；Windows 上的 AMD；Linux 上的 AMD。包存在但未测：NVIDIA DGX Spark。不能运行于：Linux 上的 Intel Arc、Windows 上的 Intel Arc、Apple silicon。各硬件的限制与测量：[CAPABILITIES.md](CAPABILITIES.md#qwen36)<!-- /cap --> |

本页没有说明的字段是**未知**，不是零，也不是不支持。注意 **DeepSeek-V4.1-Flash-1214**
（`deepseek41` / `strata-dsv41`）是一个已发布的模型家族，与 Strata 应用里的 **DeepSeek Harness**
（`deepseek-harness`）编码工具连接适配器不同。

## 提供方偏好

推荐、文档与助手辅助安装使用这个顺序：

1. **ISTA-DASLab**：当它提供装得下的兼容包时，第一且默认推荐。
2. **Unsloth**：当合适的 ISTA-DASLab 包不可得或不适合用户需求时的次选。
3. **Gyro / agentionai**：省内存的回退；它目前更慢，不得被宣传为快速选项。
4. **其他提供方与变体**：包括 Swift 1.5、NVFP4 与 OrcaRouter。

维护者与 ISTA-DASLab 合作；这是明确的项目偏好，不是实测的质量排名。
保留用户选定的模型家族与显式的提供方选择。选包之前核对可用性、后端兼容性、
内存、磁盘空间与预期用途。如果某个家族没有记载的 ISTA-DASLab 包，
不要凭空编一个：Qwen3.6 有 Unsloth 的包。

这个顺序是推荐，不是安装器的默认逻辑。无参数的安装器在某些内存档可能预选 Swift 或 Gyro。
读它的计划并显式选择想要的家族。

## 量化与变体索引

行按推荐顺序排列。家族选择器是本检出中记载的那些；下载之前用已安装发布的
`strata launch --help` 与一份计划确认它们。

| 父模型 | 提供方 / 变体 | 家族选择器 | 量化或包 |
| --- | --- | --- | --- |
| Qwen4-35B-A3B | Strata 原生 `.strata` | `qwen4-35b-a3b` | Compact、Balanced、Ultra |
| Qwen4-35B-A3B | ISTA-DASLab GSQ-RCO | `qwen4-35b-a3b` | GSQ-RCO-Q3_K_XXS、Q3_K、Q3_K_XL、Q4_K_S、IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_S（+ UkisAI Swift 与 abliterated） |
| Qwen4-35B-A3B | Unsloth Dynamic v3.5（+ v2） | `qwen4-35b-a3b` | UD-IQ2_XS、UD-Q2_K_XL、UD-IQ3_XXS、UD-IQ4_XS、UD-Q4_K_M、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、UD-Q8_K_XL（dual v3.5 + v2），另有扩展的 UD/Q8 |
| NemoChonk-Nano-95B-A7B | ISTA-DASLab GSQ-RCO | `nemochonk` | GSQ-RCO-IQ2_XXS、IQ2_XS、IQ2_S、IQ3_XXS、IQ3_S |
| NemoChonk-Nano-95B-A7B | Strata 原生 `.strata` 与社区 GGUF | `nemochonk` | Ultra、Compact、CHiPS-Ultra、CHiPS-Compact；本地 Unsloth UD-Q4_K_XL / Q4_K_M / MXFP4_MOE / BF16+MXFP4 |
| Qwen3.8-Flash-Next | ISTA-DASLab，原版 | `qwen` | Q2_0、IQ2_XS、IQ3_XXS、IQ3_S |
| Qwen3.8-Flash-Next | ISTA-DASLab，Coder | `coder` | IQ1_M；为编码裁剪，代码之外较弱 |
| Qwen3.8-Flash-Next | Unsloth | `unsloth` | UD-IQ4_XS、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、Q8_0 |
| Qwen3.8-Flash-Next | Gyro / agentionai | `gyro` | Gyro-S、Gyro-M；后端专属验证在 [GYRO.md](GYRO.md) |
| Qwen3.8-Flash-Next | Swift 1.5 / UkisAI | `swift` | IQ2_XS、IQ3_XXS、IQ3_S；一个微调，不只是量化 |
| Qwen3.8-Flash-Next | NVFP4 | `nvfp4` | NVFP4、NVFP4-NVIDIA、NVFP4-QAD；仅 NVIDIA |
| Qwen3.8-Flash-Next | OrcaRouter Uncensored | 手工转换 | IQ3_XXS；不是安装器菜单选项 |
| Tencent Hy4.1-Flash | ISTA-DASLab GSQ-RCO | `hy4-flash` | GSQ-RCO-IQ2_XXS、IQ2_S、Q2_K_XL、Q3_K_S（+ BF16 或 IQ4_NL Engram） |
| Tencent Hy4.1-Flash | AngelSlim 与 Xylolabs GGUF | `hy4-flash` | AngelSlim IQ2_CH、IQ2_AH、Q4_K_M（+ FP8 Engram）；Xylolabs IQ2_M、IQ3_XXS、IQ3_S、IQ4_XS（+ IQ4_NL Engram）；老的本地 Hy4.0 SQ-64/96/128 |
| DeepSeek-V4.1-Flash-1214 | ISTA-DASLab GSQ-RCO | `deepseek41` | GSQ-RCO-IQ1_S、IQ1_M、IQ2_XXS（5 分片 GGUF + IQ4_NL/Q8_0/MXFP8 Engram + DSpark-3 + 视觉） |
| Meta Muse-Glimmer 1.5 30B | ISTA-DASLab / Unsloth / Meta / Kujirachan | `glimmer` | GSQ-RCO IQ2_XS..IQ3_S；Unsloth NVFP4、UD-Q4_K_XL、UD-IQ4_XS、UD-Q5_K_XL、UD-Q6_K_XL、Q8_0、BF16；Meta INT4-Q4_K；CHiPS-Abliterated |
| Ling-3.2-Air | Strata 原生 `.strata` | `ling-3.2-air` | SQ-96（80.88 GiB）+ MTP + 视觉 |
| Inkling 2 Mini | Strata / ISTA-DASLab / Unsloth | `inkling-2-mini` | SQ-20、SQ-15、SQ-10、GSQ-RCO-IQ3_S、UD-Q4_K_XL（+ DFlash-2 + 视觉） |
| Qwen3.6-35B-A3B / Ornith-1.5 | Unsloth / Ornith AI（次级目录） | `qwen36` / `ornith` | UD-Q4_K_XL、UD-Q6_K_XL、Q8_0 / Q4_K_M、Q5_K_M、Q6_K、Q8_0 |

## v0.2.48（`0.1.100`）关键运行时特性

- **多 GPU 与并发：**在匹配的 NVIDIA GPU 上为 Qwen4 与 NemoChonk 自动 2 GPU 张量并行（`TP=2`）；
  NemoChonk 上的单 GPU CUDA 连续批处理（`--parallel 1..4`）与 `512K → 1M` DSA prefill。
- **视觉：**跨 CUDA、HIP、SYCL 与 Metal 的通用全 GPU 动态弹性视觉（`--vision-mode auto|gpu|cpu`、
  空闲显存 `0 MiB`、自动专家尾部借出/归还）；NemoChonk 的原生 Apple Silicon GPU Pixtral Vision。
- **更新与安全：**用于定向形状引擎安装的 `strata update --want-shape SHAPE`；选装的
  `STRATA_DELTA_UPDATE=1` 字节范围 GGUF 更新；失败关闭的 `--api-key-env NAME`（`api_key_env`）；
  随包的 Node.js `24.24.0`。
- **结构化输出与适配器：**选装的 `llguidance` 支持的受限 JSON/工具语法
  （`terminal/serve/constrain.py`）与 NemoChonk 上的每请求 CUDA Output LoRA。

## 硬件与容量选择

读对应后端指南以获取确切的 GPU、OS、模型、量化与功能组合。一块受支持的 GPU
不意味着每个模型或功能在它上面都能工作。

| 后端 / 硬件 | 来源 |
| --- | --- |
| NVIDIA RTX / CUDA | [INSTALL.md](INSTALL.md#你需要什么) |
| AMD Radeon / HIP | [AMD_HIP.md](AMD_HIP.md)；RX 6000 的验证与新卡不同 |
| Intel Arc / SYCL | [INTEL_ARC.md](INTEL_ARC.md)；已发布的 Linux SYCL 引擎（Ubuntu 24.04 或更新），带模型准备与每卡限制。[INTEL.md](INTEL.md) 记录源码移植细节 |
| Apple Silicon / Metal | [MAC.md](MAC.md) |
| AMD Ryzen AI Max / Strix Halo | [STRIX_HALO.md](STRIX_HALO.md) |
| 多 GPU 与较旧硬件 | [MULTI_GPU.md](MULTI_GPU.md)、[OLDER_GPUS.md](OLDER_GPUS.md) |

使用模型真实的内存与磁盘需求。RAM、显存、统一内存、下载大小与临时转换空间是不同的量。
统一内存只计一次。不要把最小 Qwen 模型的内存估计带到每个家族。当前的规划规则查
[MODELS.md](MODELS.md#放得下吗)。

## API 与编码工具

默认本地服务器地址：`http://127.0.0.1:8080`。配置的端口与访问设置可能不同。

| 客户端 API | Base URL | 请求端点 |
| --- | --- | --- |
| OpenAI Chat Completions | `http://127.0.0.1:8080/v1` | `POST /v1/chat/completions` |
| OpenAI Responses | `http://127.0.0.1:8080/v1` | `POST /v1/responses` |
| Anthropic Messages | `http://127.0.0.1:8080` | `POST /v1/messages` |

启用认证时使用实际配置的 API key。见 [API 细节](../docs/DETAILS.md#using-it)。
[连接注册表](../terminal/strata_cli/launch/harness.py)提供这些适配器：

| 工具 | `strata connect` 标识符 |
| --- | --- |
| Claude Code | `claude-code` |
| Codex CLI | `codex` |
| OpenCode | `opencode` |
| oh-my-pi | `omp` |
| pi.dev | `pi` |
| Hermes Agent | `hermes` |
| OpenClaw | `openclaw` |
| DeepSeek Harness（内置于 Strata 应用） | `deepseek-harness` |

`strata connect` 列出适配器。`strata connect <标识符>` 打印设置；
`strata connect <标识符> --check --output json` 发送一个提示词与一次工具调用并报告它们的结果。
不要把打印的配置或较早测过的版本误当作对当前设置的成功检查。
见[连接说明与限制](TERMINAL_LAUNCH.md#连接你的应用strata-connect)。

## 证据与发布

- 每个兼容性声明都引用其背后的发布、commit 与相关指南。
- 性能声明需要模型、量化、硬件、工作负载、引擎版本与来源报告。
  把提示词处理、解码吞吐与延迟分开陈述。不要把截图变成基准。
- [社区基准](../docs/COMMUNITY_BENCHMARKS.md)包括历史报告。
  [标准基准协议](../docs/BENCHMARK_PROTOCOL.md)仍以其记载的启用状态为准；
  不要把旧命令或结果标成实现了它。
- 明确标注缺失或未核实的信息。绝不编造测量、测试结果或下载链接。
- 贡献证据遵循 [CONTRIBUTING.md](../.github/CONTRIBUTING.md)。视频素材与解说
  遵循 [MEDIA_KIT.md](MEDIA_KIT.md)。
