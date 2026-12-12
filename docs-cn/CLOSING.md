# 收尾：什么结束引擎，以及何时结束

> 译自 [docs/CLOSING.md](../docs/CLOSING.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

规则：**启动 Strata 服务器的东西、以及它启动的引擎，会在启动它们的任何东西结束时结束，无论那是
怎么个结束法。**有一条干净路径（引擎完成或取消它的请求、释放内存、退出），它背后还有一层不依赖
任何 Strata 代码的保证（崩溃、`kill -9`、控制台关闭、注销）。先尝试干净路径；引擎没有及时退出
就被杀掉。两种之后，端口和 GPU 显存都释放。

## 运行引擎的两种方式

| | 由谁启动 | 随什么结束 | 怎么停它 |
|---|---|---|---|
| **前台** | `strata serve --profile NAME`（或 `python terminal/serve/server.py`） | 终端 / 那条命令 | Ctrl+C、关闭窗口、`kill` |
| **后台服务**（有意为之） | `strata runtime start --profile NAME` | 什么都不随：终端关了它继续服务 | `strata runtime stop --profile NAME` |
| **桌面应用的引擎** | 应用（profile `app-1`、`app-2`、...） | 应用：它的窗口、它的进程、它的主机 | 关闭应用，或应用的卸载 |

后台服务是一个有意的选择，并且始终是：`runtime start` 启动的所有者主机不绑定到运行它的终端。
这在 `strata runtime --help` 里有文档。如果你想让它跟随某个进程，`--die-with-pid PID` 把它绑到
那个进程（应用对它启动的每个引擎都这么做）。Terminal 启动的引擎永远不会被应用停掉，应用的
`app-N` 引擎也不会被 Terminal 停掉，除非你运行 `runtime stop --profile app-1`。

## 每种结束方式做什么

先走干净路径：服务器收到停止请求，排空或取消当前请求（`--shutdown-timeout`，Terminal 里 30 秒，
应用的引擎 15 秒），向引擎写 `STOP` 然后 `QUIT`（仍在运行的请求在它下一步被取消），等 20 秒，
terminate，再等 5 秒，kill。引擎和图像编码器运行在它们自己的进程组里（Windows 上是新的进程组），
这样终端的 Ctrl+C / hangup 只到达服务器，服务器按那个顺序停引擎，而不是让引擎死在一个请求底下。

| 事件 | Windows | Linux | macOS |
|---|---|---|---|
| 终端里 Ctrl+C | 服务器处理，干净停止 | 同（SIGINT） | 同 |
| `kill`（SIGTERM）、`docker stop`、systemd stop | 不适用 | 干净停止 | 干净停止 |
| Terminal 窗口关闭 / `ssh` 断开 | console close 事件：干净停止（系统给约 5 秒）；job object 结束剩下的一切 | SIGHUP：干净停止。用 `nohup` 启动时除外（那表示要求比终端活得久） | 同 |
| Ctrl+Break | 干净停止 | 不适用 | 不适用 |
| 注销、关机 | console logoff/shutdown 事件，然后是 job object | 会话管理器发来的 SIGHUP/SIGTERM | 同 |
| 服务器被杀（`taskkill /F`、`kill -9`、崩溃） | 引擎在一个由服务器拥有的 kill-on-close job object 里：立刻结束 | `PR_SET_PDEATHSIG` = SIGKILL，在引擎启动前由一个长寿命线程设置（该信号绑定到 fork 它的线程，而不是进程） | 一个看守进程持有连到服务器的管道；服务器死时看守在核对 PID 与启动时间后结束引擎 |
| 所有者主机（`runtime start`）被杀 | 装着服务器树的 job object 结束它 | 服务器的所有者管道关闭：它收到 SIGTERM 并干净停止，宽限期后 SIGKILL | 同 |
| 应用被关闭（窗口 X、正常退出） | 主机通过 Control 停掉应用的引擎（排空、结束），然后退出；60 秒期限，然后 job object | 同，没有 job object：所有者跟随主机 | 同 |
| 应用被杀、崩溃、注销 | 应用周围的 job object 结束主机、Control、所有者主机、服务器和引擎 | 主机一秒内看到父进程没了，干净地停掉引擎；每个所有者跟随主机的 PID（`--die-with-pid`） | 同 |
| 应用的主机崩溃 | 每个所有者看到主机的 PID 没了（约一秒）并排空停掉它的引擎 | 同 | 同 |

`terminal/strata_control/procs.py` 是每一处"这还是我启动的那个进程吗"判断背后的身份规则：
PID **加**启动时间**加**命令行，在每次发信号的时刻再核对一遍。只有 PID 从不发信号。

## 残留物，以及如何找到它们

Strata 启动的每个引擎、图像编码器和服务器都写一份小的私有记录（`<state>/procs/<pid>.json`：
PID、启动时间、命令行，及其父进程的同样信息）。进程结束时记录被移除。如果一切都死了还剩进程，
下面这些中的下一个会在上述核对之后结束它：

* 下一次引擎启动（`strata serve`、`runtime start`、应用加载模型），针对机器上任何父进程已不在的
  残留物；
* `strata runtime stop --profile NAME`，当所有者主机丢失时（它结束记录中的服务器和引擎并清掉
  私有状态，而不是以 "runtime control is unavailable" 报错）；
* `strata runtime cleanup [--profile NAME]`，按需（`--json` 供脚本用）；运行中的实例绝不会被碰；
* 应用主机，启动时一次。

更早的 Strata 版本留下的引擎不写记录。引擎启动时，一个**恰好是即将启动的那个可执行文件的孤儿**
（命令行上带 `--serve`、没有活着的父进程：它的服务器没了）会以同样方式被结束；另一个安装的引擎，
或任何父进程还活着的进程，不会。设 `STRATA_KEEP_LEFTOVERS=1` 可同时关掉这两项检查。

## 一个应用，一个或多个引擎

桌面应用是单实例的（Tauri single-instance 插件）：再次启动它只会聚焦已打开的窗口，什么都不启动，
所以两个应用永远不会争抢 `app-N` 槽位。一个应用可以运行多个引擎（例如每 GPU 一个）：应用加载的
每个模型在 Control 下都有自己的 profile `app-1`、`app-2`、...，各有自己的所有者、服务器和引擎，
并随应用一起停止。模型用哪块 GPU 由模型的运行配置（`gpu`）决定；应用为每个已加载模型启动一个
引擎。按模型选卡需要在 Models/Serving 界面里加一个控件；目前没有（需要什么见 `f-split-life`
流的备注）。

## 如何证明

`terminal/tests/terminal/lifecycle_matrix.py` 用 fake 引擎包、或真实引擎（`--config RUN.json
--components DIR --vram`）运行上面每种情况，并在每例之后断言：树中没有任何进程残留、端口空闲、
runtime 租约可以拿走、GPU 显存归还。`terminal/tests/terminal/test_lifecycle_matrix.py` 是它的
pytest 包装（需要控制台窗口的例子用 `STRATA_MATRIX_CONSOLE=1` 运行）。
`app/desktop/scripts/app-close-matrix.py` 驱动已安装的 Windows 应用（正常关闭、窗口 X、被杀的应用、
主机崩溃、第二次启动、两个引擎）。`terminal/tests/terminal/ssh_disconnect.py` 在 Linux 机器上断开
一个真实 ssh 会话。