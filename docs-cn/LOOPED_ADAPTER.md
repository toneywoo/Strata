# Looped Qwen3.8-Flash-Next Adapter（`--loop-adapter`）

> 译自 [docs/LOOPED_ADAPTER.md](../docs/LOOPED_ADAPTER.md)｜基线 commit `dcdffb0`（2026-12-22 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

选择性开启的支持：直接在 Strata 的 RAM 卸载 CUDA 引擎里运行 **Looped `Qwen3.8-Flash-Next`
（125B-A6B MoE + 51.2B PLE N-gram，`qwen4_exp`）** 适配器。

省略 `--loop-adapter` 时，Strata 跑普通的 48 层前向路径。

## CLI 选项

- `--loop-adapter FILE`：Looped 适配器 `.safetensors` checkpoint 的路径（读取可选的同名 `.json`
  元数据：`core_start`、`core_end`、`coda_lora_layers`、`lora_alpha`、`t_max`、`mode`）。
- `--loop-passes N`：核心层 `[core_start, core_end)` 上的循环遍数 `T`（设了 `--loop-adapter` 时
  默认 `2`；支持 `2..8`）。
- `--loop-cd-omega F`：可选的保比例 LoopCD-Hidden 权重，在最后一次循环遍之后应用（默认 `0.0`）。
- `--loop-cd-thinking`：LoopCD-Hidden 的选择性开启 `<think>...</think>` 门控
  （`default_thinking=false, include_end_token=false` 语义）。省略时，`--loop-cd-omega` 无条件
  应用到每个 token（旧行为）。启用时，LoopCD-Hidden 从 `<think>` 开始应用到 `</think>` 之前的
  token，`</think>` 与所有非思考 token 保持与 `omega = 0.0` 逐位相同。
- `--loop-cd-think-ids START END`：`--loop-cd-thinking` 使用的 `<think>` 与 `</think>` 的 token ID
  （`Qwen3.8-Flash-Next` 默认 `248068 248069`；未显式设置时 `serve/server.py` 也会从已加载的
  tokenizer 自动解析它们）。

## 逐请求服务控制（`--serve` / `serve/server.py`）

用 `--loop-adapter FILE --loop-passes N`（`N >= 2`）服务混合流量时，客户端可以在
`/v1/chat/completions`、`/v1/responses` 与 `/v1/messages` 上逐请求控制循环深度与
LoopCD-Hidden（作为顶层 JSON 字段，或经 OpenAI/Anthropic SDK 的 `extra_body`）：

- `"loop_passes"`：`1`（精确的普通 48 层单遍旁路：零额外核心遍、零 workspace/mixer/LoRA/LoopCD
  钩子）或 `N`（引擎加载的 `--loop-passes`）。无效值返回 HTTP `400`。
  - 为什么是 `{1, N}`：遍门与 LoRA 在适配器加载时预折叠 `rem_idx = N - 1 - p`，权重因此从不在
    显存里复制；`1` 完全旁路适配器，`N` 运行已加载的循环深度。
  - **惰性 `T=1` CUDA 图组：**引擎在第一个 `loop_passes=1` 请求时惰性捕获 `T=1` 旁路的
    解码/提交 CUDA 图（不用时额外启动显存 `0 MiB`；首次使用时在 RTX 3090 上全部 6 种验证窗口
    宽度实测 `+66 MiB`）。适用于单 GPU、非循环多 GPU 和循环多 GPU `--layer-split`。
- `"loop_cd_omega"`：有限浮点数，为该请求覆盖 `--loop-cd-omega`（`0.0` 禁用 LoopCD-Hidden；
  `loop_passes=1` 时被忽略）。
- `"loop_cd_thinking"`：布尔值，为该请求覆盖 `--loop-cd-thinking`。因为 `Verifier` 在每次图启动
  前从锁页主机内存 stage 一个逐 token 的设备 omega 向量，切换 `loop_cd_omega`、
  `loop_cd_thinking` 或进出 `<think>` 区段需要**零额外 CUDA 图捕获**。
- **自动直接模式旁路（`--loop-direct-t1` / `"loop_direct_t1": true`）：**`serve/server.py` 上的
  可选服务器 flag/配置键。在以 `--loop-passes N >= 2` 启动的服务器上启用后，思考被禁用的请求
  （`chat_template_kwargs: {"enable_thinking": false}`、`reasoning_effort: "none"`、Responses
  `reasoning: {"effort": "none"}`，或 Anthropic `thinking: {"type": "disabled"}`）自动按普通
  `loop_passes=1` 运行，除非请求显式发送 `"loop_passes"`。
- **对话缓存 / KV 隔离：**RAM 对话快照、保留的 KV 复用、SSD 溢出条目与 `SAVE`/`LOAD` 会话文件
  都带有编码 `(active_passes, cd_omega, cd_thinking, think_ids)` 的 `loop_key` 标记。在 `T=1`
  下求值的前缀永远不会被 `T=2` 的请求复用（跨不兼容的 LoopCD 设置也不会），反之亦然。

