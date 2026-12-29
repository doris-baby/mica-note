# Changelog / 更新日志

## v0.2.3 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 🛠️ **修复 Skill 输出 HTML 图文排版时源码直接写入笔记的问题**：
  - **意图与否定词识别修正**：修复单字「非」误匹配「非常」及整句「严禁 / 不要」误杀正常 HTML 输出要求的问题（例如「严禁捏造未出现的结论，用 HTML 输出」「输出非常美观的 HTML」），扩展「用/使用/采用 HTML」「HTML 样式/卡片/文档/代码」及输出上下文中的独立 `- HTML` / `（HTML）` 识别。
  - **正文级格式感知**：`SkillInfo` 新增 `detected_output_format` 字段，用户仅修改内置「通用会议纪要」等 Skill 正文时，界面也能准确显示 HTML 徽标并走图文报告生成流程。
  - **全链路输出侧自动兜底**：在 `run_skill`、`preview_skill_on_meeting`、`refine_skill_draft`、`apply_skill_draft` 全链路加入输出侧 HTML 自动识别，支持无围栏 `<style>...</style><div>...</div>` 碎片提取、被截断的未闭合围栏恢复，并过滤误写进 `mica-summary` 的 HTML 标签，确保笔记与草稿卡片中不再出现原始 HTML 代码（同时避免对长 Markdown 中的短 HTML 示例代码误判）。
  - **交互式 HTML 卡片与自动弹窗预览**：笔记内改为输出 Obsidian 嵌入卡片 `![[_assets/<file>.html|<file>.html]]` + 纯净 Markdown 摘要，编辑器卡片新增主按钮 **预览 / Preview**；生成或草稿微调出 HTML 报告后自动刷新缓存并弹出离线沙箱预览窗口（支持自适应 / 阅读 / 手机宽度切换、浏览器打开、另存为与文件定位）。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- 🛠️ **Fix Raw HTML Source Leaking into Notes from Skills**:
  - **Target-Aware Negation & Broader Intent Detection**: Fixes false negation matches (such as `"非"` matching `"非常"` or unrelated `"严禁"`/`"不要"` clauses rejecting HTML output) and recognizes common phrasings like `"用/使用/采用 HTML"`, `"HTML 样式/卡片/文档/代码"`, and standalone `- HTML` / `(HTML)` bullets in output-format context.
  - **Body-Based Format Detection**: Exposes optional `detected_output_format` on `SkillInfo` so editing only a Skill's prompt body (e.g., General Meeting Minutes) updates the HTML badge and workflow automatically.
  - **Output-Side HTML Auto-Detection Across All Paths**: Automatically detects and materializes HTML documents across `run_skill`, `preview_skill_on_meeting`, `refine_skill_draft`, and `apply_skill_draft`, recovers unfenced `<style>...</style><div>...</div>` fragments and truncated unclosed fences, strips HTML accidentally placed in `mica-summary`, and avoids false positives on short HTML code snippets inside long Markdown notes.
  - **Rich HTML Attachment Card & Auto-Open Preview**: Replaces the plain blockquote link with an Obsidian embed (`![[_assets/<file>.html|<file>.html]]`) plus clean Markdown summary, adds a prominent **Preview** button to the CM6 attachment card, refreshes attachment metadata cache, and automatically opens the sandboxed `HtmlArtifactPreviewModal` when an HTML report finishes generating.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.2.2 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 🎧 **录音文件一键定位与友好导出**：
  - **跨平台文件定位**：在录后栏 `MeetingBar` 增加一键「定位音频」与下拉菜单（支持定位混音轨、系统/对方轨、麦克风轨或直接打开本场录音目录），在逐字稿抽屉 `TranscriptDrawer` 的音轨切换旁增加定位与导出图标（兼容 macOS `open -R` / Windows `explorer /select,` / Linux `xdg-open`）。
  - **友好命名 WAV 导出与存储概览**：支持将任意音轨另存为 `<笔记标题>-<音轨>.wav`；「设置 → 语音转写」新增「本机录音存储位置」卡片，展示存储路径、场次与磁盘占用，并可一键打开录音总目录（原始 WAV 保持在系统目录，避免拖慢 Vault 同步）。
