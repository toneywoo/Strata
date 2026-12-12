# Terminal 快速开始

> 译自 [docs/TERMINAL_QUICKSTART.md](../docs/TERMINAL_QUICKSTART.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

这一页给已经有一个模型、想读取运行中的服务器、从保存的 profile 重跑它或测量它的人。
要设置并开始服务一个新模型，请用 [`strata launch`](TERMINAL_LAUNCH.md)。

这些命令使用 [Terminal 安装](INSTALL.md#terminal)自带的 `strata` 命令，它带有自己的 Python。
在源码检出里，从仓库根目录用 `python terminal/strata.py` 代替 `strata`。这些命令读取、准备
并重跑你已经有的模型；它们不下载模型。所有选项、权限与限制都在 [TERMINAL.md](TERMINAL.md) 里。

## 读取运行中的服务器

Strata 已在本机服务时，取一份机器可读的快照：

```sh
strata status --url http://127.0.0.1:8080 --json
```

交互式监视器随已安装的 Terminal 一起提供。打开单屏的 Overview：

```sh
strata monitor --url http://127.0.0.1:8080
```

Overview 把服务状态、提示词与回答速度、批处理/队列压力、选中的四行 GPU、请求与活动
放在一屏上。按 `1`–`7` 切换视图（`7` 是 Connect），`Space` 冻结显示，`r` 刷新，
`q` 脱离。脱离不会让服务器停下。在没有终端的机器上，用 `status --json` 或
`monitor --once --json`。

对远程服务器，用 HTTPS 或本地 SSH 隧道。保存的连接只存储凭据环境变量的**名字**：

```sh
strata connection create work --url https://example.invalid --credential-env STRATA_TELEMETRY_KEY
strata monitor --connection work
```

连接之前先在环境里设置 `STRATA_TELEMETRY_KEY`。把 `example.invalid` 换成你自己的服务器根地址。
监视器客户端永远不需要管理凭据。

## 准备并重跑本地模型

用设置阶段写好的运行配置。先查看它的组件与生效的启动参数；这两条命令都不会启动引擎：

```sh
strata doctor --profile /absolute/path/to/strata-model.json --components --output json
strata serve --profile /absolute/path/to/strata-model.json --plan --output json
```

要可重复地本地管理，从那份配置创建一个具名 profile。保存更改前先审阅：

```sh
strata profile create four-gpu --from-config /absolute/path/to/strata-model.json
strata profile set four-gpu parallel=8 batch_groups=auto max_queue=32 queue_timeout=15 batch_telemetry=true --plan
strata profile set four-gpu parallel=8 batch_groups=auto max_queue=32 queue_timeout=15 batch_telemetry=true
strata profile show four-gpu --effective --output json
strata runtime start --profile four-gpu --plan --output json
strata runtime start --profile four-gpu
strata runtime verify --profile four-gpu --output json
```

为实际的模型与显卡显存选择槽位与队列设置。请求了 `parallel=8` 并不能证明引擎加载了
八个有效槽位。启动后检查报告的数值。要更改运行中的 profile，先保存修改、审阅重启，
再执行它：

```sh
strata profile set four-gpu parallel=4 --plan
strata profile set four-gpu parallel=4
strata runtime restart --profile four-gpu --plan --output json
strata runtime restart --profile four-gpu
```

重启是一个显式操作。单用 `profile set` 不会重启或重新调优运行中的模型。
`runtime stop --profile four-gpu` 只停止它拥有的实例；Monitor 里的 `q` 不会。
桌面应用在每个系统上都经由同一个 runtime host 启动它的模型。

## 检查显卡、校准与基准测试

读取已安装的组件而不启动引擎。带 `--live` 的形式还会探测主机 GPU：

```sh
strata components verify --profile four-gpu --output json
strata doctor --profile four-gpu --live --output json
```

校准与服务是分开的。只在所选设备可供独占使用时才审阅计划并测量 decode 扫描。
测量会写一份报告，但不会应用设置：

```sh
strata engine calibrate --profile four-gpu --plan --output json
strata engine calibrate --profile four-gpu --measure --exclusive --out /absolute/path/to/calibration.json
strata engine calibrate --profile four-gpu --review-result /absolute/path/to/calibration.json --output json
```

审阅报告之后，应用与回滚仍是两个分开的显式操作。两者都要求独占设备访问：

```sh
strata engine calibrate --profile four-gpu --apply-result /absolute/path/to/calibration.json --exclusive
strata engine calibrate --profile four-gpu --review-rollback /absolute/path/to/calibration.json --output json
strata engine calibrate --profile four-gpu --rollback-result /absolute/path/to/calibration.json --exclusive
```

执行任一操作前，检查候选报告与属主状态。完整的前置条件与回滚行为在 [TERMINAL.md](TERMINAL.md) 里。

模型加载之后，保存一份显式的服务基准测试报告：

```sh
strata bench run --profile four-gpu --suite serving-smoke --concurrency 4 --out /absolute/path/to/new-bench-report
```

基准测试写入一个新的输出目录，不发布它的结果。合成截图与本地假引擎测试不能确立
四卡主机上的性能。比较真实运行之前，先记下确切的 GPU 世代、模型、驱动与工作负载。