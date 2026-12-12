# 在 llama-swap 后面运行 Strata

> 译自 [docs/LLAMA_SWAP.md](../docs/LLAMA_SWAP.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

[llama-swap](https://github.com/mostlygeek/llama-swap) 把多个模型服务器放在同一个地址后面，启动请求点名的
那个，停掉其他的以释放 GPU。本页面向已经在运行 llama-swap、想把 Strata 作为其中一个模型的用户。
它需要[源码检出](SOURCE_INSTALL.md)，而不是桌面安装器。

## 快速开始

1. 只安装不启动 Strata：`./setup.sh --no-start`。这会在检出目录里写入 `strata-<model>.json`。
2. 往 llama-swap 的配置里加一个条目。setup 写出的启动脚本（`run-<model>.sh`）把端口固定在 8080，
   所以改为用 llama-swap 的端口调用 `terminal/serve/server.py`：

```yaml
healthCheckTimeout: 300            # model loading takes minutes; give it room

models:
  strata:
    cmd: >-
      sh -c 'cd /path/to/Strata && exec terminal/.venv/bin/python terminal/serve/server.py
      --engine strata --config strata-<model>.json --port ${PORT}'
    env: ["STRATA_ALLOWED_HOSTS=my-server"]     # the host name your clients use, see below
    checkEndpoint: /health
    ttl: 1800
```

3. 如果客户端通过主机名访问 llama-swap，保留 `STRATA_ALLOWED_HOSTS` 这一行并把它设为该名字
   （[Host 不被允许](#host-不被允许)）。

## 条目说明

- `exec` 让 Python 服务器成为 llama-swap 要停掉的那个进程。收到 SIGTERM 时服务器停掉自己的引擎，
  GPU 显存随之释放。
- `checkEndpoint: /health` 能生效，是因为 Strata 的 `/health` 只在模型加载完成后才应答。
- Strata 需要独享这张卡的显存。如果其他模型共享这块 GPU，把它们放进一个 llama-swap 分组，
  或让换入换出把它们卸载。

## Host 不被允许

客户端通过名字访问代理（`http://my-server:8040`）时会收到：

```text
403 Host 'my-server:8040' is not allowed (DNS rebinding protection)
```

Strata 只应答它认识的主机名，所以网页不能靠把一个 DNS 名指向 127.0.0.1 来访问它。
llama-swap 会原样传递客户端的 Host 头。用 IP 地址和访问 `localhost` 的请求总能通过，
因此本地快速测试可能正常，而同一套配置从另一台机器上就失败。下面任一办法都能解决：

| 办法 | 说明 |
| --- | --- |
| 在条目的 `env` 里加 `STRATA_ALLOWED_HOSTS=my-server` | 逗号分隔的名字；端口被忽略。 |
| 在 `strata-<model>.json` 里加 `"allowed_hosts": ["my-server"]` | 效果相同，存在配置里。 |
| 配置里有一个 `"api_key"` | 会关掉主机检查。此后每个客户端都必须带上这个 key。 |

## 经由 llama-swap 访问 Strata 自己的页面

llama-swap 原样转发 `/upstream/<model>/...`。Strata 的状态页和健康页仍然可达，而且调用它们
也会加载模型，不必发送聊天请求：

```bash
curl http://my-server:8040/upstream/strata/health
curl http://my-server:8040/upstream/strata/v1/status
```

## Claude Code 与其他 Anthropic API 客户端

Claude Code 和 Claude Agent SDK 除非被告知，否则每个请求都带 `"output_config": {"effort": "high"}`，
于是 Strata 会以最高档位思考。在客户端环境里设 `CLAUDE_CODE_EFFORT_LEVEL=medium`（或 `low`）即可更改。

## History / older measurements

> **Measured on:** Tesla V100, Coder IQ1_M, Strata 0.1.39, llama-swap default stop behaviour, model files on a SATA SSD.

| 项目 | 结果 |
| --- | --- |
| 模型加载时间 | 80 秒；另一路下载占用磁盘时 105 秒 |
| llama-swap 停止后引擎消失、V100 显存释放 | 2 秒以内 |

> **Measured on:** one real coding task, Strata 0.1.39 setup, one run per level. This is not a general result.

| `CLAUDE_CODE_EFFORT_LEVEL` | 得到正确结果的时间 |
| --- | --- |
| `medium` | 6.5 分钟 |
| `high` | 9.7 分钟 |
| `low` | 10.1 分钟（更多试错-修复步骤） |