# Strata 的 MCP 服务器：让你的 AI 助手安装并运行 Strata

> 译自 [docs/MCP_SERVER.md](../docs/MCP_SERVER.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向使用 AI 助手、并希望它来安装、启动、停止和检查 Strata 的用户。
`terminal/tools/strata_mcp.py` 是一个面向你已经在用的助手（Claude Code、Claude Desktop、
Cursor、VS Code、Codex ...）的 [MCP](https://modelcontextprotocol.io) 服务器。添加一次
（[快速开始](#添加它)），然后用大白话问：

- "Install Strata for this PC."
- "Start Strata." / "Stop Strata."
- "Is Strata running? How much VRAM does it use?"
- "Which Strata model fits my PC?"
- "Strata didn't start. What does the log say?"
- "How fast is Strata on this PC?"（一次简短的速度测试）
- "How do I connect Open WebUI / the OpenAI SDK / Claude Code to Strata?"

助手调用服务器的工具。这些工具运行 Strata 自己的 setup，并按启动脚本的方式启动模型。它是
一个只用标准库的 Python 文件，所以在 setup 创建 `.venv` 之前就能用。它需要 Python 3.10 或更新，
Windows 上要 64 位。

它与[来自 MCP 服务器的工具](../docs/DETAILS.md#tools-from-mcp-servers)不是一回事。那个功能
（`terminal/serve/mcp.py`）让 *Strata 模型*在它的聊天页里调用你 MCP 服务器的工具。本页是另一个
方向：*你的助手*管理 Strata。

## 添加它

这是一个可选的**源码检出工具**。安装已发布的应用或 Terminal 不需要它。
普通的助手辅助安装请用 [AI_SETUP.md](AI_SETUP.md)。

你需要一份 Strata：GitHub 上的 zip，或 `git clone https://github.com/Niko1221/Strata`。下面
`C:\Users\you\Strata`（Windows）与 `/home/you/Strata`（Linux）代表那个文件夹。Linux 上用
`python3`。Windows 上如果 `python` 不在 PATH 里，用 `py`。

### Claude Code

```bash
claude mcp add strata -- python C:\Users\you\Strata\terminal\tools\strata_mcp.py         # Windows
claude mcp add strata -- python3 /home/you/Strata/terminal/tools/strata_mcp.py           # Linux
```

加 `--scope user` 让它出现在每个项目里。Claude Code 里的 `/mcp` 显示它已连接。

### Claude Desktop

打开 Settings > Developer > Edit Config（`claude_desktop_config.json`）并添加：

```json
{
  "mcpServers": {
    "strata": {
      "command": "python",
      "args": ["C:\\Users\\you\\Strata\\terminal\\tools\\strata_mcp.py"]
    }
  }
}
```

Linux 上用 `"command": "python3"` 和 `"args": ["/home/you/Strata/terminal/tools/strata_mcp.py"]`。
更改后重启 Claude Desktop。

### Cursor

每个项目用 `~/.cursor/mcp.json`，单个项目用其中的 `.cursor/mcp.json`。格式与 Claude Desktop
的相同：

```json
{
  "mcpServers": {
    "strata": {
      "command": "python",
      "args": ["C:\\Users\\you\\Strata\\terminal\\tools\\strata_mcp.py"]
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

在工作区里用 `.vscode/mcp.json`，或从命令面板运行 "MCP: Open User Configuration"：

```json
{
  "servers": {
    "strata": {
      "type": "stdio",
      "command": "python",
      "args": ["C:\\Users\\you\\Strata\\terminal\\tools\\strata_mcp.py"]
    }
  }
}
```

Linux 上用 `"command": "python3"` 和 `"args": ["/home/you/Strata/terminal/tools/strata_mcp.py"]`。

### Codex CLI

在 `~/.codex/config.toml` 里：

```toml
[mcp_servers.strata]
command = "python"
args = ['C:\Users\you\Strata\terminal\tools\strata_mcp.py']    # Linux: command = "python3", args = ["/home/you/Strata/terminal/tools/strata_mcp.py"]
tool_timeout_sec = 180                                # strata_stop / strata_benchmark can take longer than 60 s
```

### 任何其他 MCP 客户端

命令是 `python <Strata 文件夹>/tools/strata_mcp.py`。传输是 stdio。它讲 MCP revision
2025-06-18，也讲 2025-03-26 和 2024-11-05。

`--root <文件夹>` 管理文件所在文件夹之外的一个 Strata 文件夹。例如：
`python D:\tools\strata_mcp.py --root D:\Strata`。

## 工具

| 工具 | 作用 | 参数（全部可选） |
| --- | --- | --- |
| `strata_status` | 是否有模型在运行：模型、引擎版本、上下文、忙还是闲、占用的显存与内存。装了什么：模型、启动脚本、引擎版本、数据文件夹、下载。进行中的安装。这台 PC 的硬件：OS、CPU、内存、GPU、页面文件、空闲磁盘。setup 为这台 PC 推荐的模型与上下文。 | `port`、`hardware`（true/false） |
| `strata_models` | setup 提供的每个家族与尺寸（qwen、swift、coder、unsloth、gyro、nvfp4，以及 Qwen3.6-35B-A3B），带下载大小、所需内存、是否装得下这台 PC、是否已安装。还有上下文长度与推荐。 | - |
| `strata_scan` | 说明一个文件夹里的或用户已有的一个模型文件是什么（按内容，不按名字）：构建、每个文件的角色、是否发布版文件、缺什么及其大小与来源，以及缺失文件的下载会放到哪。只读：不移动、改名、写入或修复任何文件。 | `path`（必填）、`verify`（`none`、`size`、`sha`）、`dest`、`pictures`、`draft`、`loop` |
| `strata_remove` | 删除一个已安装模型自己的文件（GGUF、包文件夹、运行配置），且不动其他已安装模型仍在用的东西。没有 `confirm: true` 时只返回计划。先停掉模型。 | `model`（必填）、`confirm` |
| `strata_reset_model` | 把一个已安装模型恢复为 Strata 当前的默认值：它的运行配置（连同旧版本或本人加过的每个选项）、调优预设与已存调优都被移除；会保留一份运行配置的副本；模型文件、包、草稿层和引擎保留。之后重新准备该模型（`strata_install`）。没有 `confirm: true` 时只返回将被移除的内容。与 Terminal 里的 `strata models reset ID [--yes]` 相同。 | `model`（必填）、`confirm` |
| `strata_install` | 不带问题地后台运行 setup（见下文）。没有 `confirm: true` 时只返回计划。第二次调用显示进度。`cancel: true` 停止安装。 | `family` 与 `model`（`strata_models` 列出的那些）、`context`（1024 ... 2097152；常见尺寸 8192 ... 524288）、`vision`（no、yes、gpu、cpu）、`kv`（int8、q4_0、k8v4）、`gpu`（一个数字）或 `gpus`（"0,2"、"all"）、`backend`（auto、cuda、hip）、`low_ram`（auto、on、off、resident、mmap）、`port`、`data_dir`、`gguf_dir`（放模型 GGUF 文件的文件夹，会被检查且不再下载）、`confirm`、`cancel` |
| `strata_start` | 后台启动一个已安装模型并等到它应答。如果 `wait_seconds`（默认 50）后还没就绪，返回 "loading"。 | `model`（`strata_status` 里的一个 id，如 `q2_0`、`coder-iq1_m`、`swift-iq3_xxs`；默认：最近使用的）、`port`、`gpu`、`wait_seconds`（0-600） |
| `strata_stop` | 经服务器自己的 API 卸载模型，然后结束它启动的服务器。 | `port`、`force` |
| `strata_logs` | 服务器日志、引擎日志或 setup 日志的最后几行。 | `source`（server、engine、setup）、`model`、`lines`（1-500） |
| `strata_benchmark` | 发送一个简短的固定请求（贪心、关思考），报告输出与提示词 token/秒。 | `port`、`max_tokens`（16-512） |
| `strata_connect_info` | OpenAI 与 Anthropic 的 base URL、模型 id、是否需要 key，以及 Claude Code、Codex、OpenAI SDK、curl、Cursor、Continue 和 Open WebUI 的设置。 | `port` |

每个结果都是带一行 `summary` 的 JSON。它既作为文本也作为 MCP 结构化内容发送。

## 工作方式

**安装。**`strata_install` 用 setup 自己的逻辑和表（它导入 `setup.py` 的 `MODELS`、`FAMILIES`、
`CONTEXTS` 与内存检查）填上你留空的部分：

- setup 自己会选的尺寸：60 GB 内存起 IQ3_XXS、约 44 GB 起 Q2_0、约 28 GB 起 Coder，
  再往下 GPU 补内存时用低内存模式的 Coder；
- setup 按 GPU 显存推荐的上下文；
- 模型能读图时开图片（24 GB 显存以下阅读器跑在 CPU 上、24 GB 起跑在 GPU 上，NVIDIA 与 AMD 卡；
  Mac 在它自己的 GPU 上读）。

第一次调用返回计划：下载大小、空闲磁盘空间、内存检查，以及确切的 setup 命令。助手应把计划
展示给你，你同意后再带 `confirm: true` 调用一次。

然后它运行与 `START-HERE.bat` / `setup.sh` 相同的步骤：

1. 如果缺 `.venv`，用它运行的 Python 创建 `.venv`。
2. 以后台进程运行 `setup.py --yes --no-start --family ... --model ... --context ... --vision ...`。
   输出进 Strata 文件夹里的 `.strata-mcp/setup.log`。

工具立即返回。再调用它可查看步骤（1-7）、下载百分比或 setup 的错误信息。setup 已完成的一切
在下次运行时跳过，下载会续传。如果 AI 应用关闭，安装继续运行。当这个服务器启动的模型正在
运行时安装会被拒绝，因为 setup 可能替换该模型使用的引擎文件。

**启动。**`strata_start` 运行与 `run-<model>` 脚本相同的命令 `serve/server.py --engine strata
--config strata-<model>.json --port N`，用 venv 的 Python，不带 `--open`（无浏览器）、不带
控制台窗口。服务器输出进 `.strata-mcp/server.log`。工具随后轮询 `GET /health` 直到模型应答。
加载要 1-3 分钟。如果服务器在加载期间结束，工具返回它日志的结尾。模型在 AI 应用关闭后继续
运行，直到 `strata_stop`。如果 AI 应用把工具跑在一个不允许进程离开的 Windows job 里，模型
会随应用一起结束。

两种情况会被拒绝：

- 已有模型在运行：工具返回它、什么都不启动；
- 别的程序占用端口：工具会说明。

**停止。**`strata_stop` 先发 `POST /unload`。服务器向引擎发 `QUIT`，引擎自己释放它的显存与
锁页内存，如同你关闭窗口时一样。然后服务器结束：

- Linux：SIGTERM，它走服务器自己的 Ctrl+C 路径。
- Windows：进程结束。它的 job object 结束视觉编码器与它启动的 MCP 服务器。

有请求在运行时，除非你传 `force: true`，工具会拒绝。

**状态。**工具在 127.0.0.1 上读 `GET /health`、`/v1/status`、`/status` 与 `/metrics`。
如果该文件夹的某个配置设了 `api_key`，工具随自己的请求带上那个 key。它从不显示 key。

## 安全

- **没有 shell，没有自由路径。**每个参数都对照固定 schema 和 setup 自己的选项检查。未知参数、
  setup 不提供的模型或家族、或数字与逗号之外的 `gpus` 值，在任何东西运行之前就被拒绝。
  命令按参数列表传递；不过 shell。
- **路径。**唯一的路径参数是 `data_dir`。它必须是其中之一：
  - 当前的 Strata 数据文件夹；
  - Strata 文件夹内的一个文件夹；
  - 一个新的绝对文件夹，名字以 `Strata` 开头（如 `D:\Strata-data`），父目录存在，
    且不在系统文件夹里。

  `..`、相对路径和网络（UNC）路径被拒绝。日志只从 `.strata-mcp/` 以及配置点名的引擎日志读取，
  前提是该日志在 Strata 文件夹或数据文件夹内。
- **只管它自己的进程。**服务器为它启动的每个进程在 `.strata-mcp/*.json` 里记录进程 id *和启动
  时间*。只有两者都匹配才结束进程，所以 OS 分配给别的程序的进程 id 绝不会被动到。以其他方式
  启动的 Strata（它的窗口、一个运行脚本、一个服务）只经它的 API 请求卸载模型。要结束那个
  服务器，关掉它的窗口。
- **大下载需要一个"是"。**`strata_install` 在被带 `confirm: true` 调用之前什么都不做。计划
  先展示下载大小与空闲空间，磁盘太小则安装被拒绝。
- **仅限本地。**服务器检查 `127.0.0.1`，从不改网络设置：它不用 `--host 0.0.0.0` 或 API key
  安装。要在网络上共享 Strata，自己运行 setup（见[使用它](../docs/DETAILS.md#using-it)）。
  实验性选项也留着不开：速度投影、超过 262K 的 rope scaling 和 `--build`。那些请手工运行 setup。

## 疑难解答

- **助手看不到工具。**手工运行那个命令：
  `python C:\Users\you\Strata\terminal\tools\strata_mcp.py`。它应向 stderr 打印
  `[strata-mcp] ready (Strata folder ...)` 并等待输入（Ctrl+C 结束它）。如果它报告
  `not a Strata folder`，是路径错了或需要 `--root`。旧于 3.10 的 Python 被拒绝。
- **安装失败。**向助手要 setup 日志（`strata_logs` 带 `source: setup`），或打开
  `.strata-mcp/setup.log`。setup 的 `[X]` 行说明要修什么。然后再装一次：每个完成的步骤
  都会跳过。
- **模型启动不了。**用 `strata_logs` 拿服务器日志，用 `source: engine` 拿引擎日志。
  [疑难解答](../docs/DETAILS.md#troubleshooting)有常见原因。
- **测试。**`python -m unittest terminal/tools/test_strata_mcp.py` 用 fake 的 setup 与服务器
  运行测试。它们不下载任何东西、不用 GPU。