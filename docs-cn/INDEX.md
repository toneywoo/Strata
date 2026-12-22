# Strata 文档中文译本：索引与约定

本目录（`docs-cn/`）是 `docs/`（指南文档）的中文翻译镜像，供中文读者快速上手与查阅。
译文基线：fork `toneywoo/Strata` 分支 `cn`，上游基线 commit `dcdffb052`（跟踪 Niko1221/Strata，2026-12-22 随上游 main 同步至 0.2.38，Control 与引擎 0.1.90，重译 21 篇：SETTINGS 两开关表脚本重建（726→798、281→308）、INTEL 增 Qwen4-35B-A3B SYCL 优化大块、INTEL_ARC 增 Windows Qwen4-35B-A3B 节、AMD_HIP 增 gfx1152/860M/840M 与 Q8_INPLACE 节、QWEN4_35B 增 B70 两段与 16/17 节、LOOPED_ADAPTER 增 GDN value head 顺序节、RADEON_780M 增 PP890 段、MAC 增 Looped 段与两开关行、STRIX_HALO 增 STRATA_UMA_LATE_MIB、NVIDIA_V100/DOCKER/OLDER_GPUS/TERMINAL_LAUNCH/MULTI_GPU 各有增补、版本号 7 篇 0.2.36→0.2.38（AI_REFERENCE 另 Control/引擎 0.1.87→0.1.90）；此前 `69332f6`，2026-12-21 随上游 main 同步至 0.2.36，Control 与引擎 0.1.87，重译 11 篇 + 新译 1 篇 NEMOCHONK：版本号 0.2.34→0.2.36 与安装器文件名散见 10 篇、TROUBLESHOOTING 新增两节排障（Windows 安装器 4551 系应用控制策略、"The installed engine is damaged" 引擎校验修复）、SETTINGS 开关数 725→726 与 STRATA_NC_CUDA_GRAPH 新行、CAPABILITIES 版本段重写；DETAILS.md 属跳过清单未译；此前为 `eb6613f`，2026-12-18 随上游 main 同步至 0.2.34，Control 与引擎 0.1.84，重译 13 篇：版本号与安装器文件名 10 篇、CAPABILITIES 增 `hip-strixpoint` 包两行、QWEN4_35B 单一引擎节扩至 AMD、TERMINAL_LAUNCH `--kv` 行重写、SETTINGS 开关表 725/281 与 KQP 默认行为新段；再此前为 `4f07a6b`，2026-12-17 同步至 0.2.33，`51c71e1`，2026-12-16 同步，`5b5df5c`，2026-12-16 同步至 0.2.32，`a88dd18`，2026-12-15 同步）。

## 同步记录

