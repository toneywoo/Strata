# Unsloth UD-Q4_K_XL

> 译自 [docs/UNSLOTH_Q4.md](../docs/UNSLOTH_Q4.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向想用 Strata 运行 Unsloth 的 4-bit Qwen3.8-Flash-Next 文件（UD-Q4_K_XL）的人，以及
手工打包它的人。它同样覆盖 UD-IQ4_XS 与普通 Q4_0 文件。UD-Q5_K_XL、UD-Q6_K_XL 与 Q8_0 见
[UNSLOTH_Q6.md](UNSLOTH_Q6.md)。各 Unsloth 尺寸的质量、速度与图片在 [QUANTS.md](QUANTS.md)。

目标是 Unsloth 对其他包用的同一模型的 4-bit 量化：
[unsloth/Qwen3.8-Flash-Next-GGUF, `UD-Q4_K_XL`, revision `38bb39e`](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/tree/38bb39ee97821de2c9009abb7e93950eec396e66/UD-Q4_K_XL)。
"UD-Q4_K_XL" 是格式的混合，不是处处 Q4_K：

- 路由专家：gate/up 是 Q4_K（第 2 层 Q5_K），down 是 Q5_1（层 2、4、30、46、47 Q8_0）。
  它们共 71.7 GiB，约是 3-bit 模型的两倍。
- token 嵌入、输出头、注意力与共享专家投影、PLE key：Q8_0。
- 28.8 GB 的 PLE 表：IQ4_NL。

## 快速开始

运行 `strata launch` 选 **Qwen3.8-Flash-Next (Unsloth)**，或：

```sh
strata launch --family unsloth --model UD-Q4_K_XL
```

## setup 做了什么

- **专家放在哪里。**它的 72 GiB 再加 16 GiB 放得下时（约 88 GB 的 RAM），每个专家都进 RAM。
  RAM 更少的 PC 上、或统一内存 APU 上，setup 保留一个 RAM 预算：最热的专家在 RAM 里，其余
  从 SSD 上的 GGUF 读取。当它的文件（不含 n-gram 表）不超过你的显存与 RAM 合计时它放得下；
  那时菜单说 "fits"，否则说 "may run slower" 并且 setup 会问（默认否），
  `--model UD-Q4_K_XL --yes` 无论如何都安装它。
- **RAM 预算**是 PC 的 RAM 减 17 GB（64 GB 上 `--resident-budget-gib 47`；0.2.16 及更早：
  减 24 GB，40），至多是全部 71 GiB 专家。从 64K 上下文起，KV 缓存移到 RAM 时，它的大小
  从预算里出。setup 时 `--resident-budget-gib N` 设定另一个；保留更大的那个，并附一条它会
  带来什么风险的说明。读数在低于标称 3% 以内时向上取整到 PC 出售时的标称尺寸（"64 GB" 的
  Windows PC 读出 63.1 GiB、Linux 62.5 到 63.7：都给 47；60 GB 的 PC 给 43）。
- **哪个模式拿哪个数字（0.2.17）。**run config 里的 `--resident-budget-gib` 是 RAM 减 17 GB
  （64 GB 上 47）：Terminal（`strata launch`、`strata serve`、Docker）与应用的
  "Full performance" 用它运行。应用的 "Leave 20% for my work" 用更早规则的数字，即 RAM 减
  24 GB（64 GB 上 40；48 GB 上 24、32 GB 上 8），setup 把它写在旁边作为
  `"ui_budget_work_gib"`；应用在那个模式下用它启动引擎，且只对启动的副本（保存的 run
  config 保留第一个数字，所以同一文件的 Terminal 启动读它），"Full performance" 用第一个
  启动。两个数字相同时不写这个键（统一内存 GPU 两个都保留 24；96 GB 及以上把每个专家留在
  RAM），你向 setup 要过预算时（`--resident-budget-gib N`、config 的 `user_args` 里的一个、
  或对 `args` 的修改）也不写：两种模式都用你的，你的 `--ram-keep-gib`、
  `STRATA_RAM_KEEP_GIB` 或 `STRATA_RESIDENT_HEADROOM_GIB` 也一样。0.2.16 的 run config
  （setup 的 40、没有第二个数字）在新 Control 更新后的第一条命令时移动一次：40 变成 47
  并加上 `"ui_budget_work_gib": 40`，于是 "Leave 20% for my work" 保留 40（32 GB：
  8 -> 15 与 8；48 GB：24 -> 31 与 24）。你设的数字、统一内存 PC 与层拆分不动；较早的文件
  保留为 `.bak`。
- **下载。**下面四个分片来自固定的 revision `38bb39e`，可断点续传。Setup 按下面的表对每个
  分片检查一次大小与 SHA-256，并把结果记在文件的完成标记里。哈希错误的文件会被删除，于是
  下一次运行重新下载它。
- **打包。**`--compat-bf16`，并且从不生成 `experts.bin`（`--low-ram` 不适用）。
- **它写进默认值**（run config 的 `env`）：自 0.2.17 起在每个模式都是
  `STRATA_ROUTE_TAIL_SKIP=0`（tail skip 关）。在那之前它只在每个专家都在 RAM 的地方写它，
  且在 Linux AMD gfx12（R9700、RX 9000）上不写，那里引擎自己的默认（skip 开、排名 7）在
  运行：UD-Q4_K_XL 在那里解码快 6-16%，61 任务套件不变。`STRATA_ROUTE_TAIL_SKIP=7` 打开
  它（KL 与速度数字：[DETAILS.md](../docs/DETAILS.md#route-tail-skip-strata_route_tail_skip-off-by-default-since-0217)）。
  UD-Q4_K_XL 在配置里让 `STRATA_MMQ_KQ` 保持选择性开启（Linux gfx12 引擎自 0.2.10.1 起
  自己采用它）。Setup 不再写 `STRATA_HC_Q8`：在 NVIDIA 上，对以 Q8_0 携带它们的文件，引擎
  自己读文件自己的 Q8_0 hyper-connection 投影（更接近文件且更快），`STRATA_HC_Q8=0` 恢复
  BF16 读取。
- **上下文。**在低于 14 GB 的 GPU 上它推荐 8K，因为每 GB 的 KV 缓存就是一 GB 少缓存的专家。
- **GPU。**NVIDIA 或 AMD。预算模式下默认一块 GPU。多块 GPU 时每块卡缓存它自己层的专家，
  预算按完整的专家档案持有其余中最热的。Setup 会问；`--gpus 0,1` 直接接受拆分，多块 GPU
  上的启动保留 `--resident-budget-gib`。
- **图片。**低于 24 GB 显存时用 CPU 阅读器、24 GB 起用 GPU 阅读器，前提是包里有阅读器。
  这个文件不用实验性的速度投影。

## 文件

四个分片，合计 111,334,654,784 字节（111.3 GB）。分片 1 只放元数据。层 11 的 down 投影在
分片 2、它的 gate/up 在分片 3，这个引擎处理这种情况（`native_experts.txt` v4）。

| 文件 | 字节 | SHA-256 |
| --- | --- | --- |
| `Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf` | 10,946,624 | `4448186216b3af4cc558bbce2c3213f01608f8f8b2e5267a9767971dd3ec8082` |
| `Qwen3.8-Flash-Next-UD-Q4_K_XL-00002-of-00004.gguf` | 49,859,583,136 | `3f342f1c1580473f1ee94ddd5b28206e8c07a70fa1a366f59d1d6c922919a6c9` |
| `Qwen3.8-Flash-Next-UD-Q4_K_XL-00003-of-00004.gguf` | 49,376,141,504 | `56758f40269cad5cd9b0d3d6fbae0f40f6d5be6de49e4ab392dbe83157d9cbd3` |
| `Qwen3.8-Flash-Next-UD-Q4_K_XL-00004-of-00004.gguf` | 12,087,983,520 | `753bda48b98ba4f1636134a90a967de1b2d3908a236c026e464777342e53510a` |

把四个文件按这些名字放在同一个文件夹里。引擎从分片 1 的名字找到分片 2 到 4，缺一个分片是
一个点名它的错误。手工进行时，打包前检查文件（`sha256sum -c`，Windows 上 `Get-FileHash`）。
Hugging Face snapshot 的符号链接可用，前提是你传 snapshot 的文件名，而不是它指向的以哈希
命名的 blob。

## 需要什么

| | |
| --- | --- |
| 磁盘 | 四个文件 111.3 GB、包 1.4 GB、如果你还没有 MTP 草稿层约 6 GB。**没有 `experts.bin`**：引擎原地从 GGUF 文件读专家。NVMe SSD 很重要，因为既放不进显存也放不进 RAM 预算的专家每个 token 都要从它读取。 |
| 内存 | 它的文件（不含 n-gram 表）不超过你的显存与 RAM 合计，否则菜单说 "may run slower"；每个专家都在 RAM 需要约 88 GB RAM。RAM 预算持有最常用的专家，其余经 OS 文件缓存从 SSD 来。 |
| GPU | 12 GB 可行：权重、草稿层与缓冲之后，专家缓存在 RTX 5070 上以 4K 上下文持有 24,576 个专家中的 1,280 个（3.7 GiB）。 |

## 打包（手工）

构建 Strata，然后从仓库根目录（打包工具自带 GGUF 读写器）：

```sh
terminal/.venv/bin/python terminal/tools/iq_pack.py \
  --gguf /path/to/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf \
  --out packs/ud-q4_k_xl --compat-bf16
```

它花约 30 秒，写出 `index.txt`、`dense.bin`（1.4 GB）、`native_experts.txt`、tokenizer、
`conversions.json` 与 `compat-bf16.json`。**`--compat-bf16` 是必需的。**这个文件把 195 个
小投影（hyper-connection 的 up/down 矩阵、`output_hc_*` 与 PLE value）存为 Q8_0，而引擎按
BF16 读它们。没有这个 flag 打包器拒绝并什么都不写。有它时，它们被反量化并舍入到 BF16
（最近偶数）。不要加 `--experts-bin`：那会写出 77 GB 的这个模式不需要的专家副本。

## 数字：哪些是原生的、哪些是转换的

路由专家、token 嵌入、输出头、注意力与共享专家投影、PLE key 与 PLE 表按 GGUF 存的样子
使用。引擎有 Q4_K、Q5_K、Q5_1 与 Q8_0 的 GPU 内核与 CPU（ggml）路径。

引擎按浮点读取的小张量被转换。`conversions.json` 列出每一个的源类型与目标类型、方法、是否
精确、最大绝对误差与源字节的 SHA-256：

- 264 个 F32 张量（路由器、injection、SSM gate）的值本来就是 BF16 的，被精确地存为 BF16。
- 上面 195 个 Q8_0 投影被舍入到 BF16（最大绝对误差 0.0144，在 `hc_ffn_up`）。
- PLE 卷积（F32）在引擎加载它时收窄到 F16（最大误差 3e-8）。

这就是 Unsloth 的文件需要的兼容性。它不是原来的 BF16 checkpoint。输出在同一文件上与
llama.cpp 的匹配（[质量](#质量与-llamacpp-在同一文件上)）。

## MTP 草稿层

草稿层是基础模型的，其他包用的同一个。如果 setup 安装了 Strata，你就有它（`Strata-data`
里的 `mtp/rt`）。否则按 [ORCA.md](ORCA.md#准备) 所示构建（`terminal/tools/mtp_fetch.py`、
`terminal/tools/mtp_pack.py`、`terminal/tools/mtp_rt.py`，然后把 `terminal/data/draft_vocab.bin`
拷到 `mtp/rt/`）。

## 服务器

保存为仓库根目录的 `strata-ud-q4_k_xl.json`（或 setup 其他 `strata-*.json` 旁边），
`/path/to/` 指向**分片 1**。不需要 `--ple-gguf`：引擎按名字找到持有 PLE 表的分片
（`per_layer_token_embd.weight`，分片 2）。`--resident-budget-gib` 打开带 RAM 预算的 mapped
模式（它蕴含 `--mmap-experts`）。

```json
{
  "exe": "engine/strata.exe",
  "args": [
    "--pack", "packs/ud-q4_k_xl",
    "--native", "/path/to/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf",
    "--resident-budget-gib", "40",
    "--expert-profile", "terminal/data/expert-profile.bin", "--expert-cache", "auto",
    "--prefill", "auto", "--spec", "4", "--spec-min-p", "0.5",
    "--mtp", "mtp/rt", "--max-context", "8192"
  ],
  "cwd": ".",
  "tokenizer": "packs/ud-q4_k_xl/tokenizer",
  "model_name": "qwen3.8-flash-next-ud-q4_k_xl",
  "log": "strata-ud-q4_k_xl.log",
  "host": "127.0.0.1",
  "port": 8080
}
```

```sh
terminal/.venv/bin/python terminal/serve/server.py --engine strata --config strata-ud-q4_k_xl.json --port 8080
```

`engine/strata.exe` 是 Windows 上 setup 的引擎；自己构建的是 `build/strata`。专家档案是
基础模型的（`terminal/data/expert-profile.bin`）。它对同样的 48 x 512 个专家排名，并决定
GPU 缓存与 RAM 预算先拿哪些。

**选 RAM 预算 N。**Setup 用你的 RAM 减 17 GB（OS、引擎自身、126 MB 的路由器副本，以及
服务其余部分的 OS 文件缓存的空间）。64 GB 上是 47（0.2.16 及更早：减 24 GB，40）。引擎
检查可用 RAM，在 Windows 上还检查可用的提交容量。如果 N 超过较小值减 4 GiB 余量，它把 N
降到那个量减 256 MiB 边际，并报出哪个限制适用。N 以上的一切每个 token 都从 SSD 来，所以
N 是最要紧的设置；更大的预算在每次测量中都更快（24 / 32 / 40 GiB）。

在真实的 64 GiB 内存限制下（引擎读的 cgroup；UD-Q4_K_XL、一块带 8,171 槽专家缓存的
RTX PRO 4500 Blackwell、48 GiB 专家在缓存外；`phaseA-tests/bw/RESULTS-BW-D.md`）：

| 64 GB 上的 setup 规则 | N | 65K token 提示词中的 SSD 读取 | 4K token 提示词 | 解码、5 种均值 | 引擎 anon+shmem | 64 GiB 中空闲 |
|---|---|---|---|---|---|---|
| RAM 减 24（0.2.16） | 40 | 97.7 GB | 3,169 ms | 57.7 tok/s | 47.4 GiB | 16.6 GiB |
| RAM 减 17 | 47 | 37.0 GB | 2,873 ms | 84.2 tok/s | 54.7 GiB | 9.3 GiB |
| RAM 减 12 | 52 | 0.9 GB | 2,138 ms | 83.4 到 88.6 tok/s | 57.4 GiB | 6.6 GiB |

于是 "Full performance" 与 Terminal 在 N 47 时 64 中读出 9.3 GiB 空闲，"Leave 20% for my
work" 在 N 40 时 16.6 GiB（解码 84.2 与 57.7 tok/s）。

一个在引擎启动后拿走 8 GiB 的程序：N 47 与 40 继续运行，N 52 被内核杀死（引擎在启动时读
空闲 RAM，并当场而不是以后降低不放下的 N）。在 Windows 上引擎取可用 RAM 与可用提交的较小
者；对 `--resident-budget-gib` 它的余量是 4 GiB、边际 256 MiB，所以启动时可用 A GiB 的 PC
至多运行 N = A - 4.25（setup 不写 `STRATA_RESIDENT_HEADROOM_GIB`）：64 GB Windows PC
（读出 63.1）可用 55 GiB 时 N 47 站得住（空间 50.75），可用 50 GiB 时是 45.75，而 N 40
（"Leave 20% for my work"）从 44.25 GiB 可用起站得住。Setup 不算卡自己缓存里的专家：规则
对每块卡相同，N 超过缓存外专家的量也用不上（那块卡上 47.9 GiB、12 GB 卡上约 63 GiB）。

当驱动页锁定整个预算时，GPU 也经 PCIe 计算未命中的一部分，如同 resident 低 RAM 模式。
`STRATA_RESIDENT_PIN=0` 改用普通可分页内存，于是 CPU 计算每一个未命中。在 Windows 上分配
日志在分配前与失败后报出可用物理 RAM 与提交容量，因为空闲 RAM 本身不保证 Windows 能提交
所请求的内存。

**上下文。**KV 缓存从专家缓存拿显存，所以更长的上下文让解码更慢。12 GB 上 8K 是合理的
起点。`--kv int8` 把 KV 缓存的显存减半。

## 质量：与 llama.cpp 在同一文件上

> **Measured on：**Strata 0.1.32 时代的引擎对 llama.cpp 固定 commit `3cf0325`（CPU 构建、
> GGUF 内存映射）。Strata 以 RAM 预算 40 GiB、MTP 草稿层开、贪心与 `--adapt-every 100000`
> 运行。硬件没有记录在这一页上。

两边给同样的 token 序列，在每个位置各自写下它最可能的 20 个下一 token 及其对数概率。
Strata 用它的验证窗口（`STRATA_LOGPOS` 配 `STRATA_LOGPOS_TOPK=20`），llama.cpp 在一个批上
用 `llama_get_logits_ith`。每个位置：最可能的 token 是否相同（argmax 一致）、5 个与 10 个
最可能 token 中两边共有多少、KL 散度（llama.cpp 的分布对 Strata 的，在 llama.cpp 的 top 20
加一个装其余的桶上），以及序列在两者下的困惑度。

| token 集 | 位置数 | argmax 一致 | top-5 / top-10 重叠 | KL | 困惑度 Strata / llama.cpp |
| --- | ---: | ---: | ---: | ---: | ---: |
| 代码：Strata 对一个编程提示词的贪心回答（一个 Python 里的 LRU 缓存、56 token 提示词） | 400 | **99.0%** | 95.6% / 95.3% | 0.0008 | 1.067 / 1.070 |
| 思考：Strata 对一个推理谜题的贪心回答（带思考、55 token 提示词） | 324 | **97.5%** | 96.2% / 96.4% | 0.0016 | 1.107 / 1.106 |
| 一份 16K 提示词之后：Strata 对下面 16,384 个真实文本 token 的贪心续写（256 token） | 256 | 90.2% | 88.1% / 89.3% | 0.039 | 1.619 / 1.623 |
| 16K 提示词后的真实文本：这个仓库文档与代码 16,384 个 token 的最后 510 个 | 510 | 91.2% | 88.3% / 89.9% | 0.035 | 4.27 / 4.29 |
| 同样的 511 个位置、前面只有 512 个 token | 511 | 89.2% | 86.0% / 86.3% | 0.061 | 8.99 / 8.87 |

作为对比，[eddoursul/Strata](https://github.com/eddoursul/Strata) 在同一文件对 RTX 3090 上
的 llama.cpp 报出 98.2 到 99.3%（代码）、95.6 到 95.8%（思考）与 97.7%（16K 提示词之后）。

两者在接近平局处不同。在 llama.cpp 自己的两个最可能 token 的差距为 0.2 或更大处，Strata
在代码与思考回答的每个位置都选相同的 token（695 中的 695）。16K 提示词之后，它在差距 0.5
或更大的每个位置都如此（续写 144 中的 144、真实文本 254 中的 254）。长文档之后的文本比短
回答有更多接近平局（续写 256 个位置中 58 个、真实文本 510 个中 135 个的差距低于 0.2，代码
回答 400 个中只有 13 个），这就是它一致率更低的原因。困惑度在每个集里 3% 以内匹配。16K
提示词由 Strata 的批量提示词路径读取（15,872 token），其余经验证窗口。这些数字是 FP16
提示词路径的。用 MMQ 提示词路径（`STRATA_MMQ_KQ=1`）时，16K 提示词后的续写一致率为 92.2%
（KL 0.029，三次运行、相同）。

要重复它，在带 `--short-read`（覆盖要比较的位置）的 serve 引擎上设 `STRATA_LOGPOS=<file>`
与 `STRATA_LOGPOS_TOPK=20`。llama.cpp 那边是一个短程序，经 `llama_decode` 与
`llama_get_logits_ith` 写出同样的每位置 top 20。

## 选择性开启与开关（环境变量）

| 变量 | 作用 |
| --- | --- |
| `STRATA_LOOKAHEAD=0` | 关掉路由感知的预读（这个模式下默认开）。CPU 做一层时，一个线程把下一层的路由器用到这一层的输入上，并请 OS 读预测专家的页。只读页；回答相同。`STRATA_LOOKAHEAD_K` 设定每 token 的专家数（默认 10）。 |
| `STRATA_KQ256=1` | Q4_K / Q5_1 / Q8_0 专家的多 token AVX2 内核。与 ggml 的逐位相同，但实测没有更快，所以关。 |
| `STRATA_PARTIAL_PIN=1` | 把 RAM 预算最热的部分（至多 `STRATA_PARTIAL_PIN_GIB`、默认 24）注册到 GPU 驱动，于是 GPU 经 PCIe 计算未命中的一部分（`--pcie-frac`）。实测没有更快，且它改变那些专家的数字，所以关。 |
| `STRATA_FETCH_THREADS=N` | 回答时从 GGUF 读专家的线程（默认 8）。提示词路径有自己的：`STRATA_STAGER_THREADS`（这里默认 32）与 `STRATA_STAGER_RING`（128）。 |
| `STRATA_RESIDENT_PIN=0` | RAM 预算用普通可分页内存，引擎自己做的 RAM 副本也一样（见上）。 |

## UD-IQ4_XS

Unsloth 同一 revision 的 `UD-IQ4_XS` 在 setup 里是一个常规选项，Unsloth 家族的第一个尺寸：

```sh
strata launch --family unsloth --model UD-IQ4_XS
```

它位于 IQ3_S 与 UD-Q4_K_XL 之间。它的路由专家是 IQ3_S gate/up（一层 IQ4_XS）配 IQ4_NL
down（五层 Q8_0），共 59.5 GB。稠密部分（Q8_0 投影、IQ4_NL PLE 表、Q6_K 头）是
UD-Q4_K_XL 的。三个分片、93.7 GB：

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00003.gguf` | 10,946,624 | `5ce89370720f8bf90890f439361282104c1aa1482d4013bb9a50923e758e71a4` |
| `Qwen3.8-Flash-Next-UD-IQ4_XS-00002-of-00003.gguf` | 49,835,229,856 | `577a38a2392b40ca2193cea502e1d92f60b8cd370675d308e0ec21885d9daaa7` |
| `Qwen3.8-Flash-Next-UD-IQ4_XS-00003-of-00003.gguf` | 43,836,407,744 | `d4634e6d84f0ebb0940be15c90d3790bf6464e3dea3a1cddc567dc0e83ad8833` |

Setup 对它按 UD-Q4_K_XL 对待：同样的 RAM 预算规则（你的 RAM 减 17 GB，至多全部 55 GiB
专家，所以约 72 GB RAM 或更多的 PC 全部持有）、带 `--compat-bf16` 的打包、无
`experts.bin`、默认一块 GPU。它用原模型的图像编码器。

它在 Strix Halo（AMD gfx1151、128 GB 统一内存）上打包并运行，那里提示词在 8K 与 64K 以
约 820 token/秒读取，回答通过了 8K 与 64K 的检索检查。它没有在 NVIDIA 上测过；请报告你
看到的。

一条保真度说明适用于每个 `--compat-bf16` 包，UD-Q4_K_XL 也在内。包把文件的 Q8_0
hyper-connection 投影舍入到 BF16，在 Strix Halo 上那把困惑度放到比 llama.cpp 在同一文件上
高 6 到 9%（教师强制、短上下文）。在 NVIDIA 上引擎默认读文件的 Q8_0 值而不是舍入后的
BF16。6 到 9% 的差距是在 AMD 上测的。

## Q4_0 文件

这个模型的普通 `llama-quantize` Q4_0 文件以同样方式运行：如上用 `--compat-bf16` 打包分片 1
并把 `--native` 指向它。测过：
[bartowski/Qwen3.8-Flash-Next-GGUF, `Qwen3.8-Flash-Next-Q4_0`, revision `928589f`](https://huggingface.co/bartowski/Qwen3.8-Flash-Next-GGUF/tree/928589fdb66c6ff07f22ac561e3fbce76553548f/Qwen3.8-Flash-Next-Q4_0)
（3 个分片、100.6 GB）。它的路由专家 gate/up 与 down 都是 Q4_0，除了层 0 到 5 的 down 是
Q4_1。PLE 表与 token 嵌入是 Q4_0。包按存储原样提供 GGUF 里的 302 个张量，转换 362 个
（168 个精确、194 个舍入到 BF16、最大绝对误差 0.0156；1.23 GiB）。

Q4_0 专家内核在整数点积前把码居中（q - 8），如同 ggml-cpu 的 Q4_0 x Q8_0 点积那样，而不是
llama.cpp 的 CUDA 形式（不居中的码、减 8 倍 float 里的 Q8_1 块和）。Q4_1 沿用 Q5_1 内核、
没有第五个位。`native_expert_parity` 在这个文件上（层 0 与 5：Q4_0/Q4_1，层 20 与 47：
Q4_0/Q4_0）给出对 float 乘积的相对误差在 CPU 与 GPU 上都是 1.1 到 1.3e-2，CPU 对 GPU 在
Q4_0/Q4_0 为 1.1e-7、带 Q4_1 down 为 5e-4 到 1.1e-3。

> **Measured on：**一块 RTX 3060 12 GB（PCIe 3.0 x16）、Xeon E5-2696 v4、121 GiB
> DDR4-2400、Linux、CUDA 12.4。每个专家都在 RAM、`--max-context 131072 --kv int8
> --kv-resident 20480`、专家缓存 `auto`（1,960 槽、5.06 GiB）、提示词块 `auto`（6,144
> token）、贪心、`reasoning_effort` medium、一次一个请求。Strata 版本没有记录。

| 提示词 | 提示词读取 | 输出 |
| --- | --- | --- |
| 63 token（散文） | - | 25.4 tok/s |
| 111 token（代码） | - | 28.0 tok/s |
| 24,461 token | 787 tok/s | 24.0 tok/s |
| 67,934 token（藏在中间的一个事实：找到） | 737 tok/s | 26.4 tok/s |

一个编程提示词被正确回答。没有测过：与 llama.cpp 在这个文件上的一致、AMD、Windows，以及
bartowski 的 Swift-1.5 Q4_0（它的头部显示相同的格式）。

## 范围与验证

- 目标是 revision `38bb39e` 的 UD-Q4_K_XL 与 UD-IQ4_XS，以及普通 Q4_0 文件。其他量化用的
  格式这个引擎可能没有内核。引擎在启动时检查每层的格式，并点名拒绝不支持的。
- 测试：打包器的合成 4 分片与转换测试
  （`terminal/.venv/bin/python -m unittest discover -s tools -p test_iq_pack.py`）与 CTest
  `gguf_split_test`、`expert_layout_test`、`native_expert_parity_*`（对 ggml-cpu 的三对真实
  专家格式、Q5_1 的 min 项、Q8_0 行、Q4_0/Q4_0 与 Q4_0/Q4_1）。
- 没有验证：采样解码与长对话。请报告你看到的。

## 致谢

分片工件加载器、专家格式的 GPU 内核与 Unsloth 文件的打包沿袭
[eddoursul/Strata](https://github.com/eddoursul/Strata)（PR #245），它最先运行这些文件。
Q8_0 内核、按角色的分片列与 PLE 卷积的 F32 到 F16 修复来自 @gopinath87607 的 PR #255。
按角色的分片名也由 @jagsan-cyber 在 PR #247 中提出。量化是
[Unsloth](https://huggingface.co/unsloth) 的；模型是 Qwen 的
（[许可证](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)）。

## History / older measurements

### RAM 预算、12 GB 卡上的速度

> **Measured on：**RTX 5070 12 GB、64 GB RAM、Windows 10、AVX-512 CPU、UD-Q4_K_XL、一条
> 短贪心提示词、首次验证（2026-10-01、引擎 0.1.31/0.1.32）。

| RAM 预算 | 贪心输出 | 备注 |
| --- | --- | --- |
| 24 GiB | 5.1 到 5.2 tok/s（2 次运行、路由预读之前） | 每个验证轮从 SSD 读 2.2 GB（约 3.5 个 token） |
| 40 GiB | 7 到 8.5 tok/s（6 次运行：6.7 到 8.6、均值 7.9） | 每个验证轮从 SSD 读 1.1 GB、每 token 约 0.33 GB |

- 第一个回答在引擎启动后约 60 秒到来（RAM 预算在启动时从 GGUF 文件拷贝）。一条 30 token
  的提示词随后花 5 到 6 秒。
- 引擎 0.1.32 上一条 16K 提示词以 160 token/秒读取（15,873 个 token 99 秒），从 0.1.31 的
  57 token/秒（273 到 282 秒）上升，此前提示词路径开始以 32 线程、至多 128 个 blob 在途
  读取专家。
- 路由感知预读平均加了 +14%（6.9 到 7.9 tok/s）；约一半的 SSD 读取被预测到。
- 带 `STRATA_MMQ_KQ=1` 乘积花 4 分之一的 GPU 时间，但在这台 PC 上提示词无论如何都在等
  SSD（每 4K 块 29 秒）。
- 40 GiB 时时间花在哪里（`--stats`）：每个验证轮（3.5 个 token）约 550 到 750 ms 从 SSD
  读专家、约 75 ms CPU 的专家内核、约 13 ms GPU。
- 作为对比，IQ3_S（它的全部专家在 RAM）在同一台 PC 上写约 53 tok/s
  （[速度表](../docs/DETAILS.md#speed-measured)）。

### 带 RAM 预算的两块 GPU

> **Measured on：**RTX 3090（x16）+ RTX 3080 Ti（x4）、91 GB RAM、预算 64 GiB、引擎
> 0.1.41。

解码 45 tok/s，对 3090 单独的 38（auto 拆分给 x4 卡两层）；57.6 GiB 专家在 RAM、每请求
无文件读取。

> **Measured on：**2x RTX 3090、165 GiB RAM、一个不带 RAM 预算运行拆分的较旧引擎（全部
> 77 GB 专家在启动时装入 RAM）。

带预算时一块卡解码 31 tok/s，拆分 64 到 78 tok/s（128K 提示词时 55 tok/s），
`MemAvailable` 从不低于 68 GiB。