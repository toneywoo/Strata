# EXPDEC：验证窗口的路由专家连同组的激活放进共享内存（`STRATA_EXPDEC`）

> 译自 [docs/EXPERTDEC.md](../docs/EXPERTDEC.md)｜基线 commit `233fe3b3d`（2026-12-30 随上游 main 新译）｜2026-12-30 译｜[索引与约定](INDEX.md)

在 CUDA 与 HIP 上受支持。在 RDNA4 HIP（`gfx1200`/`gfx1201`）上，EXPDEC 对 gate/up 与 `Q2_0` down 投影默认开启（`STRATA_EXPDEC=0` 关掉 EXPDEC，`STRATA_EXPDEC_DOWN=0` 保留默认的 down 内核）。在 CUDA 与其他 HIP 目标上是选装的，经 `STRATA_EXPDEC=1`（不设或 `0` 启动默认内核）。输出与默认内核逐位相同（见下面"逐位"；`expdec_bench` 检查它）。

## 它改变什么

`native_expert_grouped`（`engine/src/kernels/cuda/iq_kernels.cu`）计算验证窗口里驻留在显存中的路由专家：组 g 是一个专家的 blob，它的条目是窗口里挑中它的行（1 到 T，T = 窗口的 token 数）。默认的 gate/up 内核（`native_gu_multi_kernel`）已经每块对每个权重部件解码一次并施加到组的条目上（`row_dot_80_sub16<NC>`），但施加时要用 9 次分散的 4 字节加载从全局内存重读每个条目的 q8_1 块（36 字节的块：一个 warp 的加载触碰 16-32 个扇区）。在 RTX 2080 Ti 的 131k 解码上，这让多一个条目的代价约为整个专家的 60%（每专家每层约 1.6 us 对约 2.6 us），尽管它什么都不从 DRAM 读。

`expdec_gu_kernel`（gate/up：n_embd 2560 的 IQ2_XXS、IQ2_XS、IQ3_XXS、IQ3_S、IQ2_S）与 `expdec_down_kernel`（down：n_ff 640 的 Q2_0；IQ4_NL 带 `STRATA_EXPDEC_D20=1`）则：

- 把组的条目（一次 4 个，与默认相同）以这样一种布局暂存进共享内存：一次调用的 8 个字是两次无 bank 冲突的 16 字节加载（块的两个半在各自的平面里），fp16 块规模已经是 float（`__low2float(ds)`，`apply` 计算的那个值）；对 IQ4_NL 字保持在一起、一次调用读两次 8 字节加载；
- 每 lane 计算 R 行（gate/up 的 `STRATA_EXPDEC_R`，1 或 2，默认 1；down 的 `STRATA_EXPDEC_DR` 1/2/4，默认 4）：激活字每 R 行加载一次；
- 每块取 `rb` 行而不是 16（`STRATA_EXPDEC_RB` / `_DRB`；0 = 保持 `STRATA_EXPDEC_MINBLK`（默认 800）块在启动里的最大数），于是暂存摊薄到 35-140 KB 的权重上；
- IQ3_XXS 与 IQ3_S 的码本也暂存进共享内存（IQ2 的本来就在）；
- gate/up `__launch_bounds__(256, STRATA_EXPDEC_MINB)`，默认 4（至多 64 寄存器、每 SM 4 块，与默认内核相同；`2` 允许 128）。

列表之外的格式对该角色保留默认内核；`STRATA_OLD_IQ_MMVQ=1` 关 EXPDEC，正如它关 multi 内核。`Q2_0` down 投影由 `STRATA_EXPDEC_DOWN` 控制：在 `gfx12`（RDNA4）上默认 `1`（`STRATA_EXPDEC_DOWN=0` 禁用它）；在 CUDA 与其他 HIP 目标上默认 `0`（`STRATA_EXPDEC_DOWN=1` 启用它，因为在 RTX 2080 Ti 的 131k 解码里带 EXPDEC 的 `Q2_0` down 比默认内核慢约 10%，尽管单看微基准它是 0.78x）。`IQ4_NL` down 投影在所有架构上仍是选装（`STRATA_EXPDEC_D20=1`）。

