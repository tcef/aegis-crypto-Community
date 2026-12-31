# AEGIS Community Edition (International) — AI Model Asset Protection

<p align="center">
  <a href="https://github.com/tcef/aegis-crypto-Community/releases/latest"><b>⬇️ Download the Community Edition (free)</b></a>
  <br>
  <a href="https://atomgit.com/aegiscrypto/aegis-crypto-Community"><b>⬇️ China mirror (AtomGit)</b></a>
</p>

> 🌍 **International Edition / 国外版** — English documentation for overseas users. For the Chinese (domestic) edition, see [README.zh-CN.md](README.zh-CN.md).

Encrypt your model files, then deploy them straight into an inference service — restore only what's in use, keep plaintext off disk, and make copied files unusable on other machines.

> 中文文档 / Chinese documentation：[README.zh-CN.md](README.zh-CN.md)
>
> 💬 Feedback：aegiscrypto@139.com · [Report a bug](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md) · [Feature request](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)

---

## What it does

AEGIS is an **AI model asset protection** tool. Training, fine-tuning, and shipping a model demands enormous compute, data, and time — the model file itself is the core asset. AEGIS keeps that asset protected across storage, transfer, and deployment against unauthorized access, copying, and theft.

## The problem

- **Huge investment** — a model file is the core asset, built with massive compute and time.
- **Trivial to copy** — once deployed or delivered, one `scp`, one USB stick, or one leaked backup is all it takes.
- **The full-decryption gap** — traditional "encrypt the package, decrypt fully at runtime" puts the complete plaintext into memory the moment you deploy.

## How it protects you

AEGIS splits protection into four control points:

| Control point | What it means |
|---|---|
| 🔐 **Encrypted storage** | AES-256-GCM authenticated encryption; content unreadable, filenames hashed |
| 🧠 **Selective restoration** | Only the parts in use are restored; plaintext never fully hits disk |
| 🔑 **Two-factor keys** | Key file + passphrase, with hardware binding |
| 🖥️ **Seamless deployment** | Ollama / OpenAI-compatible interface; CLI, UI, and Python SDK |

## Threat model (what it does and does NOT do)

| Your concern | The answer |
|---|---|
| What if files get copied? | Authenticated encryption + hashed names: unreadable and unidentifiable without the key. |
| Does runtime leak? | Selective restoration + three residency modes split full-plaintext exposure into partial, time-boxed windows. |
| Usable on another machine? | Passphrase-wrapped keys + device-bound licensing: files obtainable, but unusable. |
| How is it different from disk encryption? | Disk encryption mounts a fully decrypted filesystem; AEGIS restores selected segments with device binding. |

### Honest boundaries

No tool is "absolutely secure". These conditions degrade protection — stated up front:

1. **Process memory dumps** can still capture plaintext segments in active use — this shrinks the exposure window, it is not an anti-forensics silver bullet.
2. **The loading index** may leak structural information (scale, layering) — an open problem.
3. **Losing both the key and the passphrase is unrecoverable** — by design.
4. **Hashed filenames** reduce, but do not eliminate, the information advantage.
5. **Without the accelerator component**, the system falls back to full decryption — same function and security, higher memory use.

## Quick Start

### Install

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

### Graphical interface (UI)

```bash
./aegis ui   # opens the browser automatically (listens on 127.0.0.1:7878)
```

The UI ships built-in guides — CLI command reference, API docs, deployment, and GPU planning.

### Basic usage (CLI)

**1. Encrypt a model**

```bash
./aegis encrypt ~/models/<model_dir> ~/aegis_models/<model>_encrypted \
  --generate-key ~/aegis_models/<model>.keywrap --force
```

`encrypt` auto-detects a directory / single file / GGUF and uses smart encryption (structure-aware, per-segment encryption with an encrypted index).

**2. Decrypt & restore**

```bash
# Smart-encrypted artifacts:
./aegis decrypt ~/aegis_models/<model>_encrypted ~/aegis_models/<model>_decrypted \
  --key-file ~/aegis_models/<model>.keywrap --force

# Standard-encrypted artifacts:
./aegis standard-hzl-decrypt ~/aegis_models/<model>_encrypted ~/aegis_models/<model>_decrypted \
  --key-file ~/aegis_models/<model>.keywrap --force
```

Verify byte-identical restoration with `sha256sum`.

**3. Version & diagnose**

```bash
./aegis version     # show version & capabilities
./aegis diagnose    # redacted diagnostics for troubleshooting
```

## Encryption modes

AEGIS offers **smart encryption** and **standard encryption**. Both use the same algorithms and key protection, and both support hardware binding.

**Smart encryption + smart deployment is recommended**: only the parts in use are restored during deployment and released afterwards, with lower memory usage and selectable loading modes (`strict` / `pinned` / `resident`).

| Item | Smart ⭐ recommended | Standard (fallback) |
|---|---|---|
| Deploy memory | Low (selective restoration) | High (loaded whole) |
| Loading modes | strict / pinned / resident | Not supported |
| Encrypt/decrypt speed | Slightly slower (indexing) | Fast |

