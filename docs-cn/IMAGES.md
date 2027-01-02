# 图像生成（Qwen-Image-2.1-Turbo）

> 译自 [docs/IMAGES.md](../docs/IMAGES.md)｜基线 commit `3a78c82f`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

本页面向想让 Strata 的服务器通过 `POST /v1/images/generations`（OpenAI 的 images API）
生成图像的用户。它是可选的，不主动要求就是关的，并且与聊天中读图是两回事
（读图请用 `strata launch --vision on` 搭配受支持的模型和阅读器）。

它需要[源码检出](SOURCE_INSTALL.md)和构建工具。下面的步骤不属于普通的安装器安装。

模型是 [Qwen-Image-2.1-Turbo](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo)（8 步，CFG 1），
用 [Unsloth 的 GGUF 量化](https://huggingface.co/unsloth/Qwen-Image-2.1-Turbo-GGUF)，由
[stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp)（`sd-cli`）运行，setup 会为
你的 GPU 编译它。它采用 **Qwen Research License**，不是 Apache 2.0。商用之前请阅读
[它的许可证](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo/blob/main/LICENSE)。

## 快速开始

```sh
./setup.sh --setup --images qwen-image          # Linux
START-HERE.bat --setup --images qwen-image      # Windows
```

对已经安装好的环境，不重跑整个 setup：

```sh
terminal/.venv/bin/python terminal/tools/image/install.py --config strata-<model>.json
```

然后请求一张图像：

```sh
curl http://127.0.0.1:8080/v1/images/generations -H "Content-Type: application/json" \
  -d '{"prompt": "a cartoon sloth mascot waving, flat vector illustration", "size": "1024x1024", "seed": 42}'
```

## setup 做了什么

setup 把 `sd-cli`（固定 commit 的 stable-diffusion.cpp）编译进 `engine-image/`，下载三个文件到
数据文件夹的 `models/qwen-image-2.1-turbo/`，逐一按 SHA-256 校验，并在模型的运行配置里写入
一个 `"images"` 段。

| 部件 | 文件 | 大小 |
| --- | --- | --- |
| 去噪器，按 GPU 显存选择 | 8 GB 以下用 `qwen-image-2.1-turbo-Q4_K_M.gguf`，12 GB 以下用 `Q6_K`，更大用 `Q8_0` | 4.2 / 6.3 / 7.6 GB |
| 文本编码器 | `Qwen3-VL-8B-Instruct-UD-Q4_K_XL.gguf` | 5.1 GB |
| VAE | `qwen_image_2.1_vae_bf16.safetensors` | 0.7 GB |

### setup 选项

| 选项 | 作用 |
| --- | --- |
| `--image-quant Q4_K_M\|Q6_K\|Q8_0` | 挑选去噪器。比推荐值更大的会被保留，并给出警告。 |
| `--image-backend cuda\|hip\|vulkan\|cpu` | 挑选后端。 |
| `--image-gpu-policy auto\|keep\|shrink\|unload` | 设置 `images.gpu_policy`（见[下文](#与文本模型共享-gpu)）。 |
| `--images no` | 把该段从配置里移除。 |

### 后端

| 后端 | 用于 |
| --- | --- |
| CUDA | NVIDIA。需要 CUDA Toolkit。 |
| HIP | 自带显存的 AMD 卡，Linux，与引擎用同一套 ROCm。 |
| Vulkan | AMD APU 与核显（Radeon 780M、Strix Point 和 Halo）、Intel Arc，以及 Windows 上的 AMD。 |
| CPU | 回退。 |

没有 Vulkan 开发文件的 Linux PC 会把 LunarG Vulkan SDK 解包到 `third_party/`（不需要 sudo）。
Windows 上要先安装 Vulkan SDK。在 Vulkan 上，setup 会加 `--vae-tiling --vae-tile-overlap 0.25`。
Radeon 780M 上不分块的 1024x1024 VAE 解码是一个长到足以触发内核驱动作业超时的 GPU 作业，
而 0.25 的重叠解码耗时是 sd.cpp 默认 0.5 重叠的一半。

## 请求字段

| 字段 | 含义 |
| --- | --- |
| `prompt` | 描述（必填）。 |
| `size` | `WIDTHxHEIGHT`，每边是 32 的倍数，范围 256 到 2048（`max_side`）。默认与 `auto`：`1024x1024`。 |
| `n` | 图像张数，1 到 4（`max_n`）。第 *i* 张图用 seed + *i*。 |
| `response_format` | `b64_json`（默认）或 `url`（`/v1/images/files/<随机名>.png`；服务器保留最新的 64 个）。 |
| `seed` | Strata 的：一个整数即可得到可重复的图像。默认：随机；回答会说明用了哪个。 |
| `steps` | Strata 的：8（Turbo 的调度）。其他步数会用 stable-diffusion.cpp 自己的调度，而 Turbo 不是为它做的。 |
| `background` | `auto`（默认）或 `opaque`：图片放到白底上，输出 8 位 RGB PNG。`transparent`：保留模型自己的透明度（RGBA PNG）。 |

回答具有 OpenAI 的形状（`created`、`data[].b64_json` 或 `data[].url`、`revised_prompt` = 提示词、
`background`），外加 `data[].seed` 和一个 `strata` 对象（含秒数、步数、后端和 `flatten_s`
即把图片放到白底上花的时间）。设置沿用模型卡对 stable-diffusion.cpp 的建议：8 步、CFG 1、
euler、Turbo 自己的 sigmas、`--diffusion-fa`。模型可能把图片的一部分留为透明；API 会把图片
放到白底上并返回 8 位 RGB PNG，PNG 的文本块（提示词与设置）不变。带
`"background": "transparent"` 时，你拿到的 PNG 与纯 `sd-cli` 写出的一模一样，透明区域也在。

## 与文本模型共享 GPU

一次只跑一个作业。图像作业占用与聊天请求相同的轮次，所以聊天请求要等图像，反过来也一样。
配置里的 `images.gpu_policy` 决定这期间文本模型怎么办。

| 策略 | 图像作业期间文本模型的状态 |
| --- | --- |
| `auto`（默认） | 图像作业能在旁边放下时用 `keep`（APU 上总是如此），否则引擎以 `--vram-elastic` 启动时用 `shrink`，再否则 `unload`。 |
| `keep` | 保持加载、空闲。 |
| `shrink` | 从专家缓存让出显存（同 `POST /v1/vram`），之后再收回。对话保留。如果这样仍不够图像作业所需，它就做 `unload` 做的事。 |
| `unload` | 它的对话被存到文件，引擎被停掉。下次启动会恢复对话。`"reload": "eager"` 在图像之后立刻再启动它；默认的 `lazy` 随下一个聊天请求启动。 |

每张图像运行自己的 `sd-cli` 进程，所以图像之间 GPU 上不留图像显存。从页缓存加载三个文件
每张图需要几秒。

## History / older measurements

> **Measured on:** seconds per image through the API, Q8_0, 8 steps, one `sd-cli` process per image with loading
> included. Strata version not recorded.

| GPU | 后端 | 1024x1024 | 512x512 |
| --- | --- | --- | --- |
| RTX A4000 16 GB | CUDA | 27 秒 | 8.8 秒 |
| Radeon 780M（核显） | HIP | 131 秒 | 29 秒 |
| Radeon 780M（核显） | Vulkan | 179 秒 | 43 秒 |

在 780M 上，HIP 更快，但它走的是那条队列逐出会在所测固件上复位这块 GPU 的 ROCm 路径
（驱动或固件缺陷，与本功能无关；这些图像运行中没有观察到复位）。setup 在那里默认用 Vulkan。
`--image-backend hip` 选择 HIP。