- 🌐 **Skill 离线图文 HTML 报告输出**：
  - **自包含离线报告管线**：新增 `export_html` 输出模式与分句否定词防护的意图识别（兼容用户直接修改内置「通用会议纪要」Skill 要求输出 HTML / HTML5 / 网页版报告），自动生成含现代卡片排版、表格与内联 SVG 的单文件 `.html` 报告（弱模型未返回 HTML 时自动从 Markdown 降级生成美观卡片报告），并自动将笔记引用的本地图片内联为 Base64 Data URI。
  - **安全沙箱预览与运行时格式切换**：生成与读取均执行严格离线消毒（剥离 `<script>`/`<iframe>`/`<object>`/`<embed>`/`<base>`、内联事件与危险协议并注入离线 CSP）；应用内 `HtmlArtifactPreviewModal` 与 Skill 工坊均采用 `<iframe sandbox="">` 隔离预览（支持自适应 / 阅读 / 手机宽度切换、浏览器打开、另存为、定位文件），点击笔记内 `.html` 链接默认在安全沙箱内预览；运行前确认框新增「输出格式」下拉开关，可临时覆盖或一键保存回 Skill。
- 🔗 **双向链接视觉优化**：将编辑器内 `[[wikilink]]` 调整为标准高对比度超链接蓝（浅色 `#1d4ed8` / 深色 `#60a5fa`），增强下划线与悬停反馈，并同步优化右侧反向链接卡片悬停色。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- 🎧 **One-Click Recording Audio Reveal & Friendly Export**:
  - **Cross-Platform Reveal**: Added a one-click **Locate Audio** button and dropdown menu in `MeetingBar` (reveal mixed/system/mic tracks or open the session folder) plus Reveal & Export icon buttons beside the track selector in `TranscriptDrawer` (macOS `open -R`, Windows `explorer /select,`, Linux `xdg-open`).
  - **Friendly WAV Export & Storage Overview**: Export any track as `<note-title>-<track>.wav`. Settings → ASR now shows the local recordings root path, session count, total disk usage, and an **Open Recordings Folder** button while keeping raw WAVs outside the Vault to keep sync fast.
- 🌐 **Offline Visual HTML Report Output for Skills**:
  - **Self-Contained HTML5 Pipeline**: Adds `export_html` mode and negation-aware intent detection (so customizing General Meeting Minutes to request HTML/HTML5/web reports works seamlessly), generates card-based offline `.html` reports with inline CSS/SVG (plus Markdown fallback), and embeds referenced local Vault images as Base64 data URIs.
  - **Sandboxed Preview & Runtime Format Switcher**: Strictly sanitizes HTML on generation and load (stripping `<script>`, `<iframe>`, `<object>`, `<embed>`, `<base>`, inline `on*`, and `javascript:`/`vbscript:` URLs and enforcing offline CSP). `HtmlArtifactPreviewModal` and Skill Workshop render inside `<iframe sandbox="" referrerPolicy="no-referrer" srcDoc={...} />` with viewport width toggles, clicking `.html` links opens the sandboxed preview by default, and the Skill confirmation popover adds an **Output Format** override selector.
- 🔗 **Standard Link-Blue Wikilinks**: Updated `[[wikilink]]` styling in CodeMirror 6 to high-contrast standard hyperlink blue (`#1d4ed8` light / `#60a5fa` dark) with clearer underlines and matching backlink hover states.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.2.1 — Public Beta（公测版） · 2026-12-29

### 简体中文
- ⏰ **待办事项截止时间与双通道到期提醒**：
  - **Obsidian 兼容语法与解析回写**：支持在 Markdown 待办行中使用规范语法 `📅 YYYY-MM-DD` / `📅 YYYY-MM-DD HH:mm`（并兼容读取 `@due(...)`、`[due:: ...]`），日常笔记未完成待办顺延自动保留截止时间；SQLite 索引支持旧库幂等迁移、历史待办一次性回填、紧迫度排序及日历到期计数。
  - **应用内提醒 + 系统原生通知**：集成 `tauri-plugin-notification` 与 30 秒定时扫描/启动补发，采用防行号漂移指纹去重（`.micanote/reminder-state.json`），支持 `Private/` 目录系统通知内容脱敏与超过 3 条汇总推送，并提供一键完成、稍后提醒（15 分钟 / 1 小时 / 明天 `09:00`）、跳转定位与忽略。
  - **编辑器与侧栏联动**：Live Preview 渲染可点击彩色截止徽章（逾期/今日/未来/已完成），支持 `/due` 斜杠补全、左侧待办面板分组筛选与快捷新建、MiniCalendar 到期红点提示、设置页提醒配置与中英文双语界面。
