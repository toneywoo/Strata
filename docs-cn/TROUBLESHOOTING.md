# 故障排查

> 译自 [docs/TROUBLESHOOTING.md](../docs/TROUBLESHOOTING.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

这一页给安装或启动失败、或回答出毛病的人。在下面找你的症状。每条给一个修法。
从你安装时走的路线开始：[桌面应用或 Terminal](INSTALL.md)，或[源码检出](SOURCE_INSTALL.md)。
正常发布用应用或 `strata launch`、不需要 `.bat` 文件。详细的引擎错误在
[引擎参考](../docs/DETAILS.md#troubleshooting)。

**快速检查。** 运行这些并把输出留给缺陷报告：

```sh
strata --version
strata doctor --live
strata launch --status
```

## 桌面应用与 Terminal

**在 Windows 上，应用仍然用旧的 Documents 文件夹作工作区。**
如果你移动了 Documents，创建你想用的文件夹，例如 `D:\Documents\Strata\Workspace`。
在 Windows 里打开 **Edit environment variables for your account**，添加一个名为
`STRATA_WORKSPACE` 的用户变量，值是那个文件夹的完整路径。完全退出 Strata，再从
已经读到该变量的会话重新打开它。必要时先注销 Windows 再重新登录，然后才重开 Strata。

应用把这个文件夹当作默认工作区。你已经保存的文件与工作区留在它们原有的路径。
要在已有的工作区列表里用移动后的文件夹，在侧边栏选择**添加工作区文件夹**。

**找不到 `START-HERE.bat` 或 `SETUP.bat`。**
打开已安装的 Strata 应用，或运行 `strata launch`。那些包装脚本在源码仓库里、不是应用的
启动路径。全新桌面安装请下载适配你系统的单一安装器
（`Strata-0.2.49-windows-x64-setup.exe`、`Strata-0.2.49-linux-x86_64.AppImage` 或 `Strata-0.2.49-macos-arm64.dmg`），
不是 `strata-engine-…` 压缩包。

**找不到 `strata`。**
Windows 上安装后开一个新 PowerShell 窗口。Linux 或 Mac 上用安装器打印的完整路径，
通常是 `~/.local/bin/strata`，需要时把 `~/.local/bin` 加进 PATH。核对 `strata --version`。

**警告说 Strata "couldn't find an engine for this computer"。**
引擎是跟你的显卡说话的那部分。Strata 只警告、照样下载模型，模型文件留在你的电脑上，
但在正确的引擎装好之前模型可能跑不起来。常见原因是：还没装引擎且更新源没有适配你卡的、
找到的引擎是别的品牌的卡、或显卡驱动太老。在应用里打开设置、然后引擎。在 Terminal，
消息点名下一步：运行 `strata update` 再重新开始。运行 `strata doctor --live` 与
`strata update --check` 看选中的 GPU 与驱动，并核对[后端指南](INSTALL.md#你需要什么)。
受支持的路径包括 Apple Silicon 与 Linux 上的 Intel Arc，所以别以为没有 NVIDIA 或 AMD
独立卡机的机器都不受支持。若电脑没有 Strata 能用的显卡（只有 Intel UHD 或 Iris 芯片、
虚拟机、或 Windows on ARM），Strata 会这么说、也没有东西可装。在宣布安装成功之前，
核对 `strata launch --status` 与 `/health`。

**引擎下载在 `github.com` 超时。**
从浏览器或另一台能访问[发布页](https://github.com/Niko1221/Strata/releases/latest)的电脑，
下载适配你的操作系统、GPU 与模型的引擎压缩包。把文件拷贝到出问题的电脑上、不要解包。
在应用首次运行的引擎屏幕上，选择**选择已下载的文件**或**我已有这个文件**。
如果你已经有 `strata` 命令，也可以改用终端安装该压缩包：

```sh
strata components install-file "path/to/engine-archive.tar.gz"
```

Strata 在本地校验签名的包。这只安装引擎，你下载好的模型文件可以保留。

对 Qwen4-35B-A3B，选适配你后端的 `strata-q4-lite-…` 压缩包。它也是移到主 `strata`
可执行文件的 Compact、Balanced 或 Ultra 模型的压缩包。移动后的运行配置仍然引用
`component:strata-q4-lite`。`strata-engine-…` 压缩包带的是另一种模型几何。

**"This model needs a newer engine."（应用），或一个叫 Update engine 的按钮。**
有些模型需要比已装更新的引擎：Gyro 需要 0.1.45.1 或更新，NVFP4 需要 0.1.44，
NVFP4（NVIDIA，为 FP4 训练）需要 0.1.45。最低版本因模型与后端而异，所以核对模型指南
与已装引擎、不只是应用版本。在应用里打开设置、然后引擎、按 Update engine。它会先问、
保留你的模型文件与设置、并要求先卸载在跑的模型。在 Terminal：`strata update --check`
说出会改什么，`strata update` 安装它（试启动通过后才切到新引擎）。若你装的引擎已是
最新而消息还在，更新源还没有适配你卡的更新引擎；报告这个缺的组合。

**一次更新说成功了、但 `strata --version` 还是旧的。**
Terminal 在下一条命令才切到更新后的 Control，所以再跑一次 `strata --version`。若还是
旧的，把一行安装器再跑一次；它保留模型与设置。应用、Control 与引擎各有独立的版本号；
见[更新](INSTALL.md#更新)与[发布说明](https://github.com/Niko1221/Strata/releases)。

**更新后新引擎表现不对。**
停掉模型，然后用应用的回滚控件或 `strata components rollback`。更新会保留它替换掉的
引擎（一代，约 210 MiB）。源码检出的引擎用另行的回滚流程，在 `engine\.previous`：
`python terminal/setup.py --rollback-engine` 把旧的放回来、把新的留在那，再跑一次就
向前切（#670）。[源码安装](SOURCE_INSTALL.md)里有描述。

**Mac 上："Strata is damaged and can't be opened"、"cannot be opened" 或 "unidentified developer"。**
先核对下载的是 Apple Silicon 版、且 macOS 是 15 或更新（[Mac 安装](MAC.md#mac-上的桌面应用与-strata-launch)）。
若消息只关于开发者，文件本身没问题：macOS 给浏览器下载的一切打标，
只让 Apple 检查过的打标程序运行。Strata 的发布构建被 Apple 检查过（"公证"）：把
Strata 拖到"应用程序"再打开；第一次 macOS 问"你确定要打开它吗？"你按"打开"。
未公证的测试构建会说"damaged"。别把它扔进废纸篓。打开 Terminal 应用、去掉标记，
用与你手上东西匹配的那一行（从 Finder 把文件拖进 Terminal 窗口即可打出路径）：

    xattr -dr com.apple.quarantine ~/Downloads/<the .dmg file>        # the .dmg, before opening it
    xattr -dr com.apple.quarantine /Applications/Strata.app           # the app, after dragging it over
    xattr -dr com.apple.quarantine <the folder you unzipped>          # an unzipped Terminal folder

然后再打开。若 macOS 只说"the developer cannot be verified"，也可以试着打开一次、
然后打开 系统设置 > 隐私与安全性、在关于 Strata 的消息旁按"仍要打开"。只从你从
官方发布下载的文件上去标记；单有警告不能说明文件安全或完整。用 `curl ... | sh`
做的安装不带标记、也不需要这些。看你是哪一类：`spctl -a -vv /Applications/Strata.app`
对公证过的构建回答 "accepted" 与 "Notarized Developer ID"。构建如何签名在
[Mac 打包](../tools/packaging/mac/README.md)。

**Linux AppImage 打不开。**
把下载的文件设为可执行。它可能需要 FUSE 2（Ubuntu 22.04 上是 `libfuse2`，更新的
Ubuntu 上是 `libfuse2t64`；包名因发行版而异）。没有 FUSE 就用 `--appimage-extract-and-run`
运行文件。要崩溃日志就带 `--save-logs` 运行；见[日志与缺陷报告](#日志与缺陷报告)。

**桌面应用窗口慢、空白或显示视觉伪影（Linux NVIDIA 或 Windows WebView2）。**
打开**设置 → 通用 → 窗口绘制**，在**自动**、**显卡**与**处理器**之间切换，然后重启 Strata：
- **Linux（NVIDIA / Wayland / X11）：** 加载了 NVIDIA 驱动时，自动用处理器绘制，以避免空白的
  WebKitGTK 窗口。如果你的系统有更新的 WebKitGTK 与 NVIDIA 驱动、硬件绘制工作正常，
  切到**显卡**可获得流畅的打字与滚动。显卡窗口在启动后不久崩溃时，Strata 用**处理器**
  绘制自动重试一次并保存该回退。在环境里设 `WEBKIT_DISABLE_DMABUF_RENDERER=0`（强制显卡）
  或 `WEBKIT_DISABLE_DMABUF_RENDERER=1`（强制处理器）总会覆盖保存的设置。你也可以用
  `--browser`（或 `STRATA_UI=browser`）启动，用你的常规浏览器代替桌面窗口。
- **Windows：** 窗口显示渲染故障（如 WebView2 里的红点或空白帧）时选**处理器**，
  下次启动会给 WebView2 传 `--disable-gpu`。

**核对装了什么：`strata doctor`。**
它是已安装引擎部件的只读检查（什么都不改）：一个保存的模型需要哪些引擎与辅助文件、
它们在不在。`strata doctor --live` 还会问电脑它看见哪些显卡、并与模型设定要用的卡
对比；`--output json` 以数据形式打印同样的内容。把它的输出放进缺陷报告。

**Local Sharing 返回 HTTP 409（model ID not loaded），即使"首次请求时加载"已开。**
在桌面应用里，"首次请求时加载"（Load on first request）控制的是在跑的模型服务器何时加载
它的权重；它不会为只装在磁盘上的模型启动服务器。在应用里把模型启动一次并让它的服务器
保持运行。在共享地址查 `GET /v1/models`（配了 API key 就带上），在客户端里用列出的
模型 ID。要在请求之间释放内存，设一个正的**空闲后卸载秒数**（Unload after idle seconds），
而不是在应用里按**卸载**（Unload）。空闲设置让在跑的服务器在请求时再次加载模型；
应用的卸载动作会停掉那个实例并移除它的 API 模型 ID。

## 安装或启动时

**Strata 第一次启动时我的电脑卡死或变得很慢。**
它启动期间这是正常的、第一次最甚。Strata 往你的内存装 35-55 GB、为显卡锁定一部分、
并算出模型有多少放得上你的 GPU。鼠标可能冻几分钟。**等，别关窗口。**
之后的启动快得多。10 分钟后还冻着？重启电脑、关掉其他程序（浏览器很吃内存）再试。
反复发生就选小一点的尺寸（Q2_0 或 IQ2_XS）。

**下载停了。**
在应用里重试，或重跑同一条 `strata launch` 命令。已完成的模型下载步骤会被复用。
核对空闲空间与错误消息。被中断的 Terminal 安装器，重跑安装命令。只有源码检出
用 `START-HERE.bat` / `./setup.sh` 续跑源码安装；它从停下的地方继续。

**安装说引擎与 GitHub 的校验和不对。**
安装对照 GitHub 公布的 SHA-256 检查下载的成品引擎。不匹配说明文件损坏或中途被改，
安装删除它并停止；再跑一次安装重新下载。GitHub 给不出校验和时（离线、限流、你自己的
镜像），安装警告后照常安装。`STRATA_SKIP_SHA256=1` 跳过校验，只在你坚持时用。

**引擎在启动时停掉、日志里没有一行、错误说 `the engine process ended: ...`。**
这个错误点名系统如何结束的引擎进程，因为那时引擎日志是安静的：例如 Linux 与 Mac 上的
`killed by signal 4 (SIGILL, Illegal instruction)`，或 Windows 上的
`exit code 0xC000001D: illegal instruction`。非法指令意味着引擎跑了一条 CPU 执行不了
的指令；错误列出 CPU 缺的 AVX、AVX2、FMA 与 F16C 标志，或说 CPU 全都有——那就是引擎
的缺陷。报告时带上 CPU 型号。

**启动花很久或电脑变慢。**
大模型需要时间检查文件、安装包、填内存。首次启动可能好多分钟；没有固定的启动时间。
引擎往内存读 34-55 GB，文件还在系统缓存里时第二次启动更快。留意进度与引擎日志。
内存压力高就关掉吃内存的程序、或试小一点的模型或上下文。
从任务计划程序启动时，一次启动可能慢 24 倍：见[随开机运行](../docs/DETAILS.md#running-it-at-startup-task-scheduler)。
Linux 上引擎请内核预读模型文件（一台电脑上冷启动从约 920 秒降到 70 秒）；
`STRATA_READ_AHEAD=0` 关掉它。透明大页设为 `always` 时，arena 不再额外请求
`MADV_HUGEPAGE`（碎片化的机器曾花几分钟整理内存，#771）；`STRATA_NO_ARENA_THP=1`
在任何设置下都跳过那个请求。

**NVIDIA 驱动太老。**
用引擎包要求的驱动。CUDA 13 需要驱动 580 或更新；更老的卡走
[CUDA 12 路线](OLDER_GPUS.md)。更新它（NVIDIA App 或 [nvidia.com/drivers](https://www.nvidia.com/drivers)），
需要时重启电脑，然后打开应用或重跑 `strata launch`。

**端口 8080 已被占用，或我改了在跑模型的设置。**
Strata 可能已经在跑：核对 `strata launch --status`。要替换你现有的启动，带着 `--restart`
重跑目标命令；它会停掉当前的回答。要在旁边跑，选另一个端口，例如 `--port 8081`，
内存允许的话（源码检出：`START-HERE.bat --port 8081`）。只有真被占用的地址才说
"already in use"。其他原因（Windows 保留着端口，或配置的 `"host"` 不是本机地址）
会按操作系统的原话打印、并附上要改什么（#769）。别因为无关程序占着端口就去停它。
单用 `--yes` 不会重启在跑的模型。

**引擎在小 GPU 或低内存电脑上停掉。我能关掉草稿层吗？**
能。草稿层（MTP）让回答更快，它占约 1 GB 显存（外加一些内存与一份随上下文增长的
内存副本）。没有它，专家缓存拿回那些内存、回答更慢。为一个模型关掉：在应用里，
模型的 Expert settings 里的 Drafting 设置；在 Terminal：

```sh
strata launch --family qwen --model q2_0 --context 32k --mtp off
```

（旧的 Terminal：`--set mtp=off --set spec-min-p=off`）；手动的话，往模型的
`strata-<model>.json` 加 `"mtp": false`。这个选择按模型保存、每次启动生效。
替换活跃运行时用 `--restart`。也试试更小的包或上下文。给显示留一些显存；
把预留设为零不是通用的提速办法。

**我手动改了 `strata-<model>.json`、改动又回来了。**
你手动加进 `args` 的引擎选项（控制向量、`--spec`、`--vram-reserve-mib 0`、任何应用
不提供东西）会被保留。文件为此有两个辅助键。`user_args` 列你的选项；每次启动与
每次安装运行都把它们盖在应用生成的之上，同一选项你的值赢。`args_written` 是应用
最后一次写出时 `args` 的副本，所以你在 `args` 里加的或改的选项会被注意到、并在
应用或安装下次碰文件时移进 `user_args`。要撤销一个，把它从 `args` 与 `user_args`
两处都删掉。你在应用的 Expert settings 里保存的值（"GPU memory for other apps"）
会由应用放进 `user_args`。受支持的覆盖优先用应用的 Expert settings 或 Terminal 的
`--set`。

应用还是自己选的两样东西：上下文大小、KV 类型、图片读取与草稿层。在 Models 屏幕
或对应的 `strata launch` flag 里设它们，或 `"mtp": false`（草稿层）。应用把先前的
文件存为 `strata-<model>.json.bak`。核对生效的配置，别假设保存的偏好已生效。

**应用留的显存余量比我想的多（解码比 0.1.45 慢）。**
没有你的值时，应用为桌面留显存：接显示器的 16 GB 及以下卡留 1536 MiB（更大的卡
1024 MiB），GPU 上开图片读取器时更多（2048 MiB），"Leave room for my work" 配置
下为卡的五分之一（16 GB 及以下的卡最多 1536 MiB）。没接显示器的卡（比如屏幕在
核显上的第二块 GPU）留 512 MiB（GPU 开图片时 700 MiB）。它从驱动读这个
（nvidia-smi 的 `display_active`，或 Windows 上接着桌面的适配器）；判断不了时
假设有显示器。共享 PC 内存的卡（Strix Halo）不留五分之一。你自己的值绝不被动：
在 Expert settings 里设 "GPU memory for other apps"，或在 `args` 里 `--vram-reserve-mib 0`。
引擎自己对空闲内存不足的警告仍在；同时画桌面的卡在预留非常小时可能冻住或慢到
每秒几个 token。

**图片被拒绝，或很慢。**
"this server was started without the vision encoder"：模型被设成了只读文本
（有人选了"No"，或引擎没有图片读取器）。在应用里或 `strata launch` 的 Pictures 一步
把图片打开（`--vision on|gpu|cpu`）；源码检出里带 `--vision yes` 重跑安装
（或 `--vision gpu` / `--vision cpu`）。凡模型能读图片的地方图片默认开，
`--vision off`（源码安装：`--vision no`）关掉它们；这与选装的[图像生成](IMAGES.md)
不同。读取器在显存 24 GB 以下跑 CPU、24 GB 起在卡上跑（NVIDIA 与 AMD 卡）。
要几秒的图片（8 核上 300 图片 token 约 3 秒，token 更多更久）是编码器在 CPU 上读；
`--vision gpu`（NVIDIA 与 AMD，约 1.4 GB 显存）把它做到 0.1-0.5 秒。AMD 上卡的
读取器是 `strata-vision-hip`；它起不来时服务器打印 "the GPU picture reader did not
start (...); pictures are read on the CPU" 并用 CPU 读取器继续。Mac 上读取器在 GPU
上跑；`--vision cpu` 在那边每张约 50 秒。Intel Arc 上 CPU 读取器是默认。模型、后端
与已装引擎包必须包含兼容的图片读取器；核对启动错误与模型指南。

**"Windows blocked the Strata engine (or the image encoder) ... Smart App Control"。**
在干净的 Windows 11 上，Smart App Control 拒绝未签名的程序，而 Strata 的 `strata.exe`
与 `strata-vision.exe` 还没签名（#735）。核对文件来自官方发布、且消息点名的是 Strata
组件。办法是关掉 Smart App Control（Windows 安全中心 > 应用和浏览器控制 > Smart App
Control 设置；不重置 Windows 就开不回来），或若只挡了图像编码器、就不带图片跑：
`strata launch --vision off`（源码检出：`START-HERE.bat --setup --vision no`），
文本请求照跑。别把关闭系统级保护当常规修法，缺陷报告里带上被挡的文件与确切消息。
更新源签名与 Windows 代码签名是两种不同的检查。

**应用内更新说 "Windows would not start the installer ... (Windows error 4551)"，或又打开了旧版本（#10194）。**
应用停掉它的助手进程，把安装器存进你的临时文件夹、启动它、然后自己关闭。如果 Windows 拒绝启动它，Strata 会以旧版本重新启动，更新卡片给出 Windows 的原因和编号。4551、4552 与 1260 意味着应用控制策略（Smart App Control、App Control for Business 或 AppLocker）拒绝了安装器：它还没做代码签名（#8681），与上一条的原因相同。旧版本继续能用、什么都不变。从[发布页](https://github.com/Niko1221/Strata/releases/latest)下载 `Strata-<version>-windows-x64-setup.exe`，把它的 SHA-256 与页面上的核对，然后运行。如果 Windows 连这个也挡，办法就是上面那些。193 意味着下载的安装器不是完整程序：再按一次 Update。225、5 与 32 通常是安全软件扣着或删掉了这个文件：等一分钟再按 Update。消息里没有编号时（安装器启动过然后失败了），打开 Settings、Save logs，读以 `[shell] app update:` 开头的那行和安装器自己的窗口。

**"The installed engine is damaged"（有文件缺失或被改动），或引擎下载坏掉后模型不再加载（#10186）。**
启动时把引擎的每个文件对照它签名清单里的哈希检查，不一致的副本被拒绝。打开 Settings、About，按 Update engine（Terminal：`strata update --check` 点名坏掉的副本与第一个不一致的文件，`strata update` 替换它）。Strata 从签名源重新下载引擎，检查压缩包、清单、签名与每个文件，把干净的副本放到坏副本的位置上并移除坏的。模型与设置不被碰。你不用再手动删引擎文件夹了。

**UPDATE.bat / update.sh 说 "git pull did not succeed" 或 "has no commit in common"（#1276）。**
这是源码检出的事。仓库历史在 2026-10-06 清理过，那之前做的克隆不能用 `git pull`
更新。0.1.40.2 起的脚本处理它：没有已跟踪文件被编辑时，它们把你的旧提交留在分支
`pre-cleanup-backup`、并把克隆移到新历史；否则打印两条命令给你。你的模型、设置与
引擎是未跟踪文件、绝不被碰。旧的 UPDATE.bat / update.sh（0.1.40.2 之前）自己做不到：
备份本地工作、在 Strata 文件夹里跑一次这些、然后照常用 UPDATE.bat
（`git status` 列出被编辑文件时先 `git stash`）：

    git fetch origin
    git branch pre-cleanup-backup
    git checkout -B main origin/main

**Python 或构建工具装不上。**
装它点名的东西（链接会打印），然后重跑。已完成的一切保留。打包的 Terminal
自带 Python；正常发布版缺系统 Python 不是装编译器的理由。

**Linux：引擎编译不过（`unsupported GNU version`，或 `cospi`/`sinpi`/`rsqrt` 的
`exception specification is incompatible`）。** 这是源码构建的事。CUDA 工具包与新
Linux 之间有两个已知的不匹配（#601）：
- 比 14 新的 gcc（Ubuntu 26.04 默认 15）：CUDA 12.x 与 13.0 拒绝它。装 g++-14 并运行
  `CXX=g++-14 ./setup.sh`（CC、CXX 与 CUDAHOSTCXX 点名构建的编译器；安装自己把它们
  传给 CMake，所以已配置好的构建树也会捡到，#1645）。
- glibc 2.43 配 CUDA 12.9：工具包的数学头与 glibc 的冲突，在 CMake 的第一次试探
  编译就炸。改用 CUDA 12.8 或 13.x。安装取它找到的最新工具包；
  `STRATA_NVCC=/usr/local/cuda-12.8/bin/nvcc ./setup.sh` 让它用那个（只用那个）。

## 回答时

**很慢、磁盘灯一直闪。**
你的电脑空闲内存不够了，或选的模型超出可用的内存/显存、在用文件层。关掉其他程序、
在监控器里看内存、选小一点的模型或尺寸（Q2_0 或 IQ2_XS）或上下文。性能对比只用
相同的硬件与负载。

**回答停在 "the engine stopped unexpectedly"。**
通常是内存不够（Linux 上系统随后会停掉引擎）。重发你的消息就行：Strata 会自己
启动引擎。反复发生就关掉其他程序或选小一点的尺寸。

**Linux 上引擎以 "exit code -9" 停掉，但内存并没有跑光。**
先查系统日志里有没有 out-of-memory kill。然后查 `ulimit -R`。若它打印 0（或任何
数字），桌面会话设了实时 CPU 限制：没装 rtkit 时音频系统（PipeWire）会这么干、
从桌面启动的每个程序都继承它。内核随后可能用信号 9 结束程序、且不留消息。
装 `rtkit`，或在会话限制之外启动 Strata，例如
`systemd-run --user --collect -p LimitRTTIME=infinity -- strata serve ...`。
Strata 启动时看见这个限制会打印警告。

**提示词超出上下文。**
对话比你选的上下文长。开新聊天、缩短输入、或用应用的 Summarize 与 continue 动作。
更大的上下文要更多内存。在 Terminal，用显式的 `--context`（例如 `64k`）重启你选的
模型；保留它的家族、模型与其他选择。源码检出里跑 `SETUP.bat` 选更多上下文。
别在应用安装里找 `SETUP.bat`。

**比表里的数字慢。**
监控器插在显卡上、与其他 GPU 程序从专家缓存里拿显存；内存跑在低于标称的速度
（在 BIOS 里开 EXPO/XMP）拖慢 CPU 那一半。

**之前一条回来的空回答从聊天历史里消失了（0.1.40，#843）。**
服务器会把没有文本的已完成 assistant 轮略去，所以下一条回答不会拷贝空的。
在服务器环境里设 `STRATA_KEEP_EMPTY_TURNS=1` 就照旧渲染它们。

**Turing 卡（RTX 20）读超过约 90K token 的提示词结果不同（0.1.40，#743）。**
提示词的 top-k 选择在那边用更宽的 kernel、id 相同。`STRATA_TOPK_STREAM=0` 恢复旧的。

**`--expert-cache N` 下解码比 `auto` 慢几倍（#781，#831）。**
显式的 N 是一份字节预算，槽写完后不再对照空闲显存核对。在一张被填满的卡上
（日志说 `0 MiB of VRAM free with everything loaded - LOW`），Windows 给 GPU 内存
换页、只多出几百个槽解码就从 100 掉到 14 tok/s。用 `--expert-cache auto` 或更小的 N。

**低内存电脑（约 32 GB）用 `--resident-budget-gib N` 时停顿（#649）。**
预算被钉住（锁定）在内存里，留给操作系统与 CPU worker 的余地很小。
`STRATA_RESIDENT_PIN=0` 让它可分页（也包括专家 arena 放不下时引擎自己做的内存
副本）；更小的预算也行。

**32 GB 电脑上 0.1.40 里 `--resident-budget-gib N` 解码变慢、且硬盘被猛读
（#1194，#1116，#1085）。**
启动行 "the file tier reads unbuffered" 意味着内存副本之外的专家直接从硬盘读。
0.1.40 在空闲内存放不下全部专家时就选那样；但同样几个专家一个 token 接一个地
回来，一份它们二十分之一的缓存就能服务大部分重复。0.1.40.2 要那么多
（4 GiB 余量之外至少 1.5 GiB）、其余经缓存读，在 20 到 32 GB 的机器上实测
解码快 7% 到 118%、硬盘流量少到三分之一至六分之一。在 0.1.40 / 0.1.40.1 上：
`STRATA_UNBUFFERED_LOAD=0` 做同样的事，`=1` 强制无缓冲读。

**Linux：引擎分配页锁定的专家副本时被 OOM 杀掉（#1250）。**
页锁定的页由驱动一次给出、不能等内核归还文件缓存，所以当模型文件的缓存挡在
中间（真正空闲的内存很少、"available" 很多）时主机可能耗尽。0.1.40.2 起引擎
在页锁定副本之前先归还它映射过的模型文件的缓存页；真正空闲的内存还是不够时，
它在可用内存（含 cgroup 限制）保持高于余量的前提下按 1 GiB 步进拿页、页锁定
拿到的、其余保持驻留但可分页并警告（"only N of M GiB could be page-locked"）：
回答相同，只是可分页部分到 GPU 的副本走 CPU。`STRATA_PIN_GUARD=0` 关掉它，
`STRATA_PIN_RESERVE_GIB=N` 设必须保持空闲的内存（默认：`STRATA_RESIDENT_HEADROOM_GIB`，
4 GiB）。

**Windows 显示驱动复位、随后回答期间电脑蓝屏（`nvlddmkm` 里先 0x141 后 0x116）（#961）。**
这是 NVIDIA 驱动、不是 Strata：报告在那份驱动（610.88，RTX 4080 SUPER）上用其他
CUDA 程序也出现同样的卡死。试另一份驱动（Studio 版或旧一点的）与更低的功耗上限；
若只在 `--spec 4` 下发生，等驱动修复期间 `--spec 0` 避开 verify 窗口
（原生 (IQ) 包需要 `--spec` 2 或以上、关不掉投机）。

**RTX 50 卡（CUDA 13.2 的源码构建）回答胡话、或读提示词出错（#892，#968）。**
CUDA 13.2.0 与 13.2.1 的编译器（nvcc 13.2.51）为 sm_120 错编了引擎的一些 kernel：
在我们的 RTX 5070 上 IQ2_S 与 IQ3_S 的乘积在 13.2 下是错的（测试中相对误差 0.5 到
1.0）、13.0 下是对的。成品引擎用 13.0 构建。自己编译的话用 CUDA 13.0、13.1 或
13.2.2（13.2.2、nvcc 构建 13.2.86 修复了它；旧的可以与新的并存：
`STRATA_NVCC=<它的 nvcc 路径>`）；安装为这样的卡找到 13.2.0 或 13.2.1 时会警告、
装了更旧的 13.x 时取旧的。

**卡故障后 NVIDIA 内核日志出现 `NVRM: Xid` 错误或 `no CUDA-capable device is detected`（#8817、#9562）。**
卡在中途加载或中途回答时停下，检查 `dmesg | grep -i xid`（Linux）或 Windows 事件查看器。
常见的 NVIDIA Xid 码指向硬件、链路或固件事件，而不是损坏的模型文件：

| Xid 码 | 含义 | 先检查什么 |
| --- | --- | --- |
| **79** | GPU 掉出 PCIe 总线 | 供电、转接卡/x4 插槽或时钟/功率尖峰。试限功率（`nvidia-smi -pl`）到约 70-80% 并锁定图形时钟（`nvidia-smi -lgc 210,1400`），或重插卡/线缆。 |
| **62、119、120、175** | GPU GSP / 内部控制器的固件故障或超时 | 更新或更换 NVIDIA 驱动（如 Studio 与 Game Ready 之间）、锁定显存时钟（`nvidia-smi --lock-memory-clocks`），或试 `--adapt-async 0`。 |
| **154** | 需要 GPU 恢复动作（需要节点 / GPU 重置） | 重启电脑（服务器重启在 OS 重置 GPU 之前无法恢复卡；CUDA 报告 `no CUDA-capable device is detected` 时 Strata 停止重试）。 |

## AMD 卡

**Linux 上 "No AMD GPU found (the amdgpu driver's KFD topology is empty)"。**
内核的 amdgpu 驱动没有为卡加载。集成 Radeon GPU 列为不受支持；安装列出它找到的
每块卡以及 Strata 能不能用。

**引擎在启动时停掉、带着卡的名字、它的架构与构建的清单。**
引擎是为另一块卡编译的（例如把 Strata 文件夹搬到另一台电脑之后）。更新引擎
（`strata update`），或源码检出里跑 `./setup.sh --setup --backend hip`：它为这块卡
的架构编译引擎。

**Windows 上引擎在打印任何东西之前就以 `amdhip64_7.dll` 里的 `0xC0000005` 退出（#654）。**
你环境里的两样东西能造成它，服务器在启动引擎前会修好两样（日志里会说明）：
`HIP_PATH`、`HIP_DEVICE_LIB_PATH` 或 `LLVM_PATH` 指着一个已不存在的 ROCm 文件夹
（删掉的构建），以及引擎无法在其中建文件的 `TEMP`/`TMP` 文件夹（AMD 的运行时
经临时文件编译它的第一批 kernel）。手动启动 `strata.exe` 的话自己修：`set HIP_PATH=`，
并把 `TEMP` 与 `TMP` 指向一个正常的文件夹如 `C:\Temp`。

**Windows AMD：驱动复位（VIDEO_ENGINE_TIMEOUT_DETECTED / 屏幕闪烁 / 引擎在回答中途死掉）。**
Windows 给 GPU 约 2 秒应答；显卡应不上时它复位驱动（TDR）：屏幕闪、引擎死、
事件查看器显示 `VIDEO_ENGINE_TIMEOUT_DETECTED`（#613，Linux 上有 #579 与 #541）。
Strata 0.1.39 及更新在日志里说 "the GPU stopped responding"。它在 gfx1201 卡上
开着 KV 流式（`--kv-resident 32768`，安装从 64K 上下文起打开）读长提示词时被见到。
按顺序一次试一样、并告诉我们什么变了：
1. **把证据发给我们。** 引擎日志最后约 80 行（源码检出的 Strata 文件夹里的
   `strata-<model>.log`；服务器窗口显示同样的行）、你的 AMD 驱动版本
   （AMD Software > System）、你的卡与 Windows 版本、Strata 版本、确切步骤
   （上下文大小、提示词多长、哪个应用发的）。若 Windows 写了 dump，
   `C:\Windows\LiveKernelReports\WATCHDOG`（或 `C:\Windows\Minidump`）里最新的
   `.dmp` 有帮助；它不含聊天、只有驱动状态。
2. **找到卡住的那一步：** 往模型运行配置（源码检出的 `strata-<model>.json`）的
   `"env"` 块加 `"STRATA_PF_STEP_SYNC": "1"` 并重启。提示词路径随后在每步之后
   等 GPU、并记录任何超过 250 ms 的步，日志于是点名那一步。它更慢；用它诊断、
   然后移除。
3. **同一个 `"env"` 块里的 `"STRATA_KV_HOST_DMA": "1"`：** 提示词期间没有 GPU
   kernel 写 K/V 的内存副本，改由 DMA 拷贝。回答相同。AMD 与 Intel Arc 上这个
   默认关、直到你设它。NVIDIA 卡默认就这么做；在那边设为 `"0"` 回到先前
   的写法。
4. **不要 KV 流式：** 重跑安装选 32K 上下文（或从 JSON 的 `"args"` 里移除
   `--kv-resident` 与它的数字、配一个显存放得下的上下文）。
5. **更小的提示词块：** 改 `"args"` 里的 `--prefill`（例如 `--prefill 512`）：
   两次 Windows 检查之间每次 GPU 启动干的活更少。提示词读得更慢。
6. **可选、你决定：给 Windows 更多时间（`TdrDelay`）。** 默认是 2 秒。在注册表
   `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`，
   一个 DWORD `TdrDelay` 值为 `10`（秒）让长的 GPU 任务在 Windows 复位驱动前
   跑完；重启电脑。它掩盖症状、不修真卡住的 GPU，且卡住时屏幕会冻那 10 秒。
   Strata 自己不改任何 Windows 设置；要撤销就删掉那个值。
7. **驱动：** 用适配你卡节的最新 AMD Software 发布（Adrenalin，不是 Windows Update
   的驱动）、装完重启。若它是驱动更新后开始的，把两个版本都告诉我们；退回一个
   版本是公平的检验。

**RAM 明明有空，大的钉住主机分配却在 ROCm 上失败。**
见 [AMD_HIP.md](AMD_HIP.md#模型与服务配置)：映射专家模式
避开整块钉住的 arena。

**AMD（Linux）上 "verify: timed out at layer N" 或 "no progress for 60 s"，多伴随
`--mmap-experts`。**
两份报告用服务器 JSON `env` 块里的 `"GPU_PINNED_MIN_XFER_SIZE": "1048576"`（RX 6800）
或把 `"HSA_USERPTR_FOR_PAGED_MEM": "0"` 与 `"HSA_SVM_FOR_PAGED_MEM": "0"` 配对（两块 R9700；
ROCm 10.2+ 上总是两个都设——只设 `HSA_USERPTR_FOR_PAGED_MEM=0` 可能经 SVM 交付过期的
H2D 副本，#5949）加一次重启修好了。实验性，各一台机器；systemd unit 上用 `MemoryMax`、
不用 `MemoryHigh`。细节：
[AMD_HIP.md](AMD_HIP.md#linux内核回收主机内存时验证超时)。

## 源码检出问题

Python/venv、CUDA 编译器版本、ROCm 构建、`UPDATE.bat`、`./setup.sh --update` 与
生成的 `run-<model>` 脚本属于 [SOURCE_INSTALL.md](SOURCE_INSTALL.md)；
上面标着"源码检出"的条目是常见的。构建前置条件用后端指南。旧克隆里 `git pull`
失败时，看上面的 `UPDATE.bat` 条目，别为了让 `git pull` 成功就覆盖本地分支或改动。

## 日志与缺陷报告

**为缺陷报告发送日志。**
- **应用：** 设置 → 引擎 → 诊断 → 查看日志 → 保存日志。它把一个文本文件
  `strata-diagnostics-<date>.txt` 写进你的下载文件夹并显示位置。它带引擎的消息、
  失败的步骤与每个模型服务器日志的结尾。
- **Terminal：** 带上 `strata --version`、`strata doctor --live`、`strata launch --status`
  与相关的日志节选。
- **Windows 应用崩溃：** 若应用启动后马上关闭，它显示带原因的消息并写
  `desktop-crash-<date>.log` 到 `%LOCALAPPDATA%\Strata\logs`；保存日志会带上它，
  你也可以手动带上。
- **Linux 应用崩溃：** 窗口崩溃或打不开时，在终端里带 `--save-logs` 运行 AppImage；
  它把崩溃日志与其他日志写进下载文件夹里的一个文件。
- **安装器或源码检出：** Strata 文件夹里的 `strata-<model>.log`。
- **开发者工具：** 要在 Windows 或 Linux 的应用窗口里打开开发者工具，用
  `STRATA_DEVTOOLS=1` 启动应用。

发送前先通读日志，绝不发 API key。带上模型与量化、操作系统、GPU/显存、内存、
驱动、安装路线（应用、Terminal 或安装器）、Strata 与引擎版本、确切命令、期望结果
与实际错误。开一个 [issue](https://github.com/Niko1221/Strata/issues) 并附上日志。
遵循 [CONTRIBUTING.md](../.github/CONTRIBUTING.md)。错误消息的完整表、连同旧引擎的
修复，在[细节](../docs/DETAILS.md#troubleshooting)里。