示例（`/v1/chat/completions`）：

```bash
# Fast stock T=1 direct answer on a server running --loop-adapter ... --loop-passes 2
curl http://127.0.0.1:8095/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "qwen3.8-flash-next",
  "messages": [{"role": "user", "content": "What is 2+2?"}],
  "chat_template_kwargs": {"enable_thinking": false},
  "loop_passes": 1
}'

# Looped T=2 reasoning with <think>-only LoopCD-Hidden
curl http://127.0.0.1:8095/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "qwen3.8-flash-next",
  "messages": [{"role": "user", "content": "Prove sqrt(2) is irrational."}],
  "loop_passes": 2,
  "loop_cd_omega": 0.5,
  "loop_cd_thinking": true
}'
```

底层引擎 stdin 协议暴露同样的可选 `GEN` 键（`loop_passes=N`、`loop_cd_omega=F`、
`loop_cd_thinking=0|1`），并在加载了 `--loop-adapter` 时的启动 `INFO` 行上报告
`loop_passes=N loop_cd_omega=F loop_cd_thinking=0|1`。

## 架构与内存

- **零权重复制：**额外核心遍（层 `16..31` 上的 `p = 1 .. T-1`）复用与遍 `0` 完全相同的量化稠密
  权重、显存专家缓存与 RAM 卸载 MoE 专家。
- **逐遍隔离状态：**`SessionState` 为额外核心遍分配不同的 GDN 循环/卷积状态（`+(T-1) * 12`）与
  QSA KV/indexer 状态（`+(T-1) * 4`），循环细化因此从不与遍 `0` 的内存混叠。
- **逐位精确的 FP32 循环与 LoRA 数学：**
  - `HCWorkspaceEntry`：4 流分组 RMSNorm（`eps = 1e-6`）、逐流 RMS 匹配的锚点插值，以及预折叠的
    `(p_idx, rem_idx)` 低秩条目门。
  - `HCCrossPassMixer`：逐步 4 流分组 RMSNorm + 带预折叠 `gamma` 与 `delta_kappa` 的低秩跨遍增量。
  - 所有核心投影上预折叠的逐遍 LoRA（GDN `qkv/z/a/b/out`、QSA `q/k/v/o`、MoE 路由 `gate`、共享
    专家 `gate/up/down`），外加层 `32..39` 上的 coda LoRA。
  - 适配器显存占用：`T = 2` 时 `~268 MiB` FP32。
- **两条路径都覆盖：**分块提示词 prefill（`Prefill`，cuBLAS 加速的 LoRA/Mixer/WorkspaceEntry
  GEMM）与 CUDA 图解码（`Verifier`）。
- **循环多 GPU 拆分：**带 `--layer-split` 时，切口可以落在任何地方，包括循环核心
  `(core_start, core_end)` 内部。核心的额外遍于是在 GPU 之间跳：每个解码窗口和每个提示词块
  依次访问各阶段，且只有拥有核心层的阶段在每份额外遍上被再次访问。行（加上下一遍需要的
  `m_prev` 检查点）经锁页主机内存传输。每遍保持自己的隔离 GDN/QSA 状态，所以一块 GPU
  从不读另一遍的内存。`--layer-split auto` 知道核心层的代价是普通层的 `T` 倍，并把切口放在
  平衡之处，例如两块相同的 RTX 3090 上 `T=2` 时的 `K=25`。
- **完整 Strata 栈兼容：**与 Strata 的 8 通道常驻 RAM 专家 arena、`--ple-io ram|direct`、
  `--expert-cache auto`、`--kv int8`、`DFlash2` 投机草稿（`--draft dflash2 --spec 4`）以及
  多 GPU `--layer-split`（手工切口与 `auto`，切口在核心内或核心外；已在 2 块 GPU 上实测）
  无缝协作。

## GDN value head 顺序

adapter 是在 Hugging Face checkpoint 上训练的，那里 GDN 层的 48 个 value head 按 key head 分组
（value head `v` 读 key head `v / 3`）。llama.cpp 的转换器（`conversion/qwen.py` 里的
`_reorder_v_heads`）把它们按 tiled 布局存进 GGUF：槽 `t = r * 16 + k` 持有 HF head `k * 3 + r`，
Strata 的 GDN 核把 value head `t` 与 key head `t % 16` 配对（[GDN_CONTRACT.md](../docs/GDN_CONTRACT.md)）。
所以 loader 上传 GDN LoRA 时做同样的置换：`qkv` 的 V 块、`z`、`a` 与 `b` 的行，以及 `out` 的输入列。
QSA、router 与共享专家的 LoRA 已经是 GGUF 顺序。load 行报告 `vheads=tiled`；
`STRATA_LOOP_VHEAD_ORDER=asis` 保留 checkpoint 的顺序，仅供 A/B 检查。