- 📎 **Obsidian 兼容笔记附件管理与富卡片渲染**：
  - **4 种存放策略与双格式链接**：默认 `_assets/`，支持指定文件夹、库根目录、当前笔记同目录、当前笔记下子文件夹；支持最短唯一 `![[file.ext]]` 与相对路径 Markdown 链接（重名自动 `-2`/`-3` 去重，单文件上限 200 MB，跳过代码块安全重写）。
  - **多入口导入与安全打开**：支持原生拖放（区分 `.md` 与非 Markdown 附件并加路径白名单授权）、剪贴板复制粘贴本地文件（Word/PPT/Excel/PDF 等与图片）、系统文件选择器、`/file` 与 `[[`/`![[` 附件补全、另存为、在访达/资源管理器中显示，以及 12 类高风险可执行后缀拦截与跨平台安全打开。
  - **富附件卡片与文件树管理**：Live Preview 区分图片预览与非图片交互式附件卡片（类型徽章、大小、打开/定位/另存为/缺失提示）；左侧栏支持按需切换「显示附件」、重命名同步更新全库链接与带引用计数警告的删除确认弹窗。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- ⏰ **Task Due Dates, Times & Dual Reminders**:
  - **Obsidian-Compatible Markdown Syntax**: Parses and atomically writes `📅 YYYY-MM-DD` / `📅 YYYY-MM-DD HH:mm` (plus read compatibility for `@due(...)` and `[due:: ...]`), preserves deadlines on daily carry-over, and upgrades legacy SQLite indexes idempotently with one-time backfill, urgency sorting, and calendar `due_task_count`.
  - **In-App Banner & OS Native Notifications**: Integrates `tauri-plugin-notification` with a 30s ticker, startup catch-up, line-shift-resistant deduplication (`.micanote/reminder-state.json`), `Private/` OS notification redaction, summary collapsing (>3 items), and quick actions to Complete, Snooze (15m / 1h / Tomorrow `09:00`), Open at line, or Dismiss.
  - **Editor, Panel & Calendar UX**: Clickable semantic due-date pills in Live Preview, `/due` slash completions, sidebar Tasks panel filters & quick-add presets, MiniCalendar deadline dots, reminder settings with permission check & test notification, and full `zh`/`en` localization.
- 📎 **Obsidian-Compatible Note Attachments & Rich Cards**:
  - **4 Storage Modes & Dual Link Formats**: Configurable `specified_folder` (default `_assets/`), `vault_root`, `same_folder`, and `subfolder_under_note`, inserting shortest-unique `![[file.ext]]` or relative percent-encoded Markdown links with `-2`/`-3` collision numbering and a 200 MB per-file limit.
  - **Multi-Channel Import & Safety Guards**: Supports native drag-and-drop (split `.md` vs attachment routing with drop allowlist), Finder/Explorer copy-paste, file picker, `/file` and `[[`/`![[` attachment autocomplete, Save As, Reveal in Finder/Explorer, and an executable/installer extension blocklist with hardened cross-platform launching.
  - **Interactive Attachment Cards & Sidebar Lifecycle**: Renders non-image embeds as rich Live Preview cards (type icon, extension, size, open/reveal/save-as/missing state), plus a persisted **Show Attachments** sidebar toggle with link-rewriting rename and reference-warning delete confirmation.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.2.0 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 🧠 **双轨 AI Agent 引擎升级（安装包零膨胀）**：
  - **轨道 A — 原生 Rust Harness 全面进化**：新增「深度研究」模式与最多 3 路并行 `delegate_subresearch` 子调研（嵌套执行轨迹、参数预览与耗时）、提案式协作编辑（`propose_create_note` / `propose_update_note` 统一逐行 Diff 预览、单条/批量应用、冲突检测与一键撤回）、长会话结构化压缩、会话分叉、轨迹 Markdown 导出，以及默认关闭、本机运行的定时工作流（每日复盘草稿、每周周报、自定义间隔）。
  - **轨道 B — 隐私强制本地 MCP 网关与可选 DeepSeek Harness 桥接**：桌面端内置 `--mcp-stdio` 模式直连 `mica-mcp`（复用 `mica-core` 隐私红线，严格隔离 `Private/`、加密笔记、`ai: false`、`#private` 与伴生会议逐字稿）；可选在「设置 → AI 模型 & Key」按需安装或接入外部 `@deepseek-ai/dsh`（默认禁用 OTel 遥测、隔离沙箱并屏蔽直连主机文件/终端工具），安装包不内置 Node.js / Python / `dsh`。
