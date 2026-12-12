# CUDA1-3 专家缓存与 peer 层（实验性）

> 译自 [docs/SECOND_GPU.md](../docs/SECOND_GPU.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向手工调优引擎、想用第二块、第三块或第四块卡额外存放专家的用户。这些是实验性的引擎设置。
应用或 `strata launch` 里的普通多 GPU 用法见 [MULTI_GPU.md](MULTI_GPU.md)。这些设置以 `"args"`
条目写进运行配置（`strata-*.json`）；它们是引擎 flag，不是 `strata launch` flag。

> **本页内容：**[工作方式](#工作方式) · [助手缓存](#助手缓存) · [更快的助手解码](#更快的助手解码--remote-expert-opt) ·
> [Peer 层](#peer-层--peer-device) · [常驻 RAM 模式](#助手缓存的常驻-ram-模式) ·
> [选择主设备](#windows-上选择主设备strata_primary_device) · [History](#history--older-measurements)

## 工作方式

CUDA0 保留稠密层、KV 与状态、草稿层（MTP）及它自己的专家缓存。最多三个独立的专家缓存按顺序
填满 CUDA1、CUDA2 和 CUDA3。每个专家只有一个所有者：CUDA0、某块助手卡，或 CPU 池。每个助手
在 CPU 池工作时计算它的行，结果经私有的锁页主机缓冲返回，然后 CUDA0 继续该层。每层等待所有
助手。

- 不需要点对点访问。提示词 prefill 仍用 CUDA0；助手服务解码，包括草稿验证。
- 每块助手卡必须至少留 512 MiB 空闲。按顺序启用各层（先 CUDA1 再 CUDA2）。
- 启动日志报告每卡的槽数与 GiB，每个请求报告每个助手计算了多少专家条目。
  用一块、两块和四块 GPU 对比相同的请求。仅看显存占用不能说明有效的卸载。
- 更长的上下文在 CUDA0 上预留更多 KV，缩小它的自动专家缓存。
- WDDM 下（Windows、WSL2）助手开启时只有 8 GiB 的主机专家 arena 注册给 CUDA
  （`STRATA_ARENA_PIN_GIB` 可覆盖）。Linux 上整个 arena 都注册。
- CUDA0 专家缓存的 GPU 命中路径给出的输出与关缓存的运行有分歧。在生成的 token 得到验证之前，
  把性能当作实验性的。

## 助手缓存

| 引擎 flag | 含义 |
| --- | --- |
| `--expert-cache-device1 N\|auto` | 用 N 个专家填满 CUDA1，或装多少算多少。 |
| `--expert-cache-device2 N\|auto` | 用更多专家填满 CUDA2。 |
| `--expert-cache-device3 N\|auto` | 用更多专家填满 CUDA3。 |
| `--expert-cache-remote-placement stripe\|layer` | `stripe`（默认）把排好名的专家列表摊到各助手。`layer` 把每层给一个助手（层号对卡数取模），在 USB4 上可减少设备切换，但可能更慢。 |

随附的 profile 对 8,000 个 `(layer, expert)` 对排名。CUDA0 拿它平常的 `--expert-cache auto` 份额。
只有 CUDA1 时它拿剩余的对里排前面的。有 CUDA2 或 CUDA3 时，剩余的排名对轮流分给各助手，然后
其余所有对按先专家后层的顺序分，于是额外的显存被填满，尽管未排名的专家可能很少被路由到。

`auto` 按分到的排名、用实际对齐的专家字节数与空闲显存填充每个助手，保留 512 MiB 余量。
它在启动时按容量而非吞吐量定大小，一块卡被截短的尾部不会移到另一块卡。显式的数字仍然有效。

模型与 profile 参数旁边的引擎参数示例：

```text
--expert-cache auto --expert-cache-device1 auto --remote-expert-opt
```

要在不重新编译的情况下改槽数，编辑已存配置里的值并重启。

**按卡真实空闲显存定助手大小。**Windows 上 `auto` 读进程的 WDDM 预算。它看不到桌面、视觉编码器
（另一个进程）、流式主机或其他应用。在还要驱动显示的卡上自动定大小的助手会超额承诺，WDDM 用
系统内存为超出部分兜底。显存共享的卡上用显式数量。

## 更快的助手解码（`--remote-expert-opt`）

`--remote-expert-opt`（仅 serve 模式）优化助手缓存。主缓存避免收入助手已持有的专家，助手用
频繁被路由的 CPU 未命中替换冷专家，每个助手在返回每 token 一个向量之前先在它的 GPU 上把专家
输出归约成加权和，没有 CPU 专家工作的 token 跳过 CPU 激活量化。没有助手缓存时它什么都不做，
普通的层拆分照旧运行。

- setup 给有两块或更多 GPU 且带助手缓存的配置加上它。要去掉它，用 setup 的
  `--no-remote-expert-opt` 或配置里的 `"remote_expert_opt": false`（setup 再跑时保留）。
- 它改变浮点求和顺序，所以不宣称输出逐位相同。
- 它把 `--pipeline-windows` 关掉（[MULTI_GPU.md](MULTI_GPU.md#流水线窗口)）。两者留一个。
- 它的作者只测过两卡 CUDA 运行。三卡和四卡未验证。
- 它不适用于下文的 `--peer-device` 路径。

## Peer 层（`--peer-device`）

`--peer-device N` 在 CUDA 设备 N 上放第二个自适应专家缓存。它拿 CUDA0 缓存不持有的排名对，
装多少算多少。peer 为解码窗口和提示词块计算它自己专家的行。激活与结果经 NVLink 或其他
点对点路径传输。它是上面助手缓存的替代方案，不是它们旁边的第三层。

| Flag | 默认 | 含义 |
| --- | --- | --- |
| `--peer-device N` | 关 | 在 CUDA 设备 N 上启用该层（N >= 1）。 |
| `--peer-reserve-mib M` | 600 | peer 卡上留空的显存。在这之外两块卡上都留几百 MiB 空闲，因为提示词路径在首次使用时加载它的内核与 cuBLAS。 |
| `--peer-slots N` | 0 | 把该层上限设为 N 个专家；0 表示装多少算多少。 |
| `--peer-adapt-swaps N` | -1 | peer 上每个自适应轮的交换数；-1 用主卡的 `--adapt-swaps`。 |
| `--peer-prefill-rows N` | -1 | 每个提示词块的行中 peer 计算的比例；-1 是 chunk x top-k 的一半，0 让提示词行留在主卡。 |

两块卡是否真能交换数据在启动时用两个方向的各一次拷贝测试。如果拷贝到达时是错的，日志会说明，
提示词路径改走主机路由（激活与行经映射的主机内存）。`STRATA_PEER_NO_P2P=1` 手工要求那条路由。

经服务器使用时，在配置的 `"gpu"` 里列出两块卡（例如 `[0, 1]`，编号按 `nvidia-smi` 的编号），
并在 `"args"` 里加 `--peer-device 1`。这个编号是卡在那个列表里的位置（`"gpu": [2, 0]` 时
`--peer-device 1` 是 `nvidia-smi` 的卡 0）。`"gpu"` 里的多块 GPU 否则是层拆分；服务器
只在参数中没有 `--peer-device` 时才加 `--layer-split`。

`--peer-device` 需要 `--expert-profile` 和一个启用的专家缓存，且设备必须可见。它拒绝
`--layer-split` 与 `--expert-cache-device1..3`：

```text
strata generate: --peer-device cannot be combined with --layer-split (use one or the other)
strata generate: --peer-device cannot be combined with --expert-cache-device1..3 (the peer tier already caches experts there)
```

有 peer 时，提示词路径保留 MMQ 路径（融合的 int8 提示词路径不与 peer 的行组合）。该层的大小
是手动的（`--peer-reserve-mib`、`--peer-slots`）。同一专家集拆在两卡上时，在精确性门槛下生成的
token 与单 GPU 运行逐字节相同。


### 直接 flag 与自主窗口（实验性，默认关闭；PR #7310）

面向没有点对点能力的卡上 `--peer-device` 解码的两个开关。两者不设都是关的；都不设时引擎跑
它一直跑的路径（相同 token、相同速度）。

| 设置 | 作用 | 回答 |
|---|---|---|
| `STRATA_PEER_DIRECT_SIGNAL=1` | 当主机对某层已无事可做（没有 CPU 专家、没有跳过的专家、没有助手）时，peer 卡经一个映射的主机字自己抬该层的 flag，而不是等 peer 的行落地后由主机抬。 | **精确**：与不开时相同的 token。在测过的机器上（PCIe 4.0 x16 上的 2x RTX 5080 与 2x RTX 4090）它没有带来速度；PR 作者在 Windows 下 PCIe 4.0 x2 的第二块卡上看到了增益。 |
| `STRATA_PEER_AUTONOMOUS=1` | 整个验证窗口跑时里面没有主机：第二块卡轮询主卡敲响的门铃字，并从它常驻表的设备副本规划自己的专家。 | **仅当每个专家都在两块卡之一上时才精确。**有专家两块卡都不在时引擎把该模式关掉（一行日志）并由主机计算它们。主卡不是 sm_120 时它也保持关（在 2x RTX 4090、sm_89 上它启动不了）。 |
| `STRATA_PEER_AUTONOMOUS_LOSSY=1` | 专家两块卡都不在时仍保持自主窗口开着。那些专家被**留出**窗口（它们的行是陈旧的或为零），所以回答会变，同一提示词的重复可能不同。它快就快在这里。 | **改变回答。**质量未测；研究用开关。 |
| `STRATA_PEER_AUTONOMOUS_FORCE=1` | 在主卡不是 sm_120（以及 HIP）上运行自主窗口。给测试者：在 2x RTX 4090 上启动没有返回。 | |

带 `STRATA_ADAPT_OVERLAP=1` 时自主窗口不会等自适应副本落地（等待的主机循环不在它里面），所以
那时引擎拒绝 `STRATA_PEER_AUTONOMOUS`，带一行日志，并跑正常的 peer 路径；
`STRATA_PEER_AUTONOMOUS_FORCE=1` 不覆盖这一条。`--spec` 与平常的 peer flag 不变。卡住的窗口的
释放：停滞看门狗在释放其他等待时释放门铃字；被杀的引擎不留内存（已用 SIGKILL 与 SIGTERM 核实）。

## 助手缓存的常驻 RAM 模式

`--resident-experts`（低内存模式）与助手缓存一起工作。助手持有的专家被排除在 RAM 副本之外，
助手的补充经源读取：RAM 副本持有那些字节时读 RAM 副本，否则读模型文件。

## Windows 上选择主设备（`STRATA_PRIMARY_DEVICE`）

引擎在运行时编号为 0 的设备上运行模型。Windows 的 HIP 运行时按固定顺序枚举卡，
`HIP_VISIBLE_DEVICES` 只做过滤，所以当更快的卡排在第二时，模型只能落在更慢的那块上。
`STRATA_PRIMARY_DEVICE=N` 选另一个可见序号作主设备。不设或 0 保持默认。

- 助手缓存（`--expert-cache-device1..3`）按顺序拿主设备之外的可见设备。
- peer 层用同一序号。
- 设了它时层拆分被拒绝。
- NVIDIA 卡不需要它：`CUDA_VISIBLE_DEVICES` 配 `CUDA_DEVICE_ORDER=PCI_BUS_ID` 已经能重排。

## History / older measurements

每行是一台机器，由改动的作者或社区成员报告。

| 设置 | Measured on | 结果 |
| --- | --- | --- |
| `--remote-expert-opt` | 双 RTX 4090（PR 作者） | 对普通助手路径混合 +63%、代码解码 +132% |
| `--remote-expert-opt` | RTX 5090 + RTX 4090（PR 作者） | 混合 +28%、代码 +63% |
| HIP 上助手的 PCIe 份额 | 2x RX 6900 XT，各 PCIe 4.0 x8，IQ3_S（社区） | 修复前解码 40 tok/s、主卡每个验证窗口等 43 ms；修复后 66 tok/s 和 19 ms。`--pcie-frac 0` 避开了该开销（[报告](../docs/bench-results/2026-10-04-rdna2-helper-pcie-share/README.md)） |
| 带助手的常驻 RAM 模式 | RX 6800 (16 GB) + RX 6600 (8 GB)、Windows 11、i5-11400F、32 GB 内存 | RX 6800 单独约 37.5 tok/s；带 3,800 槽助手在 8K-token 请求上约 40.6 / 44.2 tok/s；CPU 池专家份额从约 2.9 降到约 0.4 条目每层窗口 |