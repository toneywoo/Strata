# POST /v1/vram：它做什么、回答什么（选装；NVIDIA，层拆分下按卡或单设备；#533、#1034）

> 译自 [docs/VRAM_ELASTIC.md](../docs/VRAM_ELASTIC.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 新译）｜2027-01-02 译｜[索引与约定](INDEX.md)

本页依据 `terminal/serve/server.py` 与引擎的 `VRAM` 命令（`engine/src/program/generate.cpp`、
`engine/src/core/expert_cache.cpp`），以及 `terminal/serve/test_vram.py` 单元测试钉住的用例写成。标有 **(code)** 的行是从代码里读出来的、没有自己的测试；把它当作意图陈述，而不是测量给出的承诺。
测量在 [DETAILS.md](../docs/DETAILS.md)（RTX 5070，Q2_0）。

## 它是什么

专家缓存通常是一整块 `cudaMalloc`。配置里有 `"vram_elastic": true`（引擎 flag
`--vram-elastic`，段大小 `"vram_segment_mib"`，默认 512、至少 64）时，它改为按段分配。
`POST /v1/vram` 随后通过解除映射末尾的段，为别的程序留出若干 MiB 显存；需要更多空闲时再把它们映射回来。没有任何东西会自行缩放。只有专家缓存移动：稠密权重、K/V、
MTP 头、CUDA 上下文与提示词缓冲都留在原处，所以 Strata 从不"全部"归还。

以下情况引擎在启动时关掉该功能，并在日志里写一行（`--vram-elastic is off: ...`）：它不是 `--serve` 引擎、有其他 GPU 上的辅助缓存（`--peer-device`、专家 profile 层级）、段小于 64 MiB，以及在 HIP 上（仅 NVIDIA）。如果驱动不提供虚拟内存管理，缓存就是一整块，引擎照样启动
（`--vram-elastic is off: the driver or this GPU offers no virtual memory management`）**(code；未在此类驱动上跑过)**。
没有这个 flag 时什么都不变：回答与没有它时相同。在 `--layer-split` 下每张卡保留自己的分段缓存，所以默认一次调用同时在每张卡上保持预留；传入 `"device"` 只释放那个 CUDA 设备、其余卡保留各自的完整专家缓存。

## 请求

```
POST /v1/vram
Content-Type: application/json          (anything else: 415)
{"reserve_mib": 8000}                    (a whole number of MiB, 0 or more; null = the reserve the engine started with)
{"reserve_mib": 4096, "device": 1}       (free only CUDA device 1; every other card keeps its full expert cache)
```

- 服务器的 API key 与其他 `/v1` 路由同样适用。携带外来 `Origin` 的请求会被拒绝
  （403），除非该 origin 在 `trusted_origins` 里。
- `reserve_mib` 是调用后你想留在卡上的空闲显存（它计数任何程序占着的，不只是
  Strata 的）。小于 0、字符串、布尔或分数：400。
- `null` 与 `0` 是长回来的请求：`null` 保持引擎启动时的 `--vram-reserve-mib`，`0` 故意不留空闲。层拆分下这些适用于每张卡；加 `"device"` 让一次调用只针对那个设备。
- `device` 是可选的 CUDA 索引（引擎的语法是 `VRAM <reserve_mib> [dev]`，reserve 在前）。它需要显式的
  `reserve_mib`（`device` 配 null reserve：400）；小于 0、字符串或布尔：400。缺席意味着每张卡。单 GPU 上它就是那张唯一的卡（因此可选）。

## 回什么

| 情形 | 状态 | 响应体 |
|---|---|---|
| 完成（或无事可做） | 200 | `{"status": "ok", "reserve_mib", "expert_slots", "expert_slots_full", "expert_cache_mib", "expert_cache_full_mib", "vram_free_mib", "prompt_chunk"}` 外加一个 `"per_device"` 映射（`"<cuda index>": {"mapped_mib", "free_mib"}`，调用后的每张卡），指名了一个设备时另有 `"device"` 与 `"vram_free_on_device_mib"` |
| 模型未加载 | 200 | `{"status": "not loaded", "reserve_mib": N, "note": "applied when the model loads"}` |
| `reserve_mib` 不合法 | 400 | `invalid_request_error` |
| 引擎拒绝该命令 | 400 | `invalid_request_error`，引擎的理由在 `message` 里。引擎保持运行。 |
| 不是来自 Strata 自己的页面，或内容类型不对 | 403 / 415 | |
| 有请求仍在运行或排队（最多等了 300 秒） | 409 | `model_busy` |
| 引擎已结束，或 120 秒内没有应答 | 503 | `server_error` |

**部分成功也是 200。**JSON 不会说预留没达成；拿 `vram_free_mib` 与你的
`reserve_mib` 比（以及 `expert_cache_mib` 与 `expert_cache_full_mib` 比）：

- **缩小。**引擎释放差额，但绝不低于它的下限：128 个槽加最小的提示词路径
  借用（一个 256 token 的分块）。在下限处调用仍应答 200、`vram_free_mib` 低于预留。日志
  行写的是 `(the cache keeps its smallest size: the prompt path's buffers)`。段按整段归还，且引擎保留足够覆盖必须留下的东西的段，所以空闲显存可能比预留少一个段（默认 512 MiB）**(code)**。
- **长回。**它映射段，直到超出预留的空闲显存被用掉，或缓存满了。如果驱动
  没有显存给下一个段，缓存保持较小、调用仍应答 200；理由只在
  服务器窗口里（`(the driver has no VRAM for another expert-cache segment)`）。
- 数字是调用之后测的（`cudaMemGetInfo`），所以稍后才分配内存的别的程序不在其中。

## 引擎说不的时候（400，引擎保持运行）

- `VRAM needs an engine started with --vram-elastic (one NVIDIA GPU, --serve)`。
- `VRAM: not with the resident low-RAM mode` 与 `VRAM: not with --peer-device`。
- `VRAM: not while batch slots are decoding`（带 `--parallel`/`--batch`；服务器还会先拿引擎的控制
  锁，所以正在准入的提示词会在缩放前结束）。
- `VRAM: a prompt's loan is still out`。
- 缩放前的设备错误：`VRAM: <cuda error>`。

## 缩放内部的失败 **(code)**

缓存改变之后可能发生两种失败。两种里引擎都应答 `ERR`（HTTP 400）并继续服务，
但它的缓存表再也不可信了：

- 驱动拒绝释放一个段（`the driver refused to release an expert-cache segment`）。槽数
  已经更新；专家的驻留表在这条路径上不修复；
- 回来途中给槽 refill 失败（`VRAM: refilling the cache failed: ...`）。段已映射，但一些专家
  没有回到它们里面。

对其中任何一种，安全的应对都是卸载并重新加载模型（`POST /v1/unload`，然后 `POST /v1/load`），这会启动一个全新引擎。较小的缓存不应给出错误回答（缺失的专家在 CPU 上计算，与任何缓存之外的专家一样），但我没有对这两条路径跑过故障注入测试。

## 把显存交出去再拿回来

1. `{"reserve_mib": 8000}`：缓存缩小直到 8000 MiB 空闲（或到它的下限）。交出去的段的专家在 CPU 上计算，所以回答继续出、只是更慢（RTX 5070，Q2_0：交出 4.3
   GiB 后解码 44 降到 33 tok/s；调用花了 78 ms）。
2. 别的程序运行并结束。
3. `{"reserve_mib": null}`（或更小的数）：缓存按空闲显存允许的范围长回来。长回把同样的专家放进同样的槽（DETAILS 测量里，回答与缩小前逐 token 一致）；
   自适应层级已经把某个专家带回来的地方，由该层路由最多的缺失专家占那个槽 **(code)**。
   拿 `expert_cache_mib` 与 `expert_cache_full_mib` 核对，确认它又完整了。

## 卸载、重启与崩溃

- 服务器**在内存里**记住最后一次 `reserve_mib`，引擎再次启动后（空闲卸载、`POST /load`，或崩溃后的重启）再发一次。引擎在那次启动时按*当时*的空闲给缓存定尺寸，预留只在它起来之后才应用。如果失败，服务器窗口显示
  `the VRAM reserve (N MiB) was not applied: ...`，引擎带着它拿到的缓存运行。
- 如果加载时别的程序占着显存，由 `min_free_vram_mib`（配置）决定：加载最多等 15 秒让它空出那么多，然后应答 503 `the GPU is in use by another program`，模型保持未加载。
- 服务器重启会忘掉预留：引擎带着完整缓存启动。
- 对未加载的模型调用它，GPU 上什么都不变；它只是为下一次加载设置预留。
- `GET /v1/status` 有一个 `vram` 对象，带着引擎报告的最后一些数字（第一次成功调用之前为空）与 `elastic`。

## 按需的图像编码器

单 GPU 的 NVIDIA 卡上，GPU 图像读取器**默认**按需（自 0.2.9 起）：它不随服务器或加载启动，第一张图像启动它（RTX A6000 上 1.2–1.4 秒、1,342 MiB 显存），`"elastic_idle_s"`（默认 120）秒没有图像就停掉它，所以图像之间它不占显存。它的空间来自预留（`--vram-reserve-mib`；setup 给 GPU 读取器的 700 变成 2048，人或应用选定的数字保留）。启动时找不到空间（预留被别的程序用了、卡忙、读取器起不来）就由 CPU 读取器读，它是同一个程序去掉 `--gpu`，图像 token 相同；下一次启动再试卡。
配置 `"vision"` 节里的 `"elastic": false` 让读取器像以前一样留在卡上；`"elastic": true` 在读取器能跑的任意卡上都请求它。Intel 与 Mac 的读取器保持原样（那里没测）。AMD 的工作方式相同（HIP 读取器，旁边是 CPU 读取器）但默认关：HIP 上没有会缩小的专家缓存，所以读取器的空间留在预留里、专家什么也拿不回（Radeon AI PRO R9700，Qwen
UD-Q4_K_XL：按需 7,959 槽、读取器在卡上 7,943 槽、CPU 读取器 8,411 槽），且启动后第一张图像多花 5 秒（HIP 读取器启动要 4.9 秒、1,480 MiB）。它在空闲时释放显存（运行时 30,585 到 32,098 MiB，120 秒后回到 30,618）。vision 节里的 `"elastic": true` 请求它。层拆分、批槽、
`--kv-grow` 或 `--peer-device` 下默认不开。

同时设 `"vram_elastic": true`（选装）时，由专家缓存而不是预留让出空间：

- **图像的一轮**（编码总是取的同一个 FIFO 轮次）：如果编码器没在运行，引擎的
  `VRAM` 命令先在预留之上保持 `"elastic_mib"` 空闲（未设置时：默认图像上限 1,024 token 时为 2,048 MiB；上限约 4,700 token 起，为读取器在该上限估计需要的量，例如 16,384 或无上限（0）时 3,674 MiB）——也就是最后一次 `POST /v1/vram` 的预留，没做过则为 0——然后编码器启动。Windows（WDDM）上，释放显存段可能要短暂时间才落定、驱动才报告新释放的预算，所以服务器在短暂落定延迟后重试一次 GPU 视觉启动，再否则回退 CPU（`#12844`、`#12867`）。如果缓存无法缩小（常驻低内存模式、没有 `--vram-elastic` 的引擎、
  层拆分），编码器在空闲显存里启动——如果空闲有 1,536 MiB 或更多；否则由 CPU 读取器读图像；日志说明原因。层拆分下服务器在启动时说编码器的显存必须用 `--vram-reserve-mib` 保持空闲。启动失败且没有 CPU 读取器接手的编码器以 `503` 结束该请求；下一张图像再试。
- **空闲** `"elastic_idle_s"`（默认 120）秒没有图像：一个线程在请求之间停掉编码器，
  并按那个预留再发一次 `VRAM`，于是缓存长回它原来的样子（0，而不是启动时的预留：那会让它小一个段或更多）。
- **接手的 CPU 读取器**不需要显存：缓存立即长回。
- **用户选择的 CPU 读取器**（vision 节里没有 `"gpu"`）也不需要：它直接启动，不发 `VRAM` 命令。
- **编码器运行时调用 `POST /v1/vram`** 在编码器的份额之上保持所要求的预留；编码器停止时回到所要求的预留。
- 卸载模型也会停掉编码器。之前编码过的图像（对话每一轮都带着它的图像发送）
  不会启动读取器。日志行以 `[strata] images:` 开头**(code；`terminal/serve/test_vision_elastic.py` 的单元测试钉住每种情形)**。

`--vram-elastic` 会关掉 `--kv-grow`（引擎在启动时说明）：两个都要求时，整个 K/V 在显存里。

实测（RTX A6000 当 24 GB 卡、预留 25,264 MiB、Qwen3.8-Flash-Next IQ3_S、8K 上下文、5 个交错对、每次启动 6 × 200 token 的中位数）：读取器在卡上 8,079 个专家槽、99.7–102.9 tok/s；按需且缓存会缩小 8,766 槽、96.8–99.8 tok/s（5 对里 4 对更慢，中位比 0.978），所以会缩小的缓存不是默认。在 2,048 MiB 预留（默认）内按需：20,623 槽，读取器在卡上是 20,627 槽（48 GB 卡），图像之间的显存占用低 1,350 MiB。

## 在此基础上构建什么

给自动化：只把 `status: "ok"` 的 `200` 当作调用跑成了，然后自己核对 `vram_free_mib >= reserve_mib`；
`409` 稍后重试；对上面失败路径的 `503` 或 `400`，卸载并重新加载；自己记录你要求过什么，因为服务器重启会忘掉它。