- 🔧 **真实 `dsh@0.4.0-rc.1` 协议与稳定性修复**：完成动态 `@deepseek-ai/dsh-llm-pi-ai/provider` 路由挂载与密钥作用域收敛（`MICA_LLM_API_KEY`）、真实 `assistant/message` / `tool/call` / `tool/result` / `turn/end` / `subagent.*` 协议解析与根/子会话生命周期隔离，并补充 `SettingsModal` 模型列表空值保护。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- 🧠 **Dual-Track AI Agent Upgrade (Zero Installer Bloat)**:
  - **Track A — Upgraded Native Rust Harness**: Adds **Deep Research** mode with up to 3 parallel `delegate_subresearch` sub-agents (nested execution traces with durations and arg/output previews), **proposal-based collaborative editing** (`propose_create_note` / `propose_update_note` with unified line diffs, conflict detection, apply/reject, and rollback), structured conversation compaction, session forking, Markdown trajectory export, and disabled-by-default local scheduled workflows (daily digest, weekly review, custom intervals).
  - **Track B — Privacy-Enforced Local MCP Gateway & Optional DeepSeek Harness Bridge**: Adds `--mcp-stdio` serving `mica-mcp` with centralized `mica-core` privacy checks across `Private/`, encrypted notes, `ai: false`, `#private`, and companion meeting transcripts. Optionally install or connect an external `@deepseek-ai/dsh` runtime on demand (OTel telemetry disabled, sandboxed cwd, direct host fs/shell tools disabled). Node.js, Python, and `dsh` are never bundled into installers.
- 🔧 **Real `dsh@0.4.0-rc.1` Protocol & Hardening Fixes**: Dynamic `@deepseek-ai/dsh-llm-pi-ai/provider` route mounting with scoped `MICA_LLM_API_KEY`, real `assistant/message`, `tool/call`, `tool/result`, `turn/end`, and `subagent.*` parsing with root/child session isolation, plus `Array.isArray` hardening for model listing in `SettingsModal`.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.9 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 📄 **系统级关联直接打开本地 `.md` 文档**：补齐 macOS / Windows Markdown 文件关联（`CFBundleDocumentTypes` / `UTImportedTypeDeclarations`，支持 `.md`、`.markdown`、`.mdown`、`.mkd`、`.mkdn`），完整处理冷启动、热启动与拖放打开；库内文档自动同步索引并打开，库外文档支持无污染独立编辑（原子写回、相对路径图片预览/粘贴、在访达中显示及一键导入笔记库）。
- 📋 **支持复制粘贴 `.md` 文档**：读取原生剪贴板文件列表（解析 macOS Finder `file:///.file/id=...` 引用 URL，并优先于 Finder 附带文件图标），支持将 `.md` 文档直接粘贴到编辑区正文（空笔记单文件保留 YAML frontmatter，其余智能去除 frontmatter 后合并）或粘贴到笔记目录/空白工作区一键导入并自动去重；同时修复编辑器右键粘贴在 WKWebView 下静默失效的问题。
- ✍️ **主编辑区字体渲染与笔画粗细优化**：为主编辑区与行内标题恢复 CoreText 自然笔画平滑（`subpixel-antialiased`），正文字号调整至 `15px`（`font-weight: 430`、行高 `1.68`），加深正文/标题/加粗/引用墨色对比度并微调列表圆点、待办复选框、光标宽度与分隔线。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- 📄 **OS Markdown File Association & External Opening**: Registered `.md`, `.markdown`, `.mdown`, `.mkd`, and `.mkdn` (`net.daringfireball.markdown`) on macOS and Windows with cold-start, warm-start, and drag-and-drop handling. Files inside the active vault sync and open as normal notes; external files open cleanly without creating `.micanote/` metadata (atomic in-place save, relative image preview/paste, Reveal in Finder, standalone no-vault editor, and one-click Import to Vault).
- 📋 **Native Copy & Paste for `.md` Files**: Reads OS clipboard file URLs directly (resolving macOS Finder `file:///.file/id=...` reference URLs and prioritizing `.md` files over Finder icons) to paste Markdown content into the editor (smart YAML frontmatter merge) or import copied files directly into vault folders with numeric deduplication, and fixes WKWebView editor right-click Paste fallback.
- ✍️ **Firmer Main Editor Typography**: Restored CoreText stem-weight smoothing (`subpixel-antialiased`) in the CodeMirror 6 editor and inline title, tuned body text to `15px` / weight `430` / line height `1.68`, deepened ink contrast for prose/headings/bold/quotes, and refined bullets, checkboxes, cursor width, and dividers.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.8 — Public Beta（公测版） · 2026-12-28