- 2026-12-22：`69332f6` → `dcdffb052`（36 个提交；主线为 0.2.38 发布（应用与 Terminal 0.2.38、Control 与引擎 0.1.90）与 Muse-Glimmer 1.5 30B 引擎落地（strata-glimmer 包：改用官方 ISTA-DASLab GSQ-RCO 仓库目录，新增 NVIDIA Ada sm_89 后端、Intel Arc B70/B580 cleanroom Xe2 XMX 后端、零 BLAS AMD HIP 多代后端、Apple Silicon Metal 3/4 原生后端与 Ampere sm_86 TC 内核，Maxsun 成为赞助商）。实质内容改动 21 篇：SETTINGS.md——两开关表脚本重建（可打开的开关 726→798、回到更早行为的开关 281→308，Glimmer 相关新行大量入表）；AMD_HIP.md——卡表新增 RX 860M/840M 行、Strix Point 段、LTO bullet、Q8_INPLACE 节、HIP 路径与 gfx1152、RX 6000 的 #9873 段、hipBLASLt 表段；INTEL.md——新增 Qwen4-35B-A3B SYCL 优化大块（图片默认开启、B70 Compact v3 投影 2,680 MiB、缓存建于第一个符合条件的提示词等）；INTEL_ARC.md——新增"Windows 上的 Qwen4-35B-A3B"节；QWEN4_35B.md——B70 两段新增、第 14 节 Q2_K_XL 表行（14.46 GB）、末尾新增第 16 节 AtomicChat Uncensored v6 与第 17 节 Strix Halo 四列投影；LOOPED_ADAPTER.md——插入"GDN value head 顺序"节；MAC.md——Looped-Qwen4-35B-A3B 长段与开关表 Q4M_DECODE_PAIR、STRATA_METAL_GDN_REUSE 两行；OLDER_GPUS.md——SELECT_LONG 括号改写、HIP 构建句、Three switches、新增 STRATA_Q8_V70 bullet；RADEON_780M.md——PP890 长段；STRIX_HALO.md——gfx11 列表 +1152、新增 STRATA_UMA_LATE_MIB bullet；DOCKER.md——表格行 +860M/840M/gfx1152；NVIDIA_V100.md——Q8_V70 行末补"Turing（sm_75）上也可用"；TERMINAL_LAUNCH.md——`--set` 行后新增 `--vram-reserve-mib N` 行；MULTI_GPU.md——Limits 节新增层拆分卡数无固定上限 bullet（auto 只搜索 2-4 卡、stage 遥测最多 16 个）。版本号 0.2.36→0.2.38 与安装器文件名散见 7 篇（AI_REFERENCE、AI_SETUP、INSTALL、MEDIA_KIT、README、SOURCE_INSTALL、TROUBLESHOOTING），AI_REFERENCE 另 Control/引擎 0.1.87→0.1.90。CAPABILITIES.md 上游未动（其中 0.2.36/0.1.87 保持原样）；BATCHING.md、DETAILS.md 属跳过清单；docs/bench-results/、docs/media/、docs/lang/、docs/data/release.json 不在镜像范围。已译 21 篇并更新头注；SETTINGS 两表行数（798/308）与上游计数核对一致。

- 2026-12-21：`eb6613f` → `69332f6`（671 个提交，含 rc/0.2.36-mistral 等合并分支；主线为 0.2.35（12-19）与 0.2.36（12-20）两个发布及 Mistral 5 NemoChonk 引擎落地）。实质内容改动三篇：TROUBLESHOOTING.md——新增两节排障（应用内更新报 "Windows would not start the installer ... (Windows error 4551)"：4551/4552/1260 系应用控制策略（Smart App Control、App Control for Business、AppLocker）挡住未签名安装器，193 是下载不完整、225/5/32 常是安全软件扣文件，手动从发布页下载并核对 SHA-256；"The installed engine is damaged"：启动逐文件对照签名清单哈希，Settings > About > Update engine 或 `strata update --check` / `strata update` 修复，模型与设置不被碰）；SETTINGS.md——"可以打开的开关" 725→726（新增 `STRATA_NC_CUDA_GRAPH` 行，按字母序插在 NATIVE_DENSE_ARENA 与 NIB_GU_PROTO 之间），`STRATA_KQP_B70`/`KQP_CUDA`/`KQP_PARALLEL` 三行版本列补 v0.2.34；CAPABILITIES.md——版本段重写（应用与 Terminal 0.2.36、Control 与引擎 0.1.87，新增停在 0.1.84 的 15 个包与停在 0.1.85 的 macos-arm64-metal 引擎列表）。版本号 0.2.34→0.2.36、安装器文件名（`Strata-0.2.36-*`）与 0.1.84→0.1.87 散见 10 篇（AI_REFERENCE、AI_SETUP、AMD_HIP、CAPABILITIES、INSTALL、MEDIA_KIT、README、SOURCE_INSTALL、STRIX_HALO、TROUBLESHOOTING）。新增 docs/NEMOCHONK.md 已新译（158 行：Nano-95B/Flash-422B 两种预览规模、多 GPU/多 SM CUDA 与跨 CPU 兼容矩阵、架构覆盖表、构建、快速使用、Peer-Direct 主卡选择、验证质量门、RTX 3090 基准摘要）。docs/benchmarks/（基准数据）、docs/nemochonk/（引擎内部开发文档）、docs/media/、docs/lang/、docs/data/release.json 不在镜像范围。SETTINGS.md 与 QWEN4_35B.md 里的 0.2.32/0.2.33/0.2.34 历史事实引用未动。已译 11 篇并更新头注（另新译 1 篇，共 12 篇头注为 69332f6）；SETTINGS 第一表行数 726 与上游计数核对一致。

