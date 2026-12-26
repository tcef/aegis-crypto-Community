# AEGIS — 大模型资产安全保护系统 / AI Model Asset Protection System

<p align="center">
  <a href="https://github.com/tcef/aegis-crypto-Community/releases/latest"><b>⬇️ 点这里下载社区版 / Download Now</b></a>
</p>

把模型文件加密后直接部署成推理服务：用到哪解到哪、明文不全量落盘、拷走的文件在别的机器上用不了。
Encrypt your model files, then deploy them straight into an inference service — restore only what's in use, keep plaintext off disk, and make copied files unusable on other machines.

> 💬 **反馈与交流 / Feedback & Discussion**
> 📮 邮箱 Email：aegiscrypto@139.com
> 🐛 提交 Issue / Open an issue：[报告 Bug / Report bug](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md) · [功能建议 / Feature request](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)

---

## 产品定位 / Positioning

大模型从训练、微调到上线，需要投入大量算力、数据与时间，模型文件本身即是企业与开发者的核心资产。然而模型文件一旦被拷贝或泄露，投入即付诸东流。AEGIS 是一款面向 **AI 模型资产安全保护** 的工具，通过加密保护、安全部署与授权管理，让模型资产从存储、传输到部署的**全链路**都处于保护之下，防止未授权访问、复制与盗用。
Training, fine-tuning, and shipping a large model demands enormous compute, data, and time; the model file itself is the core asset. AEGIS is an **AI model asset security protection** tool that keeps that asset protected across storage, transfer, and deployment — against unauthorized access, copying, and theft.

## 你的模型正在裸奔 / Your Model Files Are Exposed

- **投入巨大 / Huge investment**：大模型的训练与微调需要大量算力、数据与时间，模型文件是开发者与企业的核心资产。
  Training and fine-tuning a large model demands enormous compute, data, and time; the model file is the core asset.
- **复制成本极低 / Trivial to copy**：部署到服务器、交付给客户，一次 `scp`、一个 U 盘、一次备份外带，模型就被拿走了。
  Once deployed or delivered, one `scp`, one USB stick, or one leaked backup is all it takes.
- **传统加密的新问题 / The problem with full-disk encryption**：整包加密、运行时全量解密——部署那一刻，完整明文就进了内存，保护交给了部署环境。
  Traditional "encrypt the package, decrypt fully at runtime" puts the complete plaintext into memory the moment you deploy.

**AEGIS 把保护拆成四个控制点 / AEGIS splits protection into four control points：**

| 控制点 / Control Point | 说明 / What it means |
|---|---|
| 🔐 **加密存储 / Encrypted storage** | AES-256-GCM 认证加密，内容不再以明文存在，文件名哈希化 / Authenticated encryption; content unreadable, filenames hashed |
| 🧠 **选择性还原 / Selective restoration** | 部署时用到哪解到哪，明文不全量落盘 / Only the parts in use are restored; plaintext never fully hits disk |
| 🔑 **双因子密钥 / Two-factor keys** | 密钥文件 + 口令缺一不可，支持硬件绑定 / Key file + passphrase, hardware binding supported |
| 🖥️ **无缝部署 / Seamless deployment** | Ollama / OpenAI 兼容接口，CLI / UI / Python SDK / Ollama & OpenAI compatible; CLI, UI, and Python SDK |

## 它如何保护你 / How It Protects You

| 你关心的问题 / Your concern | AEGIS 的回答 / The answer |
|---|---|
| 文件被拷走了怎么办？/ What if files get copied? | 认证加密 + 哈希命名：无密钥不可读，从目录也无法判断哪个是有价值的模型。/ Authenticated encryption + hashed names: unreadable and unidentifiable without the key. |
| 部署运行时会泄露吗？/ Does runtime leak? | 选择性还原 + 三档驻留（strict / pinned / resident），把「完整、瞬时的全量明文窗口」拆成「局部、限时的片段窗口」。/ Selective restoration + three residency modes split full-plaintext exposure into partial, time-boxed windows. |
| 拷到别的机器能用吗？/ Usable on another machine? | 密钥口令包裹 + 设备绑定授权：文件可得，不可用。/ Passphrase-wrapped keys + device-bound licensing: files obtainable, but unusable. |
| 和磁盘加密 / FUSE 有什么区别？/ How is it different from disk encryption? | 磁盘加密是文件系统层全量解密挂载；AEGIS 是选择性片段还原 + 授权绑定，明文不全量出现。/ Disk encryption mounts a fully decrypted filesystem; AEGIS restores selected segments with device binding — the full plaintext never appears. |

