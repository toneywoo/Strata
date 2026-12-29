# Intel Arc 上的 Strata：SYCL 引擎

> 译自 [docs/INTEL.md](../docs/INTEL.md)｜基线 commit `233fe3b3`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向从源码构建 Intel Arc 引擎或在容器里运行它的人，以及维护这个移植的人。已发布的
Linux 引擎包从 [INTEL_ARC.md](INTEL_ARC.md) 开始。

Strata 的引擎是 CUDA。在 Intel Arc 上它作为移植到 SYCL 的 Strata 自己的引擎运行
（`sycl/`），在同一个服务器后面：OpenAI 与 Anthropic API、流式、工具调用、MCP 与 web 应用
不变。Intel 特有的东西都在 `sycl/` 里；没有共享的上游文件被改动。`engine/sycl/setup_intel.py`
与 `engine/sycl/serve/server_intel.py` 从外面包裹上游的 `setup.py` 与
`terminal/serve/server.py`。llama.cpp 的 SYCL 后端运行同一 GGUF 的速度约为它的三分之一。

图片默认开启（[下文](#arc-上的图片)）。

在主 SYCL 引擎上，对 Compact、Balanced 与 Ultra，`STRATA_SYCL_QWEN4_GDN_C16=1` 在 Battlemage AOT 构建上启用融合 GDN
prefill。mixer 用 BF16 矩阵乘积、可能改变浮点结果。显式的包选项见
[Qwen4 DFlash2 配置](QWEN4_35B.md#13-经服务器的-dflash2选择性开启的-nvidia-草稿配置选定的包与-qwen4-的-tap)。
设 `STRATA_PROMPT_ATTN_ESIMD=2` 可在同样的原生层级上试打包 INT8 提示词注意力。
它在更长上下文里直接读选中的 KV 行。这个选项可能改变输出。
带着打包 INT8 注意力时，`STRATA_SELECT_GEMM=2` 在长提示词上试打包 FP16 indexer 打分器与流式 Top-K。
设 `STRATA_SYCL_QWEN4_DENSE_PROMPT=3` 可在原生 Q4S 上试配对的 GDN alpha/beta 与 HC down/inject 投影。
设 `STRATA_SYCL_QWEN4_DENSE_PROMPT=4` 还可为符合条件的 HC
混合读归一化的 BF16 图像，并在放得下剩余的 KV 增长与显存预留旁时保留展开的 FP16 投影。
B70 上的 Compact v3 为 250 个投影用 2,680 MiB。缓存建于第一个符合条件的提示词上。
放不下时，引擎继续逐层展开权重。

设 `STRATA_SYCL_QWEN4_DEVICE_EXPERTS=1` 可在 BMG 上跑至少 1,536 行的原生 Q4S 提示词块。
GPU 分组路由、为 XMX 用一个缩放的 FP16 激活分量、把每个 down 结果舍入到 FP16 后再按秩序以 FP32
合并专家。这需要仅 BMG 的 AOT 构建、一个请求槽、全部专家常驻与自动选定的单独提示词工作区。显式 Q4S
算术或 XMX 覆盖、CPU 或 peer 专家暂存与更小的块保留它们现有的路径。
配对投影、打包打分器、归一化 BF16 输入与单遍专家数学可能改变输出。

在仅 BMG 的 AOT 构建上，原生 Q4S 以 64 行面板批处理 DFlash 2 提示词 tap。

在仅 BMG 的 AOT 构建上，原生 Q4S 在单请求 decode 与验证期间用分组 XMX 提示词 tile、并把缓存的 Q8_0 投影配对。
`STRATA_LFUSE_PAIR=0` 关掉配对启动。原生 loader 把半精度投影转换为 Q8_0 时，跳过冗余的设备副本。
提示词路径用现有的 GEMM scratch 以 16 行 tile 展开缓存的 Q8_0 投影。
对原生 Qwen4，所有 cell 都被选中时可以跳过 indexer 打分。至多 8,704 个 indexer 块时，
原生 radix selector 保留原始 cell 顺序。原生 indexer 还为验证特化
打分（4,097–8,704 块容量）、并为 128–256 行、513–2,047 个活动块的提示词批特化。至少 128 行、
8,193 到 32,768 个 cell 的提示词批可以流式传现有分数并把块向 cutoff 周围紧凑化。
打包 INT8 提示词注意力收集相邻的 scale 与 value 组、并把八个 query
头一起归一化。全部专家常驻的单槽验证可以为 INT8 注意力用向量加载。`STRATA_TOPK_OLD=1` 恢复原始默认
打分与 Top-K 内核。`STRATA_SYCL_QSA_CHUNK_DOWN=0` 保留原始注意力读取器。

仅面向 Battlemage 的 AOT 构建默认启用更快的 Qwen4-35B-A3B GGUF 提示词投影。
设 `STRATA_SYCL_QWEN4_PROMPT_XMX=0` 恢复先前的路径。全部专家常驻、且构建中
带 sycl-tla 头文件时，hyper-connection 混合也用块读取。
五层因果 DFlash 2 Q4_0 包为它的 XMX 上下文投影多占用 14.06 MiB 显存。
如果该分配失败，drafter 用原始缓冲区重试。

对原生 BF16 HC 投影配标准 oneMKL 设置，至少 256 行的提示词块可以
一起计算 up 投影与残差混合。用 `STRATA_HC_UPMIX=0` 分开操作。
对带自动提示词缓冲的全常驻单槽会话，至少 256 行的块可以把路由与共享输出
合进与 HC 残差更新和归一化相同的内核。
全常驻单请求校验器也融合原生 HC 读取与 Q8_1 输入准备。
显式设置（包括零）为这些内核选择保留原始校验器 HC 读取。

- 派发与归一化用 `STRATA_NO_MULTI_GR`、`STRATA_GR_FUSED`、`STRATA_GR_V3`、
  `STRATA_GR_MORE_GROUPS`、`STRATA_GR_LARGE_GRF`、`STRATA_GR_NORM_SPLIT`、`STRATA_GR_CACHED_NORM`、
  `STRATA_SYCL_GR_CACHED_NORM` 与 `STRATA_SYCL_GR_NORM_BOUNDS`。
- down、reduction 与 up 投影用 `STRATA_GR_DOWN_SLICED`、`STRATA_GR_DOWN_DIRECT`、
  `STRATA_GR_DOWN_MAX4`、`STRATA_GR_REDUCE_ILP`、`STRATA_GR_LO_REUSE`、`STRATA_SYCL_GR_LO_ONCE`、
  `STRATA_GR_UP_COLS` 与 `STRATA_GR_UP_ILP`。

带固定内存预算与它自己的提示词缓冲时，服务器可以保留第二份 HC 图像、带
无损打包的 BF16 指数。它对 Qwen4-35B 大约需要 491 MiB、并让显存预留
加 512 MiB 保持空闲。打包指数范围之外的组用它们原始的 BF16 值。
对混合图像，验证对 1–3 行用打包 up 权重、对 2–6 行用打包 down 权重。
其他行数读对应的 BF16 投影。

一块 GPU 与一个请求槽时，完整的 Q4S 专家缓存可以在 prefill 期间保持常驻。服务器检查
所请求的块放得下、连同缓存、draft 头与显存预留。这个自动选择要求
固定显存预算、并尊重 `STRATA_PREFILL_EQUAL=1`、`--prefill-borrow` 与 `--no-prefill-borrow`。自动常驻
保留借用的分组与精度选择，包括 CPU 分配行的精确归约。
对缓存策略或块大小的显式改动仍可能改变贪婪回答。

## 快速开始

在 Ubuntu 24.04 或更新、装了 Intel GPU 驱动（`ls /dev/dri` 显示 `renderD128`；见
[INTEL_ARC.md](INTEL_ARC.md#你需要什么)）上：

```sh
sudo apt install docker.io git
sudo usermod -aG docker,render $USER     # log out and in; `docker ps` must work without sudo
cd Strata
docker build --pull -t strata-sycl-dev engine/sycl/tools                 # once, about 6 minutes, 13 GB
# build the engine: see "How to build it", then
./setup.sh --backend sycl [setup's options, e.g. --model IQ3_S --context 32768 --port 8085]
```

`setup.sh` 在 `.venv` 里建它自己的 Python 环境。不要自己运行
`python3 engine/sycl/setup_intel.py`：Ubuntu 的系统 Python 拒绝它
（`externally-managed-environment`）。`./setup.sh --backend sycl` 是首次安装与之后每次启动的
唯一命令。然后 `run-<model>.sh` 启动模型；30 GB 模型的首次启动约两分钟。

## 设置

`engine/sycl/setup_intel.py` 导入上游的 `setup.py` 并替换 Intel 的步骤。模型选择、下载、
打包、tokenizer、MTP 草稿层与上下文和 KV 的问题都是 setup 自己的。

| 部分 | Arc 上改变什么 |
| --- | --- |
| GPU 检查 | Arc 在 sysfs 里被发现（`xe` 或 `i915` 下 vendor 8086）并经 setup 的 AMD 路径提供（它本地构建、没有图片）。 |
| 引擎 | 用 SYCL 构建（`build-sycl-aot/strata` 或 `build-sycl/strata`，经 `engine/sycl/serve/strata-sycl.sh` 在 `strata-sycl-dev` 镜像里运行）。 |
| RAM 规则 | 在 `xe` 卡上不适用：这个移植从 GGUF 把专家流式送进显存（`--stream-experts`），所以 RAM 只决定 KV 流式。`--check` 列出按显存放得下的东西。 |
| 配置 | 容器路径与 `"backend": "sycl"`。显存预留到 32K 上下文为 1,024 MiB、以上 2,048 MiB、低于 12 GB 的卡上 300 MiB。你给的 `--vram-reserve-mib N` 被保留。RAM 装得下 KV 时，KV 流式（`--kv-resident 32768`）从 64K 起开。 |
| 放得下规则 | 默认上下文下装不进卡的模型把上下文沿 32K、16K、8K 的梯子下调、更小的提示词块与更低的预留，直到放得下。Setup 每处改动打印一行简单说明。 |
| 提示词块 | 4,096 token；24 GB 或更多、32K 以上上下文的 Battlemage 卡上 8,192。配置里的 `--prefill` 被保留。 |
| Alchemist（A 系列） | 不同的配置：[Arc A750 与其他 Alchemist 卡](#arc-a750-与其他-alchemist-卡)。 |
| 引擎设置 | 配置的 `"env"` 块到达引擎。`strata-sycl.sh` 转发每个 `STRATA_`、`ONEAPI_`、`UR_`、`IGC_`、`SYCL_` 与 `ZES_` 变量，并设 `STRATA_VERIFY_DEVICE_PLAN=1`、`STRATA_VERIFY_NO_HOST=1` 与 `STRATA_STAGER_THREADS=12`，除非环境另有说法（例如 `"env": {"STRATA_VERIFY_NO_HOST": "0"}`）。`0` 值不传递，因为引擎按存在性测试这些开关。 |

模型、包与检出必须位于 `strata-sycl.sh` 挂载到 `/work` 的文件夹下（检出的上一级文件夹，或
`STRATA_SYCL_ROOT`）。同一 PC 上较早的 Strata 安装把数据文件夹留在
`~/.config/strata/settings.json`；传 `--data-dir <检出上方文件夹>/Strata-data` 把这个放在挂载
下。指向挂载外文件夹的符号链接在容器里不起作用；硬链接可以。如果未来的 `setup.py` 去掉了
它依赖的某个步骤，setup 停下来并给一条消息，而不是写一个错误的配置。

## 如何构建

引擎在 Docker 里构建，在 `strata-sycl-dev` 镜像里（oneAPI 2026.1 编译器、oneMKL 与
Level Zero，来自社区的 llama.cpp SYCL 镜像），所以 PC 不需要 oneAPI。从检出开始（它的上级
文件夹就是容器挂载到 `/work` 的）：

```sh
cd Strata
docker build --pull -t strata-sycl-dev engine/sycl/tools     # once: about 6 minutes, a 13 GB image
H=$(basename "$PWD")
```

**Arc B 系列**（Pro B70：`bmg-g31`；B580、B570 与 Pro B60：`bmg-g21`；镜像里的
`ocloc ids bmg-g21` 列出设备 id）。提前生成的代码，首次启动不编译：

```sh
docker run --rm -u $(id -u):$(id -g) -v "$PWD/..:/work" -e AOT=bmg-g31 -e REPO=/work/$H \
    -e BUILD_DIR=/work/$H/build-sycl-aot strata-sycl-dev "cd /work/$H && bash engine/sycl/tools/build.sh strata"
```

**Arc A 系列**（Alchemist：A750、A770、A580、A380）：没有 `AOT=`。代码在首次启动时从
SPIR-V 编译（JIT，约一分钟）。没有人对这些卡跑过 AOT 构建。

```sh
docker run --rm -u $(id -u):$(id -g) -v "$PWD/..:/work" -e REPO=/work/$H \
    -e BUILD_DIR=/work/$H/build-sycl strata-sycl-dev "cd /work/$H && bash engine/sycl/tools/build.sh strata"
```

构建花约 3 分钟，以 `BUILD EXIT 0` 与 `errors: 0` 结束。Setup 找到 `build-sycl-aot/strata`
或 `build-sycl/strata`。拉取改动了 `engine/sycl/tools/Dockerfile` 的更新后重新运行
`docker build`，每次引擎更新后运行 `docker run`（引擎比它需要旧时 setup 会说）。

| `build.sh` 变量 | 作用 |
| --- | --- |
| `AOT=bmg-g31` 或 `bmg-g21` | 提前生成的设备代码。空：SPIR-V、首次启动 JIT。 |
| `I8_ESIMD=OFF` | 不带融合 int8 ESIMD 专家内核构建（stub；提示词的专家走更慢的 XMX 路径、回答不变）。 |
| `ALLOW_BAD_OCLOC=1` | 尽管已知这个 `ocloc` 在 Battlemage 内核上崩溃仍然构建 |
| `SPIN_MAX=N` | 设备自旋的上限（`STRATA_SYCL_SPIN_MAX`）；见[这张 GPU 上要紧的事情](#这张-gpu-上要紧的事情) |

`--pull` 很重要，因为镜像始于一个 tag 会移动的社区镜像，而 `docker build` 会复用旧副本、
除非被告知抓取当前的。旧副本可能带着一个在 Battlemage 内核上崩溃的设备编译器（Compute
Runtime 26.22.38646 的 ocloc、IGC 2.36.3）（`IGC: Internal Compiler Error: Floating point
exception`，然后 `gen compiler command failed with exit code 245`、#3219）。
`sycl/tools/build.sh` 检查版本并带着修法停下。

## 如何手动运行

一次贪心测试运行、在 `strata-sycl-dev` 镜像里、AOT 构建在 `build-sycl-aot/`：

```sh
STRATA_VERIFY_DEVICE_PLAN=1 STRATA_VERIFY_NO_HOST=1 \
build-sycl/strata --pack <iq pack> --native <shard1> --ple-gguf <shard2> \
    --expert-profile terminal/data/expert-profile-coder.bin --expert-cache auto --stream-experts \
    --prefill auto --spec 4 --spec-min-p 0.5 --max-context 8192 --tokens <ids> --max-new 64 --greedy
```

| flag 或变量 | 含义 |
| --- | --- |
| `--stream-experts` | 没有专家的常驻 host 副本：每一个都经一个小 staging 环从 GGUF 进显存缓存。引擎在 23 GiB RAM 上运行；上游对这个模型需要 32 GB。 |
| `STRATA_VERIFY_DEVICE_PLAN=1` | GPU 自己规划每一层 |
| `STRATA_VERIFY_NO_HOST=1` | host 等整个窗口图、而不是每层的环。只要有一部分专家不在显存里，在 `xe` 上就是必需的。 |
| `--no-prefill-borrow` | 提示词路径不借出专家槽。这个移植默认只在 32K 以上上下文借用（`--prefill-borrow` / `--no-prefill-borrow` 显式决定）。 |

长提示词用 `--tokens-file` 代替 `--tokens`（80K 个 id 超过 Linux 的单参数上限）。用原生包时
`--prefill-until N` 跳过 token 循环，所以两条路径之间比较输出 token、绝不只比较计时。

用 `terminal/serve/server.py --engine strata` 服务这个移植、`engine/sycl/serve/strata-sycl.sh`
作为 `exe`，它在 oneAPI 运行时镜像里启动二进制并接上 serve 管道。配置 `args` 里的路径是容器
的。一个配置：

```json
{"engine": "strata", "exe": "<repo>/sycl/serve/strata-sycl.sh",
 "args": ["--pack", "/work/pack", "--native", "<shard 1>", "--ple-gguf", "<shard 2>",
          "--expert-profile", "terminal/data/expert-profile-coder.bin", "--expert-cache", "auto", "--stream-experts",
          "--prefill", "auto", "--spec", "4", "--spec-min-p", "0.5", "--mtp", "/work/mtp/rt",
          "--max-context", "32768", "--kv", "int8", "--vram-reserve-mib", "1024"],
 "sampling": {"temperature": 0.6, "top_p": 0.95, "top_k": 20, "repetition_penalty": 1.05}}
```

原生（IQ）包至少接受 `--spec` 2：引擎在它上面拒绝 `--spec 0` 与 `--spec 1`（它需要
`--native SHARD1`、`--spec T` 且 T >= 2 与 `--prefill CHUNK`），所以这些包不能关掉推测解码。

`--stream-experts` 在 `STRATA_VERIFY_NO_HOST=1` 下（`strata-sycl.sh` 的默认）没有 SSD 专家
层：每个专家必须在显存里或钉住 RAM 镜像里（`STRATA_MIRROR_MIB`），两者盖不住模型时引擎
拒绝启动（"REFUSED: N experts are neither in VRAM nor mirrored"）。提高镜像或降低
`--max-context`。所以预留要紧：B70 配 Coder IQ1_M，1,024 MiB 装下全部 12,288 个专家并留
2 GB 显存空闲。

## 这张 GPU 上要紧的事情

- **`SYCL_CACHE_PERSISTENT` 必须为 0。**持久 JIT 缓存在 Xe2 上首次编译时段错误。启动脚本
  设了它。
- **不要要超过卡拥有的显存。**在 `xe` 驱动上，超过显存的分配不会失败：驱动把缓冲逐出到
  host RAM、内核内存耗尽、机器可能活锁直到硬件看门狗复位它。先算 KV 大小并留约 1.5 GB
  空闲。
- **Thinking。**模型在回答前推理。在配置旁的 `strata-<model>.shared-settings.json` 里放
  `{"reasoning_effort": "none"}`，或每请求发 `chat_template_kwargs: {"enable_thinking": false}`。
  否则短的 `max_tokens` 会花在 think 块里面、回答看起来是空的。
- **加载期间 `/health` 说 503；**服务器改为轮询 `/props`。
- **有界自旋。**一个从来看不到自己 flag 的设备自旋让 `xe` 驱动超时队列并复位 GT，卡可能
  卡住直到重启。每个自旋都有上限。上限是构建选项 `STRATA_SYCL_SPIN_MAX`（2,000,000 次读、
  几秒，除非构建是为 `bmg` 卡的 AOT 构建、它保留 20,000）。
- **Root GPU 监控与 `preempt_timeout_us`（`xe`、#6445）。**在带 `xe` 驱动的 Linux 上，以 root
  查询卡（例如风扇/温度记录器或仪表盘里的 `sudo xpu-smi`）提交一个渲染作业，强制正在运行
  的计算内核在 `preempt_timeout_us`（默认 `640000`、640 毫秒）内让出。如果一个长的 prefill
  或验证内核来不及让出，GuC 复位计算引擎（`Engine reset: engine_class=ccs`）并且 Level Zero
  返回 `UR_RESULT_ERROR_DEVICE_LOST`。非特权运行 `xpu-smi`（或在 Strata 运行时停止 root GPU
  轮询），并可选地在启动引擎前提高计算抢占超时：
  `echo 10000000 > /sys/class/drm/cardN/device/tile0/gt0/engines/ccs/preempt_timeout_us`。
- **JIT 构建**加 `-ze-opt-greater-than-4GB-buffer-required`，让内核在分配中保留超过 4 GiB
  的 64 位地址。oneMKL 自己的预编译内核没有它；GEMM 暂存一个超过 4 GiB 的操作数
  （`STRATA_SYCL_GEMM_STAGE=1` 在 Battlemage 上强制开启）。
- **大分配里的混叠页（xe）。**驱动可能返回一个把两个 2 MiB 页映射到同一内存的大 arena。
  每个 32 MiB 或更大的分配都经 `strata::malloc_device_guarded`，它检查范围并在间隔物后
  重新分配直到干净（一条警告点名每次重试；启动时低于 0.5 秒；`STRATA_ARENA_ALIAS_CHECK=0`
  跳过它）。`STRATA_VERIFY_ALL_SLOTS=1` 读回每个已填充的缓存槽并与 GGUF 比较。
- **Monitor 标签页。**`server_intel.py` 把共享的 Intel 读取器（`terminal/serve/telemetry.py`）
  接入 Monitor。温度、功率与 PCIe 链路来自 sysfs。负载与显存无需 root 即可工作：负载是
  引擎自己进程的 GPU 忙碌时间（`/proc/<pid>/fdinfo`、启动它们的用户可读），显存总量来自
  Level Zero sysman（`libze_loader.so.1`），已用显存在 `xe` 上来自 sysman、在 `i915` 上来自
  引擎自己的 fdinfo 内存。集成在处理器里的 Intel GPU（Level Zero 的 integrated 标志）没有
  显存：它的总量是 RAM（`MemTotal`）、它的使用是这个用户能看到的 GPU 客户端在 `gtt` 与
  `system` 里的 fdinfo 内存（笔记本上还有桌面的）。服务器的空闲内存检查（`min_free_vram_mib`、
  GPU 图片读取器的空间）在那里计 `/proc/meminfo` 的 `MemAvailable` 加 `GPUReclaim`。root
  采样器（`engine/sycl/tools/gpustat.py`、`gpustat.service`）是可选的：它运行时先使用它的
  `/run/gpustat.json`，它还能看到其他用户的进程。PCIe 流量需要 Intel PMT，除非主机授予它
  否则只有 root；没有它 Monitor 把那个读数留空。一个 run config 可以点名 `model_switcher`；
  web 应用的头部于是多一个 Model 菜单。
- **Logprobs。**`/v1/chat/completions` 经 `server_intel.py` 接受 `"logprobs": true` 与
  `"top_logprobs": 0..20`，流式与否皆可。`/v1/completions` 或 Anthropic 端点上没有。

## 放得下多少上下文

48 层里只有 12 层是全注意力，所以 KV 增长缓慢。KV 流式（`--kv-resident`）把整个 KV 留在
钉住的 host 内存、只把被注意的窗口放在显存；setup 从 64K 起打开它并保持 INT8 KV。
`--kv k8v4` 不支持流式：setup 把它的 KV 留在显存，这会把更多专家挤进 host 镜像。

> **Measured on：**Arc Pro B70 32 GB、Coder IQ1_M、引擎 0.1.32-sycl、setup 的 flag
> （`--kv-resident 32768 --vram-reserve-mib 2048 --prefill 4096`、提示词借用缓存槽）、
> 同一文本重复到长度、256 个贪心 token。

| 上下文 | KV | 提示词 | 之后解码 | 显存峰值 |
| --- | --- | ---: | ---: | ---: |
| 128K | int8 | 888 tok/s（144 秒） | 66.6 tok/s | 29.9 GB |
| 128K | q4_0 | 848 tok/s | 62.8 tok/s | 29.7 GB |
| 128K | k8v4、KV 在显存 | 1,006 tok/s | 66.8 tok/s | 30.7 GB |
| 256K | int8 | 757 tok/s（338 秒） | 55.9 tok/s | 30.2 GB |
| 256K | q4_0 | 737 tok/s | 51.7 tok/s | 30.0 GB |
| 256K | k8v4、KV 在显存 | 823 tok/s | 52.2 tok/s | 30.9 GB |

借用让每个专家留在显存（提示词缓冲住在借出的缓存槽里、提示词之后 refill）。没有它
（`--no-prefill-borrow`）约 1,000-2,300 个专家移到钉住的 host 镜像：提示词快 2-5%、之后
解码慢 10-23%。

## Arc Pro B70 配一个装不下的模型：Flash-Next IQ3_S

IQ3_S 有 24,576 个 1.97 MB 的专家（46 GB）。32 GB 卡装得下其中约 11.5k 个（22 GiB 缓存），
其余坐在 GPU 经 PCIe 读取的钉住 host 镜像里。每个提示词块流式传输缓存不持有的专家，所以
4K 提示词移动约 26 GB；更大的块读得更快。

- `setup_intel.py` 为 24 GB 或更多的卡写 `--prefill 4096`（块的缓冲占约 700 个缓存槽）。
  `--prefill 8192 --prefill-borrow` 改为借出缓存槽并把它们全部留给解码，代价是每提示词约
  1 秒的 refill。Setup 对 24 GB 或更多、32K 以上上下文的 Battlemage 卡推荐 8,192。
- `STRATA_PREFILL_FIRST`（读 PLE 行时让 GPU 开工的短第一个块）只在缓存持有每个专家时默认
  256 token，否则 0。
- 只要有一部分专家不在显存里，`STRATA_VERIFY_NO_HOST=1` 就是必需的（`strata-sycl.sh` 设了
  它）。没有它，host/GPU 握手在 `xe` 上跨总线不可见、logits 在几个 token 后变 NaN。
- **`STRATA_VERIFY_NO_HOST=1` 与 host arena 互相拒绝（#4698）。**开关开着且没有
  `--stream-experts` 时，显存缓存不持有的专家坐在设备计划读不了的普通可分页 RAM arena 里，
  没有别的替它们应答：在 Arc Pro B70 上一次回答出来是 `!` x 256。引擎现在在启动时以
  `REFUSED: STRATA_VERIFY_NO_HOST=1 with the host expert arena` 停下。用 `--stream-experts`，
  或在能跑 arena 的卡（`i915` 卡）上 `STRATA_VERIFY_NO_HOST=0`。持有每个专家的缓存从不读
  arena、也不会被拒绝。
- 在 `xe` 上，setup 写 `terminal/data/expert-profile-sycl.bin`，一份由 45 条多样提示词的
  路由建成的排名，好让缓存持有聊天、代码或非英语提示词会用的专家
  （`terminal/tools/make_profile_mix.py`、`terminal/tools/collect_profile_traces.py`）。
  `i915` 卡保留随附的档案。
- 提示词的专家副本在 Battlemage 上跑在卡的复制引擎上（别处 `STRATA_COPY_ENGINE=1` 强制、
  `=0` 关掉）。缓存槽最后 10% 的专家也被镜像，好让借出的槽经 DMA refill（`STRATA_LEND_MIRROR=0`
  关）。

> **Measured on：**Arc Pro B70 32 GB（xe、内核 7.0、oneAPI 2026.1、PCIe host 到 device
> 13.3 GB/s）、60 GB RAM、Flash-Next IQ3_S、11.5k 专家常驻、贪心、`--spec 4 --spec-min-p
> 0.5 --mtp`、INT8 KV、`--stream-experts --vram-reserve-mib 1024 --ple-io ram`、引擎
> 0.1.40-sycl 到 0.1.43。10 提示词的 `mg_norepeat` 门槛通过 10 中 10。

| 负载 | 结果 |
| --- | --- |
| 4,095 token 提示词、`--prefill 4096` | 980-1,002 tok/s |
| 8,169 token 提示词、`--prefill 8192` 借缓存槽 | 1,117 tok/s（9.4k 槽） |
| 解码、200 token 故事（66% 草稿接受） | 30.5 tok/s |
| 解码、200 token 代码回答（90% 接受） | 40.8 tok/s |
| 128K 配置、4K 提示词含 refill（0.1.43） | 3.3 秒（原 7.2）；16K 13.5 秒（原 25.5）；49K 44 秒（原 78） |
| `--prefill 8192` 对 4096、16K / 32K 提示词（IQ3_S、setup 的 128K flag） | 1,347-1,362 对 1,222 tok/s（+10-11%）；1,361-1,383 对 1,187（+15-16%）；之后解码不变 |
| 融合 int8 专家提示词路径（`auto`）对 FP16 链、1,024 / 4,095 token | 783.5 对 645.8（+21%）；1,407.7 对 1,257.0（+12%） |

草稿长度（200 token、`--spec-min-p 0.5`）：`--spec 6` 对 `--spec 4` 在代码上 +6.5%、散文上
-1.5%，所以 setup 默认（4, 0.5）保持。`--prefill 8192` 的块与 4096 不是逐位相同（16K 处
首 token KL 1.1e-2、top-1 相同）。

**融合 int8 专家路径（Battlemage 默认）。**在 Battlemage GPU（B70、B580、B570，按设备架构
检测；也有 Xe3 GPU，见 `STRATA_INTEL_GEN`）上，引擎用 ESIMD 内核计算提示词的路由专家：它们在
寄存器里把量化权重解码成 s8 DPAS B 操作数、再乘 q8_1 激活。覆盖：gate/up IQ3_S、IQ3_XXS、
IQ2_S 与 down IQ4_NL、Q2_0。其他格式保留 FP16 路径，其他每块 GPU 亦然。`STRATA_PREFILL_MMQ`
未设是 `auto`，它在每种格式的第一层为两条链计时、在实测交叉点（每专家 130-250 行）以下取
int8；`=0` 关掉、`=1` 强制。激活被量化，所以位与 FP16 路径不同（6,002 个位置平均 KL 2e-4
nats、top-1 99.7%）。细节：[INTEL_INT8_EXPERTS.md](INTEL_INT8_EXPERTS.md)。

## Arc A750 与其他 Alchemist 卡

Alchemist 卡（A750、A770 等）没有 FP64 硬件，且 A750 跑在 `i915` 驱动上。
`./setup.sh --backend sycl` 为 `i915` 卡写不同的配置，对任何低于 12 GB 的卡用 300 MiB 显存
预留与 `--draft-vocab en`。

| | Arc Pro B70（`xe`、32 GB） | Arc A750（`i915`、8 GB） |
| --- | --- | --- |
| 专家 | `--stream-experts`：从 GGUF 进显存、其余在钉住 RAM 镜像 | 无 `--stream-experts`：全部在 RAM arena（IQ3_XXS 约 40 GiB）、几百个在显存、CPU 计算其余 |
| `STRATA_VERIFY_NO_HOST` | 1（包裹脚本的默认） | 0，写进配置的 `"env"` |
| `--vram-reserve-mib` | 1024 / 2048 | 300 |
| `--ple-io` | `ram` | `ram` |
| FP64 | 原生 | 模拟：`"env"` 里 `IGC_EnableDPEmulation=1`、`OverrideDefaultFP64Settings=1`、`NEOReadDebugKeys=1` |
| 构建 | AOT `bmg-g31` | JIT（无 `AOT=`） |

- **为什么 A750 上没有 `--stream-experts`。**镜像是一整块钉住的 host 分配，单个
  `sycl::malloc_host` 超过几 GB 在 A750 上失败。没有这个 flag 时引擎把专家载入普通 RAM
  arena、CPU 计算不在 0.67 GiB 缓存里的专家。IQ3_XXS 加 `--ple-io ram` 的 29 GB n-gram 表
  需要约 43 GB RAM。RAM 少于模型时 setup 会警告。
- **为什么 `STRATA_VERIFY_NO_HOST=0`。**设了它时 GPU 自己规划每层、CPU 的专家从不被问；
  窗口挂起（i915 日志里的 `Fence expiration time out`）。
- **FP64。**采样路径上有一个内核声明了 `double`；采样器的尾部现在以 float 累加
  （`-DSTRATA_SYCL_SAMPLER_FP64=1` 保留 double）。Setup 仍为 A 系列卡写那三个模拟键，因为
  其他用 double 的内核在没有它们时没有在长上下文或带视觉的情况下跑过。A750 上一次采样解码
  不带模拟键跑在 12.0 tok/s、带它们 9.8（4 个交错对的中位数）。
- **提示词 GDN 递推**在 Alchemist 上跑一个子组内核（变体 6、`STRATA_GDN_XE`）：那里默认开、
  `=0` 关、`=1` 在任何带 16 lane 子组的 Intel GPU 上开。Battlemage 上它保持关（-3.5%）。
  `STRATA_A770_GDN16=1` 让 Alchemist q4_lite 选入 register-QK 对递推（变体 8）与只读 GDN norm 解码路径；两者默认都关。
- **分组 XMX 专家启动**（`STRATA_PF_XMX=2`）是 Alchemist 上的默认：提示词路径在 XMX 单元上
  以一次融合启动解码并乘一组专家。`=0` 关掉；`=1` 先反量化、每个乘积跑一次分组 GEMM。
  Battlemage 保留较早的路径（相同内核在那里慢 7-11%）。
- **流式拷贝。**只有 USM host 内存里的专家（`--stream-experts` 镜像）被直接拷贝；其他每个
  专家都经 stager 的钉住缓冲，因为 SYCL 没有 `cudaHostRegister`、从可分页内存直接拷贝可能
  挂起提示词。`STRATA_PF_DMA_PAGEABLE=1` 恢复直接拷贝。
- 引擎退出时在 CPU 池的一个工作线程里段错误（只有 dmesg、在服务器打印 "stopped" 之后）。
  它不是 GPU 事件。

> **Measured on：**Arc A750 8 GB（i915、PCIe 4.0）、Ryzen 5 5600X（AVX2、无 AVX-512）、
> 64 GB RAM、Flash-Next IQ3_XXS、默认 flag、引擎 0.1.45.3。

| 负载 | 结果 |
| --- | --- |
| 提示词、1K / 2K / 4K / 6K token、分组 XMX 启动 | 46.4 / 83.1 / 110.4 / 114.8 tok/s（此前：35.1 / 61.7 / 79.3 / 66.3） |
| 解码 | 18.7 tok/s（分组启动未改变）；首份报告里 10-15 tok/s |
| PCIe 探针 | 10.6 GB/s |
| 分组启动对默认的质量 | 教师强制 KL 0.0002、6,006 个 token 上（默认对自己 0.0001）、首 token KL 0.0017、top-1 99.7%；HumanEval（每第 2 个、82）73、69、74；2K-6K 的 needle 9/9；8K 上下文的工具调用 agent 6/6 |

**Arc 上的 Gyro。**Gyro-S 与 Gyro-M（trellis 编码专家、[GYRO.md](GYRO.md#intel-arc-sycl)）
在 SYCL 引擎上运行。它们只在 A750 上测过。Setup 写通常的 A750 配置（32K 上下文、300 MiB
预留）而不带 `--ple-io ram`，因为 28 GB 的 n-gram 表留在 SSD 上、而专家 arena 占 24 GB RAM
（Gyro-S）。Gyro-M 在 8 GB 上需要 `--max-context 8192 --vram-reserve-mib 100 --prefill 1024`。
第二块 Arc 卡不接 Gyro 的专家（引擎拒绝并说明）。Battlemage AOT 构建带 trellis 内核编译、
没有运行过。

> **Measured on：**Arc A750（i915、8 GB）、Ryzen 5 5600X、62 GB RAM、Gyro-S、引擎版本没有
> 记录。

| 负载 | 结果 |
| --- | ---: |
| 提示词、1,406 token | 82 tok/s（反量化 + oneMKL 时 40） |
| 提示词、2,377 / 20,000 token | 102 / 195 tok/s |
| 解码、MTP 草稿 4 | 15-16 tok/s |
| 卡在缓存里的专家 | 24,576 中的 410 |
| Gyro-M、8K 上下文 | 解码 14 tok/s、提示词 62 tok/s |

解码受 CPU 池与 PCIe 链路（10.4 GB/s）约束、不受卡的内核约束。`--prefill 1024` 给解码
+13%、提示词速度 -24%；默认保持 `--prefill auto`。

### Alchemist 卡上可重复的回答（Inkling 2 Mini）

在 Arc A 系列卡（Alchemist、DG2：A380、A580、A750、A770）上，Inkling 2 Mini 引擎用来读
提示词的 Intel oneMKL 矩阵乘在运行之间给出末位差异。同一提示词发送两次，第一个回答 token
背后的数字可以在末位上不同，所以回答可能逐次运行略有变化。模型仍然正确回答：首批聊天、
32,000 token 提示词里的 needle 与 9 个并行请求在 A750 上都是对的。

要可重复的结果，把 XMX 矩阵路径关掉：

```sh
STRATA_SYCL_NO_XMX=1        # the older name INK_SYCL_NO_XMX=1 works too
```

代价是提示词读取速度：约它的 60%（A750 配 Inkling-2-Mini UD-IQ1_S 上从每秒 45 token 降到
17，四次交替运行、离散 0.1）。读出回答（解码）不变、每秒 2.1 token。默认保持 XMX 开，
因为大多数人想要速度。

Arc Pro B70（Battlemage）带 XMX 开可重复：同一 64 token 提示词的五次运行在 UD-Q4_K_XL 与
SQ-20 上给出一个结果。AMD 与 Apple Metal 也可重复。

同样在 8 GB 卡上：引擎在分配之前为你要的 `--parallel` 与 `--max-context` 规划内存，装不下
时它在启动时停下并点名装得下的最大 `--parallel`（A750 配 UD-IQ1_S 在 4,096 token：9、
不是 32）。

## Arc 上的图片

<a id="pictures-on-an-arc-2026-10-19-branch-f-021-arcvis"></a>
图片遵循每块其他卡的规则（[MODELS.md](MODELS.md#the-versions)）：图片读取器在显存低于
24 GB 时跑在 CPU 上、24 GB 起跑在卡上。`terminal/strata_control/vision_reader.py` 是那条
规则的唯一地点。在 Arc 上，图片默认开、带 CPU 读取器，B 系列卡也在内。24 GB 或更多的 Arc
也保留 CPU 读取器；`--vision gpu` 要 GPU 读取器。

- **CPU 读取器：**`strata-vision`（Strata 自己的读取器）。Setup 把它编译进 `engine-sycl/`，
  服务器在 host 上运行它，容器里的引擎从 host 的 `/dev/shm` 读嵌入，`strata-sycl.sh` 共享它
  （`STRATA_SYCL_SHM=0` 保留一个私有的）。
- **SYCL 读取器：**`strata-vision-sycl`，同一程序跑在 llama.cpp 的 SYCL 后端上。
  `setup --backend sycl --vision gpu` 在装了 oneAPI 编译器（`icx`、`icpx`、
  `intel-oneapi-mkl-devel`）时在 host 上编译它；否则 setup 说明并保留 CPU 读取器。它需要
  PC 的 oneAPI 运行时、不是容器的。它不起动时，服务器带一行日志回退到 CPU 读取器。它占
  专家要用的显存，这就是规则只把它给 24 GB 卡的原因。没有人在 24 GB 或更大的卡上运行过
  它。
- **主 `strata` 路线上的 Qwen4-35B-A3B 层级（0.2.32、单一引擎）。**Intel Arc 卡上的每个 Compact / Balanced / Ultra 层级都跑在主 `strata` 上；SYCL 包不再带 `strata-q4-lite`
  （所有者决定，2026-12-14）。q4_lite 引擎包（组件 `strata-q4-lite`）把上面的 CPU 读取器 `strata-vision` 放在 `strata` 旁边，它的 manifest 声明能力词 `strata_vision`。
  读图默认开：运行配置的 `vision` 节起动 `strata-vision`（CPU、无 `--gpu`、每张图最多 1024 个图片 token，与 CUDA 主路线一样；保留的 `--vision-tokens` 值获胜），`strata --vision`
  像 CUDA 引擎那样取它的嵌入。旧包（0.1.79、0.1.80）不声明那个词、也不带读取器：层级在主路线上图片关着跑，直到引擎更新；带图片的已保存 q4-lite 配置会转到主路线且不带图片（说明一次）。
  Control 依据已安装引擎的 manifest（`qwen4_family.main_route_reads_pictures`）决定，从不只看表。
- **Battlemage 上的已知风险。**Arc Pro B70 上的第一张图片（引擎 0.1.45、IQ3_S、CPU 读取器）
  记录了一次 xe 引擎复位（ccs + bcs）与 `Fault response: Unsuccessful -EINVAL`，请求以 503
  结束。此后再没有人看过它。Setup 与 `strata launch` 打印一行简单说明：这块卡对 Strata 是
  新的、以及如何报告问题。`--vision no`（setup）或 `--vision off`（`strata launch`）把图片
  关掉。

> **Measured on：**Arc A750（8 GB）、IQ3_XXS、8K 上下文、JIT 构建、448x448 图片。

| 读取器 | 每张图片时间 |
| --- | ---: |
| CPU（`strata-vision`） | 1.73 秒 |
| SYCL（`strata-vision-sycl`），在编译内核的 30 秒首次启动之后 | 0.16 秒 |

嵌入与 CPU 读取器的匹配（8 张图片上余弦 0.9959 到 0.9999）。一张测试图片（红圆、蓝方、
"STRATA 42" 字样）被两个读取器 10 中 10 正确回答；一个请求里两张图片、留在第二轮历史里的
一张图片、以及图片之后的文本请求都回答了，内核日志里没有 GPU 故障。

## SYCL 移植（`sycl/`）

**布局。**`engine/sycl/src` 与 `engine/sycl/include` 镜像这棵树、只放移植改动的文件；
`engine/sycl/CMakeLists.txt` 从原位置取其他每个源文件。`sycl/include/dpct/` 是随包携带的
SYCLomatic 助手库。

**Battlemage GDN prefill。**在 Level Zero Battlemage 上，128 宽、16 个 key 头与 48 个 value
头的 GDN 递推把来自 128 个 token 的相继输入配对。从 512 行起，符合条件的 GDN 层还在四个
token 间共享投影权重、把卷积与 Q/K 归一化融合、并把残差写回与 RMSNorm 合并。投影需要 48
个输出、2,560 个输入列、输出 stride 96 与四的倍数行。残差使用对齐的 FP32 缓冲与受支持的
四流 BF16 布局。其他形状保留它们的普通路径。显式的 `STRATA_GDN_CONV_SERIAL` 与
`STRATA_GDN_CONVL2` 设置对卷积优先。下面的递推覆盖只控制递推。

**它是怎么做出来的，好让它能重做。**

1. `engine/sycl/tools/Dockerfile` 是开发镜像：llama.cpp 的 SYCL 镜像加 SYCLomatic
   （`dpct` 2025.3）、ninja，以及 `engine/sycl/tools/get-cuda-headers.sh` 从 NVIDIA 的 pip
   wheel 拉取的 CUDA 12.8 头文件（dpct 解析 CUDA；它需要头文件、不是工具包）。
2. `engine/sycl/tools/migrate.sh` 为触及 CUDA 的翻译单元写一个编译数据库并在它们上运行
   dpct。
3. `engine/sycl/tools/fixups.py` 修 dpct 弄错的东西，作为带每项理由的幂等脚本。例子：CUDA
   的空流变成默认流（每个流 cast 都经 `strata::q_of()`）、失去含义的 `__ldg` 与
   `__fadd_rn` 翻译、作为普通 `static const` 数组的 ggml 查找表。
4. `engine/sycl/tools/build.sh` 在镜像里用 icpx 配置并构建。两个编译器 flag 是承重的：
   `-fp-model=precise`（icpx 默认一个快速模型）与设备编译器的
   `-cl-fp32-correctly-rounded-divide-sqrt`。Arc 的 fp32 除法默认不是正确舍入的，而 Strata
   的量化器经 `amax / 127` 对 ggml 逐字节相同。

**移植必须做对的事。**

- host 映射 flag：`volatile` 设备加载在 Intel 上不绕过缓存；系统范围原子会。内核期间的
  host 到 device 可见性仍不可靠，这就是全常驻路径改为等窗口。
- 32 lane 子组（`-fsycl-default-sub-group-size=32`）：内核是为 warp 写的。
- 同步拷贝：`cudaMemcpy` 阻塞，dpct 的默认队列 `memcpy` 没有等。
- Stager 与 PLE 等待：Level Zero v2 适配器下没有 host 线程等队列事件；复制队列把一个序号
  写进页锁定 host 内存、stager 轮询它。
- 剖析：`engine/sycl/tools/Dockerfile.unitrace` 带 Intel 的 unitrace 构建开发镜像；引擎周围
  的 `unitrace -d` 加 `sycl/rank_kernels.py` 给出每内核的设备时间。

**跟上上游。**一次上游 `main` 的合并把 `sycl/` 里的副本留在上游触及它们镜像的文件之后。
它们经重新迁移刷新：

1. 合并上游。共享文件不应冲突。检查 `engine/sycl/setup_intel.py --check` 与
   `engine/sycl/serve/server_intel.py --engine mock` 对着新的 `setup.py` 与 `server.py` 仍能
   运行。
2. 用 `migrate.sh` 把旧上游树迁移进 `sycl-base`、合并后的树迁移进 `sycl-new`。
3. 在两者上运行 `engine/sycl/tools/normalize.sh <dir> <commit>`（dpct 的文件名、未改动的
   文件、消息序列号，然后 `fixups.py`）。
4. 对每个两边都在的文件：`git merge-file sycl/F sycl-base/F sycl-new/F`。dpct 从未产出的
   拷贝（`verify.cpp`、`mtp.cpp`、`remote_experts.cpp`）手工取上游的 diff；新的一致性测试
   拷进来并列在 `engine/sycl/CMakeLists.txt` 里。
5. 上游改了模式的 fixup 显示为编译错误；扩展 fixup、重跑、重建。运行一次符号审计（前后
   数移植的特征标识符）。

`engine/sycl/tools/merge_upstream.py` 以上游之前的同样方式移植开放的上游 PR。

**没有移植的。**三个内核带内联 PTX（`mma.sync`、`ldmatrix`、`cp.async`）：`qsa_prompt_attn`、
`qsa_select` 的块分数与 `native_qsa_score`。SYCL 构建取 CUDA 构建在 sm_80 以下用的"较旧
卡"回退。`qsa_prompt_attn` 也有一个 XMX 版本（`STRATA_PROMPT_ATTN_XMX=1`），它正确但比
回退慢。ggml MMQ prefill 路径（`moe_mmq.cu`）不构建。`--peer-device`（第二块 GPU 作专家
缓存层）是 stub 并带着一条消息拒绝。sm_90 的 thread-block-cluster 采样器与 QSA top-k 没有
SYCL 对应物。llama.cpp 配置上的图片没有接线；在 SYCL 移植上有（[图片](#arc-上的图片)）。

## Qwen4-35B-A3B GGUF on Battlemage

当两者都放得下一块 Battlemage GPU 时，引擎可以把整个专家缓存保持常驻并使用自有的提示词缓冲。显式的
`--prefill-borrow` 与 `--no-prefill-borrow` 仍然可用。常驻内核组需要单独的提示词缓冲与单个请求槽。

| 设置 | 效果 |
|---|---|
| `STRATA_SYCL_QWEN4_VERIFY=0` | 关掉常驻 Qwen4 内核组。 |
| `STRATA_SYCL_QWEN4_EXPERTS=0` | 关掉常驻 Qwen4 专家反量化路径。 |
| `STRATA_SYCL_QWEN4_IQ4=0` | 关掉常驻 IQ4_XS 专家特化。 |
| `STRATA_SYCL_QWEN4_MOE_DOWN=0` | 关掉融合路由器规划、常驻 Q8_0 共享投影与有序融合合并。 |

Qwen4 常驻 MoE 默认为量化一次并使用紧凑常驻计划。`STRATA_VERIFY_QDEDUP` 覆盖激活去重。设
`STRATA_RESIDENT_PLAN_COMPACT=1` 选择无融合路由的紧凑规划器。设为 `0` 选择无融合路由的全尺寸规划器。

## Battlemage 上的路由专家 prefill

SYCL 引擎在 Level Zero Battlemage GPU 上、请求符合条件时自动选择这些路径。

| 设置 | 自动行为与如何关掉 |
| --- | --- |
| `STRATA_SYCL_BMG_ROUTED_EXPERTS` | 分组路由行、反量化与专家投影。可用时，TLA 内核融合 gate/up 与 SwiGLU、或直接从打包的专家权重投影。设为 `0` 使用先前的专家路径并关掉窗口。 |
| `STRATA_SYCL_BMG_EXPERT_WINDOW` | 路由专家与 TLA 专家构建启用时，在相邻的合格块间共享压缩权重。设为 `0` 一次处理一个块、同时保留合格的分组投影。checkpoint 可以拆分窗口。设 `STRATA_TRACE=1` 记录实际块长度。 |
| `STRATA_BMG_GGUF_FUSED_GU` | 全部 Qwen4-35B-A3B GGUF 专家常驻时，分组 INT8 路径在平均每专家达到 33 个路由行时自动为 IQ4_XS 或 Q4_K 投影融合 gate/up、SwiGLU 与 hidden 量化。设为 `0` 分开执行这些步骤。 |
| `STRATA_BMG_GGUF_KQ_PANELS` | 全部 Qwen4-35B-A3B GGUF 专家常驻且 TLA 专家内核启用时，oneMKL 路径自动以最多 128 行的面板读取打包的 Q2_K 或 Q3_K gate/up 权重配 IQ4_XS 或 Q4_K down。设为 `0` 使用原始 oneMKL 路径。 |

一次单独的未批处理运行可以选中一块 Battlemage GPU，即使其他 GPU 可见。配对遍历要求 48 个
原生专家层、512 个专家 top-10 路由、2,560 个输入列、640 个前馈列与 8,192 token 的块计划。
它服务一个专家缓存不持有全部专家的流式模型。合格的层用 IQ2_XXS、IQ2_S 或 IQ1_M gate/up 与
Q2_0 down。第二个块至少需要 4,096 行。更短的尾部单独运行。

对带 Level Zero 的便携或 Battlemage AOT 构建，`-DSTRATA_SYCL_TLA_EXPERT_GU=AUTO`（默认）
用 `STRATA_SYCL_TLA_DIR` 或 `engine/third_party/sycl-tla` 的本地 sycl-tla 头文件。用 `ON`
在配置时要求内核、用 `OFF` 即使头文件存在也省略它们。这个构建选项与提示词注意力无关。
合并 gate/up 与 down GEMM 的行数规则已用 icpx 2026.1.1 与 oneMKL 2026.1.0 检查。更改
oneMKL 时，对已安装的库重跑 oneMKL 的 split/merged、direct 与 gate/up 字节一致性测试，并
把窗口化生成与未修改的引擎检查。

配对遍历可以借更少的专家缓存槽。要完整的 host 镜像覆盖，把 `STRATA_LEND_MIRROR` 设为覆盖
启动时报出的借用。

## 开关参考

都是引擎的环境变量。放进配置的 `"env"` 块。默认值对当前引擎。

| 开关 | 默认 | 作用 |
| --- | --- | --- |
| `STRATA_VERIFY_NO_HOST` | 1（`strata-sycl.sh`）；`i915` 上 0 | 见上 |
| `STRATA_MIRROR_MIB` | 空闲 RAM 减 4 GiB。集成 GPU 上：`--expert-cache auto` 时无、给定缓存大小时为池的其余减 `--vram-reserve-mib` | 没有显存槽的专家的钉住 host 镜像大小。在不会用到镜像的层拆分上设 `0`。 |
| `STRATA_UMA` | 来自设备 | `1` / `0`：把 GPU 规划为共享系统 RAM 的（集成 GPU）或一块卡。Linux。见 [INTEL_ARC.md](INTEL_ARC.md#integrated-arc-gpus-lunar-lake-xe2-and-panther-lake-xe3) |
| `STRATA_UMA_HEADROOM_GIB` | 6 | 在这样的 GPU 上，引擎定缓存大小时留出的空闲 RAM GiB |
| `STRATA_PF_XMX` | Alchemist 上 2 | 分组 XMX 专家启动；`0` 关、`1` 先反量化 |
| `STRATA_PF_KQ_GROUP` | 对 Battlemage 上没有 oneMKL 的构建（Windows 包）中的 kquants（GSQ-RCO-Q3_K_XXS / Q3_K / Q3_K_XL / Q4_K_S）开；oneMKL 构建中关 | 把它们的 Q2_K / Q3_K / Q2_0 专家层放到分组 XMX GEMM 上而不是一次一个专家（B70：提示词 x1.07 到 x2.5，输出相同）。`0` 关、`1` 开（在 oneMKL 构建里也可，未在那里测量）。只有这四个构建有这种层；`STRATA_PF_XMX` 设不设自行决定 |
| `STRATA_SYCL_NO_XMX` | 关（XMX 开） | Inkling 2 Mini 引擎：`1` 关掉 oneMKL XMX 矩阵路径。在 Alchemist 卡上这让提示词读取在运行之间可重复，约为提示词速度的 60%（[上文](#alchemist-卡上可重复的回答inkling-2-mini)）。`INK_SYCL_NO_XMX=1` 是旧名字 |
| `STRATA_GDN_XE` | Alchemist 上开 | 子组 GDN 递推 |
| `STRATA_SYCL_GDN_PREFILL_REG_QK` | Level Zero Battlemage 上对 128 宽、16 key/48 value 头的递推在 128 或更多 token 时自动开 | 把两个相继输入载入子组寄存器并按 token 顺序更新 FP32 状态。未设启用自动选择。以 `1` 开头的值在受支持的输入上请求寄存器内核。其他显式值，包括 `0`、空字符串、`on` 与 `true`，选择原来的列内核。 |
| `STRATA_COPY_ENGINE` | Battlemage 上开 | 复制引擎上的专家拷贝 |
| `STRATA_INTEL_GEN` | 来自设备 | `battlemage`、`alchemist` 或 `unknown`：GPU 得到其内核与默认值的世代。Xe3 GPU（Panther Lake：Arc B390）归入 Battlemage；`unknown` 给它通用内核。 |
| `STRATA_PREFILL_MMQ` | Battlemage 上 `auto` | 融合 int8 提示词专家 |
| `STRATA_PREFILL_STREAM_ALL` | 显存持有超过 90% 的（层，专家）对时开 | 逐层拷贝缓存不持有的每个专家；`=0` / `=1` 强制 |
| `STRATA_PREFILL_FIRST` | 缓存持有每个专家时 256、否则 0 | 短的开头提示词块里的 token 数 |
| `STRATA_LEND_MIRROR` | 开；集成 GPU 上关，那里自动缓存也为它需要 `STRATA_MIRROR_MIB` | 镜像缓存槽最后 10% 的专家；`=0` 关、`=N` 最后 N 个槽 |
| `STRATA_VERIFY_LEAN` | 开 | 没有未应答节点的解码图；`=0` 关 |
| `STRATA_FILL_SERIAL=1` | 关 | 旧的串行专家缓存填充（流水线填充是默认） |
| `STRATA_MMVQ_A2=0`、`STRATA_MMVQ_WIDE_32=0` | 开 | 恢复较早的 matvec 内核 |
| `STRATA_MMVQ_LARGE_GRF` | Arc A 系列上开 | 2-8 列宽内核的每线程 256 寄存器 |
| `STRATA_Q6_PLANAR` | 开 | Q6_K 输出头与 MTP 头作为平面（相同字节） |
| `STRATA_ATTN_RS` | 2 | QSA 提示词注意力概率布局（逐位相同的变体） |
| `STRATA_IQ3S_WIDE=1` | 关 | 稠密 IQ3_S 矩阵的宽内核：在一块 B70 上中性（解码 -0.3%）、作者报两块卡上有收益 |
| `STRATA_EXPERT_SPLIT=1` | 关 | 上游的 i-quant 多内核（这里解码 -11 到 -16%） |
| `STRATA_PROMPT_ATTN_XMX=1` | 关 | joint_matrix 提示词注意力（B70 上提示词 -24% 到 -27%） |
| `STRATA_SYCL_GEMM_STAGE=1` | Battlemage 上关 | 暂存超过 4 GiB 的 GEMM 操作数 |
| `STRATA_I8_NO_ESIMD` | 不适用 | 编译期：int8 ESIMD 内核的 stub（为没有它们的设备设） |
| `STRATA_DBG_NAN=1` | 关 | 报告非有限值，包括专家的 FP16 输入 |

## History / older measurements

较早引擎的有日期结果。它们展示数字如何移动、不是指令。原始工作日志的叙述（调试故事、
逐次合并笔记、计划项列表）被丢弃；数字与其标签保留。

> **Measured on：**Arc Pro B70 32 GB（xe）、PCIe 3.0 x8、Ubuntu 24.04、Coder IQ1_M、32K
> 上下文、INT8 KV、SYCL 移植、引擎 0.1.31-sycl（2026-10-01），对 llama.cpp SYCL
> （2026-09-29、q8_0 KV）。

| | NVIDIA（RTX 5070、Strata） | Intel Arc、SYCL 移植 | Intel Arc、llama.cpp |
| --- | --- | --- | --- |
| 解码、Coder IQ1_M | 44-51 tok/s | 78.2 tok/s（19 token 提示词）、75.7（2,184 token 提示词）；经 API 48-72 | 23-25 tok/s |
| 提示词 | 约 1,870 tok/s | 2,184 token 时 790 tok/s、40K 时 1,117、128K 时 888、256K 时 757 | 约 150 tok/s（105K 时 424） |
| 专家 | 在 RAM、热的在卡上 | 全部 12,288 在显存（`--stream-experts`）、约 1.9 GB 显存空闲 | 分片 1 的全部在卡上 |
| 加载时间 | | 约 26 秒到首 token（流水线填充前 82 秒） | 约 100 秒 |

**B70 上的解码、Coder IQ1_M（19 token 提示词、256 个贪心 token）、按改动。**每步单独测量、
输出 token 相同、除非另注。

| 改动 | 解码 |
| --- | ---: |
| 第一个能工作的引擎（仅 suffix drafter、`--spec 2`） | 20.2-20.8 tok/s |
| 带基础 checkpoint 的 MTP 草稿层（`--spec 4 --mtp`、81-87% 接受） | 42.7-45.3 tok/s |
| 0.1.25-0.1.27 合并之后 | 46.5 |
| drafter 在自己的队列上运行时 commit graph 保持运行 | 49.8 |
| Q6_K 对齐修复（一个 Q6_K 块是 210 字节；两个对齐的 16 字节加载） | 53.9-54 |
| `resident_plan` 并行分组 | 57.1 |
| GR down 内核直接读激活 | 58.7 |
| Q4_K、Q5_K、IQ4_XS 的宽 16 字节加载内核 | 62.6 |
| Q8_0 与 IQ4_NL 的宽内核；Q6_K 激活加载对齐 | 65.6 |
| GR down 投影按列切片 | 70.6 |
| IQ4_NL 专家点积、码本在寄存器 | 76.1 |
| GR norm 每 (token, stream)；IQ3 gate/up 点积中对齐的权重加载 | 77.9（token 146 之后输出不同） |

提示词、同卡、2,184 token 提示词：从 560 tok/s（第一个引擎）到反量化向量存储后 792 tok/s
（每专家 0.085 到 0.030 ms）、短的第一个提示词块（711 到 765 tok/s）、每内核一个设备模块
与 64 线程的 PLE 读取器（该提示词的行 466 到 330 ms）。2,184 token 的草稿扫描：`--spec 4`
41.6-43.5 tok/s、`--spec 2` 33.6、`--spec 6` 35-37。解码取决于文本：代码上 45-51 tok/s
（77-85% 草稿接受）、散文上 30-39（55-72%）。

**B70 上的 Flash-Next IQ2_XS（原始模型、24,576 个专家中 18,329 在显存、6,247 在钉住镜像）。**
解码 19 token 提示词 50.8 tok/s、2,184 token 后 60.6，提示词 549 tok/s（0.1.31）；0.1.31
合并后 58.6 / 64.2。一次强制测试（`--expert-cache 8000`、1,879 个专家在显存外）在 host 镜像
存在后把解码从 2.6 带到 40.9 tok/s（满缓存 43.3）。

**长提示词。**80,000 token 在 `--max-context 81920 --kv int8 --vram-reserve-mib 2048
--prefill 4096` 带槽借用：75 秒（1,062 tok/s）、之后解码 35-40 tok/s；不带借用时提示词之后
解码跑在 2 tok/s。128K int8 带 KV 流式：仅路由 897 tok/s 对 stream-all 遍历 920；40K
1,106 对 1,160；128K k8v4 1,006 对 1,041；256K 760 对 780（0.1.38）。40K 的提示词时间
（GPU 时间线）：专家反量化 15.7%、专家 GEMM 23.4%、提示词注意力 19.2%、host 分组 6.5%、
QSA select 6.8%、DeltaNet 5.8%。

**llama.cpp 上的上下文尺寸（2026-09-29、Coder IQ1_M、q8_0 KV、32 GB 卡）。**每 token 约
20 KiB 的 KV。

| 上下文 | 显存占用 | 状态 |
| --- | ---: | --- |
| 32,768 | 28.4 GB | 测过、默认 |
| 65,536 | 29.0 GB | 能加载 |
| 131,072 | 30.3 GB | 实际上限：104,798 token 提示词以 424 tok/s 在 247 秒读完 |
| 262,144 | 约 32.6 GB | 装不下；请求它把主机拖垮 |

**加载时间。**专家缓存填充变成了一个流水线（至多 8 线程按文件顺序读入 64 个页锁定批次、
拷贝重叠）：Coder 23.4 GiB 的冷填充从 76.2 秒到 18.8 秒（0.33 到 1.34 GB/s）、整个启动从
82 秒到 26 秒、IQ2_XS 从 120 秒到 41 秒。

**提前移植的上游 PR（0.1.35）。**

| PR | 什么 | 在 B70 上 |
| --- | --- | --- |
| #385 | Stager：一代中缓冲的第一个作业等前一个 DMA | 竞态修复、输出相同 |
| #463 | 解码在读 resident 表前等一次自适应 swap | 确定性修复 |
| #453 | drafter 的批量 K/V 在 KV 流式环上 | 128K int8：提示词 888 到 895 tok/s、解码 66.6 到 67.0 |
| #374 | 第一块的 PLE 行在层 0 旁边读 | 2,184 token 提示词 784 到 825 tok/s 的一部分 |
| #363 | PCIe 专家调用：组 stride、融合 SwiGLU + q8_1 | IQ2_XS 解码 +1.7% |
| #407 | `--adapt-tuned`（选择性开启） | 中性 |
| #413 | 每 key 头的 DeltaNet 递推 | 提示词慢 8%：关（`STRATA_GDN_KEYHEAD=1`） |

**Alchemist 提示词 GDN 内核（Arc A770 16 GB、xe、oneAPI 2026.1 JIT、2026-10-13）。**
`gdn_parity --prefill-tokens 8192` 51.0 到 24.5 ms；32,768 token 204-236 到 110-113 ms。
端到端、Coder IQ1_M、`--max-context 131072 --kv int8 --kv-resident 20480
--vram-reserve-mib 1200 --resident-experts`：提示词 8K 上 386 到 396-407 tok/s、32K 上
478-480 到 511-518。检查另一块 Intel 卡：`STRATA_GDN_XE=1 ./gdn_parity --selftest
--prefill-only`。

**Q6_K 解码内核（0.1.45、#2340、#2207）。**B70、`mmvq_bench` Q6_K 2560x10240、1 列 44.7 到
26.5 us、4 列 64.5 到 46.2；A750 4 列 251 到 102 us。B70 上端到端（IQ3_S、5 个交错对、回答
相同）：故事提示词解码 32.24 到 33.37 tok/s（+3.5%）、4K 提示词后 39.11 到 40.77（+4.2%）。

**融合 int8 专家提示词路径（B70、IQ3_S、32K 配置、固定 flag、5 个交错轮）。**1,024 token：
默认 645.8、`=1` 775.4（+20%）、`auto` 783.5（+21%）。4,095 token：1,257.0、1,413.8
（+12.5%）、1,407.7（+12.0%）。每专家超过约 130 行（8,192 token 或更大的块）时 int8 链停止
获胜（194 行时 1.03x 对 60 行时的 1.4-1.9x）。

**B70 上其他提示词路径试验（4,095 token IQ3_S 提示词、tok/s）。**

| 改动 | 结果 |
| --- | --- |
| Battlemage 上 `STRATA_GDN_XE=1` | 1,251 到 1,207（-3.5%） |
| `STRATA_PROMPT_ATTN_XMX=1` / `=32` | 1,258 到 952 / 913 |
| `STRATA_ATTN_RS=2`（现为默认） | 1,254 到 1,265（+0.9%） |
| `STRATA_ATTN_RS=1` | 1,254 到 1,236（-1.5%） |
| 24 或 32 的 int8 专家组 | 无效果 |
| Battlemage 上的分组 XMX 专家 GEMM（`STRATA_PF_XMX=1/2`） | 慢 11-15% |
| 设备计划中 miss-first / hit-first 组顺序 | -3% / -7% |

**经 OpenAI API、采样（0.1.31-sycl 时代）。**第一轮解码 36 tok/s、追问 33，对同卡上
llama.cpp 的 24-26。"Paris" 的 logprobs（IQ2_XS）-0.0019（p 0.998）。

**测试（0.1.x 移植）。**B70 上 22 个内核一致性测试中 19 个逐字节通过或在容差内；其余需要
模型夹具或 tensor-core 内核。剩下的一致性差距：`s2_expert_grouped_parity`（s2 路径）、
`kv_hybrid_parity` 在 XMX 内核上的最后一步、`ple_parity` 与 `native_expert_parity` 需要
模型文件。

**如果你看到症状值得知道的已修复 bug**（很早以前修了；列出症状是为了搜索能找到这一行）。
`--stream-experts` 对跨过分片边界的层读了错误的分片（层 13 起 NaN logits、Swift 1.5）。
IQ2_XS 乘积是垃圾，因为一个 SYCL 编译器不遵守的类型双关。借用缓存槽的提示词在第一个块
挂起（Level Zero v2 下的 stager 死锁）。A750 上 2,744 token 的提示词挂起（从可分页内存
直接拷贝；回归测试 `engine/sycl/tools/test_prompt_deadlock.sh`）。启动后的第一个请求在
`i915` 上返回 token 0，当时自旋上限太短。A770 JIT 构建误读了分配中超过 4 GiB 的内存。
xe 驱动在一个 22 GiB arena 中混叠了页（层 4 处 NaN）。

### Battlemage 的混合 IQ3 解码内核（PR #4185）

打包 Q2 / IQ4 lookup / IQ3_S 符号算术（构建选项）与十四个解码控制。在两块 Arc Pro B65 上
测得（Qwen3.8-Flash-Next GSQ-RCO IQ3_S、全部专家常驻、层拆分、`--spec 2 --pipeline-windows 2`、
int8 KV、AOT bmg-g31）：对没有它们的构建，4K 提示词解码 +9.7%、自由形式回答 +11.1%，生成的
token 相同、logprobs 到小数点后六位相同。提示词速度不变。

* `STRATA_SYCL_IQ_DECODE_FAST`（CMake、默认 ON；`engine/sycl/tools/build.sh` 与
  `tools/packaging/build_sycl_linux.sh` 用 `IQ_DECODE_FAST=OFF`）：整数算术、与它替代的
  helper 结果相同。它是增益的最大部分（单独 +5.9%）。
* 运行时控制。未设：Battlemage 设备上开、其他所有设备关（Arc A 系列保留较早的内核）。
  `STRATA_<name>=0` 关掉一个控制、`=1` 无论设备都打开。改一个之后重启。

| 运行时控制 | 默认开（Battlemage） | 所选工作 |
|---|---|---|
| `STRATA_MMVQ_SHAPE_RPW` | 是 | 有界 Q4_K/Q5_K 投影形状的行复用 |
| `STRATA_IQ3S_GU_ROW_REUSE` | 是 | 跨两行复用 IQ3_S gate/up 行输入 |
| `STRATA_IQ2S_GU_ROW_REUSE` | 是 | IQ2_S 的相同做法 |
| `STRATA_IQ3XXS_GU_ROW_REUSE` | 是 | IQ3_XXS 的相同做法 |
| `STRATA_GR_LO_REUSE` | 是 | 在支持的布局上复用 hyper-connection 低秩 SiLU 输出 |
| `STRATA_ATTN_MERGE_ACTIVE` | 是 | 在有界批量 QSA 解码中只合并活动的块 |
| `STRATA_IQ3S_GU_SLM` | 否 | 暂存原生 IQ3_S gate/up 激活（IQ3_S 行复用开着时不可达） |
| `STRATA_IQ4NL_DOWN_SLM` | 否 | 暂存原生 IQ4_NL down 激活 |
| `STRATA_EXPERT_ROW_E3` | 否 | IQ2_S / IQ3_XXS 行复用路径中的三项尾部 |
| `STRATA_RESIDENT_PLAN_COMPACT` | 否；Battlemage 上 Qwen4 常驻服务时为是 | 按条目数定常驻路由 work-group 的大小 |
| `STRATA_GR_CACHED_NORM` | 否 | 在支持的布局上复用 hyper-connection 归一化输入 |
| `STRATA_GR_REDUCE_ILP` | 否 | 在 cached-lo hyper-connection reduce 中让部分加载保持在途 |
| `STRATA_Q6_SHAPE_GRF` | 否 | 有界 Q6_K 投影形状用大 GRF |
| `STRATA_GDN_QK_REG` | 否 | 受支持 Battlemage GDN 几何的寄存器广播 QK |

八个取"否"的控制在该配置上测得中性或略慢（一次内部测量；单控制表未发布）；它们保留可用，
供其他模型与卡使用。不支持的布局保留它们现有路径。显式投影覆盖优先于形状选择。

### 选择性开启的 SYCL 提示词、解码与流式开关

下面每个优化开关都**默认关**，因此除非显式请求，现有单卡与多卡行为不变：

| 开关 | 默认 | 用途 |
|---|---|---|
| `STRATA_SYCL_TLA_ATTN=1` | 关 | 随 `third_party/sycl-tla` 构建时、INT8 KV 的 Battlemage FP32 TLA 稀疏提示词注意力（`cap=2051`） |
| `STRATA_SELECT_XMX=1` | 关 | 提示词稀疏选择中的 XMX `joint_matrix` QSA 块分数 GEMM |
| `STRATA_PROMPT_ATTN_UNION=1` | 关 | Battlemage 上 8-query selection-union XMX 提示词注意力 |
| `STRATA_SYCL_IQ2_XXS_I8=1` | 关 | `IQ2_XXS` 的实验性融合 ESIMD INT8 DPAS 提示词专家 gate/up 路径 |
| `STRATA_MMVQ_KREG=1` | 关 | 稠密 `native_mmvq` 投影中寄存器缓存的激活瓦片 |
| `STRATA_IQ_DECODE_FAST=1` | 关 | 分组专家解码中逐位相同的打包 lookup/符号 IQ 表解码（`STRATA_IQ_DECODE_FAST_FMTS` 过滤 GGUF 类型） |
| `STRATA_BATCH_QSA_ATTN=1` | 关 | 跨验证窗口行的批量多查询 QSA 解码注意力 |
| `STRATA_QSA_TOPK_SCAN=1` | 关 | 解码验证窗口中并行子组扫描的 QSA top-k cell 选择 |
| `STRATA_QSA_SCORES_TRANSPOSED=1` | 关 | QSA 解码验证窗口中转置的 indexer 块分数布局（`STRATA_ATTN_MERGE_ACTIVE=1` 只合并活动块） |
| `STRATA_HC_Q8=1` | 关（SYCL） | 解码中直接读 GGUF `Q8_0` hyper-connection down/up/inject 投影 |
| `STRATA_GR_FUSED=1` | 关 | `fused_gr` 中融合的 hyper-connection RMSNorm + 投影读取内核 |
| `STRATA_PF_BATCH_COPY=1` | 关 | 把相邻的 prefill 环专家上传合并为批量 host 到 device DMA 拷贝 |
| `STRATA_ARENA_COPY_REGISTER=1` | 关 | 专家缓存填充期间用 Level Zero 注册 host 专家 arena 块 |
| `STRATA_AUX_CPUS=<list>` | 未设 | 把非计算 helper 线程（以及 `STRATA_AUX_STAGER=1` 的 prefill stager worker）钉到专用逻辑 CPU（`--aux-cpus`） |
| `STRATA_MIRROR_DROP_CACHE=before` | 未设 | Linux 上 host 镜像分配前经 `posix_fadvise(POSIX_FADV_DONTNEED)` 丢弃 GGUF 页缓存 |
| `STRATA_MIRROR_STATS=1\|2` | 关 | 计数每层验证窗口专家命中（显存对钉住镜像对未命中；`=2` 打印每层） |

回滚与平台安全开关：

- `STRATA_WIN_L0_DIRECT_COPY=0` 关掉 Windows 直接 Level Zero 立即拷贝命令列表路径
  （`zeCommandListAppendMemoryCopy`），它绕过 `urEnqueueUSMMemcpy` 的每调用 host 句柄泄漏
  （#6162）。
- `STRATA_OWNED_PRICE=0` 把启动时 `--no-prefill-borrow` 的显存定价从精确的
  `Prefill::bytes_needed_owned` 退回较早的线性公式（#6743）。
- `STRATA_SYCL_NO_GRAPH=1` 强制验证窗口的 eager 执行、不用 SYCL `command_graph` 捕获/重放
  （#5505）。
- `STRATA_ALCHEMIST_MIRROR=1` 在 Arc A 系列（`i915`）上选择性开启 `--stream-experts` 下的
  钉住 host 镜像流式。
- `STRATA_UMA_PREFILL_BORROW=1` 在集成 Intel Arc UMA GPU 上重新开启 prefill 缓存槽借用
  （默认关，好让 UMA 系统使用精确的自有 prefill 缓冲、#4712）。
- `STRATA_SYCL_FREE_MIB=<N>` 为预算测试覆盖报告的空闲设备显存（MiB）。

### 两块卡一起计算每层的专家：`--expert-parallel-device`

`--expert-parallel-device N` 让卡 `0` 与卡 `N`（`N >= 1`）以专家并行模式运行、而不是层拆分。
卡 `0` 运行每层的注意力/GDN 与共享专家，卡 `N` 持有卡 `0` 不持有的专家；对每一层两块卡经
Level Zero IPC 区域（`ep_mem.hpp`）同时计算它们自己的路由专家，卡 `0` 以与单卡解码相同的方式
合并各行：

- 每层的专家按最热优先以均衡的 `0,1 / 1,0` 蛇形顺序发牌，好让两块卡服务相等的路由流量份额。
- 需要 `--stream-experts`、每个专家常驻在两块卡的显存之一；与 `--layer-split`、
  `--peer-device` 与 `--pipeline-windows` 互斥。在 `server_intel.py` 里，`"gpu": [0, 1]` 配
  `"args"` 里的 `"--expert-parallel-device", "1"` 抑制自动 `--layer-split` 注入。
- 提示词块也在卡 `N` 上经它的 FP16 专家路径计算卡 `N` 的专家（`STRATA_EP_PREFILL=0` 关掉
  peer 提示词执行；`STRATA_EP_MIRROR=1` 把 peer 持有的专家镜像到卡 `0` 的钉住 RAM）。
- **选择性开启的提示词行归约：**`STRATA_EP_PREFILL_REDUCE=1` 在返回前于卡 `N` 上把 peer 持有
  的路由专家输出归约成每 token 一个 FP32 行（改变 FP32 加法顺序）；加上
  `STRATA_EP_PREFILL_PUSH=1` 把归约的和经系统范围 release fence 直接推进卡 `0` 的 IPC 区域
  （与单独 `STRATA_EP_PREFILL_REDUCE=1` 逐位相同）。
- **诊断检查：**`STRATA_EP_VERIFY=1`（配 `STRATA_EP_MIRROR=1`）也在卡 `0` 上计算每一行并
  逐字比较卡 `N` 的行；`STRATA_EP_SELF=1` 只在卡 `0` 的行上运行窗口；`STRATA_EP_SPIN_MAX`
  设定卡间等待的自旋上限（默认 `2000000`）。
- **其他选择性开启的两 GPU 开关：**在两 GPU `--layer-split` 上，`STRATA_PW_WITH_BATCH=1`
  让 `--pipeline-windows` 与 `--batch` 一起保持活跃，`--batch-mtp`（`STRATA_BATCH_MTP=1`）
  跨拆分每批槽运行一个 MTP 草稿。在 `strata-hy4`（`engine/src/hy4flash/sycl`）上，
  `STRATA_HY4_PEER_XMX=1` 异步重叠双 GPU peer MoE prefill 与 SG16 XMX 解码。