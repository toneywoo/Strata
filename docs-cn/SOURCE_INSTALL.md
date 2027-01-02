# 从源码检出的安装与构建

> 译自 [docs/SOURCE_INSTALL.md](../docs/SOURCE_INSTALL.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

用这份指南来开发 Strata 的代码，或维护基于源码的安装。它是给开发者的。
如果只是想使用 Strata（0.2.49 版），请安装[桌面应用或 Terminal](INSTALL.md)。已安装的应用不使用 `START-HERE.bat`。

仓库里有 `START-HERE.bat`、`UPDATE.bat` 与 `setup.sh`。（`SETUP.bat` 与 `update.sh` 随 0.2.16 的文件夹
布局消失了：`START-HERE.bat --setup` 与 `./setup.sh --setup` 做原来 `SETUP.bat` 的事，
`START-HERE.bat --update` 与 `./setup.sh --update` 做原来 `update.sh` 的事。）
从克隆或解压出来的**源码文件夹**里运行它们。它们可能安装依赖、准备模型文件，
并获取或构建引擎。下载之前先检查[模型要求](MODELS.md)。

## 快速开始

| 我用 | 在源码文件夹里运行 |
| --- | --- |
| Windows | `START-HERE.bat`（[步骤](#源码windows)） |
| Linux | `./setup.sh`（[步骤](#源码linux)） |
| Mac（Apple Silicon） | `./setup.sh`（[步骤](#源码mac)） |
| 想测试改动的源码构建 | `./setup.sh --build --no-start`（[步骤](#在-linux-上从-git-构建想试用某个-pull-request-或改代码)） |
| 更新 | `UPDATE.bat` 或 `./setup.sh --update`（[步骤](#更新)） |

## 源码：Windows

1. 克隆[仓库](https://github.com/Niko1221/Strata)，或下载并解压它的源码压缩包。
2. 打开源码文件夹，运行 `START-HERE.bat`。
3. 选择一个受支持的模型、存储文件夹与设置。设置进行期间保持窗口打开。

要显式使用 ISTA-DASLab 原版 Flash-Next 包，在该文件夹的命令提示符里：

```bat
START-HERE.bat --family qwen --model Q2_0
```

选择适合你机器的包；Q2_0 只是示例，不是普适的最低内存选项。
在 PowerShell 里，给包装脚本加上 `.\` 前缀，例如 `.\START-HERE.bat`。
`SETUP.bat` 会重新打开设置以添加模型或更改设置。包装脚本可以复用已有安装；
首次启动与之后的加载时间取决于包、磁盘、内存与后端。加载模型可能要花几分钟。
对已安装的模型再次运行时，设置会预选已安装的尺寸并标记为 "(installed)"，`--yes` 直接采用：
重复运行不会把模型挪到推荐尺寸。

当没有现成引擎适配这台电脑时，设置会编译一个。这需要带 C++ 工作负载的 Visual Studio 2022 Build Tools；
Visual Studio 2019 太旧（源码是 C++20）。有 CUDA toolkit 时，CUDA 13.0 到 13.2 只接受 Visual Studio 2022，
Visual Studio 2026 从 CUDA 13.3 起可用。仅 CPU 的图像编码器（电脑上没有 CUDA toolkit）用 MSVC 构建，
任何带 C++ 工具的 Visual Studio 都行。如果设置找不到它能用的安装，运行前先指名文件，例如
`set STRATA_VCVARS=C:\Program Files\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat`。
设置只在该文件存在时使用它；路径写错会被当作根本没有构建工具。

## 源码：Linux

克隆或解压源码，进入它的文件夹，然后运行：

```bash
./setup.sh
```

在 Debian 与 Ubuntu 上，包装脚本可以提出通过 `sudo apt` 安装缺失的系统包。
其他发行版需要先装上等效的依赖。Python 依赖使用检出的 `.venv`。NVIDIA 源码构建需要 CUDA toolkit；
AMD 构建需要 HIP/ROCm。见 [Linux 细节](../docs/DETAILS.md#linux)。

Nix/NixOS 用户可以进入随附的开发环境：

```bash
nix develop -c ./setup.sh
```

### 在 Linux 上从 git 构建（想试用某个 pull request 或改代码）

```bash
git clone https://github.com/Niko1221/Strata.git
cd Strata
./setup.sh --build --no-start
```

`--build` 请求源码引擎而不是现成引擎。`--no-start` 阻止服务；
这仍然是设置过程，可能下载并准备模型。在声称测试过某个代码改动之前，
先检查打印出的路径与生成的配置。发布的引擎无法验证你本地 C++ 文件的改动。

要直接构建 NVIDIA 版（已装好所需的编译器与 CUDA toolkit）：

```bash
cmake -S engine -B build -DCMAKE_BUILD_TYPE=Release -DSTRATA_ENABLE_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=native
cmake --build build --target strata -j8
```

`native` 为这台电脑里的 GPU 构建。要为别的卡指名架构：`75`（RTX 20）、`86`（RTX 30）、`89`（RTX 40）、
`120`（RTX 50），或一个列表如 `"86;120"`。不带这个选项时，构建只针对 RTX 50，配置步骤会如此说明。

用产出的二进制与匹配的模型配置运行。改动 [HIP](AMD_HIP.md)、[SYCL](INTEL_ARC.md) 或 [Metal](MAC.md)
这些后端时，使用相应的构建说明。
请求审阅之前，先遵循[贡献验证要求](../.github/CONTRIBUTING.md)。

要从检出运行 Terminal 监视器：

```bash
.venv/bin/pip install -r terminal/requirements-monitor.txt
STRATA_PYTHON="$PWD/.venv/bin/python3" terminal/bin/strata monitor --url http://127.0.0.1:8080
```

## 源码：Mac

使用带 macOS 15 或更新系统的 Apple Silicon Mac（在 macOS 15 上，Qwen 引擎读提示词比 macOS 26 慢约 10 倍；
见 [MAC.md](MAC.md#限制此版本)）。先安装一次 Apple 的 Command Line Tools：

```bash
xcode-select --install
```

然后在源码文件夹里运行 `./setup.sh`。macOS 使用自己的设置实现并构建 Metal 引擎；
它的选项与模型准备和 Windows/Linux 不同。阅读 [MAC.md](MAC.md#安装)
与 `./setup.sh --help`。发布的应用与 Terminal 不需要编译器。

## AMD 卡

Windows 上用 `START-HERE.bat`，Linux 上用 `./setup.sh`。源码设置会检测受支持的 Radeon 卡；
在混品牌电脑上 `--backend hip` 显式选择 HIP。构建依赖、架构支持与
测量数据在 [AMD_HIP.md](AMD_HIP.md) 里。Ryzen AI Max 用 [Strix Halo 指南](STRIX_HALO.md)。

不要假设每种 AMD 卡、量化或特性都经过验证。遵循确切的后端指南。
Intel Arc 是单独的 Linux SYCL 路线，有自己的[模型准备说明](INTEL_ARC.md)。

## 两张或三张卡

源码设置用 `--gpus` 选择同一受支持后端的多张卡：

```bash
./setup.sh --gpus 0,1
```

Windows 上等价的是 `START-HERE.bat --gpus 0,1`。已安装的 Terminal 则用
`strata launch --gpu 0,1`。Main/Helper 角色、内存限制与测量数据在 [MULTI_GPU.md](MULTI_GPU.md) 里。
多张卡并不总是比一张快；测量你关心的工作负载。

## Docker（Linux）

发布的镜像、GPU 访问与容器构建说明用 [DOCKER.md](DOCKER.md)。
容器是一条独立的安装路线。Intel 的模型准备与主机驱动要求仍然适用。

## 较旧的 CPU（实验性）

现成的 x86 引擎要求 AVX2。源码设置可以在较旧的 CPU 上构建实验性的 AVX 或 SSE4.2 路径；
这并不能让每个模型包都兼容。Q2_0 的 CPU 要求与 i-量化不同。
相关硬件见 [CPU 与构建说明](../docs/DETAILS.md)与[旧 GPU 指南](OLDER_GPUS.md)。
报告实验性构建时，记录实际的 CPU、编译器、模型与验证结果。

### 用 `strata launch` 运行你自己构建的引擎

`strata launch` 和桌面应用启动的是安装在 Strata 组件文件夹里的引擎，不是你检出里的那个。要用你自己的构建，
运行 `strata components add-build <文件夹>`，其中文件夹里放着你构建的引擎程序（`strata`、它的库和 `BUILD.json`）。
Strata 先检查这个程序能在这台电脑上运行（`strata --version`）、且适用于这台电脑的显卡种类。然后
把它作为本地引擎复制进来（不经 Strata 签名），此后一直使用它。`strata components engines` 与 `strata doctor` 会把它显示为
本地构建。Strata 绝不会自行切换到本地构建，即使它比发布的引擎更新也一样。
`strata components use newest` 回到发布的引擎，`strata components remove <文件夹>` 删除本地构建。

## 更新

替换之前先停止运行中的源码引擎。Windows 上运行 `UPDATE.bat`，Linux 与 Mac 上运行 `./setup.sh --update`。
在 Git 检出里，更新器可以拉取源码改动、更新依赖并刷新已安装的配置，而不用
启动模型。源码 ZIP 不能拉取 Git 历史：改为解压更新的源码压缩包。
在检出之间迁移时，保留你的配置与数据位置。

自 0.2.16 起，检出里每个部分各有一个文件夹（`app/`、`engine/`、`terminal/`、`docs/`、`tools/`）。按旧位置
指名文件的运行配置在引擎重启之前仍能用，之后就会打不开该文件：expert profile 从
`data/expert-profile.bin` 挪到了 `terminal/data/expert-profile.bin`，服务器从 `serve/server.py` 挪到了 `terminal/serve/server.py`。
从 0.2.15 或更旧版本更新之后，把这类路径（以及服务单元的 `ExecStart`）指向新位置。

如果你改过引擎代码，重新构建它并再次确认可执行文件路径。源码文件已更新
并不能证明运行中的引擎包含了那些改动。桌面与 Terminal 的组件更新
在 [INSTALL.md](INSTALL.md#更新) 里单独说明。

## 东西都存在哪

源码设置把模型运行配置（`strata-<model>.json`）、启动脚本（`run-<model>.bat` / `.sh`）与
日志写在检出里。模型、包与草稿数据通常放在旁边的 `Strata-data`，或 `--data-dir`
选择的位置。依赖与构建产物留在源码安装里。

这些是源码路径。桌面应用与已安装的 Terminal 使用[发布版数据位置](INSTALL.md#东西存在哪里)。
编辑配置前先备份：设置会重写它拥有的字段。不要在日志里发布 API 密钥或私有路径。

## 设置会问什么

设置会探测机器并给出兼容的选项。列表随平台、可用内存与模型
目录而变化；它不是固定的两模型菜单。接受之前阅读建议的下载、内存占用与设置。
关于文档推荐，兼容的包合适时优先 ISTA-DASLab，其次 Unsloth、Gyro 等。
可执行文件的默认值可能不同，所以在这个选择要紧时显式选择家族。

## 为你的电脑调优

只在后端支持的地方使用源码设置的 `--calibrate`。Terminal 的调优则用
`strata launch --tune quick` 或 `--tune thorough`；那是分开的接口。调优可能花相当多的
时间，且应使用与目标工作负载相同的硬件与模型配置。

## 不问就给的选项

用 `--help` 运行相应的包装脚本，查看该操作系统上的完整选项。常见的源码示例：

```bat
START-HERE.bat --family qwen --model IQ3_XXS --context 32768 --vision no
START-HERE.bat --setup
```

```bash
./setup.sh --family qwen --model IQ3_XXS --context 32768 --vision no
./setup.sh --no-start
```

`--yes` 接受设置的推荐回答，可能开始大体积下载。只在选好包与
存储位置之后使用它。把源码 flag（`--gpus`、`--vision yes|no`、数字 `--context`）与
[Terminal flag](TERMINAL_LAUNCH.md)及原始引擎选项分开。