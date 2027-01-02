# 3x Tesla V100 上的 Qwen4-35B-A3B（q4_lite）

> 译自 [docs/QWEN4_35B.md](../docs/QWEN4_35B.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

Qwen4-35B-A3B 是 `qwen4exp` 架构上 `q4_lite` 形状的第一个公开模型。引擎有这个形状
（`-DSTRATA_GEOMETRY=q4_lite`）；已发布的 GGUF 需要先做三个转换。本页是在 3x
V100-PCIE-16GB（GPU 1-3、合计 48 GiB）、CUDA 12.6、引擎 0.1.73 上运行过的配方。

## 0. 单一引擎（0.2.32 发布；AMD 0.2.34 发布）

所有者决定：2026-12-14（NVIDIA、Intel Arc、Mac）与 2026-12-16（AMD）——每个 Qwen4-35B-A3B 情形都跑在主 `strata` 引擎上，任何包里都没有 `strata-q4-lite`。

| 后端 | Compact / Balanced / Ultra（`.strata`） | UD 与 GSQ-RCO GGUF 构建 |
|---|---|---|
| NVIDIA（CUDA） | 主 `strata`，总是如此：稠密的一半在安装时转换一次，路由专家就地从 `.strata` 文件运行（装不进卡的那些留在宿主 RAM、由 CPU 池运行）。没有关于卡、RAM、文件（v2 或 v3）、图片或同时多请求的规则。 | `strata` |
| AMD（HIP） | 主 `strata`，总是如此（0.2.34）：每种卡类、单请求或多请求（主路由的 `--batch N`；默认仍是一个请求，与 strata-q4-lite 时一样）。AMD 主路由上的 Loop 带它自己的门。0.2.33 只转移了带门的卡类（gfx12、gfx11 + gfx1151、gfx103），其余卡、多请求与 `STRATA_QWEN4_ON_MAIN=0` 仍保留 strata-q4-lite。 | `strata` |
| Intel Arc（SYCL） | 主 `strata`，总是如此，图片由包里的 CPU `strata-vision` 读（能力词 `strata_vision`；旧的 0.1.79 / 0.1.80 包没有读取器：图片关着，直到引擎更新），没有 Loop。层级列在 UD 构建之后，UD 构建仍是推荐。 | `strata` |
| Mac（Metal） | `strata` 通过转换后的 GGUF（不变） | `strata` |

- 代码里的开关是 `qwen4_family.Q4LITE_BACKENDS = ()`；打包里是 `package_engine.Q4LITE_PACKAGE_BACKENDS = ()`（含有 `strata-q4-lite` 的 q4_lite 包会被拒绝），且没有构建脚本构建它。hip 的 q4_lite 包需要 `MIN_RUNTIME`（0.1.84）：旧 Control 保留它的旧包。
- `component:strata-q4-lite` 是 `strata` 的 Qwen4 构建的包引用。
- 把旧程序显式指名作 `component:strata-q4-lite/strata-q4-lite` 的已保存运行配置会自动转到主引擎（应用里首次 Load、`strata models move-to-main`、`strata update`，或服务端启动本身：serve/qwen4_kind.move_before_start）；转移不下载任何东西，且启动绝不会运行 strata-q4-lite（转不了的转移用一行字结束启动）。已安装引擎旧于主路线（没有 `strata_on_main` 词）会把转移挡住，Models 页说"需要更新的引擎"。
- NVIDIA 上默认的同时请求数就是按 fit 定出的那个（`qwen4_family.parallel_for`：q4-lite 规则对该卡与上下文的数字、至多 8、批处理窗口）；AMD 上是一个（`MAIN_PARALLEL_DEFAULT_ONE`）。用户可以要更多（`--batch N`，见下文"主路由上同时处理多个请求"）。规则的输入与 q4-lite 的一样、照用：对主路线取保守一侧。
- `STRATA_QWEN4_ON_MAIN` 已退役（0.2.34）：没有代码读它。

## 1. 构建

```sh
cmake -S engine -B build-q4lite -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DSTRATA_ENABLE_CUDA=ON -DSTRATA_NATIVE_EXPERTS=ON -DSTRATA_BUILD_TESTS=OFF \
      -DSTRATA_EXPERIMENTAL_SM60=ON -DCMAKE_CUDA_ARCHITECTURES=70 \
      -DSTRATA_GEOMETRY=q4_lite
cmake --build build-q4lite --target strata -j 10
```

## 2. trunk 视图与打包

已发布的文件 `block_count` 是 41（40 个 trunk + 文件内的 MTP 块 `blk.40`），并使用
llama.cpp 的合并张量。写出 40 块的 trunk 视图，然后打包：

```sh
python terminal/tools/qwen4_split_gguf.py \
    --gguf Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf \
    --out  qwen4-35b-a3b-trunk40.gguf

python terminal/tools/iq_pack.py \
    --gguf qwen4-35b-a3b-trunk40.gguf --out pack-trunk40 --compat-bf16
```

`qwen4_split_gguf.py` 把 `block_count`、`nextn_predict_layers`、`compress_ratios` 与
`recurrent_layers` 切到 trunk，并按 llama.cpp 的顺序沿输出维拆分 `attn_qkv_gate` /
`ssm_beta_alpha` / `hc_*_down_inject`。量化行是自包含的，所以各部分是源的逐字节切片——
Q8_0/Q5_K/Q4_K/IQ4_XS 字节不重新量化。PLE/engram 表（`per_layer_token_embd.weight`、
11.5 GB、IQ4_NL）留在原来的分片 2，用 `--ple-gguf` 读取。

## 3. 运行

```JSON
{
 "exe": "build-q4lite/strata",
 "args": ["--pack", "pack-trunk40",
          "--native", "qwen4-35b-a3b-trunk40.gguf",
          "--native-dense-gguf", "qwen4-35b-a3b-trunk40.gguf",
          "--ple-gguf", "Qwen4-35B-A3B-UD-Q4_K_M-00002-of-00002.gguf",
          "--expert-profile", "expert-profile.bin",
          "--expert-cache", "auto", "--prefill", "4096",
          "--max-context", "32768", "--kv", "fp16",
          "--spec", "2", "--vram-reserve-mib", "512"],
 "gpu": [1, 2, 3], "layer_split": "auto",
 "env": {"CUDA_DEVICE_ORDER": "PCI_BUS_ID", "STRATA_NO_ARENA_THP": "1"}
}
```

`--native-dense-gguf` 必须点名 trunk 视图：只有 `--native` 时引擎也把 `--ple-gguf` 文件
加进稠密列表，于是它持有两次的每个张量都被当作重复拒绝。`--ple-gguf` 是**分片 2**
（持有 `per_layer_token_embd.weight` 的文件），不是分片 1。

专家档案是一个均匀的 40 x 256 排名（包的表；`tools/make_profile.py --no-base --n-layer 40 --n-expert 256`）。

## 4. 实测

3x V100-PCIE-16GB、层拆分 12/14/14（0-11、12-25、26-39）、`--kv fp16`、
`--prefill 4096`、Q4_K_M。`tools/strata_bench.py`、2 次运行、thinking 关：

| 测试 | 结果 |
| --- | --- |
| 聊天解码（100 token） | 100.6-104.3 tok/s、首 token 0.30-0.42 秒 |
| 4K 提示词 | 2,550-2,626 tok/s、首 token 1.55-1.60 秒 |
| 16K 提示词 | 4,490-4,756 tok/s、首 token 3.41-3.61 秒 |
| agent 回合解码 | 98.8 tok/s 中位、缓存命中 70.7% |

原生上下文（`--max-context 1048576 --kv int8 --kv-resident 20480`）：1,048,576 个 cell
活动；一条 1,035,830 token 的提示词在以 2,883 tok/s 读取 560,694 个新 token 后
（475,136 个复用）正确回答了它的 needle，解码 110 tok/s。480,822 token 提示词：
4,583 tok/s、87 秒。94,518 token 提示词：6,327 tok/s、15 秒。全上下文钉住的 K/V 是
3.09 GiB。

原始报告：[2026-12-03-qwen4-35b-a3b-3x-v100](../docs/bench-results/2026-12-03-qwen4-35b-a3b-3x-v100/README.md)。

## 5. 草稿与 KV 格式

- **MTP 与 DFlash2 草稿。**模型内置的 MTP 块（`blk.40` / `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf`）与
  `RadixArk/Qwen4-35B-A3B-Dflash2` drafter 都在统一 `strata` 引擎上原生支持，支持 NVIDIA（CUDA）、
  AMD（HIP）、Intel Arc（SYCL）与 Apple Silicon（Metal）。查找草稿（宽构建上 `--lookup-max-t 12`）
  与草稿模型并行运行、或没有草稿模型时运行。
- **KV 格式。**`--kv fp16|int8|fp8|k8v4|q4_0`。只有 10 个全注意力层有缓存（2 个 KV 头 x
  256），所以缓存很小：每 token fp16 20,480 B、int8 与 fp8 10,560 B（每 64 个值一个 fp16
  缩放）、k8v4 8,160 B（int8 K、旋转的 4-bit V）、q4_0 5,760 B；32K token 时
  0.62 / 0.32 / 0.32 / 0.25 / 0.18 GiB、256K 时 5.0 / 2.6 / 2.6 / 2.0 / 1.4 GiB。fp8 是
  E4M3、用 int8 池布局（CUDA、随 q4_lite 几何构建）。在 UD-Q4_K_XL 上测得（RTX A6000、
  36 个探针、对同一引擎 fp16-KV 运行的 KL）：int8 0.0070、fp8 0.0080、k8v4 0.0101、
  q4_0 0.0113；4K 与 32K 的 needle 在每个格式中都找到；int8 提示词处理最快（32K 时
  3,604 对 2,841 tok/s）、解码在噪声内相同。这条路径推荐的默认是 int8。

## 6. 多 GPU 与并行槽（全部实测）

每次运行都是 `--kv int8`、thinking 关、GPU 1-3（GPU 0 留给生产的 NAMD 任务），标配
`strata_bench.py` 套件，除非标了 "concurrency"（经 `/v1/chat/completions` 的 8 个同时
128 token 请求）。

### 默认套件、一次一个请求（c=1）、256K 上下文

| 卡 | 聊天解码 | 4K 提示词 | 16K 提示词 | agent 解码 |
| --- | ---: | ---: | ---: | ---: |
| 2x V100 | 101.7 tok/s（TTFT 0.28 秒） | 2,548 tok/s（1.61 秒） | 4,083 tok/s（3.98 秒） | 96.7 tok/s |
| 1x V100 | 77.8 tok/s | 2,498 tok/s | 2,606 tok/s | 81.0 tok/s |

原始报告：[2x V100](../docs/bench-results/2026-12-03-qwen4-35b-a3b-2x-v100/README.md)、
[1x V100](../docs/bench-results/2026-12-03-qwen4-35b-a3b-1x-v100/README.md)。

### 并行流（3x V100）

| 配置 | KV 合计 | 每流 | 合计解码 | 每流 |
| --- | ---: | ---: | ---: | ---: |
| 4 槽、合计 256K | 262,144 | 65,536 | 166.6 tok/s | 47-72 tok/s |
| 8 槽、合计 256K（mini） | 262,144 | 32,768 | 205.0 tok/s | 28-50 tok/s |
| 8 槽、合计 1M | 1,048,576 | 131,072 | 200.2 tok/s | 24-51 tok/s |

8 槽 1M 的运行把 K/V 保持在每槽 1.29 GiB 的钉住 RAM（合计 10.3 GiB）、专家 arena 在 RAM，
落在三块卡 16 GiB 中的 10.2 / 11.5 / 13.1 GiB。同样 256K/8 槽的两块卡：合计 218.5 tok/s、
用了 13.9 / 14.5 GiB。

### 主路由上同时处理多个请求（`--batch N`，NVIDIA）

跑在主 `strata` 引擎上的层级（装不进卡的 v3 Compact 与 Balanced、NVIDIA 上已安装的 v2 文件）用引擎的批处理槽同时接多个聊天（`"parallel": N`、Terminal 的 `--parallel N`、应用的 Concurrent requests；服务器写 `--batch N`，至多 8 槽）。MTP 草稿器在一个聊天活动时运行；多个聊天时，每个聊天每步解码一个 token（`--batch-mtp` 是选择性开启的，而且在每个专家都在显存里时没有起作用）。图片在任何聊天里都能用；读取器跑在槽旁边。槽的 K/V 按需映射（引擎自 0.1.80 起对 `.strata` 层级的默认）：此前每个槽预留整个上下文（128K 时 1.55 GiB），24 GB 卡上 4 个聊天每个只跑 17 tok/s。

实测于 2026-12-14，RTX 4090 24 GB、Linux、v3 Compact、经真实服务器（`serve/server.py --engine strata`）、greedy、思考关、200 token、N 个聊天一起起动、提示词约 1K 与 8K token、一次热身之后三次重复、取中位数。合计 tok/s 包含读提示词；每聊天解码 tok/s 在 1K 提示词处。卡被 VRAM 压舱限制在 16 与 12 GB。

| 卡 | N | 主路线，合计 1K / 8K | 主路线，每聊天 | strata-q4-lite `--parallel N`，合计 1K / 8K | q4-lite，每聊天 |
|---|---|---|---|---|---|
| 24 GB | 2 | 182 / 89 | 117 | 170 / 84 | 105 |
| 24 GB | 3 | 218 / 94 | 96 | 214 / 98 | 88 |
| 24 GB | 4 | 239 / 95 | 80 | 245 / 103 | 79 |
| 16 GB | 2 | 145 / 76 | 95 | 120 / 46 | 80 |
| 16 GB | 3 | 163 / 62 | 73 | 123 / 40 | 58 |
| 16 GB | 4 | 181 / 82 | 64 | 120 / 36 | 45 |
| 12 GB | 2 | 106 / 63 | 71 | 51 / 15 | 40 |
| 12 GB | 3 | 117 / 66 | 54 | 56 / 16 | 28 |
| 12 GB | 4 | 122 / 66 | 42 | 43 / 13 | 15 |

回答：全部专家在显存里时，四个聊天里有三个在 greedy 解码下与它们单独跑的回答相同（引擎的 `tools/batch_test.py`、200 token、4 槽与 2 槽）；第四个在批处理窗口的第 7 个 token 处翻转，旧的静态槽在 2 槽时也一样。专家装不进卡的地方，CPU 与 GPU 的舍入误差表现不同，一个聊天的 token 可能随运行而不同。

## 7. 8 条流合计 2M 的 KV（优化过程）

目标：8 槽 x 262,144 cell = 合计 2,097,152、int8 KV、KV 钉在 RAM、prefill 强、解码对多个
用户良好。配置：`strata-qwen4-35b-a3b-2m-8s.json`（8 槽、`--kv int8 --kv-resident 20480
--prefill 2048 --no-prefill-borrow --vram-reserve-mib 256`、
`STRATA_BATCH_DECODE_SHARE=2.0`、GPU 1-3）。

`--expert-cache auto` 装得下**全部 10,240 个档案对**（3,072 + 3,584 + 3,584 槽、
5.31 / 6.34 / 7.11 GiB），所以没有专家未命中留给显存去买；每卡空出的 2.4-4.5 GiB 是提示词
路径的余量。卡在 16 GiB 中的 11.5 / 12.8 / 13.6 GiB。

### 长解码（每条 512 个新 token）

| 流数 | 合计 | 每流 |
| ---: | ---: | ---: |
| 4 | 145-181 tok/s | 62-75 tok/s（一个 42 的离群值） |
| 8 | 224-250 tok/s | 35-58 tok/s |

c=4 是每流的甜蜜点（62-75 tok/s、256K 上下文时 50-60 的目标）；c=8 用每流换合计吞吐。

### 一个读者 + 写者（3 条流解码时的 45K token 提示词）

读者以约 5,900 tok/s 运行（44.6K token 7.5 秒），写者在此期间跌到 9-33 tok/s（各次运行
合计 28-65）。这是计算争用、不是专家缓存颠簸：每个专家都常驻。试过并测过、没有一个修好
它：`--batch-groups 2`（单独更差）、`--prefill 8192`（提示词速度相同、单独更差）、
`STRATA_BATCH_DECODE_SHARE=2.0` + `--no-prefill-borrow`（这里没有收益）。在一个 prefill
块内交错解码是下一个引擎改动、不是一个 flag。

## 8. 8 个并发用户的生产配置

`strata-qwen4-35b-a3b-2m-8s.json`：8 槽 x 262,144（合计 2M）、`--kv int8 --kv-resident
65536`、`--prefill 2048`、`--no-prefill-borrow`、`STRATA_BATCH_DECODE_SHARE=2.0`、
`--vram-reserve-mib 256`、GPU 1-3。全部 10,240 个专家对常驻；卡在 16 GiB 中的
11.8 / 13.1 / 15.1 GiB。

| 负载（512 token 解码） | 合计 | 每流 |
| ---: | ---: | ---: |
| 4 条流 | 136-176 tok/s | 51-81 tok/s |
| 8 条流 | 232-266 tok/s | 38-54 tok/s |

### 已知限制：写者旁边的一个读者

在 3 条解码流旁边读一条 45K token 提示词仍把写者拖慢到 9-33 tok/s（读者约
5,900-6,000 tok/s）。不是缓存问题：每个专家都常驻。测过并否定：`--batch-groups 2`
（单独解码 -25%）、`--batch-groups 1`（读者 2,061 tok/s、写者 4.5）、
`--prefill 512`/8192、decode-share 4.0、`STRATA_BATCH_YIELD_CHUNKS=1`，以及服务器侧的
解码感知 BYIELD（流水线读取——`--batch-groups > 1` 用的就是它——按设计从不让出；非流水线
路径端到端慢约 3 倍）。

修法是引擎级的 continuous batching：把一个 prefill 片段拆成子片段、在它们之间于*流水线内*
运行一个解码窗口、每步带一个 token 预算（SGLang/vLLM 的 chunked-prefill 模型），而不是
流水线外的一个计时器。这里没有为此发布引擎改动；上面的测量是它的基线。

## 9. MTP 草稿层（已发布的 sidecar）

已发布的 `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf` 是一个完整的 `blk.40` + `nextn.*` 块、不是
Flash-Next 的 `fc_*` 布局。`tools/mtp_qwen4_rt.py` 不改引擎地把它转换成草稿器运行时：

- `nextn.eh_proj` `[2N, N]` 被拆成 `fc_embedding`（列 0..N-1、应用到 `enorm(e)`）与
  `fc_hidden`（列 N..2N-1、每个 hc 流）：`eh_proj·[e;h] = E·e + H·h`，这正是运行时已经
  计算的。
- `hc_attn_*` / `hc_ffn_*` 变成 `attn_hyper_connection.*` / `mlp_hyper_connection.*`；
  sidecar 融合的 `down_inject` `[hc_dim, hc_lr+hc]` 被拆成 down 矩阵与 4 行 inject。
- `nextn.hc_head_*` 变成 `hyper_connection_mixer.*`；`ffn_*_shexp` 变成
  `mlp.shared_expert.*`；256 个 Q8_0 gate/up/down 专家被切片成原生的 `[gate | up | down]`
  blob（0.86 GB）。

运行：`python terminal/tools/mtp_qwen4_rt.py --gguf MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf
--out mtp/rt`，然后 `--mtp mtp/rt --spec 4`。草稿器占 1.96 GB 显存；带
`STRATA_MTP_STAGE0=1` 它坐在第一块卡上。

实测（标准套件、c=1、256K 上下文、int8；MTP 对无 MTP）：

| 卡 | 聊天解码 | agent 解码 | 4K 提示词 | 16K 提示词 |
| --- | ---: | ---: | ---: | ---: |
| 2x V100 | 116.8 对 101.7 tok/s（+15%） | 122.6 对 96.7（+27%） | 2,443 对 2,548 | 3,794 对 4,083 |
| 1x V100 | 82.7 对 77.8（+6%） | 102.5 对 81.0（+27%） | 2,406 对 2,498 | 2,527 对 2,606 |

`--spec 4` 时草稿接受率是 40.3%（冒烟请求中 129 个草稿、52 个被接受）。解码为主的工作
获胜；长提示词为验证窗口付出几个百分点。

原始报告：[2x MTP](../docs/bench-results/2026-12-03-qwen4-35b-a3b-2x-v100-mtp/README.md)、
[1x MTP](../docs/bench-results/2026-12-03-qwen4-35b-a3b-1x-v100-mtp/README.md)。

### 显式独立 MTP sidecar、手动 BF16 拉取与 12 月 7 日（`1207`）笔记

- **版本之间显式的独立 MTP sidecar。** 要在 Strata 两个版本之间测试或钉住一个更新或自定义的
  MTP 检查点而不改钉住值，给 `terminal/setup.py` 传 `--mtp-sidecar PATH`，或设
  `STRATA_QWEN4_MTP_SIDECAR=PATH`（`--gguf-file mtp=PATH` 不是 sidecar：应用那样传的是
  文件夹扫描认出的文件）。优先级为 `--mtp off` > `--mtp-sidecar` >
  `STRATA_QWEN4_MTP_SIDECAR` > 钉住的默认。支持的输入：独立 `.gguf` sidecar（经
  `tools/qwen4_mtp_rt.py --experts native` 打包进 `<prepared>/mtp-rt-sidecar`）、独立
  `.safetensors` MTP 检查点（用 `--experts q8_0` 打包）、已含 `dense.bin` 的已打包运行时
  文件夹（原样直接使用、不改它）、或面向 `.strata` / Mac Metal 构建的 `.strata` MTP
  sidecar。Setup 把 `qwen4_mtp_sidecar` 记进运行配置，因此显式 sidecar 绝不会被自动的
  `strata drafting refresh` / `--refresh-draft-layer` 覆盖。
- **手动 BF16 MTP 拉取、Unsloth `252c8a4e` 钉住与分片 1 就地嫁接。** 要只经 HTTP 范围请求
  从 Qwen4-35B-A3B 拉取 31 个 BF16 `mtp.*` 张量（`1,717,249,536 B`），给
  `terminal/tools/mtp_fetch.py` 传 `--family qwen4-35b-a3b`（或 `--family qwen4`）：
  `python terminal/tools/mtp_fetch.py fetch --family qwen4-35b-a3b --out <dir>`
  （省略 `--family`/`--repo` 时默认 `Qwen/Qwen3.8-Flash-Next`）。Strata 钉住 Unsloth
  `252c8a4e`（`1207`）的分片 1 与独立 MTP sidecar，同时继续接受更早的 `85a51187`（`1204`）
  文件而不重新下载，因为 `blk.0..39`、`output`、`token_embd`、三个 PLE 分片 2 文件与
  `mmproj-BF16.gguf` 在两个修订之间逐字节相同。对于直接在 Unsloth 分片 1 GGUF 里读
  `blk.40.*` 的外部工具，Unsloth 的 `MTP/graft_mtp.py` 只就地修补 `blk.40.*`、之后干净地
  通过校验；把 `strata launch --model-path` 指向本地 Qwen4-35B-A3B GGUF 时，要同时
  传 `--family qwen4-35b-a3b --model <QUANT>`。
- **Docker Compose 笔记。** 在 Docker Compose 里添加或更改草稿器挂载（如 `/mtp`）时，用
  `docker compose up -d` 重建容器而不是 `docker compose restart`：`restart` 复用现有容器
  及其原始挂载。
- **12 月 7 日（`1207`）`q4_0` 打包与 `--spec` 笔记（RTX 5090 成对 A/B、`UD-Q4_K_XL`、
  `--kv int8`、`--spec-min-p 0.5`）。** 用 `tools/qwen4_mtp_rt.py --experts q4_0` 打包
  `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf` 把 MTP 运行时从 `923.4 MB` 缩到 `520.7 MB`
  （`-402.7 MB` 显存，为 `UD-Q4_K_XL` 上 `+193` 个常驻专家、`UD-IQ4_XS` 上 `+236` 或
  `UD-IQ3_XXS` 上 `+291` 腾出空间），同时 `T=0` 下快 `+2.0%`（`848.7` 对 `831.5 tok/s`、
  草稿接受率 `87.3%` 对 `87.0%`，相等或更高）。Strata 全局保留
  `qwen4_fit.MTP_SPEC_DEFAULT = 3`，因为 12-24 GB 的卡在 `--spec 4` 下散文或代码可能倒退；
  在 RTX 5090 这类高带宽 32 GB+ 卡上，`--spec 4` 配 `--spec-min-p 0.5` 在 `T=0` 下提升
  `+7.3%`（`777.0 -> 833.9 tok/s`，6/6 工作负载）、`T=0.6` 下提升 `+7.1%`
  （`693.6 -> 742.9 tok/s`）。

## 10. CPU 上的视觉（图片阅读器）、常驻 RAM

Qwen4-35B-A3B 附带 `mmproj-BF16.gguf`（0.9 GB、`qwen3vl_merger`）。与这个模型一起工作的
阅读器是 0.2.25 的自有塔 `strata-vision`（里面没有 llama.cpp）；0.1.59 的 `strata-vision`
二进制在文件的 `qwen4` tokenizer 上失败（"unknown pre-tokenizer type"）。从源码树构建它：

```sh
cmake -S terminal/tools/vision -B build-vision -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTRATA_PORTABLE=OFF
cmake --build build-vision --target strata-vision -j 8
```

在 CPU 上运行它并保持常驻（不占显存、图片之间不卸载）：

```json
"vision": {
  "exe": "build-vision/bin/strata-vision",
  "mmproj": "mmproj-BF16.gguf",
  "model": "qwen4-35b-a3b-trunk40.gguf",
  "gpu": false, "max_tokens": 300, "threads": 28
}
```

该节存在时服务器给引擎的参数加上 `--vision`。用一张四象限图片验证过：
"Top-left: Red / Top-right: Green / Bottom-left: Blue / Bottom-right: Yellow"，编码 + 回答
1.0 秒、阅读器 916 MB RSS、`/health` 中 `images: true`。

### 并发读取 + 解码（`STRATA_PIPED_CONCURRENT=1`）

引擎的读者线程路径（`generate.cpp:21161`、在 BATCHING.md 中有文档）在提示词被读取时解码。
它在早先的运行中没有开；打开它时：

| 混合负载 | 写者此前 | 写者现在 | 读者现在 |
| --- | ---: | ---: | ---: |
| 3 个写者 + 一次 45K 读取 | 9-33 tok/s | **29-47 tok/s** | 4,442 tok/s（原 5,900） |
| 7 个写者 + 一次 45K 读取 | 7-14 tok/s | **22-38 tok/s** | 4,260 tok/s（原 5,900） |

单独吞吐不退步；8 条流的 512 token 解码达到**合计 277.7 tok/s**（测到的最佳）、4 条流
132 tok/s、每流 53-72。代价在读者：槽解码期间它读得慢约 25%。这是对"一个用户的读取
不得停下其他人"的零引擎改动回答；离线的 chunked-prefill 工作（块之间的一个解码窗口）
只在剩余差距要紧时才需要。

## 11. 混合负载矩阵、拆分平衡与 DFlash2

全部在 2M/8 流配置上（8 x 256K、int8、KV 钉住、MTP、视觉、
`STRATA_PIPED_CONCURRENT=1`）。写者解码一个强制的 600 token 计数提示词（无提前 EOS）；
读者发送一条唯一的约 45K token 提示词。

| 写者 + 读者 | 写者各自 tok/s | 读者提示词 tok/s |
| --- | ---: | ---: |
| 8 + 0 | **51.7-54.1**（稳定合计 407-412；重启后第一次运行 317） | - |
| 7 + 1 | 34.2-37.0 | 3,166 |
| 6 + 2 | 32.4-32.8 | 4,156 / 4,405 |
| 5 + 3 | 34.0-34.4 | 4,210 / 4,446 / 5,188 |
| 4 + 4 | 41.0-41.5 | 4,133-5,201 |

8 写者的运行是目标：**256K 上下文时每流 52-54 tok/s**（合计 407-412 tok/s；热运行）。
读者让写者付出吞吐（它们共享卡），但带 `STRATA_PIPED_CONCURRENT=1` 没有写者跌到约
32 tok/s 以下。

**拆分平衡。**`--layer-split 12,28`（CUDA1 上 16 层、头卡 CUDA2 上 12 层）测得合计
389.9 tok/s、每流 50.4-53.9——比自动拆分的稳定 407-412 略*差*。`--batch-mtp` 在层拆分上
被拒绝（"the pipelined groups run no slot drafts"）且测得 315.7。两者都保持关。

**DFlash2。**`RadixArk/Qwen4-35B-A3B-Dflash2` checkpoint（395M、5 个 GQA 层、taps
`[19,23,27,31,35]`、宽度 8、Apache-2.0）用 `tools/dflash2_pack.py` 打包：81 个张量、
405.4 MB（`--q4_0`）或 222.7 MB（`--q4_0 --q4_0-selector`），taps 随包携带、由
`df2.tap_layers()` 读取。第 13 节覆盖 `strata`（GGUF）与 `strata-q4-lite`（`.strata`）上
选择性开启的 NVIDIA 支持、服务器键与 block-input tap；上面 V100（`sm_70`）的数字是不带
槽草稿的裸解码。

## 12. 16 x 128K 配置（更多用户、相同合计 KV）

16 槽 x 131,072 = 合计 2,097,152 个 cell、`--kv int8 --kv-resident 20480`、16K 回答上限、
视觉关。对第一次 16 槽尝试的胜利是**拆分与 prefill 块**、不是新的引擎代码：

- 拆分 **12,28**（CUDA1 层 12-27、CUDA2 28-39 + 头）而不是 auto：每个阶段的专家缓存现在
  持有它的全部对（4,096 / 3,072），16 个写者**合计 477.4 tok/s、每流 30.6-33.4**（auto 是
  435.9 / 28-30；`--batch-groups 4` 是 413.0；prefill 4096 是 425.0；prefill 8192 +
  kv-resident 65536 是 162.3）。
- prefill 2048 在这个槽数下仍是最好的块。

**Prefill（唯一的 32K 提示词、8 并发）：**每流 5,464-5,817 tok/s、**总体 5,238 tok/s**。
**16 条流 x 约 45.7K token 提示词（64K 上下文配置）：**合计 prefill **5,214 tok/s**，然后
128 token 回答的**每流解码 39.4-46.4 tok/s（一个 88.3 的离群值）= 合计解码 751 tok/s**。
从 8 条流发送的一条固定提示词返回逐字节相同的回答（对话缓存命中使它的实测 prefill 数字
没有意义，所以只报告相等性）。

### 16 槽混合矩阵（128K 槽、拆分 12,28、prefill 2048）

写者强制 600 token 解码；读者发送唯一的约 45K 提示词。每流数字是每个请求自己的引擎计时。

| 写者 + 读者 | 写者各自 tok/s | 读者各自 tok/s |
| --- | ---: | ---: |
| 16 + 0 | 30.6-33.4 | - |
| 15 + 1 | 28.9-33.6 | 4,051 |
| 14 + 2 | 23.5-34.5 | 3,849-3,994 |
| 8 + 8 | **35.1-35.9** | 5,180-6,120 |
| 4 + 12 | **78.2-80.1** | 5,852-6,296 |

均等混合是最好的写者体验：八个槽解码时八个读者串行 prefill 对写者没有代价（每个
35+ tok/s、高于全解码的 30.6-33.4），且每个读者仍以 5.2-6.1K tok/s 读取。更少的写者换来
快得多的每流解码（4+12：78-80 tok/s）。这是要优化的配置。

## 13. 经服务器的 DFlash2：选择性开启的 NVIDIA 草稿、配置选定的包与 Qwen4 的 tap

**NVIDIA（`sm_75+`）上的内置选择性开启支持。**MTP 在所有地方仍是 Qwen4-35B-A3B 的 `Auto`
默认；在 NVIDIA GPU（`sm_75+`、Turing 到 Blackwell 与 DGX Spark `sm_121`）上用户可以在应用
的 Drafting 菜单里选择 **DFlash2**（run config 里的 `"drafting": "dflash2"`，或
`strata drafting fetch` / `strata launch --drafting dflash2`）。Control 把
`RadixArk/Qwen4-35B-A3B-Dflash2` 钉在 revision
`e2d573467f835d61d460885e34eb2b0fdd52f187`（Apache-2.0），校验 `config.json` 与
`model.safetensors` 的 SHA-256，打包 `qwen4-35b-a3b-dflash2.q4_0.pack`（405.4 MB、81 个
张量），并在本地把它的 selector 码本转换成 `qwen4-35b-a3b-dflash2.q4_0-selq4.pack`
（222.7 MB），带一个 `.ok` 标记，位于 `<data_dir>/dflash2/` 下（与 Flash-Next 的包文件分开，
于是两个家族在一个数据文件夹里共存）。

选定 DFlash2 时两个 NVIDIA Qwen4 引擎程序都原生运行这个包（未选定时与 `0.1.76` 保持
逐字节相同）：

- **`strata`（GGUF 构建：Unsloth `UD-*` 与 ISTA-DASLab `GSQ-RCO-*`）：**
  `Dflash2Drafter::load`（`engine/src/core/dflash2.cpp`）与 CUDA DFlash2 内核
  （`engine/src/kernels/cuda/dflash2.cu`）支持 Qwen4 几何（`NH=16, NKV=2, HD=128,
  hidden=2048`、512 宽的 GEMM 瓦片、`sm_75+`），默认 `--spec 6 --draft-conf 0.35`
  （在 `sm_120`、`sm_89` 与 12 GB `sm_86` 上测得最佳），包括 `--batch N` 下的每槽草稿，
  以及宽验证窗口显存用尽时更窄窗口的重试。
- **`strata-q4-lite`（`.strata` 构建：`Compact`、`Balanced`、`Ultra`）：**`Q4Dflash2`
  （`engine/src/q4lite/q4_dflash2_bw.cu`）在 CUDA 上的 `strata-q4-lite --features` 里报
  `dflash2=1`，在 `sm_75+` 上无需 `STRATA_NV_Q4` 运行，默认 `--spec 5 --draft-conf 0.5`，
  在每个草稿/验证轮后流式给出 token（`--serve`），每轮尊重 `STOP`，为贪心与采样聊天请求
  都草稿，在放置专家之前定显存预留，并且在包缺失/损坏或显式请求 `--parallel > 1` 时带
  一行日志干净地回退到 MTP（或纯解码）。

在 32 GB 的 Intel Arc Pro B70 上，Control 对 Compact、Balanced 与 Ultra 默认使用 `strata-q4-lite`。Intel Arc 上的新装系统，Control 只在层级超出显存、**Read pictures** 关闭、系统 RAM 足够且包支持 `strata_on_main` 时才自动选主 SYCL 引擎。

要在 B70 上用主 SYCL 引擎，关掉 **Read pictures**、把 **Concurrent requests** 设为 1，并在启动 Control 前设 `STRATA_QWEN4_ON_MAIN=1`。
在 Battlemage 上，于 run config 里用显式的包与 draft 词表选择 DFlash2。宽度不设则用六个位置与 0.35 的置信度。

AMD（`hip`）、Mac（`metal`）与前 Turing 的 NVIDIA（`sm_70` V100）在 UI 中
不提供 Qwen4 DFlash2，如果配置请求它它们干净地回退到 MTP。

**配置选定的自定义包。**服务器也接受一个 run config 自己的草稿器
（`strata_control/drafting.py`）：`"drafting": "dflash2"` 配 `"draft_model": "<path>"` 或
`"dflash2": {"pack": "<path>", "family": "qwen4", "tap": "block-input"}`。点名包只为那个
配置解除 Qwen3.8-Flash-Next 家族门槛；`pack_ready()` 检查确切的文件（一个完整的 DF2P v1
包：magic、版本、张量落在文件内的索引，以及它自己的大小 + SHA-256 记在旁边的 `.ok` 标记
里——没有 repository 的钉可以拿来比较本地制作的包），并且不为它抓取或转换任何东西。这些
键都不存在时钉住的 Flash-Next 流程逐字节相同。`"tap": "block-input"` 给引擎加上
`--draft-tap block-input`。

要在已安装的那个旁边试一个兼容的 Qwen4 草稿 checkpoint，保留原包、另写一个文件。例如，
从 `terminal/` 用与该 checkpoint 匹配的 config 与权重：

```sh
python tools/dflash2_pack.py model.safetensors config.json agent.pack --q4_0 --q4_0-selector
```

在 Qwen4 运行配置里设 `"drafting": "dflash2"` 与
`"dflash2": {"pack": "/absolute/path/to/agent.pack", "family": "qwen4", "tap": "block-input"}`。
这个 tap 只用于在 block 输入上训练的 checkpoint。把 checkpoint 的 revision 与校验和随包保留。
打包器从几何推断它的来源标签，所以仅凭那个标签不能识别微调。经配置切换之前，从 `user_args`
里移除任何显式的 `--draft-model` 覆盖。重启模型，并确认引擎日志在启动命令里恰好一次显示新路径。

**引擎里的 tap。**钉住的 Flash-Next 包读取每个目标层已完成的输出、在 hyper-connection 流上
平均（`df2_tap_gr`）。Qwen4/RadixArk checkpoint（以及 SGLang 的 DFLASH taps）训练时用的是
*下一*层的输入：在 hyper-connection 混合与每流 GemmaRMSNorm 之后、紧挨注意力之前，形状
[tokens, 2048]——vLLM 在 `layer + 1` 捕获它（`aux_hidden_state_layers`、
qwen4_dflash2_taps.diff）。`strata`（`core/tap_plan.hpp`）与 `strata-q4-lite`
（`q4_dflash2_bw.cu`）都支持 `--draft-tap output|block-input`：Flash-Next 保留 `output`，
Qwen4 DFlash2 用 `block-input`（捕获层 `target + 1` 的 post-HC-mix 块输入）。Metal 引擎
拒绝这个 flag（它的窗口只写 output taps）。

**不适用于 Strata 的 vLLM Qwen4 注意事项：**草稿 K/V 已经是一个固定环（`kRing` 每层 2064
槽、合计约 84 MB、与上下文无关；旧日志里的 "1520 MiB of draft head and buffers" 是
248320 行的草稿头、不是 K/V），所以没有全序列分配需要设上限；环是草稿器自己的、没有注意力
页整除约束；selector 恰好读它计算过的行（`ndraft_`），所以没有未填充的 gather 需要夹住。
剩下唯一实测的机会是 QSA 索引共享：Strata 为每个验证行建 top-k，而 vLLM 的
`index_share_for_mtp_iteration` 为草稿行复用锚点的块（一个要测的速度/精度权衡、不是正确性
修复）。层拆分上的每槽 DFlash2 草稿仍需要串行窗口（`--batch-groups 1`），那里一个带草稿的
窗口持有 8 行：16 槽时每行都是一个槽的 token，没有剩下的东西可用来草稿——这就是为什么
`--batch-mtp` 在那里读起来结果相同。

## 14. ISTA-DAS 的 GSQ-RCO 文件（IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_S，以及 K 构建 Q3_K_XXS、Q3_K、Q3_K_XL、Q4_K_S）

[ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) 的
Qwen4-35B-A3B GSQ-RCO GGUF（Apache-2.0、IST Austria）是普通 GGUF、给每个张量它自己的类型：
GSQ 量化每个张量，RCO 在大小预算下按张量挑类型。文件用 GSQ
（[arXiv:2604.18556](https://arxiv.org/abs/2604.18556)）与 RCO
（[arXiv:2605.00649](https://arxiv.org/abs/2605.00649)）制作；模型卡要求用户引用两者。
Strata 在 NVIDIA（CUDA）、AMD（HIP）、Intel Arc（SYCL）与 Apple Silicon（Metal）上提供全部**八个**尺寸——四个 IQ/Q2 尺寸加上四个更高品质的 **K 构建**（`Q3_K_XXS`、`Q3_K`、`Q3_K_XL`、`Q4_K_S`）：

| 文件 | bpw | 大小 | 备注 / 路由量化家族 |
| --- | ---: | ---: | --- |
| `Qwen4-35B-A3B-GSQ-RCO-IQ2_S-00001-of-00002.gguf` | 2.75 | 13.39 GB | IQ1_S/IQ1_M/IQ2/IQ3_S 混合 |
| `Qwen4-35B-A3B-GSQ-RCO-Q2_K_XL-00001-of-00002.gguf` | 3.00 | 14.46 GB | IQ1_S/IQ2/IQ3_S/Q4_K 混合 |
| `Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf` | 3.25 | 15.54 GB | IQ2/IQ3_XXS/IQ3_S 混合（16 GB 放得下） |
| `Qwen4-35B-A3B-GSQ-RCO-IQ3_S-00001-of-00002.gguf` | 3.50 | 16.61 GB | IQ3_XXS/IQ3_S 为主 |
| `Qwen4-35B-A3B-GSQ-RCO-Q3_K_XXS-00001-of-00002.gguf` | 3.45 | 16.43 GB | K-quant 构建（Q2_0/Q2_K/Q3_K/IQ4_XS）、Q8_0 注意力 |
| `Qwen4-35B-A3B-GSQ-RCO-Q3_K-00001-of-00002.gguf` | 3.87 | 18.39 GB | K-quant 构建（Q2_K/Q3_K/IQ4_XS）、ISTA 推荐的平衡 |
| `Qwen4-35B-A3B-GSQ-RCO-Q3_K_XL-00001-of-00002.gguf` | 4.24 | 20.11 GB | K-quant 构建（Q3_K/IQ4_XS/Q4_K）、24 GB 放得下 |
| `Qwen4-35B-A3B-GSQ-RCO-Q4_K_S-00001-of-00002.gguf` | 4.65 | 22.02 GB | K-quant 构建（IQ4_XS/Q4_K）、ISTA 最接近原版 |

gate 与 up 在一层中总是共享一个类型。注意力与共享专家张量是 IQ4_XS / Q4_K / Q5_K / Q6_K /
Q8_0，token 嵌入是 BF16。文件的"第二分片"是 n-gram 表，模型卡把它一次存在 `ngram/`
（BF16 40.96 GB 或 Q8_0 21.76 GB）；Q8_0 表是 Control 已经用作 Q6/Q8 量化 PLE 表的同一个
文件，所以它像其他 GGUF 构建一样用 `--ple-gguf` 传入。

**引擎需要什么。**IQ2_XXS / IQ2_XS / IQ2_S down 专家（`STRATA_D_FMTS`、#7896 与社区 #8051
的测试）与 IQ1_S gate/up 内核（#8365）在共享的 CUDA/HIP 源码里，所以一份源码服务两家厂商；
文件形状下的一致性测试（n_embd 2048、专家 FF 512、两个文件的每个 gate/up x down 对）是
`native_expert_parity_q4ista_*`、`native_grouped_parity`、`iq_multi_parity`、
`native_expert_down_ref_test`。与 Metal 或 SYCL 无关：它们的内核列表缺少这些类型，所以
Control 在那里不提供构建。没有 IQ1_S 专家内核的引擎仍可读 IQ2_S 文件，如果
`qwen4_split_gguf.py --iq1s-as-iq1m` 把六个 IQ1_S 张量以相同值写成 IQ1_M（选择性开启、
#8498；发布的引擎不需要 flag）。

**准备它们**就是第 2 节的步骤：trunk 视图（`qwen4_split_gguf.py`、MTP 块 `blk.40` 被留下）、
`iq_pack.py --compat-bf16`、均匀的 40 x 256 专家档案。Control 在安装时对 `GSQ-RCO-IQ2_S`、
`GSQ-RCO-IQ3_XXS` 与 `GSQ-RCO-IQ3_S` 构建（以及下文的 abliterated 版本）做这些。

**草稿层在文件里。**`blk.40`（Q4_K 矩阵、F32 norm、0.49 GB）是基础模型的 MTP 块、在三个
文件中都相同。Control 用
`python terminal/tools/qwen4_mtp_rt.py --gguf <file> --out mtp-rt-blk40 --experts native`
打包它并把 `terminal/data/draft_vocab.bin` 拷到旁边：无 sidecar 下载、磁盘上约 0.5 GB、
显存 545 到 576 MiB。启动行是 `--mtp mtp-rt-blk40 --spec 3 --spec-min-p 0.5`。

**实测**（R9700 32 GB、gfx1201、全部 10,240 个专家在显存、`--kv fp16`、`--spec 3`；社区
报告
[bench-results/2026-12-06-community-r9700-qwen4-35b-a3b-ista-gsq-rco](../docs/bench-results/2026-12-06-community-r9700-qwen4-35b-a3b-ista-gsq-rco/README.md)、
rik150188 / AI Run Lab、#8499；短聊天解码中位、tok/s、草稿器来自文件；那块卡还驱动着桌面）：

| 文件 | 无 MTP | MTP、`--spec 3` | 引擎显存、无 MTP / MTP |
| --- | ---: | ---: | --- |
| IQ2_S | 85.9 | 128.9 | 13,170 / 13,892 MiB |
| IQ3_XXS | 84.6 | 120.5 | 15,170 / 15,932 MiB |

那份报告的每次启动中温度为 0 的文本在有无 MTP 时逐字节相同。我们在空闲的 R9700 上用这些
文件与 Control 自己的 run config 重复了它（`--kv int8`、32K 上下文、草稿器从 `blk.40`
打包；每行一次启动，所以把数字读作检查、不是基准）：

| 文件 | 变体 | 代码 / 散文解码 | 951 token 提示词、解码 | 15,675 token 提示词、解码 | 草稿接受 |
| --- | --- | --- | --- | --- | ---: |
| IQ2_S | 无 MTP（仅查找草稿） | 92.1 / 87.5 | 112.6 | 95.1 | 61% |
| IQ2_S | `--spec 3`（Control 的默认） | 153.7 / 130.4 | 149.6 | 126.5 | 81% |
| IQ3_XXS | 无 MTP | 88.6 / 85.3 | 112.0 | 91.1 | 57% |
| IQ3_XXS | `--spec 3` | 148.8 / 126.8 | 145.0 | 124.9 | 79% |

每个变体（IQ2_S 上无 MTP、`--spec 2`、3、4；IQ3_XXS 上无 MTP 与 3）在全部 8 个请求上返回
相同文本。IQ2_S 上的 `--spec`：2 明显更慢（代码 / 散文 146.5 / 124.8、951 token 提示词
145.9），3 与 4 持平（153.7 / 130.4 与 154.1 / 127.3；提示词解码 149.6 / 126.5 对
153.2 / 124.8）。上面第 9 节说 `--spec 4`（在 V100 上带 1.96 GB sidecar 测得）；Control 对
带 MTP 的 Qwen4 GGUF 的默认是 `--spec 3`，#8499 在一块 R9700 上发现它是 2、3、4 中最好的。
两个数字都按测得保留；默认不变。

**IQ3_S 与在 Flash-Next 的 IQ3_S 上调过的开关**（2026-12-07；R9700 gfx1201 与 RTX 5090
sm_120、Control 的 run config、`--spec 3`、除 "pairs" 外每行一次启动）。`GSQ-RCO-IQ3_S`
（3.50 bpw、16.61 GB、gate/up IQ3_S 40 层中 27、down IQ3_S 37）在两块卡上用与其他两个相同
的内核运行；它的类型是 35 个一致性对已经覆盖的子集。解码 tok/s、代码 / 散文 / 951 token
提示词 / 15,968 token 提示词：

| 卡 | 文件 | 无 MTP | `--spec 3` | `--spec 3` + `STRATA_SPEC_COST=1`（pairs） |
| --- | --- | --- | --- | --- |
| R9700 | IQ3_S | 85.4 / 83.2 / 110.3 / 91.5 | 145.9 / 127.4 / 143.4 / 119.7 | 146.3 / 129.7 / 150.0 / 121.4（5 对：+0.5 / +2.4 / +4.9 / +1.6 %，每对都升） |
| R9700 | IQ2_S | 92.1 / 87.5 / 112.6 / 95.1 | 153.8 / 130.3 / 150.5 / 125.3 | 157.5 / 135.1 / 154.2 / 124.2（3 对：+2.4 / +3.7 / +2.5 / -0.9 %） |
| R9700 | IQ3_XXS | 88.6 / 85.3 / 112.0 / 91.1 | 148.8 / 126.7 / 144.3 / 128.9 | 147.6 / 132.2 / 142.0 / 127.8（5 对：-0.8 / +4.3 / -1.6 / -0.9 %：好坏混合） |
| 5090 | IQ3_S | 308.6 / 302.1 / 403.8 / 352.4 | 504.4 / 433.6 / 528.1 / 495.1 | 514.4 / 439.5 / 564.3 / 502.6（5 对：+2.1 / +1.5 / +3.8 / +2.7 %） |
| 5090 | IQ2_S | 337.9 / 322.2 / 417.7 / 397.5 | 540.9 / 437.6 / 590.3 / 511.4 | 552.4 / 453.2 / 586.5 / 543.2（3 对：+3.3 / +3.6 / +2.2 / +6.2 %） |
| 5090 | IQ3_XXS | 310.6 / 304.8 / 416.9 / 363.7 | 520.9 / 449.7 / 563.2 / 508.1 | 515.4 / 448.5 / 582.3 / 533.4（5 对：-0.3 / +0.4 / -0.6 / +2.4 %：好坏混合） |

在两块卡上对全部三个文件的全部 8 个请求，有无 MTP 的文本都相同。Flash-Next 的 IQ3_S 开关
中 Qwen4 构建已经有哪些、哪些值得为这些文件打开：

- NVIDIA 的表（sm_86 / 89 / 120）是在 IQ3_S 上调的、原样适用于 q4_lite 构建：在 5090 上
  关掉其中两个让 IQ3_S 解码付出 -4% 到 -9%（`STRATA_EXP_MODE=0`）与 -9% 到 -10%
  （`STRATA_SIDE_MIXER=0`）。
- 在默认之上筛选、没有给出任何东西的开关（IQ3_S、文本相同、每个一次启动对两次在 0.5% 内
  一致的基础启动）：R9700 上 `STRATA_EXP_MODE=8`、`STRATA_GU_SWIGLU`、`STRATA_HC_UPMIX`、
  `STRATA_EXPERT_V2`、`STRATA_PF_FUSED`、`STRATA_QFUSE`、`STRATA_Q80_ROWS1`、
  `STRATA_B6_MMVQ_ROWS`、`STRATA_GR_UP75`、`STRATA_QSA_ROWS`（以及 `STRATA_LFUSE` -3%、
  `STRATA_SIDE_MIXER=2` -63%、`STRATA_ATTN_DAILY` 提示词读取更慢）；5090 上
  `STRATA_GU_SWIGLU`、`STRATA_GR_UP75`、`STRATA_ATTN_DAILY`、`STRATA_QSA_ROWS`、
  `STRATA_B6_MMVQ_ROWS`、`STRATA_PF_FUSED`。
- `STRATA_SPEC_COST=1`（成本感知的 MTP 窗口、Flash-Next 在 GB10 上的 +4.7%）是有效的
  那个：它只改变尝试哪些草稿、每个草稿仍被验证，且每对运行的全部 10 次启动中文本相同。
  Control 只把它写进 `GSQ-RCO-IQ2_S` 与 `GSQ-RCO-IQ3_S` 的 run config（IQ3_XXS 在两块卡上
  测得好坏混合；UD 构建与 `.strata` 构建不动）。
- `--prefill 8192`（Control 用 4096）：15,968 token 提示词读取在 R9700 上 3,116 ->
  4,184 tok/s、在 5090 上 +8%，但在 5090 上长提示词的回答变了（不同的分块舍入不同），所以
  它保持选择性开启、Control 保留 4096。`--prefill 2048` 更慢且也改变了长回答；`--kv fp16`
  改变了几个回答且读提示词比 int8 慢。
- 未从开放 PR 采用、见 lane 笔记：#8517（SWAR 符号解码与 sub-16 / sub-8 内核：int-0176
  已经带有 sub-16 内核且它触及每个构建的默认内核）、#7353（HIP wave32 解码：10 处冲突、
  默认 HIP 路径）、#8518 / #8473 / #8401（CUDA prefill 内核：冲突，或已作为
  `iq_down_format` 进入）。

### SC117 的 abliterated（去审查）版本

[SC117/Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-GSQ-RCO-GGUF)（Apache-2.0）是
ISTA-DASLab 的 IQ3_XXS 与 IQ2_S、拒答更少的版本。只有第 8 到 33 层里的 78 个张量被改动。其余每个
张量、包括草稿层 `blk.40`，都与 ISTA 的文件逐字节相同，文件大小也一样。所以 Strata 准备与运行
它们的方式与上面的 ISTA 构建完全相同。

| 构建 | 文件 | 大小 |
| --- | --- | ---: |
| `GSQ-RCO-IQ3_XXS-abliterated` | `Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-abliterated-00001-of-00002.gguf` | 15.54 GB |
| `GSQ-RCO-IQ2_S-abliterated` | `Qwen4-35B-A3B-GSQ-RCO-IQ2_S-abliterated-00001-of-00002.gguf` | 13.39 GB |

第二个文件（PLE 表）与图片读取器就是 ISTA 构建用的同款 Unsloth 文件。应用把它们列为
"GSQ-RCO-IQ3_XXS uncensored (SC117 GGUF)"与"GSQ-RCO-IQ2_S uncensored (SC117 GGUF)"。按名字挑一个；
Strata 绝不主动推荐它：

```sh
strata launch --family qwen4-35b-a3b --model GSQ-RCO-IQ3_XXS-abliterated
```

**实测**来自社区测试者、不是我们（issue #9237，RTX 4080 SUPER，IQ3_XXS，按自定义构建设置）：
关掉思考时，24 个灰区提示词上的拒答从 14 降到 1，一次 45 任务的质量检查像 ISTA 的文件一样得
135/135，速度相同。

## 15. Strix Halo 与 RX 7900 上默认 EXACT（.strata 构建）

Compact、Balanced 与 Ultra 构建（strata-q4-lite、HIP、引擎 0.1.76 或更新）在两块卡上以
引擎的 EXACT 形式启动。Control 在每次启动时把开关设进引擎的环境；引擎本身对裸命令行仍保持
选择性开启。

| 卡 | 启动设置什么 |
|---|---|
| Ryzen AI Max（Radeon 8060S、gfx1151、40 CU / 20 WGP、集成；8050S 或 8040S 不匹配） | `STRATA_HALO_Q4=1` 与 `STRATA_HALO_Q4_EXACT=1` |
| Radeon RX 7900 XT / XTX / GRE（独立 gfx1100） | `STRATA_RDNA23=1` 与 `STRATA_RDNA23_EXACT=1`（引擎自己的卡守卫随后接管它实测所用的 RX 7900 XT、并像以前一样运行其他每张卡） |
| RX 7800 / 7700 / 7600（gfx1101 / gfx1102）、RX 6000、RX 9000、NVIDIA、Apple、Intel、混合 Radeon 组合的 PC | 无 |

EXACT 给出与不带它的引擎相同的贪心回答、且 golden top-1 / KL 在带内。在 Strix Halo 上对
已发布的 0.1.75.1 引擎测得（Compact、Balanced、Ultra、3 个交错对）：解码 +15 到 +16 %、
MTP（`--spec 2`）+19 到 +21 %、提示词 +9 到 +11 %、回答与 logits 逐字节相同、启动时 RAM
少 11 GB。`--spec 4` 到 `8` 随这个开关新出现、它的 MTP 输出不保证与纯解码相同。FAST 形式
（有损部分：提示词 x2）保持选择性开启：`STRATA_HALO_Q4=1` 不带 `STRATA_HALO_Q4_EXACT`。

关掉它：把 `STRATA_HALO_Q4=0`（Strix Halo）或 `STRATA_RDNA23=0`（RX 7900）放进 run config
的 `env` 节或 Control 的环境。一对名字中任一个的你自己的值、无论是什么，都会被保留，Control
不对那一对加任何东西。GGUF 构建（Unsloth UD、GSQ-RCO）没有默认。
## 16. AtomicChat Uncensored v6（CUDA、选择性开启）

显式选择一个构建，例如 `strata launch --family qwen4-35b-a3b --model AD-Uncensored-IQ3_S`。
第一个文件来自 [AtomicChat](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF/tree/c2fc3f679f1b67e461fb304a25985f73804dfbf5)。
Strata 用它现有的 Unsloth 词表。IQ2_XXS、IQ2_XS 与 IQ3_S 用 IQ4_NL，IQ4_XS、Q4_K_M 与 Q5_K_M 用 Q5_1，Q6_K 与 Q8_0 用 Q8_0。
前五个构建的表与原来的第二个文件不同，所以生成的文本可能有差异。默认推荐保持不变。
## 17. Strix Halo 上可选的四列投影（HIP、GGUF）

对带 `-DSTRATA_HALO_Q4_BUILD=ON` 的 `q4_lite` 构建，在引擎环境里设 `STRATA_HALO_Q4=1` 与
`STRATA_HALO_Q4_INJECT_EXACT=1`，可在 prefill 期间试一个更窄的核。
第二个开关默认关，与 `STRATA_HALO_Q4_EXACT` 无关。不设它或用 `0` 就回到 usual 路径。

这个核跟随在集成 40-CU Radeon 8060S 上用 rocBLAS `5.5.0.cd957402` 观察到的三路归约顺序。
每个可见设备都必须是 Strix Halo，即使构建里也含 Strix Point（gfx1150）。
这个核只处理单独的 BF16 hyper-connection 注入：8,192 个输入、四个输出、
1–4,096 行、行 stride 8,192 或 8,256。其他库版本、融合投影与受支持的 hipBLASLt
选择都保留它们现有的路径。

模式 `1` 在首次使用时、以及行数或 stride 变化时，把每行全部四个 FP32 输出与库比较。
模式 `2` 在每一次符合条件的调用上重复这个检查、供诊断用。在 stderr 里找 `halo_inject_check`。
位不匹配会为该 GEMM 实例禁用这个核、并把当前投影经库重跑。一次成功的形状检查只覆盖
被检查过的输入。两种模式都不动解码。

SYCL GGUF 调优见 [Battlemage 上的 Qwen4-35B-A3B GGUF](INTEL.md#qwen4-35b-a3b-gguf-on-battlemage)。

## 18. 可选的 AMD Ryzen X3D CCD 钉住（混合 CPU/GPU 卸载、`#9433`）

在双 CCD 的 AMD Ryzen X3D CPU 上（如 Ryzen 9 7950X3D / 9950X3D），只有一个 CCD 带着 3D V-Cache L3 堆叠，
跨 CCD 的 Infinity Fabric 流量在 CPU 上跑溢出 MoE 专家时增加延迟。把 Strata 的服务器/引擎进程钉到
3D V-Cache CCD（通常是 CCD0，逻辑 CPU `0-7` / 物理核 `0-7`，视 SMT 而定）是可选的用户侧调优步骤，
能在不改变输出的情况下改善混合 CPU 未命中解码吞吐：

- **Linux（`taskset` / `numactl`）：** 运行 `taskset -c 0-7 strata serve ...`（或
  `numactl --physcpubind=0-7 strata serve ...`——用 `lscpu -e=CPU,CORE,L3` 查看缓存拓扑，
  确认哪些核心共享更大的 96 MB L3 缓存）。
- **Windows（`start /affinity`）：** 把 Strata 钉到前 8 个物理核启动（CCD0，例如 8 线程用
  `start /affinity 0x00FF ...`、CCD0 上 16 逻辑线程用 `0xFFFF`；用任务管理器 / `coreinfo`
  验证哪些逻辑处理器属于 3D V-Cache CCD）。

Strata 默认不动 OS 的 CPU 调度，所以单 CCD 与非 X3D 系统不受影响；只在双 CCD X3D 系统上
跑混合 GPU+RAM 卸载时才用 CCD 钉住。
