# RX 7900 XTX 支持与性能证据

> 译自 [docs/AMD_HIP_PERFORMANCE.md](../docs/AMD_HIP_PERFORMANCE.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

这个选择性开启的 Linux `gfx1100` 后端取代了
[PR #94](https://github.com/Niko1221/Strata/pull/94) 的初始支持。它保留 HIP 运行时与
wave32 整数点积兼容性、原生 mmap 布局校验和 MTP，然后
增加 HIP MMQ、可选的校准稠密 hipBLASLt GEMM、原生 prefill 批处理，
以及实测配置使用的主机内存 / SSD 路径。HIP 阻塞式专家上传使用
一个可复用的锁页暂存缓冲（包括提示词缓存补充），以避免反复的
可分页源注册。

## 复现该配置

构建说明在 [AMD_HIP.md](AMD_HIP.md)。下面的数字
是在带 llama.cpp MMQ 内核的构建上测得的（Strata 0.2.15 及更早；那个构建选项
在 0.2.16 被移除）。要重复它们，用 `-DSTRATA_PREFILL_MMQ=ON -DSTRATA_MMQ=ON` 构建
v0.2.15 tag 并使用这些运行时变量：

```sh
export STRATA_PREFILL_MMQ=1
export STRATA_HIPBLASLT_TUNING="$PWD/tools/hip/gfx1100-hipblaslt-100100.txt"
export STRATA_PREFILL_RING=96
export STRATA_IO_THREADS=32
```

随附的表为 gfx1100 与 hipBLASLt 版本 100100 校准。
它不是一张通用的 ROCm 调优表。运行时守卫架构、
库版本与实际形状/跨距/工作区要求，在表条目不可得或不兼容时
回退。HIP MMQ 在运行时是选择性开启的。默认 CUDA 选择保持不变。

实测引擎配置：Orca Flash Next IQ3_XXS，原生包加匹配的
GGUF/tokenizer/模板，`--mmap-experts --resident-cpu-experts`，固定排名的
`--expert-profile`，`--expert-cache auto`，`--prefill 8192`，`--spec 4`，
`--spec-min-p 0.5`，匹配的 MTP 运行时，`--max-context 262144`，`--kv int8`，
`--kv-resident 32768`，`--pool-workers 15`，`--adapt-every 0`，`--pcie-frac 0`，
以及 `--vram-reserve-mib 1024`。PLE 留在 SSD 上。

`--resident-cpu-experts` 把静态 GPU 缓存的补集拷到普通
RAM。它需要 mmap 与固定的专家 profile。提示词路径可能借用的槽在
下面预算允许的范围内也把它们的专家留在 RAM 里（其余的
在借用期间与补充时使用映射回退），自适应交换
（`--adapt-every`）在显存与 RAM 副本之间交换专家而不读
文件。副本是可分页的；`--resident-experts`（CUDA，由 setup 选择）
把它锁页并使用 4 GiB 余量。分配需要足够的可用 RAM；
在 Linux 上这个选项要求可读的标准 cgroup-v2 挂载。对每个
有限 cgroup 祖先，守卫在减去 `file_dirty` 与 `file_writeback` 之后
只计入 `inactive_file`，并以当前用量封顶；它仍受
祖先限额与主机 `MemAvailable` 约束，留 8 GiB 余量。这
考虑了可回收的干净文件缓存，但不能为并发的
系统或进程分配预留内存。
POSIX PLE 路径经一个可配置的工作池发起直接读取。

使用一台专用的空闲服务器，在各臂之间重启它，并捕获它的引擎日志：

```sh
python3 terminal/tools/hip/bench_prefill.py \
  --model MODEL_NAME --url http://127.0.0.1:8080 \
  --engine-log /path/to/engine.log --label candidate --output candidate.json
```

该脚本使用与已报告测量相同的合成源提示词与请求顺序：
一次小热身，然后 140/280/140/280 个函数，每条新提示词后
跟一次后续请求。它对新提示词强制零复用 token，并记录
prefill、解码、墙钟时间与停止原因。它要求无缓冲日志
对每个请求恰含一条完成的计时记录。128-token 输出上限是
为吞吐测量有意设置的，不是任务成功率。
绝不把被取消请求的计时行当作吞吐证据。

## 最终修订基准

Measured on 2026-09-29，源码修订 `9568e78da663e6b224ab96d57baf450717b36e73`。
HIP 可执行文件 SHA-256：`705f5925a788bc227bad72abfb5466032e0879d752fea9afc3eb32051b35182b`。
下面的对照与候选都在本次会话中重新实测；表中没有混入
历史基准值。对照二进制 SHA-256
为 `4522d4937ca4a41ca294d31b60df8c2bc4df5b7a6caf65eaad10c036e08491f7`；
它的源码是一份既有的本地运行时快照，而不是一个干净的上游 commit。
两臂都用 RX 7900 XTX 24 GiB / gfx1100、Ryzen 9 7950X3D、
64 GiB 已装 RAM、Fedora 系 Linux、ROCm 7.1 与 272 W GPU 上限。
测量期间其他模型服务被停掉，之后再恢复。
采样：温度 0、top-k 1、top-p 1、min-p 0、seed 42、推理关闭。

| 新请求，执行顺序 | 对照 prefill t/s | 候选 prefill t/s | 候选输出 t/s | 候选请求墙钟时间 |
| --- | ---: | ---: | ---: | ---: |
| 4,210 token，首次使用 | 240.0 | 447.5 | 55.5 | 11.729 s |
| 8,830 token，该尺寸首次使用 | 484.8 | 873.7 | 55.7 | 12.420 s |
| 4,210 token，已热身 | 457.2 | 901.1 | 56.7 | 6.937 s |
| 8,830 token，已热身 | 478.9 | 966.5 | 59.2 | 11.314 s |

每个请求恰好生成 128 个 token 并在有意的长度上限处结束。四条新提示词
都有零复用 KV token。新提示词 prefill 是新近实测的现有 AMD 运行时的
1.80–2.02 倍；新请求墙钟时间低 40–46%。这是与我们现有 HIP 运行时的比较，
不是与未经修改的上游——上游不提供这个后端。候选还在 2.95–3.26 秒内完成了
四次缓存后续请求。那些后续请求不是同条件
prefill 比较：缓存复用随生成文本与检查点选择而不同。完整的脱敏测量在
[新一次运行的 JSON](../docs/benchmarks/2026-09-29-gfx1100.json)。

在这个修订之前，一个缺了 HIP 上传暂存缓冲的中间包
在 8,830-token 请求上停滞并被否决。恢复暂存后
上面完整的序列得以完成。那次失败的尝试
不计入吞吐表。没有为提高这些结果而抬高任何看门狗限额。

零 KV 复用不等同于冷的文件系统缓存。首次使用速度
与热身速度分开报告。单个观测
不确立置信区间或每个上下文长度上的一般速率。

## 正确性与质量限制

两个 HIP 与 CUDA 可执行文件都从实测源码修订构建。CUDA 只做了
编译检查，本次运行没有做性能测试。选定的 HIP CTest 套件在
启用调优表的情况下通过 **29/29**，包括专家上传回读、
异步交接、QSA、MMQ、Lt GEMM、KV 流式与 PLE 读取。被排除的
`ple_parity` 需要外部 fixture；`platform_memory_test` 需要
比测试账户提供的更大的锁页内存限额。另外，三次
真实 IQ3_XXS PLE 矩阵图回放通过，POSIX 直接文件测试通过了
排队读取、短 EOF、唤醒、关闭/排空与重开检查。

开发检查通过了八次 MMQ 数值比较、四次实际 Lt GEMM
比较，以及带尾部状态、块延续与图像覆盖的原生
QSA/indexer/嵌入一致性。真实量化 MMQ 的相对 L2 误差
对 raw-FP32/反量化权重参考约为 0.0026，反映了
Q8 激活算术；这不是逐位数值等价。

端到端编码质量不由这些数值检查或封顶的
吞吐请求确立。用独立的运行时测试验证完成的任务；本
贡献不作出宽泛的回答质量或 agent 可靠性声明。

这些改动不声称更好的模型推理、已验证的全上下文行为、
端到端视觉验证、Windows HIP、其他 AMD 架构，或混合
AMD/NVIDIA 执行。现有 CUDA 多 GPU 代码仍在，但它不是
HIP 多 GPU 支持的验证。

## 归属与被否决的实验

上面的测量是在这个后端被重定基到引擎 0.1.24 之前做的。该 PR 自己的批量
嵌入 gather 与 QSA indexer 追加（改编自
[PR #108](https://github.com/Niko1221/Strata/pull/108)，commit
`acd487233c0bbe2217a6881c5bb43f8a283b0de5`）在重定基时被丢弃：0.1.24 在每个
后端上已经逐位精确地做了这两件事（C-2、C-4）。#108 的可选 GDN 并行/拆分路径
未包括在内。现有上游 MMQ 编排被保留，并为
HIP 启用，带 AMD 架构识别与正确的后端编译。

静态 16K 块、展开的 FP16 专家调优与 192 槽环在所评估的工作负载上
没有带来一致的端到端胜利。表中只包含
选定的 30 个稠密形状行。仅有微内核加速
不足以选出一个配置。没有使用任何提高的 GPU 功率上限。