### 我们主动说边界 / Honest Boundaries

不吹「绝对安全」。以下条件会让保护效果降级，写在这里是想和用户站在同一侧：
No tool is "absolutely secure". These conditions degrade protection — stated up front:

1. **进程内存 dump** 依然能抓到正在参与计算的明文片段——本方案缩小暴露窗口，不是对抗内存取证的银弹。/ Process memory dumps can still capture plaintext segments in active use — this shrinks the exposure window, it is not an anti-forensics silver bullet.
2. **索引结构** 可能泄露模型规模、分层等结构信息，这是一个开放问题。/ The loading index may leak structural information (scale, layering) — an open problem.
3. **密钥和口令同时丢失 = 无法恢复**，这是设计约束。/ Losing both the key and the passphrase is unrecoverable — by design.
4. **哈希文件名** 只是降低「按名定位」的信息优势，文件大小、目录结构仍会泄露信息。/ Hashed filenames reduce, but do not eliminate, the information advantage.
5. **未安装加速组件时自动回退全量解密**——功能与安全性不变，内存占用升高。/ Without the accelerator component, the system falls back to full decryption — same function and security, higher memory use.

## 🚀 快速开始 / Quick Start

### 安装 / Install

#### Linux / macOS

```bash
# 社区版（国际版）下载，按平台选择 / Download the Community Edition (international), pick your platform
wget https://github.com/tcef/aegis-crypto-Community/releases/latest/download/aegis-free-international-linux-x64.tar.gz
# macOS (Apple Silicon):  .../aegis-free-international-macos-arm64.tar.gz
# macOS (Intel):          .../aegis-free-international-macos-x64.tar.gz

# 解压 / Extract
tar -xzf aegis-free-international-linux-x64.tar.gz

# 进入目录，二进制名为 aegis / Enter the directory; the binary is named aegis
cd aegis-free-international-linux-x64/
./aegis version
```

#### Windows

```powershell
Invoke-WebRequest -Uri https://github.com/tcef/aegis-crypto-Community/releases/latest/download/aegis-free-international-windows-x64.zip -OutFile aegis.zip
Expand-Archive aegis.zip
```

### 图形界面（UI）/ Graphical Interface

解压后运行图形界面（同一账号登录态，也可纯命令行使用）：
After extracting, launch the graphical interface (same login session; the CLI can also be used on its own):

```bash
./aegis ui   # 自动打开浏览器（监听 127.0.0.1:7878）/ Opens the browser automatically (listens on 127.0.0.1:7878)
```

> 图形界面内置了详细的使用说明：CLI 命令参考、API 文档、部署与 GPU 规划等均可直接在界面内查看。完整参数请以 UI 内的指南为准。
> The UI ships detailed built-in guides — CLI command reference, API docs, deployment, and GPU planning. For full parameters, refer to the in-UI guide.

### 基本使用（命令行）/ Basic Usage (CLI)

#### 1. 加密模型 / Encrypt a model

```bash
# 加密并生成密钥（推荐：密码保护，交互式输入两次密码）/ Encrypt & generate a key (recommended: password-protected; enter it twice)
./aegis encrypt ~/models/<模型目录> ~/aegis_models/<模型>_encrypted \
  --generate-key ~/aegis_models/<模型>.keywrap --force

# 使用已有密钥加密 / Encrypt with an existing key
./aegis encrypt ~/models/<模型目录> ~/aegis_models/<模型>_encrypted \
  --key-file ~/aegis_models/<模型>.keywrap --force
```

`encrypt` 会自动检测目录 / 单文件 / GGUF，采用智能加密（感知模型结构、按参数块独立加密并建立加密索引）。
`encrypt` auto-detects a directory / single file / GGUF, using smart encryption (structure-aware, per-segment encryption with an encrypted index).

#### 2. 解密还原 / Decrypt & restore

