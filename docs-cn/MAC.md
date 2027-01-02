# 在 Mac 上运行 Strata（Apple Silicon，Metal）

> 译自 [docs/MAC.md](../docs/MAC.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

这一页给带 Apple Silicon Mac（M1 或更新）的人。Strata 在那上面用它自己的 Metal 引擎运行：
NVIDIA 内核被 Metal 内核替换（`metal/`），宿主代码与服务器则是电脑上的那套。Intel Mac 跑不了它。

> **本页内容：** [你需要什么](#你需要什么) · [安装](#安装) · [默认值](#默认值与选项) ·
> [Gyro](#gyro-s-与-gyro-magentionai-的-trellis-专家) · [实测](#实测m5-max128-gb) · [限制](#限制此版本) ·
> [开关](#开关) · [工作方式](#工作方式) · [History](#history--older-measurements)

## 快速开始

有两个入口：

- **Strata 应用（`.dmg`）与 Terminal（`strata launch`）。**Metal 引擎是现成的：`.dmg` 里有它，
  Terminal 把它作为引擎组件获取。你的 Mac 上不做任何构建，也不需要 Command Line Tools。如果 macOS 说
  应用"已损坏"，见[故障排查](TROUBLESHOOTING.md#桌面应用与-terminal)。构建如何签名：
  [packaging/mac/README.md](../tools/packaging/mac/README.md)。
- **从源码：`./setup.sh`。**它像 Windows 上的 `START-HERE.bat` 那样设置好一切，并在你的 Mac 上
  构建引擎（约 1 到 15 分钟）。

图片在应用、Terminal 与源码构建中默认开启（[限制](#限制此版本)）。在 Apple Silicon 上的 Strata 0.2.48（`0.1.100`）中，**Mistral 5 NemoChonk Nano** 在 Metal GPU 上原生编码 Pixtral Vision（`--vision-mode auto|gpu|cpu`，按需模式空闲显存 `0 MiB`），24 GB 的 Mac 还能用 `--kv q8_0` 流畅流式运行 53 GB 的两部件 MXFP4 `UD-Q4_K_XL` NemoChonk 模型（KV 显存 `-46.9%`），并为 **Qwen4-35B-A3B** 带来 Metal 3.2 / Metal 4 支持。NVIDIA、AMD 与 Intel 引擎不变。

**状态：**新。它在三台 Mac 上测过：一台 128 GB 的 M5 Max（模型留在内存里）、一台 32 GB 的
M4 Mac mini 与一台 34 GB 的 M1 Max（专家从 SSD 流式读取）。其他芯片未测，报告有帮助
（[COMMUNITY_BENCHMARKS.md](../docs/COMMUNITY_BENCHMARKS.md)）。

## 你需要什么

- **一台 Apple Silicon Mac（M1 或更新）。**
- **macOS 15 或更新。**支持 macOS 15。引擎通过 macOS 15
  引入的 residency set 让缓冲区保持常驻。快速提示词内核用 Metal 的 MetalPerformancePrimitives，它只有 macOS 26 才带。**在 macOS 15 上 Qwen 引擎
  读提示词更慢（我们的测量约 10 倍：635 对 60 token 每秒），因为那个 macOS 26 特性是关的。**
  Strata 启动引擎时改为经 decode 窗口读提示词（见[限制](#限制此版本)）；实测的
  生成速度开与关相同。这一点还没在带 macOS 15 的 Mac 上跑过：它在 macOS 27 上通过
  确认引擎那时不编译那些内核来检查过。（macOS 14 上只有源码构建能启动。）
- **仅源码构建需要：**Command Line Tools（`xcode-select --install`）。
- **装得下包的统一内存。**GPU 映射模型的主文件并在模型运行时把它留在内存里。Metal
  让一个程序保持约 3/4 的内存常驻（M5 Max 上 128 GB 中的 107.5 GB）。

| 包 | GPU 映射的文件 | 大约需要（含提示词缓冲区、KV、草稿层） | 建议起步于 |
| --- | --- | --- | --- |
| Q2_0 | 37.6 GB | 50 GB | 96 GB；低于此则流式 |
| IQ3_XXS | 47.0 GB | 60 GB | 80 GB（IQ3_S 放不下时） |
| IQ3_S（推荐；96 GB 起的默认） | 54.8 GB | 68 GB | 96 GB |
| UD-Q4_K_XL（Unsloth；更高画质） | 82.6 GB | 95 GB | 128 GB |
| UD-Q5_K_XL、UD-Q6_K_XL（Unsloth） | 103.9 / 114.8 GB | 128 GB 上从 SSD 流式 | 128 GB，流式 |
| Gyro-S（agentionai，一个 58.5 GB 文件） | 29.7 GB（另 28.8 GB 是 n-gram 表） | 43 GB | 64 GB；低于此则流式 |
| Gyro-M（agentionai，一个 92.0 GB 文件） | 63.2 GB（+ 28.8 GB 的表） | 76 GB | 128 GB；低于此则流式 |

- **n-gram 表。**每个包还有一张 28.8 GB 的 n-gram 表（模型的第二个文件）。它从 SSD 一次
  读几行，不计入上面的内存。
- **磁盘。**原版 Q2_0 与 IQ3 包下载约 66 到 84 GB，加上准备与草稿数据。Unsloth 的包大得多，
  Gyro 用不同的文件。流式模型可能还需要单独的专家文件（下面的例子为 34 到 40 GB）。
  检查所选的包，不要把这些尺寸当作通用限制。
- **设置只推荐、绝不强制。**它按内存推荐包。用 `--model` 选更大的包会被保留，
  附带关于风险的警告。

### 内存装不下包的 Mac（32 到 64 GB）

引擎从 SSD 流式读取专家。它自行决定：当模型权重加上其余一切所需的 12 GiB
（提示词缓冲区、对话内存、草稿层、macOS）装不进 Metal 的份额时就流式。设置用同样的
规则。

- 它把最常用的专家放在一个 arena 里，其余的按每个 token 的需要读取，并为下一层
  可能的专家做预读。arena 是 Metal 的份额，或 macOS 报告的可用内存减去它为 macOS 留的量（7 GB，
  或该量更多时的 15%
  内存），取较小者。它只把 macOS 无需换页就能交出的部分算作空闲，以 1.5 GB 为步长
  填充 arena，宁可提前停止也不把 macOS 压到它的预留以下。
- 在 64 GB 或更多的 Mac 上，arena、Metal 缓冲区与主机内存加起来保持在内存的 60% 以下，
  且填满的 arena 被 wire（`mlock`），这样 GPU 空闲时 macOS 不会压缩它。`STRATA_METAL_WIRE_ARENA=0` 关掉
  wire。`STRATA_METAL_ARENA_GB` 让你自己设 arena，超过上限时给出警告。引擎打印
  计划的占用（`planned resident footprint ... cap ...`）与填充后的占用。
- 设置会写一份专家的第二拷贝（`<model>.experts`，IQ3_XXS 为 40 GB），每名专家的三个矩阵
  放在一起，于是 SSD 用一个请求就能读一名专家。在 32 GB 的 M4 上这大约让 decode 快 17%、提示词快 30%，
  token 相同。只有磁盘放得下它再加 10 GB 时设置才写它，否则警告，且在 96 GB 或更多的 Mac 上不写。
- 设置在这样的 Mac 上跳过 MTP 草稿层。DFlash2 对兼容的包仍可用。如果两个起草器都
  不可用，模型每步生成一个 token。96 GB 或更多的流式 Mac 保留 MTP 层并写 `--spec 3`。
- 96 GB 或更多的流式 Mac 上提示词以 4096 的块流式读取，更小的机器上为 1024。`STRATA_METAL_PROMPT_CHUNK=N`
  设置它。
- 模型文件必须在内置 SSD 上。外置磁盘未测，且很可能慢得多。

## 安装

日常使用请遵循[应用或 Terminal 的安装](INSTALL.md)。下面的命令是源码安装，它会
在本地构建 Metal 引擎。

```sh
git clone https://github.com/Niko1221/Strata && cd Strata
./setup.sh                 # asks the size; --yes takes the recommended answers
```

首次运行做什么（每步在已完成时跳过）：

1. **Python。**它需要 Python 3.10 或更新，但 macOS 自带 3.9。如果你的 Mac 只有这个，`setup.sh` 会把一个独立的
   Python 3.12（25 MB，按 SHA-256 钉住）下载进 `.python`。不用 sudo、不用 Homebrew。
2. **检查你的 Mac：**芯片、内存、macOS 版本、Command Line Tools 与空闲磁盘。
3. **Python 包**装进 `.venv`。CMake 与 Ninja 也来自 pip，在构建前一刻安装。
4. **构建引擎**（`build-metal/strata`），用 Apple 的 metal-cpp 头文件（按 SHA-256 钉住）。
5. **下载模型。**下载中断后会续传。`--gguf-dir` 使用你已有的文件。
6. **准备模型。**设置打包（数秒），并在放得下时准备 MTP 草稿层（约用
   原 checkpoint 的 5 GB）。低于 96 GB 的流式 Mac 跳过 MTP、制作专家拷贝（M4 上约 3 分钟）。
   Auto 还会为兼容的 Qwen3.8-Flash-Next 包获取 DFlash2。Q2_0 与 IQ3_XXS 得到原版起草器（1.2 GB）。
   UD-Q4_K_XL 与 UD-IQ4_XS-v31 偏好调优起草器（来自 Strata 签名更新源的 0.34 GB），
   调优版不可用时可以用原版。调优起草器用 `--spec 6` 与 `--draft-conf 0.7`。它基于
   incoai/Qwen3.8-Flash-Next-DFlash2，许可为 Apache-2.0。IQ3_S 选 MTP。
   DFlash2 缺失时，服务器在 MTP 可用时使用它。`./setup.sh --setup` 可以稍后获取起草器。
   [DFlash2 许可 notice](../terminal/data/dflash2-tuned/NOTICE.md)
7. **写 `strata-<model>.json` 与 `run-<model>.sh`，然后启动服务器。**

之后，`./setup.sh` 或 `./run-q2_0.sh` 直接启动模型。服务器与电脑上相同：`http://127.0.0.1:8080/v1` 上的
OpenAI 兼容 API、`/v1/messages` 上的 Anthropic API，以及 `http://127.0.0.1:8080/` 上的聊天页面。

| 选项 | 含义 |
| --- | --- |
| `--model Q2_0\|IQ3_XXS\|IQ3_S\|UD-Q4_K_XL\|UD-Q5_K_XL\|UD-Q6_K_XL\|Gyro-S\|Gyro-M` | 包。`UD-` 文件是 Unsloth 的。 |
| `--family qwen\|unsloth\|gyro` | 模型家族。 |
| `--vision yes\|no\|gpu\|cpu` | 图片读取器。 |
| `--context N`、`--port`、`--host`、`--api-key` | 服务器设置。 |
| `--draft-vocab`、`--no-browser` | 草稿词表；不打开浏览器。 |
| `--data-dir`、`--models-dir`、`--gguf-dir` | 文件放哪，或你的文件在哪。 |
| `--setup`、`--no-start`、`--check`、`--build` | 选另一个模型或设置；只安装；只检查 Mac；重新构建引擎。 |

### Mac 上的桌面应用与 `strata launch`

应用与 `strata launch` 不做任何构建。Metal 引擎作为引擎组件现成提供，来自更新源或
应用安装包内。模型安装是 `setup.py` 的 Control 模式（`STRATA_CONTROL_INSTALL=1`）。它下载、或
用 `--gguf-dir` 使用，并准备模型文件，写一份引擎为 `component:strata-engine` 的运行配置。它
不运行 `engine/metal/setup_mac.py`、不需要 Command Line Tools，并写相同的 Metal flag。

模型列表与推荐按统一内存用 `terminal/strata_control/mac_fit.py` 的规则判断 Mac，
`setup_mac.py` 也用这个模块。提供 Q2_0、IQ3_XXS、IQ3_S 与 Gyro 包。Unsloth 的多分片文件
目前需要源码安装器重打包。放不进内存的包列为"从 SSD 读取"，统一内存低于 16 GB 的 Mac
会被告知模型放不下。

现成的 Mac 引擎在应用与 Terminal 的引擎组件里，不在发布 zip 里。zip（供
`START-HERE.bat` 与 `setup.sh` 用）没有 Mac 引擎：`./setup.sh` 构建它。

## 默认值与选项

配置用 Mac 默认值：MTP 配 `--spec 2`（混合文本上最佳；配置 `args` 里显式的 `--spec N` 会保留），
或 IQ3_S、Q2_0 与 Coder 套装用 `--spec 3 --spec-min-p 0.5`（M5 Max，5 对交替，token 相同，相对 `--spec 2`：IQ3_S 故事 -0.9%、
代码 +2.5%、JSON +16.7%、代理轮 +4.9%；Q2_0 故事 +0.4%、代码 +11.5%、JSON +6.3%、代理轮 +1.9%；Coder 故事 -2.5%、代码 +7.1%、
JSON +9.3%、代理轮 +12.5%；其他套装未测），
以及 Q8_0 超连接读取。配置 `env` 里的 `STRATA_HC_Q8=0` 给出精确的 BF16 读取。Mac 引擎是
确定性的：两次运行给出相同的数字。

### 更长上下文（`--rope-scaling`）

`--rope-scaling linear|yarn` 配合 `--rope-scale`、`--rope-freq-scale` 与 `--yarn-*` 选项改变
注意力的 RoPE 表，与电脑上一样。Flash-Next 训练到 262,144 token：`--context 524288 --rope-scaling yarn --rope-scale 2` 给它
512K。该表保留模型文件的频率基数，引擎记录它构建的表（`rope scaling yarn in the window
table: ...`）。不带 `--rope-scaling` 时表是原始的，逐位相同。DFlash2 起草器保留自己的未缩放
表：它只提议 token，所以缩放改变的是它被接受的数量，不是输出。

### Gyro-S 与 Gyro-M（agentionai 的 trellis 专家）

Mac 引擎运行 [Gyro](GYRO.md)。被路由的专家是 Hadamard 旋转基下的 trellis 编码块
（ggml 类型 TQ2_T、TQK6、TQK7），从发布的文件原样读取。内核在 `engine/metal/kernels/quant.metal`、`moe.metal` 与
`moe_mm.metal`。设置把 Gyro-S 与 Gyro-M 与其他尺寸并列提供（`./setup.sh --family gyro --model Gyro-S`），绝不作为
默认，并说明这个选择在你 Mac 内存上的风险。28.8 GB 的 n-gram 表在文件内、与其他包一样从 SSD
读取，所以 Gyro-S 需要 58.5 GB 磁盘与约 43 GB 内存才能常驻。

Gyro-M 跑相同的内核（逐张量核对过），但这里没有 Mac 测时装得下它。`engine/metal/tests/gyro_parity.sh`
对照格式定义核对解码器、对照双精度参考核对专家内核。
`STRATA_METAL_GYRO_TILES=0` 关掉稠密权重 tile。

### 循环版 Flash-Next（`--loop-adapter`，选择性开启）

`--loop-adapter ckpt_final.safetensors [--loop-passes T]` 运行循环深度适配器，例如
[alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)（268 MB，FP32，
不改模型文件）。核心层 16..31 用相同的权重与专家跑 T 次（默认 2，至多 8）。每个额外的
遍保留自己的 GDN 状态与 K/V，从适配器的 workspace 条目开始，在每层之前混入上一遍的结果，
并为核心的投影加上每遍的 LoRA。接下来的 8 层带它们自己的 LoRA。同级的 `ckpt_final.json`
提供核心范围、LoRA alpha 与 `t_max`。缺席或 `null` 的字段取默认值（16、32、32、无槽位钳制）。
数学与 CUDA 分叉的相同（`loop_adapter.cu`），GDN LoRA 按 GGUF 的 value-head 顺序放置（llama.cpp 对头做 tile；
checkpoint 把它们分组）。`engine/metal/tests/loop_parity.cpp` 对照双精度参考核对内核、
对照转换器的置换核对头映射。不带 `--loop-adapter` 时它的任何东西都不加载、不编码。

每个 token 读 64 层的专家而不是 48 层，所以 decode 更慢。限制：提示词经 decode 窗口读取（没有提示词
链或提示词 GEMM，长提示词慢），`--batch` 被拒绝，对话缓存关闭。DFlash2 起草与它兼容
（被抽头的核心层在其最后一遍上抽头）：贪婪输出带与不带起草器相同。

**Looped-Qwen4-35B-A3B**（sliderforthewin，`ckpt_best_alesha_v3.safetensors` + `.json`，格式 `alesha-v3`，在 `q4_lite` 构建上）：
嵌套的 `loop_config` 会被读取（core 12..28、`delta_rms_match`），四个 QSA mixer 加载、其余核心步把 R 直通，
低秩增量的带 tanh 门的每流 RMS 匹配在 `loop_rm_comb` 里跑。两个发布都能加载：v2.2（46 个张量、`lora_rank 0`）
与 v1.0 step-40 文件（它的 342 个全零 LoRA 对被跳过、不做功）。`--loop-pullback b2plus`（或 `c0,c1,c2,c3`、
仅 `--loop-passes 2`）在 decode 窗口里、于 coda 入口对每个 hc 流应用 HanaLLM 的 B2+ 拟合 R = h2 + c_s (h2 - h1)
（`loop_parity` 检查它，c = 0 逐位相同）；它的常数在 v1.0 上拟合。测得（UD-Q6_K_XL、M4 Max、teacher-forced 平均
NLL，散文 / 代码 / 数学各 1022 token）：stock 0.968 / 0.431 / 0.469；v1.0 T=2 0.964 / 0.428 / 0.473、T=3 0.973 / 0.436 / 0.473、
T=2 + b2plus 0.965 / 0.430 / 0.471；v2.2 T=2 0.951 / 0.431 / 0.466、T=3 0.951 / 0.436 / 0.471——在代码与
数学上处于 stock 的噪声之内，正如 adapter 自己的多种子审计所说。decode 每 token 读 56（T=2）或 72（T=3）层，而不是 40。

## 实测（M5 Max，128 GB）

**Measured on：**Apple M5 Max，128 GB，macOS 27.2，Qwen3.8-Flash-Next 包，贪婪，200 个生成 token，Strata 引擎版本
未记录。短问题与故事的 decode tok/s（"提示词1 / 故事"）。

| | Q2_0 | IQ3_XXS | IQ3_S |
| --- | --- | --- | --- |
| 设置的默认（`--spec 2` 配 MTP，后缀起草器开） | **119.5 / 108.2** | **108.9 / 97.0** | - |
| `--spec 2` 配 MTP，后缀起草器关 | 114.0 / 107.9 | 103.5 / 96.9 | 98.2 / 94.1 |
| 无 MTP（每步一个 token） | 87.4 / 87.3 | 78.7 / 78.6 | 74.5 / 74.3 |

带 MTP 的输出与不带的逐 token 相同。MTP 只提议 token，完整模型核对每一个。

提示词读取（首 token 时间），在大海捞针测试提示词上：

| | 4K token | 32K token |
| --- | --- | --- |
| Q2_0 | 约 1,430 tok/s | 约 1,460 tok/s |
| IQ3_XXS | 约 1,260 tok/s | 约 1,240 tok/s |
| IQ3_S | 约 1,320 tok/s | 约 1,140-1,190 tok/s |

Mac 启动后的第一条提示词更慢，因为 macOS 在读模型文件（IQ3_S：首条 4K 提示词 413 tok/s）。
同一台 Mac 上的 llama.cpp 配 Q2_0：故事上 56.6 tok/s decode，4K / 32K 提示词上 887 / 809 tok/s。

**同一台 Mac 上的 Unsloth 包。**IQ3_S 与 UD-Q4_K_XL 是推荐尺寸。Decode 是 200 个 token 上的 tok/s（贪婪，MTP）；
提示词是从第二条请求起的预热速率。

| | IQ3_S | UD-Q4_K_XL | UD-Q5_K_XL（流式） | UD-Q6_K_XL（流式） |
| --- | --- | --- | --- | --- |
| 对 Q8_0 的质量（top-1 / KL） | 87.9% / 0.142 | 92.8% / 0.055 | 未测 | 未测 |
| Decode，短问题，无 MTP / MTP | 75.4 / 101.9 | 60.7 / 94.0 | - | - |
| Decode，故事，无 MTP / MTP | 74.8 / 94.7 | 59.7 / 73.7 | 28 / 46-51（`--spec 3`） | 未测 / 47-51（`--spec 3`） |
| 提示词 4K / 32K | 约 1,180 / 1,290 | 约 1,150 / 1,290 | 约 1,070 / 1,110 | 约 1,020 / 1,020 |
| llama.cpp Metal，decode（故事 / 代码） | 51.1 / 44.1 | 48.4 / 47.3 | 45.1 / 43.2 | 跑不了（Insufficient Memory） |

UD-Q5 与 UD-Q6 无法常驻：它们重打包的文件（103.9 与 114.8 GB）大于 Metal 给的最大缓冲区
（86.6 GB）。专家从 SSD 流进约 65 到 67 GB 的 arena。代价是每层固定的握手，而不是
SSD，所以更长的窗口划得来（Q5 故事：无 MTP 28 tok/s，`--spec 2` 41.8，`--spec 3` 50.6）。

**Measured on：**Apple M4 Mac mini，32 GB，专家从 SSD 流式（arena 11.5 到 14.7 GB），每步一个 token（无 MTP），
5 次交替运行的中位数，tok/s。

| | Q2_0 | IQ3_XXS | llama.cpp，仅 CPU（Q2_0 / IQ3_XXS） |
| --- | --- | --- | --- |
| Decode，短问题（200 token） | **14.1** | **10.0** | 6.3 / 4.1 |
| Decode，故事（200 token） | **13.5** | **9.2** | 6.3 / 4.1 |
| 一份 6K-token 文档之后的 decode | **13.1** | **7.7** | 5.1 / 2.8 |
| 提示词，4K token | **93.6** | **65.8** | 21.2 / 8.7 |

贪婪回答在 10 条测试提示词中的 10 条上等于 M5 Max（模型在内存里）的。MTP 在这里更慢，因为草稿层的
1.2 GB 当作专家缓存更划算。arena 的尺寸影响最大：5.7 到 9.3 GB（空闲内存更少的 Mac）时同一台 M4 在故事上
只读到约 8.3 tok/s。在 34 GB 的 M1 Max 上（Q2_0，专家缓存 64 槽，内核修复 #2348）decode 为 7.9 tok/s，
9,940-token 提示词以 186 tok/s 读取。

**Measured on：**Apple M4 Mac mini，32 GB，Gyro-S，专家流式（25.8 GB 专家中的 11 到 12 GB 的 arena），无专家拷贝，
每步一个 token，无草稿层。故事 decode，120 token，5 对交替，中位数：**9.14 tok/s**（稠密权重 tile
关掉时 8.70）。4,065 token 的提示词：**109 tok/s**。引擎占用 32 GB 中的 18.6 GB。对同一个 Gyro-S 文件上的 CUDA 引擎
（5 个文本段、4,995 个位置、RTX 3060），Mac 与两次 CUDA 运行的距离等于两次 CUDA 运行彼此的距离：
top-1 一致率 95.4% 对 95.8%，平均 KL 0.0207 对 0.0186。

## 限制（此版本）

模型加载后的第一个请求还要等引擎构建它的提示词内核，一次。在一台 M2 Ultra 上（用户报告，
#5369）第一个词约 20 秒后才来，其中 9.2 s 是内核；之后的请求一秒内就开始。

- **图片（vision）：**默认开启。应用与 Terminal 用引擎包里坐在 `strata` 旁边的 `strata-vision`；
  `./setup.sh` 构建它并问"模型也要读图片吗？"（默认是）。用 `--gpu` 时在 Mac 的
  GPU 上读（ggml 的 Metal 后端），不用时在 CPU 上。无论内存多少，Mac 总会得到 GPU 读取器。占用约
  GPU 上 1.18 GB、CPU 上 1.05 GB。`--vision cpu` 仍允许，并打印一条说明。CPU 读取器慢，因为
  ggml 在 ARM 上没有 BF16 的向量内核。如果 GPU 读取器起不来，服务器打印一行并在 CPU 上启动它。
  只在一台 Mac mini M4 上核对过；M5 Max 的图片未测。

  **Measured on：**Mac mini M4，32 GB，Qwen3.8-Flash-Next BF16 投影器。

  | 图片 | GPU 读取器 | CPU 读取器 |
  | --- | --- | --- |
  | 260 token（640x400） | 0.45 s | 50.7 s |
  | 972 token（1600x1200） | 2.4 s | 194 s |

- **macOS 15（低于 macOS 26）：提示词更慢。**提示词内核需要 MetalPerformancePrimitives（macOS 26），
  它们编译不出来时引擎在启动时就结束（#7082、#3915）。因此 Strata 在低于 26 的 macOS 上给引擎环境加上
  `STRATA_METAL_PROMPT=window`、`STRATA_METAL_PROMPT_GEMM=0` 与 `COOP_K4=0`（对你没设置的每一个），
  启动时在一行里说明，并经 decode 窗口读提示词。一位 M1 Max 用户用这些设置在 macOS 15 上测得每秒 8.1 token 的
  生成（#3915）。在 macOS 27 的 M5 Max 上、Q2_0，同一个引擎带与不带这些设置
  生成速度相同（20.7 对 20.8 token 每秒，5 对交替，常驻；流式 14.0 对 14.1，3 对；
  另一位用户的工作共享那颗 GPU），1,970-token 提示词以 60 token 每秒而不是 635 读取（流式 46 对 643）。
  给三者中任何一个设你自己的值即可保留它。未在带 macOS 15 的 Mac 上测过。
- **上下文：**实测到 32K（大海捞针、KL）。设置建议 96 GB 以下 32K、96 GB 起 64K。可以设到模型的 262K，
  但没有测过。
- **多个请求同时。**`--parallel N` 让引擎并排保留 N 个序列，各带自己的运行状态与 K/V（36,864-token 上下文时各 0.65 GB）。在 M5 Max 上配 IQ3_S、MTP 草稿层与 `--spec 2` 测得：同时发出 N 条 150 token 的请求，全部加起来每秒 token 数：1 条 85、2 条 95 到 102、3 条 115、4 条 119 到 125。单独一条请求 decode 96 到 100；2、3、4 条同时时各自 decode 53 到 61、41 到 48 与 32 到 40。引擎为 1 到 4 条分别用 8.3、12.0、14.0 与 16.0 GB。
- **未移植：**控制向量（`--control-vector-scaled`）与电脑调优（`--calibrate`）。
- **流式**只在 32 GB 上测过。
- **家族：**原版 Qwen3.8-Flash-Next、Unsloth 的 UD-Q4/Q5/Q6_K_XL 与 agentionai 的 Gyro-S 测过。设置为
  Unsloth 的分片重打包成一个文件给 GPU；Gyro 文件原样使用。Swift 与 Coder 发布版还没在 Mac 上设置，
  Qwen3.6 跑不了 Mac 引擎。

### 质量

- **Q8_0 超连接读取**是默认。在 28 条提示词（代码、推理、聊天、六种语言、
  文档）上教师强制，每组约 6,000 个位置，BF16 参考：模型自己的文本上平均 KL 0.0007、top-1 一致率 98.9%，
  另一模型的文本上 99.1%，困惑度不变。作为尺度，IQ3_XXS 对 Q2_0 的 KL 是 0.094。
- **快速提示词路径**对经 decode 窗口读提示词：平均 KL 0.0004，top-1 99.4 到 99.6%。
- **大海捞针：**藏在 8K、16K 与 32K token 中 10/50/90% 深度处的代码词，Q2_0 与 IQ3_XXS 都 9 发 9 中。
- **与电脑上的相同回答：**对 Tesla P100 上的 CUDA 引擎（IQ3_XXS 与 IQ3_S），短问题回答的前 200 个 token
  相同；对 Radeon AI PRO R9700 上的 HIP 引擎（Q2_0），39 个首 token 中 36 个相同。
  差别来自两个最佳 token 之间的接近平局，源于不同的浮点顺序。

## 开关

供测试。除非设置，全部关闭；默认值见上文。

| 变量 | 效果 |
| --- | --- |
| `STRATA_HC_Q8=0` | 用 BF16 超连接读取（精确）代替 Q8_0 |
| `STRATA_METAL_PROMPT=window` | 经 decode 窗口读提示词（慢，精确的兜底；较早的测量约 190 tok/s，macOS 15 检查中与另一位用户共享的 M5 Max 上 58 到 61）。低于 26 的 macOS 上由 Strata 设置 |
| `STRATA_METAL_PROMPT_GEMM=0` | 流式 Mac：不用提示词 GEMM 内核（它们需要 macOS 26）。低于 26 的 macOS 上由 Strata 设置 |
| `COOP_K4=0` | 跳过矩阵布局探测（它编译一个 macOS 26 内核）；用 M4 的 tile 选择。低于 26 的 macOS 上由 Strata 设置 |
| `STRATA_METAL_PROMPT_CHUNK=N` | 提示词块大小（默认常驻 2048；流式见上文） |
| `STRATA_METAL_MTP_Q8=0` | 草稿层的矩阵用 BF16 而不是 Q8_0 |
| `STRATA_METAL_MTP_CHAIN=0` | 每个起草步一次 GPU 提交，而不是每轮一次 |
| `STRATA_METAL_MTP_SKIP=0` | 计算每一条草稿提示行，而不是跳过草稿注意力窗口之外的行（默认开：跳过不可达的行，同时保留每个中途提示检查点的窗口，`#6415`） |
| `Q4M_DECODE_PAIR=1` | 实验性 Qwen4 `.strata` 路由专家：多 token decode 窗口里，选中同一专家的两个 token 之间共享权重解包 |
| `STRATA_METAL_FUSE=0`、`STRATA_METAL_LAZY_FOLD=0` | 关掉两个 decode 融合（token 相同，更慢） |
| `STRATA_METAL_GDN_REUSE=1` | 实验性单序列 decode：把验证期的最终 GDN 状态保留下来，使完全被接受的窗口不需要递归重放。每层多用一个 GDN 状态缓冲 |
| `STRATA_METAL_PROMPT_EXPERTS=v3` | 提示词专家 GEMM 用 M5 布局。在 M1 Max 上失败，所以那里关闭（默认 v2） |
| `STRATA_METAL_STREAM=1` / `=0` | 即使包装得下也从 SSD 流式读取专家 / 绝不（默认按尺寸决定）。Qwen4 `.strata` 包两种情况都映射它的专家，读提示词与驻留时一样——低于 96 GB 的流式 Mac 上以 1024 的块读取 |
| `STRATA_METAL_CONTIG=0` | 流式：即使有专家拷贝也读模型文件 |
| `STRATA_METAL_ARENA_GB=N`、`STRATA_METAL_KEEP_FREE_GB=N` | 流式：arena 的尺寸，或留给 macOS 的内存 |
| `STRATA_METAL_LEAVE_SHARE=0.4` | 流式、64 GB 或更多：设了占用上限时留给 macOS 的内存份额 |
| `STRATA_METAL_WIRE_ARENA=0` | 流式、64 GB 或更多：让填满的 arena 可换页（默认：wire） |
| `STRATA_METAL_IGNORE_REPACK=1` | 模型重打包或设置的准备正在运行时也启动（引擎默认拒绝） |
| `STRATA_METAL_KEEP_HOST_WEIGHTS=1` | 流式：保留宿主代码自己的权重拷贝（2 到 3 GB） |
| `STRATA_METAL_F16=1` / `=0` | 常驻模型的 decode 窗口：Q2_0、Q3_K-Q6_K 与 IQ4_XS 的 GEMV 及 Q2_0 被路由专家用 fp16。设置为常驻 IQ3_S 或 Q2_0 包的配置里开启（M5 Max：decode +9 到 +15%，对 fp32 的 top-1 96-97%、平均 KL 0.009-0.016；61 任务质量套装通过与关掉时相同的任务）；配置 `env` 里的 `=0` 关掉它。其他套装：除非设置否则关闭。M1 Max：2-token 窗口的 GPU 时间 56-60 -> 40-41 ms，对 fp32 平均 KL 0.009 |
| `STRATA_METAL_TRACE=1`、`STRATA_METAL_PROFILE=1`、`STRATA_METAL_KPROF=T` | 每窗口轨迹、时间分解、每内核 GPU 时间 |
| `GLIMMER_METAL_FD=0` | Muse-Glimmer Metal：关掉默认开启的 field-denormal `T=1` 解码内核（`k_gemv_fd` / `k_gemv_swiglu_fd`，在 Apple Silicon M1–M5 上自动启用） |
| `STRATA_MACOS_SENSORS=1` | Monitor 里无 root 的 GPU 温度与功率（见下） |

### Monitor 里的温度与功率

没有开关时，Monitor 在 Mac 上不显示 GPU 温度或功率：读取它们需要 root（`powermetrics`）。
`STRATA_MACOS_SENSORS=1` 像 Stats 应用那样无 root 读取：温度来自 SMC（或 HID
传感器），功率来自 IOReport 的能量计数器。这些是 macOS 的私有调用，Apple 不为它们立文档，
且任何发布版都可能改动。其中的调用出错可能让服务器停下，这就是它默认关闭的原因。
SMC 的温度键随芯片不同，所以键的列表是按芯片的表（M1 到 M6 与 A18 Pro，
M4 的基础芯片与其 Pro、Max 分开）。它抄自 Stats 应用自己的表（commit `032f4a5e4`）；
只跑过 M5，在一颗 M5 Pro 上，其空闲读数也在 M5 Max 上核对过。在其他芯片上，缺席的键被跳过；没有键、或没有
有响应的键的芯片，在有 HID 传感器的地方显示 HID 传感器的 GPU 温度，没有的地方不显示。

## 工作方式

代码在 `metal/`（引擎一侧在 `engine/metal/src/engine`，内核在 `engine/metal/kernels`）。

- **宿主代码：**电脑上的宿主代码不改即可为 macOS 编译。`engine/metal/include/metal_compat` 把它调用的 CUDA 运行时调用
  映射到一个小的 Metal 运行时（`engine/metal/src/gpu`）。
- **decode 与提示词工作**在 Metal 内核里运行：每个验证窗口一个命令缓冲区，专家从映射的
  模型文件就地读取，超连接、GDN 状态与 QSA 注意力在 GPU 上，一整轮 MTP 草稿在一个命令缓冲区里。
- **电脑的构建逐字节相同**，只要这份代码在场。每个共享文件的改动都在 `STRATA_GPU_METAL` 或 `__APPLE__` 之后。

## History / older measurements

**为什么 `--spec 2`。**Measured on：Apple M5 Max，128 GB，两条提示词上开 MTP 的 decode tok/s（提示词1 / 故事）。

| 窗口 | Q2_0 | IQ3_XXS |
| --- | --- | --- |
| `--spec 2` | 111 / 106 | 102 / 95 |
| `--spec 3` | 116 / 92 | 108 / 95 |
| `--spec 4` | 111 / 81 | 108 / 83 |
| `--spec 5-6` | 更慢 | 更慢 |

**专家拷贝。**Measured on：Apple M4 Mac mini，32 GB，IQ3_XXS 在一份 6K-token 文档之后，arena 保持 12 GB，5 次
交替运行的中位数，全部 10 次运行 token 相同。

| | Decode | 6K 提示词 | 每 token 的 SSD 等待 |
| --- | --- | --- | --- |
| 模型文件（每名专家三次读取） | 7.37 tok/s | 64.7 tok/s | 46.6 ms |
| 专家拷贝（每名专家一次读取） | **8.62 tok/s** | **84.1 tok/s** | 31.5 ms |

4K 提示词带拷贝读 72.9 tok/s，不带 62.5。一次 34 分钟的服务器运行带拷贝（47 个请求，上下文
34,816）每个回答都对、且没有变慢。用模型文件时，7.5 GB 的 arena 给 5.5 tok/s，10.5 GB 给 6.7，
12 GB 给 7.5。在 128 GB 的 M5 Max 上 Q5 的拷贝不划得来（decode 50.3 对 50.2 tok/s）。SSD 单独测得：每名专家一次 1.75 MB 读取为 2.97 GB/s，
三次 0.58 MB 读取为 2.30 GB/s。Q2_0 的拷贝未测。

**流式 Mac 上的提示词块。**Measured on：M5 Max，UD-Q5，预热，2 轮交替。1024、2048 与 4096 的块在 4K 提示词上给 700、
920 与 1,100 tok/s（32K：710、970、1,100）。decode 不变。在常驻模型上 4096 代替 2048 只多 2 到 4%（Q2_0），
所以那个默认保留。

**内存占用上限。**Measured on：M5 Max，128 GB。有上限之前，100 GB 的流式 arena 在 7 秒内压缩了自己 19 GB，
内核 watchdog panic 了三次。给 macOS 留 40% 内存且 arena 被 wire 时，一个 40 GB 的文件写入
挨着一个 16 GB 的程序没有造成换出。一个常驻包（UD-Q4_K_XL，wire 91.7 GB）扛住了同样的负载、没有压缩任何东西，
所以常驻包限定在内存的 70%。

**Gyro-S 内核剖面。**Measured on：M4 Mac mini，32 GB。两个 token 的 decode 窗口花 111 ms：被路由的专家约
40 ms，稠密权重（Q5_K 与 Q6_K，每 token 读 3.6 GB）在 tile 改动前约 66 ms。单个专家层
（十个专家、一个 token）的内核在 37.5 GB/s 下花 278 us；IQ3_XXS 花 333 us、Q2_0 花 166 us。trellis decode 受限于延迟
与 ALU，而不是内存。提示词内核在 1,024 token 时每层跑 68 ms，IQ3_XXS 为 62 ms。

**对 CUDA 引擎的质量，Gyro-S 文件。**`terminal/tools/quant_quality.py`，教师强制 4,995 个位置，CUDA = RTX 3060。

| 参考 -> 运行 | top-1 一致率 | 平均 KL | KL p99 | 困惑度 |
| --- | --- | --- | --- | --- |
| CUDA GPU 专家 -> CUDA CPU 专家（噪声底） | 95.80% | 0.0186 | 0.195 | 4.462 / 4.477 |
| CUDA GPU 专家 -> Mac | 95.46% | 0.0207 | 0.241 | 4.486 / 4.477 |
| CUDA CPU 专家 -> Mac | 95.38% | 0.0187 | 0.272 | 4.486 / 4.462 |