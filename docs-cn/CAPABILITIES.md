# 哪个模型跑在哪种硬件上

> 译自 [docs/CAPABILITIES.md](../docs/CAPABILITIES.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)
>
> 注意：上游此页由 `tools/capability_table.py` 从 [docs/data/capabilities.json](../docs/data/capabilities.json) 与 v0.2.49 发布的包名（[docs/data/release.json](../docs/data/release.json)）自动生成，勿手改原文；译文随基线同步整体重生成。

- **已打包（Packaged）**：发布版中面向该硬件的引擎包。从发布的文件名读出。
- **支持（Supported）**：这些文档承诺的范围。*未测试（untested）* 指包存在、但没有任何承诺。
- **已测量（Measured）**：该组合的数字发表在哪里。空表示没有发表；不代表该组合跑不起来。

应用与 Terminal 0.2.49，Control 与引擎 0.1.101；这些包停在 0.1.97：engines linux-aarch64-cuda-cuda13、linux-x86_64-cuda-cuda12、linux-x86_64-cuda-cuda13、linux-x86_64-sycl、windows-x86_64-cuda-cuda12、windows-x86_64-cuda-cuda13、windows-x86_64-sycl；这些包停在 0.1.98：engines linux-x86_64-hip-halo、linux-x86_64-hip-rx6000、linux-x86_64-hip-rx7900、linux-x86_64-hip-rx9070、macos-arm64-metal、windows-x86_64-hip；这些包停在 0.1.99：DeepSeek 引擎 linux-aarch64-cuda-cuda13、linux-x86_64-cuda-cuda12、linux-x86_64-cuda-cuda13、linux-x86_64-hip-halo、linux-x86_64-hip-rx6000、linux-x86_64-hip-rx7900、linux-x86_64-hip-rx9070、linux-x86_64-sycl、macos-arm64-metal、windows-x86_64-cuda-cuda12、windows-x86_64-cuda-cuda13、windows-x86_64-hip、windows-x86_64-sycl。应用、Control 与引擎的版本不同是有意为之。

## 一览

