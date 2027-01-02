# Strata 媒体与视频指南

> 译自 [docs/MEDIA_KIT.md](../docs/MEDIA_KIT.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

面向制作文章、概述或视频的人和 AI 工具。上次审查：2026 年 12 月 31 日，针对 Strata 0.2.49。
产品事实用 [AI_REFERENCE.md](AI_REFERENCE.md)，公开介绍用 [README.md](../README.md)。

## 一句话简介

Strata 在你自己的电脑上运行受支持的 AI 模型。用它的桌面应用聊天、处理代码和图像，用它的终端
应用，或连接一个编码工具。每个系统一个安装器（Windows、Linux、Mac）。Strata 的代码在 MIT
许可证下免费且开源。

建议的开场白：**"在你自己的电脑上运行强大的 AI。本地聊天、编码和处理图像。"**

## 一个简短的视频大纲

1. **展示桌面应用。**一次聊天和一个可见的结果能快速说明产品。
2. **展示接口的选择。**桌面应用用于可视化工作区；终端应用用于键盘驱动的使用。
3. **展示旗舰模型家族。**从 **Qwen4-35B-A3B** 与 **Mistral 5 NemoChonk Nano** 开始，另有 **Qwen3.8-Flash-Next**、**Tencent Hy4.1-Flash**、**DeepSeek-V4.1-Flash-1214**、**Meta Muse-Glimmer 1.5 30B**、**Ling 3.2 Air** 与 **Inkling 2 Mini**。
   说明[可用性限制](AI_REFERENCE.md#模型家族)。
4. **为机器选模型。**优先 ISTA-DASLab，其次 Unsloth、Gyro 及其他兼容的提供方。
   Gyro 是省内存的选项，目前较慢。任何现场演示都要说明所用模型、量化和硬件。
5. **连接一个熟悉的工具。**例子包括 Claude Code、Codex CLI、OpenCode、oh-my-pi、pi.dev 和
   Hermes Agent。如果演示连接，展示一次真实的成功连接。
6. **以两个有用链接收尾。**[下载 Strata](https://github.com/Niko1221/Strata/releases/latest)
   和[支持开发](https://buymeacoffee.com/strataengine)。

这是一个大纲，不构成任何特定模型、工作流或基准为视频做过测试的证据。

## 现有素材

使用现有素材时配准确的说明文字。这些截图展示的是接口；它们不确立当前的默认模型或普遍性能。

| 素材 | 文件 | 建议说明 / 语境 |
| --- | --- | --- |
| Logo，浅色背景 | [strata-lockup-light.svg](../app/host/public/brand/strata-lockup-light.svg) | Strata |
| Logo，深色背景 | [strata-lockup-dark.svg](../app/host/public/brand/strata-lockup-dark.svg) | Strata |
| 桌面应用 | [app-chat.png](../docs/media/app-chat.png) | 一个窗口里的聊天、文件和实时预览。截图展示的是一个 Gyro 模型；不要把它标成 ISTA 运行。 |
| 终端应用 | [terminal-monitor.png](../docs/media/terminal-monitor.png) | 模型活动与硬件使用。截图展示的是一个 Gyro-S 会话；它的实时计数器不是标准化基准。 |
| 编码演示缩略图 | [pagoda-preview.webp](../docs/media/pagoda-preview.webp) | 本地生成的体素花园。 |
| 编码演示视频 | [Pagoda.mp4](https://github.com/Niko1221/Strata/releases/download/v0.1.10/Pagoda.mp4) | 现有的 49 秒演示，用 RTX 5070、IQ3_S 和 128K 上下文记录在案。与 GUI 和 TUI 截图分开使用。 |
| 引擎讲解 | [how-it-works.svg](../docs/media/how-it-works.svg)、[guess-and-check.svg](../docs/media/guess-and-check.svg) | 有文档记载的 Flash-Next 引擎路径的示意图，不是每个模型都用同一路径的证据。 |

## 准确性规则

- 用真实素材，或标明是示意图。不要编造成功的安装、生成的回答或速度读数。
- 把提供方偏好与实测性能分开。维护者与 ISTA-DASLab 的合作解释了推荐顺序；它不证明任何基准结果。
- 不要承诺"任何 PC"、"每个模型"，或跨 GPU 相同的结果。遵循模型和硬件指南。
- 速度对比要用一份带硬件、模型、量化、引擎版本和工作负载的来源报告。
  把推理 token、解码速度、提示词速度和得到首个回答的时间分开陈述。
- 本地推理、联网下载和连接的工具是三件事。隐私相关说法见 [SAFETY.md](SAFETY.md)。
- Strata 的 MIT 许可证不替代模型权重、依赖或其他创作者作品的许可证。
  用[致谢与许可指南](HOW_IT_WORKS.md#致谢)。

## 链接与联系

- 项目：[Niko1221/Strata](https://github.com/Niko1221/Strata)
- 下载：[Releases](https://github.com/Niko1221/Strata/releases/latest)
- 支持：[Buy Me a Coffee](https://buymeacoffee.com/strataengine)
- 赞助、硬件合作与合作：[niko.veit@outlook.com](mailto:niko.veit@outlook.com)