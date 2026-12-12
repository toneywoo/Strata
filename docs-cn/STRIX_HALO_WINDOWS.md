# Windows 上的 Strix Halo（Ryzen AI Max，gfx1151）：安装、能得到什么、要知道什么

> 译自 [docs/STRIX_HALO_WINDOWS.md](../docs/STRIX_HALO_WINDOWS.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

这一页给带 Ryzen AI Max "Strix Halo" 芯片（Radeon 8060S / 8050S，`gfx1151`）的 Windows 电脑。
它说明 Strata 在那上面开箱即用地做什么、配 Qwen3.8-Flash-Next IQ3_S 能期待什么速度，
以及这个硬件上的坑。Linux
构建、工具链与选择性开启的开关在 [STRIX_HALO.md](STRIX_HALO.md)。

本页的结构来自这台电脑的第一份 Windows 指南，由 HaiYunChuang 编写（pull request #3029）。它用手工配置
（`--mmap-experts`、一堆开关、一个批处理文件）测量了 0.1.41 到 0.1.47 的引擎。此后应用与
`strata launch` 接管了其中大部分工作，所以这一版描述 0.2.7 的安装，其中每个数字都重新测过。

## 1. 这台电脑能跑到什么水平

2026-10-26 在一台 GMKtec NucBox EVO-X2 上测得（Ryzen AI Max+ 395，128 GB 共享内存：64 GB 由 BIOS
为图形芯片划走，另外 64 GB 是 Windows 能看到的；Windows 11 Pro，AMD Adrenalin 26.10.1 / 驱动 32.0.32015.7029）。Strata 是 0.2.7 候选发布版
（Terminal 与引擎 0.1.51，构建自 commit `3e468f5de`，ROCm 10.2.0a20260930）。服务器用 `strata launch` 启动，
没有手动设置任何东西；速度来自 `terminal/tools/strata_bench.py` 对运行中服务器的测量（每项测试三轮，取中位数，
用引擎自己的计时；模型在计时开始前已加载）。发布定稿前数字仍可能变动。

**Qwen3.8-Flash-Next IQ3_S**（`strata launch --family qwen --model iq3_s`；131,072 token 上下文，int8 KV，开启图片）：

| 测试 | 结果 |
| --- | --- |
| 短聊天，回答速度 | **44.0 tok/s**（40.6 到 59.5：代码类回答比散文快） |
| 短聊天，首 token 时间 | 0.60 s |
| 4K 提示词，读取速度 | **755 tok/s**（首 token 在 5.4 s 后） |
| 16K 提示词 | **821 tok/s**（19.6 s） |
| 32K 提示词 | **792 tok/s**（40.6 s） |
| 编程代理会话，6 轮 | 69% 的提示词来自对话缓存；回答 47 tok/s；每轮首 token 4.5 s |

提示词各行使用 `terminal/tools/strata_bench.py` 的词表提示词；普通文本对专家来说成本更高、读得更慢
（3 到 5K token 的散文片段上为 124 到 164 tok/s）。这些是速度测量。它们不对回答质量说任何话，
且短聊天的区间取决于文本。本页没有测量其他 Qwen 尺寸。

## 2. 内存与 BIOS

- 在 BIOS 里给图形芯片分配一个**固定的划走量**（被测电脑上是 64 GB）。引擎把划走量与
  Windows 能看到的内存当作一个池子来计，不会更改任何 BIOS 或驱动设置。
- 图形芯片与 CPU 共享那个池子。对 Qwen IQ3_S，引擎把专家读进内存并留在那里（在集成芯片上
  它不向 GPU 驱动注册 arena），并把专家缓存的每个槽位都给出去：启动日志说
  `expert cache auto ... -> 24576 slots` 与 `expert arena: NOT registered with the GPU driver (integrated GPU, UMA mode)`。进程占用
  约 49 GB，还剩 10 GB 内存空闲。加载这种尺寸的模型之前，先关掉其他大型程序。
- 默认的四个并行槽位为槽会话取走共享池的 7.5 GiB（日志说 `--batch: 4 slot sessions ... take
  7.54 GiB`）。用 IQ3_S 时缓存仍然装下了每一名专家，所以在这里少设槽位没有好处；更大的模型可能有。

## 3. 安装

1. 用 Windows 应用（`Strata-<version>-windows-x64-setup.exe`）或 Terminal。这颗芯片的引擎是
   `windows-x86_64-hip-rdna3` 包；应用或 `strata launch` 在首次启动时下载它，`strata update` 保持它最新。
2. 在应用里选模型，或 `strata launch --family qwen --model iq3_s`。用你已有的模型文件时，加上
   `--model-path <文件夹>`（IQ3_S 的两个分片在一个文件夹里：分片 1 是主模型，分片 2 放逐层嵌入
   表，必须保持为单独的文件）。
3. 在被测电脑上、模型文件已在磁盘上时，首次启动花了约 20 分钟：引擎包（158 MB）、
   84 GB 模型文件的检查、图片读取器（0.9 GB）、草稿层（约 5 GB）与一次性打包。下一次启动
   不到两分钟。

`strata launch` 为 IQ3_S 写出的内容（没有我加的开关；如果你手动驱动引擎，就照抄这些设置）：

```
--expert-cache auto --prefill auto --spec 4 --spec-min-p 0.5 --mtp <draft layer>
--max-context 131072 --kv int8 --vision --vram-reserve-mib 700   (backend hip, GPU picture reader)
```

## 4. 默认开启什么

- 在 `gfx1151` 上，引擎自己开启精确速度开关（Linux 上 19 个，Windows 上 18 个，少了 `STRATA_SH_STREAM`，
  见下文；启动行会列出它们；`STRATA_GFX1151_DEFAULTS=0` 全部关掉，而你设置的开关会保留）。它们是那些
  给出与不开时相同答案的开关。`STRATA_HC_Q8=1` 在这里也开着（decode
  快约 9%，接近平局的 token 可能不同）；`STRATA_HC_Q8=0` 保留旧的读取方式。
- `gfx1151` 的 hipBLASLt 表随包发布、无需设置即被选中（日志里的
  `prefill gemm: hipBLASLt tuning enabled (32 rows, gfx1151, version 100500)`）。手工构建的引擎得自行指向它：[AMD_HIP.md](AMD_HIP.md)。
- **在 Windows 的 `gfx1151` 上，矩阵核心提示词集合默认开启**（引擎 0.1.52 及其后的构建）：`STRATA_HIP_WMMA`、
  `STRATA_PF_GEMM`、`STRATA_PA_FAST`、`STRATA_HC_UPMIX` 与 `STRATA_PF_FUSED`。它就是自 021-minipc
  以来在 Radeon 780M 上开着的那套，启动行会列出它（`integrated GPU (gfx1151): the matrix-core prompt set is on ...`）。Qwen IQ3_S 上的提示词：
  4K 688.8 -> 1,192.8 tok/s，8K 787.0 -> 1,283.5，12K 750.4 -> 1,256.5，32K 775.4 -> 1,245.1，64K 748.5 -> 1,188.9（x1.59 到 x1.72；
  交替成对测量，每次只跑一个引擎）。回答在末位比特上有差别：对 0.2.7 默认的首 token KL
  在四条 4K 到 24K 提示词上平均 0.0014，top-1 处处相同，而实测噪声底为 0.00000——
  对比 `HC_Q8` 被接受的门槛是平均 0.0228。`STRATA_IGPU_PROMPT_SET=0` 关掉它，`STRATA_SELECT_WMMA=1` 加回
  块打分器（它测得 x1.003），单个开关可以单独关掉（`STRATA_HC_UPMIX=0`）。
- **提示词用自己的缓冲区，而不是借用专家缓存的槽位**（`--no-prefill-borrow`，引擎 0.1.52 及以后，仅
  Windows 的 `gfx1151`）。借出的槽位里的专家在每个提示词块期间都得从主机 arena 读回，而在这台电脑上
  那次拷贝只有约 0.5 GB/s（UMA 模式下 arena 未向驱动注册）：823 个槽位在一次 3.3 s 的 4K
  提示词里花掉了拷贝线程中的 2.75 s。用自己的缓冲区时，每名专家都留在缓存里（日志里的
  `experts streamed 0 ... resident 24576`），提示词快 8.5%（4K）到 8.9%（8K）。`STRATA_PREFILL_BORROW=1` 把借用找回来。`--prefill auto` 在这台电脑上
  保留 16,384 token 的块而不是退回 2,048：提示词每块把每名专家读一次，所以更大的块读的
  次数更少（32K 1,250.6-1,260.0 -> 1,286.3-1,307.9 tok/s，64K 1,188.4-1,191.0 -> 1,234.3-1,238.2；在 4K 与 8K 上块就是
  提示词本身，没有变化）。`STRATA_GFX1151_CHUNK=0` 保留 6,144，`--prefill auto:32768` 在 64K 上再快约 2%，
  代价是约 12.8 GiB 的提示词缓冲区。
- `--mmap-experts` 不需要。第一份 Windows 指南发现没有它时，锁页专家 arena 用光了显存
  预算，引擎 0.1.41 上 decode 跌到 28 tok/s；本页的引擎按共享池给缓存定尺寸，每个槽位都够得着。

**`STRATA_SH_STREAM`（共享专家单独走一条流）在 0.2.7 的 Windows `gfx1151` 上默认关闭，因为在那里它更慢。** 它在 Linux `gfx1151` 上
仍默认开启，那里测得它有帮助（[STRIX_HALO.md](STRIX_HALO.md)）。第一份 Windows 指南在引擎 0.1.41 上找到了 Windows
的结果（关掉它 decode +13%）。在这个默认值改变之前的 0.2.7 构建上重新测过（当时该开关
开着），用 Qwen IQ3_S，各三次启动、轮流跑（开、关、开、关、开、关），每次启动后跑同一套快速测试：

| 启动 | `STRATA_SH_STREAM` | 聊天 decode，9 个回答的中位数（tok/s） | 4K 提示词（tok/s） |
| --- | --- | ---: | ---: |
| 1 | 1（当时的默认） | 43.9 | 742.9 |
| 2 | 0 | 48.3 | 742.9 |
| 3 | 1 | 43.6 | 746.8 |
| 4 | 0 | 46.0 | 740.8 |
| 5 | 1 | 43.2 | 745.5 |
| 6 | 0 | 46.6 | 739.4 |

开关关掉时，decode 快 6.9%（46.6 对 43.6，三次启动的中位数），代码类问题快 14%
（67 对 59 tok/s）；三对都朝同一个方向。提示词速度没有变化。

回答保持不变：在同一台电脑与构建上，我用五条固定的贪婪提示词（一个短问题、一个代码请求、一个解释、一个
4,091 token 的提示词与一个 16,383 token 的提示词；共 895 个生成的 token id）让引擎跑了四遍，开关分别为
开、关、开、关。四条提示词的 token id 在全部四遍里都相同。

0.2.7 的做法：在 Windows `gfx1151` 上，引擎不再自己打开这个开关。要重新打开，用 `strata launch ...
--set STRATA_SH_STREAM=1`（或在你手动启动的引擎环境里放 `STRATA_SH_STREAM=1`）；你设置的值总会保留。
`STRATA_DEFAULTS=026` 找回 0.2.6 做过的所有事情，包括打开这个开关。这只是一个模型、一台电脑与短回答；Linux `gfx1151` 没有针对它测过。

## 5. 陷阱

1. **给内存留余地。**Qwen IQ3_S 占了 63.6 GB 中的 49 GB。开着很多标签页的浏览器，或第二个模型，
   就足以把电脑推进换页。
2. **不要同时跑两个引擎。**这台电脑一次一个模型；`strata launch --status` 显示什么在服务，
   `strata launch --stop` 结束它。
3. **显卡驱动。**被测驱动是 Adrenalin 26.10.1（32.0.32015.7029）。
4. **如果 Windows 重置了驱动**（屏幕闪烁、引擎在回答中途死掉），见
   [TROUBLESHOOTING.md](TROUBLESHOOTING.md#amd-卡)里的驱动重置条目。
5. **第一份指南里的其他调优**（更长的 `--prefill`、`STRATA_PF_*` 开关、`--lookup-chain`）：那些结果针对
   0.1.41 到 0.1.47 的引擎与手工配置。这里没有重复它们，所以它们不属于本页。

## 6. 复现它

```
strata launch --family qwen --model iq3_s            # 然后，从源码检出：
python terminal/tools/strata_bench.py --url http://127.0.0.1:8080 --runs 3 --long
```

`--long` 会加上 32K 提示词。