- 2026-12-18：`4f07a6b` → `eb6613f`（247 个提交；主线为 0.2.34 发布（2026-12-17，Control 与引擎 0.1.84）与 Qwen4 `strata-q4-lite` 退役——所有者 2026-12-16 决定去掉 lite 引擎，所有后端（AMD 并入）的每个层级都跑在主 `strata` 引擎上）。实质内容改动四篇：QWEN4_35B.md——第 0 节标题改"单一引擎（0.2.32 发布；AMD 0.2.34 发布）"、决定行改为 2026-12-14 与 2026-12-16 两次所有者决定、后端矩阵表 AMD（HIP）行重写并前移（每种卡类、单/多请求 `--batch N`、Loop 带自己的门、0.2.33 只转移带门卡类 gfx12/gfx11+gfx1151/gfx103）、`Q4LITE_BACKENDS`/`Q4LITE_PACKAGE_BACKENDS` 改空元组且无构建脚本构建它、hip q4_lite 包需 `MIN_RUNTIME`（0.1.84）、已保存配置自动转移（首次 Load、`strata models move-to-main`、`strata update` 或服务端启动本身 serve/qwen4_kind.move_before_start，启动绝不运行 q4-lite）、AMD 默认并发一个（`MAIN_PARALLEL_DEFAULT_ONE`）、`STRATA_QWEN4_ON_MAIN` 退役；SETTINGS.md——可以打开的开关 683→725（新增 40 行 STRATA_KQP_*、PP890_LOG、REPEATABLE、SLOT_GDN_ELASTIC，LOOKUP_MAX_T 移入回滚表），回到更早行为的开关 277→281（新增 KQP_B70、KQP_CUDA、KQP_PARALLEL 与 LOOKUP_MAX_T 行），4 行类型改动（DF2_BATCH_AUTO、FS_SLOTS、SLOT_KV_ELASTIC、MOE_W64_TC 文本/数字→开/关），5 行适用列改动（PENALTY_PROMPT 加 Mac，PREFIX_COW、SHARED_KV_CELLS、SHARED_KV_POOL、SLOT_SLIM 加 Intel Arc），Q4S_WMMA 版本列 -→v0.2.33，回滚表后新增 K-quant 并行开关默认行为段（宽窗口包 + `kqp_fix`、RTX 30/40/50 级、单聊天另得 `--lookup-max-t 12`、KQP_R9700 默认关、KQP_B70 默认开），`STRATA_QWEN4_ON_MAIN` 行按退役语义重写；CAPABILITIES.md——两处"Windows 上的 AMD"行加 `hip-strixpoint` 包；TERMINAL_LAUNCH.md——`--kv FORMAT` 行重写（Flash-Next 用 int8/q4_0/k8v4/fp16，Qwen3.6 与 Ornith 引擎默认 fp32，要 fp8 用 int8 或 fp8、要 fp4 用 q4_0）。版本号 0.2.33→0.2.34、Control/引擎 0.1.83→0.1.84 与安装器文件名（`Strata-0.2.34-*`）散见 10 篇（AI_REFERENCE、AI_SETUP、AMD_HIP、CAPABILITIES、INSTALL、MEDIA_KIT、README、SOURCE_INSTALL、STRIX_HALO、TROUBLESHOOTING）。DETAILS.md 的唯一改动（专家 profile 保存段补 `--expert-profile-save` 一句）属跳过清单未译。docs/lang/* 与 docs/data/release.json 不在译本范围。已译 13 篇并更新头注（另修复 TERMINAL_LAUNCH 头注原文路径误写为自链接）；SETTINGS 两表行数核对（725/281）与上游计数一致。

- 2026-12-16：`5b5df5c` → `51c71e1`（19 个提交；文档改动仅两篇版本号行：AI_REFERENCE.md 与 CAPABILITIES.md——Control 0.1.81 → 0.1.82、引擎仍 0.1.81，两篇已重译、改头注。docs/data/release.json 属数据文件不入镜像；tools/packaging/README.md 与 UPDATES.md 不在镜像范围）。
- 2026-12-16：`a88dd18` → `5b5df5c`（235 个提交；主线为 0.2.32 发布与 Qwen4"单一引擎"决定——所有者 2026-12-14 决定 NVIDIA、Intel Arc 与 Mac 上的 Compact / Balanced / Ultra 层级一律跑在主 `strata` 引擎、`strata-q4-lite` 只保留在 AMD（HIP）包）。实质内容改动三篇：QWEN4_35B.md——新增"## 0. 单一引擎（0.2.32 发布）"节（后端矩阵表、Q4LITE_BACKENDS 打包开关、已保存配置的一次性转移、parallel_for 默认并发、ON_MAIN=0 无操作）与"### 主路由上同时处理多个请求（`--batch N`，NVIDIA）"节（批处理槽与 K/V 按需映射、RTX 4090 24 GB 实测 9 行表、batch_test 回答一致性）；SETTINGS.md——可以打开的开关 667→672（新增 STRATA_HIP_MMVQ_IL、STRATA_PCIE_FAST_LINK、STRATA_Q4S_PCIE_TIER_KEEP_MIB、STRATA_Q4S_PCIE_TIER_MIB、STRATA_R9700_Q4_EXACT），回到更早行为的开关 270→276（新增 STRATA_PF_KQ_GROUP、STRATA_Q4S_PCIE_TIER、STRATA_Q4S_SWAP_FILE、STRATA_Q4S_TIER_LENT、STRATA_Q4S_TIER_PCIE、STRATA_R9700_Q4），8 行类型改动（QSA_STREAM_OPT、BW_Q4_DF2_EXACT_HEAD、HALO_Q4_PACK、HC_SOA128、SLOT_KV_ELASTIC、SLOT_SLIM、HALO_Q4_GDN_H16、HALO_Q4_GRAPH）、CUDA_STACK_BYTES 数字→开/关、DENSE_I8_TC_FUSE 适用于扩为 NVIDIA 与 AMD、6 行版本列补 v0.2.30、STRATA_QWEN4_ON_MAIN 行按单一引擎语义重写；INTEL.md——新增"主 `strata` 路线上的 Qwen4-35B-A3B 层级（0.2.32、单一引擎）"条目与环境变量表 STRATA_PF_KQ_GROUP 行。版本号 0.2.31→0.2.32 散见 10 篇（AI_REFERENCE、AI_SETUP、AMD_HIP、CAPABILITIES、INSTALL、MEDIA_KIT、README、SOURCE_INSTALL、STRIX_HALO、TROUBLESHOOTING），CAPABILITIES 版本行改为"Control 与引擎 0.1.81"。根 README.md（官方 docs/lang/ 自带 zh-CN）与 docs/lang/*、docs/data/release.json 不在译本范围。已译 13 篇并更新头注；SETTINGS 两表行数核对（672/276）与上游计数一致。

- 2026-12-15：`53f5815` → `a88dd18`（99 个提交；BATCHING.md 与 DETAILS.md 属跳过清单）。实质改动两篇：QWEN4_35B.md——新增"显式独立 MTP sidecar、手动 BF16 拉取与 12 月 7 日（`1207`）笔记"一节（`--mtp-sidecar`/`STRATA_QWEN4_MTP_SIDECAR` 及优先级、mtp_fetch.py 手动拉取 BF16 张量与 Unsloth `252c8a4e` 钉住、Docker Compose 需重建容器的笔记、`q4_0` 打包与 `--spec 4` 的 RTX 5090 实测）；SETTINGS.md——"可以打开的开关"计数 619→667、新增 47 行（ITL 批处理、DF2、MXFP8、MTP、KV host、共享 KV 池等，多数无文档链接），"回到更早行为的开关"269→270（新增 `STRATA_QSA_SPLIT_FUSE_Q8`）。对应两篇译文已更新并改头注。

- 2026-12-14：`68d642d` → `53f5815`（46 个提交）。主线为 Strata 0.2.31 发布（2026-12-14，Control 0.1.80）与 Qwen4 下载来源/构建扩充：版本号 0.2.30→0.2.31、Control 0.1.79→0.1.80、安装器文件名（含 mac dmg），散见 10 个文件（docs/AI_REFERENCE、AI_SETUP、AMD_HIP、CAPABILITIES、INSTALL、MEDIA_KIT、README、SOURCE_INSTALL、STRIX_HALO、TROUBLESHOOTING）。实质内容改动四处：QWEN4_35B.md——新增"SC117 的 abliterated（去审查）版本"一节（IQ3_XXS 与 IQ2_S 的拒答更少版本：第 8-33 层 78 个张量改动、其余逐字节相同、社区实测）与"准备它们"段的括号补充；SAFETY.md——ModelScope 行改写（主机加 modelscope.ai、覆盖 Strata 自有 Qwen4-35B-A3B 仓库全部文件、自动测速改用最快者并可断点续下）；SETTINGS.md——`STRATA_QWEN4_SOURCE` 行加两个 ModelScope 副本与排序说明；TERMINAL_LAUNCH.md——新增"OpenCode 配置带图片输入"一句。docs/lang/*（上游自带 7 语翻译）与 docs/data/release.json 不在译本范围；TERMINAL_TELEMETRY_FIELDS.md 新增的 `model.vision` 行属跳过篇目（遥测契约）；根 README.md 不在译本范围。已译 14 个文件并更新头注。

- 2026-12-13：`7db5058` → `68d642d`。主线为 Strata 0.2.30 发布（2026-12-10）：版本号 0.2.29→0.2.30、Control 0.1.78→0.1.79、mac dmg `Strata-0.2.28`→`Strata-0.2.30`，散见 12 个文件（根 README.md、docs/AI_REFERENCE、AI_SETUP、AMD_HIP、CAPABILITIES、INSTALL、MEDIA_KIT、README、SETTINGS、SOURCE_INSTALL、STRIX_HALO、TROUBLESHOOTING）。实质内容改动仅两处：SETTINGS.md 的 `STRATA_QWEN4_ON_MAIN` 行（语义从"默认关、只向带 strata_on_main 能力的引擎提供"改写为"不设时 Control 自动决定，默认列 opt-in→default"）；CAPABILITIES.md 删去"这些包停在 0.1.75.2：Control macos-arm64"一句。docs/lang/*（上游自带 7 语翻译，含 zh-CN）与 docs/data/release.json 不在译本范围。已译 11 个文件并更新头注。

说明：Strata 官方已在 `docs/lang/` 维护根 README 的 7 语翻译（含 `README.zh-CN.md`，质量良好），
因此根 README 不在本译本范围内；本目录只译 `docs/` 下的指南文档。

## 组织约定

- **镜像树**：`docs-cn/` 下的子目录与文件路径和 `docs/` 一一对应
  （`docs/INSTALL.md` ↔ `docs-cn/INSTALL.md`），导航可预期，互链好改写。
  `docs/README.md`（指南索引）的译文即本目录的 `README.md`。
- **原文不动**：`docs/` 保持上游原样。译文只增不改原文，将来 `cn` 分支合并上游时冲突面最小
  （上游永远不碰 `docs-cn/`）。
- **每篇译文头部**带一行元信息：原文路径、基线 commit、翻译日期，便于上游前进后判断是否过期。
- **互链规则**：文内链接若目标已有中文译本则指向译本（相对路径），否则指回原文英文版
  （`../docs/<file>.md`）；锚点随译文标题改写。
- **保留英文**：代码标识符、flag（`--gpu`）、配置键、文件名、产品名（Strata、Terminal、
  strata launch）、格式名（GGUF、NVFP4、q4_lite）、硬件名（Strix Halo、Intel Arc）不译；
  术语对照见 `glossary.md`，全书统一。

## 批次与进度

| 批次 | 范围 | 规模 | 状态 |
| --- | --- | --- | --- |
| 第一批（官方索引"Use Strata"表） | docs/README、INSTALL、MODELS、CAPABILITIES、TERMINAL_LAUNCH、TROUBLESHOOTING、SAFETY | 7 篇 / 约 116KB | **完成**（2026-12-12，另有 INDEX.md 与 glossary.md） |
| 第二批（T1 其余核心） | DOCKER、MAC、AMD_HIP、INTEL_ARC、STRIX_HALO(_WINDOWS)、MULTI_GPU、OLDER_GPUS、SPLIT_SERVE、HOW_IT_WORKS、SETTINGS、SOURCE_INSTALL、TERMINAL、TERMINAL_QUICKSTART | 14 篇 / 约 440KB | **完成**（2026-12-13） |
| ~~不翻~~（第二批核查时归入） | TERMINAL_IMPLEMENTATION_STATUS、TERMINAL_QUALIFICATION（历史存档，2026-10-11）、TERMINAL_TELEMETRY_FIELDS（遥测契约） | — | 跳过 |
| 第三批（T2 模型/量化专题 + 面向用户文档） | QWEN4_35B、QWEN36、NVFP4、QUANTS、UNSLOTH_Q4/Q6、GYRO、INKLING_KV/SM120/TURBO、KVA、IMAGES、LLAMA_SWAP、DETERMINISTIC、INTEL、NVIDIA_V100、RADEON_780M、SECOND_GPU、DGX_SPARK_LINUX、DEEPSEEK41、DEEPSEEK_MAC、ORCA、ORCA_Q4_K_S、LOOPED_ADAPTER、INTEL_INT8_EXPERTS、MCP_SERVER、MCP_IMAGES、AI_SETUP、AI_REFERENCE、CLOSING、MEDIA_KIT、AMD_HIP_PERFORMANCE | 32 篇 / 约 420KB | **完成**（2026-12-13） |
| ~~不翻~~ | T3 开发者参考（DETAILS、BATCHING、A770_SPEED_SPEC、DEVELOPER_INTEGRATION_HANDOFF 及各类契约/遥测/kernel 文档）、release-notes、COMMUNITY_BENCHMARKS、BENCHMARK_PROTOCOL、docs/history/、bench-results/ | — | 跳过 |

## 翻译约定

- 语气：技术文档直译为主，不添油加醋；原文的警告/提醒句式保留强调语气。
- 长句可拆分为中文短句，但不得增删技术事实。
- 表格、代码块、命令行示例原样保留，仅译表头与说明文字。
- Strata 文档有严格的页面结构（Title → Purpose → Quick start/Steps → Details → History），
  标题层级与顺序保持与原文一致，锚点改写后需全树校验。

## 同步约定

- 本地克隆为浅克隆（`--depth 1 --filter=blob:none --sparse`，只检出 `docs/*.md` 等），
  直连 GitHub 大包会被掐断，拉取大内容时注意走代理或分批。
- 同步用**移植法**：拉最新 main → 把 `docs-cn/` 整目录恢复到新基线 → 对照上游 docs/ 改动
  重译受影响篇目、更新各篇头注基线。浅历史先加深（如 `git fetch --depth 50`）即可正常 merge；
  找不到公共祖先时才退回纯移植。
- 上游文档流动快（指南版本随发布走），每次同步后按 INDEX 批次表核对进度。