### 简体中文
- ✨ **左下角常驻版本与更新入口**：左侧栏底部新增紧凑常驻版本号（无更新低调显示 `vX.Y.Z`，有更新高亮脉冲胶囊并带升级图标）；解耦同日启动检查与每日匿名计数，同日重启不再丢失新版本提示。
- 🛡️ **精简「安全与隐私」页**：移除容易引发疑虑的统计说明卡片，将中性的「自动检查更新」开关统一收口至软件更新弹窗底部（关闭后后台零请求，手动检查也不附带随机 ID）。
- 🎙️ **默认语音转写加固 SenseVoice**：统一归一化空值与未知 ASR 引擎/模型配置至本地 `SenseVoice-Small int8`，同时完整保留用户已选模型。
- 🌐 **官网全新定位**：升级为「通用 AI 懂世界，它只懂你」纯本地个人 AI 知识库，展示全库溯源问答、研学脑图与互动复习卡、自定义 AI Skill 及本地 Ollama 支持。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- ✨ **Permanent Bottom-Left Update Entry**: Added a compact version/update pill in the sidebar footer (subtle `vX.Y.Z` when current, pulsing highlight pill when an update is available) and decoupled startup version checks from daily ping deduplication so same-day restarts retain update indicators.
- 🛡️ **Cleaner Security & Privacy Tab**: Removed the defensive telemetry card from Settings → Security & Privacy and moved a neutral "Automatically check for updates" toggle into the Software Update modal footer (zero background requests and no client ID when disabled).
- 🎙️ **Default SenseVoice ASR Hardening**: Normalized empty or unknown ASR engine/model values to local `SenseVoice-Small int8` while preserving valid user selections.
- 🌐 **Website Repositioning**: Upgraded `micanote.com` as a 100% local-first personal AI knowledge base showcasing cited vault Q&A, interactive mind maps & flashcards, custom AI Skills, and local Ollama support.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.7 — Public Beta（公测版） · 2026-12-28

### 简体中文
- ⚡ **跨平台前置声学回声门控（macOS & Windows）**：在 AGC、说话人分离与离线转写之前，利用系统轨自动对麦克风轨执行底噪扣除与 `±300ms` 滞后对齐（适配 macOS CoreAudio Tap 与 Windows WASAPI 缓冲抖动），静音屏蔽外放回声段（附 `10ms` 淡入淡出，不改写原始 WAV），大幅减少无效 `Qwen3-ASR` / `Whisper` 推理；自动保护双讲语音及起止边界，并在双轨时长偏差异常或线下无系统音时安全跳过。
- 🧊 **离线转写静音降温模式（默认开启）**：离线本地 ASR 迁出公共阻塞池，改跑在独立低优先级线程（macOS `QOS_CLASS_UTILITY` / Windows `THREAD_PRIORITY_BELOW_NORMAL`）；根据逻辑核数智能限流重型自回归模型线程数并加入温和冷却间隙，显著减少风扇噪音与发热。
- 🚀 **$O(M^2)$ 确定性聚类与单 VAD 复用**：将说话人聚类升级为 Lance–Williams $O(M^2)$ UPGMA（保留 `1e-5` 量化并列裁决），合并过碎短轮次并丢弃静音段，每轨仅执行一次 AGC 并复用单一 VAD 实例。
- 📊 **实时进度与重型模型提示**：「重新精转」按钮实时显示百分比与悬停阶段详情；「设置 → 语音转写」新增「离线转写静音降温模式」开关及重型 CPU 模型温和提示。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- ⚡ **Cross-Platform Pre-ASR Acoustic Echo Gating (macOS & Windows)**: Suppresses speaker-leakage echo on the in-memory microphone buffer against the system track *before* AGC, diarization, and ASR with noise-floor subtraction and `±300ms` lag alignment (handling macOS CoreAudio Tap and Windows WASAPI buffer jitter), preserving double-talk boundaries and safely skipping duration mismatches or silent in-person tracks without altering on-disk WAVs.
- 🧊 **Quiet Thermal Mode (Enabled by Default)**: Runs offline local ASR on a dedicated low-priority thread (macOS `QOS_CLASS_UTILITY` / Windows `THREAD_PRIORITY_BELOW_NORMAL`), caps heavy autoregressive model threads by logical CPU count, and adds cancel-checked cooldown pauses to cut fan noise and heat.
- 🚀 **$O(M^2)$ Deterministic Clustering & Reusable VAD**: Upgrades `cluster_speaker_embeddings` to Lance–Williams $O(M^2)$ UPGMA with exact `1e-5` quantized tie-breaking, coalesces fragmented turns while dropping tiny/silent ones, normalizes each track once, and reuses a single VAD instance across `>20s` turns.
- 📊 **Real-Time Progress & Thermal Guidance**: Shows live percentage and localized stage tooltips during re-transcription, plus a **Quiet Thermal Mode** toggle and calm CPU model hint in Settings.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.6 — Public Beta（公测版） · 2026-12-28

