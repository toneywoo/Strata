# Strata 是怎么工作的？

> 译自 [docs/HOW_IT_WORKS.md](../docs/HOW_IT_WORKS.md)｜基线 commit `7db5058`｜2026-12-13 译｜[索引与约定](INDEX.md)

像 Qwen3.8-Flash-Next 这样的模型通常运行在有几百 GB 显存的服务器上。你的显卡只有 12-24 GB。
Strata 的办法是**把工作分摊到你整台电脑上**——同一个厨房的道理：常用的东西留在台面上，
其余的放在食品柜里等着。回到 [README](../README.md#how-does-it-work)。

## 各部件各做什么

<p align="center"><img src="../docs/media/how-it-works.svg" width="860" alt="The model's 24,576 experts: the busiest on the graphics card, all of them in RAM, a lookup table on the SSD"></p>

- **模型是一个由 24,576 名小专家（"experts"）组成的团队，**它写的每个词只需要其中 10 名。
  所以不必把所有人都同时放在显卡上。
- **你的显卡**做每个词都需要的那部分工作，并留得住最常被问到的那几千名专家。
  在你使用的过程中，它会逐渐弄清是哪些专家最常用。
- **你的内存（RAM）**装着每一名专家。当某个词需要显卡上没有的专家时，**你的处理器**来算它——
  与显卡同时进行，谁也不用等谁。
- **你的 SSD** 存着一张大的查找表；模型每个词只读它的几小行。

用技术语言再说一遍：

- **GPU（显存）**：注意力与 DeltaNet 混合器、门控残差权重、路由器、共享专家、输出头、
  MTP 草稿层、KV 缓存（64K 起：只留最常读的部分，其余从内存流式读取），以及一个**专家缓存**，
  用显存的其余部分装最常用的专家（聊天过程中它会随对话自适应）。
  显存大比 GPU 快更要紧：每多 1 GB 就能多装约 700 名专家，而 GPU 上的每一名专家
  都是 CPU 不必再算的一名。
- **内存（RAM）**：全部 24,576 名专家，锁页（pinned）。CPU **就地**计算不在 GPU 上的专家，
  与 GPU 处理缓存中的专家同时进行（AVX-512 / AVX2 内核，i-量化用 ggml 的内核）。
  在内存小、显卡大的电脑上，[低内存模式](MODELS.md#a-big-graphics-card-and-little-ram)
  只在内存里保留 GPU 没有装的那些内容。
- **SSD**：28.8 GB 的 n-gram 表，经操作系统缓存每个 token 读几行。

这在 NVIDIA（CUDA）与 AMD（HIP）卡上工作方式相同：同一个引擎，分别为各自编译。

## 先猜，再核对

<p align="center"><img src="../docs/media/guess-and-check.svg" width="860" alt="A small helper guesses the next words; the big model checks them all at once and keeps the right ones"></p>

- **先猜，再核对。**模型内置的一个小而快的助手猜出接下来的几个词，大模型一次性核对
  所有猜测。它留下自己认可的，然后自己写下一个词——所以一步往往能产出好几个词。
  助手只负责猜——每个词都由大模型决定——所以你得到的是同样质量的答案，快 1.6-1.8 倍。
- 用技术语言说：模型自己的 MTP 层最多起草 3 个 token；对全部 48 层的一遍计算核对它们，
  平均每遍 2.4-3.2 个 token。当回复在复述上下文（代码编辑、引用的文本）时，**提示词查找**
  从早前的副本里最多起草 5 个 token，但只在实测接受率与成本划得来的地方才用：
  代码编辑快 6-11%，其他文本不变。草稿的核对方式与 MTP 的相同，所以输出没有差别。

## 读长文本

**长文本被切成大块来读**（一次最多 8,192 个 token——词块），这就是为什么长文档或代码库
能以每秒 1,000 多个 token 的速度读完。当前层的注意力运行时，下一层的专家正经 PCIe
流向 GPU。第一条消息之后，Strata 保留对话内容、只读新的部分，所以追问几秒就能开始。

## 更多

[细节](../docs/DETAILS.md#how-it-works)解释每个部分及其数字，
[论文](../docs/paper/Strata-Paper.pdf)讲完整的故事，附上背后的测量数据。

## 致谢

- 模型：Qwen 团队的 [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)；
  压缩版来自 [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF)；
  UkisAI 的 [Swift 1.5](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF)；
  Unsloth 的实验性 [UD-Q4_K_XL](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF)
  （其支持跟随 [eddoursul/Strata](https://github.com/eddoursul/Strata)）。模型文件适用他们各自的许可证。
- 构建时使用了 [llama.cpp / ggml](https://github.com/ggml-org/llama.cpp) 的部分代码（MIT）。
  想法来自 [Splash](https://github.com/incoai/splash)、[ninfer](https://github.com/Neroued/ninfer)
  与 [HyperQwen](https://github.com/syv-ai/HyperQwen)。更多见[细节](../docs/DETAILS.md#credits-and-licenses)。
- AMD（HIP）后端：[AMD_HIP.md](AMD_HIP.md) 列出了贡献者以及验证它所用的机器。

## 许可证

Strata 以 [MIT 许可证](../LICENSE)开源。少数部分带各自的许可证：`engine/third_party/ggml`
（MIT，llama.cpp / ggml）、网页应用的字体（SIL Open Font License 1.1），以及
`terminal/data/experimental-speed-projection` 中实验性速度投影的
向量（Qwen Community License 1.0，来自模型的激活值）。
模型不属于本仓库的一部分；每个模型自己的许可证适用于其文件。