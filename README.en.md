# PlayAI

[中文](README.md)

**A multimodal AI chat app that runs large language models on your own device.**

Local inference works offline; your conversations never leave your machine.
Available on Windows / Linux / macOS / Android / iOS / HarmonyOS.

> **This repository only distributes executables and documentation — no source code.**
> PlayAI is proprietary software. Model weights are not bundled; download them in-app.

---

## Download

Current version: **1.0.7** (2026-11-20).

| Platform | Package | Notes |
|----------|---------|-------|
| Windows 10/11 (x64) | [PlayAI-1.0.7-win-x64.zip](../../releases/download/v1.0.7/PlayAI-1.0.7-win-x64.zip) | Portable build — unzip and run |
| Linux (x64) | [PlayAI-1.0.7-linux-x64.tar.gz](../../releases/download/v1.0.7/PlayAI-1.0.7-linux-x64.tar.gz) | Requires glibc ≥ 2.31 (Ubuntu 20.04+ / Debian 11+) |
| macOS 12+ | [PlayAI-1.0.7-macos-universal.zip](https://github.com/lishengting/PlayAI/releases/download/v1.0.7/PlayAI-1.0.7-macos-universal.zip) | Universal build (Intel / Apple Silicon); 124 MB exceeds Gitee's attachment limit, so the link points to GitHub; see [macOS install notes](MACOS_INSTALL.md) if Gatekeeper blocks it |
| Android 8+ | [PlayAI-1.0.7-android-arm64.apk](https://github.com/lishengting/PlayAI/releases/download/v1.0.7/PlayAI-1.0.7-android-arm64.apk) | arm64; the 155 MB APK exceeds Gitee's 100 MB attachment limit, so it links to GitHub. Also available on Google Play / Huawei AppGallery |
| iOS 14+ | App Store | |
| HarmonyOS 6+ | Huawei AppGallery | |

Checksums: [SHA256SUMS.txt](../../releases/download/v1.0.7/SHA256SUMS.txt). See the [Releases](../../releases) page for all versions.

> If Windows SmartScreen shows a warning on first launch, choose
> "More info → Run anyway". Since 1.0.7 the macOS build is signed with a
> Developer ID and notarized by Apple, so it should open normally on a double
> click; if Gatekeeper still blocks it, see
> [macOS install notes](MACOS_INSTALL.md).

---

## Features

- **Local LLM inference** — run quantized models directly on the device with
  streaming output and visible thinking; fully offline, conversations stay local
- **Cloud model support** — works with any OpenAI-compatible endpoint and
  multiple providers/keys; images, video and audio can be attached to messages
- **Multi-agent conversations** — attach several agents to one conversation,
  each with its own model, prompt, sampling params, voice and font; supports
  @-mention routing and multi-round discussion
- **Multimodal** — image understanding, video frame understanding, speech to
  text, text to speech, voice cloning, local or cloud text-to-image, cloud
  text-to-video
- **Content creation** — built-in doodle and drawing panels; export drawings as images
- **Your data** — export conversations as Markdown / JSON / archive with images;
  password-encrypted backup and restore; global search across conversations
- **Multi-user** — isolated per-user data spaces, optional password protection,
  usage statistics that survive conversation deletion

---

## Getting started

1. Download the package for your platform and install/unzip it
2. On first launch a guide appears: choose "download a local model" or
   "connect a cloud model service"
3. Start chatting

**Local models** work fully offline once downloaded. **Cloud models** need an
API endpoint and key of your own; usage is billed by that provider, not by us.

### System requirements

| Platform | Requirement |
|----------|-------------|
| Windows | Windows 10/11 (x64). Portable build, no extra components |
| Linux | glibc ≥ 2.31 (Ubuntu 20.04+ / Debian 11+). Player libraries and FFmpeg are bundled |
| macOS | macOS 12+ (OuteTTS voice synthesis needs 13.4+) |
| Android | Android 8+ |
| iOS | iOS 14+ |
| HarmonyOS | HarmonyOS 6+ |

The Linux package bundles `libmpv`, `libplacebo`, FFmpeg, ONNX Runtime and all
inference engines — **no** `apt install libmpv2` needed. Other dependencies
(GTK3, ALSA, …) are normally present on any desktop distribution.

---

## Screenshots

> Coming soon: at least 3 screenshots per platform.

---

## FAQ

**Does it really work offline?**
With local models, yes — nothing goes online except when you explicitly download
a model. Cloud models need a network connection, but only to the endpoint you configure.

**Are my conversations uploaded?**
No. There is no server of ours; conversations, attachments and keys stay on your
machine. See the [Privacy Policy](PRIVACY.en.md).

**Why are the packages so large?**
The local inference engines (llama.cpp, whisper.cpp, FFmpeg, ONNX Runtime, …)
ship inside the package. Model files are downloaded separately, roughly 0.5–8 GB each.

**Can it use the GPU?**
Yes — Vulkan / Metal capable GPUs accelerate local inference.

**Linux says `libmpv.so.2` is missing?**
That should not happen: libmpv is bundled in `lib/`. Launch with the bundled
`playai.sh` or `PlayAI.desktop`, not `lib/playai` directly — only the launcher
sets `LD_LIBRARY_PATH` so libraries resolve from the package.

---

## Legal

Every document is provided in Chinese (`*.md`) and English (`*.en.md`).

| English | 中文 |
|---------|------|
| [Privacy Policy](PRIVACY.en.md) | [隐私政策](PRIVACY.md) |
| [Terms of Use](TERMS.en.md) | [用户协议](TERMS.md) |
| [Third-Party License Notices](THIRD_PARTY_LICENSES.en.md) | [第三方开源许可声明](THIRD_PARTY_LICENSES.md) |

### AI-generated content labelling

Under China's *Measures for Labelling AI-Generated Synthetic Content* (effective
2025-09-01), images generated by this software carry two labels:

- **Explicit label** — an "AI generated" watermark in the bottom-right corner.
  On by default; can be turned off in **Settings → System → Other → AI content label**.
  If you turn it off, you are responsible for marking the content as AI-generated
  when you share it (see Section 4 of the Terms of Use).
- **Implicit label** — written into the image file metadata (PNG XMP) with content
  attributes, service provider and content ID. **It is always retained** and is
  not affected by the toggle above. Please do not remove or alter it.

---

## Support & feedback

- **Issues**: please use the Issues tab of this repository
- **Email**: playai@yeah.net

---

## Support the developer

If this app has been useful to you, you can buy me a coffee ☕ Any amount is
appreciated — just scan one of the codes.

Your support is what keeps this project going. Feel free to mention any feature
request in the payment note; I will prioritize them according to the level of
support.

| WeChat Pay | Alipay |
|:---:|:---:|
| ![WeChat Pay QR](assets/donation/wechat-code.png) | ![Alipay QR](assets/donation/alipay-code.png) |

> Donations are entirely voluntary and do not affect any feature or update.

---

## Disclaimer

This software is provided "as is", without warranty of any kind. AI-generated
content may be incorrect and is for reference only; you are responsible for how
you use it. Model weights are provided by their respective rights holders under
their own licences.

See the [Terms of Use](TERMS.en.md).

---

© 2026 李胜霆. All rights reserved.