### 简体中文
- 📎 **行内证据角标与会议原声时间戳跳转**：全库 AI 问答升级为可点击行内角标（`[1]`、`[2 ▶ MM:SS]`），支持悬停预览原文摘要与防幻觉校验（过滤虚构标题与无效时间戳、重复引用自动去重），点击后在编辑器高亮定位目标行并支持打开逐字稿抽屉精确跳转播放对应原声。
- 🧠 **互动课程脑图与主动回忆自测卡（仅「学习与科研」场景）**：基于笔记与课程逐字稿生成可折叠横向 SVG 概念脑图与翻卡自测牌组（严格限定 `study` 场景，办公与极简场景不展示入口）；支持掌握度本地持久化、未掌握筛选、随机打乱、键盘快捷键、溯源/原声跳转以及一键另存为同级 Markdown 笔记。
- 🎙️ **说话人归类与声纹识别稳态修复**：锁定 VAD/CAM++ 单线程确定性推理与量化聚类（重复归类结果严格一致），在录音目录持久化 `.segments.json` 分轨元数据（含抗外放回声底噪分轨判定），引入声纹匹配置信边距门控与冲突告警、幂等自定义姓名保留，并在「设置 → 本地声纹库」新增一键清空按钮。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- 📎 **Inline Evidence Citations & Audio Timestamp Jump**: AskVault Q&A now renders clickable inline citation pills (`[1]`, `[2 ▶ MM:SS]`) with portal hover excerpt previews, anti-hallucination verification (filtering fabricated note links and invalid timestamps, deduplicating repeated references), CodeMirror 6 flash line highlighting, and race-free `TranscriptDrawer` audio seeking and playback.
- 🧠 **Interactive Course Mind Map & Active-Recall Flashcards (Study Preset Only)**: Generates collapsible horizontal SVG concept mind maps and flip-card decks grounded in note headings and lecture transcripts (strictly gated to the `study` preset; hidden in `work` and `minimal`), with persistent mastery tracking, unmastered filter, shuffle, keyboard shortcuts, source/audio jump, and save-as-Markdown.
- 🎙️ **Deterministic Speaker Diarization & Voiceprint Stability**: Pins single-threaded VAD/CAM++ inference and quantized clustering tie-breaking for repeatable speaker assignments, persists `.segments.json` track metadata with noise-floor-aware speakerphone-echo fallback, adds margin-gated voiceprint matching with conflict warnings, preserves custom names strictly by majority, and adds a **Clear all** button in Settings.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.5 — Public Beta（公测版） · 2026-12-28

### 简体中文
- 🛡️ **会议录音开始即绑定笔记**：启动录音时立即原子写入 `.session.json`（含 `session_id`、`note_path`、`status: "recording"`）并将 `audio_session` 写入笔记 frontmatter（支持录音中重命名同步与重点标记增量落盘），macOS / Windows 双平台同步生效。
- 📝 **实时逐字稿逐句增量落盘**：每句实时转写完成即追加写入 `live_transcript.jsonl`，说话人改名原子同步，并修复 UI 监听挂载时误清实时说话人上下文的问题。
- 🩹 **异常中断检测与一键恢复**：`MacosAudioTap` 区分正常 `stop` 与父进程 EOF/信号中断（标记 `interrupted`），支持未封尾 WAV 文件头原地修复，并在启动时于主编辑区顶部提供可操作恢复横幅（一键恢复录音与实时逐字稿，或忽略但保留音频）。
- 🔒 **录音中关闭窗口/退出保护**：拦截录音期间误关窗口或退出操作，提供「继续录音」「隐藏窗口/最小化后台继续录（macOS 点击 Dock 可恢复）」「停止、保存并退出」，并在强制退出或更新重启前执行非阻塞收尾刷盘。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- 🛡️ **Immediate Recording-to-Note Binding**: Atomically persists `.session.json` (`session_id`, `note_path`, `status: "recording"`) and writes `audio_session` to note frontmatter on start (with live rename sync and incremental `bookmarks.json`) across macOS and Windows.
- 📝 **Incremental Live Transcript Journaling**: Appends every finalized live utterance to `live_transcript.jsonl`, rewrites atomically on speaker rename, and fixes the bug where listener mount cleared live speaker tracking.
- 🩹 **Interrupted-Session Detection & One-Click Recovery**: `MacosAudioTap` now distinguishes explicit `stop` from parent EOF/signals (`interrupted`), repairs unfinalized WAV headers in place, and shows an actionable startup recovery banner with **Recover** and **Dismiss** (audio files preserved).
- 🔒 **Active Recording Close/Quit Guard**: Intercepts accidental window close or quit while recording, offering **Keep Recording**, **Hide Window (macOS, Dock click restores) / Minimize (Windows)**, or **Stop, Save & Quit**, plus non-blocking emergency finalization on forced exit or update restart.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.4 — Public Beta（公测版） · 2026-12-28