在此之前，LoRA 未经置换就上传，所以每个循环 GDN 层里 48 个 value head 中有 46 个拿到的是
别的 head 的 adapter 权重。`tools/loop_vhead_check.py --cache DIR`（numpy；经 HTTP range 取约 200 MB）
在两个已发布 adapter 上都对 layer 16 展示了这一点：一个 GDN 层跑 12 个随机 token，对照带着
如训练时 LoRA 的 HF 数学，有置换时相对误差 3e-15、没有时 3.3e-2。LoRA 对该层输出的全部影响是 3.2e-2。

## 示例（单 GPU + RAM 专家 arena + DFlash2）

```bash
STRATA_HC_Q8=1 STRATA_ROUTE_TAIL_SKIP=0 STRATA_NO_LARGEPAGES=1 \
./strata \
  --pack /path/to/packs/ud-iq4_xs \
  --native /path/to/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf \
  --ple-gguf /path/to/Qwen3.8-Flash-Next-UD-IQ4_XS-00004-of-00004.gguf \
  --expert-profile terminal/data/expert-profile.bin \
  --expert-cache auto \
  --prefill auto \
  --max-context 32768 \
  --kv int8 \
  --mtp /path/to/mtp/rt \
  --draft dflash2 \
  --draft-model /path/to/qwen3.8-flash-next-dflash2.q4_0-selq4.pack \
  --mtp-draft-vocab /path/to/draft_vocab.bin \
  --spec 4 \
  --draft-conf 0.5 \
  --gpu 0 \
  --loop-adapter /path/to/ckpt_final.safetensors \
  --loop-passes 2 \
  --tokens-file prompt_tokens.txt \
  --max-new 512
```

## 多 GPU（循环层拆分）

多 GPU 的 OpenAI 兼容服务（`--serve` / `serve.server`）：列出 GPU，让拆分去平衡循环核心：

```bash
  --gpu 0,2 --layer-split auto
```

任何空闲 GPU 都可以列出（`--gpu 0,1`、`--gpu 0,2`、...）。`--loop-adapter` 生效时，`auto` 按 `T`
加权核心层 `[core_start, core_end)`，并在每解码窗口时间平衡处切口。在两块相同的卡上那接近核心
的中点：两块 RTX 3090 上 `T=2` 时的 `K=25`。手工 `--layer-split K` 也被接受，包括核心内部的值。
行程同样为 3 块和 4 块 GPU 构建，但只实测过 2 块。空闲显存不足时，`auto` 先按空闲内存分摊层并
跳过这个搜索。

带 `--loop-adapter` 时，无论切口在哪，`--batch` 在启动时即停、`--pipeline-windows` 被关掉。
核心内部的切口也不能与 `--split-device 0`（带消息在启动时停）或 `STRATA_SPLIT_OVERLAP`
（被关掉）同用。

在 2× RTX 3090（GPU 0 与 2）、IQ4_XS + RAM 专家 arena + DFlash2、`--loop-passes 2`、17.3K-token
提示词、512 个新 token 上实测：

| 配置 | 提示词 (tok/s) | 解码 (tok/s) |
|---|---|---|
| 一块 GPU | 2125-2155 | 79-80 |
| `--layer-split 32`（核心在一块卡上，旧构建） | 1936-1941 | 87-92 |
| `--layer-split 24`（循环） | 2089-2125 | 98-101 |
| `--layer-split auto`（选了 `K=25`，循环） | 2128-2149 | 98-100 |

解码比一块卡快约四分之一。提示词读取是一块卡的速度：较早的阶段可以在最后的阶段完成块 c 时
开始块 c+1，但核心在各 GPU 上的重复访问仍让各阶段基本轮流。

在 RAM 卸载的 MoE 上，每次访问一个大块胜过更多重叠的小块：每次访问每块流式传输它各层缺失的
专家一次每块，而该流式传输决定了一块的大部分代价。试过一个更深的两卡访问重叠并逐字节保留了
输出，但 17.3K-token 提示词读速是 1843-2069 tok/s，对默认的 2077-2149 tok/s（2× RTX 3090、
GPU 2 与 3、`--layer-split 24`、`T=2`、主机上有其他作业），且 4352-token 块跌到约 1500-1640
tok/s（GPU 0 与 2），所以两者都不随附。解码保持 98-101 tok/s（上表）。

## 致谢

- 循环核心架构受 [`jasontitus/loopedqwen`](https://github.com/jasontitus/loopedqwen)（MIT）启发。
- Looped Qwen3.8-Flash-Next checkpoint 与最初的 CUDA 引擎集成由
  [`alesha-pro`](https://github.com/alesha-pro/Strata) 完成
  （[`alesha-pro/Looped-Qwen3.8-Flash-Next`](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)）。