在 HIP 上，跨步的解码调用（`grid_groups` < 上限：一个 token 或验证窗口的专家）保持布局 0，于是它在 EXPDEC 覆盖该格式的地方跑 EXPDEC。两个选装开关改变这一点（#10584）：

- `STRATA_HIP_EXP_STRIDED8=1` 把这样的调用当作跨上限的完整调用运行，于是它取卡的布局（`STRATA_RDNA23` 下的模式 8），并保留跨步调用默认取的 down（EXPDEC 覆盖 down 格式处用 EXPDEC 的，否则用模式 8 自己的，与纯 down 逐位相同）。模式 8 的 gate/up 与纯 gate/up 逐位相同，所以**整个运行的输出与默认的逐位相同**。开着它时，模式 8 对 n_embd 2048 的 IQ 格式的 gate/up 以一次 16 字节拷贝它的输入与码本（相同的位）；
- `STRATA_HIP_EXP8_EXPDEC_DOWN=1` 把 EXPDEC 的 down 也给真正的完整调用（验证窗口、提示词），那里默认是模式 8 自己的 down。每个完整调用更快，但**不是默认输出**：两个 down 以另一个次序求和。

`STRATA_EXPDEC=1` 第一次遇到一个（角色，格式）时引擎写一行，例如
`strata expdec: CUDA1 gate/up type 21: expdec_gu_kernel R 1 MINB 4, 16 rows per block, grid 80 x 10 (cap 10 groups), captured into a graph`
（或 `... not covered: the default kernel runs`）。

API（`engine/include/strata/kernels/iq_kernels.hpp`）：`native_expert_set_expdec`、`native_expert_set_expdec_params` / `native_expert_expdec_params`（`NativeExpertExpdecParams`）、`native_expert_expdec_takes`. 旋钮在启动时从环境读取；捕获的图保留它们捕获时的内核。

## 逐位

对每个（行，条目），求和都是默认内核的那棵树——gate/up 用 `row_dot_80_sub16`（16 lane 子 warp 的 lane t：调用 t、t+32、t+64 进 `s`，t+16、t+48 进 `s16`，`s = __fadd_rn(s, s16)`，蝶形 xor 8-4-2-1），IQ4_NL 用 `row_dot_40_sub8`，Q2_0 用 `row_dot_20_sub16`：相同的 lane 以相同的次序做相同的调用，而 `apply_u` 是 `apply`——相同的整数与浮点运算以相同的次序作用在相同的字上（q8_1 块从共享内存而不是全局读取）。组的条目彼此独立，所以每趟暂存多少个不要紧；每 lane R 行与每块 `rb` 行只改变哪个 lane 计算什么。`s += d * sumi` 的 FMA 收缩在两个内核里是同一表达式上相同的编译器决定。基准测试证实了它：每格都 `identical`（10 个格式对 x T 1-4 x 2 种窗口形状 x 每个变体 x 2 块卡）。

## 微基准：`expdec_bench`

不在默认构建里：`cmake --build <dir> --target expdec_bench`。

```
expdec_bench [reps=300] [device=-1] [groups=20] [pairs=all] [choices=def,dec,dec:r2,dec:b4,dec:r2:b4] [shape=real]
```

对：模型的 5 个 gate/up x 2 个 down 格式，或 `21/20,16/42`。选择：`def`（参考）与 `dec[:r<1|2>][:d<1|2|4>][:b<2|4>][:w<0|1>][:x<0|1>][:g<n>][:h<n>][:m<n>]`（gate/up 与 down 的每 lane 行数、每 SM 最小块数、down 也用 EXPDEC、还有 IQ4_NL、每块行数、最小块数；缺的字段取引擎的值）。形状：`real` = 每个 token 从 `groups` 个不同的里挑 10 个专家（T=1：10 组 x 1 条目；T=2：20 x 1；T=4：20 组、40 条目）；`single` = 10 个 T 组、每组一个条目；`both` 还打印按专家 / 按条目的分解。每格一行：`dev T shape gu/d choice all_us gu_us down_us GB/s pct identical|DIFFERENT`（整个调用，然后单看 gate/up 与 down 阶段；输出对 `def` 的 memcmp；有任何不同则退出 1）。blob 在 >= 96 MB 上轮换，于是每个调用都从 DRAM 冷读它的权重，正如解码对每层做的那样。
Gate/up 阶段，每次调用 us，合成 blob，20 个不同的专家（形状 `real`）；`dec` = 上面的默认值：

