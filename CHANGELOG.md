# 更新日志 · Changelog

本文件记录玩AI（PlayAI）各版本的变更。格式参考
[Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。
版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

**每次发布前必须先在这里写条目**，再按各商店的字符限制裁剪成「版本说明」
（Google Play ≤500 字符、App Store、华为 AppGallery 等），不要每次现编。

1.0.0 之前的版本为内部开发版本，不对外发布，历史已合并为「内部版本」。

---

## [1.0.7] - 2026-11-20

### 新增

- **曲线折线与圆角多边形** —— 绘图面板的线条组新增「曲线」、几何形组新增
  「圆角多边形」：落点即自动生成过点的平滑贝塞尔（钢笔式一次成型），
  无需拖动控制柄，落成后与普通图形一样可选中、拖动、缩放、改色与填充
- **plot 工具支持 `curve` 参数** —— 模型可用 `"curve":true` 画平滑曲线，
  与 `"closed":true` 组合即圆角多边形，可再叠加填充
- **本地模型按消息锁定** —— 一次 ReAct 回复从第一轮到最后一轮固定使用同一
  模型实例，工具调用的间隙不会被其它会话借走或卸载

### 修复

- **同一对话内切换智能体模型后，本地模型不再 0 毫秒失败** —— 后端身份
  与目标模型不符时会真正执行模型切换，而不是被「免切换」快速路径跳过
- **本地推理实例互相干扰** —— 停止信号与视觉投影器状态改为按实例隔离，
  多个对话并行时不再互相取消或串扰

### 变更

- **长回答续接更快** —— 复用已缓存文本的 KV 前缀，长内容继续生成时不再
  对整个上下文重新分词与全量预填
- **关闭 recurrent 短尾回滚快照** —— 实测未带来复用收益，却为 Qwen3.5
  常驻约 77 MB 额外状态；释放后内存占用下降

## [1.0.6] - 2026-11-17

### 新增

- **绘图工具 plot** —— 模型可自己在画布上作画：画线、圆、文字与闭合多边形
  （支持填充），也可按坐标定位；作图过程中可查询画布、截图回看，
  并对单个图形逐步撤销
- **时间工具** —— 模型可读取设备本地时间，不再凭训练数据猜日期
- **工具调用过程可见** —— 一次回复中的思考与正文按轮次交错显示，
  工具轨迹可逐轮展开；工具结果过长时可展开全文
- **绘图面板增强** —— 支持填充与折线/多边形，文字编辑可收起键盘
- **设置新增「显示调试日志」开关**

### 修复

- **老设备崩溃修复（Android / iOS）** —— 本地推理、语音识别、语音合成与
  文生图改用运行时 CPU 能力检测（ggml 运行时变体），修复 Kirin 970、
  A12 及更早芯片在加载本地模型或语音引擎时的非法指令崩溃
- **本地引擎加载失败给出真实原因** —— 内存不足、文件缺失、格式不符等
  分别提示，不再笼统显示「不可用」
- 上下文长度改大后重建推理上下文，不再报错或输出异常
- 同一模型被并发加载两份的问题（在途加载裁决）
- 换模型后附件恢复可用，重新回答时不再累加附件
- 视频与截图理解时的图文错位
- 云端停止时把连接中断视作取消，不再误报 HTTP 错误
- 发送被拒（上下文超限等）时不再清空输入框
- Qwen3-ASR 启动时不再误报「模型未就绪」
- 多处「状态已改但界面不刷新」的订阅缺失
- 异常退出详情回填到运行日志，日志可直接反馈

### 变更

- 工具循环默认上限调整为 64 轮，单次回复可连续调用更多工具
- 「关于」入口移至设置 → 其它页顶端
- 智能体参数行「跟随模型」改为显示模型实际值

---

## [1.0.1] – [1.0.5] - 2026-10-20 至 2026-11-08

这五个版本是上架后到首个功能版本之间的连续修复与优化，未逐条留档。
主要改动：

- **工具系统** —— 新增工具页与计算工具，引入 ReAct 循环；工具支持启用 /
  独立设置 / 禁用三态，循环次数与单次调用数可调，对话可覆盖全局设置；
  工具结果过长时可展开全文
- **语音与音频** —— 语音不可用时给出可操作的提示入口；录音启动失败
  上抛为设备异常，修复失败提示无限循环；音频后端候选按平台分开并补默认回退
- **下载稳定性** —— 区分「断网」与「镜像不可达」，断网时挂起等待而非失败；
  同一文件禁止并发写盘；续传开始后清除残留的重试提示
- **云端与合规** —— 云端服务商限制改为构建期开关，同一份代码出国内 / 海外两种包；
  云端模型可移除并恢复，记住上次选择；发送前按服务商征求数据共享同意；
  对话导出与朗读音频补齐 AI 生成内容的显式与隐式标识
- **平台适配** —— iOS / Android 视频理解改用系统原生抽帧；macOS 接入系统 TTS；
  iOS 应用名按语言本地化，启动屏换用品牌 Logo
- **界面细节** —— 长公式拆行显示并可弹窗查看完整公式；未发送草稿按会话语隔离；
  系统返回键优先退出设置二级页；桌面端不再弹系统内存告警条

---

## [1.0.0] - 2026-10-20

首个公开版本（华为 AppGallery / 国内安卓商店）。

### 新增

- **本地大模型推理** —— 基于 llama.cpp，支持流式输出、思考链展示与
  上下文滑动窗口；全程离线，对话内容不出本机
- **云端模型接入** —— 兼容任意 OpenAI 协议接口，可配置多个服务商与密钥；
  图片、视频、音频可随消息提交，本地与云端操作方式一致
- **多智能体对话** —— 单个对话可挂载多个智能体，各自独立配置模型、
  提示词、推理参数、音色与字体；支持 @ 提及路由与多轮循环讨论
- **多模态交互** —— 图片理解、视频抽帧理解、语音转文字、文字转语音、
  语音克隆、本地与云端文生图、云端文生视频
- **提示词系统** —— 对话主题统一注入；系统提示词支持日期、用户名、
  智能体名、座位号、轮次等变量占位符
- **内容创作** —— 内置涂鸦与绘图面板，可绘制图形、添加文字并导出图片，
  可直接发送到对话继续处理
- **数据管理** —— 对话导出为 Markdown / JSON / 带图片的压缩包；
  口令加密备份与恢复；跨对话全局消息检索
- **多用户** —— 多用户独立数据空间，可选密码保护；用量统计不随对话删除丢失
- **跨平台** —— 同一套代码运行于 Windows、Linux、macOS、Android、
  iOS 与 HarmonyOS 六个平台
- **安装引导** —— 全新安装自动检测模型与智能体配置，提供一键下载本地模型
  或配置云端服务的引导

### 已知限制

- 鸿蒙版本需通过应用市场或开发者侧载安装，不提供公开直装包
- iOS 版本仅通过 App Store / TestFlight 分发
- macOS 版本要求 12.0 及以上

---

<!-- 发布后按此格式追加（最新版本放在最上面）：

## [1.0.7] - 2026-XX-XX

### 新增
- …

### 修复
- …

### 变更
- …

-->

---

# Changelog (English)

Changes to PlayAI are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[Semantic Versioning](https://semver.org/).

**Write the entry here before every release**, then trim it to each store's
limit for the "What's new" field (Google Play ≤500 characters, App Store,
AppGallery), rather than writing it from scratch each time.

Versions before 1.0.0 were internal development builds, never publicly
released, and are merged into "Internal".

## [1.0.7] - 2026-11-20

### Added

- **Curved polylines and rounded polygons** — the drawing panel's line group
  gains "curve" and its shape group "rounded polygon": tap the points and a
  smooth Bézier through each vertex is generated automatically, no control
  handles to drag. Finished curves behave like any other shape — selectable,
  movable, scalable, recolourable and fillable
- **`curve` parameter for the plot tool** — the model can draw smooth curves
  with `"curve":true`, and round-cornered polygons by combining it with
  `"closed":true`, optionally filled
- **Local model locked per message** — one ReAct reply keeps the same model
  instance from the first round to the last, so the gap between tool calls can
  no longer hand the model to another conversation or unload it

### Fixed

- **Switching an agent's model mid-conversation no longer makes local requests
  fail instantly** — when the backend's identity does not match the target
  model, the model is actually swapped instead of being skipped by the
  "no swap needed" fast path
- **Local inference instances interfering with each other** — stop signals and
  vision projector state are now isolated per instance, so parallel
  conversations no longer cancel or corrupt one another

### Changed

- **Faster continuation of long answers** — the cached text KV prefix is reused,
  so continuing long content no longer re-tokenises and fully re-prefills the
  whole context
- **Recurrent short-tail rollback snapshots disabled** — measurements showed no
  reuse benefit while costing Qwen3.5 about 77 MB of resident state; memory use
  drops accordingly

## [1.0.6] - 2026-11-17

### Added

- **Drawing tool (plot)** — the model can draw on the canvas itself: lines,
  circles, text and filled closed polygons, positioned by coordinates. It can
  query the canvas and take a screenshot mid-drawing, and undo individual
  shapes step by step
- **Time tool** — the model can read the device's local clock instead of
  guessing dates from its training data
- **Visible tool calls** — thinking and answer text from each round are shown
  interleaved, tool traces expand per round, and long tool results can be
  expanded to full text
- **Drawing panel improvements** — fill and polyline/polygon shapes; the text
  editor can now dismiss the keyboard
- **New "Show debug logs" switch in Settings**

### Fixed

- **Crashes on older devices (Android / iOS)** — local inference, speech
  recognition, speech synthesis and image generation now detect CPU features at
  runtime (ggml runtime variants), fixing illegal-instruction crashes when
  loading local models or voice engines on Kirin 970, A12 and earlier chips
- **Clear reasons when a local engine fails to load** — out of memory, missing
  file and bad format are reported separately instead of a generic
  "unavailable"
- Rebuilding the inference context after raising the context length, instead of
  failing or producing garbled output
- The same model being loaded twice concurrently
- Attachments working again after switching models, and no longer accumulating
  on regenerate
- Misaligned image/text when understanding video frames and screenshots
- A dropped connection during cloud generation is treated as cancellation, not
  an HTTP error
- The input box is no longer cleared when a send is rejected (e.g. context
  overflow)
- Qwen3-ASR no longer reports "model not ready" on startup
- Several cases where UI state changed but the screen did not refresh
- Crash details from abnormal exits are written to the run log so users can
  send them as feedback

### Changed

- The tool loop now allows 64 rounds by default, so one reply can chain more
  tool calls
- The "About" entry moved to the top of Settings → Other
- The "follow model" row in agent parameters now shows the model's actual value

---

## [1.0.1] – [1.0.5] - 2026-10-20 to 2026-11-08

Continuous fixes and refinements between the first release and the first
feature release; not itemised. Main changes:

- **Tool system** — new tools page and calculator tool, with a ReAct loop;
  tools support enabled / independent / disabled states; loop count and calls
  per step are configurable and can be overridden per conversation; long tool
  results can be expanded
- **Voice and audio** — actionable hints when voice is unavailable; a failed
  recorder start is reported as a device error, fixing an endless failure
  prompt loop; audio backend candidates are per-platform with a default
  fallback
- **Download reliability** — distinguishes "no network" from "mirror
  unreachable"; waits while offline instead of failing; a file cannot be written
  concurrently; the stale retry hint is cleared when a resumed download starts
- **Cloud and compliance** — cloud provider restrictions became a build-time
  switch so one codebase produces both domestic and overseas builds; cloud
  models can be removed and restored, with the last choice remembered; data
  sharing consent is requested per provider before sending; exports and narrated
  audio carry AI-generated content labels
- **Platform work** — native video frame extraction on iOS / Android; system TTS
  on macOS; localised iOS app name; brand logo launch screen
- **UI details** — long formulas wrap and open in a dialog; unsent drafts are
  isolated per conversation; the system back button exits settings subpages
  first; desktop no longer shows memory warning banners

---

## [1.0.0] - 2026-10-20

First public release (Huawei AppGallery / mainland Android stores).

### Added

- **Local LLM inference** — powered by llama.cpp, with streaming output,
  visible thinking chains and a sliding context window; fully offline, your
  conversations never leave your device
- **Cloud model support** — works with any OpenAI-compatible endpoint;
  configure multiple providers and keys; images, video and audio can be
  attached to messages, with identical UX to local models
- **Multi-agent conversations** — mount several agents in one conversation,
  each with its own model, prompt, inference parameters, voice and font;
  `@`-mention routing and multi-round discussion
- **Multimodal I/O** — image understanding, video frame extraction,
  speech-to-text, text-to-speech, voice cloning, local and cloud image
  generation, cloud video generation
- **Prompt system** — conversation topic injected globally; system prompts
  support placeholders for date, user name, agent name, seat and round
- **Content creation** — built-in scribble and drawing panel with shapes and
  text, exportable to images and sendable straight into a conversation
- **Data management** — export conversations as Markdown / JSON / a folder or
  archive with images; password-encrypted backup and restore; global
  cross-conversation message search
- **Multi-user** — isolated data spaces per user, optional password
  protection; usage statistics survive conversation deletion
- **Cross-platform** — one codebase for Windows, Linux, macOS, Android,
  iOS and HarmonyOS
- **First-run onboarding** — detects missing models or agents and offers
  one-click local model download or cloud service setup

### Known limitations

- HarmonyOS builds are distributed via AppGallery or developer sideloading;
  no public direct-install package
- iOS builds ship only through the App Store / TestFlight
- macOS builds require 12.0 or later