```bash
# 智能加密产物 / For smart-encrypted artifacts:
./aegis decrypt ~/aegis_models/<模型>_encrypted ~/aegis_models/<模型>_decrypted \
  --key-file ~/aegis_models/<模型>.keywrap --force

# 标准加密产物 / For standard-encrypted artifacts:
./aegis standard-hzl-decrypt ~/aegis_models/<模型>_encrypted ~/aegis_models/<模型>_decrypted \
  --key-file ~/aegis_models/<模型>.keywrap --force
```

解密后可用 `sha256sum` 对比原文件，验证字节级一致 / Verify byte-identical restoration with `sha256sum`.

#### 3. 查看版本 / 诊断 / Version & Diagnose

```bash
./aegis version     # 查看版本与支持能力 / Show version & capabilities
./aegis diagnose    # 诊断输出（脱敏，用于问题定位）/ Redacted diagnostics for troubleshooting
```

### 加密方式选择 / Choosing an Encryption Mode

AEGIS 提供智能加密与标准加密两种方式，均采用相同的加密算法与密钥保护，均支持硬件绑定。
AEGIS offers smart encryption and standard encryption. Both use the same encryption algorithms and key protection, and both support hardware binding.

**推荐统一使用智能加密 + 智能部署**：部署时仅还原正在使用的片段、用后即释放，内存占用更低，并支持按部署环境选择加载模式（strict / pinned / resident）。
**Smart encryption + smart deployment is recommended for everyone**: only the parts in use are restored during deployment and released afterwards, with lower memory usage and selectable loading modes (strict / pinned / resident).

标准加密仅在快速验证、或对加密耗时敏感时作为备选使用。
Standard encryption is a fallback for quick validation or when encryption time is critical.

| 对比项 / Item | 智能加密 ⭐ 推荐默认 / Smart ⭐ recommended | 标准加密（备选）/ Standard (fallback) |
|---|---|---|
| 部署时内存占用 / Deploy memory | 低（选择性还原）/ Low (selective restoration) | 高（整体载入）/ High (loaded whole) |
| 加载模式 / Loading modes | strict / pinned / resident 三档 / 3 modes | 不支持 / Not supported |
| 加密 / 解密速度 / Encrypt/decrypt speed | 稍慢（需建立索引）/ Slightly slower (indexing) | 快 / Fast |

## 🚀 部署与推理服务 / Deployment & Inference

AEGIS 的核心价值在于「加密 → 部署 → 安全调用」一条龙：加密产物可直接交给推理服务加载，默认配置下模型数据在内存中还原、不落盘。
AEGIS's core value is the end-to-end "encrypt → deploy → secure serving" flow: encrypted artifacts are loaded directly by the inference service, and by default model data is restored in memory without touching disk.

```bash
# 1) 加密并生成密钥（密码交互式输入两次）/ Encrypt & generate a key (enter the password twice)
./aegis encrypt ~/models/<模型目录> ~/aegis_models/<模型>_encrypted \
  --generate-key ~/aegis_models/<模型>.keywrap --force

# 2) 把 <模型>_encrypted 目录与 <模型>.keywrap 一起拷贝到部署机（scp / U 盘均可）
#    Copy the <模型>_encrypted dir and <模型>.keywrap to the deploy machine (scp / USB both fine)

# 3) 部署机启动推理服务（Ollama / OpenAI 兼容 API，默认端口 11434）
#    Start the inference service on the deploy machine (Ollama / OpenAI compatible, default port 11434)
./aegis serve ~/aegis_models/<模型>_encrypted \
  --keywrap ~/aegis_models/<模型>.keywrap --device cpu
```

启动后即可调用 / Once started, call it with:

```bash
# Ollama 客户端 / Ollama client
ollama run default

# 或 OpenAI 兼容接口 / or the OpenAI-compatible endpoint
curl http://127.0.0.1:11434/v1/models
```

驻留档位（仅智能加密产物支持）/ Residency modes (smart-encrypted artifacts only):

```bash
./aegis serve ... --stream-mode strict    # 逐层加载释放，内存占用最低 / Layer-by-layer, lowest memory
./aegis serve ... --stream-mode pinned    # 默认，平衡 / Default, balanced
./aegis serve ... --stream-mode resident  # 完整驻留，加载最快 / Fully resident, fastest loading
```

> ⚠️ 智能加密的 GGUF 产物用 `--device cuda` 部署时，**必须**同时显式 `--stream-mode resident`，否则服务拒绝启动。
> Smart-encrypted GGUF artifacts with `--device cuda` **must** explicitly pass `--stream-mode resident`, or the service refuses to start.