| 卡 | 格式 | T=1 def / dec | T=2 | T=3 | T=4 |
|---|---|---|---|---|---|
| RTX 2080 Ti | IQ3_S | 72 / 0.73x | 112 / 0.79x | 124 / 0.75x | 138 / 0.74x |
| RTX 2080 Ti | IQ3_XXS | 61 / 0.79x | 95 / 0.84x | 107 / 0.79x | 119 / 0.77x |
| RTX 2080 Ti | IQ2_XXS | 42 / 0.98x | 74 / 0.92x | 86 / 0.86x | 97 / 0.84x |
| RTX 2080 Ti | IQ2_XS | 60 / 0.75x | 80 / 0.92x | 92 / 0.87x | 104 / 0.84x |
| RTX 2080 Ti | IQ2_S | 62 / 0.75x | 83 / 0.92x | 96 / 0.86x | 109 / 0.84x |
| RTX 3060 | IQ3_S | 74 / 1.09x | 144 / 0.99x | 154 / 0.89x | 174 / 0.87x |
| RTX 3060 | IQ3_XXS | 78 / 0.89x | 132 / 0.92x | 143 / 0.90x | 162 / 0.82x |
| RTX 3060 | IQ2_XXS / XS / S | 60-68 / 0.90-1.04x | 112-118 / 0.89-1.00x | 119-136 / 0.89-0.95x | 132-149 / 0.87-0.91x |

按专家 / 按条目代价（每层调用 us，RTX 2080 Ti，IQ3_S gate/up）：默认 5.20 / 1.26，带 EXPDEC 3.73 / 0.64。Down Q2_0 带 `w1`（down 也用 EXPDEC）：基准测试里两块卡上 0.65-0.85x；down IQ4_NL 0.95-1.07x（无增益，故用默认内核）。

## 在引擎里

131k 解码的 nsys（层拆分：RTX 3060 层 0-15，RTX 2080 Ti 层 16-47 与 head，`--pipeline-windows 2`，Windows，96 个验证窗口），每窗口内核时间中位数，T = 1 / 2 / 3 / 4：

| | 默认 | EXPDEC |
|---|---|---|
| RTX 2080 Ti，gate/up 内核 | 1.60 / 2.58 / 3.51 / 4.16 ms | 1.42 / 2.07 / 2.75 / 3.20 ms (-11 / -20 / -22 / -23%) |
| RTX 2080 Ti，gate/up 每行斜率 | +0.86 ms | +0.60 ms |
| RTX 3060，gate/up 内核 | 0.77 / 1.43 / 1.97 / 2.23 ms | 0.80 / 1.21 / 1.83 / 1.84 ms |
| RTX 2080 Ti，down Q2_0 带 `STRATA_EXPDEC_DOWN=1` | - | 比默认慢约 10%（故默认关） |

端到端，同一台机器，一个确定性的 131k 基准（强制 token 与窗口大小、1024 token、B-A-B 开关 / 关 / 开）：**+1.1%** 解码 token/s（两个 B 臂 +0.0 与 +2.1，没有 B 低于 A），文本相同。专家内核约占关键阶段时间的 20%，EXPDEC 从中取约 20%，所以端到端数字天生就小；这个开关便宜、逐位相同且默认关。

这里没做的：权重侧（`Split<TG>::load` 每次调用每行 8-9 次两字节加载；以 16 字节加载暂存进共享内存的权重 tile 是下一步），以及 T=1 的平铺代价。