### 简体中文
- ✍️ **主编辑区排版与字号优化**：将正文字号由 `16px` 调整为更清爽耐看的 `14px`（行高 `1.65`），行内标题由 `26px` 调整为 `22px`，并同步微调各级标题（H1–H6）、代码块、标签、列表圆点与待办复选框比例。
- 🛠️ **修复 macOS 应用内更新双 Dock 图标**：优化更新后「立即重启」流程（等待旧进程完全退出后再以非 `-n` 方式重新拉起），避免重启后程序坞并排出现两个 MicaNote 图标（从 `v0.1.4` 起后续升级生效）。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均附带签名更新包与 `latest.json`。

### English
- ✍️ **Refined Main Editor Typography Scale**: Tuned body text from `16px` to a calmer `14px` (`1.65` line height), inline title from `26px` to `22px`, and rebalanced headings (H1–H6), code blocks, tags, bullets, and task checkboxes.
- 🛠️ **Fixed Duplicate macOS Dock Icon on Update Restart**: Updated the macOS post-update relaunch flow to wait for the old PID to exit before reopening cleanly without `-n`, reusing the pinned Dock icon (takes effect on upgrades from `v0.1.4` onward).
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) ship with signed updater archives and `latest.json`.

## v0.1.3 — Public Beta（公测版） · 2026-12-27

### 简体中文
- 🖼️ **多模态图片 Skill 与 Word（`.docx`）导出**：支持读取笔记中的拍照/截图图片并结合自定义 Skill 直接生成可点击打开/另存为的纯本地 `.docx` 文档。
- 🔍 **全库自主检索式 AI 问答 & 问答历史**：升级为多工具自主探索引擎（实时展示检索轨迹、自动排除 `Private/` 私密目录、多轮 Prefix Cache 提速），新增按库持久化的「问答历史」抽屉与「存为笔记」一键沉淀。
- ✨ **AI 复盘 / Skill 执行前确认与草稿暂存**：运行前可调整提示词与上下文范围，生成后先进入草稿卡片支持「采纳写入 / 一句追改 / 沉淀到 Skill / 丢弃」。
- 🔒 **隐私保护与运行中取消**：全链路严格遵守单篇「禁止 AI 读取」与锁定加密笔记规则（已解锁加密笔记支持手动运行 Skill）；AI 复盘、Skill、问答与本地语音转写均支持运行中随时取消。

### English
- 🖼️ **Multimodal Image Skills & Word (`.docx`) Export**: Reads photos/screenshots inside notes and generates pure-local `.docx` files directly via Skills with clickable vault attachment links.
- 🔍 **Agentic Vault Q&A & Persistent History**: Upgraded to a multi-tool exploration harness (live trace, automatic `Private/` folder exclusion, multi-turn prefix caching), plus a vault-scoped Q&A History drawer and one-click **Save as Note**.
- ✨ **Skill Pre-Run Confirm & Staging Draft Card**: Preview and tweak prompts/context before running; review outputs in a staging card with **Apply / Refine / Save to Skill / Discard**.
- 🔒 **Privacy Guards & Operation Cancellation**: Consistent enforcement of **AI Off** and locked-note rules (unlocked encrypted notes allow manual Skills); Skills, Q&A, meeting summary, and local ASR can all be cancelled mid-run.

## v0.1.2 — Public Beta（公测版） · 2026-12-26

### 简体中文
- 🔄 **应用内一键自动更新**：支持下载进度显示、签名校验、安装完成一键重启，且录音进行时自动提醒避免误中断。从本版起，后续更新无需再手动重新下载 DMG（macOS 从此告别「已损坏」弹窗）。
- 🧭 **更清爽的更新入口**：平时保持界面干净，有新版本时在左下角侧边栏浮现轻提示条并在「设置」图标亮起小蓝点；也可随时点击「设置」左下角版本号或 macOS 菜单栏 `MicaNote → Check for Updates…` 手动检查。
- 📦 **全平台正式上线**：macOS（Apple Silicon / 所有 M 系列芯片，含 M1–M5 及更新）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线并内置自动更新签名清单。

### English
- 🔄 **One-Click In-App Auto-Updater**: Shows live download progress, verifies signatures automatically, offers one-click restart, and guards active recordings. Starting from v0.1.2, future updates install directly inside MicaNote.
- 🧭 **Calm Update Entry Points**: Quiet when up to date; shows a compact bottom-left sidebar bar and a tiny blue dot on Settings when an update arrives. You can also click the version badge in Settings or choose `MicaNote → Check for Updates…` on macOS.
- 📦 **All Desktop Builds Live**: macOS (Apple Silicon / all M-series, M1–M5+), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all live with signed updater manifests.

