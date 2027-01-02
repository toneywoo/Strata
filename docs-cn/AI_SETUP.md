# 为用户安装 Strata

> 译自 [docs/AI_SETUP.md](../docs/AI_SETUP.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

当用户让 AI agent 安装 Strata（0.2.49 版）时使用本指南。有两条发布路线。选一条；
不要从源码检出开始。

- **Terminal 与 `strata launch`**（下文）。这是有 shell 的 agent 的路线。
- **桌面应用。**每个系统一个安装器：`Strata-0.2.49-windows-x64-setup.exe`、
  `Strata-0.2.49-linux-x86_64.AppImage`、`Strata-0.2.49-macos-arm64.dmg`，取自
  [最新发布](https://github.com/Niko1221/Strata/releases/latest)。Windows 与 Linux 安装器不带
  引擎：首次启动时应用显示用户显卡的引擎并下载它，或安装用户已有的文件（"我已经有文件了"）。
  细节：[INSTALL.md](INSTALL.md)。

模型可用性、提供方偏好与 API 细节在 [AI_REFERENCE.md](AI_REFERENCE.md)。

## 1. 检查计算机与所要求的模型

- 检查 OS、CPU 架构、显卡、驱动、可用 RAM/显存与空闲磁盘空间。
- 用[硬件指南](INSTALL.md#你需要什么)。Linux 与 Windows 包是 x86-64；Mac 包是
  Apple Silicon，需要 macOS 15 或更新（macOS 15 上 Qwen 引擎读提示词慢约 10 倍，见
  [MAC.md](MAC.md#限制此版本)）。较旧的 GPU、Intel Arc 与低内存机器有各自的限制。
- 模型支持与硬件支持是两回事。 <!-- cap:summary:qwen36 -->Qwen3.6-35B-A3B 在桌面应用与 Terminal
  中运行。硬件：Windows 上的 NVIDIA；Linux 上的 NVIDIA；Windows 上的 AMD；Linux 上的 AMD。
  包存在但未测：NVIDIA DGX Spark。不能运行于：Linux 上的 Intel Arc、Windows 上的 Intel Arc、
  Apple silicon。各硬件的限制与测量：[CAPABILITIES.md](CAPABILITIES.md#qwen36)。<!-- /cap -->
- 检查**所选包**的内存与磁盘需求。不要把 Flash-Next 的估计沿用到每个家族。
  统一内存是一个池子，不是 RAM 加显存。下载完成不等于模型能运行。
- 保持默认的仅本地访问。只在用户要求时经网络共享服务器；超出 localhost 建议用 API key，
  并解释任何有意使用 `--no-api-key` 的情形。
- 说明大体积下载，并遵循用户已有的授权与网络/存储约束。
  不要把安装驱动或系统构建工具当作普通 Terminal 安装的不请自来的副作用。

## 2. 安装 Terminal

安装器下载一个私有 Python 运行时与 Control，校验发布的校验和与签名源，
并安装到用户的主文件夹。引擎与模型在启动期间获取。

**Linux / Mac：**

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

**Windows PowerShell：**

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Windows 上打开一个新终端。Linux 与 Mac 上如果 `~/.local/bin` 不在 PATH 里，用安装器打印的
完整可执行路径。用 `strata --version` 与 `strata launch --help` 确认。
不要在已安装的应用或 Terminal 里找 `START-HERE.bat`：两者都不包含它。

## 3. 选择兼容的包并检查计划

保留用户的模型与提供方选择。否则在包适合所选模型与计算机时，优先
**ISTA-DASLab → Unsloth → Gyro → 其他**。这是维护者的推荐政策；当前可执行的默认值
可能不同。Gyro 是省内存的回退，目前更慢，不是一般性的速度推荐。

| 选择 | 显式的启动选择 |
| --- | --- |
| Qwen4-35B-A3B（Strata / GSQ-RCO / Unsloth v3.5） | `--family qwen4-35b-a3b --model Compact`（或 `GSQ-RCO-Q3_K` / `GSQ-RCO-Q4_K_S` / `UD-Q4_K_XL`） |
| Mistral 5 NemoChonk Nano（GSQ-RCO / Strata） | `--family nemochonk --model GSQ-RCO-IQ3_S`（或 `Ultra` / `Compact`） |
| ISTA-DASLab Qwen3.8-Flash-Next | `--family qwen --model q2_0`（或 `IQ2_XS` / `IQ3_XXS` / `IQ3_S`） |
| ISTA-DASLab Coder | `--family coder --model IQ1_M` |
| Unsloth Qwen3.8-Flash-Next | `--family unsloth --model UD-Q4_K_XL`（检查该包的后端限制） |
| Gyro Qwen3.8-Flash-Next | `--family gyro --model Gyro-S` |
| Tencent Hy4.1-Flash（GSQ-RCO / AngelSlim / Xylolabs） | `--family hy4-flash --model GSQ-RCO-IQ2_S`（或 `IQ2_CH` / `IQ4_XS`） |
| DeepSeek-V4.1-Flash-1214（GSQ-RCO） | `--family deepseek41 --model GSQ-RCO-IQ1_S`（或 `IQ1_M` / `IQ2_XXS`） |
| Meta Muse-Glimmer 1.5 30B（GSQ-RCO / Unsloth / Meta） | `--family glimmer --model GSQ-RCO-IQ3_S`（或 `UD-Q4_K_XL` / `NVFP4`） |
| Ling 3.2 Air | `--family ling-3.2-air --model SQ-96` |
| Inkling 2 Mini | `--family inkling-2-mini --model SQ-20`（或 `SQ-15` / `SQ-10` / `GSQ-RCO-IQ3_S`） |
| Unsloth Qwen3.6（次级目录） | `--family qwen36 --model UD-Q4_K_XL` |

这些是选项，不是把每行都装一遍的指令。完整清单与内存估计在
[MODELS.md](MODELS.md)。例如，检查 ISTA-DASLab Q2_0 的计划：

```sh
strata launch --family qwen --model q2_0 --context 32k --plan --output json
```

检查解析出的家族、模型、存储文件夹、上下文、读图器与缺失的下载。如果计划点名
一个不可用的后端，不要当作兼容性已确认而继续。Intel Arc 有已发布的 Linux
引擎，但模型准备仍有特殊要求：[INTEL_ARC.md](INTEL_ARC.md)。

## 4. 启动它

在计划与用户的计算机和所要求的配置匹配之后：

```sh
strata launch --family qwen --model q2_0 --context 32k --yes --no-tui
```

`--no-tui` 打印地址并在启动后返回，服务器继续在后台运行。模型获取期间保持
启动进程活着；大下载与准备可能花很长时间。轮询进度
与日志，而不是承诺一个普适的启动时间。重复一次被中断的启动会续上已完成的工作。

有用的选项：

| 选项 | 含义 |
| --- | --- |
| `--model-path PATH` | 使用已有的受支持模型文件；文件名匹配本身不证明兼容 |
| `--data-dir PATH` | 新下载的文件夹；除非同时给出 `--move-data`，已有文件留在原地 |
| `--vision on\|off\|gpu\|cpu` | 读图（受支持的家族上默认在所有显存大小上动态弹性 GPU 视觉；显式的 `cpu` 或 `off` 总是获胜） |
| `--gpu 0,1` | 选定的 GPU（匹配的 dual NVIDIA 卡在 Qwen4 与 NemoChonk 上自动启用 `TP=2`）；不要在这里用源码 setup 的 `--gpus` 写法 |
| `--parallel N` | 要求的并发槽数（单 GPU CUDA NemoChonk 上 1–4，Qwen4/Flash-Next 上 1–8）；检查实际装得下且启动得了的数量 |
| `--api-key-env NAME` | 从环境变量 `NAME` 读 API key（失败关闭；避免把明文秘密持久化在 `launch/*.json` 里） |
| `--save-preset NAME` | 保留这些启动选择供以后用 |
| `--open` | 启动后打开服务器的浏览器页 |
| `--restart` | 用不同的设置替换一个已在运行的启动；会中断活跃的回答 |

`--yes` 本身不授权一次重启。当模型已在运行时，先检查它的状态再用
`--restart` 或 `--stop`。已安装发布的完整清单用 `strata launch --help`。

## 5. 验证运行中的服务

```sh
strata launch --status
strata doctor --live
```

检查打印的地址与模型，然后在该地址上查询 `/health` 与 `/v1/models`。默认端口下：

**Linux / Mac：**

```sh
curl -fsS http://127.0.0.1:8080/health
curl -fsS http://127.0.0.1:8080/v1/models
```

**Windows PowerShell：**

```powershell
Invoke-RestMethod http://127.0.0.1:8080/health
Invoke-RestMethod http://127.0.0.1:8080/v1/models
```

受保护的端点用配置的凭据。确认模型已加载，然后发送一个真实请求
或运行下文相关的工具检查。**仅退出码 0 不够：**在没有可用引擎时，launch 可能在下载模型后
结束而不启动它。把这报告为已下载，而不是已安装并验证。

## 6. 连接一个工具

```sh
strata connect
strata connect opencode
strata connect opencode --check --output json
```

第一条命令列出适配器；第二条打印设置；第三条发送一次提示词与工具调用检查。用
用户实际需要的适配器。`--write` 更改那个工具的配置并保留备份；在用户的
授权范围内使用它。打印的配置与早前的厂商测试不是对当前服务器的一次成功检查。

- OpenAI 兼容客户端：用打印的服务器地址加 `/v1`。
- Anthropic 兼容客户端：用服务器根；客户端自己加 `/v1/messages`。
- 启用时使用实际的 API key。工具标识符与限制：[连接指南](TERMINAL_LAUNCH.md#连接你的应用strata-connect)。
- Flash-Next 的模板默认思考开启、力度 `xhigh`；`high` 映射到 `xhigh`。请求、共享 Chat
  设置与运行配置设置可以覆盖默认值。不要在未检查的情况下断言一个采样配置。

## 7. 交接、更新或停止

告诉用户哪个模型在运行、它的文件在哪里、它的地址、工具检查的结果如何，
以及任何限制。

```sh
strata launch --preset NAME
strata launch --status
strata launch --stop
strata update --check
strata update --want-shape q4_lite   # install or update a specific model-shape engine
```

`strata update` 之前停掉活跃的模型。想要钉住 GGUF 文件的选装字节范围增量更新，设 `STRATA_DELTA_UPDATE=1`。很旧的 Terminal 需要重跑安装器；见
[更新](INSTALL.md#更新)。凭据只展示给目标用户；从共享的日志与报告中脱敏。

## 8. 仅源码与不受支持的配置

源码构建是另一条工作流：[SOURCE_INSTALL.md](SOURCE_INSTALL.md)。`START-HERE.bat`、`SETUP.bat`、
`UPDATE.bat`、`setup.sh` 与生成的 `run-<model>` 脚本属于那条工作流。不要把它们的 flag 传给
`strata launch`，不要承诺源码构建会支持一个未知模型，也不要把仅源码的命令描述成
已安装应用的命令。如果缺少所需的后端或产物，确切说明缺什么。
