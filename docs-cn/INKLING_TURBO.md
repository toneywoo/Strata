# Inkling-2-Mini turbo（选择性开启的 tail skip）

> 译自 [docs/INKLING_TURBO.md](../docs/INKLING_TURBO.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

面向 NVIDIA（CUDA）与 AMD（HIP）卡上 Inkling-2-Mini 的两个选择性开启预设。**两者默认都是关的，
永远不会是默认。**它们跳过模型为每个词本来要读的一部分专家，于是卡上每个词读得更少。
开任何一个，**回答都与精确结果略有不同**。

Inkling-2-Mini 每个词每层读它 128 个专家中的 8 个。路由器给这 8 个各一个权重。权重最小的专家
对回答影响最小，所以预设把它们留出去。只有在"读专家就是耗时大头"的地方速度才会变快，也就是
只装得下部分模型、其余要从 RAM 或 SSD 取的卡（8 到 12 GB 的卡），以及统一内存机器。

## 如何开启

| 位置 | Turbo | Turbo max |
| --- | --- | --- |
| Terminal | `strata launch --turbo` | `strata launch --turbo-max` |
| 同上，手写 | `--set STRATA_INK_TAIL_SKIP=turbo` | `--set STRATA_INK_TAIL_SKIP=turbo-max` |
| 引擎 | `strata-inkling --turbo ...` 或 `STRATA_INK_TAIL_SKIP=turbo` | `strata-inkling --turbo-max ...` 或 `STRATA_INK_TAIL_SKIP=turbo-max` |

把 flag 拿掉（或设 `STRATA_INK_TAIL_SKIP=off`），回答就恢复精确。你自己在 `STRATA_INK_TAIL_SKIP`
里设的值优先于 flag。预设开启时 Terminal 会显示警告。应用没有它的开关。Metal、CPU 以及非 Intel Arc
Battlemage 卡上的 SYCL 构建没有它：引擎在启动时会说明，且那些地方回答保持精确。在 HIP 上它作用于
单 token 与验证窗口解码（直接专家路径）。在 Intel Arc Battlemage 卡（Arc Pro B70）上，`--turbo`
改为开启该卡的快速集合（Q8 trunk、FP8 hybrid K/V、Quest 块选择、tail skip）；见
[INTEL_ARC.md](INTEL_ARC.md)。

## 两个预设

| | Turbo | Turbo max |
| --- | --- | --- |
| 留出什么 | 仅最后一遍（第 30 到 41 次访问）中权重在 8% 及以下的第 7、第 8 个专家，其余不重新归一 | 每次访问中权重在 8% 及以下的第 6 到第 8 个专家，其余重新归一 |
| `STRATA_INK_TAIL_SKIP` 展开为 | `thr=0.08,rank=7,visits=30-41,cap=0,renorm=0` | `thr=0.08,rank=6,visits=all,cap=0,renorm=1` |
| 跳过的专家读取（实测） | 约 3% | 约 16% |
| 与精确回答的差异（KL，实测） | 约 1e-3（agent 步骤 1.0e-3，代码 1.3e-3，数学 1.3e-3） | 约 1.3e-2 到 2.6e-2 |
| 下一个词与精确相同（实测，模型自己的文本） | 99.0 到 99.2% | 96.5 到 97.3% |
| 速度，token/秒，普通解码（实测） | RTX 5070 12 GB：+1%；RTX 5060 8 GB：+0.4 到 +3%；RTX 4090（全部在卡上）：+1% | RTX 5070 12 GB：+22 到 +23%；RTX 5060 8 GB：+18 到 +21%；RTX 3070 8 GB：+9%；RTX 4090：+5% |

说人话：**turbo 是很小的一步**：回答仍与精确结果非常接近，速度增益约百分之一，你几乎注意不到。
**Turbo max** 才是只装得下部分模型的卡上更快的那个（12 GB 卡上约快五分之一），它的回答离精确结果
更远（约每 30 个词就有 1 个与精确会写的下一个词不同，之后的文本可能走向别处）。在我们的测试套件
（工具调用、agent 循环、编码、记忆、数学、最长 64K token 的 needle 文档、24 道图片题）中，两个预设
的通过项数与精确结果都相差不了一两项，所以我们没在那里看到损失，但测试套件很小；实测 KL 的差异
是真实存在的。

Strix Halo 与其他统一内存机器没有测：那里读专家几乎就是全部时间，所以速度增益应接近跳过的份额
（约 3% 和 16%）（计算所得，非实测）。

用 `phaseA-tests/rel0223/tailskip/RESULTS.md` 的速度测试测得（每一臂同一二进制、交替进行、
3 到 5 轮）；在混合卡上各次运行的数字相差几个百分点。

## 其他设置（高级）

`STRATA_INK_TAIL_SKIP` 还接受一个键值列表：`thr`（权重上限，0.08 即 8%）、`rank`（可以被留出的
第一个名次，2 到 8）、`visits`（`all`，或 `30-41`、`0-5+42-47` 这样的区段；第 0 到 5 次访问是最前
的层，6 到 17、18 到 29、30 到 41 是穿过重复层的三遍，42 到 47 是最后的层）、`cap`（每层留出的
权重上限，0 = 不限）、`renorm`（1 = 对剩余权重重新归一）以及 `cold=1`（只留出不在卡上的专家）。
其他设置的例子与测量在 `phaseA-tests/rel0223/tailskip/RESULTS.md`：第一遍（第 18 到 29 次访问）
最敏感；在所有访问中都留出专家比只在最后一遍留出的代价大得多。

测过但**不**属于预设的想法：对留出专家的逐层补偿（`sq.tail_comp`，随附的表全为零）对预设一类的
设置把与精确的差异降低了 0 到 6%（对只留出不在卡上专家的设置最多 19%），所以它并不允许跳过更多；
用一个固定的常驻专家替换冷专家（`sq.resident_fallback`）给出的差异比直接留出不还小，而且也没有
更快。`cold=1`（只留出不在卡上的专家，面向只装得下部分模型的卡）在最后两遍中减少 25 到 35%
来自 RAM 或 SSD 的读取，KL 约 2e-3 到 4e-3，在 8 GB 与 12 GB 卡上快 +4 到 +6%；它作为高级设置
可用，不是预设。数字在 `phaseA-tests/rel0223/tailskip/RESULTS.md` 第 10 节。