## Deployment & inference

```bash
# 1) Encrypt & generate a key
./aegis encrypt ~/models/<model_dir> ~/aegis_models/<model>_encrypted \
  --generate-key ~/aegis_models/<model>.keywrap --force

# 2) Copy the encrypted dir + keywrap to the deploy machine (scp / USB)

# 3) Start the inference service (Ollama / OpenAI compatible, default port 11434)
./aegis serve ~/aegis_models/<model>_encrypted \
  --keywrap ~/aegis_models/<model>.keywrap --device cpu
```

Call it with:

```bash
ollama run default
# or
curl http://127.0.0.1:11434/v1/models
```

Residency modes (smart-encrypted artifacts only):

```bash
./aegis serve ... --stream-mode strict    # layer-by-layer, lowest memory
./aegis serve ... --stream-mode pinned    # default, balanced
./aegis serve ... --stream-mode resident  # fully resident, fastest
```

> ⚠️ Smart-encrypted GGUF artifacts with `--device cuda` must explicitly pass `--stream-mode resident`, or the service refuses to start.

Stop the service:

```bash
./aegis serve-stop    # or Ctrl+C, or the Stop button in the UI
```

> The deploy machine needs Python ≥ 3.10 and the components in the release `python/` directory (core required, accelerator recommended); see the bundled install guide.

### GPU deployment (optional)

```bash
./aegis serve ~/aegis_models/<model>_encrypted \
  --keywrap ~/aegis_models/<model>.keywrap --device cuda
```

Use `./aegis gpu identify` to detect GPUs and `./aegis gpu recommend` to plan the count.

## Format support matrix

| Format | Encryption | Selective-restoration deployment |
|---|:---:|:---:|
| SafeTensors (.safetensors) | ✅ | ✅ |
| GGUF (.gguf, incl. sharded) | ✅ | ✅ streaming |
| PyTorch-safetensors (.bin / .pt) | ✅ | ✅ |
| PyTorch-pickle (.pt / .pth / .ckpt) | ✅ | ❌ in-memory reassembly |
| ONNX (.onnx) | ✅ | ✅ zero disk writes |
| TensorFlow (.pb / checkpoint) | ✅ | ❌ in-memory reassembly |

Encryption strength is identical across formats; selective-restoration support varies by format, as declared above.

## Measured performance

| Metric | Value |
|---|---|
| Smart encryption throughput | 204.5 MB/s (13.49 GB model / 14 files) |
| Full-restoration throughput | 259.3 MB/s |
| Integrity checks | 14/14 passed |
| Restoration fidelity | byte-identical to the original (1.00x) |
| Large-model deployment | 33B quantized model runs stably on a 32GB-RAM CPU workstation |

*Test env: standalone Linux host, public open-source models.*

## Core capabilities

1. **Model encryption** — encrypted models cannot be read, loaded, or used without the key.
2. **Secure deployment & inference** — restoration happens in memory by default without touching disk; Ollama / OpenAI compatible.
3. **License & tiering** — three tiers (free / pro / enterprise) open model size, GPU count, and deployment nodes; licenses are device-bound.
4. **Generated-content watermarking** — traces origin and deters redistribution (not applicable to model files themselves).
5. **High performance** — GPU acceleration, multi-card, multi-node.
6. **Smart loading** — only the parts in use are restored, sharply reducing memory.
7. **Cross-platform** — Windows, macOS, Linux.
8. **Easy integration** — CLI, GUI, and Python SDK for scripts, CI/CD, and Docker.
9. **Content obfuscation** — plaintext-free content and hash-based filenames make models unidentifiable.

## Community Edition limits

The Community Edition is free for **local deployment** (the service listens on local addresses only). Server, remote, or multi-node deployment requires **Pro or above**.

Pro adds:

- Server, remote, and multi-node deployment
- More advanced algorithm options
- GPU acceleration (CUDA/OpenCL)
- Priority support

Visit https://aegis-crypto.com/pro to learn more.

## FAQ

**Will encryption change my model's precision or content?**
No. Standard encryption wraps whole files without parsing the model; smart encryption is structure-aware but never alters model data. In both modes, decrypted files are byte-identical to the originals (SHA-256 verified).

**Which formats are supported?**
See the format support matrix above.

**How does smart deployment speed things up?**
After installing the accelerated inference component, inference only restores the data in use. Without it, the system falls back to full decryption automatically.

**What if I lose the key?**
If both the key and its password are lost, the model cannot be recovered — by design. Back up the key, use a key management system, and never commit keys to version control.

## Feedback & support

- 📮 Email：aegiscrypto@139.com
- 🐛 [Report a bug](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md)
- 💡 [Feature request](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)

If you tried it and hit an issue, please open a Discussion or Issue with: OS, version, model format, command, and error log.

## License

Community Edition — free to use and distribute.

---

**AEGIS — AI Model Asset Protection** — protect your AI model assets 🔐
