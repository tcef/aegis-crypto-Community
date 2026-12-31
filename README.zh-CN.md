# AEGIS 社区版 — 大模型资产安全保护

<p align="center">
  <a href="https://github.com/tcef/aegis-crypto-Community/releases/latest"><b>⬇️ 下载社区版（免费）</b></a>
  <br>
  <a href="https://atomgit.com/aegiscrypto/aegis-crypto-Community"><b>⬇️ 国内镜像下载（AtomGit）</b></a>
</p>

把模型文件加密后直接部署成推理服务：用到哪解到哪、明文不全量落盘、拷走的文件在别的机器上用不了。

> 英文文档 / English documentation：[README.md](README.md)
>
> 💬 反馈：aegiscrypto@139.com · [报告 Bug](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md) · [功能建议](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)

---

## 它能做什么

AEGIS 是一款面向 **AI 模型资产安全保护** 的工具。大模型从训练、微调到上线，需要投入大量算力、数据与时间，模型文件本身即是核心资产。AEGIS 通过加密保护、安全部署与授权管理，让模型资产从存储、传输到部署的全链路都处于保护之下，防止未授权访问、复制与盗用。

## 你遇到的问题

- **投入巨大**：模型文件是开发者与企业的核心资产。
- **复制成本极低**：一次 `scp`、一个 U 盘、一次备份外带，模型就被拿走了。
- **整包加密的短板**：传统「整包加密、运行时全量解密」在部署那一刻就把完整明文放进了内存，保护交给了部署环境。

## 它如何保护你

AEGIS 把保护拆成四个控制点：

| 控制点 | 说明 |
|---|---|
| 🔐 **加密存储** | AES-256-GCM 认证加密，内容不再以明文存在，文件名哈希化 |
| 🧠 **选择性还原** | 部署时用到哪解到哪，明文不全量落盘 |
| 🔑 **双因子密钥** | 密钥文件 + 口令缺一不可，支持硬件绑定 |
| 🖥️ **无缝部署** | Ollama / OpenAI 兼容接口，CLI / UI / Python SDK |

## 威胁模型（它做什么、不做什么）

| 你关心的问题 | AEGIS 的回答 |
|---|---|
| 文件被拷走了怎么办？ | 认证加密 + 哈希命名：无密钥不可读，从目录也无法判断哪个是有价值的模型。 |
| 部署运行时会泄露吗？ | 选择性还原 + 三档驻留，把「完整、瞬时的全量明文窗口」拆成「局部、限时的片段窗口」。 |
| 拷到别的机器能用吗？ | 密钥口令包裹 + 设备绑定授权：文件可得，不可用。 |
| 和磁盘加密有什么区别？ | 磁盘加密是文件系统层全量解密挂载；AEGIS 是选择性片段还原 + 授权绑定，明文不全量出现。 |

### 我们主动说边界

不吹「绝对安全」。以下条件会让保护效果降级，写在这里是想和用户站在同一侧：

1. **进程内存 dump** 依然能抓到正在参与计算的明文片段——本方案缩小暴露窗口，不是对抗内存取证的银弹。
2. **索引结构** 可能泄露模型规模、分层等结构信息，这是一个开放问题。
3. **密钥和口令同时丢失 = 无法恢复**，这是设计约束。
4. **哈希文件名** 只是降低「按名定位」的信息优势，文件大小、目录结构仍会泄露信息。
5. **未安装加速组件时自动回退全量解密**——功能与安全性不变，内存占用升高。

## 快速开始

### 安装

**Linux / macOS**

```bash
wget https://github.com/tcef/aegis-crypto-Community/releases/latest/download/aegis-free-international-linux-x64.tar.gz
# macOS (Apple Silicon): .../aegis-free-international-macos-arm64.tar.gz
# macOS (Intel):         .../aegis-free-international-macos-x64.tar.gz

tar -xzf aegis-free-international-linux-x64.tar.gz
cd aegis-free-international-linux-x64/
./aegis version
```

**Windows**

```powershell
Invoke-WebRequest -Uri https://github.com/tcef/aegis-crypto-Community/releases/latest/download/aegis-free-international-windows-x64.zip -OutFile aegis.zip
Expand-Archive aegis.zip
```

### 图形界面（UI）

```bash
./aegis ui   # 自动打开浏览器（监听 127.0.0.1:7878）
```

图形界面内置了详细的使用说明：CLI 命令参考、API 文档、部署与 GPU 规划等。

### 基本使用（命令行）

**1. 加密模型**

```bash
./aegis encrypt ~/models/<模型目录> ~/aegis_models/<模型>_encrypted \
  --generate-key ~/aegis_models/<模型>.keywrap --force
```

`encrypt` 会自动检测目录 / 单文件 / GGUF，采用智能加密（感知模型结构、按片段独立加密并建立加密索引）。

**2. 解密还原**

```bash
# 智能加密产物：
./aegis decrypt ~/aegis_models/<模型>_encrypted ~/aegis_models/<模型>_decrypted \
  --key-file ~/aegis_models/<模型>.keywrap --force

# 标准加密产物：
./aegis standard-hzl-decrypt ~/aegis_models/<模型>_encrypted ~/aegis_models/<模型>_decrypted \
  --key-file ~/aegis_models/<模型>.keywrap --force
```

解密后可用 `sha256sum` 对比原文件，验证字节级一致。

**3. 查看版本 / 诊断**

```bash
./aegis version     # 查看版本与支持能力
./aegis diagnose    # 诊断输出（脱敏，用于问题定位）
```

## 加密方式选择

AEGIS 提供智能加密与标准加密两种方式，均采用相同的加密算法与密钥保护，均支持硬件绑定。

