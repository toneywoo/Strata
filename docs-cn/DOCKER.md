# 在 Docker 里运行 Strata

> 译自 [docs/DOCKER.md](../docs/DOCKER.md)｜基线 commit `233fe3b3`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

用带现成引擎的容器运行 Strata。安装 Docker、主机 GPU 驱动与下表里的 GPU 访问要求。NVIDIA 与 AMD
镜像在首次启动时可以下载并准备模型；Intel Arc 需要已准备好的模型文件。保留数据卷以便复用下载与设置。

> **本页内容：** [哪张卡用哪个镜像](#哪张卡用哪个镜像) · [每张卡一条命令](#每张卡一条命令) ·
> [Docker Compose](#docker-compose) · [设置](#设置) · [API 密钥](#api-密钥) · [连接你的编程应用](#连接你的编程应用) ·
> [看住它，停掉它](#看住它停掉它) · [更新](#更新) · [疑难解答](#疑难解答) · [Podman](#podman-rootless-on-ubuntu) ·
> [从旧镜像来](#从旧镜像来) · [自行构建](#自行构建)

**Mac** 上的 Docker 访问不到 Mac 的图形芯片（没有 Metal）：用 Mac 应用或 Terminal
（[MAC.md](MAC.md)、[TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md)）。**Windows** 上的 Docker Desktop 直通 NVIDIA 卡
（WSL 2），但不支持 Radeon 或 Arc 卡；Windows 上，受支持的 NVIDIA 或 AMD 卡请用原生应用。Intel Arc 没有原生 Windows 引擎；
遵循 Linux 指南。

## 哪张卡用哪个镜像

| 你的显卡 | 镜像 tag | 电脑上需要 |
| --- | --- | --- |
| NVIDIA **RTX 20、30、40、50** 系列（以及配套的 RTX A / Quadro 卡） | `0.2.20-cuda13` | NVIDIA 驱动 **580 或更新**、[NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) |
| NVIDIA **GTX 10（Pascal）、Tesla P100、V100（Volta）**，或任何驱动在 **575 到 579** 之间的 NVIDIA 卡 | `0.2.20-cuda12` | NVIDIA 驱动 **575 或更新**、同一个 toolkit |
| AMD **RX 9000** 系列与 Radeon AI PRO R9700（RDNA 4，gfx1200 / gfx1201） | `0.2.20-rocm-gfx120x` | `amdgpu` 内核驱动（Linux 6.8+） |
| AMD **RX 7000** 系列（RDNA 3，gfx1100 / gfx1101 / gfx1102） | `0.2.20-rocm-gfx110x` | `amdgpu` 内核驱动 |
| AMD **RX 6000** 系列（RDNA 2，gfx1030 / gfx1031 / gfx1032） | `0.2.20-rocm-gfx103x` | `amdgpu` 内核驱动 |
| AMD **Ryzen AI Max**（"Strix Halo"，Radeon 8060S，gfx1151） | `0.2.20-rocm-gfx1151` | `amdgpu` 内核驱动 |
| AMD **Ryzen AI 300 / 7040 / 8040**（Radeon 890M / 880M / 860M / 840M / 780M，gfx1150 / gfx1152 / gfx1103） | `0.2.20-rocm-igpu`（某个发布版有发布时；否则[自行构建](#自行构建)） | `amdgpu` 内核驱动 |
| Intel **Arc** A 系列与 B 系列（含 Arc Pro B70） | `0.2.20-sycl`（某个发布版没有镜像时，[自行构建](#自行构建)） | `i915` 或 `xe` 内核驱动；**已准备好的模型文件**（见 [Intel](#intel-arc)） |

**Measured on:** 0.2.16 镜像（引擎 0.1.62），用 Podman 拉取。磁盘上的大小：`cuda13` 1.32 GB、`cuda12` 1.65 GB、
`rocm-gfx120x` 2.73 GB、`rocm-gfx110x` 1.6 GB、`rocm-gfx1151` 1.48 GB、`sycl` 1.47 GB。下载更小（层是压缩的）：
`cuda13` 713 MB、`cuda12` 904 MB、`rocm-gfx120x` 778 MB、`rocm-gfx110x` 415 MB、`rocm-gfx1151` 408 MB、`sycl` 446 MB。
模型在首次启动时另外下载。现在的大小可能不同。

不确定用哪个 NVIDIA 镜像？`nvidia-smi` 显示驱动 580 或更新、且卡是 RTX 时取 `cuda13`；否则 `cuda12`。
选错也无妨：容器会启动、用平实的话说明引擎不适合这张卡，然后停止。

**现成镜像自 0.2.1 版起发布**，发到 GitHub Container Registry：`ghcr.io/niko1221/strata:<version>-<flavor>`
（例如 `0.2.20-cuda13`），以及该 flavor 最新发布版的 `ghcr.io/niko1221/strata:latest-<flavor>`。想让更新
只在你决定时发生，就钉住版本 tag。下面的例子用这些镜像。如果你自己构建了镜像
（[自行构建](#自行构建)），就用你给它的 tag（例如 `strata:0.2.20-cuda13`）替换。

## 每张卡一条命令

每条命令在后台运行 Strata、把你的文件放在 `strata-data` 卷里，并且只监听这台电脑
（`127.0.0.1:8080`）。选择 `FAMILY` 与 `MODEL`，并生成你自己的密钥。下面的例子显式选择 ISTA-DASLab 原版（**Inkling-2-Mini** 与 **Tencent Hy4-Flash** 见[下面](#inkling-2-mini-and-tencent-hy4-flash)）。首次启动会下载模型：用
`docker logs -f strata` 看着它。已经有模型的 `.gguf`、`.strata` 或 Hugging Face `.safetensors` 文件？加上 `-e MODEL_PATH=/models -v /your/folder:/models:ro`，模型本身就不会下载（[你已有的文件](#你已有的文件)）。

**NVIDIA**

```sh
docker run -d --name strata --gpus all -p 127.0.0.1:8080:8080 \
  --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
  -v strata-data:/data -e FAMILY=qwen -e MODEL=IQ3_XXS -e API_KEY=$(openssl rand -hex 24) \
  ghcr.io/niko1221/strata:0.2.20-cuda13
```

**AMD**

```sh
docker run -d --name strata --device /dev/kfd --device /dev/dri \
  --group-add video --group-add $(getent group render | cut -d: -f3) -p 127.0.0.1:8080:8080 \
  --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
  -v strata-data:/data -e FAMILY=qwen -e MODEL=IQ3_XXS -e API_KEY=$(openssl rand -hex 24) \
  ghcr.io/niko1221/strata:0.2.20-rocm-gfx120x
```

**Intel Arc**

```sh
docker run -d --name strata --device /dev/dri --group-add $(getent group render | cut -d: -f3) \
  -p 127.0.0.1:8080:8080 --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
  -v strata-data:/data -e FAMILY=qwen -e MODEL=IQ3_S -e MODEL_PATH=/models -v /srv/gguf/IQ3_S:/models:ro \
  -e API_KEY=$(openssl rand -hex 24) ghcr.io/niko1221/strata:0.2.20-sycl
```

### Inkling-2-Mini and Tencent Hy4-Flash

每个 `0.2.20` 镜像都带全部三个引擎（`strata`、`strata-hy4` 与 `strata-inkling`），所以切换模型家族只改 `FAMILY` 与 `MODEL`（或用 `:latest-<flavor>` 跟随最新发布版）：

- **Inkling-2-Mini（Strata 原生 `.strata`、GSQ-RCO 或 Unsloth GGUF）：** 设 `FAMILY=inkling-2-mini`，配 `MODEL=SQ-20`、`SQ-15` 或 `SQ-10`（原生 `.strata`）、`GSQ-RCO-IQ3_S` 或 `UD-Q4_K_XL`：

  ```sh
  docker run -d --name strata --gpus all -p 127.0.0.1:8080:8080 \
    --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
    -v strata-data:/data -e FAMILY=inkling-2-mini -e MODEL=SQ-15 \
    -e API_KEY=$(openssl rand -hex 24) ghcr.io/niko1221/strata:0.2.20-cuda13
  ```

- **Tencent Hy4-Flash（Strata 原生 `.strata`）：** 设 `FAMILY=hy4-flash`，配 `MODEL=SQ-64`、`SQ-96` 或 `SQ-128`：

  ```sh
  docker run -d --name strata --gpus all -p 127.0.0.1:8080:8080 \
    --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
    -v strata-data:/data -e FAMILY=hy4-flash -e MODEL=SQ-64 \
    -e API_KEY=$(openssl rand -hex 24) ghcr.io/niko1221/strata:0.2.20-cuda13
  ```

要提供你已经下载的本地 `.strata`、`.gguf` 或官方 Hugging Face `.safetensors` 文件，把文件夹只读挂载进来并设 `MODEL_PATH=/models`（[你已有的文件](#你已有的文件)）。

这些选项是干什么的：`--ulimit memlock=-1:-1` 让引擎钉住它用于模型的 RAM，`--shm-size 2g` 给它共享内存，
`--stop-timeout 120` 给你停容器时模型两分钟卸载时间（Docker 默认的 10 秒对大模型太短）。不要给容器设内存限制：
Strata 按整台电脑的 RAM 规划并加载几十 GB。

打印你做的密钥：启动前 `echo` 它（否则它会在你的 shell 历史里），或问运行中的容器：
`docker exec strata strata launch --show-key --preset docker`。

### Intel Arc

Strata 的下载器为 NVIDIA 与 AMD 卡准备文件。对 Arc 卡，容器**使用已准备好的模型文件**：你挂载的文件夹里的
模型 GGUF 文件（`-v /srv/gguf/IQ3_S:/models:ro` 与 `-e MODEL_PATH=/models`），以及数据卷里（`/data/Strata-data/packs/<model>`
与 `/data/Strata-data/mtp/rt`，由这台或另一台电脑上的 Intel 安装器做好，见 [INTEL.md](INTEL.md)）的准备包与 MTP
层。没有它们，容器会告诉你缺哪个文件并停止。容器内不会为 Arc 下载或准备任何东西。Arc B 系列卡（xe 驱动）
从 GGUF 文件流式读取专家，所以 GGUF 文件夹应该放在快的 SSD 上。

## Docker Compose

现成的文件在 [docker/compose/](../tools/docker/compose)：`docker-compose.nvidia.yml`、`docker-compose.amd.yml`、
`docker-compose.intel.yml` 与 `.env.example`。复制适合你卡的那份与它的 `.env.example`，编辑，启动：

```sh
cd tools/docker/compose
cp .env.example .env              # set FAMILY=qwen, MODEL=..., API_KEY=...
docker compose -f docker-compose.nvidia.yml up -d
docker compose -f docker-compose.nvidia.yml logs -f
```

它们设的是上面命令设的东西：GPU（NVIDIA 用 `deploy.resources.reservations.devices`，AMD 用 `/dev/kfd` 与
`/dev/dri` 加 `video`、`render` 组，Intel 用 `/dev/dri`）、`ulimits.memlock`、`shm_size`、两分钟的
`stop_grace_period`、`strata-data` 卷，以及绑定到 `127.0.0.1` 的端口。要让别的电脑访问它，在 `.env` 里设
`STRATA_BIND=0.0.0.0` 并保留一个真实的 `API_KEY`。

## 设置

一切都是环境变量（`-e NAME=value`，或在 compose 里）。它们是 `strata launch` 在各屏幕上问的同样问题；
不在意的就留空。

| 变量 | 作用 | 默认 |
| --- | --- | --- |
| `MODEL` | 模型尺寸：`IQ2_XS`、`IQ3_XXS`、`IQ3_S`、`Q2_0`、`UD-Q4_K_XL`、`SQ-20` / `SQ-15` / `SQ-10`、`GSQ-RCO-IQ3_S`、`UD-Q4_K_XL`（Inkling-2-Mini）、`SQ-64` / `SQ-96` / `SQ-128`（Hy4-Flash）、...（[MODELS.md](MODELS.md)） | Strata 挑适合这张卡的，并在日志里说明 |
| `FAMILY` | `qwen`、`qwen36`、`hy4-flash`、`inkling-2-mini`、`unsloth`、`gyro`、`coder`、`swift`、`nvfp4`；ISTA-DASLab 原版包用 `qwen` | 安装器推荐；可能随硬件不同 |
| `MODEL_PATH` | 你已有的模型文件：一个文件夹或一个 `.gguf`、`.strata`、Hugging Face `.safetensors` 文件/文件夹，**在容器里**（用 `-v` 挂载，`:ro` 就行） | 下载 |
| `ALLOW_DOWNLOAD` | `1`：尽管 `/data/models` 里留着旧布局、未被读的模型文件，仍继续下载模型（见[从旧镜像来](#从旧镜像来)） | 停止 |
| `CONTEXT` | 它一次记住多少文本：`32k`、`64k`、`128k`、`256k` 或一个数字 | 放得下的最大者 |
| `PARALLEL` | 同时回答的请求数，1 到 8 | 按卡适配 |
| `VISION` | `off`、`on`（模型读图片）、`gpu`、`cpu`；读图文件（约 0.9 GB）随模型下载 | `off` |
| `VISION_TOKENS` | 独立读图器开启时每张图片的最大图片 token 数，例如小字用 `1024`。token 越多读得越慢 | 保持读图器预算 |
| `KV` | 会话内存格式：`int8`、`q4_0`（一半内存）、`k8v4`、`fp16` | `int8` |
| `DRAFTING` | 哪个 drafter 猜在前：`auto`（用已在 `/data` 里的 drafter；启动从不下载）、`mtp` 或 `dflash2`（指名：下载一次，在要求它的启动时）、`off` | `auto` |
| `LOOP` | Loop（2 步），仅 Qwen4-35B-A3B：`on` 每个词跑两遍模型的递归深度传递（Loop 文件 147 MB，下载一次）；`off` 关掉它并清除已存 preset 里更早的 `on`。别的家族忽略它（日志里一行）。留空：preset 保留它有的，首次启动为 Off | `off` |
| `DRAFT_VOCAB` | drafter 可以猜哪些 token：`cjk`（中文、日文、韩文）、`en`、`cyrillic`、`fr`、`latin` 或 `arabic`（各含英文与代码） | 从容器的语言挑，否则 `cjk` |
| `GPU` / `GPUS` | monitor 列出的卡号，`0` 或 `0,1`；空或 `all` = 引擎自选。以后改它会重做模型的运行设置（文件保留） | 全部放得下的 |
| `GPU_ROLES` | 每张卡一个角色，`1=main,0=helper`（`main`、`helper`、`off`；没指名的卡是 off；不与 `GPU` / `GPUS` 同用）。传给 `launch --gpu-roles`；见 [MULTI_GPU.md](MULTI_GPU.md) | 无 |
| `TUNE` | `quick`（运行时取决于硬件与负载）、`thorough`、`skip`；做一次并保留在 preset 里（`RETUNE=1` 重新调优） | `skip` |
| `API_KEY` / `API_KEY_FILE` | 客户端必须发送的密钥（[下面](#api-密钥)）；文件形式供 Docker secrets 用 | 为你生成 |
| `TUNE_ALLOW_SMALL` | `1` 把 `--tune-allow-small` 传给 `launch`（允许在小卡上调优） | `0` |
| `PORT` | 容器里的端口 | `8080` |
| `PRESET` | `/data` 里的 preset 名 | `docker` |
| `ALLOW_ENGINE_UPDATE` | `1` 让容器从更新源取更新的引擎（默认容器保留随镜像的引擎，并把版本记在 `/data/state/engine-version.json`） | `0` |
| `STRATA_SET` | 高级引擎设置，空格分隔，像 `strata launch --set`（`"prefill=65536 STRATA_PIN_BY_NEED=1"`） | 无 |

路由尾部跳过（跳过模型里很少用的部分）在容器里是关的，与别处一样。`STRATA_SET="STRATA_ROUTE_TAIL_SKIP=7"`
打开它；两种选择的数字在 [DETAILS.md](../docs/DETAILS.md#route-tail-skip-strata_route_tail_skip-off-by-default-since-0217) 里。

你的选择作为 preset 保存在卷里。不带设置再次启动会用保存的 preset；带设置启动则它们替换保存的（调优结果保留）。
要改一样东西，用新变量重建容器；模型与调优留在 `/data`。别的：`docker exec strata strata launch --help`，或
`docker run --rm IMAGE strata launch --plan --family qwen --model q2_0` 看某个选择会做什么而不启动任何东西。

卷 `/data` 里有什么：`Strata-data/`（模型文件、准备包）、`state/`（preset、调优、密钥）、`install/`
（运行设置与日志）、`home/`。引擎与 Terminal 在镜像里，所以更新镜像从不碰你的文件。

要把这一切放在大磁盘上，挂载那里的一个文件夹代替命名卷：`-v /mnt/big/strata:/data`（文件夹必须对容器用户可写）。
容器里别处不会写大的东西。

### 你已有的文件

把放有模型 `.gguf`、`.strata` 或 Hugging Face `.safetensors` 文件的文件夹只读挂载进来并指名它：`-v /srv/gguf/IQ3_XXS:/models:ro -e MODEL_PATH=/models
-e FAMILY=qwen -e MODEL=IQ3_XXS`（或例如 `-v /srv/inkling2:/models:ro -e MODEL_PATH=/models -e FAMILY=inkling-2-mini -e MODEL=SQ-10`）。模型本身不会下载；
任何准备包都在卷里做。

- 文件夹直接放一个模型的文件（`...-00001-of-00002.gguf`、`Inkling-2-Mini-SQ-10.strata` 或 `model*.safetensors` + `config.json`），
  不是一个装文件夹的文件夹。如果你挂载了父文件夹，容器会说明 `MODEL_PATH` 里该指名哪个子文件夹。
- 文件夹必须已挂载：不在容器里的 `MODEL_PATH`、或没有 `.gguf`、`.strata`、`.safetensors` 文件的文件夹，
  会让启动带着一条消息立即停止，且不下载任何东西。
- 只读（`:ro`）就行。写到卷里的东西相对模型很小：用 IQ3_XXS 文件测量，准备包 1.5 GB（引擎从你的 GGUF 文件读专家）、
  DFlash2 drafter 磁盘上 0.8 GB（下载 1.2 GB，取一次），`VISION=on` 时读图器 0.9 GB：整个卷 3.1 GB。
  改用 MTP 草稿层作 drafter（`DRAFTING=mtp`）时该层约 6 GB，取一次。`VISION=off` 跳过读图器。
- 指向文件的链接在链接目标也被挂载、且设了 `MODEL` 时可用（不设 `MODEL`，Strata 自己识别文件、不跟随链接）。
- 不设 `MODEL_PATH` 时，你手工放进卷里的文件（`/data/Strata-data/models/<模型文件夹>/`）也会被找到，
  只要它们有发布的名字。

## API 密钥

服务器监听容器内**每个**地址（这就是发布端口能用的原因），而没有密钥时 Strata 不会为本机以外服务。
所以密钥总是开着的：

- **你设它**：用 `API_KEY`（16 个字符或更多；`openssl rand -hex 24` 生成一个）或 `API_KEY_FILE`。
- **你没设**：首次启动生成一个、保存在卷里，日志告诉你怎么显示它：
  `docker exec strata strata launch --show-key --preset docker`。

把端口发布为 `-p 127.0.0.1:8080:8080` 让它留在这台电脑上。只有当别的电脑应该访问它时才发布为
`-p 8080:8080`（或绑定 `0.0.0.0`），并且用你自己选的密钥。密钥太短时 Strata 在日志里警告。每个请求
必须发送 `Authorization: Bearer <key>`；`GET /health` 不需要密钥就回答。

## 连接你的编程应用

从容器外，地址是发布的端口、密钥是你的：

- OpenAI 兼容应用：base URL `http://127.0.0.1:8080/v1`，API key = 你的密钥，模型名来自 `GET /v1/models`。
- Anthropic 兼容应用（Claude Code）：base URL `http://127.0.0.1:8080`，同一个密钥。

`strata connect` 为 OpenCode、Codex CLI、Claude Code、oh-my-pi、pi、Hermes Agent 与 OpenClaw 写设置文件，
并检查一个提示词与一次工具调用能工作。**容器内**它替你填好密钥与模型：

```sh
docker exec strata strata connect opencode          # prints the file and the environment
docker exec strata strata connect opencode --check  # one prompt and one tool call, the way that app sends them
```

它打印 `http://127.0.0.1:8080`，那是容器*内部*的地址；在你的电脑上用发布的地址
（`-p 127.0.0.1:9000:8080` 使它成为 `http://127.0.0.1:9000`）。如果你的编程应用在你的电脑上运行，在那里装 `strata`
Terminal（[TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md)）并运行 `strata connect opencode --url http://HOST:8080 --key <你的密钥>`。

## 看住它，停掉它

```sh
docker logs -f strata                       # what it is doing (the first start: the download)
docker exec -it strata strata monitor       # the live monitor (q leaves it, the server keeps running)
docker exec strata strata monitor --once    # one snapshot, for scripts
docker ps                                   # "healthy" once the model is loaded; "starting" while it downloads or loads
docker stop strata                          # drains, unloads the model, frees the graphics memory, exits 0
docker start strata                         # serving again in about a minute: the model and your choices are in the volume
```

健康检查带密钥问 `GET /v1/models`。首次下载期间容器显示 `starting`，不是 `unhealthy`。
`docker stop` 发 SIGTERM；容器运行 `strata launch --stop`，所以引擎能妥善释放它的内存。给它时间
（`--stop-timeout 120` 或 compose 的 `stop_grace_period: 2m`）：默认 10 秒下大模型可能被杀（exit 137）。

## 更新

```sh
docker pull ghcr.io/niko1221/strata:0.2.20-cuda13      # the new tag (or :latest-cuda13; with a self-built image, build it again instead)
docker stop strata && docker rm strata
# run the same docker run command again with the new tag (compose: docker compose pull && docker compose up -d)
```

模型、准备包、你的 preset 与调优留在卷 `strata-data` 里；什么都不会再下载。新引擎可能让旧的调优结果
没那么有用：用 `-e TUNE=quick -e RETUNE=1` 启动一次重新调优。容器内的 `strata update` 不是更新的路子：
引擎是镜像的一部分。

## 疑难解答

**"The engine in this image does not match this computer's graphics card"** 或容器在启动时就停止。
卡对容器不可见，或镜像是给别的卡的。检查[下面的命令](#每张卡一条命令)里适合你卡的选项，以及
[哪张卡用哪个镜像](#哪张卡用哪个镜像)里的表。

**NVIDIA：`could not select device driver "" with capabilities: [[gpu]]`，或 `docker: Error response from daemon: unknown or
invalid runtime name: nvidia`。** NVIDIA Container Toolkit 缺失，或没告诉 Docker 它在哪：

```sh
sudo apt install nvidia-container-toolkit          # or your distribution's package; see NVIDIA's install guide
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
docker run --rm --gpus all ubuntu nvidia-smi       # must list your card
```

用 Podman 时用 CDI：`sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml`，然后 `--device nvidia.com/gpu=all`。如果 Podman
读不到那个文件（Ubuntu 24.04 的 Podman 4.9），见下面的 [Podman](#podman-rootless-on-ubuntu)。
如果容器内 `nvidia-smi` 能用但 Strata 说驱动太旧，那是你在驱动低于 580 时选了 `cuda13`：
用 `cuda12` 镜像或更新驱动。

**AMD：`/dev/kfd` 上 `Permission denied`，或找不到卡。** 容器需要设备文件，且你的用户（或容器用户）
必须被允许使用它们。加 `--device /dev/kfd --device /dev/dri` 与组
`--group-add video --group-add $(getent group render | cut -d: -f3)`（render 组的编号每台电脑不同，
所以用编号，不用名字）。`ls -l /dev/kfd /dev/dri/renderD*` 显示它们归谁。在带 SELinux（Fedora、RHEL）
仍拒绝设备文件的电脑上，给 `docker run` 加 `--security-opt label=disable`。

**Intel：找不到设备。** 像上面一样传 `--device /dev/dri` 与 `--group-add <render 组编号>`。Arc 卡需要主机上的
`i915` 或 `xe` 驱动（`ls /dev/dri/renderD*` 必须显示一个设备；`lspci -k | grep -A3 -i arc` 显示在用的驱动）。

**SELinux（Fedora、RHEL、Rocky）：你挂载的文件夹上 `Permission denied`。** 给挂载加 `:z`（共享）或 `:Z`（私有）：
`-v /srv/gguf/IQ3_XXS:/models:ro,z`。像 `strata-data` 这样的命名卷不需要什么。

**容器被杀或电脑开始 swap。** Strata 往 RAM 加载几十 GB：让容器不带内存限制、关掉其他大程序、
选更小的 `MODEL`（[MODELS.md](MODELS.md)）。看到内存限制时日志打印一条警告。

**`docker stop` 花了很久或以退出码 137 结束。** Docker 的时间用完时模型还在卸载。用
`--stop-timeout 120`（compose：`stop_grace_period: 2m`）。

**端口已被占用。** 发布另一个主机端口：`-p 127.0.0.1:9000:8080`（容器内仍是 8080）。

**首次启动说在下载但没有动静。** `docker logs -f strata` 每几秒显示百分比；
被中断的下载在你再次启动容器时从停下的地方继续。卷需要留出模型大小的空间
（日志会指名它）。

**"No MODEL was set"** 警告：没事，Strata 为你的卡选了模型；设 `MODEL` 自己选。

### Podman (rootless, on Ubuntu)

镜像在 Podman 下也能跑；上面命令里的 `docker` 换成 `podman`。在 Ubuntu 24.04、Tesla P100 与
`0.2.16-cuda12` 镜像上用 rootless Podman 4.9.3 测过：它能服务、回答聊天、工具调用与图片、干净停止（退出码 0，
显存重新释放）并从同一个卷再次启动。这样的电脑上有两件事与 Docker 命令不同。两件都是主机的事，不是
镜像的事。

**`Error: setting up CDI devices: unresolvable CDI devices nvidia.com/gpu=all`。** Podman 4.9 读 CDI 文件（`/etc/cdi/nvidia.yaml`），
但更新的 `nvidia-ctk` 写了一个它不认识的字段（`podman --log-level=debug run ...` 里的 `unknown field "additionalGids"`），于是它
忽略整个文件。更新的 Podman 能读。没有的话，像 toolkit 会做的那样传卡：你的卡设备文件（每卡一个
`--device /dev/nvidiaN`，加上三个共享的）与驱动库，只读，放在引擎寻找的名字上：

```sh
LIB=/usr/lib/x86_64-linux-gnu          # where your computer keeps them: ldconfig -p | grep 'libcuda.so.1'
GPU="--device /dev/nvidia0 --device /dev/nvidiactl --device /dev/nvidia-uvm --device /dev/nvidia-uvm-tools"
for lib in libcuda libnvidia-ml libnvidia-ptxjitcompiler libnvidia-nvvm; do
  [ -e $LIB/$lib.so.1 ] && GPU="$GPU -v $(readlink -f $LIB/$lib.so.1):$LIB/$lib.so.1:ro"
done
GPU="$GPU -v /usr/bin/nvidia-smi:/usr/bin/nvidia-smi:ro"
```

然后在 Docker 命令有 `--gpus all` 的地方用 `$GPU`：

```sh
podman run -d --name strata $GPU -p 127.0.0.1:8080:8080 \
  --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
  -v strata-data:/data -e FAMILY=qwen -e MODEL=IQ3_XXS -e API_KEY=$(openssl rand -hex 24) \
  ghcr.io/niko1221/strata:0.2.17-cuda12
```

如果没有卡进入容器，它的启动会用平实的话说明并停止（退出码 3），在任何下载之前。

**模型加载期间容器被杀（退出码 137，`podman logs` 里没有错误，`OOMKilled` 是 false）。** Ubuntu 的
`systemd-oomd` 在你的程序内存紧张 20 秒后结束它，而 rootless 容器活在你的用户管理器
（`user@<你的用户编号>.service`）之下，它在看着那里。加载比空闲 RAM 还大的模型会这样，尤其是
更早的启动把模型文件的副本留在了内存缓存里（测试电脑上 17 GB）。`podman ps` 甚至可能对进程已消失的容器继续说
"running"；`journalctl --user | grep "oomd killed"` 显示那次 kill。

- **自 0.2.17 起容器自己归还那块内存**，在引擎启动之前，并在日志里说明（`[strata] memory guard:
  freed 16 GB of memory that still held copies of this model's files ...`；`STRATA_OOMD_ROOM=0` 关掉它）。在一台 62 GB RAM、
  Tesla P100、启动必须先构建自己的包的电脑上测量：没有它时加载在 2 次启动中 2 次被结束，有它时 2 次
  启动中 2 次通过。
- 用旧镜像时，在 `podman run` 之前自己归还模型文件的缓存，无需 root（它只是忘掉磁盘文件的副本；
  不删除任何东西）：`for f in /srv/gguf/IQ3_XXS/*.gguf; do dd if=$f iflag=nocache count=0 status=none; done`（主机上的模型文件，
  卷文件夹里的大文件同理）。这就是 0.2.17 在容器内做的事；手工方式只在文件已准备好的卷上试过
  （2 次启动，都能服务）。
- `--cgroups=disabled` **不是**出路：Podman 带这个 flag 仍把它的 `conmon` 与容器放在用户管理器之下的
  `podman-<编号>.scope` 里（在 `/proc/<pid>/cgroup` 里查过），带它启动的容器也被 `systemd-oomd` 结束。
- Docker（rootful）把容器放在系统的 slice 里，`systemd-oomd` 默认不看那里；那种情况没测过。

## 从旧镜像来

0.1.x 镜像在 `docker build` 里编译引擎，用 `setup.py` 设置。新的从引擎包构建，经 `strata launch` 启动。
对应关系：

| 旧变量 | 现在 |
| --- | --- |
| `MODEL`、`FAMILY`、`CONTEXT`、`API_KEY`、`PORT`、`KV`、`GPU`、`GPUS`、`VISION` | 相同（`VISION` 取 `off\|on\|gpu\|cpu`；`no` / `yes` 仍能用） |
| `GGUF_DIR` | `MODEL_PATH`（旧名字仍能用） |
| `HOST` | 不需要：服务器监听容器内每个地址；用 `-p` 选择在哪里可达 |
| `LOW_RAM`、`RESIDENT_BUDGET_GIB`、`KV_STREAMING`、`LAYER_SPLIT`、`CONFIG`、`REINSTALL` | 带一条警告被忽略；引擎设置用 `STRATA_SET`，其余用 `strata launch --help` |

旧镜像的卷会被采用：首次启动把 `/data/models`、`/data/packs` 与 `/data/mtp` 移进
`/data/Strata-data`（卷内改名：不复制也不再下载任何东西，准备包保留）。旧的 `/data/config`
不被读；运行设置从文件重做。你自己挂载在那些位置之一的文件夹不受影响：把 `MODEL_PATH`
指向它。如果容器启动时模型文件还在 `/data/models`（你挂载在那里的文件夹，或一次失败的移动），
且 `MODEL_PATH` 没设，启动会**立即停止并说明文件在哪**：否则它会因为这张镜像不读那个地方
而重新下载模型，几十 GB。在 `MODEL_PATH` 里指名那个文件夹，或设 `ALLOW_DOWNLOAD=1` 照样下载。
容器名、卷与端口可以保持原样。

## 自行构建

这是为没有 registry 访问的电脑、或改了 Strata 之后拿到镜像的路子。你需要一个引擎包文件夹
（由 `tools/packaging/package_engine.py` 做出，或由 `strata update` 取进组件文件夹）与 Linux 上的 Docker：

```sh
tools/docker/build.sh --flavor cuda --engine ~/components/engine/<cuda13-package-folder> --tag strata:0.2.20-cuda13
tools/docker/build.sh --flavor hip  --engine ~/components/engine/<hip-rx9070-package-folder> --tag strata:0.2.20-rocm-gfx120x
tools/docker/build.sh --flavor sycl --engine ~/components/engine/<sycl-package-folder> --tag strata:0.2.20-sycl
```

`build.sh` 组装构建上下文（Terminal 的文件与包）并运行 `docker build`。构建按发布压缩包的样子做
Terminal（Python 3.12 与锁定的包，仅在构建时获取），然后在包进入镜像之前检查它：每个文件的 SHA-256，
以及它 import 的每个库都已打包或属于系统或图形驱动（`tools/packaging/binary_deps.py`）；最后在完成的
镜像里检查动态链接器能解析每个库。任何一项失败的包都会停止构建。任何东西都不推送。
`tools/docker/smoke-test.sh` 运行我们在真实卡上跑的检查（服务、密钥、聊天、工具调用、monitor、干净停止、
内存释放、重启）；变量见它的前几行。

**从源码。** 仓库里的 `docker build -t strata:src --build-arg STRATA_COMMIT=$(git rev-parse HEAD) -f tools/docker/Dockerfile.src .`
在 Docker 里编译 CUDA 13 引擎（`strata`，默认另加形状引擎 `strata-hy4` 与 `strata-inkling`；传 `--build-arg BUILD_HY4=0`
或 `--build-arg BUILD_INKLING=0` 省略它们），打包进 `/opt/strata/components/engine/` 与 `/opt/strata/components/shapes/`，
放进同一种镜像（只为一张卡用 `--build-arg CUDA_ARCHITECTURES=89`，快得多）。源码 Dockerfile 不是现成镜像的
那个，所以用 `-f` 指名；构建然后从 `tools/docker/Dockerfile.src.dockerignore` 取它的忽略列表。`.git` 不被拷进构建，
所以 commit 以 `STRATA_COMMIT` 进来；没有它 Terminal 阶段停止。为 GTX 10、P100 或 V100 构建时用 CUDA 12 变体：
`docker build -t strata:src-cuda12 --build-arg STRATA_COMMIT=$(git rev-parse HEAD)
-f tools/docker/Dockerfile.src --build-arg CUDA_IMAGE=nvidia/cuda:12.9.2-devel-ubuntu24.04 --build-arg CUDA_ARCHITECTURES="60;61;70;75;80;86;89" .`
（列出低于 75 的架构时构建自己打开 Pascal / Volta 代码，并以驱动 575.51 把包命名为 `cuda12`）。读图器随它
而来：它与引擎为同样的架构构建（原生 `sm_60` / `sm_61` 代码，不只 PTX），`--build-arg BUILD_VISION=0` 为纯文本包
把它排除。CUDA 12 读图器在 2026-11-15 于 Tesla P40（sm_61、驱动 580.178.04）上检查过：用 `--tower own` 它在卡上
加载并以 12.6 s 读了一张 1,024-token 图片，2026-11-16 又在 Tesla P100（sm_60）与 Tesla V100（sm_70）上，
那个镜像还服务了一个模型并经它的 API 回答了一张图片。AMD 与 Intel 的源码构建见 [AMD_HIP.md](AMD_HIP.md)
与 [INTEL.md](INTEL.md)；然后用 `tools/packaging/package_engine.py` 打包结果并使用 `tools/docker/build.sh`。

## 发布镜像（维护者）

镜像从**某个发布的引擎包**构建，绝不从 runner 上的构建，所以镜像恰好持有签名更新源指名的那些文件。
什么都不会自行发布：维护者在拥有者同意后启动 workflow。

1. 先做发布（它的 `strata-feed.json`、`strata-feed.json.sig` 与引擎压缩包必须在 GitHub release 上）。
2. GitHub，**Actions、Docker images、Run workflow**（[.github/workflows/docker-images.yml](../.github/workflows/docker-images.yml)；
   该文件必须在默认分支上才会显示）。输入：release tag（`v0.2.20`）、flavor（留空：release 有包的每个 flavor）、
   **push** 与 **latest**。先用 **push off** 跑一次：它构建每个镜像但不发布任何东西（演练）。
3. 再用 **push on** 跑一次。它用 job 的 `GITHUB_TOKEN`（`packages: write`）登录 `ghcr.io` 并推送
   `ghcr.io/niko1221/strata:0.2.20-<flavor>` 与 `latest-<flavor>`。预发布版把 **latest** 关掉。
4. 第一次推送把每个包创建为私有。在仓库的 Packages 里打开每个包，**Package settings、Change
   visibility、Public**，并检查它链接到了仓库（镜像带有 `org.opencontainers.image.source` label）。
5. 从一台没有登录的电脑检查一次拉取：`docker pull ghcr.io/niko1221/strata:0.2.20-cuda13`。

对每个 flavor，job 运行 [docker/fetch-engines.py](../tools/docker/fetch-engines.py)，它读 release 的签名源
（`terminal/strata_control/update_keys.json` 里的 Ed25519 密钥）、下载包，并检查压缩包的
大小与 SHA-256、manifest hash、包签名与每个文件的 hash，与 `strata update` 做的一模一样；失败的包
在任何东西构建之前就停止 job。[docker/build.sh](../tools/docker/build.sh) 然后构建镜像（并在构建里再检查
一次包），job 启动镜像一次，看里面的 Terminal 能运行。

| Flavor（tag 后缀） | release 源里的引擎包 |
| --- | --- |
| `cuda13` | `linux-x86_64`，cuda，variant `cuda13` |
| `cuda12` | `linux-x86_64`，cuda，variant `cuda12` |
| `rocm-gfx120x` | `linux-x86_64`，hip，variant `rx9070`（gfx1200 / gfx1201） |
| `rocm-gfx110x` | `linux-x86_64`，hip，variant `rx7900`（gfx1100 / gfx1101 / gfx1102） |
| `rocm-gfx1151` | `linux-x86_64`，hip，variant `halo`（Strix Halo，gfx1151） |
| `sycl` | `linux-x86_64`，sycl；仅当源里列了它 |

源里没有包的 flavor 被跳过，日志里有一行。同样的步骤在一台装了 Docker 的 Linux 电脑上运行：
`tools/docker/publish.sh --release-tag v0.2.20` 构建一切但不推送；加 `--push`（在 `docker login ghcr.io` 之后）发布。
镜像在没有显卡的 runner 上运行，所以卡检查（`tools/docker/smoke-test.sh`）仍是在有卡的电脑上手工的一步。

## 已知限制

- 仅 Linux x86-64 主机。Windows 上的 Docker 只能到 NVIDIA 卡；Mac 上的 Docker 用不了 GPU。
- 镜像在容器内以 `root` 运行（GPU 设备文件、页锁定内存）。在像你信任应用那样信任它的电脑上
  运行容器；不要挂载你不希望它读的文件夹。
- Arc 卡需要已准备好的模型文件（见 [Intel](#intel-arc)）。
- AMD **RX 7000**（gfx110x）与 RDNA 3 核显：gfx110X 镜像为 gfx1100 / 1101 / 1102 构建（RX 7900、7800、7700、7600）。
  Radeon 780M（gfx1103）是实验性的，有自己的引擎包，不在这些镜像里。

## History / older measurements

**在真实卡上测过。** 检查（`tools/docker/smoke-test.sh`）：容器能服务、`GET /v1/models` 回答（并拒绝不带
密钥的请求）、一个单词的聊天与一次工具调用能工作、`docker exec strata monitor --once` 能工作、`docker stop`
以退出码 0 结束它且显存重新释放，以及第二次启动复用保存的 preset。

| 日期 | 镜像构建自 | 卡 | 结果 |
| --- | --- | --- | --- |
| 2026-11-23 | 0.2.20 发布镜像（引擎 0.1.66，捆绑全部三个引擎 `strata`、`strata-hy4`、`strata-inkling`） | `0.2.20-cuda13` 在 2x RTX A4000（驱动 580.178.04、Podman 4.9.3）上；`0.2.20-rocm-gfx120x` 在 Radeon AI PRO R9700（gfx1201、Podman 4.9.3）上；`0.2.20-sycl` 镜像已检查 | 三个捆绑引擎都验证过（`ldd` 干净、签名 manifest），`strata launch --plan` 在 Qwen3.8、Qwen3.6、Hy4-Flash 与 Inkling-2-Mini 上都通过。实际服务通过：RTX A4000 上的 `Qwen3.6-35B-A3B-UD-Q4_K_XL`（89 s 就绪、无密钥时 `401`、`healthcheck.sh`、聊天、`monitor --once`、`connect opencode`、SIGTERM 干净停止 4 s、退出 0），R9700 上的 `Inkling-2-Mini-SQ-10`（21 s 就绪、无密钥时 `401`、`healthcheck.sh`、`pong` 聊天、`monitor --once`、`connect opencode`、SIGTERM 干净停止 <1 s、退出 0）。 |
| 2026-10-19 | 0.2.0-beta 引擎包（引擎 0.1.45.3），取来并对照签名源检查 | `cuda13` 与 `cuda12` 在一块 RTX A4000（驱动 580）上；`rocm-gfx120x` 在一块 Radeon AI PRO R9700 上 | 全部通过。带准备好的文件，`docker run` 后 71-161 s 服务；`docker stop` 花 4-5 s、退出码 0。`rocm-gfx110x` 与 `rocm-gfx1151` 通过了包与库检查，但没有在卡上运行。在没有 AMD 卡的电脑上，`rocm-gfx120x` 容器说引擎与卡不匹配并以退出码 3 退出。 |
| 2026-10-17 | 0.1.45 引擎包 | RTX 3060（`cuda13`、`cuda12`）、Radeon AI PRO R9700（`rocm-gfx120x`）、Intel Arc Pro B70（`sycl`） | 每个都通过全部检查。没在卡上运行：Pascal / Volta 上的 `cuda12`（它在 RTX 3060 上运行过）、`rocm-gfx110x`（RX 7000）。 |