| 模型 | Windows 上的 NVIDIA | Linux 上的 NVIDIA | NVIDIA DGX Spark | Windows 上的 AMD | Linux 上的 AMD | Linux 上的 Intel Arc | Windows 上的 Intel Arc | Apple silicon |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Qwen3.8-Flash-Next](#qwen38) | 是 | 是 | 是 | 是 | 是 | 是 | 未测试 | 是 |
| [Qwen3.6-35B-A3B](#qwen36) | 是 | 是 | 未测试 | 是 | 是 | 否 | 否 | 否 |
| [Qwen4-35B-A3B](#qwen4) | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |

<a id="qwen38"></a>

## Qwen3.8-Flash-Next

模型指南：[MODELS.md](MODELS.md#qwen38-flash-next)。

| 硬件 | 已打包 | 支持 | 限制 | 已测量 |
| --- | --- | --- | --- | --- |
| Windows 上的 NVIDIA | `cuda-cuda12`、`cuda-cuda13` | 支持 | - | [README](../README.md) 速度表；[DETAILS.md](../docs/DETAILS.md) |
| Linux 上的 NVIDIA | `cuda-cuda12`、`cuda-cuda13` | 支持 | - | [DETAILS.md](../docs/DETAILS.md) |
| NVIDIA DGX Spark | `cuda-cuda13` | 支持：GB10 | - | [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| Windows 上的 AMD | `hip` | 支持：RX 6000、7000 与 9000，Ryzen AI Max | - | [STRIX_HALO_WINDOWS.md](STRIX_HALO_WINDOWS.md)；[AMD_HIP.md](AMD_HIP.md) |
| Linux 上的 AMD | `hip-halo`、`hip-rx6000`、`hip-rx7900`、`hip-rx9070` | 支持：RX 6000、7000 与 9000，Radeon AI PRO R9700，Ryzen AI Max | RX 6000 的验证方式与新卡不同（[AMD_HIP.md](AMD_HIP.md)）。 | [AMD_HIP.md](AMD_HIP.md)；[STRIX_HALO.md](STRIX_HALO.md) |
| Linux 上的 Intel Arc | `sycl` | 支持：Arc A 系列与 B 系列 | 仅 Linux（Ubuntu 24.04 或更新）；先为卡准备模型，各卡有自己的限额（[INTEL_ARC.md](INTEL_ARC.md)）。 | [INTEL_ARC.md](INTEL_ARC.md) |
| Windows 上的 Intel Arc | `sycl` | 有包、未测试 | Windows 的 Intel 包有发布，但没有该引擎在 Windows 上运行的记录；那里只有 `strata-inkling` 有文档（[INTEL_ARC.md](INTEL_ARC.md#windows)）。 | - |
| Apple silicon | `metal` | 支持：M1 或更新，macOS 15 或更新 | 在 macOS 15 上 Qwen 引擎读提示词更慢（我们的测量约 10 倍），因为一个 macOS 26 的特性是关着的（[MAC.md](MAC.md#限制此版本)）。 | [MAC.md](MAC.md#实测m5-max128-gb)（M5 Max、128 GB） |

<a id="qwen36"></a>

## Qwen3.6-35B-A3B

模型指南：[QWEN36.md](QWEN36.md)。

| 硬件 | 已打包 | 支持 | 限制 | 已测量 |
| --- | --- | --- | --- | --- |
| Windows 上的 NVIDIA | `cuda-cuda12`、`cuda-cuda13` | 支持 | - | [QWEN36.md](QWEN36.md) |
| Linux 上的 NVIDIA | `cuda-cuda12`、`cuda-cuda13` | 支持 | - | [QWEN36.md](QWEN36.md) |
| NVIDIA DGX Spark | `cuda-cuda13` | 有包、未测试 | 引擎包是同一个；没有页面记载 Qwen3.6 在 Spark 上的运行。 | - |
| Windows 上的 AMD | `hip` | 支持 | - | [QWEN36.md](QWEN36.md) |
| Linux 上的 AMD | `hip-halo`、`hip-rx6000`、`hip-rx7900`、`hip-rx9070` | 支持 | - | [QWEN36.md](QWEN36.md) |
| Linux 上的 Intel Arc | 无 | 不能运行 | Intel Arc 引擎不跑这一家族（[QWEN36.md](QWEN36.md)）。 | - |
| Windows 上的 Intel Arc | 无 | 不能运行 | Intel Arc 引擎不跑这一家族（[QWEN36.md](QWEN36.md)）。 | - |
| Apple silicon | 无 | 不能运行 | Mac 引擎不跑这一家族（[QWEN36.md](QWEN36.md)）。 | - |

<a id="qwen4"></a>

## Qwen4-35B-A3B

模型指南：[QWEN4_35B.md](QWEN4_35B.md)。

| 硬件 | 已打包 | 支持 | 限制 | 已测量 |
| --- | --- | --- | --- | --- |
| Windows 上的 NVIDIA | `cuda-cuda12`、`cuda-cuda13` | 支持：RTX 20、30、40 与 50 系列 | MTP 草稿层默认开（吃紧的卡上自适应回退）；所有显存大小上都动态弹性视觉。 | [QWEN4_35B.md](QWEN4_35B.md) |
| Linux 上的 NVIDIA | `cuda-cuda12`、`cuda-cuda13` | 支持：RTX 20、30、40 与 50 系列，Hopper/Blackwell | MTP 草稿层默认开；支持多 GPU `--layer-split`。 | [QWEN4_35B.md](QWEN4_35B.md) |
| NVIDIA DGX Spark | `cuda-cuda13` | 支持：GB10 | 统一内存；支持 MTP 草稿层与自动 prefill。 | [QWEN4_35B.md](QWEN4_35B.md) |
| Windows 上的 AMD | `hip` | 支持：RX 6000、7000 与 9000，Radeon AI PRO R9700，Ryzen AI Max | MTP 草稿层默认开；独显与 UMA GPU 上动态弹性视觉。 | [QWEN4_35B.md](QWEN4_35B.md)；[AMD_HIP.md](AMD_HIP.md) |
| Linux 上的 AMD | `hip-halo`、`hip-rx6000`、`hip-rx7900`、`hip-rx9070` | 支持：RX 6000、7000 与 9000，Radeon AI PRO R9700，Ryzen AI Max | ROCm 7.14.1；MTP 草稿层默认开；动态弹性视觉。 | [QWEN4_35B.md](QWEN4_35B.md)；[AMD_HIP.md](AMD_HIP.md) |
| Linux 上的 Intel Arc | `sycl` | 支持：Arc A 系列与 B 系列（B580、B60、Pro B70） | Battlemage 自动启用 DFlash2；Alchemist 用 MTP/普通（[INTEL_ARC.md](INTEL_ARC.md)）。 | [INTEL_ARC.md](INTEL_ARC.md) |
| Windows 上的 Intel Arc | `sycl` | 支持：Arc B 系列（Pro B70、B65、B580、B570、B60） | Windows 的 SYCL 包面向 Battlemage（`bmg-g31`、`bmg-g21`）；A 系列用 Linux 或 SPIR-V 构建（[INTEL_ARC.md](INTEL_ARC.md)）。 | [INTEL_ARC.md](INTEL_ARC.md) |
| Apple silicon | `metal` | 支持：Apple Silicon（M1 或更新，macOS 15 或更新） | Metal 引擎支持 `.strata` 层级与带 MTP 起草和视觉的 GGUF 构建（[MAC.md](MAC.md)）。 | [QWEN4_35B.md](QWEN4_35B.md)；[MAC.md](MAC.md) |
