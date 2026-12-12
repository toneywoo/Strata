# OrcaRouter IQ3_XXS 兼容性

> 译自 [docs/ORCA.md](../docs/ORCA.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向想用 Strata 运行 `orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF`（**IQ3_XXS**，两个分片，
85.20 GB）的用户。这是一个从[源码检出](SOURCE_INSTALL.md)出发的转换手工流程。OrcaRouter
不是安装器菜单里的条目，也没有 `--family orca` 命令。

## 快速开始

1. 按常规构建 Strata，然后打包模型（[准备](#准备)）。
2. 用同一节的命令准备可选的草稿头（MTP）。
3. 保存[本地服务器](#本地服务器)一节的配置并启动服务器。

## 工作方式

这个模型具有 Strata 的 Qwen4Exp 几何结构。普通量化还会压缩 hyperconnection、小的注意力投影和
PLE 投影，而 Strata 的内核按 BF16 读取它们。`terminal/tools/iq_pack.py --compat-bf16` 只展开
这些投影，按最近偶数舍入到 BF16。相对 GGUF 的反量化权重，这会引入舍入。它不能恢复原始
BF16 checkpoint 或其质量。

专家权重、原生注意力权重、嵌入和 28.8 GB 的 PLE 查找表保持不变，查找表留在磁盘上。打包器把
它的转换记录在 `compat-bf16.json` 里。Hugging Face snapshot 符号链接可以用。所有分片必须
下载完毕后再打包。传 snapshot 文件名，不要传它哈希命名的 blob 目标。

## 准备

Python 需要 numpy 和 regex。打包工具自带 GGUF 读写器。

```sh
terminal/.venv/bin/python terminal/tools/iq_pack.py \
  --gguf /path/to/Qwen3.8-Flash-Next-Uncensored-IQ3_XXS-00001-of-00002.gguf \
  --out packs/orca-iq3_xxs --compat-bf16
```

使用这个模型自己的 tokenizer，导出进包里。不要共用别的模型的 `dense.bin`，也不要把 Orca 文件
改名冒充 setup 的 GSQ-RCO 模型之一。

常驻服务器可以用 MTP 运行时。它是可选的：没有 `--mtp` 时服务器只做查表草稿。

```sh
terminal/.venv/bin/python terminal/tools/mtp_fetch.py fetch --out mtp
terminal/.venv/bin/python terminal/tools/mtp_pack.py --src mtp --experts q2_0 --out mtp/mtp-q2_0.gguf
terminal/.venv/bin/python terminal/tools/mtp_rt.py --gguf mtp/mtp-q2_0.gguf --out mtp/rt
cp terminal/data/draft_vocab.bin mtp/rt/draft_vocab.bin
```

这与 setup 为 Swift 做的一样，使用原始模型的草稿头。目标模型会验证每一个提议。为这个微调版
测量草稿接受率与速度；原始模型的数字不能照搬。

## 本地服务器

把以下内容保存为仓库根目录的 `strata-orca-iq3_xxs.json`。两处 `/path/to/` 都替换成
**同一个第一分片**，因为 Orca 的 PLE 表在分片 1 里。配置使用 32K 上下文和 512 token 的
提示词块。专家缓存按可用显存自定大小。仅专家 arena 就需要约 49.8 GiB 空闲系统 RAM，
外加草稿与运行时缓冲以及你的其他应用。

```json
{
  "exe": "build/strata",
  "args": [
    "--pack", "packs/orca-iq3_xxs",
    "--native", "/path/to/Qwen3.8-Flash-Next-Uncensored-IQ3_XXS-00001-of-00002.gguf",
    "--ple-gguf", "/path/to/Qwen3.8-Flash-Next-Uncensored-IQ3_XXS-00001-of-00002.gguf",
    "--expert-profile", "terminal/data/expert-profile.bin", "--expert-cache", "auto",
    "--prefill", "512", "--spec", "4", "--spec-min-p", "0.5",
    "--mtp", "mtp/rt", "--max-context", "32768", "--kv", "int8"
  ],
  "cwd": ".",
  "tokenizer": "packs/orca-iq3_xxs/tokenizer",
  "model_name": "orcarouter-qwen3.8-flash-next-uncensored-iq3_xxs",
  "log": "strata-orca-iq3_xxs.log",
  "host": "127.0.0.1",
  "port": 8080
}
```

从仓库根目录运行它：

```sh
terminal/.venv/bin/python terminal/serve/server.py --engine strata --config strata-orca-iq3_xxs.json --port 8080
```

Web 界面在 `http://127.0.0.1:8080`。API 客户端用 `http://127.0.0.1:8080/v1`。这个例子只有文本；
没有配置视觉。

## 范围

- IQ3_XXS 是唯一验证过的 Orca 量化。
- IQ3_M 使用 Q5_0 专家 down 矩阵，原生 GPU 专家路径不支持它。
- 安装器的模型菜单不列这个模型。
- 打包测试：`terminal/.venv/bin/python -m unittest discover -s tools -p test_iq_pack.py`。

## History / older measurements

> **Measured on:** Linux, RTX 5090 (32 GB), Ryzen 9 9950X3D, 128 GB RAM, 2026-09-27, the configuration above.

| 检查 | 结果 |
| --- | --- |
| 打包 | 460 个张量转换，1.39 GiB 转换后的 BF16 权重，共打包 1.43 GiB 稠密权重；48 个专家层保持 IQ3_XXS gate/up 与 IQ4_NL down |
| 测试 | 全部八个打包测试、17 个服务器测试和 GPU gated-residual 一致性检查通过 |
| 服务器冒烟测试 | 算术、Python 代码、翻译、一段更长的解释、多轮复用（复用 25 个提示词 token）、流式取消及随后一次正确回答；引擎 PID 保持不变 |
| 解码速度 | 111 token 的解释 77.7 token/秒（引擎解码计时），请求总时长 1.77 秒 |

这些是冒烟测试和一次简短测量，不是质量基准、全上下文压力测试或一般吞吐声明。