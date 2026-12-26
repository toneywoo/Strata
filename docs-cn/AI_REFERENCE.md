# 面向 AI 工具与自动读者的 Strata 参考

> 译自 [docs/AI_REFERENCE.md](../docs/AI_REFERENCE.md)｜基线 commit `464a7bde`（2026-12-26 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

上次审查：2026 年 11 月 7 日，对照 0.2.44 发布树（应用与 Terminal 0.2.44；Control 0.1.96、
引擎 0.1.96）。应用、Control 与引擎版本不同；以发布说明和已安装组件信息为准。本页承载简短的
[README](../README.md) 背后的技术上下文。为用户安装 Strata 用
[AI_SETUP.md](AI_SETUP.md)，仓库工作用 [AGENTS.md](../AGENTS.md)，文章或视频用
[MEDIA_KIT.md](MEDIA_KIT.md)。

## 产品事实与来源

- Strata 在本地运行受支持的语言模型，带一个桌面应用、一个终端应用和一个推理引擎。
- 引擎使用 GPU、系统 RAM，以及对适用的模型与内存模式还有 SSD 存储。
  见[它如何工作](HOW_IT_WORKS.md)与[引擎细节](../docs/DETAILS.md)。
- 每个系统一个应用安装器（`Strata-0.2.44-windows-x64-setup.exe`、
  `Strata-0.2.44-linux-x86_64.AppImage`、`Strata-0.2.44-macos-arm64.dmg`）。Windows 与 Linux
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

把这些当作两个顶层家族。Coder、Swift、Gyro、NVFP4 与 OrcaRouter 是 Flash-Next 的变体，
不是额外的顶层家族。

| 家族 | 可用性证据 | 目录与限制 |
| --- | --- | --- |
| Qwen3.8-Flash-Next | [setup.py](../terminal/setup.py) 中的目录条目、模型指南与后端文档 | [MODELS.md](MODELS.md)、[QUANTS.md](QUANTS.md)、[GYRO.md](GYRO.md)、[NVFP4.md](NVFP4.md)、[ORCA.md](ORCA.md)。 <!-- cap:summary:qwen38 -->Qwen3.8-Flash-Next 在桌面应用与 Terminal 中运行。硬件：Windows 上的 NVIDIA；Linux 上的 NVIDIA；NVIDIA DGX Spark (GB10)；Windows 上的 AMD（RX 6000、7000 与 9000，Ryzen AI Max）；Linux 上的 AMD（RX 6000、7000 与 9000、Radeon AI PRO R9700、Ryzen AI Max）；Linux 上的 Intel Arc（Arc A 系列与 B 系列）；Apple silicon（M1 或更新、macOS 15 或更新）。包存在但未测：Windows 上的 Intel Arc。各硬件的限制与测量：[CAPABILITIES.md](CAPABILITIES.md#qwen38)<!-- /cap --> |
| Qwen3.6-35B-A3B | [setup.py](../terminal/setup.py) 中 `OWN_PATH_FAMILIES` 里的 `qwen36` | [QWEN36.md](QWEN36.md)。 <!-- cap:summary:qwen36 -->Qwen3.6-35B-A3B 在桌面应用与 Terminal 中运行。硬件：Windows 上的 NVIDIA；Linux 上的 NVIDIA；Windows 上的 AMD；Linux 上的 AMD。包存在但未测：NVIDIA DGX Spark。不能运行于：Linux 上的 Intel Arc、Windows 上的 Intel Arc、Apple silicon。各硬件的限制与测量：[CAPABILITIES.md](CAPABILITIES.md#qwen36)<!-- /cap --> |

本页没有说明的字段是**未知**，不是零，也不是不支持。DeepSeek Harness 是一个编码工具；它的存在
不确立对某个特定 DeepSeek 模型的支持。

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
| Qwen3.8-Flash-Next | ISTA-DASLab，原版 | `qwen` | Q2_0、IQ2_XS、IQ3_XXS、IQ3_S |
| Qwen3.8-Flash-Next | ISTA-DASLab，Coder | `coder` | IQ1_M；为编码裁剪，代码之外较弱 |
| Qwen3.8-Flash-Next | Unsloth | `unsloth` | UD-IQ4_XS、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、Q8_0 |
| Qwen3.8-Flash-Next | Gyro / agentionai | `gyro` | Gyro-S、Gyro-M；后端专属验证在 [GYRO.md](GYRO.md) |
| Qwen3.8-Flash-Next | Swift 1.5 / UkisAI | `swift` | IQ2_XS、IQ3_XXS、IQ3_S；一个微调，不只是量化 |
| Qwen3.8-Flash-Next | NVFP4 | `nvfp4` | NVFP4、NVFP4-NVIDIA、NVFP4-QAD；仅 NVIDIA |
| Qwen3.8-Flash-Next | OrcaRouter Uncensored | 手工转换 | IQ3_XXS；不是安装器菜单选项 |
| Qwen3.6-35B-A3B | Unsloth | `qwen36` | UD-Q4_K_XL、UD-Q6_K_XL、Q8_0 |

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