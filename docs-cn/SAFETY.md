# Strata 安全、隐私吗？

> 译自 [docs/SAFETY.md](../docs/SAFETY.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

这一页讲 Strata 下载什么、从哪里下、何时使用互联网、什么留在你的电脑上、以及下载如何被校验。
这里的一切都来自阅读本版本的代码。每节点名文件，所以你或你信任的任何人都能核对。
Strata 做得不如你所盼的地方，这一页会直说。

## 一览

- **你的聊天、提示词、文件、图片与模型留在你的电脑上。** 它们只在你选择时离开：你添加
  外部模型服务、你把服务器开放给其他设备或互联网、或智能体搜索网页或打开页面
  （见[编程智能体能在你的电脑上做什么](#编程智能体能在你的电脑上做什么)）。
- **没有遥测。** Strata 不发使用数据、不发崩溃报告、不做分析，也没有要登录的账户。
- **启动与运行模型绝不下载任何东西。** 下载与更新是你启动的步骤。
- **服务器只监听你的电脑。** 从另一台设备够到它需要 API key。
- **模型下载之后，Strata 离线也能跑。** 启动、加载、服务与聊天都不需要
  连接。只有你要的东西才用它：智能体的网页搜索与网页、外部模型服务、隧道、
  以及安装与更新。
- **下载会被校验。** 更新来自签名的源。每个模型文件有固定的 SHA-256 与大小，
  某文件的钉住版本消失时安装停止（细节[在下文](#下载如何被校验)）。
- **默认模式下编程智能体改动任何东西之前先问**，且每次聊天在它第一次网页搜索或网页之前问一次。
- **代码是开放的。** 任何人都能读它，安全问题走 [SECURITY.md](../.github/SECURITY.md)。

## 官方下载来源

Strata **没有独立网站**。官方发布、安装器、容器与模型包**只**发布在：

- **GitHub 仓库与发布页：** [github.com/Niko1221/Strata/releases](https://github.com/Niko1221/Strata/releases)（安装器、`install.sh`、`install.ps1`、签名更新源与引擎包）
- **Windows WinGet：** `Niko1221.Strata`
- **容器镜像（GHCR）：** `ghcr.io/niko1221/strata`
- **模型仓库：** [huggingface.co/strata-engine](https://huggingface.co/strata-engine) 与 Strata 自动校验的 SHA-256 钉住的 Hugging Face 与 ModelScope 仓库

任何自称提供 Strata 下载的仿冒网站（如 `strata-ai[.]net`）都**非官方、与 Strata 无关联**；
已有仿冒网站传播恶意软件的报告。绝不运行从非官方网站或不明 issue 跟踪器评论里抄来的
shell 或 PowerShell 命令。

## Strata 会回传数据吗？

不会。对应用、Terminal、引擎服务器与安装器的搜索没发现任何分析库、崩溃
报告器、或在任何地方报告使用的代码。应用的隐私说明也这么说
（`app/host/src/components/PrivacyNotes.tsx`："Strata sends no usage telemetry"）。

有些东西听起来相似、但留在你的电脑上：

- 监控器、`/metrics` 与 `/v1/telemetry` 把硬件读数（温度、速度、内存）显示给你。它们由
  你自己的电脑提供，你设了 API key 时需要它。
- 应用窗口崩溃（Linux）或应用启动失败（Windows、Mac）时，崩溃日志写到你磁盘上的一个
  文件夹（Windows 上是 `%LOCALAPPDATA%\Strata\logs`）。没有任何东西发送它。**保存日志**
  （设置、引擎、诊断）把一个文本文件放进你的下载文件夹，是否把它附到缺陷报告由你决定。
- 编程智能体是独立组件（DeepSeek Harness，MIT）。它有自己的遥测开关，Strata 启动它时
  那个开关是关的（`app/host/server/agent/harness-runtime.mjs`）。

像任何下载一样，下面每个连接都会向对方展示你的 IP 地址与你要求的文件。

## Strata 何时使用互联网

| 什么 | 去哪里 | 何时 |
| --- | --- | --- |
| 模型文件、图片读取器、加速层（MTP） | huggingface.co，或你设定的 `HF_ENDPOINT` 镜像 | 当你安装模型时 |
| 同样的文件取自 ModelScope | modelscope.cn、modelscope.ai | 对于两家主机都有、且 Strata 按 SHA-256 钉住的 Qwen4 文件（Unsloth 的 GGUF、草稿层，以及 Strata 自己的 Qwen4-35B-A3B 仓库的每个文件：`.strata` 层级、PLE 表、草稿层、Vision、Loop 与 tokenizer 文件；ModelScope 上 Strata 仓库的副本在 www.modelscope.ai 与 www.modelscope.cn，都公开、无需 key），由**下载来源**设置决定：**自动**（默认）在下载开始时对各家主机测几秒（Hugging Face、ModelScope 的两站）、用最快的那家、说明是哪家以及为什么，若第一失败或爬得慢就切到下一家；**Hugging Face** 先用它、只有它失败才用 ModelScope；**ModelScope** 先用它较快的那站、只有两站都失败才用 Hugging Face。一家主机没下完的下载在下一家从停下的地方继续。每个文件无论哪家送来都对照同一个钉住的 SHA-256 校验。其他模型来自 Hugging Face，除非你要 ModelScope（`--source modelscope`，或该设置） |
| 引擎、Terminal 与 Control 更新 | Niko1221/Strata 的 GitHub Releases 上签名的更新源 | 当你安装引擎、按**更新引擎**或**检查更新**、或运行 `strata update` 时。打开**设置、引擎**不会联网：它显示你上次检查的结果 |
| 应用更新 | 同一个 GitHub Releases 上的 `latest.json`，经由 Tauri 的更新器 | 当你按**检查更新**或**更新 Strata**时 |
| llama.cpp 源码（固定提交） | github.com/ggml-org/llama.cpp | 模型安装期间，若你电脑上还没有。Strata 只用它的模型准备脚本 |
| 网页搜索与网页 | DuckDuckGo，Bing 作第二来源；或你为 Exa、Perplexity、DeepSeek 存了 key 时用它们。被要求打开的任何网页都去那个网页的网站 | 当智能体用它的搜索或"打开网页"工具时。Manual 模式下它先问你，每次聊天一次 |
| 外部模型服务 | 你添加的服务（OpenAI、Anthropic、OpenRouter、你网络上的服务器等） | 只用于与该模型的聊天，且只在你添加它的 key 之后 |
| Cloudflare 隧道 | Cloudflare，经由 `cloudflared` 程序 | 只在你开着隧道时；且除非你传 `--no-api-key`，Strata 会为它做一个 API key（那样它会警告：找到地址的任何人都能用你的模型） |
| Tailscale、本地网络 | 不是 Strata 的流量。Strata 只读 Tailscale 的状态并显示地址 | 只当你在 `strata launch` 里选那种访问方式 |
| API 请求里的图片链接 | 链接里的地址 | 只当有程序向你的服务器发带 `http(s)` 图片链接的请求。`--offline` 会拒绝它 |
| 远程工具服务器（MCP） | 你写进运行配置的地址 | 只当你添加一个时 |
| 你在应用预览窗格打开的网站 | 那个网站 | 只当你在**打开网站**里输入地址时 |
| 分享到 X 或 Reddit（监控器截图） | 你的浏览器带着一段说明与指向 Strata 页面的链接打开 x.com 或 reddit.com | 只当你点它时。截图存到你的磁盘，不上传 |

这就是代码里找到的完整清单。一些细节：

- **引擎只在你要求时更新——有一个有记录的 `strata launch` 例外，针对模型形状引擎。** 桌面应用
  启动时不检查，你打开设置、引擎时也不检查：
  那一屏显示的是你上次检查的结果，没检查过就什么都没有。表里的检查
  在你按按钮或跑命令时才运行。没有连接时，检查会这么说，然后没有别的事发生。
  Terminal 只在没装主引擎时才自己取它（且当已装的比模型需要的旧时 `strata launch`
  会先问）；`strata launch`、安装与模型下载绝不会替换或移除主引擎。对模型形状引擎
  （如 Qwen4-35B-A3B、NemoChonk、Ling-3.2-Air、Inkling-2-Mini 与 Hy4-Flash），
  `strata launch` 检查签名更新源，在有新的匹配形状引擎发布时自动安装它（保留先前副本；
  设 `STRATA_NO_AUTO_UPDATE=1` 可跳过启动时的自动形状引擎更新、仍允许模型下载）。
  桌面应用设 `STRATA_NO_ACQUIRE=1`，所以它从不在启动时自动更新引擎。手动更新用
  `strata update` 或应用的"更新引擎"：有模型加载时它点名模型、停掉前先问、
  在模型继续服务时下载；脚本会被拒绝（退出码 7），除非它传 `--stop-model`。
  一个安静的例外，仅启动监控器：它每天读一次签名的更新源（几 KB、不碰引擎、
  5 秒上限、失败或没连接时什么都不显示），以便能说出"有新引擎可用"。
  `STRATA_UPDATE_CHECK=0` 关掉它（`terminal/strata_control/engine_update.py`，`refresh_cache`）。
- **启动与服务绝不下载。** `strata serve` 与应用的加载按钮不取任何东西。应用为它的
  部件设 `STRATA_PACKAGED=1` 与 `STRATA_NO_ACQUIRE=1`（`app/desktop/src-tauri/src/main.rs`），
  下载器在这两个变量下拒绝运行（`terminal/strata_control/acquisition.py`，
  `app/host/server/acquisition.mjs`）。这就是应用运行时从不替你下载 `cloudflared` 的原因。
- **引擎本身没有网络代码。** Strata 里跑模型的部分（`src/`、`include/`、`sycl/`、`metal/`）
  不含任何 networking。应用自己的页面不从互联网加载字体、脚本或跟踪器。
- **从源码构建**会碰更多地方。Python 来自 python.org 或 winget（`START-HERE.bat`），
  Mac 上来自 GitHub 的独立 Python（`setup.sh`），Python 包来自 PyPI
  （`terminal/requirements.txt`，钉住版本），NVIDIA 的 CUDA 库
  来自 PyPI，Ubuntu 与 Debian 上还有 NVIDIA 的 apt key 与包、AMD 的 ROCm wheels、
  LunarG 的 Vulkan SDK，以及 GitHub 上的 llama.cpp 与 stable-diffusion.cpp 源码。
  这些只在你运行安装时发生。

## 什么留在你的电脑上

- **聊天、提示词、附件文件与图片**由你电脑上的引擎处理。应用把聊天存在它自己
  位于你磁盘上的存储里。模型在你选的文件夹里。
- **你为外部服务保存的 API key** 放在只有你的用户账户能打开的文件里。它们没有
  加密。（`app/host/server/model-providers.mjs`）
- **服务器监听 `127.0.0.1`**，只限这台电脑。应用把地址定死（`STRATA_BIND=127.0.0.1`），
  引擎服务器的默认值相同（`terminal/serve/server.py`，`--host` 选项）。
- **共享需要 key。** 应用的"与其他设备共享"与 Cloudflare 隧道没有 API
  key 就不会启动，且共享端口只应答 `/v1/models`、`/v1/chat/completions` 与 `/v1/messages`
  （`app/host/server/local-share.mjs`，`cloudflare.mjs`）。`strata launch` 在你选任何比
  本机更宽的访问时替你做一个 key。裸引擎服务器（`terminal/serve/server.py`）在你无 key
  向网络开放时只打印警告，所以那种情况请自己设一个。
- **当你使用外部模型**，对话（以及你开启的技能说明）会去那个服务。
  应用在它的隐私说明里这么讲。之后适用该服务自己的规则。
- **你连接的程序**（Claude Code、Codex 等）是各有网络行为的独立程序。Strata
  控制不了它们发什么。

服务器还有浏览器防护（host 检查、origin 检查、默认无 CORS）。它们在
[SECURITY.md](../.github/SECURITY.md#what-the-server-exposes)。

## 下载如何被校验

**引擎、Terminal 与 Control 的更新。**

1. 发布版发布 `strata-feed.json` 与 `strata-feed.json.sig`，用 Ed25519 key 签名。配套的公钥
   在每个已安装的 Strata 里（`strata_control/update_keys.json`）。私钥由所有者离线保存。
2. 在用这个源之前，你的电脑检查签名、源没有过期、且不比它接受的上一个源更旧
   （所以旧源不能重放）。
3. 每个引擎包对照它的 SHA-256 与签名清单校验，然后其中每个文件对照自己的哈希，
   再检查它适配你的电脑。
4. 新引擎在 Strata 切换过去之前先试启动。任何一步失败，你保留原来的引擎。

更新绝不替换你的模型或保存的调优。完整描述在 [packaging/UPDATES.md](../tools/packaging/UPDATES.md)。

**应用。** 它的更新用另一把 key 签名（Tauri 的 minisign），公钥在应用里
（`app/desktop/src-tauri/tauri.conf.json`）。更新器拒绝签名不匹配的安装器。Terminal
在你运行 `strata update --app` 时检查同一个签名。

**模型文件。** `setup.py` 下载的每个模型文件都有写死在代码里的固定 SHA-256 与大小，所以校验
不需要联网：Qwen3.8-Flash-Next 的主文件（Q2_0、IQ2_XS、IQ3_XXS、IQ3_S）、Swift 1.5、Coder、
Unsloth 的各尺寸、Gyro 文件、Qwen3.6、NVFP4 包、图片读取器、图像模型文件与加速层
（MTP，逐张量）。不匹配的文件被删除、安装停止。服务器上文件大小不等于钉住的
大小时，下载还没开始就停止。

- 若某文件的钉住版本从 Hugging Face 上消失了，安装停止并说去更新 Strata。它不会改拿
  仓库当前的文件。测试者可以设 `STRATA_ALLOW_UNPINNED=1` 强行拿当前文件、不做
  校验。它默认关，设了时安装会说明。
- 启动模型不检查它的文件；对你已有的模型再跑一次安装也不会重新下载或重新哈希。
  在这些哈希存在之前安装的文件原样保留。
- 来自 ModelScope 的文件对照同一个固定 SHA-256 校验。ModelScope 提供仓库当前的文件，
  所以它改过的文件通不过校验。没有钉住的文件对照 ModelScope 公布的哈希校验，
  它不公布时安装会警告。
- 应用通过跑同一个安装来装这些模型，所以校验相同。应用的宿主还自己留了一份简短的
  入门列表（`app/host/server/real-model-catalog.mjs`）。它只用于显示。宿主拒绝从它
  下载，因为那些文件没有哈希，并说模型来自模型页面。
  （`setup.py`：`REPO_PINS`、`download`、`verify_sha256`；`terminal/tools/mtp_fetch.py`；
  `app/host/server/image-models.mjs`。）

**源码路线的引擎。** `setup.py` 对照 GitHub API 为该发布文件公布的 SHA-256 校验引擎 zip。
GitHub 说不清时（离线、限流），安装警告后照常安装。`STRATA_SKIP_SHA256=1` 关掉校验，
它默认绝不开。

**一行安装**（`curl ... | sh`、`irm ... | iex`）用刚解包的 Terminal 校验 Terminal 压缩包的
SHA-256 与签名源。校验和与 key 来自与压缩包同一个发布，所以首次安装信任的是
HTTPS 与 `Niko1221/Strata` 发布本身。这意味着什么、如何先读脚本，在
[SECURITY.md](../.github/SECURITY.md#how-far-to-trust-curl--sh-and-irm--iex)。之后的更新对照
你电脑上已有的 key 校验。

**代码签名。** Windows 安装器还没有代码签名，所以 Windows 显示"Windows protected your
PC"。签名与 Mac 构建的 Apple 公证在 `packaging/mac/` 里配置、在维护者的 Mac 上运行。
未公证的 Mac 构建显示 macOS 的"已损坏"警告（[MAC.md](MAC.md)）。

**这些校验不覆盖什么。** 它们抓得住损坏或被掉包的下载、以及没人用发布 key 签过的源。
若有人能发布 release（或持有签名 key）并发出有害的东西，它们保护不了你。

## 编程智能体能在你的电脑上做什么

应用的聊天经由一个智能体运行，它能读文件、跑命令、编辑文件、搜索网页、使用你
连接的工具。它可以不问就做什么取决于**模式**菜单（`app/host/server/agent/README.md`）。

| 模式 | 会发生什么 |
| --- | --- |
| **Manual**（默认） | 任何会改变东西的事都先问，给一张**批准**或**拒绝**卡，然后才运行。 |
| **Plan** | 什么都不能改。改变东西的请求被拒绝，也不出卡。你连接的工具也被拒绝。 |
| **Bypass** | 完全访问，不问。 |

在 **Manual** 下：

- **这些要问：** 写入或编辑文件、任何不在一份很短的"只看"命令清单里的命令、以及你连接的
  每个工具。浏览器工具里，打开页面、点击与输入要问。
- **这些不问：** 读文件、列目录与搜文件夹、以及只看命令如 `ls`、`cat` 与
  `git status`。这些命令只在带"只是看"的选项时才免问运行：`sort -o FILE`、`rg --pre PROGRAM`、
  `tail -f`、`date -s` 与 `git grep -O` 要问，任何检查不认识的选项也要问。带重定向、链
  （`;`、`&&`）、变量或任何检查不识别的其他东西的命令要问。
- **网页搜索与打开网页每次聊天问一次。** 聊天里的第一次显示一张卡，带搜索词与它们去的
  服务、或带页面地址。**批准**覆盖该聊天余下的部分。**拒绝**告诉助手
  你不允许上网，它没有网也继续。Plan 与 Bypass 不问。模型挑搜索词与
  地址，所以你对话里的词可能出现在搜索或网址里，这就是第一次要问的原因。
  在设置、工具里你可以关掉网页工具，或打开**让助手上网搜索不必问**，它默认关。
  Manual 模式里的定时任务不能应答卡，所以它的网页调用被拒绝，除非那个开关
  开着（`strata-gate.mjs`）。
- **聊天文件夹只是智能体的起点。** Manual 模式不会把它限制在那里。你
  批准的东西能碰你用户账户能碰的一切，所以按批准前先读卡。
- **你的 key 不进它的命令。** 智能体的 shell 拿不到名字里含 KEY、TOKEN、
  SECRET、PASSWORD、CREDENTIAL 或 AUTH 的环境变量。
- **定时任务**默认在 Plan 模式运行。没人在屏幕前时，求批准的请求被答"不"。
- **停止**结束一次聊天的运行。关闭标签页不会。

智能体跑在带随机 token 的回环地址上，所以网络上的其他程序够不到它。

## 开源与报告问题

Strata 是 MIT 许可，全部代码在 [github.com/Niko1221/Strata](https://github.com/Niko1221/Strata)。
读它、构建它、对照它。Strata 还没有过外部安全审计。

要报告安全问题，用 GitHub 的私有报告（仓库的 **Security** 标签），如
[SECURITY.md](../.github/SECURITY.md) 所述。普通问题与想法可以去
[issue](https://github.com/Niko1221/Strata/issues)。

## 在代码里到哪里核对这些

| 主题 | 文件 |
| --- | --- |
| 模型下载与钉住 | `setup.py`、`terminal/tools/mtp_fetch.py`、`terminal/tools/image/qimage.py`、`app/host/server/models.mjs`、`image-models.mjs` |
| 更新源、签名 | `terminal/strata_control/feed.py`、`signing.py`、`transfer.py`、`update_keys.json`、`terminal/strata_cli/update_cmd.py` |
| 应用更新器 | `app/desktop/src-tauri/src/updater.rs`、`app/desktop/src-tauri/tauri.conf.json` |
| 运行时拒绝的下载 | `terminal/strata_control/acquisition.py`、`app/host/server/acquisition.mjs` |
| 一行安装器 | `tools/packaging/install.sh`、`tools/packaging/install.ps1` |
| 网页工具与智能体的批准 | `app/host/server/agent/plugins/strata-gate.mjs`、`agent/profile.mjs`、`web-search-ddg.mjs`、`web-search-bing.mjs`、`web-search-keyed.mjs` |
| 外部模型服务 | `app/host/server/model-providers.mjs` |
| 共享、隧道 | `app/host/server/local-share.mjs`、`cloudflare.mjs`、`terminal/strata_cli/launch/access.py` |