停止服务 / Stop the service:

```bash
./aegis serve-stop    # 或前台 Ctrl+C，或在 UI 部署页点「停止」/ or Ctrl+C in the foreground, or the Stop button on the UI Deploy page
```

> 部署机需 Python ≥ 3.10，并安装发布包 `python/` 目录内的组件（核心组件必装、加速组件推荐），详见包内《安装说明》。加速组件安装后加载更快、内存占用更低；未安装时自动回退，功能与安全性不变。
> The deploy machine needs Python ≥ 3.10 and the components in the release `python/` directory (core component required, accelerator recommended); see the bundled install guide. With the accelerator, loading is faster and memory usage lower; without it the system falls back automatically with no change in function or security.

### GPU 部署（可选）/ GPU Deployment (optional)

```bash
./aegis serve ~/aegis_models/<模型>_encrypted \
  --keywrap ~/aegis_models/<模型>.keywrap --device cuda
```

部署前可用 `./aegis gpu identify` 识别本机 GPU、`./aegis gpu recommend` 规划 GPU 数量。
Before deploying, use `./aegis gpu identify` to detect local GPUs and `./aegis gpu recommend` to plan the GPU count.

### SafeTensors 模型 → GGUF 加密（可选）/ SafeTensors → GGUF (optional)

多文件的 SafeTensors 模型，推荐先转成标准 GGUF 再加密（兼容性最好、支持选择性还原部署）：
For multi-file SafeTensors models, we recommend converting to a standard GGUF first (best compatibility, supports selective-restoration deployment):

```bash
./aegis st-to-gguf-encrypt ~/models/<HF模型目录> ~/aegis_models/<模型>_gguf_encrypted \
  --generate-key ~/aegis_models/<模型>.keywrap \
  --quantization q4_k_m --force
```

## 📦 格式支持矩阵 / Format Support Matrix

| 格式 / Format | 加密 / Encryption | 选择性还原部署 / Selective-restoration deployment |
|---|:---:|:---:|
| SafeTensors（.safetensors） | ✅ | ✅ |
| GGUF（.gguf，含分片 / incl. sharded） | ✅ | ✅ 层滑动窗口 / streaming |
| PyTorch-safetensors（.bin / .pt） | ✅ | ✅ |
| PyTorch-pickle（.pt / .pth / .ckpt） | ✅ | ❌ 内存整体重组 / in-memory reassembly |
| ONNX（.onnx） | ✅ | ✅ 零落盘 / zero disk writes |
| TensorFlow（.pb / checkpoint 分片 / sharded checkpoint） | ✅ | ❌ 内存整体重组 / in-memory reassembly |

> 所有格式加密强度一致；「选择性还原」能力因格式而异，上表逐格声明。标准加密（整文件）对任意格式均可用。
> Encryption strength is identical across formats; selective-restoration support varies by format, as declared above. Standard (whole-file) encryption works for any format.

## 📊 实测数据 / Measured Performance

社区版实测参考（实际速度受硬件与文件特性影响）/ Measured on the Community Edition (actual speed depends on hardware and file characteristics):

| 指标 / Metric | 数值 / Value |
|---|---|
| 智能加密吞吐 / Smart encryption throughput | 204.5 MB/s（13.49 GB 模型 / 14 文件） |
| 全量还原解密吞吐 / Full-restoration throughput | 259.3 MB/s |
| 完整性校验 / Integrity checks | 14/14 通过 / passed |
| 还原一致性 / Restoration fidelity | 与原始文件字节级一致（1.00x）/ byte-identical to the original (1.00x) |
| 大模型部署 / Large-model deployment | 33B 量化模型在 32GB 内存 CPU 工作站稳定推理 / 33B quantized model runs stably on a 32GB-RAM CPU workstation |

*测试环境 / Test env：Linux 单机、公开开源模型 / standalone Linux host, public open-source models.*

## 核心能力 / Core Capabilities

**1. 模型资产加密保护 / Model encryption**
对 AI 模型文件进行加密。加密后的模型无法被未授权方读取、加载或使用——即使文件被拷贝或窃取，没有密钥也无法还原。
Encrypts model files so unauthorized parties cannot read, load, or use them — even if copied, the model cannot be restored without the key.

