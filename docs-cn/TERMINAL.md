# Strata 终端命令

> 译自 [docs/TERMINAL.md](../docs/TERMINAL.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

`strata launch`（引导式设置、服务与监视）与 `strata connect`（为你的编程应用做设置）：见 [TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md)。

最短路径请用[终端快速开始](TERMINAL_QUICKSTART.md)。Terminal 用一行安装（见 [TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md#安装一行)）并给你 `strata` 命令；
下面的每条命令都按 `strata ...` 输入。在源码检出里，改为从仓库根运行 `python terminal/strata.py ...`（没有 `python` 的地方用 `python3`）。

Tab 补全。`strata complete --shell bash|zsh|fish` 打印一个补全脚本，它由你运行的 `strata` 的命令、子命令与选项
构建，所以总是匹配你的版本。它不需要额外的包。

```sh
eval "$(strata complete --shell bash)"                                # try it in this bash now
strata complete --shell bash > ~/.local/share/bash-completion/completions/strata
strata complete --shell zsh  > SOME_FOLDER_ON_YOUR_FPATH/_strata      # any folder on zsh's $fpath
strata complete --shell fish > ~/.config/fish/completions/strata.fish
```

PowerShell 还没有脚本；在那里输入 `strata` 会保留它的默认补全。

读一个服务器、看着它并启动一个：

```sh
strata status --url http://127.0.0.1:8095
strata status --url http://127.0.0.1:8095 --json
strata monitor --url http://127.0.0.1:8095 --once
strata serve --profile path/to/strata-model.json --port 8095
```

在不加载引擎的情况下，发现安装里由设置写出的模型运行配置：

```sh
strata models list --installed --output json
strata models inspect MODEL_ID --output json
strata models list --installed --install-dir /absolute/Strata/install --output json
strata models list --served --connection work --output json
strata models import /absolute/path/to/GGUF-directory --plan --output json
```

已安装发现只扫描它知道的安装文件夹里的顶层 `strata-*.json` 文件（Terminal 自己的文件夹、桌面应用的安装
文件夹与更早的安装记得的文件夹；源码检出里是包含 `strata.py` 的文件夹），或只扫描 `--install-dir`/`STRATA_INSTALL_DIR`
选择的、已存在的绝对目录。它用与 `doctor` 相同的只读组件清单检查本地引擎、分词器与被引用的包文件。无效的
配置候选带着一个错误保持可见。`models inspect` 返回组件报告与源配置 SHA-256。`component_status: present` 表示
必需文件存在，而 `execution_compatibility: unverified` 表示模型/后端支持与真实加载未被证明。

`models list --served` 用保存的只读连接，从遥测报告**当前服务器实例**的模型 ID 与加载状态。它不是每个已安装
或可用模型的目录。`models import PATH --plan` 检查一个本地 GGUF 文件或目录的分片名、存在性、常规文件与
GGUF v3 元数据。它检查预期的 `qwen4exp` 架构与 `gpt2` 分词器字段，并把分片名与这个检出的已知受支持设置
选择比较。它解析每个有界的张量目录，拒绝越过一个分片末尾的 payload 范围，并把观察到的路由专家编码与
已知变体允许的编码对照。文件夹里可选的 `mmproj` GGUF 被列为辅助且不被触碰。匹配的名字产生一个
`setup_args_hint`，不是兼容性判决：预览不读张量 payload、不哈希整个文件、不验证来源也不测试引擎加载。
完整的工件、模型包、引擎版本与硬件检查仍留待实际采用时进行。这些清单与预览命令不发生导入、复制、下载、
修复或引擎启动。

你已有的模型文件：`strata scan` 说一个文件夹（或一个文件）里的文件是什么，**按内容、不按名字**（GGUF 头与
确切大小，带 `--verify sha` 时还有 SHA-256，对照发布的文件），每个文件有什么角色（模型、逐层嵌入（PLE）、
草稿层、读图器、Loop）、缺什么及其大小与来源，以及缺失文件的下载会去到的文件夹（默认：你的文件夹）。
它从不移动、改名、写入或修复文件；校验和不匹配只被报告。

```sh
strata scan /path/to/folder-or-file --verify size --output json
strata downloads add /path/to/folder          # download what the scan says is missing, in the background (resumable)
strata downloads list --output json           # progress, speed, time left, "Verifying" percent
strata downloads pause|resume|cancel ID
```

`strata launch --model-path` 与应用就地使用这样的文件；对于用它们自己的名字的文件，scan 的 `use.files`
作为 `--gguf-file ROLE=PATH` 交给设置（Qwen4 GGUF 构建）。一次安装准备的文件（引擎的模型视图、专家表、
草稿层的运行时）进入 Strata 按构建自己的一个文件夹（`models/qwen4-35b-a3b/prepared/<quant>`），不进入
你的文件夹，除非你传 `--prepared-beside-files`。

把一个 monitor 端点与模型的 serving profile 分开保存。一个连接存储服务器根、可选的反向代理前缀与一个
凭据环境变量的**名字**；它从不存储秘密：

```sh
strata connection create work --url https://inference.example --prefix /strata --credential-env STRATA_TELEMETRY_KEY
strata connection list --output json
strata connection show work --output json
strata connection set work prefix=/new-strata --plan --output json
strata connection set work prefix=/new-strata --if-revision CONNECTION_REVISION
strata config show --effective --connection work --output json
strata status --connection work --json
strata monitor --connection work
strata logs --connection work --source runtime --follow --output jsonl
```

`config show` 报告每个生效设置的来源以及被引用的凭据是否存在，不打印它的值也不连接服务器。显式的
`--url` 或 `--connection` 优先于 `STRATA_CONNECTION`，然后是 `STRATA_URL`，然后是本地默认值。
`--credential-env` 覆盖选中的引用。直接 URL 使用保留旧的 `STRATA_API_KEY` 默认值；新的已保存连接默认
用 `STRATA_TELEMETRY_KEY`，这样可以用一个只读密钥。远程根要求 HTTPS，保存的代理前缀只接受简单路径段。
源码 CLI 与便携 monitor 包在 `${XDG_CONFIG_HOME:-~/.config}/strata/connections` 或 `%APPDATA%/Strata/connections`
使用同样的所有者私有连接文件；`STRATA_CONNECTION_DIR` 可以选一个绝对目录。在 POSIX 上，目录与记录
必须仅所有者可读写。Windows ACL 认定仍未解决。

Operator profile 与设置的运行配置分开。从一个已安装配置保存一个、预览编辑，并用它的名字服务：

```sh
strata profile create four-gpu --from-config path/to/strata-model.json
strata profile set four-gpu parallel=8 batch_groups=auto max_queue=32 queue_timeout=15 batch_telemetry=true --plan
strata profile set four-gpu parallel=8 batch_groups=auto max_queue=32 queue_timeout=15 batch_telemetry=true
strata profile show four-gpu --effective --output json
strata serve --profile four-gpu --plan --output json
strata serve --profile four-gpu --output jsonl
strata doctor --profile four-gpu --components --output json
strata doctor --profile four-gpu --live --output json
strata engine calibrate --profile four-gpu --plan --output json
strata serve --profile four-gpu --ready-file /absolute/path/strata-ready.json
```

`strata serve` 是前台形式：Ctrl+C、关闭终端、`kill` 与被杀的父进程都结束服务器及其引擎。
`strata runtime start` 是后台形式：一个在终端关闭后继续服务、直到 `strata runtime stop` 的服务
（`strata runtime cleanup` 结束一个丢失的所有者留下的东西）。每种结束方式及其在每个 OS 上做什么，见 [CLOSING.md](../docs/CLOSING.md)。

对一个已保存的 profile，一个仅所有者的本地主机可以让服务器保持运行并提供可重复的重跑命令：

```sh
strata runtime start --profile four-gpu --plan --output json
strata runtime start --profile four-gpu --shutdown-timeout 30
strata runtime status --profile four-gpu --output json
strata runtime verify --profile four-gpu --wait 300 --output json
strata runtime verify --profile four-gpu --load --wait 300 --output json
strata profile set four-gpu parallel=8 batch_groups=auto --plan
strata profile set four-gpu parallel=8 batch_groups=auto
strata runtime restart --profile four-gpu --plan --output json
strata runtime restart --profile four-gpu --startup-wait 300
strata runtime stop --profile four-gpu
```

要把一个受管模型切换到一个独立的运行配置文件，在已保存的 profile 里选这个文件、预览它拥有的重启，
然后在重启时传它的候选摘要：

```sh
strata profile use-config four-gpu --from-config /absolute/path/next-model.json --plan --output json
strata profile use-config four-gpu --from-config /absolute/path/next-model.json --if-revision PROFILE_REVISION --output json
strata runtime restart --profile four-gpu --allow-source-switch --plan --output json
strata runtime restart --profile four-gpu --allow-source-switch --if-profile-revision NEW_PROFILE_REVISION --if-source-sha256 CANDIDATE_SOURCE_SHA256
```

如果一个 operator 在其受管服务器运行时编辑了**同一个运行配置文件**，用单独的就绪预览并钉住编辑后的
字节再重启：

```sh
strata runtime restart --profile four-gpu --allow-source-migration --plan --output json
strata runtime restart --profile four-gpu --allow-source-migration --if-profile-revision PROFILE_REVISION --if-source-sha256 CANDIDATE_SOURCE_SHA256
```

本地主机拥有它的服务器子进程。在 macOS 与 Linux 上它用一个私有的 Unix 控制套接字与令牌文件；在 Windows 上
它用一个仅回环的 TCP 监听器（127.0.0.1，绝不是网络地址），只回答携带所有者 256-bit 令牌的请求，令牌保存在
一个仅所有者的文件夹里（这比别的用户打不开的套接字是更弱的保证，保护它的是令牌）；CLI 从不给从就绪文件读到的
PID 发信号。重启排空当前实例、应用已保存的 profile 修订、等待新的就绪文件，并在激活失败时再次启动之前的参数。
把已保存的 profile 切换到一个不同的、常规源文件是显式的，需要预览的源摘要。旧源文件必须仍包含它的启动字节
以供普通回滚。就地编辑需要 `--allow-source-migration`；排空之前主机把运行中的配置字节复制到一个 mode-0600
文件，放在它的私有运行时目录里。如果旧文件被编辑过且已保存的 profile 现在指向一个新文件，用两个源 flag
预览并运行。失败的激活从快照重启，留下 operator 编辑的文件不动。回滚状态报告快照路径；operator 修好候选
文件之后，用 `--allow-source-switch` 把它作为一个不同的源重试。成功的激活移除不再需要的快照。到旧文件的
硬链接或预览之后的源更改在排空之前被拒绝；激活期间的源更改使认证失败并尝试回滚。主机把私有日志与状态
存放在 `${XDG_STATE_HOME:-~/.local/state}/strata/runtime` 或 `STRATA_RUNTIME_DIR`（必须是绝对的、仅所有者的
目录）。`runtime start` 与 `runtime restart` 对照已认证的本地遥测验证就绪文件实例 ID、比较服务器实际读到的
配置字节与启动参数的私有 MAC，并在报告生成就绪之前跑一次单 token 生成。启动不匹配在生成之前失败。MAC
限定于所有者管理的进程；它不是发布者签名或模型文件哈希。一个故意惰性的模型保持 `unloaded` 且
`generation_ready=false`；`runtime verify --load` 选择加载并生成。`runtime status` 报告最后一次成功的启动
或显式验证，不是持续的引擎存活性；用 `runtime verify` 复查。探测验证绑定的端点与模型 ID、要求至少一个
补全 token、只在内存里使用配置的 API key，并且不把生成的文本或凭据放进操作日志。如果启用了可选的 API
monitor，它可能像其他推理调用一样捕获这个固定的探测请求。这个单 token 冒烟检查不确立持续吞吐量、
回答质量或四卡稳定性。在 macOS 与 Linux 上，一个继承的管道使服务器在所有者主机死亡时停止它专属的进程组，
包括硬杀之后。`runtime status` 然后报告 `stale`；新的 `runtime start` 等待记录中的子进程退出、验证主机的
文件租约已消失且子进程已退出，并回收私有状态与任何孤儿回滚快照，而不给已保存的 PID 发信号。如果子进程
仍存在、它的所有权记录缺失、或套接字有活跃监听器，恢复拒绝并要求检查。桌面应用在全部三个系统上经这个
主机启动它的模型。多 GPU 负载还没有在这条路径上认定过。

所有者可编辑的操作配方把类型化动作与 profile 存在一起。初始化三个例子、预览确切动作及其效果，然后显式运行它：

```sh
strata ops init --profile four-gpu
strata ops list --profile four-gpu
strata ops set restart --profile four-gpu startup_wait_s=45 --plan
strata ops set restart --profile four-gpu startup_wait_s=45
strata ops edit restart --profile four-gpu
strata ops plan restart --profile four-gpu --output json
strata ops run restart --profile four-gpu --if-revision RECIPE_REVISION --if-profile-revision PROFILE_REVISION
strata ops run check --profile four-gpu --output json
strata ops set check --profile four-gpu live=true --plan
strata ops set check --profile four-gpu live=true
strata ops plan check --profile four-gpu --output json
strata ops run check --profile four-gpu --output json
strata ops set calibrate --profile four-gpu report_dir=/private/path/reports
strata ops plan calibrate --profile four-gpu --output json
strata ops run calibrate --profile four-gpu --exclusive --output json
strata ops runs --profile four-gpu --limit 20 --output json
strata ops result OPERATION_ID --profile four-gpu --output json
strata ops history restart --profile four-gpu
strata ops rollback restart --profile four-gpu --to REVISION
```

`ops create NAME --profile four-gpu --kind runtime.restart|engine.calibrate.measure|components.verify` 添加另一个
类型化配方。`ops edit` 在 `VISUAL` 或 `EDITOR` 里打开一个临时 JSON 副本；无效的草稿被保留以供修复。
配方修订与历史一起原子保存。`--if-revision` 与 `--if-profile-revision` 防止一个编辑过的配方或 profile
在预览之后运行；运行时主机在排空前再次检查 profile 修订。`ops plan` 是只读的，区分预览效果与随后运行的
效果。调优配方运行现有的 decode 速度扫描、在它保存的绝对 `report_dir` 下创建一个新的报告文件名，并且
每次都要求一个新的 `--exclusive` 断言。用上面单独的 `engine calibrate --review-result` 与 `--apply-result`
命令审阅并应用那个报告；配方运行从不自动应用调优。组件配方读已安装的文件；它可选的类型化 `live=true`
设置在预览与运行期间都会查询主机的 GPU 清单。配方包含已知的种类与类型化的值，绝不是任意 shell 命令文本。

每个被接受的 `ops run` 创建一个本地操作记录，带配方/profile 修订、类型化意图、开始/结束事件与一个紧凑的
结果。`ops runs` 与 `ops result` 读这些记录；它们从不执行任何东西。存储通过修剪最旧的已完成记录，每个
profile 至多保留 500 条记录，并且如果仅未完成的记录就填满上限，它拒绝新工作。调用方崩溃后的一条未完成
记录被标记为 `completion_unverified`；它不证明操作仍在运行或已安全停止。日志不存储凭据、提示词、完整的
调优报告或原始服务器跟踪。它的文件在 POSIX 上使用 mode 0600、目录 mode 0700；Windows ACL 行为仍需要
发布认定。已保存 profile 的直接 `runtime start|restart|stop` 与 `engine calibrate --measure|--apply-result|--rollback-result`
命令现在把 version 2 记录写入同一个运行列表；只读的计划、审阅与状态不写。显式的运行配置路径保留它旧的、
无日志的调优行为。这个本地日志还不是共享的 Desktop 操作服务。

要调优一个已安装的引擎，停止使用它设备的所有实例，然后在应用之前测量并审阅一个单独的报告：

```sh
strata engine calibrate --profile four-gpu --measure --exclusive --out calibration.json
strata engine calibrate --profile four-gpu --review-result calibration.json --output json
strata engine calibrate --profile four-gpu --apply-result calibration.json --exclusive
strata engine calibrate --profile four-gpu --review-rollback calibration.json --output json
strata engine calibrate --profile four-gpu --rollback-result calibration.json --exclusive
```

要在选择好目标模型与批处理 profile 之后测量**运行中**的服务器，运行一个显式的 serving 负载并保留它的本地
证据：

```sh
strata bench run --profile four-gpu                  # the standard benchmark (docs/BENCHMARK_PROTOCOL.md)
strata bench run --profile four-gpu --suite serving-smoke --concurrency 8 --out ./bench-smoke-01
strata bench report ./bench-smoke-01 --output json
strata bench run --url http://127.0.0.1:8095 --suite parallel-mixed-v1 --concurrency 8 --repeat 3 --out ./bench-mixed-01
strata bench run --profile four-gpu --suite parallel-overload-v1 --concurrency 48 --out ./bench-overload-01
strata bench run --profile four-gpu --suite parallel-cancel-v1 --concurrency 8 --out ./bench-cancel-01
strata bench run --profile four-gpu --suite parallel-prefill-cancel-v1 --concurrency 8 --out ./bench-prefill-cancel-01
strata runtime start --profile four-gpu
strata bench run --profile four-gpu --require-managed-match --suite parallel-mixed-v1 --concurrency 8 --repeat 3 --condition baseline --out ./bench-baseline
# Attach the read-only monitor in a separate terminal, then repeat the same workload.
# strata monitor --url http://127.0.0.1:8095 --interval 2
strata bench run --profile four-gpu --require-managed-match --suite parallel-mixed-v1 --concurrency 8 --repeat 3 --condition monitor-default --out ./bench-monitored
strata bench compare ./bench-baseline ./bench-monitored --output json
```

不带 `--suite` 的 `bench run` 运行标准基准（[BENCHMARK_PROTOCOL.md](../docs/BENCHMARK_PROTOCOL.md)、`--suite standard-v1`）：
冻结的请求、思考开启、模型卡的采样、十二项健全性检查，以及一个别人可以比较的结果。它对运行中的服务器
（`--url`，或一个已经在服务的 `--profile`）起作用，或启动 profile 的引擎并在之后停止它（`--no-start` 禁止后者）。
它拒绝属于 serving 套件的 `--concurrency`、`--repeat`、`--request-timeout`、`--condition` 与 `--require-managed-match`，
`--out` 对它可选。下面的 serving 套件是为你的调优与比较用的，它们的输出不是标准提交，且需要 `--out`。
一个 serving 套件要求一个已加载的实例与带版本的遥测。它发送一个热身请求、一个两请求串行阶段与一个
短/长混合流式阶段；`parallel-mixed-v1` 每试用把混合阶段重复两次。`parallel-overload-v1` 则发送一个热身、
一个同步的短/长突发与一个恢复请求。它要求已配置的 `max_queue` 与 `queue_timeout`，且 `--concurrency` 必须超过
报告的准入限制；这个显式套件最多用 64 个 worker，其他最多 16 个。48 个 worker 的例子只适合报告的准入
限制低于 48 的服务器。预期的 `admission_full` 与 `queue_wait_timeout` 响应与意外错误分开计数；只有当
一些调用运行、一些被拒绝或超时、且恢复工作时套件才通过。`parallel-cancel-v1` 在一个活跃流有首批内容之后
关闭它，然后填满有效槽位并关闭一个排队的流，接着一个恢复请求。它要求至少一个队列位置、至少两秒的队列
超时、断连遥测，且 `--concurrency` 至少等于有效槽位数。它检查目标曾可见、服务器观察到了客户断连、同伴
完成、且准入与槽位已安定。`parallel-prefill-cancel-v1` 在引擎于一个批处理槽位里报告部分提示词读取时、
带一个正在 decode 的同伴，单独关闭一个目标；它要求至少两个有效槽位、并发至少 2 与断连遥测。两个取消
套件都验证同伴完成、资源安定与恢复。在没有无关客户流量的情况下运行它们，因为断连计数器是全服务器的。
`--concurrency` 是客户 worker 数，不是引擎的有效槽位数。通过 `STRATA_API_KEY` 提供推理密钥；如果监控有
单独的密钥，加 `--telemetry-credential-env STRATA_TELEMETRY_KEY`。新的输出目录包含 `results.json`，带请求延迟、
首 token 时间、API 提供时的输出 token 数，以及采样的活跃/排队/占用槽位、组与按卡的读数。提示词、回答文本
与凭据被排除。报告在后端信号不可用时记录 null，并标注客户观察计时的局限。
`bench run --profile NAME --require-managed-match` 是对由 POSIX 所有者主机启动的服务器的选择性门槛。它在创建
基准输出之前拒绝一个改过的 profile、改过的源配置、未验证的所有者启动、错误的遥测实例或端点。它在负载之后
再次检查，并在匹配丢失时保留一份失败的报告。报告把结果标注为 `managed_launch_checked`；默认、前台与远程
运行标注为 `unverified`。这是对所有者启动认证的开始/结束检查，不是对运行中文件的持续验证。这些源码运行
套件不验证模型工件哈希或驱动版本，也不在目标主机上确立四 GPU 吞吐量。

`bench run --condition NAME` 记录一个简短的 operator 标签，如 `baseline`、`monitor-default` 或
`monitor-fast`；它不验证 monitor 曾被附加。`bench compare BASELINE CANDIDATE` 读两份保存的报告，不联系服务器
也不写文件。它拒绝失败的运行、不同的套件/模型、改过的请求指纹或并发、改过的源配置摘要与冲突的已报告
设备/设置身份。它配对阶段并报告客户观察的 p95 TTFT、p95 延迟与输出吞吐量，加上准入/队列差值。缺失的值
保持不可用。即使两次运行都有 `managed_launch_checked`，比较也是**临时的**：所有者匹配只在开始与结束检查，
且确切的驱动/引擎/模型哈希、monitor 附加、主机 CPU/RSS 与遥测流量没有被认证。对于四卡开销门槛，至少保留
三个重复的测量阶段、保存 `doctor --live` 卡/驱动证据、单独记录 PCIe 与层拓扑、单独测量主机与 monitor 的
CPU/RSS 与 HTTP 调用/字节数，并对照试验的变动调查变化。仅一对报告不构成发布认定。

`profile edit NAME` 在 `VISUAL` 或 `EDITOR` 里打开一个临时 JSON 副本并在保存前验证它。`profile history NAME`
列出修订；`profile rollback NAME --to REVISION` 恢复一个。`profile set NAME KEY=VALUE` 支持 `host`、`port`、
`parallel`、`batch_groups`、`max_queue`、`queue_timeout`、`offline` 与 `batch_telemetry`。存储在 Windows 上是
`%APPDATA%/Strata/profiles`，在 Unix 上是 `${XDG_CONFIG_HOME:-~/.config}/strata/profiles`；`STRATA_PROFILE_DIR`
为受管安装覆盖它。修订与先前的副本原子保存。编辑一个已保存的 profile 不改变设置生成的运行配置，也不重启
活跃的服务器。显式 CLI flag 优先于已保存的覆盖，后者优先于运行配置值。`profile show --effective` 与
`serve --plan` 显示那个来源以及解析后的引擎参数，已知的凭据参数被脱敏。

`doctor` 与 `components verify` 在不启动引擎的情况下检查本地引擎、分词器、包、模型分片与可选的视觉路径。
缺失的必需文件返回退出码 5。它们可选的 `--live` flag 查询一次 `nvidia-smi`（五秒超时），并把选中的 NVIDIA
设备索引与可见卡清单比较。JSON 报告列出每张卡的名称、UUID、内存与驱动版本。live 检查需要 `--profile`。
缺失选中的卡、对显式选中的 NVIDIA profile 探测不可用、或没有合格 live 探测的 HIP/其他后端返回退出码 5。
没有选中设备时，成功的卡清单被标注为 `selection_unverified`；当后端也未知时探测不可用是一个警告。默认命令
不运行外部工具。这个只读清单不启动引擎，也不确立 CUDA/HIP 兼容性、PCIe 拓扑、四卡吞吐量或模型文件完整性。
工件完整性仍需要可信的签名 manifest。`doctor` 不做修复或下载。

`engine calibrate --plan` 是一个只读预检，指名源配置摘要、选中的模型/设备、测量的设置、预期时长与组件
结果。`--measure` 运行现有的 **decode 速度**扫描并写一份报告，带原始试验、选中的设置、源/引擎/工具摘要
与一个本地硬件密钥；它不改变运行配置。`--review-result` 显示候选，并拒绝改过的 profile、配置、引擎、
必需模型文件元数据、硬件密钥或报告内容。`--apply-result` 先启动一个简短的候选冒烟生成、把之前的运行配置
与设置连同一条仅所有者的应用记录一起保存，然后写入调优后的参数与设置记住的调优。失败的冒烟测试或设置写入
留下或恢复之前的配置。`--review-rollback` 检查已应用的配置与设置仍匹配那条记录；`--rollback-result` 对
之前的配置做冒烟测试，并且只有当它们自应用以来未变时才恢复两个存储。在这条记录存在之前做的应用需要从其
备份手工恢复。每个启动引擎的动作要求 `--exclusive`；这仍是所有者关于使用那些设备的其他进程已停止的断言。
在 POSIX 上，受管运行时主机与前台 `strata serve` 持有一个共享的本地活动租约，而调优的测量、应用与回滚
在完整引擎动作期间取它的独占租约。调优也拒绝过期或不确定的受管所有者记录。这会阻止经这些路径启动的
Strata 实例，即使在不同的端口上。配置的端口也被检查，包括回滚。直接的旧式服务器启动、无关的 GPU 进程与
Windows 控制不被这个租约覆盖，仍需要 operator 验证。报告完整性是一个校验和与本地身份绑定，不是发布者
签名；完整的模型文件哈希验证仍未就绪。这个套件不测量多请求吞吐量、TTFT 或四 GPU 尾延迟。

基本 CLI 与状态命令使用 Python 的标准库。交互式 monitor 是一个可选组件：

```sh
python -m pip install -r terminal/requirements-monitor.txt
strata monitor --url http://127.0.0.1:8095
```

使用运行 Strata 的同一个 Python 环境。Strata 的运行时依赖单独列在 `terminal/requirements.txt` 里；
`serve` 或 `status` 不需要 monitor 依赖。`strata doctor --output json` 把可选的 monitor 报告为缺失、
存在于钉住的 Textual 版本，或在其版本不同或包元数据缺失时为未验证。这是一个包版本检查，不是终端渲染
测试；未验证的 monitor 从不阻止服务。

在副本模式里，Overview 把每张配置的卡标注为 R0、R1 等，并在各子进程之间保持流水线组不同。带选择性开启的
批处理遥测，`p/a` 为每个副本显示每个窗口的已处理/活跃行；80 列视图显示已处理行，而 Serving 与 Engine
显示两个值与样本年龄。每个副本有自己的样本窗口，所以 monitor 不报告全服务器的批处理平均值。Engine 与
Hardware 视图在其启动日志与启动可见性映射到该副本配置的卡时，显示子进程报告的层范围；它们不把那个计划
呈现为实时利用率。缺失的子进程样本显示 `--`。这些值是引擎工作计数器，不是 GPU 利用率。

在 128 列 × 36 行或更大时，Overview 切换到一个受 [llm-visuals](https://github.com/DingoOz/llm-visuals)
启发的可视化 serving 仪表板。它有一个聚合输出速率标题与历史、引擎报告的提示词/prefill 与回答速率、
四个选中的 GPU 仪表带利用率历史与 VRAM、一个按槽位的上下文容量仪表、批处理行、一个组/槽位状态图、
活跃槽位上下文与 token 速率，以及一张多个排队/读取/decoding 请求的表。Serving、Requests、Engine、
Hardware 与 Logs 页在那个尺寸使用同样的可视化面板。Serving 显示准入压力、并发请求、槽位上下文与 GPU
仪表；Requests 保持实时、已完成与选中请求数据可见；Engine 把批处理行与主机阶段跨度与 GPU 传感器分开；
Hardware 显示每张卡及其有界历史；Logs 显示脱敏的最近活动环与连续性。Tab 仍改变 Serving 的选择窗格、
Up/Down 仍选择行、Enter 打开详情、`/` 过滤身份与状态。在更小的尺寸下，现有的紧凑页仍在使用。
`1ST ENGINE` 是从进入引擎队列到第一个生成 token 的时间，不是网络观察的 TTFT。一个请求的 `SLOT t/s`
只在完整槽位图把同一个假名请求 ID 关联到那个槽位时出现。上下文条是最大的**活跃**槽位报告的持有 token
数除以模型上下文容量；它不是跨请求的总和。空的或过期的测量保持 `--`。没有绘制专家路由或 MTP 热图，
因为 schema v1 不报告那些测量。这些页面除了可选的 Textual monitor 包之外不添加依赖，也不从 llm-visuals
复制代码。

要为另一台机器上的只读客户端，从这个检出一个小型便携包：

```sh
python tools/packaging/monitor_bundle.py build dist/strata-monitor.pyz
python tools/packaging/monitor_bundle.py verify dist/strata-monitor.pyz
python dist/strata-monitor.pyz status --url https://HOST --json
python dist/strata-monitor.pyz monitor --url https://HOST --once --json
python dist/strata-monitor.pyz logs --url https://HOST --output json
```

`.pyz` 只包含有界的遥测客户端、连接存储、Overview 与五个详情页的渲染器、可选的 TUI 模块、`strata`
使用的同一个 status/monitor/logs 命令实现，以及 Strata 的 MIT 许可声明。它没有服务器、引擎、模型、
设置代码或捆绑的框架。一次性状态、请求活动与保存的连接只用 Python 的标准库就能工作；交互模式需要在那个
Python 环境里显式 `python -m pip install textual==8.2.8`。相邻的 version-6 `.manifest.json` 记录一个 SHA-256
校验和、确切的包成员、Python 3.10 最低要求与遥测 schema 1 兼容性。验证器仍接受更早的 version-1 到
version-5 源码包，这样本地更新可以保留并回滚到其中一个。manifest 没有发布者签名，所以它是一个源码运行
工件，不是签名的发布组件。远程 URL 仍要求 HTTPS 或本地 SSH 隧道；凭据经 `--credential-env` 或一个保存的
引用来自环境变量。

在向 operator 分发一个候选之前，在每个目标 Python 与 OS 上运行它的标准库冒烟：

```sh
python terminal/tools/portable_monitor_smoke.py --bundle /absolute/path/to/strata-monitor.pyz --report /absolute/path/to/new-smoke-report.json
```

它使用隔离的 `-I -S` 子进程、一个回环遥测 fixture 与一个临时所有者目录，验证一次性状态、摘要钉住的本地
安装与卸载、只读 GET 请求，以及来自深度嵌套 JSON 的一个结构化错误。装了 Textual 时加 `--interactive`
单独检查打包的屏幕。当前的 r31 包在 macOS 上以 Python 3.10 与 3.11 通过了两种标准库冒烟，并在 3.11 上
通过了可选的无头交互冒烟；真实引擎、GPU 传感器、远程 TLS、物理终端、Windows 与 Linux 仍未解决。

对源码 CLI，运行 `python terminal/tools/minimal_cli_smoke.py --report /absolute/path/to/new-report.json`。
它的 `-S` 子进程检查帮助、一次性状态与 monitor、缺配置的 serve 与缺 harness 的错误在没有 Rich 或 Textual
时能工作。它只用一个回环遥测 fixture，不确立一个已安装的推理服务器或引擎在没有它自己必需依赖的情况下能运行。

要在没有可选终端框架的情况下检查源码服务，创建一个全新的虚拟环境、只安装 `terminal/requirements.txt`，
然后用那个环境的 Python 运行 `python terminal/tools/minimal_server_smoke.py --report /absolute/path/to/new-report.json`。
它对 fake 引擎运行前台与 POSIX 受管服务的检查。它不安装模型权重也不证明硬件或发布包行为。

要把那个客户端放进一个单独的本地目录而不改变服务器，先创建它的父目录，然后预览并运行离线副本：

```sh
python tools/packaging/monitor_bundle.py install dist/strata-monitor.pyz --target /absolute/path/to/new-monitor --plan
python tools/packaging/monitor_bundle.py install dist/strata-monitor.pyz --target /absolute/path/to/new-monitor --if-candidate-sha256 CANDIDATE_SHA256
python /absolute/path/to/new-monitor/strata-monitor.pyz status --url https://HOST --json
python tools/packaging/monitor_bundle.py update dist/next-monitor.pyz --target /absolute/path/to/new-monitor --plan
python tools/packaging/monitor_bundle.py update dist/next-monitor.pyz --target /absolute/path/to/new-monitor --if-current-sha256 CURRENT_SHA256 --if-candidate-sha256 CANDIDATE_SHA256
python tools/packaging/monitor_bundle.py rollback --target /absolute/path/to/new-monitor --plan
python tools/packaging/monitor_bundle.py rollback --target /absolute/path/to/new-monitor --if-active-sha256 ACTIVE_SHA256 --if-rollback-sha256 PREVIOUS_SHA256
python tools/packaging/monitor_bundle.py commit --target /absolute/path/to/new-monitor --plan
python tools/packaging/monitor_bundle.py commit --target /absolute/path/to/new-monitor --if-active-sha256 ACTIVE_SHA256 --if-previous-sha256 PREVIOUS_SHA256
python tools/packaging/monitor_bundle.py uninstall --target /absolute/path/to/new-monitor --plan
python tools/packaging/monitor_bundle.py uninstall --target /absolute/path/to/new-monitor --if-active-sha256 ACTIVE_SHA256
```

安装验证包与 manifest、要求它的预览返回的候选 SHA-256、只把那两个文件复制进一个新目录并验证副本。
改过或缺失的候选摘要在创建目标之前被拒绝。验证把 zipapp 限制在 1 MiB、manifest 在 64 KiB、每个成员在
256 KiB。目标父目录必须已存在，且在 POSIX 上属于调用者、没有组/世界写权限。更新要求它的预览给出的当前
与候选哈希、提升一个已验证的副本并把旧目录保留为 `.previous`。回滚要求它的预览哈希并交换两个已验证的
目录，所以被替换的副本仍可用。提交在它自己的哈希钉住预览之后移除已验证的 `.previous` 副本；在下一次更新
或卸载之前执行它。卸载检查活跃文件、要求它的预览给出的活跃 SHA-256，并拒绝任何有额外内容的目录。这些
操作是本地的，不安装 Textual、不改 `PATH`、不碰服务器也不下载任何东西。它们不确立发布者真实性，也不认定
Windows/Linux 发布安装器。

`serve` 在前台运行现有的 API 与引擎。profile 必须已准备好。启动不调用设置、不下载模型文件也不打开浏览器。
`--parallel N`、`--batch-groups auto|N`、`--max-queue N` 与 `--queue-timeout SECONDS` 作用于这次运行，
不重写 profile。`max_queue`（0–4096）与 `queue_timeout`（0.1–600 秒）也可以在 JSON profile 里设置。引擎
可能减少请求的槽位数；在遥测里比较 `slots_requested` 与 `slots_effective`。非回环绑定要求一个已配置的 API
密钥。没有自动隧道或远程管理。这个源码运行入口点选择停止时 30 秒的优雅排空（`--shutdown-timeout 0..300`）；
一个截止时间取消那台服务器拥有的请求并返回退出码 8。旧的直接服务器入口点在没有给出该 flag 时保留它之前的
关闭行为。

`serve --output jsonl` 每个 stdout 行写一个带 schema 版本的生命周期事件：`starting`、`ready`、`stopping`、
`draining` 与 `stopped`，或启动未达就绪时的 `failed`。就绪事件报告实际绑定的地址/端口、实例 ID、进程 ID
与模型状态，不带密钥或提示词内容。在这个模式里，人类的服务器诊断走 stderr。带已完成排空的 `SIGTERM`
退出 0；Ctrl-C 退出 130；排空截止时间退出 8。`serve --plan --output json` 仍是单个只读预览；
`--plan --output jsonl` 被拒绝。直接的 `python terminal/serve/server.py` 入口点保留它旧的人类输出。

`--json` 是一次性命令上 `--output json` 的捷径，包括 profile、doctor、components、models、calibration、
runtime、ops、bench、已保存连接与生效配置命令。`serve --json` 要求 `--plan`；前台服务用 `--output jsonl`。
`monitor --json` 要求 `--once`，`logs --json` 是一次性的；跟随模式用 `--output jsonl`。独立 monitor 包
对它的已保存连接与生效配置命令接受同样的捷径。

`--quiet` 抑制一次性命令上成功的人类信息输出与人类前台服务器横幅，而失败仍在 stderr 报告。JSON 与
JSONL 记录从不被抑制。对 `logs`，quiet 隐藏标题与重连进度，但保留请求的脱敏活动行、序列间隙与实例变化。
交互式 Monitor 保持可见；`--quiet` 只影响它的一次性形式。

每条 JSONL 记录都有 `schema_version: 1`、`event` 与 `at`（挂钟秒）。`starting` 标识选中的 profile/模型与
PID；`ready` 添加实例 ID、绑定的主机/端口、API URL 与模型/API 状态。`stopping` 指名 `sigint` 或 `sigterm`；
`draining` 报告待处理请求数与截止时间；`stopped` 报告排空是否完成、取消了多少拥有的请求，以及退出码。
预检失败可能是一条唯一的 `failed` 记录。`starting` 之后的启动失败包含 `phase` 与 `exit_code`，诊断在
stderr。使用者应在把过期的就绪记录当作运行中实例之前，把 `ready.instance_id` 与实时遥测一起使用。

`serve --ready-file ABSOLUTE_PATH` 在 API 绑定之后创建一个 JSON 记录。它包含实际的端口、进程与实例 ID，
以及不同的 API/模型状态；惰性服务器报告 `model_state: unloaded`。文件不包含凭据，并在一次被处理的停止时
被移除。它在 POSIX 上使用 mode 0600；在 Windows 上选一个私有父目录，因为它的 ACL 是继承的。硬杀可能留下
过期文件：主机必须在信任它之前把记录的实例 ID 与实时 `/v1/telemetry` 比较，并在复用其路径之前移除一个
已验证的过期文件。`serve --plan` 验证请求的路径而不写它。这个选项是选择性的，这样现有的启动器保留它们的
旧行为。

设置 `--max-queue` 时，至多**有效槽位 + 最大队列**个 HTTP 推理调用同时被预留。这个上限适用于 OpenAI chat
completions、Anthropic messages 与 OpenAI Responses，包括流式调用；超出的调用在任何 SSE 头之前得到 HTTP 429、
代码 `admission_full` 与 `Retry-After: 1`。这个预留包括模型加载、提示词准备与任何服务器端 MCP 轮次，所以它是一个
保守的压力上限，不是引擎队列请求的确切计数。`--queue-timeout` 要求该上限，并限制提示词准备之后等待第一个
引擎轮次的时间。超时的非流式调用得到 HTTP 429、代码 `queue_wait_timeout` 与 `Retry-After: 1`；流式调用得到
一个特定格式的错误事件，因为它的 SSE 头已经发出。截止时间在引擎接受第一个提示词时停止，不中断生成。
遥测报告配置的截止时间、总超时数与最老的等待请求。省略这些选项保留上游的准入与等待行为。

`serve --offline` 拒绝带 MCP 服务器或 `before_load` 命令的 profile，并拒绝请求里的远程图片 URL。它不禁用
本地 API 访问；绑定地址仍控制哪些客户端可以连接。

`status --json` 与 `monitor --once --json` 返回一个带版本的 JSON 对象。远程 monitor URL 要求已验证的
HTTPS；本地 SSH 隧道可以用 `http://127.0.0.1`。对于一个只读 monitor 密钥，在服务器上设 `STRATA_TELEMETRY_KEY`
并经 `--credential-env STRATA_TELEMETRY_KEY`（或另一个客户端环境变量）把同一个秘密传给客户端。使用一个不同的
推理 API 密钥：服务器拒绝重复的密钥。遥测密钥只授权 `/v1/telemetry`；它不能调用推理或管理端点。现有的
`STRATA_API_KEY` 也能用，并有它更宽的旧权限。密钥从不放进 URL 或命令参数。客户端拒绝重定向与超过 2 MiB 的
响应。过度嵌套的 JSON 被报告为畸形的遥测响应，带同样的单记录错误契约，而不是一个 Python traceback。

交互式 monitor 有七个视图：Overview、Serving、Requests、Engine、Hardware、Logs 与 Connect（地址、密钥与
为你的编程应用做的设置；见 [TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md#启动之后监控器)）。用键 `1`–`7` 或
Left/Right 切换视图，宽与紧凑宽度下在 Serving 里用 Tab 循环 Devices / Requests / Groups，`/` 过滤请求，
Up/Down 与 Page Up/Down 移动选中的行，Home/End 跳到第一/最后一行，Enter 显示或隐藏只读的请求、设备或槽位
详情，Space 冻结显示，`r` 刷新，`t` 循环主题，`?` 或 F1 帮助，`q` 分离。过滤输入限制在 80 个字符，并在文本
到达时清除终端控制符与双向格式符；过滤器有焦点时 `q` 仍是普通文本。最近的详情包含有界的 token 与计时摘要，
绝不包含提示词主体。选中的请求、设备或槽位在轮询之间保持附着于它报告的 ID，包括当请求从实时移到最近历史时；
如果那个 ID 消失，详情关闭且 TUI 说“No longer retained”。一次实例重启清除选择，即使一个新请求复用了相同的 ID。
60 与 40 列布局保持选中的请求可见。它从不启动或停止服务器。`NO_COLOR` 或 `--color never` 使用终端默认值。
`--glyphs ascii` 避免特殊字形。选中的终端字体由终端控制，不由 Strata 控制。

远程的模型、设备与请求标签在显示之前被清除终端控制符与双向格式符。标准库渲染器按终端显示单元裁剪，并按
同样的度量填充固定列；本地用例覆盖组合记号、CJK 名称、地区指示器旗帜与连接 emoji，在 110、80、60 与 40 列。
终端实现在歧义宽度字符上可能不同，所以渲染器对它们使用终端的窄默认。

交互式 Monitor 立即以 `CONNECTING` 打开并在后台获取。它把一次失败的轮询标注为 `STALE` 同时保留最后的快照，
反复传输失败后标注 `DISCONNECTED`；快照年龄保持可见，回答、提示词与聚合输出速率在到达新样本之前显示 `--`。
授权与遥测 schema 失败显示 `AUTH REQUIRED` 或 `INCOMPATIBLE` 并停止自动重试；修正连接或服务器后按 `r`。
其他失败以有界的指数退避与抖动重试。如果一个较旧的服务器没有 `/v1/telemetry` 或 `/metrics` 但仍回答
`/v1/status`，客户端显示 `NO TELEMETRY` 与可用的模型/状态字段，不发明实时工作或速率。`status` 与
`monitor --once` 仍获取一次，并在连状态都不可用时返回一个错误码。

Logs 显示来自带版本遥测快照的最近**脱敏请求转换**：排队、准入、提示词读取、第一个引擎 token 与最终结果。
每行有一个实例范围的序列号、时间与假名请求 ID；它不包含提示词、回答、工具内容或凭据。服务器在内存里至多
保留 128 个转换，并在一个快照里只发送最新的 32 个，所以更早的事件可能在一次突发期间或 monitor 分离时消失。
这是一个采样的活动视图，不是持久的审计日志或原始运行时日志。较旧的服务器显示“Request activity unavailable”；
空的受支持源说没有转换被保留。同样的只读遥测密钥保护这个源，`/` 过滤它的可见行。`strata logs --source runtime`
读同一个有界活动：一次性用 `--output human|json`（`--json` 是别名），`--follow` 默认每两秒轮询一次，用
`--output human|jsonl`。当转换从连续的有界快照中缺失时，跟随打印显式的序列间隙，并在 serving 实例变化时
重置它的游标。它在三次连续连接失败之后停止；Ctrl+C 以退出码 0 分离。`--source harness` 报告缺失的共享本地
harness 组件。一个单独的、已授权的原始运行时日志与推送事件流仍是未来工作。

[宽四卡 Serving 预览](../docs/terminal-previews/serving-110-color.png)、[80 列并行请求预览](../docs/terminal-previews/serving-80-light.png)、
[80 列最近请求详情预览](../docs/terminal-previews/requests-80-detail.png)、[80 列槽位详情预览](../docs/terminal-previews/serving-80-slot-detail.png)
与[宽四阶段映射预览](../docs/terminal-previews/serving-110-stages.png)、[宽采样批处理预览](../docs/terminal-previews/serving-110-batch-sample.png)
是**布局 fixture**，带示意值。它们不是硬件运行或基准结果。

## 阅读 Serving 视图

[schema v1 遥测字段矩阵](../docs/TERMINAL_TELEMETRY_FIELDS.md)给出每个显示值的来源、单位、范围、敏感性与
缺失数据规则。连接另一个 UI 或消费 `status --json` 时使用它。

[认定矩阵](../docs/TERMINAL_QUALIFICATION.md)是 0.2.0 Terminal 之前源码运行检查的历史记录（2026 年 10 月 11 日）。

对一个可重复的客户端稳定性检查，用一个新的绝对报告路径运行 `terminal/tools/monitor_soak.py`。
`--exercise-ui` 在一个合成服务器轮换一个无关的主机 GPU 行、间歇性地省略或复制一个选中的卡传感器时，
把实时 Textual monitor 调整为 110 x 30、80 x 24、60 x 16 与 40 x 12。它检查选中卡的历史界限，连同重连、
重启与只读分离。长 soak 用 `--seconds 1800 --interval 0.5 --exercise-ui`。它的 JSON 是合成客户端证据；
它不测量引擎、模型或 GPU 性能。

对一个便携客户端安装检查，运行 `python3 terminal/tools/portable_monitor_smoke.py --bundle /absolute/path/to/strata-monitor.pyz
--report /absolute/path/to/new-report.json`。它验证包与摘要钉住的本地安装/移除，然后只用隔离的 `-I -S`
Python 读回环 fake 遥测。当那个 Python 环境装了 Textual 与 Rich 时加 `--interactive`，在无头 110 x 30
终端里加载打包的单屏 Overview、检查全部六个面板并分离。交互检查使用启用了 site packages（供 Textual）的
隔离 `-I` Python。两种模式都要求一个新的绝对报告路径。在每个发布 OS 上运行它们；通过的 fake 服务器检查
不认定真实硬件或物理终端。

在装了 Textual 的 POSIX 上，运行 `python3 terminal/tools/portable_monitor_pty_smoke.py --bundle /absolute/path/to/strata-monitor.pyz
--report /absolute/path/to/new-pty-report.json` 检查实时终端清理。它打开一个 110 x 30 伪终端、等待打包的
仪表板与遥测、用 `q` 与用 Ctrl-C 各分离一次，并比较每个会话之前、期间与之后的终端设置。它还检查 fake
服务器保持可读。Mac 结果在传输包里；在 Linux 上重复它，并仍单独检查一个物理终端/SSH 会话。

- **请求的/有效的槽位：**profile 或命令请求的并发，对照引擎报告的实际上槽位数。更低的实际数可能来自
  资源限制。
- **在飞行中、占用槽位、引擎等待与准入前排队：**不同的报告字段；不要把它们当作不相交的工作相加。在飞行中
  包括等待引擎槽位的请求。占用槽位计数非空闲的槽位状态，所以 12 个在飞行中、8/8 槽位占用与 4 个引擎等待
  是可能的。请求可能在一次轮询期间处于转换中。准入预留/限制包括所有被接受的 HTTP 推理调用；被拒绝的是
  服务器生命期计数。
- **组：**批处理引擎活跃时引擎解析出的槽位到流水线组的映射。每个请求都经过流水线各阶段；一个组不是
  一个 GPU 分配。
- **GPU 行：**一张卡自己的传感器读数（可用时）。缺失的读数显示 `--`。一张配置的卡没有可读传感器仍有一行。
  一个聚合读数从不被复制到四行里。
- **VRAM 趋势：**宽 Overview 为每张选中的卡在其当前已用/总 GiB 读数旁边显示一个单独的最近轮询内存使用
  百分比历史。缺失、重复、无效或超范围的卡内存传感器添加一个不可用间隙；一次中断添加一个间隙，一个新实例
  清除历史。只保留选中的卡，每卡至多 32 个样本。80 列视图保留当前内存读数、没有这些图。这是报告的 VRAM
  分配，不是 GPU 内核占用或吞吐量。
- **请求 ID：**一个假名的服务器生命期关联 ID。提示词、回答文本、客户端身份与工具参数不包含在终端遥测里。
- **总输出：**交互式 monitor 计算服务器输出 token 计数器在一个公共轮询区间上的差值。第一个样本与重启后的
  第一个显示 `--`。
- **提示词读取：**一个实时批处理槽位在读取时报告新读的提示词 token。请求行显示 `read N new`；提示词 token
  总数可能包括缓存的 token，因此分开显示。队列等待从同一个服务器快照测量，所以冻结显示就冻结等待值。
- **第一个引擎 token：**服务器测量从进入它的引擎队列到那个请求第一个生成的引擎 token 的经过单调时间，
  包括队列、模型加载与提示词读取。实时请求详情与 Overview 的最后完成摘要在观察到时显示这个值。它**不是
  客户观察的 TTFT**：HTTP 入口、入队前的分词、流式/渲染与网络时间被排除。客户 TTFT 由 `bench run` 单独
  测量；`--` 表示这台服务器没有报告引擎值。
- **层范围与卡映射：**当一次已安装运行记录了引擎启动日志时，Strata 从这次引擎启动读取至多 2 MiB，并接受
  最后的连续 `strata serve: layer split: layers ...` 行。包含式的层范围来自引擎在自动拆分解析之后。引擎 GPU
  序号只在子进程有一个无歧义的数字可见性列表时映射到物理卡索引。否则范围显示出来、不带声称的卡映射。
  未加载的模型没有当前解析的阶段计划。这报告分配，不是实时占用。
- **批处理行/窗口：**启动服务器前用 `strata serve --batch-telemetry` 或 `profile set NAME batch_telemetry=true`
  选择开启。一个支持的引擎在批处理窗口完成时大约每秒发出一个有界的 `BSTAT` 样本，外加空闲时的最后一个
  部分样本；它的计数器在每次发出后重置。monitor 显示那个样本上的平均**已处理验证器行/窗口**与**活跃请求
  槽位/窗口**、它的窗口数、从第一个包含的窗口开始到最后完成的经过跨度，以及年龄。重叠的流水线窗口可能
  共享那个跨度；它不是窗口时间的总和。流水线的组可能处理空闲填充行，批处理 MTP 可能为一个活跃槽位处理
  两行，所以平均值可能不同。solo 路径上的单个请求没有批处理样本。Overview 与宽可视化详情页对一个保留的、
  超过五秒的样本显示 `--` 并把它从趋势中省略；紧凑的 Serving 与 Engine 保留最后的样本及其年龄。较旧的
  引擎与默认关闭的路径显示 `--`。这个源码运行实现还没有在 CUDA、HIP 或 SYCL 硬件上构建或认定过。
- **流水线阶段在飞行时间：**同一个选择性开启的引擎模式为分组流水线执行发出有界的 `PSTAT` 主机跨度。
  大约每秒与在空闲时，每个阶段报告它的窗口启动与其完成的轮询之间经过了多少样本区间。宽 Engine 页只对
  一个最近的样本显示那个在飞行中的分数；一个更旧的保留样本变成 `--`。紧凑的 Serving 与 Engine 保留最后的
  值及其报告的年龄。它包括主机轮询延迟，**不是 GPU 内核利用率或硬件占用**。非分组的批处理模式、较旧的
  引擎与默认关闭的路径显示 `--`。没有可用的启动日志时，确切的层范围与卡映射保持不可用；单独一个阶段编号
  不证明物理放置。这个源码路径仍需要原生后端与四卡认定。

对一次四卡运行，在比较吞吐量或延迟之前记录确切的 GPU 型号/VRAM、驱动、选中的设备 ID、层拆分、模型修订、
上下文、请求的/有效的槽位与组。UI 不是基准。受支持的引擎模式与限制用当前的 `docs/BATCHING.md` 与
`docs/MULTI_GPU.md`。

## 当前限制

`strata code` 在这个版本不可用：它以退出码 5 退出，并说共享的 Desktop harness 组件没有安装。要把一个编程
应用与 Strata 服务器一起使用，运行 `strata connect`（见 [TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md#连接你的应用strata-connect)）；
桌面应用有它自己的 coding harness。调优与 serving 基准（`strata bench run`）是显式的、单独的步骤；本页
不报告来自真实模型的结果。这里的任何东西都不确立四块 RTX 6000 的性能。