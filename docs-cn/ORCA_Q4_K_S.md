# OrcaRouter Uncensored Q4_K_S（手工配置）

> 译自 [docs/ORCA_Q4_K_S.md](../docs/ORCA_Q4_K_S.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

这条路径使用 `orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF` 的三个原始 Q4_K_S 分片，不改写
它们的专家、嵌入或 PLE 表字节。它与安装器的模型菜单无关。三个分片文件名要放在一起。

普通 GGUF 量化了一些 Strata 按 BF16 读取的小投影。`--compat-bf16` 在单独的包里把这些投影
反量化并舍入到 BF16；它不恢复它们的原始精度。Q5_0 PLE 表留在源 GGUF 里，目前使用映射读取器
（`--ple-io mmap`）。Q4_K gate/up 专家与 Q5_0/Q5_1 down 专家保持 GGUF 形式，包括三个张量
跨分片边界的层（每个角色从它自己的分片读取）。GPU 专家内核接受 Q4_K 配 Q5_1（或 Q8_0）down；
Q5_0 down 还不在其列，引擎对含这种层的包拒绝启动（它会指出是哪一层）。

## 构建与准备

Strata 0.2.16 不构建 MMQ 内核，所以这个文件的 Q5_0 down 层还没有 GPU 提示词内核。要运行它，
按下文用 `-DSTRATA_ORCA_Q4KS_MMQ=ON` 构建 v0.2.15 tag。

构建 Strata 时启用 CUDA、原生专家、`STRATA_ORCA_Q4KS_MMQ=ON`（以及下文两个一致性程序需要的
`STRATA_BUILD_TESTS=ON`）。这个选择性开启的选项为 CUDA 或 HIP 编译 Q5_0 GGML MMQ 实例
（Q4_K 与 Q5_1 实例随引擎在 CUDA 上的 K-quant MMQ 构建自带）；常用的 Q8_0 草稿层实例在两种
构建里都保留。HIP 还需要 `STRATA_PREFILL_MMQ=ON`。选择你卡的 compute capability，例如 L40S
上是 `89`。Windows 上用 Ninja 和 CUDA 12.6 时，使用 Visual Studio 开发者环境并加
`-DCMAKE_CUDA_RUNTIME_LIBRARY=Shared`，保持 CUDA 运行时链接方式一致。默认的固定 ggml 检出
受项目构建支持。

```sh
cmake -S . -B build -G Ninja -DSTRATA_ENABLE_CUDA=ON -DSTRATA_NATIVE_EXPERTS=ON -DSTRATA_ORCA_Q4KS_MMQ=ON -DCMAKE_CUDA_ARCHITECTURES=89 -DCMAKE_CUDA_RUNTIME_LIBRARY=Shared -DCMAKE_BUILD_TYPE=Release
cmake --build build --target strata native_expert_parity ple_q5_parity
python tools/iq_pack.py --gguf /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00001-of-00003.gguf --out packs/orca-q4_k_s --compat-bf16
```

`iq_pack.py` 需要 NumPy（它用自己的 `tools/strata_gguf.py` 读写 GGUF）。它写出约 1.43 GiB 的
稠密包和一份原生专家清单。原始 112 GB 模型分片按原地读取；`experts.bin` 是可选的，这条命令
不会写它。

启动服务前，用真实文件检查改过的内核：

```sh
build/native_expert_parity /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00001-of-00003.gguf /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00002-of-00003.gguf /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00003-of-00003.gguf 0 5 6 20 47
build/ple_q5_parity /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00001-of-00003.gguf
```

## 引擎 flag

`--native` 与 `--ple-gguf` 传同一个第一分片；Strata 按名字找到另外两个分片。第一次纯文本运行，
用 32K 上下文和保守的缓存。跑通之后，再结合目标机器上的内存测量加大上下文和缓存。

```sh
--pack packs/orca-q4_k_s --native /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00001-of-00003.gguf --ple-gguf /models/Qwen3.8-Flash-Next-Uncensored-Q4_K_S-00001-of-00003.gguf --ple-io mmap --expert-profile data/expert-profile.bin --expert-cache auto --prefill 512 --spec 4 --mtp /path/to/mtp/rt --max-context 32768 --kv int8
```

两块 GPU 的常驻服务器模式，加 `--layer-split auto --split-device 1`（CUDA0 与 CUDA1 都可见）。
常用的 Strata MTP 运行时由原始模型的草稿层构建；Uncensored 微调版上的草稿接受率必须实测。
保留这个包里的这个模型自己的 tokenizer。原生包上的 `--expert-cache-per-layer` 给每一层相同
数量的槽，每个槽的大小是该层自己的 blob。`--expert-cache N` 仍然是 N 个最大 blob 的预算。

这个移植不宣称 Q4_K_S 在某台电脑上胜过 llama.cpp。请对比相同的模型字节、提示词、上下文、
输出长度和 GPU 负载；prefill 与 decode 分开报告。