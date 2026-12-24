# 术语对照表

全书统一用词。未收录的词优先保留英文原文，并在首次出现时括注。
基础表沿用 basalt 译本（`docs-cn/glossary.md`，basalt 引擎承自 Strata 一脉，概念同源），另补 Strata 特有名词。

## 通用推理概念

| 英文 | 中文 | 备注 |
| --- | --- | --- |
| prefill | 预填充 | 与 decode 相对 |
| decode | 解码 | 逐 token 生成阶段 |
| prompt read | 提示读取 | 读入 prompt 的阶段 |
| TTFT (time to first token) | 首字延迟 | |
| speculative decoding | 投机解码 | |
| draft / drafter | 草稿 / 起草器 | |
| slot | 槽 | 并发请求的承载单位 |
| batch slot | 批槽 | BATCHING.md 的并发单位 |
| KV cache | KV 缓存 | |
| routed experts | 路由专家 | |
| expert cache | 专家缓存 | |
| MoE | MoE | 保留缩写，首现可注"专家混合" |
| context overflow | 上下文溢出 | |
| OpenAI-compatible | OpenAI 兼容 | |
| streaming | 流式 | |
| greedy | 贪心 | 采样策略 |
| logprobs | 对数概率 | |
| grammar (GBNF) | 语法（GBNF） | 格式名保留 |
| tensor core | 张量核 | |
| layer split | 层拆分 | 多卡场景 |
| peer tier | 对等层 | SECOND_GPU.md |
| upstream | 上游 | 指 Niko1221/Strata |

## Strata 特有

| 英文 | 中文 | 备注 |
| --- | --- | --- |
| Strata | Strata | 产品名，保留 |
| Terminal | Terminal | Strata 安装的终端应用，产品名保留 |
| strata launch | strata launch | 命令，保留 |
| Desktop app | 桌面应用 | |
| one-click installer | 一键安装器 | |
| source checkout | 源码检出 | 与"已安装 Terminal"相对的接口 |
| engine package | 引擎包 | 发布物 |
| engine settings | 引擎设置 | SETTINGS.md |
| q4_lite | q4_lite | 量化格式名，保留 |
| UD quantization (Unsloth Dynamic) | UD 量化 | Unsloth Dynamic 保留 |
| K-quants / Q8_0 | K-quant / Q8_0 | GGUF 格式名，保留 |
| GGUF | GGUF | 保留 |
| NVFP4 | NVFP4 | 保留 |
| Terminal qualification | Terminal 适配认证 | TERMINAL_QUALIFICATION.md |
| community benchmark | 社区基准 | COMMUNITY_BENCHMARKS.md |
| MCP | MCP | 保留 |
| llama-swap | llama-swap | 保留 |
| Strix Halo / Strix Halo | Strix Halo | AMD 硬件名，保留 |
| Intel Arc / Intel Arc | Intel Arc | 保留 |
| Apple Silicon / Metal | Apple Silicon / Metal | 保留 |
| DGX Spark | DGX Spark | 保留 |
| Measured on | 在以下环境测得 | 测量标注模板句 |
| Strata version | Strata 版本 | |
| workload | 负载 | |
| one engine | 单一引擎 | 0.2.32 起 Qwen4 在主路线的决定 |
| main route | 主路线 | 主 `strata` 引擎路线 |
| capability word | 能力词 | 引擎 manifest 声明的能力字，如 `strata_vision` |
| owner | 所有者 | 项目负责人 |

| model-shape engine | 模型形状引擎 | shape engine→形状引擎 的复合扩展 |
| block reads | 块读取 | INTEL.md 新段 |
| hidden quantization | hidden 量化 | hidden 保留英文 |
| XMX context projections | XMX 上下文投影 | |
