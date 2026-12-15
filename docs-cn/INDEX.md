# Strata 文档中文译本：索引与约定

本目录（`docs-cn/`）是 `docs/`（指南文档）的中文翻译镜像，供中文读者快速上手与查阅。
译文基线：fork `toneywoo/Strata` 分支 `cn`，上游基线 commit `a88dd18`（跟踪 Niko1221/Strata，2026-12-15 随上游 main 同步；此前为 `53f5815`，2026-12-14 同步至 v0.2.31）。

## 同步记录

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