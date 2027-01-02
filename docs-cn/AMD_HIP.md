# AMD Radeon：HIP 后端

> 译自 [docs/AMD_HIP.md](../docs/AMD_HIP.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

Strata 通过 HIP 后端在 AMD Radeon 卡上运行，是与 NVIDIA 上相同的引擎为 AMD 编译。本页面向拥有 RX 6000、7000 或
9000 卡或一块 Radeon AI PRO R9700 的人，以及任何从源码构建引擎的人。Ryzen AI Max "Strix Halo" APU 有自己的
页面：[STRIX_HALO.md](STRIX_HALO.md)。mini PC 里的集成 Radeon 芯片在[集成 GPU](#集成-gpu-mini-pc)一节介绍。

## 快速开始

使用配套的[桌面应用或 Terminal](INSTALL.md)。引擎包携带 HIP 运行时，所以只需安装 AMD 图形驱动
（Windows：[AMD Software: Adrenalin Edition](https://www.amd.com/en/support/download/drivers.html)；
Linux：内核的 amdgpu 驱动，无需安装 ROCm）。Terminal：

```sh
strata launch --plan       # shows what would happen, changes nothing
strata launch              # sets up and serves
```

Linux 上的源码检出（[SOURCE_INSTALL.md](SOURCE_INSTALL.md#amd-卡)）：

```sh
./setup.sh --backend hip
```

在没有 Strata 能用的 NVIDIA 卡的电脑上，设置自己选 `--backend hip`。其他 AMD 架构与 AMD/NVIDIA 混跑
不受支持。用[包表](#现成的包)匹配你的卡。

## 受支持的卡

| 卡 | 架构 | 状态 |
| --- | --- | --- |
| RX 7900 XT / XTX | gfx1100 | 维护者测过 |
| RX 9070 / 9070 XT、Radeon AI PRO R9700 | gfx1201 | 维护者测过（[RDNA4](#rdna4-gfx1201)） |
| RX 9060 XT | gfx1200 | 由其拥有者验证 |
| RX 7800 XT / 7700 XT | gfx1101 | 由其拥有者验证 |
| RX 7600 XT | gfx1102 | 报告能用、未验证 |
| RX 6800 / 6900 系列、RX 6700 XT | gfx1030、gfx1031 | 有包、没在真实卡上测过（[RDNA2](#rdna2-gfx1030)） |
| Ryzen AI Max（Strix Halo） | gfx1151 | [STRIX_HALO.md](STRIX_HALO.md) |
| Radeon 780M / 760M | gfx1103 | Linux、选择性开启构建：[RADEON_780M.md](RADEON_780M.md) |
| Radeon 860M / 840M（Ryzen AI 300、Krackan Point） | gfx1152 | 设置为它构建引擎；矩阵核心内核用 gfx1151 的（在一块 Radeon 840M 上核对过，[报告](#community-and-older-card-notes)）。还没有模型运行报告 |
| Instinct MI50 / MI60、Radeon VII | gfx906 | 源码构建、社区测过（[gfx906](#gfx906-instinct-mi50--mi60-radeon-vii-wave64-built-from-source)） |

Strix Point（890M / 880M，gfx1150）与 Krackan（860M / 840M，gfx1152）是 Ryzen AI 300 线的集成 Radeon；设置为两者都编译引擎（`STRATA_EXPERIMENTAL_GFX1150=0` / `STRATA_EXPERIMENTAL_GFX1152=0` 关掉其中一个）；两者都未验证，都没有调优默认或调优表。RDNA1（gfx1012）
手工构建：[OLDER_GPUS.md](OLDER_GPUS.md#amd构建-gfx906-与-gfx1012)。

<a id="ready-made-packages-023"></a>
## 现成的包

Terminal 一行安装与 `strata update` 挑选 GPU 代码覆盖这张卡的包。应用安装器
（`Strata-0.2.49-windows-x64-setup.exe`、`Strata-0.2.49-linux-x86_64.AppImage`）里面没有引擎：应用首次启动时
为这张卡下载匹配的包。你也可以在设置里按 **Update engine**（或运行 `strata update`）。

| 包（variant） | OS | 里面的 GPU 代码 | ROCm |
| --- | --- | --- | --- |
| `rx9070` | Windows | gfx1200、gfx1201 | 10.2.0a20260930（TheRock） |
| `rdna3` | Windows | gfx1100、gfx1101、gfx1102、gfx1151 | 10.2.0a20260930 |
| `rdna2` | Windows | gfx1030、gfx1031 | 10.2.0a20260930 |
| `rx9070` | Linux | gfx1200、gfx1201 | 7.14.1（`gfx120X-all` wheels） |
| `rx7900` | Linux | gfx1100、gfx1101、gfx1102 | 7.14.1（`gfx110X-dgpu` wheels） |
| `halo` | Linux | gfx1151 | 7.14.1（TheRock） |
| `rx6000` | Linux | gfx1030、gfx1031 | 7.13.0a20260515（`gfx103X-all` wheels） |

每个包携带引擎、其架构的 CPU 与 GPU 读图器，以及仅给它们的 rocBLAS 与 hipBLASLt 内核数据。GPU 代码不覆盖
这张卡的包被拒绝，附一行指名卡家族的话。RX 6000 包只提供给付出报告 gfx1030 或 gfx1031 的卡的电脑。它们跑
plain 内核：RDNA2 没有矩阵核心，hipBLASLt 也不带 gfx1030 内核，所以没有调优表。

**自动选卡。**模型设置里没有指名卡时，引擎启动询问包的 `strata-device --list-devices`，跳过包没有代码的卡
与集成芯片，而一张自己的卡可以运行。`HIP_VISIBLE_DEVICES`、设置文件里的 `"gpu"` 或 `hip_ordinal` 从不被覆盖。

**调优表。**每个包携带 `terminal/tools/hip` 里与其捆绑的 hipBLASLt 匹配的调优表，形如
`tuning/<arch>-hipblaslt-<version>.txt`：

| 包 | 表 |
| --- | --- |
| Windows `rx9070` | gfx1201（hipBLASLt 1.5.0） |
| Windows `rdna3` | gfx1100、gfx1151（1.5.0） |
| Linux `rx7900` | gfx1100（1.2.0） |
| Linux `halo` | gfx1151（1.4.1） |
| Linux `rx9070`、`rx6000`、Windows `rdna2` | 无 |

一个表改变哪个 GEMM 算法跑提示词，所以舍入不同、回答与 plain hipBLAS 不是逐位相同。因此打包引擎默认只在
Strix Halo（gfx1151）上用表。在每张其他卡上它关着，直到你要求：

| 设置 | 效果 |
| --- | --- |
| `STRATA_HIPBLASLT_TABLE=on`（或运行配置里的 `"hipblaslt_table": true`） | 表匹配时使用打包的表 |
| `STRATA_HIPBLASLT_TABLE=off` | 从不用它，Strix Halo 上也一样 |
| `STRATA_HIPBLASLT_TUNING=<文件>` | 用这个表文件；总是保留 |

启动日志说明取了哪个表或为什么没有（`hipBLASLt tuning table: ...`）。请从 RX 7000 或 Strix Halo 卡发来那一行，
以及 `on` 与 `off` 各一次的提示词速度运行。

## 用设置安装（源码检出，Linux）

```sh
./setup.sh --backend hip
```

| 步骤 | 设置做什么 |
| --- | --- |
| 检测 | 通过内核的 KFD 拓扑找到卡。集成 Radeon GPU 被列为不支持（Strix Halo 有自己的页面）。 |
| ROCm | 存在带 hipcc 与 hipBLAS 的系统 ROCm 7 时用它：`/opt/rocm`（或 `$ROCM_PATH`，AMD 安装的位置），或发行版包使用的布局（hipcc 在 `<prefix>/bin`、库在 `<prefix>/lib64` 或一个 multiarch 文件夹、头文件在 `<prefix>/include`（Fedora、Arch、Debian））。否则，或它旧于 7.0 时，从 AMD 的 TheRock wheels 把 ROCm 装进 `.venv`（约 10 GB，无需 sudo）。 |
| 引擎 | 为卡的架构编译（10-20 分钟，一次；选另一个架构时再来一次）。需要 C++ 编译器与 git（`sudo apt install build-essential git`）。 |
| 调优表 | 仅当 `tools/hip/<arch>-hipblaslt-<version>.txt` 同时匹配架构与已安装的 hipBLASLt 版本时用它。否则说明并使用 plain hipBLAS。在 gfx103x 上同样的角色由 rocBLAS 表承担。 |
| 图片 | 默认开启。24 GB 显存以下用 CPU 读图器、24 GB 起用 GPU 读图器；`--vision gpu` / `--vision cpu` 切换。GPU 读图器无法启动时用 CPU 读图器。 |

每个家族的 TheRock wheel 索引：`gfx110X-dgpu`（gfx1100、gfx1101）、`gfx120X-all`（gfx1200、gfx1201）、
`gfx103X-all`（gfx1030）、`gfx1151`（Strix Halo）。默认版本：7.14.1、`gfx103X-all` 用
7.13.0a20260515、`gfx1151` 用 7.14.0a20260608。索引不再提供该版本时，设置警告并取同一线的最新者。
`STRATA_ROCM_VERSION` 与 `STRATA_ROCM_INDEX` 覆盖它们。gfx1030 wheels 未验证；那里测过的路径是系统 ROCm 7。

**多张卡。**除非你指名更多，设置取一张卡（显存最多的，或 `--gpu N`）。

| 选项 | 效果 |
| --- | --- |
| `--gpus 1,0` | 把层拆分到这些卡上（编号按设置列出的）。更快的卡放最后，是 Main 卡。 |
| `--gpus all` | 每张受支持的卡，显存最多的在前 |
| `--gpu-roles 1=main,0=helper` | 自己说角色（[MULTI_GPU.md](MULTI_GPU.md)） |

每张选中的卡必须是受支持的架构之一。两个家族的卡（例如 gfx1100 与 gfx1201）需要系统 ROCm 7，因为 AMD 的
wheels 只放一个家族。只有当没有单张卡放得下模型的专家时拆分才回本。

设置在 AMD 上不提供调优（calibration）。手工做的一次调优（`./setup.sh --calibrate`）为那张 AMD 卡保存并复用。
Monitor 从 Linux sysfs 显示卡的负载、显存、温度与功率。

## Windows

安装[应用](INSTALL.md)（来自 [release 页面](https://github.com/Niko1221/Strata/releases/latest)的
`Strata-0.2.49-windows-x64-setup.exe`；它为卡下载引擎），或安装 [Terminal](INSTALL.md#terminal) 并运行
`strata launch`。你需要 Windows 10 或 11（64 位）、一张受支持的卡与当前的 AMD 驱动。无需 ROCm 或 HIP SDK、
无需编译器、无需管理员权限。`START-HERE.bat --backend hip` 是给开发者的源码检出选项，不是启动发布应用的
方式。

- **检测：**设置读 Windows 列出的显示适配器。集成 Radeon 被列为不支持，Strix Halo 除外
  （[STRIX_HALO.md](STRIX_HALO.md)）。Phoenix / Hawk Point（780M / 760M）在 Windows 上不支持；在 Linux 上
  有选择性开启的构建（[RADEON_780M.md](RADEON_780M.md)）。
- **HIP 运行时：**引擎文件夹带着自己的 `amdhip64_7.dll` 与 `amd_comgr.dll`，因为 Windows 先找程序文件夹、
  再找 System32，而一些 AMD 驱动在 System32 里装的 `amdhip64_7.dll` 会让捆绑的库崩溃。引擎日志指名它加载的
  运行时（`strata generate: HIP runtime ...`）。
- **模型下载之前，**设置运行 `engine\strata-device.exe --list-devices`。如果 HIP 运行时看不到卡，设置停止并
  指向驱动。在 Ryzen 集成显卡旁边，独显 Radeon 卡可以是 HIP device 0 或 1；设置自动从 `strata-device` 记录 `hip_ordinal`，`--gpu N` / 配置的 `"gpu"` 映射到它。
- **多张卡：**用应用的卡选择器或 `strata launch --gpu 0,1`。[MULTI_GPU.md](MULTI_GPU.md) 列出测量过的组合。
  测过的 Linux 组合不验证 Windows 上的同样组合。
- **显存预算：**Windows 上的 `hipMemGetInfo` 不减去桌面与其他程序持有的部分。引擎把空闲数字调低，减去
  Windows 为该进程的显存预算扣留的部分（日志记录一次）。`STRATA_WDDM_BUDGET=0` 关掉它。
- **钉住的专家 arena（#3431）：**HIP 运行时给 arena 的每个页锁定区间一个供 GPU 使用的第二地址，并把该区间内
  进程的任何指针当作 arena 的。到引擎 0.1.54 为止，RX 7900 XTX 上大约十次启动有一次引擎线程的栈落在那里
  （R9700 上报告过同样症状）：之后每个长提示词都被读错，直到重启，且没有错误（日志对每个长提示词显示
  `KV streaming: 100.00% of 0 block reads`）。引擎现在保留 1 TiB 以下的地址空间，让它的栈与其他内存放在 GPU
  地址之上，并在 arena 钉住时保留每个 GPU 地址区间。当某区间的 GPU 地址仍覆盖在用内存时，该区间及其后的
  区间保持不钉住、日志说明（`strata pin: ... (#3431)`）；那次启动读提示词更慢但正确。`STRATA_STACK_ISOLATE=0`
  像以前一样运行引擎、不做 1 TiB 以下的保留。
- **WMMA 提示词注意力**在 Windows 上是选择性开启的（`STRATA_HIP_WMMA=1`）；在 Linux 的 gfx12 上是默认。

**系统保留的内存（Qwen4-35B-A3B UD 构建，#8413）。**在有独显的 Windows 电脑上，Control 把设置的
`--vram-reserve-mib 512` 提高到引擎自己对该卡的 Windows 下限（16 GB 卡 1280 MiB、10 到 12 GB 960、6 到 8 GB
640）：低于它 Windows 把 GPU 内存换页到 RAM，而命令行上的一个数字会关掉引擎自己的规则。它同时设置
`STRATA_RAM_KEEP_GIB`（RAM 的五分之一、5 到 8 GiB：31 GB 电脑上 7），让引擎只在这样多的 RAM 在之后仍空闲时
才加载它的钉住专家 arena，并把 `--conversation-cache-min-free-mib` 提高到同一数字。模型自己选项里的
`--vram-reserve-mib`、`--ram-keep-gib` 或 RAM 模式，或其环境里的 `STRATA_RAM_KEEP_GIB`（0 为无），获胜；
运行配置里的 `"memory_guard": false` 或 `STRATA_NO_QWEN4_MEMORY_GUARD=1` 关掉这三者。在 Linux 上这些默认都不开
（那里报告的冻结不是 RAM 用尽，且引擎已保留自己的 4 GiB 并尊重容器限制）；`"memory_guard": true` 或
`STRATA_QWEN4_MEMORY_GUARD=1` 在独显上要求 RAM 部分（上面的数字与会话缓存下限）。要在冻结期间记录内存，
在模型之前于单独窗口启动
`typeperf "\Memory\Available MBytes" "\Memory\Pages/sec" "\GPU Process Memory(*)\Dedicated Usage" -si 2 -o C:\Strata-memory.csv`：
文件边写边存、在重启后仍在。

**报告一次 Windows AMD 运行。**给出你的卡、驱动版本（AMD Software > System）、下面两条命令的输出（在 Strata
文件夹里、`set PATH=%CD%\engine\rocm\bin;%PATH%` 之后）、`strata-<model>.log` 的结尾，以及服务器窗口为第一个
回答打印的速度行。

```bat
engine\strata-device.exe --list-devices
engine\strata-device.exe --selftest
```

**Windows 上的 Radeon RX 9000：卡住的启动（#7915、#7967）。**gfx1200 / gfx1201 卡上的 Qwen4 启动现在携带
`STRATA_VERIFY_ASYNC_LAUNCH=1`，即引擎已为 gfx11 与 gfx1151 设置的开关：第一个验证窗口从 helper 线程启动，
于是服务它 doorbell 的线程是空闲的。之前，大约一半的冷启动在 `captured the 1-token window` 之后停下、
`--batch` 死锁；有了它，10 次启动与 40 到 50 次重启都运行。你自己的值（模型环境里的
`STRATA_VERIFY_ASYNC_LAUNCH=0`）获胜，`STRATA_GFX12_DEFAULTS=0` 也一样，它是引擎为全部 gfx12 默认值的关闭
开关（下一轮的引擎自己把这个启动变为默认；Strata 传同样的值，所以两者一致）。

**自己构建。**`terminal\tools\hip\build_windows.bat`（带 C++ 工作负载的 Visual Studio 2022 Build Tools、Python、
git；无需管理员、无需 AMD GPU）从 AMD 的 TheRock wheels 把 ROCm 装进 `.rocm-win`、构建，并打包
`dist\strata-windows-x64-hip.zip`。`START-HERE.bat --backend hip --prebuilt dist\` 安装那一个。
`terminal\tools\hip\build_windows.bat tests` 还构建 HIP 测试。`STRATA_HIP_ARCHS` 挑选其他架构；RX 6000 包用
`STRATA_HIP_ARCHS="gfx1030;gfx1031"` 与 `package_engine.py --variant rdna2`。

## 构建

要求：可用的 ROCm 驱动与运行时、HIP 开发头文件与编译器、hipBLAS 与（用于调优的稠密 prefill）hipBLASLt 开发
文件、CMake 3.24+、C++20 宿主编译器，以及 Git。模型仍需要足够的系统 RAM 与一块快 SSD 放它的 PLE 表。

```sh
cmake -S engine -B build-hip \
  -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF \
  -DCMAKE_HIP_ARCHITECTURES=gfx1100
cmake --build build-hip --target strata -j2
```

`CMAKE_HIP_ARCHITECTURES` 是 `gfx1100`、`gfx1101`、`gfx1200`、`gfx1201`，或一个列表如 `"gfx1100;gfx1201"`
（两者一个二进制）。gfx1102、gfx1030 与 gfx1031 带一条警告构建。启动时引擎与 `strata-device` 把每个用到的
GPU 与二进制编译时的架构比较并要求 wave32。带到另一张卡的二进制带着卡名、它的架构与构建的列表停止。

- 如果 CMake 找不到 HIP 编译器，加 `-DCMAKE_HIP_COMPILER=/path/to/rocm/llvm/bin/clang++`。使用同一个 ROCm
  安装的编译器与库。
- 大内核文件每个要几分钟才能链接，因为一个文件的按架构 fatbinary 在单核上链接。
  `-DSTRATA_HIP_LTO_PARTITIONS=auto`（或一个数字，例如 `8`；Clang 本身在这里不接受 `auto`）把那份 LTO
  codegen 分给那么多 `ld.lld` 分区。它默认关、仅限 Clang，并给 HIP flags 加上 `-flto -fuse-ld=lld`。
  只在一块 RX 9060 XT 的 `gfx1200` 上测过：`native_mmvq.cu` 7.2 -> 4.1 分钟、`iq_kernels.cu`
  5.4 -> 3.2 分钟（#9971）。带着它的运行时性能还没有测。
- 不要在一个构建里同时启用两个 GPU 后端。
- Linux 引擎包：`VARIANT=rx6000 tools/packaging/build_hip_linux.sh`。
- **手工构建的引擎没有调优表。**打包引擎在二进制旁边带 `tuning/<arch>-hipblaslt-<version>.txt`
  （[现成的包](#现成的包)列出哪些有）；用 plain `cmake` 构建并经 `terminal/serve/server.py` 启动的没有，
  提示词 GEMM 退回 plain hipBLAS。在 Strix Halo（gfx1151）上，一份报告里那次读取慢 20-25%（8K 时 1,043 对
  826 tok/s、hipBLASLt 1.4.1、每臂单次运行、不是配对 A/B）。把 `STRATA_HIPBLASLT_TUNING` 指向 `tools/hip/`
  里的文件（hipBLASLt 1.4.1 用 `gfx1151-hipblaslt-100401.txt`），或把它复制到 `strata` 二进制旁边的 `tuning/`
  文件夹。启动日志于是有一行 `prefill gemm: hipBLASLt tuning enabled (N rows, gfx1151, version 100401)`；
  没有它，就没有取表。

用以下命令运行已注册的检查：

```sh
cmake --build build-hip -j2
ctest --test-dir build-hip --output-on-failure --timeout 60 -E '^(ple_parity|platform_memory_test)$'
```

`ple_parity` 需要外部模型 fixture。`platform_memory_test` 需要高于 shell 默认的 memlock 限制。

### Hy4-Flash：多块 AMD GPU 上的专家

`strata-hy4 --gpus 0,1`（或 `--gpus 2` / `--devices 0,1`）默认把路由专家分布到所有选中的 AMD GPU 上
（`HY4_HIP_PEERS=1`）。当 PCIe peer 访问（`hipDeviceCanAccessPeer`）可用时，部分激活用 `hipMemcpyPeerAsync`
直接传输；peer 访问不可用（或被 `HY4_PEER_NO_P2P=1` 禁用）时，runner 自动退回异步钉住的宿主中转缓冲。

每个 peer 卡为活动的 prefill 块（`Tc`）自动调整大小保留工作区内存；设 `HY4_PEER_RESERVE_MB` 显式覆盖每 peer
的保留量。

## 模型与服务配置

用现有工具准备一个受支持的模型包及其 MTP 运行时。OrcaRouter IQ3_XXS 请遵循[兼容性转换](ORCA.md)。
给 `terminal/tools/iq_pack.py` 命令加 `--experts-bin`：mmap 需要包的 `experts.bin`，默认的 native 打包不产生
它、且用更多磁盘。每个模型的包与分词器放在一起。

原版 GSQ-RCO IQ3_XXS 模型的启动参数（替换路径）：

```sh
build-hip/strata --serve \
  --pack packs/iq3xxs \
  --native /path/to/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf \
  --ple-gguf /path/to/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_XXS-00002-of-00002.gguf \
  --mmap-experts --expert-profile terminal/data/expert-profile.bin --expert-cache auto \
  --prefill 512 --spec 4 --spec-min-p 0.5 --mtp mtp/rt \
  --max-context 4096 --kv int8 --pool-workers 15 \
  --adapt-every 0 --pcie-frac 0 --vram-reserve-mib 1024
```

`--serve` 是引擎的内部 token 协议。要为浏览器或 OpenAI API，把这些参数放进
[服务器 JSON 示例](ORCA.md#本地服务器)的 `args` 数组、把 `exe` 设为 `build-hip/strata`，并使用匹配
包的 `tokenizer` 目录：

```sh
terminal/.venv/bin/python terminal/serve/server.py --engine strata --config strata-hip.json --port 8080
```

- 需要时用 `ROCR_VISIBLE_DEVICES` 或 `HIP_VISIBLE_DEVICES` 选择 AMD 设备。
- 用适度的上下文与 prefill 块启动。上面的 4K 上下文是冒烟测试启动，不是模型上限。
- worker 数（15）是在 16 核 CPU 上用的；为你的机器测量。
- 把 PLE 文件放在 SSD 上。
- 即使 RAM 空闲，大的钉住宿主分配也可能在 ROCm 上失败。`--mmap-experts` 避免分配完整的钉住 arena；它依赖
  OS 文件缓存驻留，并不使 SSD 访问等于 RAM。
- **卡还驱动一个 Linux 桌面：**比默认留更多空闲显存，例如 `./setup.sh --vram-reserve-mib 3072`。缓存填满卡时，
  桌面下一次显存需求让 amdgpu 把内存移到系统 RAM，OOM killer 可能结束合成器或应用。

**大卡上的长提示词：借用覆盖行。**带 `--resident-experts` 时提示词路径借用缓存槽位，那些槽位的专家也必须
坐在 RAM 里。一次启动的第一个请求之后引擎打印
`FileExpertSource: N of M of the prompt path's lendable slots keep their experts in RAM too`。当 N 不是 M 时，
缺的专家在提示词期间从包里读（也是一条 `WARNING` 行）。驻留集从启动时的 `MemAvailable` 减去
`STRATA_RESIDENT_HEADROOM_GIB`（默认 4）定出。如果 N 少于 M，把 headroom 调低一点再重启；如果机器随后
swap 或停顿，就调高。ROCm 更新后重新检查。

### 共享专家与草稿流的开关

| 开关 | 默认 | 效果 |
| --- | --- | --- |
| `STRATA_SH_STREAM=1` | Windows RX 6000（`#10466`）与多数 HIP 卡上关；Linux RX 6000 与 gfx1151 上开 | 共享专家在自己的流上 fork。输出相同；速度随电脑双向变化。`./setup.sh --calibrate` 测量 `0` 与 `1` 两者，把胜者（`STRATA_SH_STREAM=0` 或 `=1`）写进配置的 `"env"`，使架构预设不覆盖它。 |
| `STRATA_MTP_SIDE_STREAM` | HIP 上关，gfx103x 上开 | `=0` 在 gfx103x 上关掉，`=1` 在另一块 HIP 卡上创建它 |
| `STRATA_DENSE_MMQ=1` | 自 0.2.16 起无效果 | 引擎不再有 MMQ 内核，所以稠密提示词投影总是以反量化 + hipBLAS 运行。0.2.16 之前它把它们切换到 int8 MMQ 内核。设置开着时引擎在启动时说明。 |
| `STRATA_HIP_ADAPT_KERNEL_COPY=1` | 关 | 自适应层交换由内核复制而不是 SDMA 引擎；针对 gfx1030 配 MMQ 提示词与自适应交换挂起的变通（报告者未测） |

**为什么 `STRATA_SH_STREAM` 双向都有影响。**这个 fork 必须掩盖点什么。窗口里专家在 CPU 上时，共享专家只在
doorbell 发布之后才 fork 出去（`STRATA_SH_FORK_LATE`、`engine/src/core/verify.cpp`），所以它在 GPU 本来要等
CPU 池的时段运行。在一张缓存只放得下部分等待专家的 16 GB 卡上，那段等待约为一个验证窗口的一半（Linux 下
一块 RX 6900 XT、4,859 槽位、`STRATA_DECODE_TIMING=1`：每窗口 GPU 可达等待 39.1 ms 中的 20.7 ms），这就是
#1272 的收益来源。当每个路由专家都在 GPU 上时没有等待可填，fork 就是每层两个跨流事件依赖、别无其他：
7fd67dd 在 R9700 上带 `--resident-experts` 与运行中的 KV 流路径测量（48,067-token 提示词），带 fork 43.4
tok/s 对不带 62.9；256-token 提示词几乎没动（65.4 与 62.7）。在 2x Radeon Pro V620 上（全驻留 Linux、Qwen3.8-Flash-Next IQ3_S、`#10383`），把 fork 与 side-mixer 预设关掉（`STRATA_SH_STREAM=0` / `STRATA_RDNA2_PERF=0`）把解码从 81.8 提到 88.9 tok/s（+8.7%，全驻留多卡组合上最高 +12.6%）。Windows 给每个跨流依赖加上自己的成本（#816），所以 Windows RX 6000 默认让 `STRATA_SH_STREAM` 与 `STRATA_SIDE_MIXER` 关着。

**Windows 带 KV 流式：让它关着。**一块 RX 6900 XT、Windows 11（0.2.3 `rdna2` 包、引擎 0.1.48、
Qwen3.8-Flash-Next IQ3_S、64K 上下文、`--kv int8 --kv-resident 32768 --vram-reserve-mib 1536`）上，fork 连同
KV 流式让引擎在第一个请求上停止（"verify: unspecified launch failure"，其他启动里最先由 MTP 草稿步报告；
退出码 0xC0000409）。fork 关掉、或不带 `--kv-resident` 时，同样的设置正常回答。一次移除其他开关
（`STRATA_HIP_PROMPT_F16`、`STRATA_HC_PERSIST`、`STRATA_HIP_ADAPT_KERNEL_COPY`、`STRATA_PREFILL_CPU_SHARE`、
`STRATA_PIPED_CONCURRENT`、`STRATA_PREFILL_STREAM_MIN`、`STRATA_IO_THREADS`、一个 rocBLAS 表）没有消除它；
移除 `STRATA_SH_STREAM` 消除了。Linux 下两块 RX 6900 XT（层拆分、同一模型、fork 与 `--kv-resident 32768`）
自 0.1.40 以来服务时无此故障。那是一台电脑、一块卡，故障内核没有被分离。所以 KV 流式开启时 `--calibrate`
在 Windows 上不测量 fork，`strata tune` 在那里从不选它，手工设置它的配置在启动时得到一行警告；不拒绝任何东西。
如果你在 Windows 上有 RX 6000 卡并想帮忙，带 `STRATA_SH_STREAM=1` 与 `--kv-resident` 运行一次，并在
[#3895](https://github.com/Niko1221/Strata/pull/3895) 里告诉我们第一个请求是否回答，附上卡与驱动。

## 速度开关

提示词路径的开关。你自己设的开关，任何值，都不被架构默认覆盖。把它们放进服务器配置的 `env`，或 shell。

| 开关 | 卡 | 默认 | 效果 |
| --- | --- | --- | --- |
| `STRATA_HIP_WMMA` | gfx12；gfx11 按需 | gfx12 Linux：int8 KV 时开。Windows 与 gfx11：`=1` | 矩阵核心上的 QSA 提示词注意力。`=0` 关；`=auto` 为 `STRATA_HIP_WMMA_MIN_Q`（64）或更多 query 的批次接受它，gfx12 上如此、现在 gfx11 上也如此（RX 7000、Strix Halo gfx1151、Radeon 780M）；64 只在 R9700 上测过。不逐位：贪婪文本可能从约第 50 个 token 起不同。 |
| `STRATA_PF_FUSED` | gfx12 native IQ 包；集成 gfx11 | gfx12 Linux：IQ3_S、IQ3_XXS 与 Q2_0 gate/up 开。Linux 上的集成 gfx11（Radeon 780M / 760M gfx1103、890M / 880M gfx1150、Strix Halo gfx1151）：开。gfx12 上的 IQ2 格式、独显 gfx11 与 Windows（Windows 上的 Strix Halo 在自己的集合里有它）：`=1` | 提示词专家用 int8 矩阵核心内核而不是 MMQ。`=0` 在带它的构建里保留 MMQ（0.2.16 及之后的发布构建没有：那里的 `=0` 让提示词专家跑在 native int8 内核上，#6251）；`STRATA_PF_FUSED_NATIVE=0` 在 flag 设着时保留 MMQ。Radeon 780M、Q2_0：2K token 提示词 x1.30、8K x1.13，300 与 1,000 token 无变化；对照 FP16 路径的强制 token KL（24 个 2,048-token 提示词、各 64 token）0.0060 对 MMQ 的 0.0054（比值 1.10、95% CI 0.93 到 1.37）。890M / 880M 与 Strix Halo 按同样规则接受、未运行。 |
| `STRATA_SCORES_THREAD` | gfx12、gfx1100 | gfx12：开；gfx1100：`=1` | 精确的长提示词 QSA 打分器（下面）。`=0` 关。 |
| `STRATA_SELECT_WMMA=1` | gfx12 | 关 | QSA top-k 的矩阵核心块打分器；选择略有不同的方式 |
| `STRATA_HC_Q8` | gfx12、gfx11（RX 7000）、gfx1151 | 开 | 8-bit hyper-connection 权重；`=0` 恢复 bf16 读取（[下面](#strix-halo8-bit-hyper-connection-权重gfx1151-上默认开启)） |
| `STRATA_GDN_CHUNKED=1` | gfx11 | 关 | 分块提示词 GDN（下一节） |
| `STRATA_PF_GEMM`、`STRATA_PF_PAD` | 仅 gfx11 | 关 | RDNA4 两者都不跑；没有内核读 stride 的地方引擎不做 padding |
| `STRATA_HIP_ROUTER_OLD=1` | 全部 HIP | 关 | 用可移植的 MoE 路由内核而不是快的那个 |
| `STRATA_PREFILL_WARM=0` | 全部 | 开 | 关掉专家 arena 加载期间运行的热身 BF16 与 FP16 乘积 |
| `STRATA_HIP_QUEUE_PRIME=0` | gfx1200、gfx1201、Linux | 开 | 关掉启动时两个 GPU 队列的有序开启（它避免慢启动） |
| `STRATA_PLE_AUTO_RAM=0` | 全部 | RAM 放得下时开 | 未给 `--ple-io` 时把 n-gram 表留在 RAM（RDNA4：8K 提示词 +22.5%，见 [RDNA4](#rdna4-gfx1201)）；`=0` 保留直接读取 |
| `STRATA_TOPK_OLD=1`、`STRATA_TOPK_STREAM=0` | HIP | 关 | 运行原版 top-k 内核，或 90K-135K 区间的寄存器内核 |

### 选择性开启的原地 Q8_0 打包（`STRATA_Q8_INPLACE=1`）

在 gfx11 上，默认的 `STRATA_Q8_PACKED=1` 为 decode 保留稠密 Q8_0 矩阵的第二份打包副本。在 Qwen4-35B-A3B 上
那份副本是 110 个矩阵、1,275 MiB 显存。当专家装不下整张卡时，这份内存更值得当专家槽。`STRATA_Q8_INPLACE=1`
改为把同样的矩阵原地打包：同一个 decode 内核读它们，所以回答与 `STRATA_Q8_PACKED=1` 逐位相同，
启动日志说 `+0.0 MiB VRAM`。

一块 RX 7900 XTX、Windows 11、引擎 0.1.78、nokeepai Qwen4-35B-A3B Q6_K（29.6 GiB 专家）、`--kv int8`、MTP `--spec 3`、
热服务器、9 次 128 token 回答的中位数：专家槽 5,433 -> 5,923，带 MTP 的 decode 121.2 -> 128.3 tok/s、
不带 MTP 93.7 -> 97.2 tok/s，8K 提示词 2,851 -> 3,083 tok/s。Q8_0 稠密矩阵少的包可收回的很少（ISTA-DASLab
IQ3_S：6 个矩阵、51 MiB）。它保持选择性开启；只在这一块卡上测过。

### gfx11 上选择性开启的分块提示词 GDN

`STRATA_GDN_CHUNKED=1` 在 gfx11 矩阵核心上以 16-token 块运行提示词的门控 DeltaNet 递归，FP16 操作数与 FP32
累加，并融合输出 norm。它默认关闭，因为舍入与逐 token 的 FP32 递归不同。同名的 CUDA 开关使用单独的 FP32
实现。`=2` 在这里与 1 相同。

HIP 路径接受 gfx1100、gfx1101、gfx1102、gfx1150、gfx1151 与 gfx1152，以及至少 64 token 的提示词块。其他卡、更短的块、
不能被 8 整除的输出行 stride、以及 `STRATA_GDN_REC_HEADS` 使用现有的递归。速度与数值检查只在 gfx1151 上运行。

> **Measured on:** Ryzen AI Max+ 395（gfx1151）、ROCm 7.14.1、UD-IQ4_XS、引擎版本未记录、整提示词
> `prompt_ms`、每行 11 个交替配对、关 / 开的几何平均。"Section 5"是 STRIX_HALO.md 第 5 节的九个变量；
> "defaults"是不带它们的引擎。

| Token | 臂 | 关 -> 开 | 关 / 开 |
| ---: | --- | ---: | ---: |
| 4,096 | section 5 | 3.703 -> 3.641 s | 1.018 |
| 4,096 | defaults | 5.914 -> 5.829 s | 1.014 |
| 32,768 | section 5 | 26.157 -> 25.589 s | 1.021 |
| 32,768 | defaults | 44.082 -> 43.479 s | 1.015 |
| 128,000 | section 5 | 107.149 -> 104.866 s | 1.021 |
| 128,000 | defaults | 193.439 -> 191.055 s | 1.014 |

那是在 section 5 之上约 2%、在 defaults 上 1.5%。对照不带开关的运行的首 token KL（12 个 1.5K-24K token 的
提示词）平均 0.004 到 0.007，全部 top token 相同。长生成与 perplexity 未测量。在你的构建上检查它：

```sh
cmake --build build-hip --target hip_gdn_chunked hip_gdn_rec_head
ctest --test-dir build-hip -R 'hip_gdn_(chunked|rec_head)' --output-on-failure
for i in 1 2 3; do ./build-hip/hip_gdn_chunked --bench-default; ./build-hip/hip_gdn_chunked --bench; done
```

### 精确的长提示词 QSA 打分器

`STRATA_SCORES_THREAD=1` 在 gfx1100 上为至少 64 个 query、至少 16,385 个活动索引块的批次启用精确打分内核的
HIP 移植。在 gfx12 上它对那些批次默认开启，`STRATA_SCORES_THREAD=0` 关掉它。它与 warp 打分器逐位相等。
默认、短提示词与 decode 路径保留现有打分器。`STRATA_SCORES_THREAD_TRACE=1` 打印一行启用信息。

> **Measured on:** Radeon AI PRO R9700（gfx1201）、256-query 批次、全新提示词、引擎 0.1.45。

| 提示词 | 打分器阶段 | 提示词读取 |
| --- | --- | --- |
| 131K token | 快 3.6x | 快 8.7% |
| 230K token | 快 4.0x（240K 时） | 快 16.4% |

在一块 RX 7900 XTX 上，收益约 131K token 时 10-13%、240K 时 22%。缓存的追问与两任务编程试点没有显示可重复的
收益，所以这在 gfx1100 上是选择性开启的，不是编程速度推荐。数据与限制：
[docs/bench-results/2026-10-11-gfx1100-qsa-scores](../docs/bench-results/2026-10-11-gfx1100-qsa-scores/README.md)。

### 深上下文：提示词的 top-k 选择

超过约 135K 单元（提示词读取时约从 90K 单元起）top-k 选择运行宽内核，与 CUDA 上一样，ids 与参考 radix
相同。在一块 R9700 上，全新的 500K-token 提示词比参考内核快 34% 读取（716 -> 962 tok/s；带上面的精确打分器
为 1,284 tok/s）。

## Linux：内核回收主机内存时验证超时

`verify: timed out at layer N` 或"no progress for 60 s"消息本身不意味着内核 bug。两份社区报告发现同样的
机制：内核回收 GPU 经 KFD userptr 钉住的宿主页面时，GPU 的队列被挂起。每份是一台机器与一个变通；都不是
默认，也都不已知在 Windows 或其他 ROCm 版本上要紧。

| 情况 | 服务器 JSON `env` 里的变通 |
| --- | --- |
| 分页宿主分配（两块 R9700、ROCm 7.2 / 10.2+、#750、#5949） | `"HSA_USERPTR_FOR_PAGED_MEM": "0", "HSA_SVM_FOR_PAGED_MEM": "0"` |
| `--mmap-experts`（RX 6800、ROCm 7.2.4、31 GiB RAM、#920） | `"GPU_PINNED_MIN_XFER_SIZE": "1048576"` |

把字段合并进现有配置（这不是一份完整的运行配置），一次改一个设置、重启引擎，移除它即可回去。如果引擎在
systemd 单元里运行，用 `MemoryMax` 限制它、绝不用 `MemoryHigh`：`MemoryHigh` 计入 `--mmap-experts` 读取的
页缓存。

**带大型 CPU 专家补员的 RX 6000 卡（gfx103x）（#9873）。**在独显 RDNA2 卡上，引擎为留在 RAM 的专家经 KFD SVM
映射几十 GB 宿主内存。IOMMU 处于 Translated 模式时，内核的 DMA 地址分配器可能耗尽自己：
`kfd_svm: svm_range_dma_map_dev: failed -12 dma_map_page` 重复上万次，随后是 segfault、并在报告的案例里
一次内核 oops 与冻结的机器。引擎现在在 Linux 的独显 gfx103x 上默认设置 `GPU_PINNED_MIN_XFER_SIZE`
（分页副本经运行时的暂存缓冲走、而不成为 userptr 映射），这让大多数新副本避开 SVM DMA-map 路径；
注册的专家 arena 本身按设计仍是 userptr。如果刷屏仍出现，用 `iommu=pt`（IOMMU Passthrough）启动：
在报告的 RX 6650 XT（62 GiB RAM、Ubuntu 24.04、内核 7.0.0-44）上同样负载一整天干净。
同时设置 `HSA_USERPTR_FOR_PAGED_MEM=0` 与 `HSA_SVM_FOR_PAGED_MEM=0`（ROCm 10.2+ 上总是两个配对：
只设 `HSA_USERPTR_FOR_PAGED_MEM=0` 会把分页分配经 SVM 走，并在 48 次运行中的 24 次造成过期的
H2D 副本，#5949 / rocm-systems#16457）是进程内退路；在那台机器上、`iommu=pt` 已开时它花掉约 8-11% 的
decode 吞吐（44.7 对 48.7-50.1 tok/s），所以它不是默认。一块 RX 6650 XT 是一台机器；gfx1032 还没有
其他报告。如果你看到 `failed -12` 刷屏，请附上内核日志摘录、`dmesg | grep -i iommu`，以及 `iommu=pt`
或 `HSA_USERPTR_FOR_PAGED_MEM=0` + `HSA_SVM_FOR_PAGED_MEM=0` 是否让它消退。

## RDNA4 (gfx1201)

RX 9070 / 9070 XT 与 Radeon AI PRO R9700 运行与 gfx1100 相同的内核：wave32、每工作组 64 KiB LDS、有符号
dot4 指令与 100 MHz 墙钟。gfx12 的开关默认在[速度开关](#速度开关)。

- **Inkling-2-Mini 快内核集（仅 Radeon AI PRO R9700 32 GB）：**`--fast-kernels`（或
  `STRATA_INK_FAST_KERNELS=1`，还有 `STRATA_INK_R9700=1`）运行这张卡的额外内核：带 column-2027 钉住的 Q8
  trunk、GQA-4 注意力、K 合并的 MoE、Q4 unembed screen、DFlash 2 快路径、GPU 上的候选行，以及 16384 的 prefill
  块（`--parallel 2` 或更多时 2048）。它是更快的模式：回答与默认略有不同，所以除非你要求它关着。没有它时
  R9700 运行 0.2.23 运行的东西（`STRATA_INK_R9700=0` 关掉每个 R9700 内核，`STRATA_INK_R9700_EXACT=1` 要求
  无损形式），候选行来自上面两个用户（写出的 `STRATA_INK_R9700_CAND=1` 或 `0` 获胜）、0.2.23 的批量 drafter
  步，以及像 0.2.23 那样的提示词步：一个用户 8192 token（长提示词比 0.2.23 里快约 1.7 倍读取、回答相同）、
  两到十五个用户 2048、十六个或更多 512，并且一个用户且启动后空闲显存低于大步的额外暂存（约 5.7 GiB）加
  2 GiB 时 512。引擎在启动时打印选中的步一次。写出的 `STRATA_INK_R9700_CHUNK=N` 总是赢过这条规则。在任何
  其他卡上 flag 打印一行、不改变任何东西。采样的请求（温度高于 0）总是取精确的全词表行，暂存无法分配的
  prefill 步以更小的片重新读。开关在 [SETTINGS.md](SETTINGS.md) 里。
- **构建与测试：**`-DCMAKE_HIP_ARCHITECTURES=gfx1201 -DSTRATA_BUILD_TESTS=ON`。在 R9700 上，`ple_parity`
  （需要 Q2_0 fixture）与 `expert_multi_test`（需要 AVX-512）因 GPU 之外的原因失败。
- **架构检查：**仅 gfx1100 的构建在 gfx1201 卡上启动时带着一条平实消息停止。
- **hipBLASLt：**gfx120X wheel 的 hipBLASLt 是 1.2.0，且没有为它发布的表，所以 Linux `rx9070` 用 plain
  hipBLAS。为它调优的表端到端测得在噪声之内。1.2.2（系统 ROCm 7.2.4）、1.4.1 与 1.5.0 的表存在于
  `terminal/tools/hip`（[调优表](#调优表)）。用 ROCm 7.2.4 的 hipBLASLt 1.2.2 时 plain 路径差得多，它的表
  把提示词速度大约翻倍。
- **一次运行两张卡（层拆分）：**配置里的 `"backend": "hip", "gpu": [1, 0]`（设置用 `--gpus 1,0` 写它）。
  每个专家都在 GPU 上时，拆分给出与 R9700 单独相同的 token。在 R9700 加一块 9070 XT 上拆分不回本，因为
  R9700 单独放得下全部 12,288 个专家对。没有单张卡放得下模型的专家时拆分才值得。Linux 上拆分钉住整个专家
  arena（8 GiB 上限是给 Windows 与 WSL2 的）。`"split_skip_if_fits": true`（选择性开启）在第一张卡放得下每个
  已剖析专家时让这样的卡对只跑第一张。会话缓存在启动时拒绝拆分（退出 2）。见
  [MULTI_GPU.md](MULTI_GPU.md)。
- **启动后的第一个提示词**付两次一次性的 hipBLAS 库加载。引擎在 arena 加载时运行一个很小的 BF16 与 FP16
  乘积，让第一个请求不背负它们（`STRATA_COLD_TRACE=1` 为它们计时）。
- **图片：**卡的读图器（`strata-vision-hip`）保留约 1.4 GiB 显存。它还没在 RDNA3 卡（gfx1100-gfx1102）上
  运行过，也没在带 AMD 卡的 Windows 上。
- **PLE 表驻留（0.2.7）：**未给 `--ple-io` 且机器放得下 n-gram 表加 8 GiB 时，引擎把表留在 RAM
  （`--ple-io ram`：映射、预触碰、mlock 尝试；`STRATA_PLE_AUTO_RAM=0` 关掉策略，显式的 `--ple-io` 总是获胜）。
  行是一个 26.8 GiB 表里的随机读取，所以这是这张卡上回本了的唯一一个提示词杠杆。在 p620 上测量（R9700
  32 GB、IQ3_S、引擎 0.1.51、24576 个专家对中 13207 个驻留）：8K 提示词直接读取 2045 tok/s、`mmap` 2276、
  **表在 RAM 里 2506（+22.5%）**；32K 提示词 2522 对 2754（+9.2%）。decode 不变、回答 md5 相同；项目的
  `ple_reader_selftest` 证明映射的行与直接的字节相同。表是 26.8 GiB（320,001,536 行、每行 90 B），所以一次
  启动读它一遍：在文件缓存里时约 3 s、冷磁盘上至多一分钟，且引擎运行时它需要那块 RAM。
- **Decode：gfx12 上 miss split 自 0.15 起（0.2.7）。**`--pcie-frac` 决定缺失的专家行有多少经 PCIe 取回、
  多少由 CPU 池计算。x16 份额（0.55）是在链路为便宜一侧的机器上测的；在有空闲 CPU 核心的 R9700 上是池：
  IQ3_S、3 个轮换对、PLE 直接、**8K decode 86.1 -> 94.6 tok/s 于 0.15（+9.9%）、32K 67.2 -> 84.4
  （+25.6%）**、64K 69.1 -> 72.3（+4.7%），提示词速度不变。`terminal/serve/server.py` 下短聊天 decode
  84.4 -> 93.2（+10.4%）。CPU 通道对缺失专家的 FP32 行舍入方式与 GPU 通道不同，所以这改变比特：0.0 对 0.55
  的首 token KL 平均 **0.0013**（中位 0.0011、最大 0.0047、12 个提示词中 12 个 top-1 相同），低于引擎自己的
  实现噪声尺度。因此 gfx12 native 包**从** 0.15 **开始**（`STRATA_PCIE_FRAC_DEFAULT=old` 恢复 0.55；显式的
  `--pcie-frac` 总是获胜）；CUDA 与 gfx11 部分保留自己测过的值。这与 CUDA 计划里 pcie-frac 默认在 3060 与
  P100 上是错的属同一类发现。
- **未验证：**9070 XT 上的回答质量基准与超过 16K 的上下文。

> **Measured on:** Radeon AI PRO R9700 32 GB 与 RX 9070 XT 16 GB（gfx1201）、Ryzen 9 3900X、47 GB RAM、
> Ubuntu 24.04（KVM/VFIO 客户机）、系统 ROCm 7.14、无 hipBLASLt 表、引擎 0.1.30、Coder IQ1_M、
> `--expert-cache auto --prefill auto --spec 4 --spec-min-p 0.5`、MTP、`--kv int8`、32K 上下文、128 个贪婪
> token。

| 卡 | 专家缓存 | 4K 提示词 | 4K decode | 16K 提示词 | 16K decode |
| --- | --- | ---: | ---: | ---: | ---: |
| R9700 32 GB | 12,288 槽位 | 982 tok/s | 45.5 tok/s | 1,402 tok/s | 48.3 tok/s |
| RX 9070 XT 16 GB | 4,931 槽位 | 782 tok/s | 30.8 tok/s | 1,235 tok/s | 35.4 tok/s |

后来的引擎更快；R9700 来自 WMMA 注意力、融合专家与路由内核的收益见
[History](#history--older-measurements)。

## 集成 GPU (mini PC)

在共享电脑内存的 Radeon 上（Radeon 780M / 760M gfx1103、890M / 880M gfx1150、Strix Halo gfx1151），下面的
矩阵核心提示词集在 Radeon 780M（gfx1103、Linux）上默认开启、在其他卡上选择性开启，因为它改变比特且只有
780M 被测量过。引擎从设备自己的 "integrated" flag 与架构挑选这个集合。独显永远得不到它，iGPU 旁边还带一块
独显的电脑也得不到。引擎在启动时打印一行，指名它设了什么。

| 开关 | 作用 |
| --- | --- |
| `STRATA_HIP_WMMA=1` | 矩阵核心上的提示词注意力（需要 `--kv int8`） |
| `STRATA_PF_GEMM=1` | 提示词的 FP16 投影用 128 x 256 WMMA GEMM |
| `STRATA_PA_FAST=1` | 单 FP16 q 与 p 的提示词注意力 |
| `STRATA_SELECT_WMMA=1` | 矩阵核心上的块打分器 |
| `STRATA_HC_UPMIX=1` | 带其尾声的 hyper-connection up 投影 |

`STRATA_IGPU_PROMPT_SET=0` 关掉整个集合，`=1` 在不是默认的地方打开它。每个开关以自己的 `=0` 为关闭开关。
`STRATA_IGPU_DEFAULTS=0` 无论其他设置如何都关掉这个集合。同样的代码在 Windows 上适用，但没有在那里测过。
Strix Halo 有单独的速度开关（[STRIX_HALO.md](STRIX_HALO.md)）。

> **Measured on:** Radeon 780M（Ryzen 7 255）、Q2_0、`--kv int8`、4K 提示词、引擎版本未记录、每项一次运行。

| 设置 | 提示词 | Decode |
| --- | ---: | ---: |
| 不带开关 | 109.5 tok/s | 16.6 tok/s |
| 前四个 | 214.7 tok/s（+96%） | 17-19 tok/s（噪声） |
| 全部五个 | 233 tok/s（+111%） | 相同 |

一次带 6 个交替配对的重复给出 1K 提示词 x1.60、4K x2.03、decode x0.999、相同的贪婪 ids。这些开关的舍入与
旧路径不同；一块带相同内核的 R9700 上 teacher-forced KL 为 0.0003 到 0.0014。

**780M 在一些固件上重置它的 GPU。**在当前的 Ubuntu 固件（gc 11.0.1 MES）上，当内核在带屏障的内核运行时
逐出进程的 GPU 队列，可能跟着一次 GPU 重置（[RADEON_780M.md](RADEON_780M.md)）。提示词集不是它的
原因。`STRATA_ARENA_PIN_GIB=none` 缩短了逐出时间但没有阻止重置、还花掉 1-4% 速度，所以它不是默认。更新的
`linux-firmware` 是可能的治愈，且是一次主机改动。

## 社区验证过的卡

由其拥有者运行，不在维护者的机器上。设置像接受 gfx1100 与 gfx1201 一样接受它们。`terminal/tools/hip`
随附 gfx1200（`100202`）与 gfx1101（`100401`、hipBLASLt 1.4.1）的 hipBLASLt 表；其他 hipBLASLt 版本
没有（用[调优表](#调优表)做一份并比较提示词速度）。

> **Measured on:** 每行的机器、Coder IQ1_M、MTP、拥有者调优的表。

| 卡 | 机器 | 结果 |
| --- | --- | --- |
| gfx1101、RX 7800 XT 16 GB（#254） | Ryzen 9 5950X、121 GiB RAM、hipBLASLt 1.4.1、引擎 0.1.29、64K 上下文 | 提示词 4K-9K 为 898-953 tok/s、decode 38-44 tok/s |
| gfx1200、RX 9060 XT 16 GB（#256） | Ryzen 9 7950X、64 GiB RAM、ROCm 7.2、hipBLASLt 1.2.2、引擎 0.1.29 | 2,374-token 提示词 540 tok/s、decode 27.1 tok/s；65K 提示词 748-753 tok/s；130K 提示词 725 tok/s；同一张卡上的 llama.cpp HIP：decode 20 tok/s、提示词 450 |
| gfx1102、RX 7600 XT 16 GB（#942） | i7-13700K、64 GB、Swift IQ3_XXS、至多 51K 上下文的 146 个请求 | decode 约 43 tok/s、提示词 250-300 tok/s；设置接受它、未验证 |

随附的 gfx1200 表（`gfx1200-hipblaslt-100202.txt`）对照 plain hipBLAS，引擎 0.1.31，每项两次运行：

| 提示词 | 带表 | plain hipBLAS | 收益 |
| --- | --- | --- | --- |
| 2,374 token | 597-599 tok/s | 396-398 tok/s | 1.50x |
| 65,045 token | 754-757 tok/s | 380 tok/s | 1.99x |
| 130,091 token | 719 tok/s | 363-370 tok/s | 1.98x |

## RDNA2 (gfx1030)

**发行版的 rocBLAS 只有通用 RX 6000 内核。**Fedora 45 的 rocBLAS 10.2 只为通用目标 `gfx10-3-generic` 提供
gfx1030..1036 内核，并按卡的名字找文件（`*gfx1030*`）。它一个也找不到，对着它构建的引擎在第一个提示词处停下、
报 `prefill gemm: cublasGemmEx: cuBLAS status 6`，前面是一行 `rocBLAS warning: No paths matched ... gfx1030`。
服务器绕开了它：建一个链接文件夹，让通用文件也以卡的名字应答（在 `~/.cache/strata/rocblas-generic`），并把
`ROCBLAS_TENSILE_LIBPATH` 指向它，启动时会说明这一点。你自己设置的 `ROCBLAS_TENSILE_LIBPATH` 会被保留。发布包
自带 rocBLAS、不受影响。在一块 RX 6900 XT 上测得（HIP 0.1.78、2026-12-09）：带链接经服务器 4K 提示词
478 tok/s、16K 509 tok/s。

RX 6800 / 6800 XT / 6900 XT / 6950 XT 运行相同的内核：wave32、每工作组 64 KiB LDS。RDNA2 没有
`v_dot4_i32_iu8`，所以 `dp4a` 用 plain 有符号 `v_dot4_i32_i8`（`__builtin_amdgcn_sdot4`）。没有 WMMA；QSA
打分器取有序的 FP32 退回。CMake 把 gfx1030 列为未验证。`rx6000` 与 `rdna2` 包已构建、没在真实 RX 6000 卡上
测过；这里的数字来自社区机器与源码构建的引擎。请在 RX 6000 卡上报告一次运行，附 `strata-<model>.log` 的
结尾。

hipBLASLt 不带 gfx1030 内核，所以没有 hipBLASLt 表、跑 plain hipBLAS 路径。gfx1030 上的 rocBLAS 只为
FP16-in / FP16-out GEMM 有调优内核；提示词路径的 FP16-in / FP32-out 与 BF16 乘积运行慢约 6.6 倍的通用内核。
下面的开关针对这一点。全部是选择性开启的，没有一个与默认逐位相同。

| 开关 | 效果 |
| --- | --- |
| `STRATA_HIP_PROMPT_F16=1` | 16-bit 提示词 GEMM 以 FP16 进、FP16 出运行。Linux 下的 Radeon 780M（gfx1103）与 RX 6000 卡（gfx1030 / gfx1031 / gfx1032，自 0.2.16）默认开启；`=0` 在那里关掉；每张其他卡需要 `=1`。RX 6700 XT、IQ2_XS、16 个 2K 提示词、对照精确的 FP32 乘积：KL 0.00549 对旧路径的 0.00621，提示词快 11-14%；8K 提示词未测量。Windows 未被我们测量（社区在 RX 6800 / 6900 XT 上的运行用了 `=1`）。Radeon 780M、Q2_0，300 / 1,000 / 2,048 / 8,192 token 提示词 x1.11 / x1.15 / x1.19 / x1.25（带 `STRATA_PF_FUSED=1` 时 x1.11 / x1.15 / x1.63 / x1.45）；对照 FP16 路径的强制 token KL 0.00593 对 MMQ 的 0.00543（24 个提示词、各 64 token、比值 1.09、95% CI 0.97 到 1.23）。在 Radeon AI PRO R9700（gfx1201）上稠密 GEMM 带它更慢（x0.70 到 x0.72），所以在那里它保持选择性开启。`STRATA_F16_RANGE=1` 按提示词打印进入或离开 FP16 的最大值（FP16 止于 65504）；`STRATA_DBG_NAN=1` 计数非有限的 FP16 输出。检查：[2026-10-04-rdna2-fp16-prompt](../docs/bench-results/2026-10-04-rdna2-fp16-prompt/README.md)。 |
| `STRATA_RDNA2_SGEMM=1` | 把两个 GEMM 输入加宽到 FP32（精确）并运行 SGEMM，没有 65504 限制。`=all` 在任何 AMD 卡上强制开启。带 `STRATA_HIP_PROMPT_F16=1` 时 FP16 路径先跑、SGEMM 接它剩下的乘积。比 FP16 路径慢。 |
| `STRATA_ROCBLAS_TUNING=<文件或目录>` | FP16 路径的 rocBLAS 解表；当存在架构的表时设置把引擎指向该目录。日志说 `rocBLAS tuning enabled (... rows ...)` 或为什么没有。见 [rocBLAS 表](#rocblas-表-gfx103x)。 |
| `STRATA_SELECT_SIMT=1` | QSA 块分数用 FP32 tiled 打分器而不是 warp 内核；帮助长提示词（128K：+7.4%）。不与 warp 内核逐位相同。[数据](../docs/bench-results/2026-10-07-rdna2-qsa-select-simt/README.md)。 |
| `STRATA_HC_PERSIST=1` | 验证器的 hyper-connection 读取作为单个持久内核（HIP、wave32）。在 2x RX 6900 XT 上测量：每验证窗口 -2.8% 到 -4.2% ms。gfx11 与 gfx12 上不提供。gfx103x 上为测量选择性开启。[数据](../docs/bench-results/2026-10-12-hc-persist-gfx1030/README.md)。 |
| `STRATA_FILE_CACHE_OLD_RULE` | gfx906 保留旧的文件层缓存规则；`=1` 在任何 Linux 构建上强制它，`=0` 当前的 |

**Decode：miss split 默认跟随 CPU 池（PcieAuto）（#4007）。**启动份额只看链路（x8 PCIe 4 卡上 0.35-0.39、
x16 上 0.55），CPU 池快时这太高。在独显 gfx103x 卡上，份额现在在最早的 decode 窗口里按池每缺失专家的时间
细化，与 gfx12 和 CUDA 一样。引擎 0.1.59（发布 0.2.13），未设 对 `STRATA_PCIE_FRAC_DEFAULT=auto`，各十个
交替配对，每次运行提示词速度不变：

| 机器 | 份额 | 4K decode | 32K decode |
| --- | --- | ---: | ---: |
| RX 6900 XT、Windows 11、i9-10900K、PCIe 4.0 x8 探测 12.6 GB/s | 0.35 -> 0.20（一次启动 0.25） | 38.0 -> 43.8（**+15.1%**、10/10） | 39.0 -> 44.1（**+13.3%**、10/10） |
| RX 6900 XT、Linux、Ryzen 5 5600X、PCIe 4.0 x8 探测 14.1 GB/s | 0.39 -> 0.25 | 45.0 -> 47.1（**+4.9%**、10/10） | 47.7 -> 48.1（**+1.0%**、10/10） |
| RX 6700 XT（gfx1031）、Linux、Ryzen 7 5800X、x16 探测 28.1 GB/s（[#4007](https://github.com/Niko1221/Strata/issues/4007#issuecomment-6879926995)） | 0.55 -> 0.35 | 41.6 -> 44.0（**+4.9%**、9/10） | 42.7 -> 44.0（**+3.4%**、10/10） |
| RX 6700 XT（gfx1031）、Linux、探测 2.8 GB/s（维护者、引擎 0.1.61、3 对、[详情](../docs/bench-results/2026-11-14-rdna2-pcie-auto/README.md#maintainers-check-on-an-rx-6700-xt-2026-11-16)） | 0.08、无变化 | 19.44 -> 19.41（-0.2%、1/3） | 未运行 |

Windows 收益最大，因为那里每次 GPU 提交成本更高，把缺失专家移到 CPU 池更划算。`STRATA_PCIE_FRAC_DEFAULT=old`
保留启动份额，显式的 `--pcie-frac` 总是获胜，集成 gfx103x（gfx1035 / gfx1036）与 `STRATA_DEFAULTS=026`
保留旧行为。与 gfx12 上一样，CPU 通道对缺失专家的行舍入方式与 GPU 通道不同，所以输出在最后的比特上变化。
数据：[2026-11-14-rdna2-pcie-auto](../docs/bench-results/2026-11-14-rdna2-pcie-auto/README.md)。

在 16 GB 卡上保留 `--pcie-frac` 与 `--adapt-every` 的默认值；
[AMD_HIP_PERFORMANCE.md](AMD_HIP_PERFORMANCE.md) 里的 7900 XTX 值在 RX 6900 XT 上花掉 8.6 与 13.6
tok/s。

> **Measured on:** RX 6900 XT 16 GB（gfx1030）、i7-13700KF、63 GB RAM、NixOS、ROCm 7.2.3、引擎 0.1.30、
> Swift 1.5 IQ3_XXS、`--context 131072 --kv-resident 32768 --adapt-every 1 --vram-reserve-mib 1024`、15 个
> CPU 池 worker（每个物理核一个，宿主线程除外）。

| 负载 | 结果 |
| --- | --- |
| Decode、200 个贪婪 token | 38-42 tok/s（8 worker：36；24 worker：27） |
| Prefill、2,000-token 提示词 | 246 tok/s |
| Prefill、auto 8,192-token 块（8K 与 16K 提示词） | 330-339 tok/s |
| 16K prefill 之后的 decode | 45.5 tok/s |

16 GB 卡在 16K 上下文放 6,310 个专家槽位、131,072 时 5,247。

<a id="community-and-older-card-notes"></a>
其他 gfx103x 与 RDNA2 相邻的卡（社区报告）：

| 卡 | 报告 |
| --- | --- |
| gfx1031、RX 6700 XT 12 GB（#524、#1027） | 设置认识它（`gfx103X-all` wheels、未验证）。ROCm 7.2.4 上的 IQ2_XS：decode 30-32 tok/s、提示词约 300 tok/s、6 个大海捞针 6 中。`build_windows.bat` 的默认列表包含它。 |
| RX 6800M 12 GB、Windows、自建（#915、#1078） | Q2_0：decode 9-27 tok/s、提示词 50-114 tok/s；31 GB RAM 下专家从磁盘流式读取 |
| gfx1030、Radeon Pro V620 32 GB、Windows 11 | Windows 称它 "AMD Radeon Pro V620"，没有名字规则映射它；设置与 Control 把它的 PCI id 0x73A1 读作 gfx1030。Ryzen 7 7840HS、62 GB RAM、驱动 32.0.12033.5037、卡挂在 2.8 GB/s 的主机到设备链路上（引擎的 PCIe 探测）。GSQ-RCO IQ2_XS、`--max-context 262144 --kv k8v4 --kv-resident 32768`、MTP 带 `--spec 4 --spec-min-p 0.5`、`--conversation-cache-mib 23000`、一个速度投影控制向量（`--cvec-mode project`）。引擎 0.1.41：decode 47-60 tok/s、43K-118K token 提示词 308-324 tok/s。引擎 0.1.44.1：decode 39-55 tok/s；20K-token 提示词 395 tok/s；带 `STRATA_HIP_PROMPT_F16=1` 时 44K 与 46K token 提示词 650 与 534 tok/s。从服务器日志读取、不是基准运行 |
| gfx1032、RX 6600 / 6600 XT / 6650 XT（#1375） | 未验证。在 0.2.16 起的现成 RX 6000 引擎里（构建过、没在真实 RX 6600 上测过）。一块 RX 6650 XT 8 GB（Fedora、ROCm 7.1.1）为 gfx1032 构建引擎并端到端服务了一个模型；没有 parity 或 KL 运行。在 Windows 下作为 RX 6800 的 helper 专家 GPU 运行过（[SECOND_GPU.md](SECOND_GPU.md)）：decode 比 6800 单独高 +8-18%。 |
| gfx1150、Radeon 890M（#1217） | 作为未验证目标构建并运行。MINISFORUM N5 PRO、96 GB、TheRock ROCm 7.14.1、IQ3_XXS：plain hipBLAS 上 decode 15-19 tok/s、提示词 125-130 tok/s，带 `gfx1150-hipblaslt-100401.txt` 快 1.5-1.7x。设置不为它安装：用 `-DCMAKE_HIP_ARCHITECTURES=gfx1150` 构建并把 `STRATA_HIPBLASLT_TUNING` 指向该表。[报告](../docs/bench-results/2026-10-07-community-gfx1150/README.md)。 |
| gfx1152、Radeon 860M / 840M（#1625） | 作为未验证目标构建并运行；设置为它安装（与 gfx1151 相同的 RDNA 3.5 内核；引擎为 `gfx1152` 编译，wave32 16x16x16 WMMA 片段是 gfx11 形式，在一块 Ryzen AI 5 340 的 Radeon 840M 上用 AMD 的 ROCm 10.2 apt 包核对过，2026 年 12 月）。还没有模型运行报告 |

在 Windows 上，设置的现成引擎让 RX 6800 在 780M iGPU 旁边运行（HIP 把 RX 6800 编号为 1）。

## RX 7900 XT、Navi 22 卡、RX 6800、RX 6800 XT 与 RX 6900 XT：选择性开启的 `STRATA_RDNA23` 路径

`STRATA_RDNA23=1` 打开一组在 RX 7900 XT（gfx1100）与 RX 6700 XT（gfx1031）、配 Zen 5 主机（AVX-512）上
测量的速度改动。它默认关闭；未设或 `0` 时引擎像没有它一样运行。它适用于 RX 7900 XT（gfx1100）、三张桌面
Navi 22 卡（gfx1031 上的 RX 6700 XT、RX 6750 XT 与 RX 6700），以及 RX 6800、RX 6800 XT 与 RX 6900 XT
（gfx1030，[RX 6800 XT](#rx-6800-xt-gfx1030)、[RX 6800](#rx-6800-gfx1030)），它们走 RX 6700 XT 的 RDNA2 路径：卡必须
自报 "RX 7900 XT"、"RX 6700 XT"、"RX 6750 XT"、"RX 6700"、"RX 6800"、"RX 6800 XT" 或 "RX 6900 XT"
（XTX 或带相同 PCI ID 的笔记本芯片被拒绝；只有当驱动不报告型号名时才看 PCI ID）。两块 RX 6900 XT
（gfx1030、80 CUs / 40 WGPs、16 GB）、层分割、配 Zen 3 主机（AVX2）：Qwen4-35B-A3B UD-IQ4_XS 提示词读取
在 32K 时 +50% 到 4K 时 +104%（对默认路径），decode +1 到 +6%（[详情](../docs/bench-results/2026-12-16-rdna23-rx-6900-xt/README.md)）。
任何其他卡、包括 NVIDIA，打印一行拒绝并运行默认路径。Qwen4-35B-A3B GGUF 构建上，launcher 在匹配的
RDNA2/3 卡上自动设 `STRATA_RDNA23=1` + `STRATA_RDNA23_EXACT=1`（RX 7900 XTX 上还有 `STRATA_XTX_Q4=1`），
除非被覆盖。AVX-512 专家行只在带 AVX-512 的 CPU 上运行；AVX2 CPU 为这些保留默认代码。开关在 Navi 22 卡上武装的 `strata` CPU 提示词份额
（下面的 `STRATA_RDNA23_NO_PF_SHARE`）在 AVX2 CPU 上也运行，用 AVX2 专家内核。在一块配 Ryzen 7 5700X3D
（AVX2）的 RX 6700 上，它算出了一次 80K 与一次 128K 提示词约一半的未命中专家，把它们提示词时间削掉
10% 与 22%（n-gram 读取除外）；EXACT 下一个也不计算。

它在最后的比特上改变回答。`STRATA_RDNA23_EXACT=1`（配 `STRATA_RDNA23=1`）保留意在给出与默认内核相同比特的
部分、关掉有损的部分：`strata` 上自适应专家重叠（`STRATA_ADAPT_OVERLAP` / `_RESIDENT`）不打开，
drafter 的缩减词表关闭。EXACT 意味着相同的贪婪
回答、golden test 的 top-1 与 KL 在其带内，不是逐比特。仍与关闭开关的路径不同的东西：

- `strata` CPU 提示词份额（AVX-512 专家行）在 GPU 专家用 GPU 的 `__expf` 处使用 C 库的 `expf`，所以一个
  SiLU 可能在最后的比特上不同；
- 这些 RDNA23 默认值被认为给出相同比特，但不受 EXACT 门控、还没有恒等门槛：`STRATA_FUSE_HITS`、
  `STRATA_ONE_TOKEN_COMMIT`、`STRATA_QFUSE_HC`、`STRATA_I8_DEFER`、`STRATA_GU_NT512`、`STRATA_PF_SHARE_OWN`、
  `STRATA_KQ_SPLIT`，以及 K-量化的 tile-8 int8 内核。

其他开关只在 `STRATA_RDNA23=1` 接下这张卡时生效（旧的独立 `strata-q4-lite` 引擎开关在 `0.2.45` 退役）：

| 开关 | 引擎 | `STRATA_RDNA23=1` 下的默认 | 效果 |
| --- | --- | --- | --- |
| `STRATA_RDNA23_NO_PF_SHARE=1` | strata | Navi 22 卡上 CPU 提示词份额已武装 | 提示词专家没有 CPU 份额 |
| `STRATA_RDNA23_FORCE_7900_SHARE=1` | strata | 关 | 在 7900 XT 上也武装那个 CPU 份额 |
| `STRATA_RDNA23_NO_I8_CPU=1` | strata | 开 | CPU 提示词份额里没有 int8 CPU 专家对（EXACT 下它们只为 1,536 token 或更大的块运行） |
| `STRATA_RDNA23_KEEP_PCIE=1` | strata | 未给时 `--pcie-frac 0` | 保留默认 `--pcie-frac`（缺失专家可能经 PCIe 在 GPU 上运行）；EXACT 也保留它 |
| `STRATA_VERIFY_DEVICE_HITS=1` | strata | Qwen4 的 RX 7900 XT 上开（单 GPU、无 `--batch`、`--pcie-frac 0`），否则 0；EXACT 下关 | 卡自己规划它自己的专家的命中，于是一个窗口不必等主机的规划。需要 `--pcie-frac 0`；设 0 回到原样 |
| `STRATA_RDNA23_SPEC=N` | strata | `--spec` | 带 `--mtp` 的草稿长度（2 到验证宽度） |
| `STRATA_RDNA23_MTP_SUB=1` | strata | 开，EXACT 下关 | EXACT 下也接受 drafter 的缩减词表 |
| `STRATA_RDNA23_NO_MTP_SUB=1` | strata | 开 | 没有缩减的 drafter 词表 |
| `STRATA_RDNA23_PLE_QD=N` | strata | 未给 `--ple-inflight` 时 256 | 在飞行中的 n-gram 表读取（1 到 1024） |

`STRATA_KQ512_MIN` 也随之改变（AVX-512 CPU 专家行的 token 下限是 1 而不是 8）。

### RX 6800 XT (gfx1030)

RX 6800 XT（Navi 21：72 CUs，HIP 在 Windows 上数作 36，16 GB）走 RX 6700 XT 的路径：守卫给它相同的卡值，
所以引擎的行里仍写 RX 6700 XT。它的 PCI ID（0x73BF）也是 RX 6800 与 RX 6900 XT 的；名字与单元数把它们
区分开（统一 `strata` 二进制里的 `rdna23_opt.hpp`）。

在一块 RX 6800 XT 上测量，Windows 11、Ryzen 7 5700X（AVX2：AVX-512 部分保持关闭）、PCIe 4.0 x16、32 GB DDR4；
引擎 0.1.76 hip-rdna2（`strata`、守卫按上面的规则打了补丁）、Qwen4-35B-A3B GSQ-RCO IQ3_XXS、
`--kv int8 --max-context 29696 --vram-reserve-mib 1280 --expert-cache auto`、MTP `--spec 3`，10,240 个专家中
约 8,650 个在显存里。每次启动：温度 0.6 下九个 512-token 回答、三个 7,301-token 提示词、四个 256-token 贪婪
回答；启动交替进行、取启动的均值：

| 运行配置 `env` | 启动次数 | Decode、采样（tok/s） | 提示词、7.3K token（tok/s） | Decode、贪婪（tok/s） |
| --- | --- | --- | --- | --- |
| none | 8 | 119.9 (108.9-125.7) | 1,126 (1,091-1,159) | 105.0 (93.8-114.7) |
| `STRATA_RDNA23=1` | 7 | 124.8 (118.7-130.0) | 1,241 (1,200-1,273) | 102.2 (95.3-114.1) |
| `STRATA_RDNA23=1 STRATA_RDNA23_EXACT=1` | 6 | 130.9 (125.0-137.8) | 1,084 (1,060-1,121) | 110.5 (98.6-125.7) |

在这台 AVX2 主机上两个设置互相交易：`STRATA_RDNA23=1` 读提示词快 10%（对启动均值的精确置换检验，
p < 0.001），而它的 decode 增益（+4%，p = 0.10）没有确立；带 `STRATA_RDNA23_EXACT=1` 时 decode 快 9%
（p = 0.003）、提示词慢 4%（p = 0.01）。EXACT 下引擎保留默认专家放置（与没有开关时相同的常驻对与 pinned
范围），所以 decode 增益来自内核；没有 EXACT 时放置改变（`--pcie-frac 0`、CPU 份额），提示词增益与
decode 代价就来自那里。`STRATA_RDNA23_KEEP_PCIE=1`（1 次启动）与配它的 `STRATA_RDNA23_NO_MTP_SUB=1`
（2 次启动）没有改变这幅图景。贪婪回答在未经改动引擎的两次启动之间就已经不同（从第 25 个字符起），
所以它们不能表明这条路径是否改变回答；它们读起来相同。没有启动失败、也没有打印拒绝行。

### RX 6800 (gfx1030)

RX 6800（Navi 21：60 CUs，HIP 在 Linux 上数作 30，16 GB）走相同的路径，引擎的行里这里也写 RX 6700 XT。
在一块卡上测量，Linux、ROCm 10.2、Ryzen 9 5950X（AVX2：AVX-512 部分保持关闭）、PCIe 4.0 x16、
128 GB DDR4-3200；Qwen4-35B-A3B UD-IQ4_XS、`--max-context 65536 --kv int8 --kv-resident 32768 --spec 2
--expert-cache auto --prefill 4096`、无草稿模型。四轮交替顺序、每次运行全新启动、每个提示词后 400 个贪婪
token、tok/s 中位数：

| 运行配置 `env` | 提示词 1.1K / 8.5K / 31.6K token | 其后的 Decode |
| --- | --- | --- |
| none | 604 / 1,064 / 1,120 | 71.1 / 71.6 / 71.6 |
| `STRATA_RDNA23=1` | 1,318 / 1,780 / 1,857 | 76.9 / 77.7 / 73.7 |
| `STRATA_RDNA23=1 STRATA_RDNA23_NO_PF_SHARE=1 STRATA_VERIFY_ASYNC_LAUNCH=0` | 1,241 / 1,806 / 1,811 | 79.6 / 82.0 / 78.0 |

CPU 提示词份额开着时，两次启动在 8 个长提示词中的 8 个上给了不同的贪婪文本。`STRATA_RDNA23_NO_PF_SHARE=1`
使两次启动在 8 个中的 8 个上给相同文本。这条路径的回答措辞仍与默认路径不同。三行都答对了 60 个检索问答
中的 60 个（8K 与 16K token）。

## RX 7900 XTX: the opt-in `STRATA_XTX_Q4` path

`STRATA_XTX_Q4=1` 在 RX 7900 XTX 上打开 HIP q4_lite 构建（`include/strata/core/q4_opt.hpp`）的
Qwen4-35B-A3B Q4_OPT 路径：其中有融合的 256 x 8 路由器 + 全常驻专家计划，它在 wave32 HIP 上通过
`hip_compat` 对 `__match_any_sync` 的 ballot 仿真运行。它默认关闭；未设时引擎像没有它一样运行，
且 `STRATA_Q4_OPT=0` 仍关掉每个 Q4_OPT 路径。它只在所有可见 HIP 设备都是 RX 7900 XTX（gfx1100、
96 CUs、24 GiB、独显）时适用：任何其他卡、或 strata 可见另一块 GPU 的机器，打印一行拒绝并运行默认路径。

像 CUDA Q4_OPT 构建一样它在最后的比特上改变回答：logits 上的路由器挑出与完整 softmax 相同的专家，
但它的权重在其 fp32 舍入范围内，所以贪婪文本可能在若干 token 后发散。

## gfx906 (Instinct MI50 / MI60, Radeon VII): wave64, built from source

gfx906 是 wave64，没有 WMMA、没有打包字节算术，所以 wave32 后端拒绝它。一个单独的选择性开启构建经一个小
兼容层（`include/strata/platform/hip_compat/`）把 CUDA 源码编译为 HIP，把一个 CUDA warp 映射到 64-lane
wavefront 的一个逻辑半部。设置不构建它：手工构建并带一份配置运行 `terminal/serve/server.py`，与任何其他
卡一样。

gfx906 构建是社区测过的：维护者没有 gfx906 卡，这里的引擎只被检查过能为 gfx906 编译、仅此而已。注意力开关
`STRATA_GFX906_ATTN_QUERY_SWIZZLE=1` 与 `STRATA_GFX906_ATTN_REDUCE12=1` 默认关闭、只编译进这个构建。这个
构建看到的 wave32 卡在启动时被拒绝。Qwen3.6 家族不是这个构建的一部分；`strata --families` 列出二进制能跑
什么。请报告它在你的卡上怎么运行。

**ROCm。**AMD 当前的 ROCm 发布不再带 gfx906 库。构建用了社区镜像
[`mixa3607/rocm-gfx906:7.14-complete`](https://hub.docker.com/r/mixa3607/rocm-gfx906)（rocBLAS/hipBLAS 带
gfx906 内核）里的 HIP 7.14，配内核的 amdgpu 驱动。不使用 hipBLASLt。

```sh
# inside the image, with this checkout at /src
apt-get update && apt-get install -y cmake ninja-build git python3 build-essential
cmake -S engine -B build-906 -G Ninja -DSTRATA_HIP_GFX906=ON -DCMAKE_HIP_ARCHITECTURES=gfx906 \
  -DCMAKE_C_COMPILER=/opt/rocm/llvm/bin/clang -DCMAKE_CXX_COMPILER=/opt/rocm/llvm/bin/clang++
ninja -C build-906 strata
```

`STRATA_HIP_GFX906` 打开 CUDA 目标并拒绝 `STRATA_ENABLE_HIP`（一次一个 HIP 构建）。用
`--device=/dev/kfd --device=/dev/dri --group-add video --ipc=host --ulimit memlock=-1` 运行容器；在一些板子上
需要 `HSA_OVERRIDE_GFX_VERSION=9.0.6` 运行时才接受这张卡。

**与 CUDA 构建不同之处**（每个 A/B 开关恢复 CUDA 布局，且已对照它逐位检查）：

| | gfx906 | 开关 |
| --- | --- | --- |
| 分组 native 专家 | 模式 7：符号为 `dp4a(g ^ m, u) - dp4a(m, u)`，网格与激活在 LDS。仅 IQ 格式（K-量化 / Q5_1 / Q8_0 专家取 CUDA 布局）。 | `STRATA_EXP_MODE=2` |
| MMVQ | 每行一个 wavefront、64-lane 蝶形、无 LDS | `STRATA_MMVQ_WAVE=0` |
| 路由 top-10 | 一个 wavefront、寄存器 argmax | 无 |
| 验证窗口路由 | 窗口的 token 在一个多列 BF16 投影与一个 top-k 里 | `STRATA_ROUTE_PER_TOKEN=1` |
| Hyper-connection 读取 | norm 加载在飞行中、`up` 每行 8 lane | `STRATA_GR_FAST=0` |
| `gr_down_multi`、选择性开启 | 沿 K 拆分、每窗口约 3%；求和顺序不同 | `STRATA_GR_SPLIT=1` |
| IQ4 表查找 | llama.cpp 的 `v_perm_b32` 序列 | 无 |
| QSA 提示词注意力 | FP32 内核 | 无 |

**16 GB 卡：部分驻留。** 40 层的 Qwen4-35B-A3B 包装不进 16 GB 卡，所以专家缓存只放得下部分对、
提示词路径借出缓存槽位（上面的 lend-coverage 行：`FileExpertSource: N of M of the prompt path's lendable
slots keep their experts in RAM too`）。在一块 MI50 16 GB 上测量（ROCm 7.14、引擎 0.1.94、
Qwen4-35B-A3B GSQ-RCO Q4_K_S、`--expert-cache 10240`、`--kv int8 --kv-resident 4096`、`--spec 6`、
11.32 GiB 的 7,363 个缓存槽位）：

- **`--pcie-frac 0`**：每个未命中专家都由 CPU 池计算、没有一个经 PCIe 取回。短提示词解码
  89.5 -> 92.1 tok/s（运行 1 / 2：89.5 / 89.5 对 91.0 / 93.1）、8K-token 提示词 1,076 -> 1,141 tok/s、
  解码命中率不变（99.5 %）。这里卡的 PCIe 链路是慢的一侧；原生包默认（0.55）把大多数未命中
  花在 CPU 池更快做完的副本上。
- **`--prefill` 与 RAM 借出预算**：一个 4096-token 提示词块借出 1,028 个缓存槽位，16 GB-RAM
  主机上 RAM 预算覆盖其中 1,011 个（排过名的专家之后 6.03 GiB 预算）：启动行
  `WARNING: 17 of 1028 lendable slots (2%) will read their experts from the pack during a long prompt`
  说的就是这个。在 `--prefill 3584` 时借出区是 943 个槽位、全部放得下。为自动 RAM 副本腾出
  空闲 RAM，或调低 `--prefill`，直到该行读作 N of N。
- **`--vram-reserve-mib`**：请求开始行 `... MiB of the card's memory are free at the start of this
  request` 在低于 512 MiB 时警告（驱动可能把 GPU 内存移到系统 RAM，解码随后可能跌到每秒几个
  token）。带 `--vram-reserve-mib 640` 时该行在 45 MiB 空闲时出现；解码下跌就提高保留或调低
  `--max-context`。

**两张卡：试 `--pipeline-windows 2`（gfx906 上默认关）。**第一张卡在第二张还在验证当前窗口时启动下一个验证
窗口（[MULTI_GPU.md](MULTI_GPU.md)）。带上显式的 `--layer-split` 时加 `--trim-stage-weights`。配置里：
`"args": [ ..., "--pipeline-windows", "2", "--trim-stage-weights" ]`。`--pipeline-windows 0` 是 plain 循环。
`--batch` 对单个交互式用户没有帮助。还没有人在 gfx906 上把 token 与串行循环比较过。

> **Measured on:** 2x Instinct MI50 16 GB、Ryzen 7 5700X、64 GB DDR4-3600、ROCm 7.14（社区镜像）、引擎
> 0.1.43.1、原版 IQ3_XXS、131,072 上下文、`--layer-split 27 --spec 3 --kv int8 --kv-resident 32768`、7 次
> 运行的中位数、1.6K-token 提示词、128 个贪婪 token（#3173）。一台机器、一个模型。

| 设置 | Decode | 提示词 |
| --- | ---: | ---: |
| 不带流水线 | 49.2 tok/s | 353 tok/s |
| `--pipeline-windows 2` | 66.9 tok/s（+36%） | 353 tok/s |
| 加 `--trim-stage-weights` | +2% | 371 tok/s |

gfx906 上没做的：设置检测与自动构建、Windows、镜像（`--vision`）、MI60 与 Radeon VII（相同 ISA、未运行）、
单卡运行。其他测量在 [History](#history--older-measurements) 下。

## 调优表

一个 hipBLASLt 表持有的解 id 只对一种 GPU 架构与一个 hipBLASLt 版本有效，所以它是在卡上用引擎运行的 ROCm
调优的。为另一张卡或版本调优随附的 gfx1100 表的行（几分钟）：

```sh
cmake --build build-hip --target tune_hipblaslt
CASES=$(awk 'NR>2 {printf " --case %s,%s,%s,%s,%s", $1, $5, $2, $3, $4}' terminal/tools/hip/gfx1100-hipblaslt-100200.txt)
./build-hip/tune_hipblaslt $CASES --tuning-out table.txt
```

文件的第二行指名架构与版本（`STRATA_HIPBLASLT_TUNING_V1 gfx1201 100401`）。为设置把它保存为
`tools/hip/<arch>-hipblaslt-<version>.txt`，或把 `STRATA_HIPBLASLT_TUNING` 指向它。保留之前比较带与不带它的
提示词速度。对引擎包，`tools/packaging/stage_tuning.py`（Linux）与 `terminal/tools/hip/package_windows.py`
把匹配捆绑 hipBLASLt 的表复制进包的 `tuning/` 文件夹。`STRATA_HIPBLASLT_VERBOSE=1` 报告退回；找
`fallbacks=0`。测试 `hip_prefill_hipblaslt_gemm` 是冒烟测试（它检查 2 行），不证明每个解 id 都有效。

`terminal/tools/hip` 里的表：

| 文件 | 卡、调优所用 | 备注 |
| --- | --- | --- |
| `gfx1100-hipblaslt-100100.txt`、`-100200.txt`、`-100202.txt` | RX 7900 XTX | 100202 用于系统 ROCm 7.2.4 |
| `gfx1100-hipblaslt-100202-qwen4.txt` | RX 7900 XTX、ROCm 7.2.1 | 70 行、带 Qwen4-35B-A3B 的形状。没有东西自己选它；把 `STRATA_HIPBLASLT_TUNING` 指向它 |
| `gfx1100-hipblaslt-100401.txt` | RX 7900 XTX、ROCm 10.0.0 | 43 行；设置只在 hipBLASLt 1.4.1 时用 |
| `gfx1100-hipblaslt-100500.txt` | RX 7900 XTX、ROCm 10.2.0a20261003 nightly | 94 行：原来 32 行加 Qwen4-35B-A3B 的形状（32 个在一块 RX 7900 XT 上测、30 个来自 #9769） |
| `gfx1100-hipblaslt-100500-rocm102.txt` | RX 7900 XT、ROCm 10.2 release（`/opt/rocm/core-10.2`、hipBLASLt 1.5.0） | 73 行（36 bf16、37 f16；T = 8192、16384、32768 及更小）。选择性开启：设置不用它，把 `STRATA_HIPBLASLT_TUNING` 指向它。只给 release 库；上面那个文件给 nightly |
| `gfx1101-hipblaslt-100401.txt` | RX 7800 XT、ROCm 7.14.1（`gfx110X-all`） | 63 行；覆盖 `gfx1100-hipblaslt-100401.txt` 的 43 个形状加 `T=4096/8192/20736` 桶；设置只在 hipBLASLt 1.4.1 时用 |
| `gfx1101-hipblaslt-100500.txt` | RX 7800 XT、Windows、ROCm 10.2.0a20260930（hipBLASLt 1.5.0） | 32 行、在一块卡上调优；选择性开启。每 GEMM 对 plain hipBLAS 1.3x 到 15.5x；在专家拷贝占主导处端到端提示词速度不变（16 GB 卡、Qwen4-35B-A3B UD-Q2_K_XL）。 |
| `gfx1201-hipblaslt-100202.txt` | R9700、hipBLASLt 1.2.2 用 | gfx1100 表 26 个形状中的 24 个 |
| `gfx1201-hipblaslt-100500.txt` | R9700、ROCm 10.2.0a20260914（`gfx120X-all` nightly） | 32 行。引擎只能检查版本号，所以对不同的 1.5.0 构建重新调优。 |
| `gfx1200-hipblaslt-100202.txt` | RX 9060 XT | 见[社区验证过的卡](#社区验证过的卡) |
| `gfx1151-hipblaslt-100400.txt`、`-100401.txt`、`-100500.txt` | Radeon 8060S（Strix Halo） | 100400 用于设置安装的 7.14.0a wheels；90 行。Strix Halo 上默认使用。 |
| `gfx1150-hipblaslt-100401.txt`、`-100500.txt` | Radeon 890M | 设置不用它；把 `STRATA_HIPBLASLT_TUNING` 指向它 |
| `gfx1103-hipblaslt-100401.txt` | Radeon 780M | 143 行。设置只在 `STRATA_EXPERIMENTAL_GFX1103=1` 时为 gfx1103 安装。[报告](../docs/bench-results/2026-10-12-community-gfx1103/README.md)。 |

> **Measured on:** 每行的卡、全新提示词、除说明外 decode 不变；plain hipBLAS 对表。

| 表 | 卡、负载 | 提示词速度 |
| --- | --- | --- |
| `gfx1100-hipblaslt-100401.txt` | RX 7900 XTX、Swift 1.5 IQ3_XXS、262144 ctx、hipBLASLt 1.4.1、3 个中位数 | 1.7K token 682 -> 1,038 tok/s；6.5K token 857 -> 1,524 tok/s |
| 43 行修订 | RX 7900 XTX、Qwen3.8-Flash-Next GSQ-RCO IQ2_XS、3,151-token 提示词 | 711 -> 938 tok/s（+31.9%） |
| `gfx1100-hipblaslt-100500.txt` | RX 7900 XTX、引擎 0.1.38 血统 | 131,071-token 提示词 926 -> 1,687 tok/s |
| `gfx1101-hipblaslt-100401.txt` | RX 7800 XT、Qwen3.8-Flash-Next GSQ-RCO IQ3_S、262144 ctx、hipBLASLt 1.4.1、3 个交替对 | 5.6K token 931 -> 1,129 tok/s（+21.4%）；23.4K 1,295 -> 1,701（+31.3%）；48.9K 1,415 -> 1,911（+35.0%） |
| `gfx1201-hipblaslt-100202.txt` | R9700、完整 IQ3_XXS、`--kv int8 --kv-resident 32768` | 32K 提示词 638 -> 1,177 tok/s；7K 提示词 656 -> 1,164 tok/s |
| `gfx1201-hipblaslt-100500.txt` | 一块 R9700、4,210-token 提示词 | 1,531 -> 1,590 tok/s（+3.9%） |
| `gfx1151-hipblaslt-100400.txt` | Strix Halo | 每 GEMM 快 3.1x 到 14.1x（中位 6.2x）；整模型提示词速度未测量 |
| `gfx1103-hipblaslt-100401.txt` | Radeon 780M、Q2_0、4K 提示词、32K 上下文、MTP | 90 -> 187 tok/s；带 WMMA 选择性开启 277 |

两份 gfx1100 `100500` 文件带相同的版本号，但它们的解 id 来自两个不同的 hipBLASLt 1.5.0 构建
（20261003 nightly 与 ROCm 10.2 release），而引擎只检查这个数字。用在与引擎所加载库上调优的那个文件，
并用 `STRATA_HIPBLASLT_VERBOSE=1` 找 `fallbacks=0`；在加载的构建里不存在的 id 退回 plain hipBLAS，
存在但指名另一个内核的 id 检测不到。

在 R9700 上用 hipBLASLt 1.2.0 或 1.4.1 调优端到端给出 0 到 3%（在噪声之内），所以那些没有随附的表，Linux
`rx9070` 用 plain hipBLAS。一份 1.2.0 表不是逐位相同：24 个提示词上对照 plain 的首 token KL 平均 0.0157、
top-1 24 个中 24 个相同。

调优时先给一个重用例计时：全新的 `tune_hipblaslt` 进程的第一个用例在时钟还在爬升时为它的基线计时。模型
加载后的第一个全新提示词也不是测量。

### rocBLAS 表 (gfx103x)

在 RDNA2 上提示词 GEMM 经 rocBLAS 以 FP16 运行，hipBLASLt 没有 gfx1030 内核。rocBLAS 表为 rocBLAS 做上面
的表为 hipBLASLt 做的事。一个表对一个架构与一个 rocBLAS 构建有效——打包构建让这个身份容易搞错，见下文——
所以要在卡上用引擎加载的 rocBLAS 调优它（ROCm 10.0.0 上 `/opt/rocm/lib` 是 rocBLAS
5.6.0.8d1ae90e）：

```sh
cmake --build build-hip --target tune_rocblas
LD_LIBRARY_PATH=/opt/rocm/lib ./build-hip/tune_rocblas --tuning-out table.txt   # 14 shapes x 12 token buckets, about 15 min
```

该工具为每个形状在 T = 256 ... 16384 时为 rocBLAS 的默认内核与库列出的每个解计时（`--case T,N,K,ldy` 加一个
形状、`--tokens` 改桶）、对照默认的输出检查最快的一个，并为每个形状与桶写一行：解赢过默认 `--min-gain`
（1.05）之处写获胜的解，否则写 `default`。头部指名架构与版本（`STRATA_ROCBLAS_TUNING_V1 gfx1030
5.6.0.8d1ae90e`）。为设置把它保存为 `tools/hip/<arch>-rocblas-<version>.txt`（尾随的点被去掉），或把
`STRATA_ROCBLAS_TUNING` 指向该文件。`STRATA_ROCBLAS_VERBOSE=1` 打印每个形状选中的解（或
`default kernel; no row for T=... N=... K=... ldy=...`）与退出时的 `tuned_launches=... fallbacks=...` 摘要；
在你使用的提示词长度上读一次会列出引擎调用的每个 (T, N, K, ldy)，这是检查表覆盖它们的方法（一行精确匹配
N、K 与 ldy；T 归入最近的桶）。rocBLAS 在运行时拒绝的解为那次调用退回默认内核，三次拒绝之后永久退回。
`hip_prefill_rocblas_gemm`（带 `STRATA_ROCBLAS_TUNING` 设置）是冒烟测试。

**构建身份。**打包的 rocBLAS 可能报告一个裸版本串：ROCm-distribution 或 Nixpkgs 的 rocBLAS 7.2.x 在每次
重建后报告 `5.2.0.`、没有 tweak hash，而表的版本门精确匹配那个串。解**索引是按构建的**——它们索引库构建时
所用的内核集——所以版本串未变的重建库可能移动每个索引。对上一个构建调优的表于是继续加载（门通过）、而它的
索引指名错误的内核：症状是每个调优形状上的 `rocBLAS solution ... refused (status 11)`、三次拒绝后退回默认
内核、没有错误结果。在 rocBLAS 包任何重建之后（即使版本串没变），对引擎加载的确切库重新运行 `tune_rocblas`
并替换表。

随附：`gfx1030-rocblas-5.6.0.8d1ae90e.txt`（ROCm 10.0.0、Ubuntu 上 `/opt/rocm` 设置安装的），在一块 RX 6900 XT
上测量；以及 `gfx1030-rocblas-5.5.0.cd957402.txt`（Ubuntu/Debian `amdrocm-*7.14` 包的 rocBLAS），在一个双卡
gfx1030 32 GB 分割上测量。其他 gfx1030 卡也能跑它们，但为它们调优的表可能选得不同；`tune_rocblas`
约 5 分钟做一份。数据：[2026-10-05-rdna2-rocblas-table](../docs/bench-results/2026-10-05-rdna2-rocblas-table/README.md)。

### 社区制作的 AMD 改动（`STRATA_AMD_COMMUNITY_TUNING`，默认开启）

五项改动由我们没有的卡上的贡献者做出并测量（这里没有 gfx1010、也没有 gfx1030）。它们在一个开关
`STRATA_AMD_COMMUNITY_TUNING` 下默认开启，且每一项只适用于为它制作的卡或确切的库构建。
`STRATA_AMD_COMMUNITY_TUNING=0` 关掉表与选择器默认值。在 gfx1010 或 gfx103x 卡上引擎打印一行说明什么在
活动。如果其中一项在你的卡上有害，把开关设为 0 并告诉我们。下面的数字是贡献者的、不是我们的。

| 改动 | 适用于 | 贡献者的数字（他们的、这里未复现） |
| --- | --- | --- |
| 经 SDWA 字节选择序列的整数点积，gfx1012 已有（#4855、Keoian） | 仅 gfx1010（RX 5700 / 5700 XT）、设备代码 | 2x RX 5700 XT、Qwen3.8-Flash-Next Q2_0、decode 22.38 -> 28.77 tok/s（12 对 12 都快）、6 次固定放置运行中 6 次贪婪文本相同 |
| `gfx1030-rocblas-5.4.0.ad84daa81c.txt`（#3343、elightcap） | gfx1030、rocBLAS 构建 `5.4.0.ad84daa81c`（TheRock `gfx103X-all` 7.13.0a20260515 wheels） | RX 6900 XT、UD-Q4_K_XL、`STRATA_HIP_PROMPT_F16=1`：缓存会话上 268-395-token 追问 1,851 -> 1,635 ms（中位）、全新 745-1,569 token -3.3%、全新 4,859-6,690 token -1.0% |
| `gfx1030-rocblas-5.2.0.dabb6df2b98-dirty.txt`（#3924、schmittcn） | gfx1030、rocBLAS 构建 `5.2.0.dabb6df2b98-dirty`（Arch Linux ROCm 7.2.4） | RX 6900 XT、Coder IQ1_M、低于 1,152 token 的提示词 GPU 时间线短 12-18%、1.3K-1.5K token 短 2-4%、11K-12K token 短 4-9%；12 个回答中 11 个相同（一个因不同内核的 FP16 舍入而不同） |
| `gfx1030-rocblas-5.5.0.cd957402.txt`（本 PR、WhatIsMyOldUserName） | gfx1030、rocBLAS 构建 `5.5.0.cd957402`（Ubuntu/Debian `amdrocm-*7.14` 包） | 2x Radeon Pro V620 32 GB 层分割、96 GB RAM、Qwen3.8-Flash-Next IQ3_S、`STRATA_HIP_PROMPT_F16=1`（独显 gfx103x 上默认）、引擎 0.1.66：4K 提示词 850 -> 951.5 tok/s（+12.0%）、16K +1.2%、agent TTFT -11.3%、decode 完全持平；在 KVM/VFIO 客户机内对其自己的库生成 |
| `STRATA_SELECT_SIMT=2`（simt2 QSA 块打分器）作为默认（#3073、Vop3p） | 仅 gfx103x（RX 6000）；你设的任何 `STRATA_SELECT_SIMT` 值获胜，`=0` 保留 warp 内核 | 2x RX 6900 XT、IQ3_S、提示词时间 31K token 时 -1.35%、119K token 时 -6.53%（各 10 对交替冷启动）；与 warp 内核不同的求和顺序，所以值在最后的比特上变化（他们对双精度参考的 KL 0.0220、对 main 0.0256） |
| `gfx1030-rocblas-5.8.0.txt`（#9561、elightcap） | gfx1030、rocBLAS 构建 `5.8.0.`（Arch Linux `rocblas 10.2-2`；版本串以点结尾、文件名把它丢掉） | RX 6900 XT、UD-Q4_K_XL、`STRATA_HIP_PROMPT_F16=1`、不对任何表、2 个镜像轮次：全新 1,052 / 2,047 / 3,988 / 7,881-token 提示词 529 -> 735 / 966 -> 1,038 / 1,088 -> 1,265 / 1,432 -> 1,474 tok/s（各 6 个中位）；缓存会话上 1,640-token 追问 2,011 -> 1,915 ms（18 个中位） |
| `gfx1030-rocblas-5.8.0.txt` 里另 143 行：Qwen4-35B-A3B 的 2048 宽形状（#10982、schmittcn） | 与上一行相同的卡与 rocBLAS 构建 | RX 6900 XT、setup 的设置、对不带它们的文件、各 2 个镜像启动：UD-IQ4_XS 的 1K / 2K / 4K / 8K / 16K / 32K token 提示词 +10.2 / 5.0 / 5.7 / 4.7 / 3.5 / 2.5%、Balanced +18.0 / 7.5 / 7.6 / 9.4 / 4.6 / 3.0%、解码不变 |
| `gfx906-rocblas-5.5.0.cd957402309.txt`（#11516、WhatIsMyOldUserName） | gfx906（MI50 / MI60 / Radeon Pro VII）、rocBLAS `5.5.0.cd957402309`（ROCm 7.14） | Radeon Pro VII 16 GB、Qwen4-35B-A3B 2048 宽形状、`STRATA_GFX906_HC_F16=1` / `STRATA_ROCBLAS_TUNING` 的 65 行 |

确切构建规则放外的东西：表只在架构与运行库的完整 rocBLAS 版本串匹配表的头部时加载。所以这些表在
gfx1031 / gfx1032 / 其他卡上、在 AMD 自己的 Ubuntu ROCm 7.2.4 包上（它们报告 `5.2.0.dabb6df2b9`）、在更晚的
TheRock nightly 上、在 Windows 上或任何别的 rocBLAS 构建上都不起作用；引擎然后记录表被拒绝、rocBLAS 的默认
内核运行。不同的 GEMM 解对 FP16 舍入不同，所以回答可能在最后的比特上不同。表需要 `STRATA_HIP_PROMPT_F16=1`
与 `STRATA_ROCBLAS_TUNING`（设置在 gfx103x 上把后者设为 `terminal/tools/hip`）；不带
`terminal/tools/hip` 的引擎包没有表可加载。

点积改动是设备代码，所以环境变量不能在带它的构建上撤销它：用 `-DSTRATA_AMD_COMMUNITY_TUNING=OFF` 构建为
gfx1010 重新编译可移植循环（`-DSTRATA_GFX1012_PORTABLE_DOT=ON` 相同，为 gfx1010 与 gfx1012）。其他架构
两种情况编译相同的代码。

## 实验性 gfx12 grid padding

启动引擎前设 `STRATA_GRID_PAD=1`，在 gfx12 上给 wave 槽边界附近的选定 decode matvec 添加空 workgroup。
这包括单 token Q5_K 与多 token MMVQ 回退。Padding 默认关闭。
CUDA 与其他 AMD 架构即使 `=1` 也保留原始 grid 大小。
来自 #2492 的历史 R9700 计时是档案性的；它们不能在更晚修订或另一块卡上建立加速。
现行 HIP wave MMVQ 路径可能绕过这些加了 padding 的回退。把计时变化归因于 padding 之前，
先比较默认路径与显式 `STRATA_MMVQ_WAVE=0` 对照。

## Strix Halo：8-bit hyper-connection 权重（gfx1151 上默认开启）

在 Strix Halo（gfx1151）与 gfx12 上，hyper-connection 的 down 与 up 投影默认按 Q8_0 读取（加载时从包量化，
或 GGUF 自己的 Q8_0），这把每次读取移动的 13.3 MB 减半。Decode 在 Strix Halo 上快约 9%（json、代码、工具
调用、聊天与 agent 提示词上 +7.9% 到 +10.7%）。`STRATA_HC_Q8=0` 恢复 bf16 读取。它与 bf16 读取不是逐位
相同：贪婪回答可能在接近平局时选另一个 token、走自己的路。

> **Measured on:** RTX A4000、IQ3_XXS、量化质量标尺（teacher forced、5 个 1,000-token 文本、参考 = bf16
> 读取）、2026-10-22。Q8_0 权重在每张卡上是相同的字节。

| 文本 | Top-1 相同 | KL |
| --- | ---: | ---: |
| 代码 | 97.9% | 0.0077 |
| 文档 | 93.5% | 0.0229 |
| 英文 | 94.7% | 0.0107 |
| 其他语言 | 98.0% | 0.0060 |
| Agent 记录 | 93.0% | 0.0779 |
| 全部 4,995 个位置 | 95.4% | 0.0251 |

作为尺度，两边都是 bf16、只有专家改为在 CPU 上计算而不是 GPU（引擎在专家不驻留时随时接受的、仅舍入的
差异）给出全部位置 KL 0.0228、top-1 95.4%。8-bit 读取在那个水平。

## History / older measurements

早期引擎的有日期结果。它们展示数字怎么移动、不是指令。原始文稿的叙述（方法笔记、bug 追查、逐次运行日志）
被舍弃；数字与它们的标签保留。

**RDNA4 (gfx1201)、R9700（除说明外 Q2_0 32 GB）、Linux、ROCm 7.14、交替启动。**

| 改动 | 引擎 | 结果 |
| --- | --- | --- |
| 打包字节操作（`__byte_perm` 作为单个 `v_perm_b32`、#262） | 0.1.31 | R9700 decode +15%（46.0 -> 53.0 tok/s、4K 提示词）；9070 XT +5-7% |
| 不带串行 FP64 求和的路由内核 | 0.1.32 | R9700 decode 62.4 -> 70.0 tok/s；一位用户带 TheRock 7.10 与 i5-12600K 的 A/B：在 12-20% 的离散内 +1-4%（#432） |
| WMMA 提示词注意力（Coder IQ1_M） | 0.1.32 | R9700 提示词 4K 1,784 -> 2,427、16K 1,797 -> 2,700 tok/s；一位用户在 TheRock 7.10 上：+29-34%（#432）。内核是可移植的 7.2-7.5 倍 |
| WMMA 提示词注意力（IQ3_S、431072 ctx、gfx1201 hipBLASLt 1.4.1 表） | 0.1.40 | 8,830-token 提示词 1,571 -> 2,064 tok/s（+31.4%）；4,210 token 1,699 -> 1,990（+17.1%）；decode 89.8 -> 86.9（不变） |
| WMMA gfx12 默认（Q2_0） | 未记录 | 20K 提示词 x1.46（`=1`）/ x1.54（`auto`）；4K x1.33 / x1.34；质量：KL 0.0003（6,024 个位置）、HumanEval 157/164（默认 156） |
| 融合 int8 提示词专家（`STRATA_PF_FUSED=1`、Coder IQ1_M、ROCm 7.14） | 0.1.42 | 4K 提示词 1,612 -> 1,353 ms（+19.1%）、16K +8.4%、32K +8.5%。首 token KL 对 MMQ：IQ3_S 0.00284 对 0.00332、IQ3_XXS 0.00388 对 0.00340（合并 24 个提示词） |
| Q2_0 gate/up 的融合专家 | 未记录 | 一层、2,048 token：MMQ 24.5 ms、融合 4.4 ms。提示词 4K +16.7%、20K +19.0%；KL 对 MMQ 0.0004 |
| 两个默认值一起（Q2_0 32 GB） | 未记录 | 4K 1,151 -> 2,286 tok/s、20K 1,384 -> 2,751；IQ3_XXS 20K 1,576 -> 1,997 |
| 启动时的队列预热（Linux） | 0.2.1 | 约一半全新的 Linux 启动读提示词慢 10-23%（4K 1,980 对 2,290 tok/s、p620）；启动时的队列预热修复了它、回答相同 |
| 层拆分 R9700 + 9070 XT（4K / 16K 提示词、decode） | 0.1.30 | R9700 单独 1,794 / 1,804 tok/s、51-52 decode；拆分 1,384 / 1,906、42-43；9070 XT 单独 1,016 / 1,519、38-40 |
| 带流式专家的层拆分（R9700 缓存 1,500、16K 提示词） | 0.1.31 | 拆分 1,803 tok/s 对 1,287 |
| `split_skip_if_fits`（R9700 在前） | 0.1.31 | 4K 提示词 1,776 tok/s（拆分：1,244）、decode 约 60 tok/s（拆分：约 51） |
| R9700 上的图片 | 未记录 | `strata-vision-hip`：260-token 图片 57 ms、972 token 0.40 s，EPYC CPU 读图器为 3.13 s 与 14.1 s；余弦 0.99985。带 gfx1103 读图器的 780M：0.40 s 对 2.42 s |
| Windows RX 9070 XT（#325）、引擎 0.1.34 | 0.1.34 | 32K 的 Coder IQ1_M：decode 29.2 tok/s、prefill 约 181 tok/s、回答正确；ctest 46 中 42 |
| Top-k 选择、R9700 | 0.1.45 | 256-query 选择 98K 时 0.29 -> 0.21 ms、262K 时 1.16 -> 0.49 ms、524K 时 22.0 -> 0.93 ms |

**包与表。**

| 结果 | 位置 |
| --- | --- |
| R9700 与 Linux `rx9070`：一份 1.2.0 表读 4K 提示词 2,302 对 2,119 tok/s、20K 2,671 对 2,507，decode 91.2 对 93.2（-2.1%），随启动模式混合（0.2.1、包 0.1.45.3、Q2_0） | 未随附 |
| Strix Halo：带表提示词 251 -> 529 tok/s（2.11x）（社区 A/B） | gfx1151 上默认开启 |
| R9700、自建表配 hipBLASLt 1.4.1、IQ3_S 431072 ctx：8,830-token 提示词 1,606 -> 1,613 tok/s（+0.5%）、decode 87.1 -> 85.1（0.1.40） | 本地保留、未随附 |
| RX 6800（Windows、#380 #377）：`--expert-cache auto` 把卡填过 Windows 保留的量、decode 从 41 跌到 30 tok/s；由显存预算修复（0.1.37） | 已修复 |

**共享专家流，按平台测量。**2x RX 6900 XT Linux（#1272）：关掉它花掉 5-13% decode（一块卡 47.5 / 46.9 /
48.3 -> 开时 50.5 / 48.5 / 51.3 tok/s）。RX 6800 Windows（#816）：开时慢 12-22%。4x R9700：fork 关快
13-45%。

**草稿侧流、RX 6800 Windows（`STRATA_HIP_PROMPT_F16=1`、IQ3_XXS、每项两次运行）。**7.9K-token 提示词带流
798-808 tok/s、不带 584-596；30.4K token 855-863 对 553-600。decode 不变。

**借用覆盖、RX 7900 XTX（gfx1100）、v0.1.40.2、50 GB RAM、74K 提示词（#1389）。**6201 个槽位中 6201 个
覆盖：`wait copy` 0.2%、2,583 tok/s。6202 个中 5093 个：36.8%、1,810 tok/s。同一报告者的其他杠杆：
`STRATA_PF_FUSED=1 STRATA_PF_GEMM=1 STRATA_PF_SWITCH_MIN_T=4096` 925 -> 1,092 tok/s；`--resident-experts`
1,092 -> 2,503 tok/s；`--prefill auto:32768` 在 74K 时 +23%。

**RDNA2、其他测量。**

| 负载 | 结果 |
| --- | --- |
| `STRATA_HIP_PROMPT_F16=1`、2x RX 6900 XT、GSQ-RCO IQ3_S、引擎 0.1.39 | 9.4K / 34.7K / 105.8K 提示词 744 / 915 / 926 tok/s，而不是 439 / 466 / 461；decode 不变 |
| `STRATA_RDNA2_SGEMM=1`、RX 6800 经 OCuLink、Ryzen 7 8845HS、Windows 11、Coder IQ1_M、12K 提示词、引擎 0.1.39 | 提示词 312 -> 452 tok/s；GPU 时间线 37.2 -> 25.5 s；decode 29-34 对 29-35 tok/s；同一会话：native 310、SGEMM 439、FP16 494 tok/s |
| rocBLAS 表、2x RX 6900 XT、799-token 提示词 | GPU 时间 3,329 -> 2,985 ms；8,874 token 11,978 -> 11,459 ms；1,108 token 不变（受专家 PCIe 传输限制） |
| `STRATA_SELECT_SIMT=1`、2x RX 6900 XT、IQ3_S、0.1.40.3 | 128K 提示词 1,735 -> 1,861 tok/s（+7.4%）；32K +0.8%。`qsa_select_bench`、256 query：128K 时 2.69 -> 0.587 ms |
| `STRATA_HC_PERSIST=1`、2x RX 6900 XT、ROCm 10.0 | 读取 1.35-2.10x；4K / 32K 每验证窗口 -4.2% / -2.8% ms |
| 草稿侧流、RX 6800 Windows | 见上 |
| RX 9070（gfx1201）上的 `STRATA_PF_PAD`/`STRATA_PF_GEMM`、ROCm 7.2.4、Coder IQ1_M | 4K 提示词 1,247 对 1,243 tok/s、8K 1,330 对 1,321（噪声）；RDNA4 上带 padding GEMM 的一次更早崩溃在 0.1.46 修复 |

**包检查（0.2.1 到 0.2.3）。**初始包检查（构建、链接、`package_engine.py --verify`、GPU 代码列表、干净环境
里的 `strata --version`、按架构的源选择）在没有 RX 7000 或 Strix Halo 卡的情况下通过。后来的证据：
[release 0.2.3](../docs/release-notes-0.2.3.md)记录了引擎 0.1.48 的 Windows Strix Halo 推理。一块 RX 7900 XTX
在 Windows 11 上运行了 0.1.40 Windows 引擎（[报告 #1173](../docs/bench-results/2026-10-06-community-rx-7900-xtx/README.md)）；
其他 RX 7900 拥有者运行了 Linux 构建（[COMMUNITY.md](../docs/bench-results/COMMUNITY.md)）。

**最初的后端验证（PR #94、引擎 0.1.20、RX 7900 XTX、Ryzen 9 7950X3D、64 GiB、ROCm 7.1）。**25 个注册测试
在 2026-09-29 通过。一次带 mmap、专家 profile、自动缓存与 MTP 的真实 GSQ-RCO IQ3_XXS 服务器冒烟通过了四个
请求；缓存放了 11,142 个专家（18.08 GiB）。简短检查、不是基准。当前证据：
[AMD_HIP_PERFORMANCE.md](AMD_HIP_PERFORMANCE.md)。

**MI50（gfx906）、这个构建从中分出的版本（0.1.30 / 0.1.33 上的构建）。**2x MI50 16 GB（各 85 W）、Xeon
E5-2666 v3、32 GB、Coder IQ1_M、131,072 上下文、`--kv int8 --kv-resident 32768 --layer-split 27 --prefill
4096`、MTP `--spec 4 --spec-min-p 0.5`：全部 12,288 个专家在显存里；一个 17,043-token 的 agent 提示词以
43.5 s 读取（392 tok/s）、decode 57.7-59.3 tok/s；407 个请求、负载测试中 202,940 token 无停顿。同一台机器上
的 llama.cpp（3cf0325、ROCm）：`tg128` 26.9 tok/s。

**社区 gfx1150（890M）。**带表 3.6K token 提示词 124 -> 216 tok/s、7K 130 -> 226 tok/s，decode 不变。

**gfx1151 表（100400）。**`hip_prefill_hipblaslt_gemm` 通过（`launches=4 fallbacks=0`）；HIP ctest 62 中 61。