**2. 安全部署与推理 / Secure deployment & inference**
加密后的模型可直接交给推理服务加载，默认配置下在内存中完成还原、不写入磁盘。推理服务兼容 Ollama / OpenAI 接口，可直接接入现有业务。
Encrypted models load directly into the inference service; restoration happens in memory by default without touching disk. Compatible with Ollama / OpenAI interfaces.

**3. 授权分级管理 / License & tiering**
免费版、专业版、企业版三档，按档位开放模型体量、GPU 数量、部署节点等能力。许可证绑定设备，换机需重新授权；解密还原可设置管理员授权。
Three tiers (free / pro / enterprise) open model size, GPU count, and deployment nodes per tier. Licenses are device-bound; restoration can require administrator approval.

**4. 生成内容水印 / Generated-content watermarking**
支持对生成内容添加水印，用于追踪内容来源、防止盗用与二次分发（不适用于模型文件本身）。
Adds watermarks to generated content to trace origin and deter redistribution (not applicable to model files themselves).

**5. 高性能 / High performance**
支持 GPU 加速、多卡并行、多节点部署，满足高并发、大规模场景下的推理性能需求。
GPU acceleration, multi-card parallelism, and multi-node deployment for high-concurrency inference.

**6. 智能加载 / Smart loading**
推理时仅还原正在使用的部分，显著降低内存占用，让更大体量的模型在有限资源下也能稳定运行。
Only the parts actually in use are restored, sharply reducing memory so larger models run on limited resources.

**7. 跨平台 / Cross-platform**
支持 Windows、macOS、Linux 三大平台，一套方案覆盖主流开发与部署环境。
Runs on Windows, macOS, and Linux — one solution for mainstream development and deployment environments.

**8. 易集成 / Easy integration**
提供命令行工具、图形界面与 Python SDK 三种使用方式，可轻松嵌入训练脚本、CI/CD 流水线与 Docker 部署。
Offers CLI, GUI, and a Python SDK, easily embedded into training scripts, CI/CD pipelines, and Docker deployments.

**9. 内容不可辨识 / Content obfuscation**
加密后的模型不再以明文形式存在，文件名也采用哈希等无意义命名——从内容到名称都无法判断其原本是什么模型，难以被他人分析或定位价值。即使文件被获取，也无法直接使用或还原。
Encrypted models no longer exist as plaintext, and file names use meaningless hashes — neither the content nor the name reveals what the model is. Even if obtained, the file cannot be used or restored directly.

## 🎯 核心特性 / Key Features

### ✅ 安全可靠 / Secure & Reliable
- **完整性验证 / Integrity verification**：SHA-256 哈希验证，确保解密后文件完整无损 / SHA-256 hash verification ensures the decrypted file is intact
- **中断恢复 / Interruption recovery**：支持 Ctrl+C 安全中断，自动清理临时文件 / Safe Ctrl+C interruption with automatic temp-file cleanup
- **密钥保护 / Key protection**：密钥加密保存，支持硬件绑定 / Keys are encrypted and can be hardware-bound

### ✅ 性能优异 / High Performance
- **高速加解密 / Fast**：硬件加速，加解密速度快 / Hardware-accelerated for fast encryption and decryption
- **大文件支持 / Large files**：轻松处理 GB 级模型文件 / Easily handles multi-GB model files
- **跨平台 / Cross-platform**：Windows、macOS、Linux 全平台支持 / Windows, macOS, Linux

### ✅ 易于集成 / Easy to Integrate
- **一行命令 / One command**：无需 SDK，无需依赖 / No SDK, no dependencies
- **无缝集成 / Seamless**：轻松嵌入训练脚本、Docker、CI/CD / Fits training scripts, Docker, CI/CD
- **一键部署 / One-click deploy**：加密产物直接交给推理服务安全加载 / Encrypted artifacts load directly into the inference service

## 📊 性能数据 / Performance

以下为社区版在常见环境下的参考耗时（实际速度受硬件与文件特性影响）：
Reference timings for the Community Edition on a common setup (actual speed depends on hardware and file characteristics):

| 文件大小 / File size | 加密耗时 / Encrypt | 解密耗时 / Decrypt |
|---------|---------|---------|
| 1 MB    | 7 ms    | 1 ms    |
| 100 MB  | 569 ms  | 383 ms  |
| 1 GB    | 6.8 s   | -       |

