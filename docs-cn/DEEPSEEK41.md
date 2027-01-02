# DeepSeek-V4.1-Flash-1214（`strata-dsv41`）

> 译自 [docs/DEEPSEEK41.md](../docs/DEEPSEEK41.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

Strata 在其专用形状引擎（`strata-dsv41`，包形状 `dsv41`）上直接运行
[DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) 的 5 分片
[ISTA-DASLab GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) 文件，
没有包转换步骤。

## 快速开始

```sh
strata launch --family deepseek41 --model GSQ-RCO-IQ1_S --plan
strata launch --family deepseek41 --model GSQ-RCO-IQ1_S --yes --no-tui
```

## 支持的量化

| 构建 | 位宽 | 5 分片总计 | MoE 专家 | 推荐硬件 |
| --- | ---: | ---: | ---: | --- |
| **GSQ-RCO-IQ1\_S** *（默认）* | 1.50 bpw | 96.71 GiB | 91.87 GiB | 12–24 GiB GPU + 96–128 GiB RAM |
| **GSQ-RCO-IQ1\_M** | 1.75 bpw | 112.73 GiB | 107.89 GiB | 16–32 GiB GPU + 128 GiB RAM |
| **GSQ-RCO-IQ2\_XXS** | 2.00 bpw | 129.27 GiB | 124.21 GiB | 24–32 GiB GPU + 128–192 GiB RAM 或 UMA |

稠密主干约 5.8 GiB、钉在 GPU 上，热专家填满剩余的显存，冷专家自动溢写到主机 RAM 或 SSD。

## 内置伙伴

- **Engram 表（3 格式自动选择）：** Strata 按优先顺序自动选择模型旁边最好的本地 Engram 表：
  1. `DeepSeek-V4.1-Flash-1214-Engram-IQ4_NL.gguf`（**103.00 GiB**，默认下载）
  2. `DeepSeek-V4.1-Flash-1214-Engram-Q8_0.gguf`（**100.8 GiB**，本地 sidecar / 自定义镜像）
  3. 官方 1214 MXFP8 safetensors（`model-00047-of-00048.safetensors` + `model-00048-of-00048.safetensors`，**189.12 GiB**）
- **DSpark-3 MoE 起草器：** `dspark-DeepSeek-V4.1-Flash-1214-MXFP4.gguf`（**7.92 GiB**），默认开、带自适应回退。
- **视觉：** `mmproj-DeepSeek-V4.1-Flash-1214-Q8_0.gguf`（**0.48 GiB**）或 `mmproj-DeepSeek-V4.1-Flash-1214-BF16.gguf`（**0.91 GiB**）。

## 硬件支持

- **NVIDIA（CUDA）：** Windows x86-64、Linux x86-64 与 NVIDIA DGX Spark（Linux ARM64）
- **AMD（HIP）：** Windows 与 Linux
- **Intel Arc（SYCL）：** Windows（Linux SYCL 计划在后续发布）
- **Apple Silicon（Metal）：** macOS ARM64

上下文可扩展到 1M token（`1,048,576`；默认 `131,072`）。采样默认值遵循官方模型卡
（`temperature=1.0`、`top_p=1.0`），思考用力度层级为 `none`、`low`、`medium`、`high` *（默认）* 与 `max`。