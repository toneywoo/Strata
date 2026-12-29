# Linux 与 Windows 上的 Intel Arc

> 译自 [docs/INTEL_ARC.md](../docs/INTEL_ARC.md)｜基线 commit `233fe3b3`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

Strata 在 Linux 上经由 SYCL（Intel oneAPI）后端在 Intel Arc 卡上运行（Windows 上 `strata-inkling` 有原生支持）。
这一页给带 Arc A 系列（Alchemist）或 B 系列（Battlemage）卡的人。它覆盖发布版 Terminal 路线、你需要的东西、
如何从源码构建引擎，以及测过哪些卡。这个移植的工作流与测量在 [INTEL.md](INTEL.md)。

移植由 maxfridbe 在 [#423](https://github.com/Niko1221/Strata/pull/423) 中完成。代码在 `sycl/` 与
`engine/src/inkling2/sycl/`。Intel Arc 自 0.1.40.2 起是官方平台。维护者在 Arc Pro B70（32 GB）、两张 Arc Pro B65
与一张 Arc A750（8 GB）上测试；其他卡的结果来自社区报告。Mac 构建没有 Intel 引擎；原生 Windows 构建见
[Windows（`strata-inkling`）](#windows)。

## 快速开始

安装 [Terminal](INSTALL.md#terminal)，然后让 `strata launch` 指向装着模型 `.gguf` 文件的文件夹
（例如 ISTA-DASLab 的 Qwen3.8-Flash-Next 文件，IQ3_S 或 IQ2_XS）：

```sh
strata launch --model-path /path/to/the/gguf/folder --plan    # shows what would happen, changes nothing
strata launch --model-path /path/to/the/gguf/folder
```

首次启动自己完成一切：它从签名源下载 Intel 引擎包 `linux-x86_64-sycl`、从 GGUF 文件为
你的模型打包（几分钟，一次）、写入运行设置并启动服务器。没有任何东西需要手动安装。

- **一台也带 NVIDIA 或 AMD 卡的电脑**默认用那张卡，`--plan` 会说明 Intel 卡的存在。要用 Intel 卡
  就加一次 `--backend intel`：这个选择会被记住（写在设置文件里），供下次启动、`strata update`
  与应用的引擎检查使用。`strata launch --backend auto` 回到电脑自己的选择。两种方式都不会拒绝你。
- **Intel 卡暂时不下载模型。**用 `--model-path` 给出文件夹；Strata 不会动你的文件。
- **草稿层（MTP）没有为 Intel 卡构建**，所以回答比带完整设置的卡稍慢。
  数据文件夹里已有的 `mtp/rt` 文件夹会被使用。
- `strata doctor --live` 检查驱动、render 组与卡，`strata update --check` 显示引擎包。

在 Linux 上，`strata update`（Terminal）与设置 > 更新（应用）为显卡出自 Intel 的电脑
下载 Intel 引擎包。一个包同时服务 Alchemist 与 Battlemage：GPU 代码在首次启动时从 SPIR-V
编译，因为 A 系列卡没有 FP64 单元。包里带 oneAPI 的运行时库。Level Zero
加载器与计算运行时保持电脑自带的（见[你需要什么](#你需要什么)），并且你的用户必须在 `render`
组里（`strata doctor` 会说明）。它在 Arc A750 上测过，0.2.10 时又在两张 Arc Pro B65 上测过。包由
`tools/packaging/build_sycl_linux.sh` 构建。

源码与容器工作流（[INTEL.md](INTEL.md#设置)）仍然存在，供你自己构建引擎；Terminal 不需要它。

Docker：现成的镜像是 `ghcr.io/niko1221/strata:0.2.3-sycl`，只为带 Linux Intel
引擎包的发布版发布。否则[自己构建镜像](DOCKER.md#自行构建)。镜像需要已准备好的模型文件
（[Docker：Intel Arc](DOCKER.md#intel-arc)）。

## 你需要什么

- **Linux**，例如 Ubuntu 24.04 或 26.04，带 Intel 的 GPU 驱动：`xe` 或 `i915` 内核驱动，加上计算运行时与
  Level Zero。在 Ubuntu 上：`intel-opencl-icd libze1 libze-intel-gpu1`，或遵循 Intel 的
  [客户端 GPU 指南](https://dgpu-docs.intel.com/driver/client/overview.html)。用 oneAPI 2026.2.1+ 构建的
  Linux SYCL 引擎包（包括 Battlemage 的 `0.1.94`+）要装 **`libze1` 1.34 或更新**与
  **`intel-opencl-icd`（`compute-runtime`）26.44 或更新**（`strata doctor` 检查这些版本）。较旧的
  `libze1` 加载器（如 Debian 13 上的 1.20.6）可能在启动时以 `level_zero backend failed with error: 44` 失败；
  当 `SYCL_UR_USE_LEVEL_ZERO_V2` 与 `UR_LOADER_USE_LEVEL_ZERO_V2` 都没设时，服务器自动把两者都设 `0`
  重试一次（解码比 v2 适配器慢，所以仍建议升级 `libze1`）。较旧的 `compute-runtime`（如 26.35）
  内部保留更多 VRAM，可能减少 Battlemage 上常驻服务的余量。
- **CPU 与模型文件夹。**CPU 不需要 AVX-512。Ryzen 3000-5000 或 Intel Core 12-14 代
  就能用 AVX2 跑装不进卡的专家（在 A750 配 Ryzen 5 5600X 上测得，[INTEL.md](INTEL.md)）。这适用于
  含 `native_experts.txt` 的模型文件夹（IQ3_XXS、IQ3_S、NVFP4、Unsloth）。较旧的 Q2_0 文件夹没有这个文件，
  它的 CPU 内核需要 AVX-512。用那个文件夹时，引擎会报 "this CPU cannot run the expert kernel" 停下，
  且 `strata doctor` 会在启动前警告。用 `strata setup`（或 `terminal/tools/iq_pack.py`）重新构建模型文件夹即可修复。
- 不用 Docker 的源码构建：**Intel oneAPI** 带 DPC++ 编译器（`icpx`，**2026.1 或更新**；2025.3 构建不了引擎）
  与 **oneMKL**（约 5 GB）、`cmake` 3.24+、`ninja`、`git`、Python 3。
- 对 `./setup.sh --backend sycl`：**Docker** 与 GPU 驱动，上面清单里的其他东西都不需要。
  `engine/sycl/setup_intel.py` 在来自 `engine/sycl/tools/Dockerfile` 的 `strata-sycl-dev` 镜像里
  构建并运行引擎，该镜像基于社区的
  llama.cpp SYCL 镜像（`ghcr.io/snailium/...`），不是 Intel 或 Strata 的镜像。在 Ubuntu 上：
  `sudo apt install docker.io git`，然后 `sudo usermod -aG docker,render $USER` 并重新登录。
- 显存：移植把专家留在卡上（`--stream-experts`）。32 GB 的卡装得下 Coder IQ1_M 或 IQ2_XS。更小的
  卡在内存里镜像一部分专家、更慢。
  在包装脚本的 `STRATA_VERIFY_NO_HOST=1` 下，`xe` 上没有 SSD 专家层：每名专家都必须在
  显存或锁页内存镜像里（`STRATA_MIRROR_MIB`），两者盖不住模型时引擎拒绝启动。
  相应地给内存定尺寸，或调低 `--max-context`。

## 用 Docker 构建（`setup --backend sycl` 用的方式）

第一次约 10 分钟。从检出（这里叫 `Strata`）开始：

```sh
cd Strata
docker build --pull -t strata-sycl-dev engine/sycl/tools     # once: about 6 minutes, a 13 GB image
H=$(basename "$PWD")
# Arc B-series: bmg-g31 (Pro B70), bmg-g21 (B580, B570, Pro B60). Arc A-series (Alchemist): leave out AOT (JIT) and use build-sycl
docker run --rm -u $(id -u):$(id -g) -v "$PWD/..:/work" -e AOT=bmg-g31 -e REPO=/work/$H \
    -e BUILD_DIR=/work/$H/build-sycl-aot strata-sycl-dev "cd /work/$H && bash engine/sycl/tools/build.sh strata"
```

`--pull` 很重要：[INTEL.md](INTEL.md#如何构建) 说明了原因。然后运行 `./setup.sh --backend sycl`。
不要手动运行
`python3 engine/sycl/setup_intel.py`：在 Ubuntu 上它会因 `externally-managed-environment` 失败；`setup.sh` 在它自己的
`.venv` 里运行它。

## 不用 Docker 构建

这是为手动运行而构建引擎（[INTEL.md](INTEL.md#如何手动运行)）。`setup` 本身用 Docker 构建。
从 Intel 的 apt 仓库安装 oneAPI：

```sh
wget -qO- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB \
  | sudo gpg --dearmor -o /usr/share/keyrings/oneapi-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" \
  | sudo tee /etc/apt/sources.list.d/oneAPI.list
sudo apt update
sudo apt install intel-oneapi-compiler-dpcpp-cpp intel-oneapi-mkl-devel ninja-build cmake git
```

通过顶层 CMake 选项构建引擎，或直接配置 `sycl/` 项目：

```sh
source /opt/intel/oneapi/setvars.sh
cmake -S engine -B build-sycl -G Ninja -DCMAKE_C_COMPILER=icx -DCMAKE_CXX_COMPILER=icpx -DSTRATA_ENABLE_SYCL=ON
#   or: cmake -S engine/sycl -B build-sycl -G Ninja -DCMAKE_C_COMPILER=icx -DCMAKE_CXX_COMPILER=icpx
cmake --build build-sycl --target strata
```

| 选项 | 效果 |
| --- | --- |
| `-DSTRATA_SYCL_AOT=bmg-g31` | 为 Arc Pro B70 预编译。需要 `ocloc`（Intel 的 `intel-ocloc` 包）。没有它，首次启动会 JIT 编译每个内核（约 47 s）。 |
| `-DSTRATA_SYCL_AOT=bmg-g21` | 对 B580、B570 与 Pro B60 相同 |
| `-DSTRATA_SYCL_PARITY=OFF` | 跳过内核测试（默认开启）。在卡上用 `ctest --test-dir build-sycl` 运行它们。 |

`setup_intel.py` 在检出里找 `build-sycl-aot/strata` 或 `build-sycl/strata`。用顶层选项时
引擎在 `build-sycl/sycl/strata`，所以用 `-S sycl` 或设置 `STRATA_SYCL_BIN`。

## 设置与运行

```sh
./setup.sh --backend sycl [setup's usual options, e.g. --model IQ2_XS --context 32768]
```

设置接着运行 `engine/sycl/setup_intel.py`，它在 sysfs 里找到 Arc、用你构建的 SYCL 引擎、写入
配置与 `run-<model>.sh`。在小于 12 GB 的卡或 `i915` 卡（A 系列）上，它写入小卡配置
（[INTEL.md](INTEL.md#arc-a750-与其他-alchemist-卡)）。它按常规方式下载并打包模型。Windows 没有
路径：Windows 上的 `setup --backend sycl` 会停下并指向这里。

Arc 上要紧的事情（细节在 [INTEL.md](INTEL.md)）：

- **不要要超过卡上显存的量。**在 `xe` 驱动上，超出显存的分配可能把缓冲区推入内存，直到
  机器耗尽内存并停滞。留出约 1.5 GB 空闲。
- `SYCL_CACHE_PERSISTENT=0`：持久 JIT 缓存在 Xe2 上首次编译时崩溃过。
- 两张卡：`ONEAPI_DEVICE_SELECTOR=level_zero:*`（镜像钉住 `level_zero:0`；`strata-sycl.sh` 会传入这个变量）
  与 `--layer-split`。
- 两张同规格卡上的 `--layer-split auto` 取让最满的卡留出最多显存余量的拆分，
  在最优预测时间的 0.2% 之内（`STRATA_SPLIT_HEADROOM_TOL`）。`STRATA_SPLIT_HEADROOM=0` 关掉这个。
  `xe` 下的满卡会把缓冲区挪到系统内存而不是失败。选择变动时，启动行会点名两种拆分。
- **两张 Arc B 系列卡默认解码更快。**在层拆分里恰好有两张 B 系列卡（B50、B60、B65、B70、B570、B580）时，
  第一张卡在第二张还在核对当前窗口时就启动下一个窗口（`--pipeline-windows 2`），设置为这对卡写入
  `--spec 2`。在 2x Arc Pro B65 上，这比旧的串行 `--spec 4` 设置解码快 17% 到 23%，5 对全胜：
  聊天 71-74 对 60-63 tok/s，JSON 80-83 对 67-68，代码 72-78 对 59-65，纯文本 67-68 对 56-57。回答是
  串行 `--spec 2` 运行的（100 个代理请求中 100 个）；串行 `--spec 4` 运行在罕见的接近平局处不同（100 中 3）。
  一张卡、A 系列卡、混牌对与三张以上的卡照旧运行。`--pipeline-windows 0` 关掉它，你自己放进配置
  `user_args` 的 `--spec` 会保留。
- **Arc Pro B60：**PCI id `8086:e211`（`lspci -nn`），`sycl-ls` 打印 `Intel(R) Arc(TM) Pro B60 Graphics 20.1.0`，所以
  `-DSTRATA_SYCL_AOT=bmg-g21` 是正确的目标。`setup_intel.py` 认识 B60 的两个 id：`e211` 与 `e221`。在 `--layer-split` 下，
  启动行 "N experts are neither in VRAM nor mirrored" 计的是另一张卡的层；读后面的
  `100% of the experts resident` 各行。在那里设 `STRATA_MIRROR_MIB=0`，否则锁页镜像会被分配而不被使用。
- **`setvars.sh` 与 `set -u`：**在带 `set -u` 的 shell 里 `source /opt/intel/oneapi/setvars.sh` 会停在
  `OCL_ICD_FILENAMES: unbound variable`（oneAPI 2026.1.1）。在 `set -u` 之前 source 它。
- **不用 Docker：**`engine/sycl/serve/strata-sycl.sh` 需要 Docker。原生的话，`source setvars.sh`、导出
  `SYCL_CACHE_PERSISTENT=0`、`ZES_ENABLE_SYSMAN=1` 与 `STRATA_VERIFY_DEVICE_PLAN=1`，然后运行
  `build-sycl-aot/strata` 或做这件事的 `engine/sycl/serve/server_intel.py`。Ubuntu 上普通用户不在 `render` 组里，
  这时 `sycl-ls` 只显示 CPU。
- `STRATA_VERIFY_NO_HOST=1`（由 `strata-sycl.sh` 设置，除非配置的 `"env"` 另有说明）在部分
  专家不在显存里的 `xe` 卡上是必需的，在 `i915` A 系列上则不设（[INTEL.md](INTEL.md)）。配置的 `"env"` 块以及
  服务器环境里任何 `STRATA_*`、`ONEAPI_*`、`UR_*`、`IGC_*`、`SYCL_*` 或 `ZES_*` 变量都经
  `strata-sycl.sh` 到达引擎。

## 测过的卡

> **Measured on：**每行的硬件，Linux。版本是那份报告的引擎版本，不是当前发布版。

| 谁 | 硬件 | 结果 | 报告于 |
| --- | --- | --- | --- |
| 移植作者 | Arc Pro B70 32 GB，Ubuntu 24.04，0.1.31-sycl | Coder IQ1_M：70-78 tok/s decode，约 790 tok/s 提示词；IQ2_XS：51-64 tok/s；256K 上下文 | #423，[INTEL.md](INTEL.md) |
| 社区 | 2x Arc Pro B70，`--layer-split` | Flash-Next IQ3_XXS 66 tok/s decode，394 tok/s 提示词 | #423 |
| 社区 | Arc Pro B50 16 GB | Coder IQ1_M 约 23 tok/s，IQ2_XS 约 25-27 tok/s，最高 128K | #423 |
| 社区 | Arc B580 12 GB，WSL2 | IQ2_XS 约 21 tok/s，Coder 约 15 tok/s；也见到过设备丢失 | #423 |
| 社区 | 2x Arc Pro B60 24 GB，`--layer-split`，Ryzen 5 5600，64 GB，每卡 PCIe 3.0 x8 | Coder IQ1_M：56.6 tok/s decode，428 tok/s 提示词（2,129 token）；Flash-Next IQ2_XS：58.6-61.3 tok/s decode，436 tok/s 提示词；全部专家在显存；8K 上下文 | [报告](../docs/bench-results/2026-10-04-community-2x-arc-pro-b60/README.md) |
| 社区 | 单张 Arc Pro B60 24 GB | Coder IQ1_M，12,288 名专家中 4,042 名镜像在内存：11.9 tok/s decode | 同上 |
| 维护者 | Arc Pro B70 32 GB（xe），0.1.40.2 及以后 | Flash-Next IQ3_S，24.6k 名专家中 11.5k 常驻：10 条提示词门槛通过，4K token 上提示词 980-1,000 tok/s，decode 30（散文）到 41（代码）tok/s | [INTEL.md](INTEL.md#arc-pro-b70-配一个装不下的模型flash-next-iq3_s) |
| 维护者 | Arc A750 8 GB（i915） | Flash-Next IQ3_XXS 约 10-19 tok/s decode | [INTEL.md](INTEL.md#arc-a750-与其他-alchemist-卡) |
| 维护者 | 2x Arc Pro B65 32 GB（xe），0.2.8 | Flash-Next IQ3_S，每名专家都在显存，JIT 包构建：decode 71-83 tok/s（聊天、JSON、代码），4K / 8K / 16K 上提示词 1,261 / 1,511 / 1,628 tok/s | 上面那条要点 |

`xe` 上的两张卡（2x Arc Pro B70，IQ3_S，0.1.44）：`--layer-split auto` 选了约 11 tok/s 的拆分，而
`--layer-split 30` 跑出约 54。auto 选择现在偏好显存余量最大的拆分（见上）。

**没人测过的：**`engine/sycl`（`strata` Qwen 引擎）在 Windows 上原生运行、当前引擎的 WSL2 Arc、
Arc B390 之外的 Intel 集成 GPU
（见 [Integrated Arc GPUs](#integrated-arc-gpus-lunar-lake-xe2-and-panther-lake-xe3)），以及 Battlemage 卡上带 GPU
读取器的图片。图片在 A750 上可用（默认开启，在 CPU 上读）。见 [INTEL.md](INTEL.md#arc-上的图片)。

## Integrated Arc GPUs: Lunar Lake (Xe2) and Panther Lake (Xe3)

内置在处理器里的 GPU，如 Lunar Lake 的 Arc 140V / 130V（Xe2）或 Panther Lake 的 Arc B390（Xe3），
没有自己的内存：引擎所称的显存就是电脑的
内存。在 Linux（#6448）与 Windows（#4712）上，引擎都把这样的 GPU 规划为与系统共享的一个内存池。
独立显卡不受影响。

- **缓存按内存定尺寸。**在 Linux 上，空间是 `MemAvailable`，加上 GPU 驱动从早先
  加载留在池中的页（`/proc/meminfo` 里的 `GPUReclaim`；在那里报告 0 的内核，如 #2412 中的 7.0，
  不贡献任何量），再减去留给系统其余部分的余量
  （`STRATA_UMA_HEADROOM_GIB`，未设置时为 6 GiB）。在 Windows 上（`GlobalMemoryStatusEx`），
  引擎按物理内存与可用物理内存给 UMA 预算定尺寸，带 8 GiB 的 OS 余量下限（`STRATA_UMA_HEADROOM_GIB` 覆盖），
  prefill 保留在精确的自有缓冲区上（`STRATA_UMA_PREFILL_BORROW=1` 覆盖），MTP 起草器在单一主流上运行。
  Level Zero 自己的静态空闲数字在这样的 GPU 上不使用。
- **同一块内存里不留第二份拷贝。**用 `--expert-cache auto` 时没有锁页镜像：缓存装不下的专家
  由主机从文件读取（或者在 `STRATA_VERIFY_NO_HOST` 下被拒绝，见下）。提示词借用的镜像是关的
  （`STRATA_LEND_MIRROR=N` 打开它，缓存自动时用 `STRATA_MIRROR_MIB` 给它的空间）。给定了缓存大小时，
  镜像得到池子减去 `--vram-reserve-mib` 的剩余部分。KV 流式读取不会自行打开。
- **装不下的模型会被立刻拒绝。**在 `--stream-experts` 与 `STRATA_VERIFY_NO_HOST` 下，装不下
  每名专家的自动缓存一定好尺寸就结束启动，并说明差多少名专家、多少 GiB，而不是等到
  填充之后。
- `STRATA_UMA=0` 像以前一样把 GPU 规划为一张卡；`STRATA_UMA=1` 把任何 GPU 规划为共享内存的。

`./setup.sh --backend sycl` 仍然在内置显卡处停下，所以这样的 GPU 要从手写好的运行配置运行。

> **Measured on：**Arc Pro B390（Panther Lake，8086:b086，xe），Core Ultra X9 388H，62 GiB 共享 LPDDR5X，
> Linux 7.2，计算运行时 26.35，Swift 1.5 IQ3_XXS 配 `--expert-cache auto --stream-experts`、128K 上下文。
> 三次启动的每一次，全部 24,576 名专家都在一个 39.97 GiB 的缓存里、无镜像，且至少 6.2 GiB 内存保持可用。
> Decode：代码提示词上 26.3 tok/s，6K 提示词的回答上 20.4（这个规划之前是 19.1 与 13.3，缓存为
> 8,400-13,400 槽、镜像 19-25 GiB）。6K 提示词以约 335 tok/s 读取，之前约 394。

## Windows

`strata-inkling`（`engine/src/inkling2`）在 Windows 11 上用 Visual Studio 2022 Build Tools 与 Intel oneAPI DPC++
编译器（`icx` 2026.1 或更新，Battlemage AOT 目标另加 `ocloc`）原生构建与运行。不需要安装 oneMKL
（`-DSTRATA_SYCL_NO_ONEMKL=ON`）：所有稠密、MoE（`.strata` SQ-20 与 GGUF `IQ3_S` / `GSQ-RCO` / `UD-Q4_K_XL`）、
FlashPrefill、Split-K FlashDecoding 与 VNNI `joint_matrix` XMX 内核都是原生 `SG16` / `SG32` SYCL。

从初始化了 oneAPI `setvars.bat` 的 Developer Command Prompt：

```bat
cmake -S engine\src\inkling2 -B build-sycl-win -G Ninja ^
  -DCMAKE_BUILD_TYPE=Release ^
  -DCMAKE_C_COMPILER=icx -DCMAKE_CXX_COMPILER=icx ^
  -DSTRATA_ENABLE_SYCL=ON -DSTRATA_SYCL_NO_ONEMKL=ON ^
  "-DSTRATA_SYCL_TARGETS=spir64,intel_gpu_bmg_g21,intel_gpu_bmg_g31"
cmake --build build-sycl-win --target strata-inkling
```

在 Windows 上运行：

- 始终设置 `ONEAPI_DEVICE_SELECTOR=level_zero:gpu`，让 SYCL 经 Level Zero 选中独立 Arc GPU。
- 在带 Arc Battlemage GPU 的机器上做零 oneMKL 构建时（运行时启动前检查），除非被覆盖，
  `UR_LOADER_USE_LEVEL_ZERO_V2=1`（立即命令列表）与 SYCL `command_graph` decode 重放会自动启用。
- 要 DFlash 2 投机解码，设置 `STRATA_INK_DRAFTER=dflash2` 并传 `--draft dflash2`（或 `--draft on`）。
- 默认模式是 100% 无损/精确（单槽 `<=128K` 用 `chunk=4096`、寄存器直读 `BK=64` XMX FlashAttention-2、
  `BN=128` 连续 `h_act` XMX MoE 含 2 项 `BK=16` 精确 GGUF MoE、2 项 BF16 XMX 稠密/控制器 GEMM、
  16B 对齐 `SG32` GGUF MoE decode/verify、2,048 项 SWA 环、0-ULP 投机树 + 线性 verify 校验）；
  传 `--turbo`（`STRATA_INK_INTELARC=1` + `STRATA_INK_TAIL_SKIP=turbo`）可选择进入 `Q8_ROW` 主干/unembed 压缩、
  加载时 `MX8 -> SF4` 与 GGUF `Q8_0 -> SF4` Coda 转码、混合 KV（`40` 次无损 FP16 SWA 访问 + `8` 次
  `FP8_E4M3` 全局访问）、Quest Block-TopK（`128` prefill / `96` decode 块）、VNNI `joint_matrix`
  INT8/FP16 XMX prefill 与 decode，以及路由器尾跳过。
- 每次 prefill 与长上下文注意力启动都被切块到远低于约 2 s 的 Windows GPU TDR 限制，
  长上下文因此无需设备重置或主机溢出即可运行。
- **在一块 Arc Pro B70 32 GB 上测得（Windows 11，`--max-context 131072`，`--draft dflash2`，全部 3,072 名专家在显存，4K–128K 零溢出）：**
  - **`Inkling-2-Mini SQ-20 v2`（`.strata`）：**
    - **无损默认（`dflash2`）：**4K 时 `1,812.5 tok/s` 提示词 / `178.9 tok/s` 生成（`96.7` 非重复散文）；32K 时 `1,582.0` / `97.1 tok/s`（`151.8` 散文）；64K 时 `1,382.2` / `121.5 tok/s`；128K 时 `1,097.1` / `97.1 tok/s`（`123.9` 散文）（`0-ULP`、`--spec-check 64`、`--ring-check 128` `ok`、峰值显存 `25.91 GiB`、共享 `0.06 GiB`）。
    - **选择性开启的 `--turbo`（`dflash2`）：**4K 时 `2,549.6 tok/s` 提示词 / `211.7 tok/s` 生成（`92.7` 散文）；32K 时 `2,333.0` / `199.1 tok/s`（`136.8` 合成）；64K 时 `2,313.7` / `163.8 tok/s`；128K 时 `2,293.6`（`2,254.6` 散文）/ `165.7 tok/s`（峰值显存 `21.24 GiB`、空闲余量 `9.96 GiB`、共享 `0.07 GiB`）。
  - **`Inkling-2-Mini GSQ-RCO IQ3_S`（`.gguf`，`10.64 GiB`）：**
    - **无损默认（`dflash2`）：**4K 时 `1,382.9 tok/s` 提示词（`1,682.9` 单项）/ `157.6–158.8 tok/s` 生成；32K 时 `1,243.0`（`1,483.5` 单项）/ `134.3 tok/s` 散文（`83.7–87.3` 合成）；64K 时 `1,114.6`（`1,303.6` 单项）/ `138.8 tok/s`；128K 时 `837.5`（`957.0` 单项）/ `110.6 tok/s` 散文（`84.6–85.9` 合成）（`0-ULP`、`--spec-check 64`、`--ring-check 128` `ok`、`6/7` 条提示词与标量 FP32 逐位相同、含 `long4k`、峰值显存 `19.84 GiB`、共享 `0.07 GiB`）。
    - **选择性开启的 `--turbo`（`dflash2`）：**4K 时 `2,273.5 tok/s` 提示词 / `175.1 tok/s` 生成；32K 时 `2,105.5–2,109.1` / `159.8 tok/s` 散文（`103.5` 合成）；64K 时 `2,090.3` / `178.9 tok/s`；128K 时 `1,823.9`（`1,804.7` 散文）/ `158.2 tok/s` 散文（`133.3` 合成）（峰值显存 `16.88 GiB`、空闲余量 `14.3 GiB`、共享 `0.07 GiB`）。
  - **`Inkling-2-Mini UD-Q4_K_XL`（`.gguf`，`16.42 GiB`）：**
    - **无损默认（`dflash2`）：**4K 时 `1,780.9–1,817.6 tok/s` 提示词 / `174.4–175.8 tok/s` 生成；32K 时 `1,546.4–1,588.9` / `151.0 tok/s` 散文（`96.1` 合成）；64K 时 `1,383.9` / `149.1 tok/s`；128K 时 `994.4–1,006.4` / `122.9 tok/s` 散文（`86.2–86.4` 合成）（`0-ULP`、`--spec-check 64`、`--ring-check 128` `ok`、峰值显存 `25.68 GiB`、共享 `0.07 GiB`）。
    - **选择性开启的 `--turbo`（`dflash2`）：**4K 时 `2,536.7 tok/s` 提示词 / `198.9 tok/s` 生成；32K 时 `2,335.4`（`2,306.0` 散文）/ `188.1 tok/s` 散文（`118.1` 合成）；64K 时 `2,315.9` / `202.2 tok/s`；128K 时 `2,035.7`（`1,977.6` 散文）/ `186.2 tok/s` 散文（`92.5` 合成）（峰值显存 `20.86 GiB`、空闲余量 `10.3 GiB`、共享 `0.08 GiB`）。

注意：`windows-x86_64-sycl` 包在 Windows 11 上原生打包 `strata-engine.exe`（`tools/packaging/build_sycl_windows.py`）
与 `strata-inkling.exe`，不需要 Docker 或 WSL2。较早还有一位 Linux 测试者在带 Arc 的 WSL2 上使用过，
不过 Linux 的 `setup_intel.py` 在 WSL2 里读不到 `/sys/class/drm`。

### Windows 上的 Qwen4-35B-A3B（`q4_lite` 包形态）

Qwen4-35B-A3B 的 Windows SYCL 包（统一 `strata` 二进制，取代已退役的独立 `strata-q4-lite` 可执行文件）是提前编译的、没有 SPIR-V 退路，所以它只在为它构建的卡上启动。
0.1.78 包覆盖 `bmg-g31`（Arc Pro B70 / B65），即维护者用来测试的卡。从 0.1.79 起包也
携带 `bmg-g21`（B580 / B570 / B50 / B60）：引擎已经在 Linux 的真实 G21 硬件上跑过 AOT `bmg-g21`（下面两行 B60），
Windows 的启用是社区贡献的、且**尚未在 Windows 的 G21 卡上测过**——第一批 B580 报告
欢迎发到[报告问题](#报告问题)。A 系列卡留在 0.1.74 包；包没有指名的卡绝不会得到它。

## 报告问题

开一个 issue，附上卡、驱动版本、`sycl-ls` 输出、oneAPI 版本、模型与 flag，以及引擎的
stderr。来自真实卡的结果才能让更多的卡从"测过"变成"验证过"。

## History / older measurements

第一个移植（0.1.39）在 Ubuntu 24.04（WSL2）上用 oneAPI DPC++ 2026.1.1 与 oneMKL 2026.1 编译零错误：
`strata` 引擎加 157 个目标，作为 SPIR-V（JIT）。CPU 上的内核校验测试（`ONEAPI_DEVICE_SELECTOR=opencl:cpu`，
Ryzen 5 7600）通过 25 中的 14，与 0.1.38 移植相同的集合；失败的是很紧的浮点容差、缺失的模型
fixture 与两个 CPU 超时。那是一次编译加计算检查，不是对 Arc 的测试。CUDA 引擎的贪婪输出保持逐字节相同。

两行 B60 跑的是 commit `6f32ec0` 加两个小的 `sycl/` 修复，AOT `bmg-g21`、Ubuntu 24.04、`xe`、Level Zero V2、
NEO 26.09.37435.12 与 oneAPI 2026.1.1，不用 Docker。没人在未打补丁的 0.1.39 移植上跑过 Arc；
其他各行测自更早的版本。