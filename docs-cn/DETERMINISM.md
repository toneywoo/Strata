# 确定性与相同文本承诺

> 译自 [docs/DETERMINISM.md](../docs/DETERMINISM.md)｜基线 commit `233fe3b3d`（2026-12-30 随上游 main 新译）｜2026-12-30 译｜[索引与约定](INDEX.md)

Strata 把**速度优先的默认值**与**严格可重复性**分开，让用户确切知道两次贪心（`temperature=0`）运行在什么时候保证逐 token 相同、什么时候浮点舍入顺序能改变接近平局的 logits。

## 三个承诺

1. **相同的单聊天设置、无草稿、全部专家驻留在卡上：**
   同一引擎、模型文件、上下文与 K/V 格式、草稿关着（`--spec 2 --suffix-draft 0 --lookup-max-t 0`）的两次启动，在全新启动之间与前缀缓存命中之间产生**相同的贪心文本**。如果它们曾经分叉，那就是阻断发布的 bug。
2. **投机起草（`MTP`、`DFlash2` 或提示词查找）：**
   投机验证只接受与该验证窗口精确匹配验证器自己贪心选择的 token——**绝不**接受未经验证的草稿 token。不过，在批量 GEMM 内核比向量内核以不同次序累加的 GPU 架构上，在一个矩阵乘里验证多行（`T > 1`）相对单行（`T = 1`）执行可能改变浮点归约顺序。草稿是否产生**文本相同**的贪心输出取决于 GPU 架构与起草器（见下面如实的按卡表）。
3. **可重复模式（`--deterministic` 或 `STRATA_REPEATABLE=1`），包括溢出的卡：**
   启用 `--deterministic`（或 `STRATA_REPEATABLE=1`）时，Strata 强制一个统一的可重复配置：
   - **每层 64 个 GPU 溢出暂存槽**（从 16 提高，防止窗口里漏掉的专家静默溢到 CPU FP32 路径，`#9547`）。
   - **验证窗口封顶 `<= 8` 行**（`--spec <= 8`、`--lookup-max-t <= 8`），让最坏情况漏掉的专家留在 64 个 GPU 溢出槽内。
   - **所有漏掉的专家都在 GPU 上计算**（`--pcie-frac 1`，除非显式覆盖）。
   - **没有挂钟自适应交换或驻留漂移**（`--adapt-swaps 0`、`--adapt-every 0`、`--adapt-async 0`、`STRATA_ADAPT_OVERLAP=0`、`STRATA_ADAPT_FETCH=0`、`STRATA_FS_SLOTS=0`、`STRATA_Q4S_TIER_PCIE=1`），以及固定的投机开销表（`STRATA_SPEC_FIXED=1`）。
   - **没有 CPU 提示词拆分**（`STRATA_PREFILL_CPU_SHARE=0`，覆盖设置阶段的 `auto`），**也没有依赖驻留的提示词分组**（`STRATA_PREFILL_GROUP_GATHER=0`）。
   - **按请求的验证计数器：**每个请求在 stderr 与它的 `DONE` 遥测行里记录 `cpu_experts=<N>`，你可以核实发生了 `0` 次 CPU 专家回退。

   带 `--deterministic`（或 `STRATA_REPEATABLE=1`）时，单个聊天在全新启动、缓存命中、反向提示词顺序与溢出的专家缓存（`cpu_experts=0`）之间重复相同。并行聊天（`--batch N`）仍可能不同，只要到达时序改变了哪些聊天共享一个批量窗口。

## 如实的按卡无损起草承诺表（Qwen4-35B-A3B）

状态由 12 提示词相同文本套件（`tools/release_grid/equal_text_suite.py`）在全部专家驻留卡上（`temperature=0`、384 token、5 启动矩阵）填充。

| 卡 / 类别 | 架构 | 无草稿相同文本（2x 启动） | 前缀缓存命中相同文本 | MTP 草稿文本相同 | DFlash2 草稿文本相同 | 备注 |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| **RTX 5090 (32 GB)** | NVIDIA `sm_120` (Blackwell) | 是 | 是 | **是**（454/454） | 每发布验证 | MTP 上跨 `T=1..8` 逐位一致验证 |
| **RTX 4090 / 40xx (16–24 GB)** | NVIDIA `sm_89` (Ada) | 是 | 是 | **否**（从 `T >= 3` 起） | **否**（从 `T >= 3` 起） | 批量 GEMM 舍入在 `T >= 3` 不同；连贯、受质量门控 |
| **RTX 3090 / A4000 / 30xx** | NVIDIA `sm_86` (Ampere) | 是 | 是 | 带 `--deterministic` **是**（`A4000` 上 `12/12`）；默认**否**（`T > 1`） | **否**（`T > 1` 舍入） | `RTX A4000` 上 `P0 == P1 == P2` 逐位一致（`12/12`、`cpu_experts=0`；驻留与 69.3% 溢出）；默认速度模式在接近平局处可能改变 |
| **RTX 4070 / 3060 / 12–16 GB（溢出）** | NVIDIA（溢出） | 是（带 `--deterministic`） | 是（带 `--deterministic`） | **否**（不带 `--deterministic`） | **否**（不带 `--deterministic`） | `--deterministic` 为严格的跨顺序可重复性禁用自适应交换 + CPU 专家溢出（`cpu_experts=0`） |
| **Radeon RX 6700 XT / RDNA2** | AMD `gfx103x` | 是 | 是 | **是**（12/12） | **否**（RX 6800 XT `#11328`） | RDNA2 标量/SIMT 验证跨窗口宽度匹配；DFlash2 在 `#11328` 跟踪 |
| **Radeon RX 7900 XT/XTX / RDNA3** | AMD `gfx110x` | 是 | 是 | 每发布验证 | 每发布验证 | 没有 `--deterministic` 时溢出的专家漂移 |
| **Strix Halo (UMA)** | AMD `gfx1151` | 是 | 是 | **否**（从 `T >= 6` 起） | **否**（从 `T >= 6` 起） | WMMA tile 舍入在 `T >= 6` 改变 |
| **Radeon AI PRO R9700 / RX 9070** | AMD `gfx1201` (RDNA4) | 是 | 是 | 每发布验证 | 每发布验证 | 每个发布经 `equal_text_suite.py` 测试 |
| **Intel Arc Pro B70** | Intel `Xe2` (SYCL) | 是 | 是 | **是** | **否** | MTP 匹配；DFlash2 窗口宽度在接近平局处改变 |
| **Apple Silicon (M1–M5)** | Metal | 是 | 是 | 每发布验证 | 每发布验证 | 每个发布经 `equal_text_suite.py` 测试 |

## 复现与本地测试

对着任何在运行的 Strata 服务器跑独立的 12 提示词相同文本套件：

```bash
# Part A: resident model, 12 prompts (including rewrite prompt) + cache-hit repeat
python3 tools/release_grid/equal_text_suite.py --url http://127.0.0.1:18500 --label nodraft_run1 --out run1.json
python3 tools/release_grid/equal_text_suite.py --url http://127.0.0.1:18500 --label mtp_run --repeat-cached --out mtp.json
python3 tools/release_grid/equal_text_suite.py --compare run1.json mtp.json

# Prefix-cache bisect protocol (#11593: P, P, Q, P with cached_tokens == 0 verification)
python3 tools/release_grid/equal_text_suite.py --url http://127.0.0.1:18500 --bisect-11593
```

批量槽精确性的细节另见 [BATCHING.md](../docs/BATCHING.md#exactness)。