**推荐统一使用智能加密 + 智能部署**：部署时仅还原正在使用的片段、用后即释放，内存占用更低，并支持按部署环境选择加载模式（strict / pinned / resident）。

| 对比项 | 智能加密 ⭐ 推荐默认 | 标准加密（备选） |
|---|---|---|
| 部署时内存占用 | 低（选择性还原） | 高（整体载入） |
| 加载模式 | strict / pinned / resident 三档 | 不支持 |
| 加密 / 解密速度 | 稍慢（需建立索引） | 快 |

## 部署与推理服务

```bash
# 1) 加密并生成密钥（密码交互式输入两次）
./aegis encrypt ~/models/<模型目录> ~/aegis_models/<模型>_encrypted \
  --generate-key ~/aegis_models/<模型>.keywrap --force

# 2) 把加密目录与密钥文件一起拷贝到部署机（scp / U 盘均可）

# 3) 部署机启动推理服务（Ollama / OpenAI 兼容 API，默认端口 11434）
./aegis serve ~/aegis_models/<模型>_encrypted \
  --keywrap ~/aegis_models/<模型>.keywrap --device cpu
```

启动后即可调用：

```bash
ollama run default
# 或
curl http://127.0.0.1:11434/v1/models
```

驻留档位（仅智能加密产物支持）：

```bash
./aegis serve ... --stream-mode strict    # 逐层加载释放，内存占用最低
./aegis serve ... --stream-mode pinned    # 默认，平衡
./aegis serve ... --stream-mode resident  # 完整驻留，加载最快
```

> ⚠️ 智能加密的 GGUF 产物用 `--device cuda` 部署时，**必须**同时显式 `--stream-mode resident`，否则服务拒绝启动。

停止服务：

```bash
./aegis serve-stop    # 或前台 Ctrl+C，或在 UI 部署页点「停止」
```

> 部署机需 Python ≥ 3.10，并安装发布包 `python/` 目录内的组件（核心组件必装、加速组件推荐）。

### GPU 部署（可选）

```bash
./aegis serve ~/aegis_models/<模型>_encrypted \
  --keywrap ~/aegis_models/<模型>.keywrap --device cuda
```

部署前可用 `./aegis gpu identify` 识别本机 GPU、`./aegis gpu recommend` 规划 GPU 数量。

## 格式支持矩阵

| 格式 | 加密 | 选择性还原部署 |
|---|:---:|:---:|
| SafeTensors（.safetensors） | ✅ | ✅ |
| GGUF（.gguf，含分片） | ✅ | ✅ 层滑动窗口 |
| PyTorch-safetensors（.bin / .pt） | ✅ | ✅ |
| PyTorch-pickle（.pt / .pth / .ckpt） | ✅ | ❌ 内存整体重组 |
| ONNX（.onnx） | ✅ | ✅ 零落盘 |
| TensorFlow（.pb / checkpoint 分片） | ✅ | ❌ 内存整体重组 |

所有格式加密强度一致；「选择性还原」能力因格式而异，上表逐格声明。

## 实测数据

| 指标 | 数值 |
|---|---|
| 智能加密吞吐 | 204.5 MB/s（13.49 GB 模型 / 14 文件） |
| 全量还原解密吞吐 | 259.3 MB/s |
| 完整性校验 | 14/14 通过 |
| 还原一致性 | 与原始文件字节级一致（1.00x） |
| 大模型部署 | 33B 量化模型在 32GB 内存 CPU 工作站稳定推理 |

*测试环境：Linux 单机、公开开源模型。*

## 核心能力

1. **模型资产加密保护** — 加密后的模型无法被未授权方读取、加载或使用。
2. **安全部署与推理** — 默认在内存中完成还原、不写入磁盘；兼容 Ollama / OpenAI 接口。
3. **授权分级管理** — 免费版、专业版、企业版三档，许可证绑定设备。
4. **生成内容水印** — 追踪内容来源、防止盗用与二次分发（不适用于模型文件本身）。
5. **高性能** — GPU 加速、多卡并行、多节点部署。
6. **智能加载** — 仅还原正在使用的部分，显著降低内存占用。
7. **跨平台** — Windows、macOS、Linux。
8. **易集成** — CLI、图形界面、Python SDK。
9. **内容不可辨识** — 明文与文件名均不可辨识，难以被定位价值。

## 社区版限制

社区版免费用于**本机部署**（推理服务仅监听本机地址）；部署到服务器、远程或多节点需**专业版及以上**。

专业版 Pro 额外提供：

- 服务器 / 远程 / 多节点部署
- 更多高级算法选项
- GPU 加速（CUDA/OpenCL）
- 优先技术支持

访问 https://aegis-crypto.com/pro 了解更多。

## 常见问题

**加密会改变我的模型精度或内容吗？**
不会。标准加密为整文件加壳，不解析模型内部；智能加密虽感知模型结构，但同样不改动模型数据本身。两种模式解密后的文件均与原始文件字节级一致（SHA-256 验证）。

**支持哪些模型格式？**
见上方「格式支持矩阵」。

**智能部署如何加速？**
部署机安装加速版推理组件后，推理时只还原正在使用的数据，加载更快、内存占用更低；未安装时自动回退全量解密，不影响功能与安全性。

**密钥丢失了怎么办？**
如果密钥文件及其密码都丢失，将无法恢复加密的模型——这是设计约束。请务必妥善保管：备份到安全位置、使用密钥管理系统、不要提交到版本控制。

## 反馈与支持

- 📮 邮箱：aegiscrypto@139.com
- 🐛 [报告 Bug](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md)
- 💡 [功能建议](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)

## 许可证

社区版 - 免费使用与分发。

---

**AEGIS — 大模型资产安全保护** - 保护您的 AI 模型资产 🔐
