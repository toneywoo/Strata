# Unsloth UD-Q6_K_XL

> 译自 [docs/UNSLOTH_Q6.md](../docs/UNSLOTH_Q6.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向想用 Strata 运行 Unsloth 的 6-bit Qwen3.8-Flash-Next 文件的用户，以及手工打包它的用户。
UD-Q5_K_XL 和 Q8_0 的配置方式相同。各 Unsloth 尺寸的质量、速度和图像表现见
[QUANTS.md](QUANTS.md)。UD-Q4_K_XL 及完整配置细节见 [UNSLOTH_Q4.md](UNSLOTH_Q4.md)。

文件是 [unsloth/Qwen3.8-Flash-Next-GGUF，`UD-Q6_K_XL`，revision `38bb39e`](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/tree/38bb39ee97821de2c9009abb7e93950eec396e66/UD-Q6_K_XL)，
与其他包用的是同一个模型。

## 快速开始

```sh
strata launch --family unsloth --model UD-Q6_K_XL
```

内存在约 118 GB 以上时 setup 把每个专家都留在 RAM 里。低于此值它会询问并保留一个 RAM 预算，
与 UD-Q4_K_XL 一样（[setup 做了什么](UNSLOTH_Q4.md#setup-做了什么)）。对 UD-Q5_K_XL 和
UD-Q6_K_XL，它把 `STRATA_MMQ_KQ=1`（K-quant MMQ 提示词内核）写进运行配置。

## 文件里有什么

六个分片，共 169,165,382,688 字节（169.2 GB）（[大小与 SHA-256 来自 HF tree API](https://huggingface.co/api/models/unsloth/Qwen3.8-Flash-Next-GGUF/tree/38bb39ee97821de2c9009abb7e93950eec396e66/UD-Q6_K_XL)）。
分片 1 只有元数据。分片 2 只有输出头（`output.weight`、`output_hc_*`，除 `output_hc_norm` 为
F32 外全是 Q8_0）。分片 3 恰好就是 PLE 表。

| 文件 | 字节数 | SHA-256 |
| --- | --- | --- |
| `Qwen3.8-Flash-Next-UD-Q6_K_XL-00001-of-00006.gguf` | 10,946,624 | `8bdc6bad55b6699f46f60708829932ff4018d7ac9bd309c388534fa31753bdb7` |
| `Qwen3.8-Flash-Next-UD-Q6_K_XL-00002-of-00006.gguf` | 682,434,912 | `494ca4ed3dbf97bc28da88af3890b8877b9032f909812d00c0526a9ca5e91d2e` |
| `Qwen3.8-Flash-Next-UD-Q6_K_XL-00003-of-00006.gguf` | 54,400,261,312 | `34efd79a80a1ce540a517a5d56171924b66ce1c38b04c904f17ad6d8ef17cf20` |
| `Qwen3.8-Flash-Next-UD-Q6_K_XL-00004-of-00006.gguf` | 49,814,108,512 | `0ea4b599880a5a52fcd9c188ba1443f646c69c96571904ddbd6a79246a01a997` |
| `Qwen3.8-Flash-Next-UD-Q6_K_XL-00005-of-00006.gguf` | 49,419,317,344 | `9948e81ae8368144b135a7403d8c0f2cf9a6c2f9f692313865855b2832e696c9` |
| `Qwen3.8-Flash-Next-UD-Q6_K_XL-00006-of-00006.gguf` | 14,838,313,984 | `e4ae255234f42b18012f6d6eec5bf615b57479b7e0a0233c47436a321ffeec3f` |

格式，用 `terminal/tools/gguf_reader.py` 从分片头读出：

- **路由专家。**`ffn_gate_exps` 与 `ffn_up_exps` 在 48 层中的 47 层是 Q6_K，第 2 层是 Q8_0。
  `ffn_down_exps` 每层都是 Q8_0（按 640x2560x512 每层 891.3 MB，对比 gate 或 up 的 Q6_K 每层
  688.1 MB）。包的 `native_experts.txt` 有 47 行 ggml 类型 14/8，第 2 层是 8/8。引擎在 GPU 上
  原生做 Q6_K gate/up 乘法，CPU 上是 ggml 块布局（每 256 个元素 210 字节）。`native_experts.txt`
  v4 中按角色的布局能处理边界切进某层中间的分片。
- **其他一切。**注意力与共享专家投影、SSM、hyper-connections、PLE key/value、token 嵌入和输出头
  是 Q8_0，或在引擎按浮点读取的地方是 F32/BF16。这与 [UD-Q4_K_XL](UNSLOTH_Q4.md) 用
  `terminal/tools/iq_pack.py --compat-bf16` 处理的方式相同。
- **PLE 表**（`per_layer_token_embd.weight`，[160, 320001536]）是 **Q8_0**，单独放在分片 3。
  一行是 5 个 32 元素块、每块 34 字节，共 170 字节，整张表 54.4 GB（UD-Q4_K_XL 的 IQ4_NL 表
  是 28.8 GB）。引擎原生读取 Q8_0 行。[tools/ple_fp8_pack.py](../terminal/tools/ple_fp8_pack.py)
  的 FP8 表需要原始 checkpoint，这个文件不能替代它。

Q6_K gate/up 每 256 个元素花 210 字节，对比 Q4_K 的 144，所以路由专家在文件中的占比按每次
元素读取增长约 45%。相应地，解码比 UD-Q4_K_XL 在同一硬件上慢。表行 gather 比 IQ4_NL 增长
170/90 = 1.89 倍。

## 打包（手工）

与 [UD-Q4_K_XL](UNSLOTH_Q4.md#打包手工)相同的工作流，从仓库根目录：

```sh
terminal/.venv/bin/python terminal/tools/iq_pack.py \
  --gguf /path/to/Qwen3.8-Flash-Next-UD-Q6_K_XL-00001-of-00006.gguf \
  --out packs/ud-q6_k_xl --compat-bf16
```

**`--compat-bf16` 是必需的**，原因与那边相同（引擎按 BF16 读取的 195 个小 Q8_0 投影）。
不要加 `--experts-bin`；专家留在 GGUF 文件里。对成品文件的打包结果：索引 1079 个张量，
303 个原生提供，460 个转换（264 个精确、196 个舍入，最大绝对误差 0.0144），195 个 compat-BF16
张量（1.20 GiB），arena 1.38 GiB，`native_experts.txt` v4 在第 20 和 41 层带按角色的分片列。
打包器的测试：`terminal/.venv/bin/python -m unittest discover -s tools -p test_iq_pack.py`。

## 服务器

与 UD-Q4_K_XL 的[配置](UNSLOTH_Q4.md#服务器)相同，换成 Q6 的路径和名字。不需要 `--ple-gguf`：
引擎按表名找到分片 3。在 RAM 装得下约 110 GB 路由专家加其余部分的机器上，把 Q4 配置里的
`--resident-budget-gib` 和 `--expert-cache-device1` 去掉。54.4 GB 的表是映射的（默认）。
除非 RAM 真的足够把它锁住，不要改成 `--ple-io ram`。`mtp/rt` 是基础模型的草稿层。

```json
{
  "exe": "build/strata",
  "args": [
    "--pack", "packs/ud-q6_k_xl",
    "--native", "/path/to/Qwen3.8-Flash-Next-UD-Q6_K_XL-00001-of-00006.gguf",
    "--prefill", "auto", "--spec", "4", "--spec-min-p", "0.5",
    "--mtp", "mtp/rt", "--max-context", "8192"
  ],
  "cwd": ".",
  "tokenizer": "packs/ud-q6_k_xl/tokenizer",
  "model_name": "qwen3.8-flash-next-ud-q6_k_xl",
  "log": "strata-ud-q6_k_xl.log",
  "host": "127.0.0.1",
  "port": 8080
}
```

在 64 GB 的机器上，从 UD-Q4_K_XL 的 RAM 预算建议出发。预算的作用方式相同，它没覆盖的部分
都来自 SSD。

## 内核与测试

- 解码窗口：分组专家内核（`native_expert_grouped`）接受 Q6_K gate/up（llama.cpp 的
  `vec_dot_q6_K_q8_1` 的固定副本，位于 `Fmt<14>` 之后）。逐 token MMVQ（`native_mmvq`）
  也有 Q6_K。
- 提示词路径：llama.cpp 的 MMQ 提示词内核在 K-quant 库里实例化 Q6_K（`STRATA_MMQ_KQ=1`）。
  没有它，提示词走 FP16 路径。
- 测试：`native_grouped_parity` 遍历 Q6_K/Q8_0 对，`prefill_mmq_kquant_test` 在 1280x2560 上
  运行 Q6_K gate/up 乘法并对照双精度参考，`native_expert_parity --synthetic q6_K/q8_0` 对照
  ggml 反量化后的权重检查 GPU 与 CPU。`ple_reader_test --selftest` 运行 90、110 和 170 字节的
  PLE 行，`ple_q8_parity` 通过 Mmap 与 Direct 两条路径逐位匹配 ggml 的参考反量化器。
- 本页未测：此文件上对照 llama.cpp 的质量（[QUANTS.md](QUANTS.md) 有 Unsloth 的质量对比）。

## History / older measurements

> **Measured on:** Linux, RTX PRO 4500 Blackwell (compute capability 12.0) plus a second GPU, Threadripper PRO 5975WX
> (AVX2, no AVX-512), 30 expert-pool workers, 499 GB RAM, 2026-10-04. One code-review session.

| 引擎 | 已加载专家 | 提示词 | 解码 | 草稿接受 |
| --- | --- | --- | --- | --- |
| 0.1.39 | 101.75 GiB，8.43 GiB/s | 14,915 token 冷启动，3,176 tok/s | 14 轮共 5,799 token、74.1 秒（78.3 tok/s），结束时上下文 44,160 token | 4,406 中 3,485（79.1%） |
| 0.1.38 | | 249,193 token 冷启动，2,802 tok/s | 1,079 token，69.0 tok/s | |