## v0.1.1 — Public Beta（公测版） · 2026-12-26

### 简体中文
- 🖼️ **纯本地分享与导出中心**：一键将笔记生成高清分享长图（支持纸感 / 浅色 / 深色主题与可选水印）、复制图片直接粘贴进微信 / QQ、导出 PDF（系统打印）、独立离线 `.html` 网页文件、纯文本或富文本，全程本机完成，零外链更安全。
- 🔔 **可选匿名更新检查**：启动后静默检查一次新版本，有更新时在右下角轻提示；仅发送随机编号、版本号、系统与芯片类型（绝不包含笔记、录音或账号信息），可在「设置」中随时关闭，也可点「立即检查更新」。
- 🧹 **公测界面精简**：隐藏公测期暂未启用的账号订阅与云盘入口，聚焦纯本地体验；优化设置页版本标识。
- ✍️ **中文文案优化**：将会议模板与场景中的「1-on-1」统一改为更自然的「一对一沟通」。
- 📦 **安装包发布**：macOS（Apple Silicon / 所有 M 系列芯片，含 M1–M5 及更新）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）三大平台全部正式上线。

### English
- 🖼️ **Pure Local Share & Export Center**: Generate crisp share cards (Paper / Light / Dark themes with optional watermark), copy images straight to clipboard, export PDF via print, standalone offline `.html`, Markdown, or clean plain/rich text—100% locally with no external share links.
- 🔔 **Optional Anonymous Update Check**: Gently notifies you when a newer beta is available using at most one daily anonymous ping (random ID, version, OS, and chip only—zero notes or recordings). Toggle off anytime in Settings or click **Check for updates now**.
- 🧹 **Cleaner Public Beta Settings**: Hid inactive billing and cloud-storage entries during the free beta, keeping the interface focused on local-first writing.
- ✍️ **Copy Polish**: Updated Chinese meeting copy from `"1-on-1"` to natural `"一对一沟通"`.
- 📦 **Desktop Builds**: macOS (Apple Silicon / all M-series, M1–M5+), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all live.

## v0.1.0 — Public Beta（公测版） · 2026-12-26

### 简体中文
- 🎉 **公测正式开放**：全功能免费使用，无需注册账号、无需绑卡，笔记与录音 100% 留在本地。
- 🧭 **三种开箱场景包**：启动时一键选择「职场办公」、「学习与科研」或「极简写作」，自动配好目录、模板与 AI 帮手；已有笔记文件夹打开即用，不乱塞文件。
- 🎙️ **免拉机器人双轨录音**：分开录制麦克风与系统声音，离线实时出字幕，记住一次声音后自动标出说话人姓名。
- 💬 **向笔记提问（`⌘J`）**：支持问单篇或全部笔记，每条回答附上原文卡片，点击直达出处。
- 🔒 **隐私保护升级**：单篇密码锁（锁定后搜索与 AI 均不可读取）与一键「禁止 AI 读取」开关。
- 📦 **安装包发布**：macOS（Apple Silicon / M 系列芯片，含 M1–M5 及更新）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）三大平台全部正式上线。
- ⚡ **macOS 免弹窗快速安装**：支持 `curl -fsSL https://micanote.com/install.sh | sh` 与 `brew install --cask --no-quarantine doris-baby/tap/micanote`。
- 🌍 **双语下载源**：支持 GitHub Releases 官方源与 `micanote.com/dl` 国内高速下载源。

### English
- 🎉 **Public Beta Launch**: Free access to all features with no account or credit card required. 100% local storage—notes and recordings never leave your device.
- 🧭 **3 Ready-Made Setups**: Choose **Work & Meetings**, **Study & Research**, or **Minimal Writing** on launch. Existing folders open cleanly without clutter.
- 🎙️ **Bot-Free Dual-Track Recording**: Separately captures your microphone and system audio with live offline captions and automatic speaker naming.
- 💬 **Ask Your Notes (`⌘J`)**: Query one note or your entire notebook with clickable source links straight back to the original text.
- 🔒 **Privacy Controls**: Per-note password lock (hidden from search and AI) and a one-click **AI Off** switch.
- 📦 **Desktop Builds**: macOS (Apple Silicon / all M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all live.
- ⚡ **macOS Zero-Popup Quick Install**: Supports `curl -fsSL https://micanote.com/install.sh | sh` and `brew install --cask --no-quarantine doris-baby/tap/micanote`.
- 🌍 **Dual Download Mirrors**: Available via GitHub Releases (global) and `micanote.com/dl` (China fast mirror).
