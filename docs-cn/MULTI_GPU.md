# 在多块 GPU 上运行 Strata（层拆分）

> 译自 [docs/MULTI_GPU.md](../docs/MULTI_GPU.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

这一页给一台电脑里有两张或更多同品牌显卡的人。层拆分把一个模型放到
多张卡上。这里讲的是 NVIDIA；AMD 的限制与测量在 [AMD_HIP.md](AMD_HIP.md)。

> **本页内容：** [使用方法](#使用方法) · [Main、Helper、Off](#mainhelperoff) · [拆分如何工作](#拆分如何工作) ·
> [调优选项](#调优选项) · [流水线窗口](#流水线窗口) · [两张卡上两个模型](#两张卡上两个模型) ·
> [限制](#限制) · [History](#history--older-measurements)

## 使用方法

**桌面应用：**为每张卡选择 Main、Helper 或 Off。**Terminal：**运行 `strata launch` 并使用 Cards 步骤，或者指名
卡：

```sh
strata launch --gpu 0,1
strata launch --gpu-roles 1=main,0=helper     # cards you do not name are Off
```

选一个装得进合并内存的模型。拆分能增加容量而不增加速度。

**仅限源码检出：**`START-HERE.bat` 与 `./setup.sh` 有它们自己的选卡器。它们的 flag 不是 `strata launch` 的 flag：

| 源码设置 flag | 含义 |
| --- | --- |
| `--gpus 0,2` | 这些卡一起用，编号按 `nvidia-smi` 的编号。Strata 把更快的卡放最后。会被记住。 |
| `--gpus all` | 每一张能共享模型的卡。 |
| `--gpu 0` | 一张卡（启动时：仅限那一次启动）。 |
| `--layer-split auto` | 默认。或是后面每张卡的第一层，例如 `18` 或 `16,32`。 |
| `--gpu-roles 1=main,0=helper` | 角色，会被保存。 |

或者编辑已有的运行配置（`strata-*.json`）然后重启。把这些字段合并进配置；这不是一份完整配置：

```json
{
  "gpu": [0, 2],
  "layer_split": "auto"
}
```

Docker：`GPU_ROLES=1=main,0=helper` 会作为 `--gpu-roles` 传入（[DOCKER.md](DOCKER.md)）。

## Main、Helper、Off

每张卡有三种角色之一。

| 角色 | 作用 |
| --- | --- |
| **Main** | 跑拆分的最后一程：输出头、草稿层与对草稿的核对。一个提示词块要等它。恰好一张卡是 Main。 |
| **Helper** | 持有一部分层与一部分专家缓存，于是更多模型坐在显卡上、而不是从驱动器读。对速度的影响取决于卡与工作负载。 |
| **Off** | Strata 不碰这张卡（游戏、屏幕、太小的卡）。 |

Main 卡是引擎顺序里的最后一张卡。第一张卡跑前面的层，并且默认跑图片读取器。

**推荐角色**（应用、`strata launch` 与设置里是同一条规则；`terminal/strata_control/gpu_roles.py`）：

- 更快的卡是 Main。速度是流处理器数 x 最大时钟。5% 以内的卡算同一张，内存多的赢，然后看编号小的。两张相同的卡里编号最大的是 Main。内存明显更多的卡，胜过一张按指标更快、但实际速度至少达到它一半的卡。
- 其余每张卡起步为 Helper，除非：有大卡在场时 8 GB 或更小的卡（Off；只有 8 GB 的卡时第二张是 Helper）、自带内存的卡旁边的内置显卡（Off）、以及引擎跑不了的卡（Off）。
- 角色是一次点击（应用）、一个按键（`strata launch`：M、H、O；R 恢复推荐）或一行命令（上文）。

只有少数几件事会告警，各一行短话：内置显卡当 Main、引擎跑不了的卡、所选设置的内存太少。全部 Off 也允许。CUDA、HIP 与 SYCL 引擎没有卡就不能启动，
并会说明；Mac 引擎说 "Performance is degraded on CPU only." 然后继续。

**在运行配置里**（应用写的东西）。把这些字段合并进已有配置：

```json
{
  "gpu_roles": {"1": "main", "0": "helper", "2": "off"},
  "gpu": [0, 1],
  "gpu_order": "as_given"
}
```

`gpu` 是给较旧引擎与 Monitor 的同一选择：Helpers（最慢的在前），然后 Main 卡，Off 卡除外。
服务器读 `gpu_roles`。如果 `gpu` 被手工改过、不再匹配，`gpu` 赢，日志会说明。只含
`"gpu": [1, 0]` 的文件显示为 Main = 最后一张卡、Helper = 第一张、其余 Off。推荐不会被保存，所以你
后来加的卡会重新得到推荐；选好角色之后加的卡起步为 Off。

**哪些卡算数**（内存算术在 `terminal/strata_control/gpu_fit.py`）：真卡旁边的集成芯片不算；
至少 4 GB 显存才会列出来；有大卡在场时 8 GB 或更小的卡起步为 Off。拆分里每多一张卡，
估计要为它自己的缓冲区付出 2 GB。

**不支持**（设置会说明并点名可用的卡）：

- 比 RTX 20 系列更旧的卡（计算能力低于 7.5）。Pascal 与 Volta 卡在你用 `--gpus` 指名它们
  （或 `--gpu`、`--cuda 12`）然后运行实验性 CUDA 12 引擎时可以接受（[OLDER_GPUS.md](OLDER_GPUS.md)）。
- 与其他卡一起用时显存小于 8 GB 的卡，因为每张卡都持有一份稠密权重拷贝与它自己的
  提示词缓冲区。如果你用 `--gpus` 指名它，设置会陈述风险并询问（`--yes` 继续）。
- 拆分里的 Intel GPU，以及 NVIDIA 与 AMD 卡的混搭。一个引擎只驱动一个品牌的卡。应用、`strata launch` 与设置
  只提供引擎能驱动的卡，并在另一品牌有更大的卡时说明。AMD 卡彼此之间共享模型：
  `./setup.sh --backend hip --gpus 1,0`（[AMD_HIP.md](AMD_HIP.md)）。
  一张卡读提示词、另一张卡生成回答、会话在内存里交接，是另一个选择性开启的功能：[SPLIT_SERVE.md](SPLIT_SERVE.md)。

## 拆分如何工作

**自动 2 GPU 张量并行（`TP=2`，v0.2.48+）：**在两张匹配的 NVIDIA GPU 系统上（Windows 与 Linux），
**Qwen4-35B-A3B**（`q4_lite`）与 **Mistral 5 NemoChonk-Nano-95B**（`nemochonk`）自动启用 2 GPU 张量并行
（`E13` `TP=2`），让两张卡同时保持接近 100% 的负载（单 GPU 或不对称的机器则干净地回退）。
其他模型家族与不对称的多 GPU 配置使用下文描述的流水线层拆分。

各层被切成连续的区段，每卡一段。第一张卡跑第 0 到 K-1 层，下一张跑 K 及以后，
最后一张卡还跑输出头与草稿（MTP）层。每张卡只为它自己的层保留专家缓存，所以两张
卡装的专家约是一张卡的两倍。

这是流水线并行，不是张量并行。一个 token 每个验证窗口从一张卡传递到下一张一次（经锁页内存
几百 KB）。不需要 NVLink 或对等访问，x4 或 x1 插槽上的卡也能工作，每张卡的 PCIe
份额在它自己的链路上探测。你给的 `--pcie-frac` 应用于每张卡并跳过这些探测。

**每张卡持有什么**

- 每张卡：一份稠密权重拷贝、它自己的会话状态（全上下文的 KV 缓存）、它的验证窗口、它的
  提示词路径缓冲区，以及从专家 profile 填充的、它那些层的专家缓存。
- 最后一张卡：还有输出头与草稿层（约 0.8 GB）。
- 主机内存：一份专家 arena，所有卡共享。CPU 池计算任何卡都没持有的内容。

提示词按块读取，轮流流过各张卡：后面的卡读块 c 时，第一张卡读块 c+1。
对话检查点保存并恢复每张卡的状态。

**`"layer_split"`** 是 `"auto"`（按每张卡的空闲显存放置）或后面每张卡的第一层：第一张之后
每卡一个递增的数，不是每卡的数量。四张卡配 48 层模型时，`"24,36,42"` 把第 0-23 层放第一张
卡、24-35 放第二张、36-41 放第三张、42-47 放最后一张。服务器在启动前检查这个值并说明
哪里不对。

**`auto`** 为两张、三张或四张卡尝试每一种放置（超过四张时按空闲显存比例），保留缓存
装下专家 profile 最多的那个，最热的对权重最大。平局给让最满的卡留出最多空间的放置。启动日志打印选择：

```
strata generate: layer split auto: K=19 - the caches hold 11767 of 12288 profiled pairs (fullest device 100%)
strata serve: layer split: layers 0-18 (CUDA0), 19-47 (CUDA1), one hand-off per window
```

**`auto` 下的卡顺序：**更快的卡放最后，因为最后一程跑输出头、草稿层与验证，
提示词块要等它。5% 以内的卡保留你的顺序，手工拆分也是。`"gpu_order": "as_given"` 在
`auto` 下也保留你的顺序。`layer split: card order ...` 这行日志在顺序改变时说明。

**`auto` 下的不等卡。**搜索要求每卡至少 3 层，并且在两张卡时，先找一种每张卡按自己的
专家空间至少拥有其份额层的放置。日志行会说明是哪条规则选了这个拆分。从 4K 到 16K token
保持平坦的 prefill 是有卡闲置的迹象。在不等的卡对上，把 `"layer_split"` 扫一遍，因为
只看 4K 的基准测试看不出来。在 x16 加 x4 的机器上，链路未命中的缩放可能把 `auto` 推离平衡放置；
`STRATA_SPLIT_UNIFORM=1`（配合 `"gpu_order": "as_given"`）给每条链路计相同的价格。

## 调优选项

这些是引擎 flag 与环境变量。flag 放进配置的 `"args"`，变量放进它的 `"env"` 对象，然后
重启。除非表中另有说明，默认都是关的。

| 设置 | 作用 | 备注 |
| --- | --- | --- |
| `"split_skip_if_fits": true`（flag `--split-skip-if-fits`） | 当第一张卡装得下每一名被画像的专家加上上下文的 KV、草稿层与预留时，只在它上面跑。否则拆分保留。 | 选择性开启。需要 `--layer-split auto`。 |
| `STRATA_SPLIT_OWN=1` 或 `auto` | 给每张卡自己的提示词缓冲区。`auto` 只在缓冲区不超过每卡显存 12% 时才这么做。 | 输出与默认的（稳定且连贯的）不同。 |
| `STRATA_PREFILL_HELP=1` | 闲置的卡为单块提示词计算一部分流式专家。`STRATA_PREFILL_HELP_FRAC=f` 固定这个份额。 | 只在慢链路上对约 3.3K token 以内的提示词有帮助；不逐位相同；只在 MMQ 提示词路径上的原生包。 |
| `STRATA_SPLIT_MTP_BATCH=1` | 最后一张卡像单卡一样分批填充草稿层的提示词 K/V。 | 需要 `--native` 包与分页或环形草稿 K/V；拒绝时会说明一次原因。 |
| `--vram-reserve-later-mib N` | 给后面卡的独立显存预留（默认：`--vram-reserve-mib`）。显示接在最后一张卡上时用。 | `--vram-reserve-mib 300 --vram-reserve-later-mib 1800` 把那些显存给第一张卡。 |
| `--prefill-pipe R`（或 `STRATA_PREFILL_PIPE=R`） | 按 b/a = R 个 token 选择流水线时间最少的块数来读每个提示词。`1` 拉平今天的块数。 | 选择性开启。`./setup.sh --calibrate` 按电脑测出它并写入配置。 |
| `STRATA_SPLIT_RING=N` | 把提示词路径的流式环设为 N 个槽（`0`：锁页份额规则）。当至少 75% 的（层，专家）对坐在某张卡的缓存里时，拆分用 96。 | 启动行 `lend sizing: ...` 显示结果。 |
| `STRATA_SPLIT_CHUNK16K=1` | 在 AMD gfx12 拆分上保留 16384 token 的 auto 块（默认 8192）；在 NVIDIA 上保留抬高到的 32768 上限。 | 2x RTX 5090（PCIe 4.0 x2 + x8）、UD-Q4_K_XL、73% 的专家在卡上：16K 提示词 11.2 -> 8.7 s，32K 20.0 -> 12.0 s，decode 与 4K 不变。装下全部专家的拆分保留 8192 默认。 |
| `STRATA_SPLIT_LINK_MIN=r` | 慢链路开始缩放 auto 拆分未命中成本的差距（最快卡的链路 / 这张卡的；默认 4）。 | x8 挨着 x2 插槽是 3.9 的差距，未缩放：auto 把 24 层放到了 x2 卡上。用 `=3` 时 x2 卡拿到更少的层。 |
| `STRATA_SPLIT_OVERLAP=1` | 不同卡上各程之间的重叠交接。 | 对 AMD 有帮助；NVIDIA 上无收益。见[下文](#重叠交接)。 |
| `--split-device D1[,D2..]` | 后面各程的设备（默认：接下来的可见设备）。`--layer-split K --split-device 0` 让两程跑在一张卡上；这是逐位精确的交接检查，不是速度模式。 | |

**常驻内存模式在拆分上也能用。**`--resident-experts`（低内存模式）把任何
卡的缓存持有的专家从内存拷贝里排除。自适应换页把被逐出的专家从拥有其层的卡
拷回内存。内存预算
（`--resident-budget-gib`）在拆分上同样有效（[UNSLOTH_Q4.md](UNSLOTH_Q4.md)）。用 `--pcie-frac 0 --adapt-every 0` 时，
拆分在两种模式下的贪婪输出相同。

**WDDM 下（Windows 与 WSL2）**多 GPU 运行时只有 8 GiB 的专家 arena 被锁页；其余经
锁页暂存环流式传输。Linux 锁住整个 arena。`STRATA_ARENA_PIN_GIB=N` 在任何 OS 上最多锁 N GiB，`0` 锁整个 arena。

### 关掉某个默认值

| 设置 | 作用 | 备注 |
| --- | --- | --- |
| `STRATA_STAGE_TRIM=0`（或 `--no-trim-stage-weights`） | 层拆分的每张卡像以前一样保留所有层的稠密权重。默认情况下，每张卡（无论显式拆分还是 `auto`）只加载它自己层的稠密权重，省下的显存进它的专家缓存。 | 输出可能与默认的略有不同，默认的缓存更多专家。 |

### 重叠交接

默认每个验证窗口各程一个接一个地跑。`STRATA_SPLIT_OVERLAP=1`（仅不同卡上的各程）给
交接一个就绪标志，于是前一程还在跑时，后一程的图就在它的 GPU 上启动并等这个标志。
它把每窗口一次流同步与一次图启动从关键路径上拿掉。批量窗口保持串行顺序，
在 `--pipeline-windows` 旁边它是关的。等待由 `STRATA_SPLIT_WAIT_MS` 限界（默认 30000，`0` = 不限）；超时
时窗口以点名该设置的错误失败，服务器重启引擎。

## 流水线窗口

`--pipeline-windows 2` 让第一张卡在最后一张卡还在验证当前窗口时就启动下一个验证窗口。下一个
窗口是一个猜测：猜当前窗口被整体接受、且它的奖励 token 正是草稿层预测的那个。如果猜
对了，下一个窗口的一半已经做完。如果没对，第一张卡恢复它的状态、从真实的
token 重建窗口。token 与串行循环的相同，至多差在 CPU 舍入上。

- **默认：**AMD RDNA4（gfx1200 / gfx1201）配 `--serve`、草稿层、以及起草器能坐在第一张卡上时
  两个或更多程的拆分、否则三个或更多程时开启。日志说 "is on by default for a layer split of N stages"。
  `--pipeline-windows 0` 或 `STRATA_PIPELINE_AUTO=0` 关掉它。NVIDIA 构建保持选择性开启（`--pipeline-windows 2`）。
  Intel Arc 引擎在恰好两张 Arc B 系列（Battlemage）卡、配 `--serve` 与草稿层（`--spec 2`
  及以上）时开启它：2x Arc Pro B65 上 decode 快 17% 到 23%，设置为那些卡写入 `--spec 2`（[INTEL_ARC.md](INTEL_ARC.md)）。
  它只跑恰好两张卡，所以一张卡、Arc A 系列卡与三张以上的卡保持串行。
- **草稿层放置：**流水线开启时，草稿层加载在第一张卡上，它的窗口在
  链启动时已经完成。`STRATA_MTP_STAGE0=0` 保留旧位置。
- **关闭，并用一行日志说明原因：**`--batch` 槽位、`--peer-device`、helper 缓存（`--expert-cache-device1..3`，
  `--remote-expert-opt` 在其上构建）、拆到单个 GPU、没有草稿层，以及三个或更多程时的 `--pipeline-windows 1` 与
  `--adapt-async 1`。带重复惩罚或耦合草稿采样的请求串行解码。
- **成本：**每张卡上多一个验证窗口、每卡少 160 MiB 专家缓存，外加第一张卡
  循环状态的两份拷贝（它每跑一个 GDN 层约 3 MiB）。
- **配置：**`"args": [ ..., "--pipeline-windows", "2" ]` 配 `"layer_split": "20"`。

`--remote-expert-opt` 只在有 helper 缓存时才起作用；在普通层拆分上是惰性的。
`STRATA_PIPELINE_*` 调优与测试变量只在 `STRATA_PIPELINE_DEBUG=1` 时才被读取。

## 两张卡上两个模型

用两张卡的另一种方式是一卡一个模型、各自回答。在应用里，于 Models 页面打开 **Run multiple
models**。卡列表随后会说明已加载的模型用哪张卡（"In use by ..."）、把那张卡在下个模型
里起步为 Off，并解释在已被占用的卡上启动失败的原因。两个模型同时在两种品牌上不受支持。

**Measured on：**一台带四张 Radeon AI PRO R9700 中两张的电脑，Linux，AMD 构建，一张卡上 Q2_0、
另一张上 IQ3_XXS。
两个都加载了（文件已缓存时 33 s 与 59 s，首次 114 s），各自以约 60 token/s 回答聊天。卸载
一个后另一个继续回答。同样的应用代码驱动 NVIDIA 卡，但没有在两张 NVIDIA 卡上跑过两个模型。

## 小卡：显存不够时拆分放弃什么

两张 8 GB 的卡过去会在启动时停住（"expert cache: no room"、"the GPU has too little free VRAM for the prompt path"）：每张卡除了会话、
它那份输出头与草稿层、可用的专家缓存与提示词路径缓冲区之外，还要加载一份
稠密权重拷贝（IQ3_S 为 3.5 GiB）。现在拆分
按卡走与单卡相同的步骤，从最轻的开始，每步用一行说明（`short of GPU memory: ...`）。你要的上下文与
请求数永远不会被改；代价是速度。有富余的卡一步都不走。装得下它那些层全部专家的卡（两张 96 GB）给出与以前相同的
贪婪回答（5 对哈希中 5 对）；只装得下一部分的卡缓存小 256 MiB（见最后一段），这可能改变末位比特。

1. **裁剪（Trim）**：装不下完整稠密权重拷贝的卡只加载它自己层的权重（`--trim-stage-weights`，本身就逐位精确）。在 `auto` 下
   随后按每张卡富余的量选拆分，于是每张卡每层拿到相同的缓存字节数。`STRATA_STAGE_TRIM=0` 保留拷贝。
2. **KV 窗口**：当没有任何放置能启动提示词路径时，搜索用 20480、8192、然后 4096 个 KV 窗口单元重跑（其余从内存流式读取）。
3. **起草器**：当持有草稿层的卡既放不下它、也放不下可用的缓存时，把它（或 DFlash2）从那张卡上丢掉。`STRATA_MTP_KEEP=1` 保留它。
4. **提示词缓冲区**：缓存借不出 256-token 块的程把贷款后面的槽位从 128 降到 16；CUDA0 用它自己的小缓冲区读提示词。
5. **输出头**：仅在缓存否则会没有空间时，把持有它的卡上的输出头挪到锁页主机内存（logits 慢约 3 倍）。
6. **更少的卡**：在 `auto` 下，空闲低于 3 GiB 的卡被排除出拆分；即使整个步骤走下来仍付不起留下的每张卡
   的所有层时，空间最少的卡也被排除；一张都不剩时，启动回到单卡的，其余专家在内存里。

后面的程还会为它的缓存之后分配的内容保留 256 MiB（cuBLAS、MMQ 池，如单卡自 0.2.7 以来所做）：两张 16 GB 的卡过去能启动、
然后在第一个长提示词里耗尽内存。`STRATA_SPILL_OFF=1` 关掉每一步；`STRATA_DEFAULTS=026` 保留 0.2.6 的预留。

如果一次启动仍因某张卡耗尽内存而结束，`strata launch` 与服务器会不带起草器重试一次（绝不会用 MTP 顶替 DFlash2，那要更多
内存），显示的最后一行是引擎自己给的原因。

## 限制

- 层拆分的卡数没有固定上限：运行时报告的每张卡都可以是一个 stage。`auto` 只为两张、三张或四张卡
  搜索每种放置；更多时按每张卡的速度成比例放置层。stage 遥测最多报告 16 个 stage。
- 每张卡都需要计算能力 7.5（RTX 20 或更新），除非你为旧卡选择性开启 CUDA 12 引擎。
- 跨卡工作：图片（`--vision`）、控制向量、KV 流式读取（`--kv-resident`）与提示词中途检查点
  （`--prompt-cache-every`）。每张卡保留它自己那份。
- 较旧的 helper-GPU 缓存（`--expert-cache-device1..3`，[SECOND_GPU.md](SECOND_GPU.md)）接管
  没有任何程运行的可见 GPU。
  弱的 helper 可能让解码更慢，因为它每层的往返比 CPU 池算那些专家要花更多。
- `--mmap-experts` 需要规范包（`experts.bin`）；原生（IQ）包会在启动时说明。
- 提示词路径在每张卡上有自己的缓冲区（默认 2048-token 块时各 1.5 GB；`--prefill 1024` 减半）。
  第一张卡上显式的 `--expert-cache` 会被压上限，给它们留出空间。
- 当模型的被路由专家装不进快卡时，更多的卡才划得来。多一张慢卡每
  窗口要付它自己的往返，可能让好的卡对变慢。
  用 `--layer-split auto` 时，如果成本模型预测去掉前面的卡能让解码窗口
  至少短 20%，引擎打印一行 `FEWER CARDS`。放置不会变。`STRATA_SPLIT_FEWER_PCT` 以
  百分比设置这个门槛，0 禁用该行。该行点名要试的确切设置：一张卡用不带 `--layer-split` 的
  `--gpu N`，多张卡用 `CUDA_VISIBLE_DEVICES` 隐藏其余卡并保留 `--layer-split auto`，Terminal 里则是卡角色
  （`strata launch --gpu-roles`，把某张卡设为 Off）。没有任何东西会为你移除。模型只预测 decode，所以移除卡之前先测
  提示词读取。
- **拆分在 CPU 池是瓶颈时收益最大。**在双路 Xeon E5-2696 v4（仅 AVX2、
  88 逻辑 CPU）上的两张相同 RTX 2080 Ti 22 GB 上，普通拆分把 decode 从 35.2 移到 51.0 tok/s（+45%）、
  11.6K-token 提示词从 672 移到 908 tok/s（+35%），180 W、引擎 0.1.49、六条 300-token 编程提示词。`STRATA_DECODE_TIMING=1` 展示了原因：窗口从 70.06 降到 37.96 ms，几乎全部
  是因为 CPU 池每窗口从 9.52 降到 0.79 ms。下面的 5080 + 3090 测量（带第二张卡的 decode 与
  5080 单独相当）是在快 CPU（Ryzen 9 9950X3D）上取的。当窗口等的正是 CPU 池时，把一半的层挪到
  第二张相同的卡上就去掉了那份工作。这只是一对卡与一颗 CPU，所以没有门槛，而且引擎日志里的
  窗口分解与旁边的 decode 数字不是同一个统计量。设置自行在两张卡间拆分；在慢工作站 CPU 上有两张相同的
  旧卡时，对比一张卡与拆分，并在 [#3930](https://github.com/Niko1221/Strata/pull/3930) 里告诉我们。
- 要同时跑多个会话，`--batch N --batch-groups G --trim-stage-weights` 让它们在卡间流水线化
  （[BATCHING.md](../docs/BATCHING.md)）。

## History / older measurements

上面设置背后的有日期的数字。每行是一台机器；没有一行是对你的机器的声明。

<a id="measured"></a>

**层拆分，Coder 模型。**Measured on：RTX 5080 + RTX 3090，Ryzen 9 9950X3D，Coder，32K 上下文，引擎 0.1.20 时代
（`docs/bench-results/2026-09-29-layer-split/`）。

| 设置 | 提示词 16K / 28K tok/s | 故事 / 代码 tok/s |
| --- | --- | --- |
| 5080 单独 | 1,726-2,017 / 1,970 | 83-87 / 88-105 |
| 5080 + 3090，最佳拆分（K=26） | 2,039 / 2,357 | 84 / 110 |
| 5080 + 3090，auto（K=22） | 2,037 / 2,073 | 80 / 109 |

第三张卡（RTX 2080 Ti）让那对卡更慢：decode 68 / 90 tok/s。

**选项测量**

| 设置 | Measured on | 结果 |
| --- | --- | --- |
| 不等对，`auto` 规则 | 人为做成不等的 2x RTX A4000，IQ3_XXS，14.5K 提示词，5 对交替 | 提示词 945 -> 1,441 tok/s (+52%)，decode 50.2 -> 65.9 (+31%) |
| 不等对，手工扫 `"layer_split"` | 4060 Ti 16 GB + 3060 12 GB，IQ3_S | K=12/18/24/28/32：582 / 693 / 762 / 802 / 803 提示词 tok/s；旧规则选了 K=3：452 |
| x16 + x4 链路缩放 | 2x RTX 3090，x16 + x4 | K=31：114-119 tok/s decode，K=27：130-136 |
| `split_skip_if_fits` | R9700 32 GB + RX 9070 XT，Coder | 4K 提示词 1,244 -> 1,776 tok/s，decode ~51 -> ~60；16K 提示词慢约 5% |
| `STRATA_SPLIT_OWN=1` | R9700 + RX 9070 XT | 2K 提示词 1,450、16K 2,227 tok/s（默认 1,265 与 1,950） |
| `STRATA_PREFILL_HELP=1` | 2x RTX 3090，UD-Q4_K_XL，无 P2P | 提示词 tok/s 不带 / 带：1.1K 496 / 723，2K 878 / 1,128，3K 1,260 / 1,440；4K 与 8K 不变 |
| `STRATA_PREFILL_HELP=1` | 2x R9700（各 16 GB），Q2_0，PCIe 4.0 x16 | 700 token 638 -> 672；1.5K 839 -> 809；3K 1,105 -> 929；从 1.5K 起更慢，所以保持关闭 |
| `STRATA_SPLIT_MTP_BATCH=1` | 2x RTX 3080 20 GB，Xeon E5-2696 v4，UD-Q4_K_XL，`--layer-split 23` | 提示词读取 25K 处 +6.7%、51K 处 +4.3%、104K 处 +3.3%；decode 未显示为不变（约低 3%，在重启噪声之内） |
| `STRATA_STAGE_TRIM=1` | 2x MI50 16 GB，Coder | 显存中专家 8,819 -> 10,626；decode 39.2 -> 41.7 tok/s |
| 拆分上的提示词块，AMD gfx12 | 2x / 3x / 4x R9700 | 16K 提示词 +36% / +45% / +53%；32K +18% / +21% / +29%；64K +4% / +12% / +17% |
| `STRATA_SPLIT_OVERLAP=1` | 2x RX 7900 XTX，Swift 1.5 IQ3_XXS，128K，8 次中位 | 代码 decode 53 -> 70.1 tok/s（单卡约 70）；散文 45 -> 55.9（单卡约 68） |
| `STRATA_SPLIT_OVERLAP=1` | 2x RTX A4000，IQ3_XXS | 故事 +0.3%、代码 +2.1%、事实 -0.3%，在噪声之内 |
| 两张 Tesla P40，层拆分 | 社区报告，IQ2_XS (#1028)，实验性 | 单卡 decode 19.6 tok/s，两卡 34.8 |

**拆分上的常驻内存模式。**Measured on：RTX 4060 Ti（层 0-19）+ RTX 5080（20-47），i9-14900KF，32 GB 内存，Windows 11，
Swift 1.5 IQ3_XXS，160K 上下文，一次四条贪婪提示词，decode tok/s。

| 设置 | 前四条提示词 | 再三轮之后 |
| --- | ---: | ---: |
| 5080 单独，`--resident-experts` | 25 | 29 |
| 拆分，`--mmap-experts` | 32 | 64 |
| 拆分，`--resident-experts`（22 GiB 锁在内存） | 71 | 69 |

**流水线的提示词块（`--prefill-pipe`）。**提示词 tok/s，全新提示词，每行两轮交替。

| 提示词 token | `--prefill auto` | `--prefill 2048` | `--prefill-pipe 1024`（块） |
| ---: | ---: | ---: | ---: |
| 2,013 | 180.9 | 181.4 | 228.0 (1024) |
| 3,865 | 207.6 | 276.5 | 312.4 (1024) |
| 10,041 | 261.1 | 433.0 | 432.6 (2048) |
| 28,998 | 475.7 | 554.1 | 559.7 (3328) |

Measured on：四颗 GP100 芯片（PH402 SKU 200），`--layer-split 12,24,36`，Flash-Next IQ3_XXS，64K 上下文。在 2x RTX 3090 Ti
（Swift 1.5 IQ3_XXS，1M 上下文）上校准让它保持关闭，固定 1024 块在那里慢读 19-24%、在
2x RTX 4090 上慢 22-36%（社区报告）。

在 2x RX 6900 XT（HIP，gfx1030，`--layer-split auto` = 两程，Flash-Next IQ3_S，256K 上下文，8192-token auto 块，
引擎 0.2.7 为 gfx1030 构建、带 RDNA2 提示词注意力 (#3381) 与 CPU 份额批 (#3382) 补丁）上有用的值是
`--prefill-pipe 3072`：约 1,800 到 3,400 的任何 b/a 都规划出相同的块。提示词 tok/s，全新提示词，每格两轮
交替，按请求传入的值（`strata_tune.prefill_pipe`）、在同一个运行中的引擎上；合成
文本，方括号里是也读过真实文本（英文、中文与代码的混合）处：

| 提示词 token | `--prefill auto` | `--prefill-pipe 3072`（块） | `--prefill-pipe 1536`（块） |
| ---: | ---: | ---: | ---: |
| 4,096 | 1,044-1,064 (1,018-1,043) | 1,059 (1,017-1,018)，不重切块 | 804 (2048)，-23% |
| 8,192 | 1,150-1,160 (1,145-1,148) | 1,341-1,353 (1,325-1,328) (4096)，+16% | 1,340-1,345 (4096)，+16% |
| 12,288 | 1,337-1,345 (1,340-1,344) | 1,454-1,459 (1,453) (6144)，+8% | 1,498-1,504 (4096)，+12% |
| 16,384 | 1,511-1,520 | 1,518，不重切块 | 1,589-1,592 (5632)，+5% |
| 32,768 | 1,786-1,798 | 1,791，不重切块 | 1,794，不重切块 |

768 把 4K 像 1536 一样重切块（-23%）、把 8K 切成 2816-token 块（-2%）；6144 与 `1` 从不重切块。无 b/a
会把 4K 提示词整块留下、把 16K 的切开（这条规则要 b/a 低于 1,672 才切 16K、至少 1,806 才放过 4K），
所以 3072 保持短提示词原样并拿到 8K 与 12K 的收益。今天的 8192-token 块把至多 8K 的提示词
当作一次串行遍历读两张卡；两个 4096-token 块让第二张卡在第一张还在
第二块上时就开始。

**流水线窗口。**Decode tok/s。

| Measured on | 结果 |
| --- | --- |
| 2 卡，R9700，代码，串行循环 -> 草稿层在第一张卡上 | 103 -> 125 (+21%)；3 卡 +19%，4 卡 +22% |
| RTX 4060 Ti + RTX 5080，i9-14900KF，32 GB，Swift 1.5 IQ3_XXS，160K，贪婪 500 token | 平均 72.4 -> 84.0 (+16%)：Python 90.4 -> 103.1，英文散文 63.0 -> 71.1，重拷贝编辑 90.5 -> 117.9 |
| 4x RX 7900 XT，Flash-Next GSQ-RCO IQ3_S，262K，`--layer-split 12,24,36` | 4K 59.4 -> 67.6；32K 51.8 -> 65.6 |

**一台机器上的多个设置。**Measured on：2x RTX 3090（250 W，x16 + x4，无 NVLink），Ryzen 7 9800X3D，32 GB 内存，Flash-Next
GSQ-RCO IQ3_S，`--resident-experts`，int8 KV，`--spec 4 --mtp`；decode 是 1,500-token 编程回复的均值，prefill 一条
冷的 19.9K 提示词；每臂一次运行（社区报告 #1447，此处未重复）。

| 臂 | Decode tok/s | Prefill tok/s |
| --- | ---: | ---: |
| 设置默认 | 137.0 | 1,798 |
| `--adapt-async 1` | 144.5 | 1,799 |
| `--pipeline-windows 2` | 136.7 | 2,097 |
| `STRATA_PF_FUSED=1` | 137.2 | 1,913 |
| pipeline-windows 2 + async + lag 2 + rotate + pf_fused | 142.0 | 2,302 |