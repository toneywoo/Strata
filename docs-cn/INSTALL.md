# 安装 Strata

> 译自 [docs/INSTALL.md](../docs/INSTALL.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

这一页给所有安装或更新 Strata（0.2.49 版）的人。要图形界面就用**桌面应用**，要 `strata launch`
与编程工具就用 **Terminal**。两者都用发布的引擎包。普通安装不需要源码检出或启动用的 `.bat` 文件。

## 快速开始

| 我想要 | 这样做 |
| --- | --- |
| 一个能聊天的窗口 | Windows 上运行 `winget install Niko1221.Strata`，或从[最新发布](https://github.com/Niko1221/Strata/releases/latest)下载安装器（[步骤](#应用)） |
| 终端、或我的编程工具 | 运行一行安装命令，然后 `strata launch`（[步骤](#terminal)） |

[需求](#你需要什么) · [官方下载来源](#官方下载来源) · [桌面应用](#应用) · [Terminal](#terminal) ·
[更新](#更新) · [文件与文件夹](#东西存在哪里) · [从源码构建](SOURCE_INSTALL.md)

## 官方下载来源

Strata **没有独立的下载网站**。Strata 的安装器、脚本、容器与模型**只**从这些官方来源获取：

- **GitHub Releases（安装器、Terminal 脚本、引擎包）：** [github.com/Niko1221/Strata/releases](https://github.com/Niko1221/Strata/releases/latest)
- **Windows Package Manager（WinGet）：** `winget install Niko1221.Strata`
- **官方 Docker 镜像：** `ghcr.io/niko1221/strata`（[Docker 指南](DOCKER.md)）
- **模型文件：** [huggingface.co/strata-engine](https://huggingface.co/strata-engine) 与 Strata 内置的 SHA-256 钉住的 Hugging Face 与 ModelScope 仓库（[安全与隐私](SAFETY.md#下载如何被校验)）

使用 Strata 名字的第三方仿冒网站（如 `strata-ai[.]net`）**与 Strata 无关联**，
已有它们传播恶意软件的报告。下载或运行任何安装器之前，先核对 URL 是 `github.com/Niko1221/Strata`。

## 你需要什么

| 电脑 | 指南 |
| --- | --- |
| 带 NVIDIA RTX GPU 的 Windows 10/11 或 Linux x86-64 | 用应用或 Terminal。适配你卡的引擎会替你下载。[更老的 NVIDIA 卡](OLDER_GPUS.md)用 CUDA 12 引擎。 |
| 带受支持 AMD Radeon 的 Windows 或 Linux x86-64 | [AMD 指南](AMD_HIP.md)，含卡与包的对照表。 |
| Linux x86-64 带 Intel Arc | [Intel Arc 指南](INTEL_ARC.md)；安装驱动/计算运行时并核对模型准备要求 |
| Apple Silicon Mac，macOS 15 或更新 | [Mac 指南](MAC.md)。macOS 15 受支持；在它上面 Qwen 引擎读提示词更慢（我们的测量约 10 倍），因为一个 macOS 26 的特性是关着的。Intel Mac 不受 Mac 包支持。 |
| AMD Ryzen AI Max / Strix Halo | [Strix Halo 指南](STRIX_HALO.md) |
| NVIDIA DGX Spark（Linux ARM64） | [DGX Spark 指南](DGX_SPARK_LINUX.md)。用 Terminal；ARM64 Linux 没有桌面应用。 |

内存与磁盘需求取决于**模型、量化、上下文与启用的功能**。核对
[哪个模型放得下](MODELS.md#按内存挑选)；下载体积不等于内存占用。统一内存只计一次。
用 SSD，并给辅助文件与模型准备留出余量。Terminal 的 `--plan` 会打印缺什么。

安装一个支持你所选包的显卡驱动。CUDA 13 包要求 NVIDIA 驱动 580 或更新；
更老的 NVIDIA 卡用 CUDA 12。AMD 与 Intel 的要求在它们的指南里。打包的 GPU 运行时
不能替代硬件驱动。模型与更新需要联网下载。

## 应用

**Windows（WinGet——推荐）：**

```powershell
winget install Niko1221.Strata
```

WinGet 对照微软软件包仓库校验安装器的 SHA-256 哈希，安装 Strata 时没有浏览器 SmartScreen 提示。
之后用 `winget upgrade Niko1221.Strata` 或在应用内更新。

**直接安装器（Windows、Linux、Mac）：**

1. 打开[最新发布](https://github.com/Niko1221/Strata/releases/latest)。
2. 下载适配你系统的单一安装器。每个系统一个，不是每块显卡一个：
   - **Windows：**运行 `Strata-0.2.49-windows-x64-setup.exe`。它为你的用户安装，不需要管理员权限。
   - **Linux：**把 `Strata-0.2.49-linux-x86_64.AppImage` 设为可执行，然后打开它。若 FUSE 不可用，
     用 `--appimage-extract-and-run` 运行下载的文件。[Linux 帮助](TROUBLESHOOTING.md)。
   - **Mac：**打开 `Strata-0.2.49-macos-arm64.dmg`，把 Strata 拖进"应用程序"，然后打开它。[Mac 帮助](MAC.md)。
3. Windows 与 Linux 的安装器里面没有引擎。首次启动时应用显示适配你
   显卡的引擎及其大小和一个**下载**按钮，带进度与续传。如果你已经下载了
   引擎文件，选**我已有这个文件**，它就能离线安装。Mac 文件里面带着它那个小的
   Metal 引擎。
4. 选一个模型与它的存储文件夹，让它下载，然后开聊。

发布页上的 `strata-engine-…` 与 `strata-control-…` 压缩包是组件，不是安装器。
首次安装与更新用的是同一个安装文件。Intel 桌面安装器还没有；Intel Arc
只在 Linux 上跑，经由 [Terminal](INTEL_ARC.md)。

首次启动可能花一些时间检查并准备大的模型文件。留意它的进度与日志；每个模型
或每台电脑都没有固定的启动时间。关闭桌面应用会停掉它管理的引擎。

在兼容的包放得下时，这里推荐的提供方顺序是 **ISTA-DASLab、Unsloth、Gyro，然后其他**。
应用当前的推荐可能不同；想要特定提供方时请显式选择模型。

## Terminal

安装一次，然后用 `strata launch`。Terminal 自带 Python，并为你的电脑下载引擎。

**Linux / Mac**

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

**Windows PowerShell**

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Windows 上之后要开一个**新终端**。Linux 与 Mac 上，若找不到 `strata`，用安装器打印的
完整路径（通常是 `~/.local/bin/strata`），或把那个文件夹加进 shell 的 PATH。

```sh
strata launch
```

跟着界面选模型、上下文、存储文件夹与访问设置。启动后监控器会打开。
用 Strata 打印的地址；默认的本地端点是 `http://127.0.0.1:8080`。
Terminal 只在你加 `--open` 时才打开浏览器。

给脚本或 AI 智能体用，先在下载前检视一份计划。这个例子显式选 ISTA-DASLab 的 Q2_0：

```sh
strata launch --family qwen --model q2_0 --plan
strata launch --family qwen --model q2_0 --yes --no-tui
```

`--no-tui` 让服务器留在后台运行。查看它、连接一个工具、或停掉它：

```sh
strata launch --status
strata connect
strata launch --stop
```

若一个模型已经以不同设置在跑，加 `--restart` 替换那次运行；单用 `--yes` 不会
重启它。重启会打断当前回答。见[全部启动选项](TERMINAL_LAUNCH.md)、
[Terminal 高级命令](TERMINAL.md)与[智能体安装](AI_SETUP.md)。

## 更新

**桌面应用：**打开设置找到更新控件，检查更新，使用它提供的应用或引擎更新
（Windows 上用 WinGet 的话，也可以运行 `winget upgrade Niko1221.Strata`）。
替换引擎前先卸载在跑的模型。你的模型文件与设置会保留。

**Terminal：**

```sh
strata update --check
strata update
strata --version
```

有模型已加载时，`strata update` 会说明是哪个模型、在停掉它之前先询问、在模型继续
服务的同时下载新引擎、干净地停掉它、更新，然后问是否以同样的设置再次启动
（答否它就保持停止；启动命令会打印出来）。若更新失败，旧引擎继续在用，
模型可以再次启动。启动监控器与启动屏幕在有更新的引擎可用时显示一行安静的提示；
在监控器里按 `u` 更新。在脚本里什么都不问：单用 `--yes` 绝不会停掉模型
（退出码 7，什么都没变）；`--stop-model` 允许更新停掉它，`--start-again`
随后再启动它（没能再启动则退出码 8）。下一条 Terminal 命令使用更新后的
Control 组件。应用、Control 与引擎各有独立的版本号，所以它们可以不同。
特定模型的引擎（如 Qwen4）是有自己版本号的独立组件。要看装了哪些引擎，
打开**设置 → 引擎**或运行 `strata components engines`。

用 `strata components rollback` 回到上一个引擎。见[更新细节](../tools/packaging/UPDATES.md)。
源码检出有[另行的更新流程](SOURCE_INSTALL.md#更新)。

## 东西存在哪里

| 项目 | 默认位置 |
| --- | --- |
| 桌面聊天与宿主状态 | `~/.strata`（或 `STRATA_HOME`） |
| 引擎组件，Windows | `%LOCALAPPDATA%\Strata\components` |
| 引擎组件，Linux / Mac | `$XDG_DATA_HOME/strata/components`，通常是 `~/.local/share/strata/components` |
| Terminal 文件 | `components` 旁边的 `terminal` 文件夹；安装器打印确切路径 |
| 模型 | 在应用或启动界面里选的文件夹；已有的模型库会被复用 |

桌面应用通常为一个新模型库提议 `Documents/Strata/Models`。Terminal 会发现
此前安装存下的文件夹。用应用或 `strata models list` 显示的路径，不要用想当然的
文件夹名。`--data-dir` 改变新下载的去向；除非加 `--move-data`，它不移动已有模型。
见[模型发现](TERMINAL_LAUNCH.md#你已有的模型)。

## 更老的 CPU

预构建的 x86-64 Strata 引擎的 CPU 专家内核要求 **AVX2、FMA 与 F16C**（Intel Haswell / 第四代 Core
2013 年或更新，AMD Excavator / Zen 2017 年或更新）。更老的 x86-64 处理器（如 Intel Ivy Bridge / Xeon
E5 v2、Sandy Bridge 或 Nehalem）会在引擎启动时以 ISA 错误退出。

在更老的 CPU 上运行是**实验性的，而且明显更慢**。如果你想在无 AVX2 的 CPU 上测试，从
[源码检出](SOURCE_INSTALL.md)构建并传入 `STRATA_ISA_FLOOR`（例如 `STRATA_ISA_FLOOR=avx` 或
`STRATA_ISA_FLOOR=sse41`），让 CMake 按你处理器的指令集编译 CPU 内核。

## 更多选项

- [Docker](DOCKER.md)
- [从源码检出构建或运行](SOURCE_INSTALL.md)
- [多块 GPU](MULTI_GPU.md)
- [故障排查与日志](TROUBLESHOOTING.md)
- [模型兼容性](MODELS.md)