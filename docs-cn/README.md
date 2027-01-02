# Strata 指南

> 译自 [docs/README.md](../docs/README.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

**新来的？从[安装 Strata](INSTALL.md)开始。** 下载适配你系统（Windows、Linux 或 Mac）的单一安装器，或者用一行命令安装 Terminal。两者都用发布的引擎包。本文档对应 0.2.49 版。

## 使用 Strata

| 我想…… | 指南 |
| --- | --- |
| 安装或更新 | [桌面应用与 Terminal](INSTALL.md) |
| 挑选模型并核对内存 | [模型与量化](MODELS.md) · [Qwen4-35B-A3B](QWEN4_35B.md) · [NemoChonk](NEMOCHONK.md) · [Muse-Glimmer 1.5](MUSE_GLIMMER.md) · [DeepSeek-V4.1-Flash](DEEPSEEK41.md) |
| 查看哪个模型跑在哪种硬件上 | [模型与硬件表](CAPABILITIES.md) |
| 从命令行启动 | [Terminal 启动](TERMINAL_LAUNCH.md) |
| 连接一个编程工具 | [工具连接](TERMINAL_LAUNCH.md#连接你的应用strata-connect) |
| 解决安装或启动问题 | [故障排查](TROUBLESHOOTING.md) |
| 查看隐私、下载与网络访问 | [安全与隐私](SAFETY.md) |

## 硬件

用对应你的 GPU 与操作系统的指南。模型与功能支持在不同后端之间可能有差异。

| 硬件 | 指南 |
| --- | --- |
| NVIDIA RTX 20 / 30 / 40 / 50 | [安装](INSTALL.md#你需要什么) |
| AMD Radeon（RX 与 AI PRO R9700） | [AMD / HIP](AMD_HIP.md) |
| AMD Ryzen AI Max / Strix Halo | [Strix Halo](STRIX_HALO.md)、[Windows 上](STRIX_HALO_WINDOWS.md) |
| Intel Arc（Windows 与 Linux） | [Intel Arc](INTEL_ARC.md) |
| NVIDIA DGX Spark（Linux ARM64） | [DGX Spark](DGX_SPARK_LINUX.md) |
| Apple Silicon | [Mac / Metal](MAC.md) |
| 一块以上的 GPU | [多块 GPU](MULTI_GPU.md) |
| 两块卡：一块读提示词、一块生成回答（选装） | [拆分服务](SPLIT_SERVE.md) |
| 更老的 GPU | [实验性硬件](OLDER_GPUS.md) |

## 开发者与贡献者

- [从源码检出构建或运行](SOURCE_INSTALL.md)
- [Docker](DOCKER.md)
- [贡献规则](../.github/CONTRIBUTING.md)
- [社区基准](../docs/COMMUNITY_BENCHMARKS.md)与[标准基准协议](../docs/BENCHMARK_PROTOCOL.md)
- [引擎如何工作](HOW_IT_WORKS.md)、[技术参考](../docs/DETAILS.md)与 [Terminal 参考](TERMINAL.md)
- [KVA：后段的近似提示词处理（实验性、选装）](KVA.md)
- [应用开发](../app/host/README.md)与[打包](../tools/packaging/README.md)

## AI 工具与媒体

- [为用户安装](AI_SETUP.md)
- [经核实的事实、模型可用性与 API 参考](AI_REFERENCE.md)
- [文章与视频](MEDIA_KIT.md)
- [面向智能体的仓库说明](../AGENTS.md)

## 哪套指令适用？

`strata launch` 属于已安装的 Terminal。`START-HERE.bat`、`SETUP.bat`、`UPDATE.bat` 与 `setup.sh`
属于**源码检出**。原始引擎命令是第三套接口。它们的 flag 不能互换：
Terminal 启动用 `--gpu` 与 `--vision on|off`；源码安装用 `--gpus` 与 `--vision yes|no`。

发布说明、设计提案与基准报告描述的是它们点名的版本与机器。它们作为历史证据仍然可得；
新安装请使用上面的指南。在某一块 GPU 上发表的成果，并不能确立它在每一块 GPU 上的支持或速度。

## 撰写指南页面

- 安装步骤在 [INSTALL.md](INSTALL.md)，源码步骤在 SOURCE_INSTALL.md。公开的 README 保持简短。
- 命令示例对照解析器核对，文件名对照发布资产核对。
- 指南描述当前发布版。版本历史、已修复的缺陷与被取代的设置放进结尾的
  **History / older measurements** 一节、`docs/bench-results` 或发布说明。不要混进操作说明。

每个指南页面都有这个形状：

| 部分 | 内容 |
| --- | --- |
| 标题 | `# 任务或主题的名称` |
| 目的 | 一到三行：这一页是给谁的、用来做什么 |
| 快速开始或步骤 | 最短的可行路径，命令放在代码块里 |
| 细节 | `##` 小节；选项与 flag 列表用表格；短段落 |
| History / older measurements | 可选，放最后。只放带日期的数字 |

每一处测量都按同样方式标注，直接放在数字或表格上方：

> **在以下环境测得：** 硬件（GPU、CPU、内存）、模型或数据集、Strata 版本、负载。