*测试环境 / Test env：Ubuntu 22.04，Intel i7-10700，16 GB RAM*

## 🎯 版本说明 / Editions

| 版本 / Edition | 仓库 / Repo | 说明 / Description |
|------|------|------|
| **社区版 Community** | [aegis-crypto-Community](https://github.com/tcef/aegis-crypto-Community) | 免费开放：加密、解密、本机部署推理等核心能力 / Free: core encryption, decryption & local inference deployment |
| **专业版 Pro** | 私有 / Private | 服务器与多节点部署、高级算法、GPU 加速、优先支持 / Server & multi-node deployment, advanced algorithms, GPU acceleration, priority support |
| **企业版 Enterprise** | 私有 / Private | 算力服务商定制，完整功能与专属支持 / Compute-provider custom, full features & dedicated support |

> **社区版限制 / Community Edition limits**：免费用于**本机部署**（推理服务仅监听本机地址）；部署到服务器、远程或多节点需**专业版及以上**。
> The Community Edition is free for **local deployment** (the service listens on local addresses only); server, remote, or multi-node deployment requires **Pro or above**.

本仓库公开发布**社区版**。专业版 / 企业版面向付费客户定向发布，升级无需重装（导入许可证即可生效）。
This repository publicly releases the **Community Edition**. Pro / Enterprise are distributed to paying customers; upgrading requires no reinstall (import a license to activate).

### 升级指南 / Upgrade Guide

**方式一：只导入许可证（多数情况，无需重装）/ Option 1: Import a license (most cases, no reinstall)**

以下需求，只需在「许可证」页面导入开发者签发的许可证文件即可：
For these needs, just import the license file issued by the developer on the "License" page:

- 部署到服务器（多节点）/ Deploy to servers (multi-node)
- 使用更大体量的模型 / Use larger models
- 使用更多 GPU 卡 / Use more GPU cards
- 去除生成内容中的水印 / Remove the watermark from generated content
- 续费或调整使用档位 / Renew or change your tier

**方式二：下载对应版本客户端（需要高级算法 / 多卡并行时）/ Option 2: Download the matching client (advanced algorithms / multi-card parallelism)**

从对应仓库下载客户端 → 解压后替换原客户端（只需替换一个程序文件）→ 原许可证、配置、数据全部保留，启动即自动识别。
Download the client from the corresponding repo → extract and replace the original client (one program file) → your license, configuration, and data are all preserved.

## 适用人群 / Who It's For

- **AI 开发者 / AI developers**：训练、微调模型后，需要保护模型资产、防止被复制盗用。
- **企业 / Enterprises**：需要对模型资产进行授权分发，按权限控制使用范围与期限。
- **算力服务商 / Compute providers**：需要为企业客户提供定制化的模型保护与授权方案。

## 支持范围 / Supported Scope

- **模型格式 / Model formats**：见上方格式支持矩阵 / See the format support matrix above。
- **运行环境 / Platforms**：Windows、macOS、Linux。/ Windows, macOS, and Linux.
- **部署方式 / Deployment**：本机、服务器、Docker 容器均可。/ Local machines, servers, and Docker containers.
- **调用接口 / Interfaces**：Ollama / OpenAI 兼容接口，可直接接入现有业务。/ Ollama / OpenAI-compatible interfaces for easy integration.

## 典型场景 / Typical Scenarios

1. **训练完成后立即加密 / Encrypt right after training**：一条命令完成加密，防止模型文件在存储与传输中被窃取。
   Encrypt with a single command right after training, preventing theft during storage and transfer.
2. **加密模型安全部署 / Secure deployment**：加密产物直接部署为推理服务，选择性还原、不落盘。
   Deploy encrypted models directly as an inference service; selective restoration, nothing written to disk.
3. **模型授权分发 / Authorized distribution**：将加密模型分发给客户或合作方，通过许可证控制使用权限与期限。
   Distribute encrypted models to customers or partners, controlling permissions and duration via licenses.

## 📖 集成示例 / Integration Examples

### 场景 1：训练完成后自动加密 / Scenario 1: encrypt right after training

```bash
# 原来的脚本 / Original:
python train.py && cp -r model_dir /release/

# 集成 AEGIS 后 / With AEGIS:
python train.py && ./aegis encrypt model_dir /release/model_encrypted \
  --generate-key /release/model.keywrap --force
```

### 场景 2：Python 脚本中调用 / Scenario 2: call from Python

```python
import subprocess, sys

def encrypt_model(input_dir, output_dir, key_path):
    """加密模型目录 / Encrypt a model directory"""
    result = subprocess.run(
        ["./aegis", "encrypt", input_dir, output_dir,
         "--generate-key", key_path, "--force"],
        capture_output=True, text=True,
    )
    if result.returncode != 0:
        print(f"加密失败 / Encrypt failed: {result.stderr}", file=sys.stderr)
        sys.exit(1)
    print(f"✓ 加密成功 / Encrypted: {output_dir}")
    print(f"✓ 密钥已保存 / Key saved: {key_path}")

def decrypt_model(input_dir, output_dir, key_path):
    """解密还原模型目录 / Decrypt & restore a model directory"""
    result = subprocess.run(
        ["./aegis", "decrypt", input_dir, output_dir,
         "--key-file", key_path, "--force"],
        capture_output=True, text=True,
    )
    if result.returncode != 0:
        print(f"解密失败 / Decrypt failed: {result.stderr}", file=sys.stderr)
        sys.exit(1)
    print(f"✓ 解密成功 / Decrypted: {output_dir}")
```

> 发布包内含官方 Python 组件（`python/aegis_crypto-*.whl`），需要更深度集成时建议直接使用，而非调用命令行。
> The release ships an official Python component (`python/aegis_crypto-*.whl`); for deeper integration, prefer it over calling the CLI.

### 场景 3：Docker 容器内部署 / Scenario 3: deploy in Docker

```dockerfile
FROM python:3.10-slim

# 复制 AEGIS 与推理组件 / Copy AEGIS and the inference components
COPY aegis /usr/local/bin/aegis
COPY python/ /opt/aegis-python/
RUN pip install "/opt/aegis-python/aegis_crypto-*.whl[serve]" && \
    pip install /opt/aegis-python/llama_cpp_python-*.whl

# 复制加密模型与密钥 / Copy the encrypted model and key
COPY <模型>_encrypted /models/
COPY <模型>.keywrap /run/secrets/

# 启动推理服务（密码经 Docker Secret 注入）/ Start the inference service (password via Docker Secret)
CMD ./aegis serve /models/ --keywrap /run/secrets/<模型>.keywrap \
    --password-file /run/secrets/<模型>_pass --host 0.0.0.0
```

```bash
# 构建镜像 / Build the image
docker build -t my-model-service .

# 运行容器（密码通过 Docker Secret 挂载为文件）/ Run (password mounted as a Docker Secret file)
docker secret create model_pass <(echo "your-password")
docker service create --name model-service --secret model_pass my-model-service
```

### 场景 4：CI/CD 流水线集成 / Scenario 4: CI/CD pipeline

```yaml
name: Train and Encrypt Model

on:
  push:
    branches: [main]

jobs:
  train:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Train model
        run: python train.py

      - name: Download AEGIS
        run: |
          wget https://github.com/tcef/aegis-crypto-Community/releases/latest/download/aegis-free-international-linux-x64.tar.gz
          tar -xzf aegis-free-international-linux-x64.tar.gz

      - name: Encrypt model
        run: |
          ./aegis-free-international-linux-x64/aegis encrypt model_dir model_encrypted \
            --generate-key key.keywrap --force

      - name: Upload encrypted model
        uses: actions/upload-artifact@v3
        with:
          name: encrypted-model
          path: |
            model_encrypted/
            key.keywrap
```

## 🔧 技术细节 / Technical Details

### 支持的加密算法 / Supported algorithms
- **AES-256-GCM**（默认 / default）
- **ChaCha20-Poly1305**
- 专业版 / Pro：更多高级算法选项（订阅后可见）/ More advanced algorithm options (available after subscription)

### 完整性验证 / Integrity verification
- 使用 SHA-256 哈希算法 / Uses SHA-256 hashing
- 加密时计算原始文件哈希 / Computes the original file hash on encryption
- 解密时自动验证文件完整性 / Verifies integrity automatically on decryption

### 中断恢复机制 / Interruption recovery
- 临时文件保护 / Temp-file protection
- Ctrl+C 信号处理 / Ctrl+C signal handling
- 自动清理临时文件 / Automatic temp-file cleanup

## ❓ 常见问题 / FAQ

### Q: 加密会改变我的模型精度或内容吗？/ Will encryption change my model's precision or content?

**A:** 不会。标准加密为整文件加壳，不解析模型内部；智能加密虽感知模型结构（用于建立索引与选择性还原），但同样不改动模型数据本身。两种模式解密后的文件均与原始文件字节级一致（SHA-256 验证）。
**A:** No. Standard encryption wraps whole files without parsing the model; smart encryption is structure-aware (for indexing and selective restoration) but likewise never alters model data. In both modes, decrypted files are byte-identical to the originals (verified by SHA-256).

### Q: 支持哪些模型格式？/ Which model formats are supported?

**A:** 见上方「格式支持矩阵」。加密支持 SafeTensors、GGUF、PyTorch、ONNX、TensorFlow 等；其中 SafeTensors / GGUF / ONNX / PyTorch-safetensors 支持选择性还原部署。
**A:** See the format support matrix above. Encryption supports SafeTensors, GGUF, PyTorch, ONNX, TensorFlow, and more; selective-restoration deployment is available for SafeTensors / GGUF / ONNX / PyTorch-safetensors.

### Q: 智能部署（智能加载）如何加速？/ How does smart deployment (smart loading) speed things up?

**A:** 部署机安装加速版推理组件（发布包 `python/` 目录内，一键 `pip install`）后，推理时只还原正在使用的数据，加载更快、内存占用更低。未安装时自动回退全量解密，不影响功能与安全性。
**A:** After installing the accelerated inference component (inside the release `python/` directory, one `pip install`), inference only restores the data actually in use — faster loading, lower memory. Without it, the system falls back to full decryption automatically, with no impact on function or security.

### Q: 加密后的文件大小会变化吗？/ Will the file size change after encryption?

**A:** 默认启用压缩，加密后文件大小通常与原始文件相近（取决于数据可压缩性），并会附加少量元数据与认证信息，对大文件影响可忽略不计。
**A:** Compression is enabled by default, so the encrypted size is usually close to the original (depending on compressibility), plus a small amount of metadata and authentication info — negligible for large files.

### Q: 密钥丢失了怎么办？/ What if I lose the key?

**A:** 如果密钥（`.keywrap` 文件）及其密码都丢失，将无法恢复加密的模型——这是设计约束而非缺陷。请务必妥善保管：
**A:** If both the key (`.keywrap` file) and its password are lost, the encrypted model cannot be recovered — a design constraint, not a defect. Keep them safe:
- 将密钥备份到安全的位置 / Back up the key to a secure location
- 使用密钥管理系统（如 AWS KMS、Azure Key Vault）/ Use a key management system (e.g. AWS KMS, Azure Key Vault)
- 不要将密钥提交到版本控制系统 / Never commit keys to version control

### Q: 社区版有什么限制？/ Are there limits in the Community Edition?

**A:** 社区版免费开放加密、解密、**本机部署推理**等核心能力（推理服务仅监听本机地址）。专业版 Pro 额外提供：
**A:** The Community Edition is free for core encryption, decryption, and **local inference deployment** (the service listens on local addresses only). Pro additionally offers:
- 服务器 / 远程 / 多节点部署 / Server, remote, and multi-node deployment
- 更多高级算法选项 / More advanced algorithm options
- GPU 加速（CUDA/OpenCL）/ GPU acceleration (CUDA/OpenCL)
- 优先技术支持 / Priority support

访问 https://aegis-crypto.com/pro 了解更多。 / Visit https://aegis-crypto.com/pro to learn more.

## 📝 反馈与支持 / Feedback & Support

遇到问题、功能建议或订阅专业版 / 企业版，欢迎邮件联系或提交 Issue / Found a bug, have a feature idea, or want to subscribe to Pro / Enterprise? Email us or open an issue:

- 📮 国内用户 / China：aegiscrypto@139.com
- 📮 国际用户 / International：aegiscrypto@139.com
- 🐛 [报告 Bug / Report a bug](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md)
- 💡 [功能建议 / Feature request](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)

## 📄 许可证 / License

社区版 - 免费使用与分发。
Community Edition — free to use and distribute.

---

**AEGIS — 大模型资产安全保护系统 / AI Model Asset Protection System** - 保护您的 AI 模型资产 / Protect your AI model assets 🔐
