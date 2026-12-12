# Strata 上的 Gyro (agentionai rotor quant)

> 译自 [docs/GYRO.md](../docs/GYRO.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向想运行 Gyro-S 或 Gyro-M（最小的 Qwen3.8-Flash-Next 选项）的用户，或想知道它们与
其他尺寸相比如何的用户。它们是 agentionai 的量化
（[agentionai/Qwen3.8-Flash-Next-Gyro-GGUF](https://huggingface.co/agentionai/Qwen3.8-Flash-Next-Gyro-GGUF)）。
路由专家以 trellis 编码块（ggml 类型 TQ2_T、TQK6、TQK7）存放在 Hadamard 旋转基中。Strata
原样读取已发布的文件。

setup 把它们列为自己的模型家族，"Qwen3.8-Flash-Next (Gyro)"。它们不是第一推荐
（[MODELS.md](MODELS.md)）。setup 在某些内存档仍可能预选 Gyro，所以在意的话请显式选择
提供方。

> **本页内容：**[快速开始](#快速开始) · [尺寸](#尺寸) · [与其他尺寸的比较](#与其他尺寸的比较) ·
> [平台](#平台) · [Intel Arc (SYCL)](#intel-arc-sycl) · [在 Mac 上](#在-mac-上) ·
> [手工安装](#手工安装) · [数值](#数值) · [已知限制](#已知限制) ·
> [署名与许可](#署名与许可) · [History](#history--older-measurements)

## 快速开始

```sh
strata launch --family gyro --model Gyro-S      # or Gyro-M
```

setup 下载文件的钉住 revision（大小与 SHA-256 校验）并准备包
（`terminal/tools/iq_pack.py --compat-bf16`：Hadamard 表与稠密权重，1.5 GB）。它还准备
草稿头（Strata 自己的 MTP 头，像每个 Qwen3.8-Flash-Next 文件一样由原始模型制成）与启动
脚本。如果成品引擎对这个包太旧，setup 会替换它，或应用提供 Update engine。

## 尺寸

| | Gyro-S | Gyro-M |
| --- | --- | --- |
| 文件 | `Qwen3.8-Flash-Next-Gyro-S-TQ1_0.gguf` | `Qwen3.8-Flash-Next-Gyro-M-TQ2_0.gguf` |
| 下载（n-gram 表在文件内） | 58.5 GB | 92.0 GB |
| 它需要的内存（显存 + RAM 合计） | 27.6 GB | 35 GB |
| 专家（trellis） | TQK6 gate/up、TQK7 down | TQ2_T |
| 说人话 | 最小的选项，面向内存少的 PC。质量低于 2 到 3-bit 尺寸。 | 约 IQ3_XXS 的质量，GPU 内存少约 20%。 |

每个文件约一半是 n-gram（PLE）表。它留在 SSD 上、为每个 token 逐行读取，所以把文件放在
快的本地盘上。内存数字是权重加载后占的量。

Gyro-L（agentionai 的 50 GiB 文件）用另一个 trellis 家族，pair trellis（类型 147 到 149、
TQP5 到 TQP7）。引擎以与其他 Gyro 文件相同的打包步骤与专家内核读取它，在 CPU 上、CUDA 卡上、
Metal 上，以及 Intel Arc 上（SYCL，[下文](#intel-arc-sycl)）。提示词路径在 CUDA/HIP 上用
trellis MMQ 构建，在 SYCL 上用分组 XMX 反量化器。

**图片。**Gyro 用原始模型的读图文件读图，与每个 Qwen3.8-Flash-Next 模型用的是同一个。
setup 随模型下载它。阅读器只打开词表与 Gyro 文件的头部。图片默认开启，显存低于 24 GB 用
CPU 阅读器、24 GB 起用卡的阅读器。

## 与其他尺寸的比较

按我们的测量，Gyro 不是默认。setup 与 MCP 服务器只在其他尺寸装不下 PC 时提到它。
它们警告，绝不拒绝。

- 没有更大的装得下时选 Gyro-S。
- 对 IQ3_XXS 的 20% 内存节省重要时选 Gyro-M。

> **Measured on：**我们的评估、2026-10、Gyro 文件对同等 GPU 容量（相同字节数）的
> ISTA-DASLab 文件、128 个块上的 KL 散度（越低越好）。

| 比较 | 结果 |
| --- | --- |
| Gyro-M 对 Q2_0 | KL 0.159 对 0.312 |
| Gyro-M 对 IQ3_XXS | KL 0.157，持平 |
| Gyro-S 对 IQ2_XS | KL 0.268 对 0.236（差 13%），字节少 24% |
| 推理集，Gyro-M 对 Q2_0 | 49/60 对 57/60 |

> **Measured on：**RTX 3060 12 GB、Core Ultra 7、Ubuntu、CUDA 13.4、默认 flag（MTP 草稿 4、
> auto 缓存）、引擎 0.2.2、钉住的 Gyro 文件、故事/代码/事实提示词（各 200 token）在 5 个
> 完整引擎启动的交错对上的中位数。

| 解码 | tok/s | 对同卡上的 Q2_0（65.5 与 64.5 tok/s） |
| --- | ---: | --- |
| Gyro-S | 62.5 | 慢 7% |
| Gyro-M | 54.8 | 慢 16% |

在 R9700 上，Gyro-M 解码比 Q2_0 慢约 21%（我们的评估、2026-10）。Gyro 的提示词比 Q2_0 的
慢 7 到 9%。Gyro-M 差距剩下的主要是它的稠密权重：它的 Q8_0 矩阵-向量内核在一份解码剖析中
占 GPU 时间的 26%。

## 平台

| 平台 | 状态 |
| --- | --- |
| NVIDIA (CUDA、Linux 与 Windows) | 受支持，包括 RTX 50 卡（sm_120）。 |
| AMD (HIP) | 实验性。作者验证了 gfx1151。我们跑了 gfx1201，输出与 rc2 的相同。 |
| Intel Arc (SYCL、Linux、源码构建) | 两个文件都能运行。见 [Intel Arc (SYCL)](#intel-arc-sycl)。 |
| Apple Silicon (Metal) | 两个文件都能运行。见[在 Mac 上](#在-mac-上)。 |

Gyro 在 RTX 50 卡上行为不当时，更新引擎。

**解码内核。**trellis 解码内核把 4 KB 码本保持在共享内存里（`STRATA_IQ_STAGE_GRID=0` 再从
全局表读它），每 warp 取四行。求和以与未 stage 内核相同的顺序相加，所以回答逐位相同。
Tesla P100（compute capability 6.0）运行它自己的变体 `STRATA_TQ_STAGE`。

## Intel Arc (SYCL)

Gyro-S 与 Gyro-M 在 Linux 的 Intel Arc 卡上运行，用 setup 从源码构建的 SYCL 引擎
（[INTEL.md](INTEL.md)）。setup 像对任何卡一样为 Arc 列出它们，并在显存与 RAM 合计不足时
警告、绝不拒绝。

**我们测过的：**一台 PC 里的一块 Arc A750（8 GB、i915 驱动），配 Ryzen 5 5600X（6 核、
AVX2）与 62 GB RAM。它运行了 Gyro-S 与 Gyro-M 的首发文件（与钉住的同大小、不同 SHA-256）。
钉住的 Gyro-S 通过同样的一致性运行（16 个用例、0 失败）并经服务器正确回答。它没有与 CUDA
比较过。

**我们没有测的：**B 系列卡（`strata launch` 说它是新的并说明如何报告问题）、两块 Arc 卡
（第二卡专家助手拒绝 Gyro 包并说明）、以及 xe 驱动上的 Arc。Battlemage AOT 构建
（`bmg-g31`）能带 trellis 内核编译，但没有运行过。

trellis 解码内核以与 CUDA 内核相同的顺序做相同的整数与浮点运算（int8 码本、
q8_1 激活）。专家输入与 SwiGLU 输出的 Hadamard 旋转在卡上运行，提示词走分组 XMX 路径，
它把 trellis 类型解码进它的瓦片。卡缓存里的专家在卡上运行。未命中去 CPU 池或经 PCIe
链路，与每个包一样。

**检查。**`tq_sycl_parity <包> <model.gguf> [layer ...]`（另有 `--synthetic [--hadamard]
GU/DOWN` 与 `--bench GU/DOWN`）取文件的真实专家（层 0 到 3、10、20、30 与 47、各两个专家），
把卡与 float 参考和 CPU 路径比较。

| 检查 | 结果 |
| --- | --- |
| 解码内核对它们自身算术的主机回放 | 每位相等（3,840 个 gate/up 值中 0 个不同、7,680 个 down 值中 0 个不同；Gyro-S 与 Gyro-M、各 16 个用例） |
| 提示词反量化器对 fp16 码本 | 每位相等（490 万个值中 0 个不同） |
| 卡的 Hadamard 旋转对 CPU 的 | 逐位（fp16 形式在 3e-4 内） |
| 卡对 float 参考 | 相对 L1 误差 1.7 到 2.0e-2 内（3e-2 是每个专家类型得到的界） |
| CPU 路径对 float 参考 | 0.9e-2 内 |

卡与 CPU 路径在容差内一致，不是逐位。CPU 路径用 int16 码本与 Q8_0 激活，卡用 int8 码本
与 q8_1，如同 CUDA 上。

**对 CUDA。**Gyro-S 在 RTX 3060 与 A750 上、都带 64 个缓存专家、无 PCIe 份额与无 CPU 提示词
份额、十条 26 到 100 token 的提示词、48 个贪心 token 带 MTP 草稿：10 条中 7 条给出相同的
48 个 token。其余三条一致到第 9、9 与 6 个 token，然后在接近平局处不同。首 token KL 为
1.3e-4 到 1.1e-2，top token 总是相同。一条 1,406-token 提示词在两边给出相同的 16 个 token。

> **Measured on：**Arc A750 8 GB、Ryzen 5 5600X、62 GB RAM、setup 的配置（32K 上下文、
> 300 MiB 显存预留、4 的 MTP 草稿、PCIe 探测 10.4 GB/s）、5 个交错对的中位数、引擎 0.2.2
> 时代。

| | 结果 |
| --- | ---: |
| Gyro-S 提示词、1,406 token | 82.0 tok/s |
| Gyro-S 提示词、2,377 token | 101.9 tok/s |
| Gyro-S 提示词、20,000 token | 195 tok/s |
| Gyro-S 解码 | 15.8 tok/s |
| Gyro-M 解码（8K 上下文） | 14.2 tok/s (12.6 到 14.4)；提示词 1,406 token 时 62 tok/s |

解码速度是 CPU 与链路的。8 GB 时卡持有 24,576 个专家中的 410 个，所以每层每 token 约 15 个
专家来自 CPU 池（5 个 worker、AVX2、8 GB/s；trellis 解码受计算限制）、约 5 个经链路。
对带 trellis 专家的包，引擎以 12 GB/s 参考而不是 20 缩放 PCIe 份额（这里是 0.48 而不是
0.29）。卡的内核不是限制：每专家 20 微秒，对比 IQ3_S 的 18。

更小的提示词块给更多缓存专家留出空间，代价是提示词速度。在 1,406-token 提示词上，
`--prefill 1024` 给 1,090 槽、解码 +13%、提示词速度 -24%。`--prefill 512` 给 1,429 槽、
提示词速度 -36%。默认保持 `--prefill auto`。

**8 GB 上的 Gyro-M。**它的稠密权重更大（原生投影 2.9 GiB 对 1.9）。setup 的 32K 上下文下
卡差 750 MiB 才够一个缓存槽，引擎以那条消息停止。它用 `--max-context 8192
--vram-reserve-mib 100 --prefill 1024` 启动（412 槽）。12 GB 或更大的卡不需要那样。

**内存。**Gyro-S 需要显存与 RAM 合计约 27.6 GB。n-gram 表（28 GB）留在 SSD 上，所以在 Arc 上
setup 不为 Gyro 把 `--ple-io ram` 写进配置（对 i915 卡上的其他包它会写）。一次运行用了
约 24 GB RAM 作专家 arena。

## 在 Mac 上

Apple Silicon Mac 用 Metal 内核（`engine/metal/kernels`）运行 Gyro-S 与 Gyro-M，同样的已发布
文件与同样的 Hadamard 折叠包。Mac 需要什么、32 GB Mac mini 上的实测速度与检查了什么，在
[MAC.md](MAC.md#gyro-s-与-gyro-magentionai-的-trellis-专家)。setup：

```sh
./setup.sh --family gyro --model Gyro-S
```

应用与 `strata launch` 在 Gyro 模型下列出它。

## 手工安装

setup 替你运行这些步骤。手工进行时，从[源码检出](SOURCE_INSTALL.md)开始：

### 1. 构建

引擎构建不需要 llama.cpp 检出。

```sh
# NVIDIA. RTX 50 series: use CUDA 13 (CUDA 12.8 crashes the prompt path on sm_120)
cmake -S engine -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTRATA_ENABLE_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES=120
# AMD (experimental; in a non-root container add --group-add $(getent group render | cut -d: -f3),
# otherwise HIP finds no device)
cmake -S engine -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTRATA_ENABLE_HIP=ON \
  -DCMAKE_HIP_ARCHITECTURES=gfx1201
cmake --build build -j
python3 -m venv terminal/.venv && terminal/.venv/bin/pip install -r terminal/requirements.txt
```

### 2. 下载与打包

```sh
.venv/bin/pip install huggingface_hub hf_transfer
HF_HUB_ENABLE_HF_TRANSFER=1 .venv/bin/hf download agentionai/Qwen3.8-Flash-Next-Gyro-GGUF \
  Qwen3.8-Flash-Next-Gyro-S-TQ1_0.gguf --local-dir models
terminal/.venv/bin/python terminal/tools/iq_pack.py \
  --gguf models/Qwen3.8-Flash-Next-Gyro-S-TQ1_0.gguf --out packs/gyro-s --compat-bf16
build/native_expert_parity --load-check packs/gyro-s models/Qwen3.8-Flash-Next-Gyro-S-TQ1_0.gguf
```

包是 1.5 GB（稠密权重、tokenizer、Hadamard 与专家表）。专家从 GGUF 读取，所以把它留在
快的本地 SSD 上。`--load-check` 必须以 `0 failures` 结束。

### 3. 草稿头

```sh
terminal/.venv/bin/python terminal/tools/mtp_fetch.py fetch --out mtp
terminal/.venv/bin/python terminal/tools/mtp_pack.py --src mtp --experts q2_0 --out mtp/mtp-q2_0.gguf
terminal/.venv/bin/python terminal/tools/mtp_rt.py --gguf mtp/mtp-q2_0.gguf --out mtp/rt
cp terminal/data/draft_vocab.bin mtp/rt/draft_vocab.bin
```

### 4. 服务

保存为仓库根目录的 `strata-gyro-s.json`：

```json
{
  "exe": "build/strata",
  "args": [
    "--pack", "packs/gyro-s",
    "--native", "models/Qwen3.8-Flash-Next-Gyro-S-TQ1_0.gguf",
    "--expert-profile", "terminal/data/expert-profile.bin", "--expert-cache", "auto",
    "--prefill", "auto", "--spec", "4", "--spec-min-p", "0.5",
    "--mtp", "mtp/rt", "--max-context", "131072", "--kv", "int8"
  ],
  "cwd": ".",
  "tokenizer": "packs/gyro-s/tokenizer",
  "model_name": "gyro-s-strata",
  "log": "strata-gyro-s.log",
  "host": "127.0.0.1",
  "port": 8080
}
```

```sh
terminal/.venv/bin/python terminal/serve/server.py --engine strata --config strata-gyro-s.json --port 8080
```

Web 界面在 `http://127.0.0.1:8080`。API 客户端用 `http://127.0.0.1:8080/v1`（OpenAI）或
`/v1/messages`（Anthropic）。`--expert-cache auto` 按空闲显存定专家缓存大小。32 GB 卡
128K 上下文下它持有 24,576 个专家中的 23,464 个（22.9 GiB）。更小的卡持有更少，其余从
RAM 流式。

## 数值

- **解码**（Strata 自己的专家内核）经码本的一份 int8 副本（一个全局缩放，`tq_lut_i8`，
  相对 RMS 误差为码本标准差的 0.85%，远低于量化误差本身）读取 trellis 权重，对 q8_1
  激活。
- **提示词处理**以不同方式解码它们。FP16 路径用 fp16 码本（`tq_lut_f16`，GGML 自己的
  反量化器读取的那个）。MMQ 路径用 llama.cpp fork 的内核，它同样读 int8 码本。
- 因此解码与提示词结果在容差内一致，不是逐位。`native_expert_parity` 在解码内核上检查一个
  专家，对 GGML 的 float 反量化器与 float SwiGLU：相对 L1 误差低于 3e-2，即那里每个专家类型
  得到的界。它的 "bitwise equal" 行把 Strata 的一次解码与逐条目解码内核相互比较，不是对
  float 参考。
- Strata 自己对 trellis 类型的 CPU 内核（`src/kernels/cpu/tq_*.cpp`，AVX2 与 AVX-512、
  运行时挑选）在 AVX2 上每专家花 ggml-cpu 时间的约 45%，并为验证窗口的全部 token 把
  一个块解码一次（`build/tq_cpu_parity --bench` 在你的 CPU 上测量它们）。
  `STRATA_NO_TQ_KERNELS=1` 在默认构建中什么都不改：trellis 类型总是走这些内核。
  `STRATA_TQ_ISA=avx2` 或 `scalar` 封顶指令集。

## 已知限制

- 第二 GPU 上的提示词助手不为 Gyro 包运行。两卡 setup 仍运行层拆分与解码 peer。提示词
  peer 说它对 Hadamard 折叠包不使用，提示词留在第一块卡上。经 P2P 在 peer GPU 上的
  提示词处理没有端到端验证。
- 对 llama.cpp 的 token 一致性没有测过。
- `strata --tokens-file ... --max-new N`（基准模式）解码超出回答末尾 N 个 token。速度对比
  只到回答末尾为止。
- AMD：trellis 内核在 gfx1151（ROCm 7.2.1）上通过一致性，那里一次简短的端到端运行正确生成
  （28 到 31 token/秒）。没有速度调优或 RDNA4 速度运行。gfx1151 以外的 AMD GPU 带警告运行。
- Gyro-M：29.9 GiB 的专家在 KV 缓存旁边装不进 32 GB 卡的全部。`auto` 流式传输其余部分。

## 署名与许可

trellis 类型、Hadamard 旋转、CPU 与 GPU 内核以及打包步骤由 Laurent Zuijdwijk
（agentionai）在 agentionai/Strata `rc2`（MIT）中编写，并逐 commit 移植到这里、保留他的
署名。`engine/third_party/ggml/ggml-common-tq.h` 与 MMQ 实例来自 agentionai/llama.cpp
（MIT、ggml 作者）。权重是 agentionai 对 Qwen3.8-Flash-Next 的量化，按
Qwen Community License 1.0
（<https://huggingface.co/agentionai/Qwen3.8-Flash-Next-Gyro-GGUF/blob/main/LICENSE>）。

## History / older measurements

### 引擎 0.2.1 对 0.2.2（解码内核）

> **Measured on：**RTX 3060 12 GB、Core Ultra 7、Ubuntu、CUDA 13.4、默认 flag、5 个完整
> 引擎启动的交错对、钉住的 Gyro 文件。

| | 之前解码、tok/s | 之后 | 增益 | 4K / 20K 提示词 |
| --- | ---: | ---: | ---: | --- |
| Gyro-S | 54.3 | 62.5 | +15.2% | 不变 (0.996、1.000) |
| Gyro-M | 50.2 | 54.8 | +9.1% | 不变 (1.004、0.999) |
| Q2_0（未改） | 66.4 | 67.1 | 1.010（噪声） | 不变 (1.003、0.999) |

对改动前的 Q2_0：Gyro-S 54.2 对 64.4 tok/s（慢 16%）、Gyro-M 50.5 对 65.6（慢 23%）。
Gyro-S 在一块 Tesla P100 上经 `STRATA_TQ_STAGE` 变体提升 +30%（5 对）。

### XMX 提示词路径之前的 Arc A750

> **Measured on：**Arc A750 8 GB、setup 的配置、5 个交错对的中位数。

| | 之前 | 之后 |
| --- | ---: | ---: |
| Gyro-S 提示词、1,406 token | 40.2 tok/s | 82.0 tok/s |
| Gyro-S 解码 | 13.7 tok/s | 15.8 tok/s |

### 该移植对 agentionai 的 rc2（2026-10-15/16）

> **Measured on：**一块 AMD Radeon AI PRO R9700（gfx1201、ROCm 7）、四块中的一块、
> `--prefill auto --spec 4 --spec-min-p 0.5 --mtp --kv int8`、22K 上下文、交错对、中位数、
> Gyro 首发文件（2026-10-07）。A = agentionai/Strata rc2，B = 该移植（Strata 0.1.45 基）。

| B 的 ggml | 文件 | 解码 tok/s A / B | B 更快的对 | 提示词 4K ms A / B | 提示词 20K ms A / B |
| --- | --- | ---: | --- | ---: | ---: |
| agentionai fork | Gyro-S | 85.4 / 89.7 | 5/5 | 5418 / 5313 | 14358 / 13859 |
| agentionai fork | Gyro-M | 72.7 / 82.7 | 5/5 | 5183 / 5520 | 13421 / 14164 |
| upstream + overlay（成品引擎） | Gyro-S | 85.3 / 89.6 | 5/5 | 5413 / 5298 | 14372 / 13854 |
| upstream + overlay | Gyro-M | 72.6 / 82.6 | 5/5 | 5682 / 5524 | 15005 / 14160 |
| upstream、无 overlay（FP16 提示词路径） | Gyro-S | 85.3 / 89.6 | 5/5 | 5425 / 6939 | 14364 / 21677 |

没有 overlay 时，提示词比 rc2 的慢 28%（4K）到 51%（20K）。解码不受影响。恒等门槛
（10 条提示词、4096 与 20000 token 提示词）在 rc2 与该移植之间对 Gyro-S 与 Gyro-M 相同，
在拆分基与该移植之间对 Q2_0 与 IQ3_XXS 相同，在 AMD gfx1201 与 NVIDIA sm_86 上皆然。
打包步骤为 Gyro-S 写出与 rc2 的工具逐字节的文件。

### 作者的测量（rc2）

> **Measured on：**作者的机器、agentionai/Strata rc2、2026-10-02 至 04；贪心或所述采样、
> MTP 草稿 `--spec 4 --spec-min-p 0.5`、int8 KV。llama.cpp 是带 CUDA trellis 修复的
> agentionai fork。数字是他们的。

解码 token/秒、服务器协议（128K 上下文、`auto` 缓存、思考关、温度 0.7、top-k 20、
top-p 0.95、min-p 0.05、512 个新 token、3 次重复）：

| GPU 与文件 | 已缓存专家 | 散文 | JSON | 代码 | 拷贝 | Prefill 4K | Prefill 16K |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| RTX 5090 32 GB、Gyro-S、Strata | 23,463 | 131.7 | 200.1 | 195.2 | 201.8 | 3,456 | 4,883 |
| RTX 5090、Gyro-S、llama.cpp 带 MTP 草稿 | | 116.8 | 213.0 | 179.0 | 220.7 | 2,520 | 2,471 |
| RTX 5090、Gyro-S、llama.cpp 无草稿 | | 121.8 | 123.2 | 122.5 | 121.2 | | |
| RTX 5090、Gyro-M、Strata | 18,007 | 113.8 | 170.8 | 153.0 | 175.7 | 3,369 | 4,854 |
| RTX 3090 24 GB、Gyro-S、Strata | 15,756 | 31.8 | 45.2 | 42.2 | 45.1 | 1,402 | 1,863 |
| RTX 3090、Gyro-M、Strata | 11,811 | 27.8 | 39.4 | 34.4 | 37.7 | 1,363 | 1,910 |
| RTX 3090、Gyro-S、llama.cpp `-ncmoe 10`、32K、无草稿 | | 16.0 | 16.2 | 16.2 | 16.5 | 468 | 479 |

单条 34 到 177 token 的提示词、384 个新 token、`--max-context 16384`、Gyro-S、RTX 5090、
全部专家已缓存（2026-10-03）：散文 139.9、JSON 221.3、代码 209.0 tok/s。同卡上的 Gyro-M
配 llama.cpp 需要 `-ncmoe 8`，无草稿解码 70.8 tok/s。一次单卡 RTX 4090 冒烟运行
（Gyro-S、MTP 草稿、贪心）：代码 107.5、散文 84.3、JSON 76.3 tok/s。24 GB 上 CPU 要紧
（那台机器是 Zen 2 EPYC、仅 AVX2）。这些 Strata 行早于 Strata 自己的 trellis CPU 内核。

更小的专家缓存，在 RTX 5090 上模拟（2026-10-02、int8 解码内核之前）。真实的 8 或 16 GB
卡是更慢的 GPU、常在更慢的链路上：把这些行读作"它仍然可用"，不是对特定卡的预测。

| 专家缓存 | 散文 | JSON | 代码 |
| --- | ---: | ---: | ---: |
| 24,576 槽（全部专家） | 116.4 | 194.3 | 173.5 |
| 22,000 槽 | 111.4 | 175.7 | 166.1 |
| 9,000 槽（约 16 GB 卡的空间） | 81.4 | 74.0 | 96.8 |
| 3,000 槽（约 8 GB 卡的空间） | 48.0 | 52.4 | 57.9 |

两块 RTX 4090、无 NVLink 或 P2P（2026-10-04）：层拆分与 Gyro 一起工作，包括空闲卡的
提示词助手（`STRATA_PREFILL_HELP=1`），重复运行给出相同输出。带第二卡解码
（`--peer-device 1` 或 `--expert-cache-device1 auto`）与单 GPU 输出匹配。peer 卡上的
提示词处理需要 GPU 到 GPU 访问（NVLink 或数据中心 GPU）。没有它时 Strata 把提示词留在
第一块 GPU 上并记录 `no P2P`。