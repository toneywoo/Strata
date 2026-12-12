# NVIDIA DGX Spark 上的 Strata (Linux, ARM64)

> 译自 [docs/DGX_SPARK_LINUX.md](../docs/DGX_SPARK_LINUX.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

DGX Spark 是一台带 GB10 芯片的小型桌面机：一块 Blackwell GPU（compute capability 12.1、48 个 SM）
和 20 个 Arm CPU 核，共享 128 GB 内存。Strata 0.2.7.1 在它上面运行 Qwen3.8-Flash-Next。本页说明
什么能用、怎么安装、Spark 如何对待它的内存，以及速度是怎么测的。测试在一台 Spark 上进行
（Ubuntu 24.04、驱动 580.173、CUDA 13.0）。这里的内容没有已知能在另一台 ARM 机器上工作。

## 能用什么，不能用什么

- **能用：**Qwen3.8-Flash-Next IQ3_S 与 NVFP4 GPTQ 包（64K 上下文、每个专家都在 GPU 缓存里）、
  Terminal（`strata launch`、`strata update`、`strata serve`）以及签名源的引擎包。
- **没有为 ARM 构建：**桌面应用（没有 AppImage；用 Terminal）、HIP、SYCL 与纯 CPU 引擎，以及
  Q2_0 与 Gyro 包——它们的 CPU 内核只有 x86（引擎在启动时拒绝它们）。读图功能编译在内，但没有
  在 Spark 上试过。
- **没测过：**128K 以上的上下文、多于八个聊天槽（测过四个和八个：见下文"多路聊天"）、长时间
  浸泡。`strata doctor --live` 列出 GB10 时没有内存数字，因为 `nvidia-smi` 对它不报。

## 用 Terminal 安装

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
strata launch
```

`install.sh` 把 Terminal 解包到 `~/.local/share/strata`（不需要管理员权限），并检查发布版的签名源。
`strata launch` 拉取 `linux-aarch64` 引擎包，展示每个模型需要什么，下载你选的那个并启动它。
选 Qwen3.8-Flash-Next IQ3_S（84 GB 下载）或 NVFP4 包。引擎包需要 glibc 2.39 或更新
（Ubuntu 24.04、DGX OS 7）和 NVIDIA 驱动 580.65 或更新。

## 从源码检出安装

```sh
./setup.sh --setup --family qwen --model IQ3_S --context 65536 --vision no --yes --no-start --data-dir ~/Strata-data
./setup.sh --setup --family nvfp4 --model NVFP4 --context 65536 --vision no --yes --no-start --data-dir ~/Strata-data
```

`--data-dir` 必须是一个你可写的文件夹（默认值在检出目录旁边，可能在 `/home` 下，而普通用户
建不了那里）。setup 找到 GB10、称它为统一内存、从源取引擎（发布版没有时用
`engine/spark/build_engine.sh` 编译），并在这个部件上实测过的设置写运行配置：

| 设置 | 原因 |
|---|---|
| `--mmap-experts` | 专家按原地从模型文件读取，于是 GPU 缓存装得下全部 24,576 个，而不是 RAM 里再放一份副本 |
| `--prefill auto:32768` | 32,768-token 的提示词块；自动的 8,192 在这里实测慢 2 到 6% |
| `--mtp-q4 all` | 草稿层用 4-bit 副本：解码 +3.5%，回答不变，因为目标模型核对每个草稿 |
| `--mtp-hnorm stream` | 草稿层里每条 hyper-connection 流一个 norm：草稿接受率 0.60 到 0.63，解码 +4.3% |

setup 把 `--draft-vocab en` 作为提示打印但不设置它：它在英文提示词上实测解码 +3.1%，
而它会砍掉中文、日文和韩文的草稿。

用模型的运行脚本（`./run-iq3_s.sh`）或 `./setup.sh` 启动一个模型。

## 自己构建引擎

你需要 CUDA 13.0 toolkit（`/usr/local/cuda`；DGX OS 自带）、cmake、ninja 和 Python 3.10 或更新。

```sh
python3 -m venv terminal/.venv-build
.venv-build/bin/pip install -r terminal/requirements.txt -r terminal/requirements-build.txt
PATH="$PWD/.venv-build/bin:/usr/local/cuda/bin:$PATH" PYTHON="$PWD/.venv-build/bin/python" JOBS=16 sh engine/spark/build_engine.sh
cp -r out-spark/engine ./engine
```

引擎约 3 分钟。`out-spark/engine/` 里有 `strata`、`strata-vision`、CUDA 库和一个 `BUILD.json`。
`BUILD_VISION=0` 去掉读图器。`tools/packaging/build_cuda_linux_aarch64.sh` 运行这个构建并为源
制作引擎包（[packaging/README.md](../tools/packaging/README.md)）。Q2_0 包的模型跑不了：
它的 CPU 内核需要 AVX-512。

## Spark 如何对待它的内存

GPU 的内存和 CPU 的内存是同一份 121.6 GB，所以模型的专家只存一份。带 `--mmap-experts` 时只有
一份副本：模型文件的页，GPU 缓存用的就是它们。

| | IQ3_S | NVFP4 GPTQ |
|---|---|---|
| 专家字节数 | 50.3 GB | 68.0 GB |
| 专家缓存 | 24,576 中 24,576 槽，46.84 GiB | 24,576 中 24,576 槽，63.29 GiB |
| n-gram 表 | 28.8 GB，锁在 RAM（`--ple-io ram`） | 51.2 GB，从 SSD 读 |
| 上下文 | 64K、8-bit KV、32,768 单元流式 | 同 |
| 启动时空闲内存 | 约 1 GiB | 约 1.2 GiB |

NVFP4 的表在 68 GB 专家文件所需的页缓存之外放不进 RAM。实测把它锁住时 4K 提示词 137 tok/s、
解码 26 tok/s，不锁是 1,252 和 39。让它留在 SSD 上（setup 就是这么做的）。

## 速度

用 0.2.7.1 的候选发布引擎包、以 `terminal/tools/dgx_bench.py` 测得：温度为 0 的全新 4K、16K 和
32K 提示词、256-token 回答、64K 上下文、模型自己的运行配置，每格每块四个采样（开、关、关、开）、
取中位数。"Table off" 指 `STRATA_SM121_PERF=0`。一台 Spark，2026 年 10 月 27 日；数字在不同
会话之间移动几个百分点。

| 模型 | 表 | 提示词 tok/s (4K / 16K / 32K) | 解码 tok/s (4K / 16K / 32K) |
|---|---|---|---|
| Qwen3.8-Flash-Next IQ3_S | 开（默认） | 1,296 / 1,680 / 1,735 | 45.5 / 46.5 / 46.5 |
| Qwen3.8-Flash-Next IQ3_S | 关 | 1,203 / 1,416 / 1,276 | 48.5 / 45.3 / 45.2 |
| Qwen3.8-Flash-Next NVFP4 | 开（默认） | 1,408 / 1,670 / 1,698 | 42.8 / 40.5 / 40.1 |
| Qwen3.8-Flash-Next NVFP4 | 关 | 1,156 / 1,350 / 1,353 | 41.0 / 41.2 / 38.4 |

这个表让提示词更快：IQ3_S 三个尺寸上 1.20 倍（90% 区间 1.12 到 1.31；4K 1.08 倍、16K 1.19 倍、
32K 1.36 倍），NVFP4 1.24 倍（1.14 到 1.36）。在这次检查里它不改变解码速度：IQ3_S 上 0.996 倍
（0.97 到 1.02），其中 4K 格 0.94 倍；NVFP4 上 1.02 倍（1.00 到 1.05）。该移植的第一次运行
（10 月 26 日）曾测得两个解码开关各 +5%；这次检查没看到。

多路聊天（Spark 上 `strata launch` 的 `"parallel"` 是 4；setup 脚本留着不开）：IQ3_S、2K-token
提示词、128-token 上限、所有客户端合计的每秒 token：4 槽时 8 客户端 35.6、16 客户端 41.7、
32 客户端 47.3；8 槽时 32 客户端 54.2。每个客户端有自己的提示词和一个隐藏代码时，每个回答都
说出自己的代码、没有别人的（8 客户端 4 槽、16 客户端 8 槽），没有一个失败或挂起。

## 本部件的六个速度默认值

在 GB10 上引擎开启六个在这里实测过的设置，并在每次启动时打印它们。`STRATA_SM121_PERF=0`
（或 `STRATA_DEFAULTS=026`，它交还 0.2.7.1 改动的全部）关掉整套；你自己设的开关会保留。

| 开关 | 作用 | 在这台 Spark 上实测 |
|---|---|---|
| `STRATA_PF_FUSED=1` | 融合的 IQ 提示词内核 | IQ3_S 提示词 +10 到 27% |
| `STRATA_PF_FUSED_KQ=1` | 同样的融合提示词内核用于 Unsloth UD-Q4_K_XL 文件的 K-quant 专家（Q4_K 或 Q5_K gate/up、Q5_1 或 Q8_0 down），代替 llama.cpp 的 MMQ；`STRATA_PF_FUSED_KQ=0` 交还 | UD-Q4_K_XL 提示词 2K 1.10 倍、4K 1.26 倍、8K 1.18 倍、20K 1.53 倍（10 对运行中位数；单次运行散布在 0.5 到 2 倍之间） |
| `STRATA_PREFILL_NVFP4=w4a4` | FP4 激活的 NVFP4 提示词矩阵乘 | NVFP4 提示词 +16% |
| `STRATA_HC_UPMIX=1` | hyper-connection 读取的 up 投影与 mix 合成一个内核 | 解码 +5.4% |
| `STRATA_SIDE_MIXER=2` | 验证图的分支上做仅输入的 QSA/GDN 工作 | 定工作量 IQ3_S 解码 +6.7%（10 月 30 日） |
| `STRATA_SPEC_COST=1` | 草稿窗口跟随一个草稿的代价 | 解码 +4.7% |

0.2.16 之后，12.0 卡套装里的另外两个设置在 GB10 上也开，按引擎自己的内核规则（它们不在打印
列表里）：`STRATA_ATTN_DAILY=1`（验证窗口的解码注意力）和 `STRATA_GR_DOWN_TG=2`（hyper-connection
down 读取，一个块行两个 token；GB10 有 48 个 SM）。两者与所替换的内核给出相同的位（IQ3_S、
六条提示词，首 token logits 与生成 token 与旧路径相等，且在 BASE-05 token 基线下相同）。
IQ3_S 配 DFlash2 草稿器，租来的 Spark 上三轮配对，解码 token/秒对旧默认（聊天 / 代码 / JSON /
agent 轮）：`STRATA_ATTN_DAILY` +0.3 / +0.9 / +0.7 / +1.2%，`STRATA_GR_DOWN_TG` -0.1 / +0.7 /
+1.1 / +0.9%（JSON 与 agent 轮在 3 对 3 中两者都快）。12.0 套装的其他开关（`STRATA_GU_SWIGLU`、
`STRATA_GR_UP75`、`STRATA_GR_UP_WIDE`、`STRATA_SMALL_UNR`、`STRATA_DF_PDL`，以及加载顺序
`STRATA_GR_V3_PF`）在这个部件上实测持平或更慢，在这里保持关闭；自己设某一个仍然有效。
`STRATA_SM121_PERF=0`（或 `STRATA_DEFAULTS=026`）把这两个新开关随 GB10 套装其余的一起关掉。

**前三个开关对回答做什么。**融合提示词路径与 FP4 激活的舍入方式与它们替换的路径不同，而另外
三个不碰文本（融合的 hyper-connection 读取给出逐位相同的 logits；side mixer 只改图调度；
代价感知窗口只挑选尝试哪些草稿，目标核对每个草稿）。24 条短贪心提示词在 IQ3_S 与 NVFP4 上都
给出 24 个相同的回答。在 24 条长提示词上（1.5K 到 24K token，首 token logits 对照关开关，
`STRATA_DUMP_FIRST_LOGITS`）分布确实移动：IQ3_S 平均 KL 0.019（最大 0.082），NVFP4 0.032
（最大 0.126）；最可能的 token 在各自 24 条中各有 2 条上改变，IQ3_S 的情况两次都是接近的平局
（0.20 对 0.20、0.15 对 0.14）；24-token 的贪心回答在 6 条中只有 1 条保持相同。同一设置跑两次
给出相同的 logits，所以差异来自开关，不是噪声。IQ3_S 的差异全部来自融合提示词路径，NVFP4 的
全部来自 `w4a4`。在 61 任务的质量套件上（长文档检索、最多 72 行的精确抽取、摘要、代码、JSON、
带工具的 agent 循环），带着开关经服务器开与关各跑一遍：IQ3_S 开时通过 56 个任务、关时 51 个，
NVFP4 开 56、关 52。每次运行检索都找到全部 63 条事实，没有 agent 循环发出无效工具调用。抽取
事实在 IQ3_S 上两种情况相等（都是 642 中 621）；NVFP4 上开开关时一份 40 行的登记丢了一行
（642 中 616 对 621）。每个模型各有一条摘要多挣或少挣一个被标记的名字或数字。措辞不同的回答
在 IQ3_S 上 61 个任务中 21 个、NVFP4 上 25 个，胜负互见，所以把这个套件读作"没有我们能量出的
损失"，而不是读作改进。同一设置跑两次给出相同的回答，所以每个差异都来自开关。想要 0.2.7 的
回答，设 `STRATA_SM121_PERF=0`：你保留其他 Spark 设置，失去提示词加速。对 K-quant 开关
（UD-Q4_K_XL、48 条 2K 与 4K token 提示词、每条强制 256 token），相对 FP16 提示词路径文本的
强制 token KL 是 MMQ 的 0.895 倍（区间 0.81 到 0.99；最可能的 token 与 FP16 路径在 96.3% 的
位置一致，MMQ 是 95.7%），且两侧都逐字节地两次输出同一文本。

带 `"parallel": 4`（默认）时原来的四开关套装加起来：32 客户端、2,000-token 提示词，四个开时
读 41.3 tok/s，四个全关时 35.7。side mixer 不在这次检查里。在 `"parallel": 8` 时原来两个解码
开关各损失约 3.5%；在那里设 `STRATA_HC_UPMIX=0 STRATA_SPEC_COST=0`。

## 跨两台 Spark 主机的 Hy4-Flash

Hy4-Flash 可以把它的 routed 专家拆到两块 Spark GPU 上。协调者读取标准输入，并拥有注意力、KV、
Engram、视觉和采样。第二个 rank 加载它那份 routed 专家。协调者按路由槽顺序对返回的贡献求和。

用 CUDA 13、MPI、NCCL 以及 zstd 头文件和库构建。构建时与运行时用同一 NCCL 版本。把二进制和
校验过的模型包放在两台主机的相同路径。Engram 与可选的视觉分片放在协调者上。

```sh
cmake -S engine/src/hy4flash/run -B build-hy4 -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=121-real \
  -DSTRATA_HY4_DISTRIBUTED=ON
cmake --build build-hy4 --parallel
ctest --test-dir build-hy4 --output-on-failure
cmake --build build-hy4 --target strata-hy4-slot-order-test
./build-hy4/strata-hy4-slot-order-test
```

为 Spark 单元之间链路上的 MPI 主机与 NCCL 接口做配置。每台主机运行一个 rank，每个 rank 上
一个可见 CUDA 设备。本例中 `spark-a` 与 `spark-b` 解析为该链路上的地址。

```sh
mpirun --host spark-a:1,spark-b:1 --map-by ppr:1:node --stdin 0 \
  -x NCCL_SOCKET_IFNAME -x NCCL_IB_HCA \
  /shared/path/strata-hy4 --mpi-experts --serve \
  --native /shared/path/Hy4-Flash-SQ-96.strata \
  --engram /shared/path/Hy4-Flash-Engram-Q8.strata \
  --max-context 8192 --chunk 512 --draft off
```

启用 NCCL 诊断时，把 `NCCL_DEBUG_FILE` 导出为可写路径（如 `/tmp/hy4-nccl-%h-%p.log`）并在启动
命令里加 `-x NCCL_DEBUG_FILE`。标准输出承载引擎协议。要做 HTTP 服务，配置一个可执行包装器：
对 `--serve` 用 MPI，对 `--info`、`--export-tokenizer` 这类元数据命令直接运行二进制。
在协调者上设 `HY4_CUDA_GRAPH=1`，可捕获最多八行的解码与验证窗口的 GPU 工作。每个片段在 MPI
专家交换之间运行。这也会为 DFly2 草稿器启用图。`--session-reuse 1` 为扩展已缓存前缀的提示词
启用复用。`--draft dfly2` 在包含草稿器的包上启用 DFly2。支持图像的配置加 `--vision FILE`。

## 本页不覆盖什么

48-SM GB10 上 Qwen3.8-Flash-Next 的解码受 GPU 工作量限制，每 token 约 930 次内核启动。这里测过
的任何配置开关都没有把它移动超过几个百分点。DFlash2 草稿器在这里比 MTP 草稿器慢（37 对
45 tok/s），没有使用。长文本与任务套件上的教师强制质量只对提示词路径跑过（上文）。