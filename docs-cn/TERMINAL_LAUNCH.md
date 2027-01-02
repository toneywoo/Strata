# `strata launch`：安装设置、服务与监视

> 译自 [docs/TERMINAL_LAUNCH.md](../docs/TERMINAL_LAUNCH.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

这一页给所有使用已安装 Terminal 的人。一条命令选模型、调优、开始服务
并打开一个监控器。它还能连接你的编程应用。各屏幕的文本预览在
[docs/terminal-previews/](../docs/terminal-previews/)（`launch-*.txt`）。

## 快速开始

1. 用 [INSTALL.md](INSTALL.md#terminal) 里的一行命令安装 Terminal。
2. 运行 `strata launch` 跟着屏幕走，或者运行不带屏幕的命令：

```sh
strata launch --plan --family qwen --model q2_0            # what would happen; nothing changes
strata launch --family qwen --model q2_0 --yes --no-tui    # download, serve, print the address, return
strata launch --status                                     # what is serving now
strata launch --stop
```

`strata launch --help` 列出每个 flag 并带示例。不认识的模型或 flag 会得到一句平实的话
和最近的匹配。

## 安装（一行）

Linux 与 Mac：

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

Windows PowerShell（之后开一个新终端）：

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

更多见 [INSTALL.md](INSTALL.md#terminal)。安装器不需要管理员权限，并把 `strata` 放进你的
PATH。管式安装器该信到什么程度，在 [SECURITY.md](../.github/SECURITY.md)。引擎（跟你的显卡
说话的那部分）随第一个模型一起来：`strata launch` 从同一个发布取适配你卡的引擎、校验它的
签名、并在使用前试启动。

## 各屏幕

1. **开始：** 保存的预设（名称、模型、上下文、并行请求、调过优与否、最近使用）、
   "从头设置"或"用我已有的模型文件"。
2. **模型：** 应用与 `setup.py` 共享的目录，带下载体积、它需要什么（显存与内存）以及
   "放得下 / 紧 / 这台电脑放不下"。这是警告，绝不拦截。n-gram 表留在你的 SSD 上、
   不计入。`o` 选你自己的文件（一个文件夹或一个 `.gguf`）。
3. **文件夹：** 模型文件存在哪里，带空闲空间。对已经装好的模型（包括桌面应用装的），
   它从模型所在处开始、只列缺的东西（草稿层约 5.2 GB；图片读取器 0.9 GB）。
4. **上下文**（8K 到 512K，附每档多花的内存）与内存格式（`m`：8 位或 4 位）。
5. **图片：** 只对能读图片的模型。它们默认开（`--vision off` 或"否"关掉）。在受支持的
   家族上，Strata 在所有显存大小上都使用动态弹性 GPU 视觉（空闲显存 `0 MiB`，按需借用
   专家尾部显存并立即归还；显式的 `--vision cpu` 或 `--vision gpu` 按模型覆盖）。对老的
   `Qwen3.8-Flash-Next`，读取器在 24 GB 以下的卡上跑 CPU、24 GB 起跑显卡
   （`terminal/strata_control/vision_reader.py`）。若引擎包没有图片读取器，
   图片默认关，屏幕会这么说。
6. **并行请求：**"适配你的卡"（12 GB：1，20：2，24：3，32 及以上：4；用 DFlash2 起草器时
   为 1）或 1 到 8 的数字，放不下时给警告。启动后核对生效的槽数。
7. **调优：** 快速（约 20 分钟）、彻底（最多 2 小时）或跳过。屏幕第一次建议快速；
   命令行除非你加 `--tune` 否则跳过调优。
8. **高级**（可选）：每个引擎设置连同它的默认值、调优值与你的值。你可以编辑、重置、
   或按名字添加一个设置（对照引擎自己的清单校验，不认识时警告而不是拒绝）。它还显示
   确切的命令与对应的 `strata launch` flag。
9. **访问：** 只限这台电脑（127.0.0.1）、你的网络（局域网地址与 key）、Cloudflare 快速
   隧道（需要 `cloudflared`）或 Tailscale（需要它已安装并连接）。还有端口与一个 API key。
   超出本机建议带 key：Strata 做一个，`t` 关掉它。没有 key 服务器照样启动，并警告
   够得到端口的任何人都能用这个模型与它的工具；`--no-api-key` 在无屏幕时做同样的事，
   Cloudflare 隧道上的警告更重。
10. **保存为预设**并启动。下载显示进度，然后引擎启动、监控器打开。除非你传 `--open`，
    否则不打开网页。

按键：方向键选择，Enter 继续，Esc 返回，`?` 解释当前屏幕，`q` 退出。

有两块以上可用的显卡时，模型一步还会问每块卡的角色（M 主、H 辅助、O 关）。在命令行
`--gpu-roles 1=main,0=helper` 做同样的事（[MULTI_GPU.md](MULTI_GPU.md)）。

## Flag

```sh
strata launch --preset "IQ3_XXS 128K"                                  # a saved preset (opens the monitor)
strata launch --family qwen --model iq3_xxs --context 128k --parallel 4 --vision off --tune quick \
              --access lan --port 8080 --save-preset "Office" --no-tui
strata launch --model-path /data/models/IQ3_XXS --no-tui               # files you already have
strata launch --preset Office --set prefill=65536 --set STRATA_PIN_BY_NEED=1 --no-tui
strata launch --family qwen --model q2_0 --context 64k --restart --no-tui
strata launch --list-presets
strata launch --show-key
```

| Flag | 作用 |
| --- | --- |
| `--preset NAME` | 启动一个保存的预设。其他 flag 只改那一次启动；加 `--save-preset` 才保留。 |
| `--family`、`--model` | 模型家族与尺寸，例如 `qwen`、`q2_0`。大小写任意。 |
| `--model-path PATH` | 用你已有的模型文件：一个分片文件夹，或一个 `.gguf` / `.strata` 文件。你自己的微调、合并、以及 Strata 能跑的模型的其他量化也行：就地使用、在列表里作为官方包旁边的自定义构建列出、绝不拷贝。 |
| `--custom-label NAME` | 你的自定义构建在列表里的名字（默认：文件名）。它有自己的设置文件；该模型的官方安装不受影响。`strata models remove ID` 把它移出列表、保留你的文件。 |
| `--data-dir DIR`、`--move-data` | 新下载去哪里。`--move-data` 连同你已有的模型一起搬。 |
| `--context SIZE` | `32k`、`64k`、`128k`、`256k` 或一个 token 数。 |
| `--kv FORMAT` | 对话内存格式。Flash-Next 上用 `int8`（默认）、`q4_0`、`k8v4` 或 `fp16`。Qwen3.6 与 Ornith 上引擎默认 `fp32`。要 `fp8` 用 `int8` 或 `fp8`，要 `fp4` 用 `q4_0`，或用 `fp16`。 |
| `--vision off\|on\|gpu\|cpu` | 图片读取。默认：模型与引擎能读时开。 |
| `--vision-tokens N` | 独立读图器开启时每张图片的最大图片 token 数，例如小字用 `1024`。省略则保持读图器预算。 |
| `--parallel N` | 同时应答的请求数，1 到 64。Inkling-2-Mini 最多跑 64；Qwen 引擎在 NVIDIA 与 AMD 卡上保留 16、别处 8（跨多卡的层拆分可以更多）；Hy4-Flash 一次一个。某个家族或卡撑不住 N 时，启动用平实的话说明（Inkling：所选上下文下槽放不进卡、或留给模型显存太少时）。默认：适配你的卡；用 DFlash2 时一次一个（引擎有的地方是 Auto 起草器）。 |
| `--mtp on\|off` | 草稿层。`off` 省约 1 GB 显存、但更慢。默认：开。 |
| `--drafting auto\|mtp\|dflash2\|off` | 哪个起草器往前猜。`dflash2` 只用于 Qwen3.8-Flash-Next、它的起草器下载一次（有调优起草器的模型 0.34 GB，Intel Arc 上 0.52 GB，其余 1.2 GB）。跑不起来时改用 MTP，启动会说明原因。 |
| `--gpu LIST`、`--gpu-roles LIST` | 用哪些卡、每卡一个角色。 |
| `--tune quick\|thorough\|skip`、`--tune-allow-small`、`--retune` | 调优。`--retune` 重新测量；这台电脑上同一组选择以前调过的模型复用存下的结果。 |
| `--set KEY=VALUE` | 一个高级引擎设置或 `STRATA_*` 变量（可重复）。不认识的名字给警告。 |
| `--vram-reserve-mib N` | 让引擎留出 `N` MiB 显存空闲。例如 `--vram-reserve-mib 8192` 是要 8 GiB。这与 `--set vram-reserve-mib=N` 相同。 |
| `--pool-cores LIST` | 实验性：把 CPU worker 钉到这些逻辑处理器，例如 `2-14:2`（[DETAILS.md](../docs/DETAILS.md)）。 |
| `--access local\|lan\|cloudflare\|tailscale`、`--port N` | 谁能够到服务器。 |
| `--api-key KEY`、`--api-key-env NAME`、`--new-key`、`--no-api-key` | 客户端必须发送的 key。`--api-key-env NAME` 只存变量名（`api_key_env`），未设置时失败关闭，因此明文秘密绝不会写进 `launch/*.json`。 |
| `--save-preset NAME`、`--list-presets`、`--delete-preset NAME` | 预设。 |
| `--no-tui` | 不要屏幕：服务、打印地址、返回。 |
| `--yes` | 不问。它绝不重启在跑的模型。 |
| `--restart` | 停掉在服务其他选择的模型（或占着端口的），然后启动这些。 |
| `--open` | 服务开始后打开服务器的网页。 |
| `--plan` | 显示将会发生什么然后退出。列出模型、上下文、图片设置与将下载什么（都已在本地时为 0）。 |
| `--feed URL\|DIR` | 签名的更新源。默认：`STRATA_UPDATE_FEED` 或项目的。 |
| `--output human\|json` | 输出格式。 |
| `--status`、`--stop`、`--show-key` | 显示、停止、或打印在跑的启动的 key（加 `--preset NAME` 挑一个）。 |

更新方面，`strata update --want-shape SHAPE` 安装或更新特定的模型形状引擎（`q4_lite`、`nemochonk`、`hy4`、`dsv41`、`glimmer`、`ling32`、`inkling2`），设置 `STRATA_DELTA_UPDATE=1` 则选装钉住 GGUF 文件的字节范围增量更新。

预设是 `launch-presets/`（profiles 文件夹旁边）里的小文件。一次运行使用共享 profile
`launch-<name>` 与共享的调优预设（`strata presets`），所以应用也看得到它们。

**引擎选项取哪个值。** 一次启动的运行配置（状态文件夹里的 `launch/<name>.json`）在每次
启动时重新构建。对每个选项，下面四样里第一个有它的胜出，文件、`strata status` 与
引擎命令行显示同一个值：

1. **显式启动值：**这条命令行说的（`--set draft-conf=0.35`、`--context`、...）。它们对这次
   启动和任何给了相同 flag 的启动生效（保存的预设保留它的 `--set` 值）。下次不留这个
   flag 它就没了。`--set KEY=off` 移除该选项。
2. **持久覆盖：**你手动设的选项：模型运行配置里的 `user_args`，以及启动文件写出后
   你对 `args` 做的改动。
3. **校准值：**`strata engine calibrate --apply-result` 为这个模型与上下文测出的
   （文件里的 `calibrated`）。换个模型或上下文就作废。
4. **自动：**安装与策略生成的（按卡、卡数、内存适配定起草器置信度）。

Auto 起草器策略在每次启动时重建它的选项、只保留第 1 与第 2 层，所以
`--set draft-conf=0.35` 与 `--set spec=3` 照原样到达引擎。
`--set draft-conf=off` 移不掉 DFlash2 起草器需要的选项：改用 `--drafting off` 或
`--drafting mtp`。

**有模型在服务时启动。** 相同的选择不重启任何东西、打印在跑的地址，或者说模型仍在加载（退出码 6）。不同的选择
（另一个上下文、图片、访问方式，或同一端口上的另一个模型）会让屏幕问一次：
"用这些设置重启模型？进行中的回答会停止。"带 `--no-tui` 时命令拒绝、用一行点名
在跑的模型、它的端口与设置。加 `--restart` 或先跑 `strata launch --stop`。
不同的 `--port` 与第一个服务器并排跑；两个大模型可能放不进同一块显存，
启动会这么说。

## 每次启动的默认值

你想让每个模型与预设都用的设置可以放进一个文件 `run-defaults.json`，与 `launch-presets`
文件夹并排：Linux 与 macOS 上是 `~/.config/strata/run-defaults.json`，Windows 上是
`%APPDATA%\Strata\run-defaults.json`。没有这个文件就什么都不变。

它放一个只含服务器设置的 JSON 对象：网页设置视图的那些键（`sampling` 连同 `temperature`、
`top_p`、`top_k`、`min_p`；`reasoning_budget_tokens`、`fit_max_tokens`、`anthropic_thinking`、
`effort_position`、`aliases`、`idle_unload_s`、`lazy_load`、`engine_silence_s`、`api_monitor`）
与 `undeclared_tool_calls`（`"text"` 或 `"call"`）。每个值按设置视图的规则校验；
不允许的键或值不对的键被跳过、并在启动时点名，其余的照常生效。引擎选项与 `mtp`
不放这里。

```json
{ "undeclared_tool_calls": "call", "sampling": { "temperature": 0.6 } }
```

这是最低的一层。模型自己配置里的设置压过它们，你在设置视图里改的值或这次启动自己的
选择（`--set idle-unload=60`）也压过它们。你编辑文件后，下次启动用新值。
`strata launch` 会说出它用了哪些默认值。应用不读这个文件。

## 启动之后：监控器

监控器有七个视图。按 `1` 到 `7` 或用方向键。

| 键 | 视图 |
| --- | --- |
| 1 | 概览：模型状态、速度、GPU 负载、显存、温度、功耗、PCIe、CPU、磁盘、上下文占用、显存里的专家、系统内存、最近的请求。它读服务器的 `/metrics`，与浏览器监控器一样。 |
| 2 到 6 | 服务、请求、引擎、硬件、日志 |
| 7 | 连接：地址、key（藏到按 `k` 才显示）与每个应用的设置 |

在连接视图里，`c` 拷贝一份设置，`w` 备份后写入，`h` 按那个应用发请求的方式发一条提示
与一次工具调用来检查它。列表保持两列分隔。**厂商已测**是它的制造商用哪份应用版本测过
这套设置。**本服务器**是 `h` 之后你的服务器的未检查、通过或失败。

`q` 问你是继续在后台服务还是停止。停止会卸载模型并释放显存。

有两块以上卡时，概览显示最忙卡的负载、所有卡的内存、最热的卡、总功耗与
最慢卡的 PCIe 链路，"卡"条最多列 4 块卡、附每块训练出的链路（`5` 打开硬件页）。
每块卡训练自己的链路，所以 x4 槽里的卡在 `Gen5 x8` 的卡旁边读作 `Gen5 x4`。
一块跑在它自身能力更窄链路下的卡显示两个数字（`Gen5 x8 of x16`）：那就是被限到 x8
的卡插在 x16 槽里、或被主板降训的样子。功耗瓦片说明数字是谁的功耗
（`2 cards · limit 360 W`）；硬件页给每块卡自己的上限（`Power 180 W of 300 W`）。
CPU 瓦片显示插槽与核心数。

**Windows 控制台。** 在经典 Windows 10 控制台里，监控器在该字体已安装时把窗口字体
切成 Cascadia Mono 并画出完整外观。否则它画实心块外观、显示一行建议用 Windows
Terminal 的话。什么都不保存，Windows Terminal、Linux 与 macOS 绝不被碰。
`STRATA_GLYPHS=unicode|ascii|solid` 强制某种外观。

## 连接你的应用：`strata connect`

`strata connect` 列出 OpenCode、Codex CLI、Claude Code、oh-my-pi（`omp`）、pi、
Hermes Agent、OpenClaw 与 DeepSeek Harness（内置于应用）。

```sh
strata connect opencode           # print the file and environment, with address, key, model and context filled in
strata connect opencode --write   # write it after asking; anything replaced is backed up
strata connect opencode --check   # send one prompt and one tool call the way that app does
strata connect opencode --check --output json
```

| Flag | 作用 |
| --- | --- |
| `--url URL`、`--key KEY`、`--key-env NAME` | 服务器地址与 key。默认：在跑的启动，否则 `http://127.0.0.1:8080`。 |
| `--model NAME`、`--context SIZE` | 服务器报告的模型名与它启动时的上下文。默认：在跑的启动的，否则 32k。 |
| `--preset NAME` | 从保存的预设取地址、key 与模型。 |
| `--yes`、`--show-key` | `--write` 前不问；打印真实 key 而不是打码的。 |

带 `--output json` 时对象有文件与环境字段、`checks`（每项检查一条，带 `name`、`ok`、
`detail`、`seconds`）与 `checked_server`。`ok` 只在两项检查都通过时为真。退出码在
两项都成功时为 0、否则为 1；那时 `error` 说明哪项检查失败、或服务器够不到。

当在跑的 Strata 服务器为所选模型报告图片输入时，OpenCode 的配置就带上图片输入。

每份配置都对着 32K 上下文的 Strata 服务器测过。已知的限制用平实的话打印，例如：
Claude Code 需要 `CLAUDE_CODE_MAX_CONTEXT_TOKENS`；OpenCode 需要 `limit.input`；
Hermes 除非按配置设置否则拒绝小于 64K 的窗口；OpenClaw 需要 Node 24.16 或更新。

## 你已有的模型

`strata models list` 在这些地方找（一个函数，`terminal/strata_control/discovery.py`）：

- 你用 `--install-dir` 或 `STRATA_INSTALL_DIR` 指名的文件夹（那就只找那一个）
- Terminal 自己的文件夹
- 早先的安装记在 `settings.json` 里的文件夹
- 桌面应用的安装文件夹（Terminal 与它共享）：Windows 上 `%LOCALAPPDATA%\Strata\install`，
  Linux 与 macOS 上 `$XDG_DATA_HOME/strata/install`（通常是 `~/.local/share/strata/install`）

数据文件夹是你设的那个，否则是应用的（它安装文件夹旁的 `app-settings.json`，
否则一个装着模型的 `Documents/Strata`），再否则是 Strata 的默认。

`strata models import PATH --plan` 认得 Gyro-S 与 Gyro-M 文件（TQK6/TQK7 与 TQ2_T 专家）
以及安装装的每一套文件，头部匹配时换个名字也认。它说出哪个运行配置、准备好的包、
草稿层与图片读取器已经存在。什么都不拷贝、不移动。

`strata models explain NAME`（`IQ3_S`、`iq3_s` 或 `qwen/IQ3_S`）显示 `strata launch` 去哪里
找那个模型的文件：它用的数据文件夹、它在 `models/` 下试的每个文件夹名（安装的拼法、
小写 tag、同名的其他大小写）以及在不在这、它要用的文件夹与里面的 `.gguf` 文件。
一个都不在时它点名在的文件夹。`--data-dir FOLDER` 找另一个数据
文件夹，`--output json` 以 JSON 打印同样的内容。它只读文件夹名与文件大小。

## 当这台电脑没有引擎时

`strata launch` 不会拒绝。它说"Strata couldn't find an engine for this computer"并附原因、
问你是否继续（Enter 是；`--yes` 跳过这问）、下载模型，最后以一条点名问题与下一步的
消息结束。退出码是 0，什么都不启动。

## Intel Arc 与不同品牌的卡

- **Intel Arc：**Terminal 下载发布的 Linux SYCL 引擎，但它对 Arc 的模型准备是一个
  它不运行的容器构建。若模型的文件与准备好的包已在磁盘上，`strata launch` 自己写
  运行设置。否则它报告准备问题。准备路线用 [Intel 安装](INTEL_ARC.md)。
- **混品牌：**一个引擎只驱动一个品牌的卡（CUDA：NVIDIA，HIP：AMD）。只提供那些卡，
  一个模型绝不跨品牌拆分。同时两个模型、每品牌一个，不支持。若另一个品牌的卡更大，
  你得到一行这样的说明。

## 限制

- 模型下载使用 `setup.py` 的控制模式（不用 pip、不取引擎、不要编译器），桌面应用也这样。
  它需要互联网与放文件的余地。
- Linux SYCL 包通过 `strata update` 更新。不要手动把它拷进 components 文件夹。