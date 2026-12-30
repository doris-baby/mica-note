# Changelog / 更新日志

## v0.2.9 — Public Beta（公测版） · 2026-12-30

### 简体中文
- 🔍 **主编辑区搜索与替换全新移至顶部（参考 Obsidian 体验）**：
  - **顶部固定停靠、不遮挡正文**：按 `⌘F`（Windows 为 `Ctrl+F`）或从右上角「更多」菜单打开「查找与替换」，搜索栏固定停靠在编辑区顶部，长文档滚动时始终可见；分屏模式各自独立搜索，独立打开外部笔记文件时同样支持。
  - **紧凑查找 + 一键展开替换**：默认单行展示查找输入框、实时命中计数（如 `1 / 12`、`无结果`、`正则无效`）、区分大小写（`Aa`）、全字匹配、正则匹配与上/下一个跳转；点击「替换」按钮或按 `⌥⌘F`（Windows 为 `Ctrl+H`）即可展开替换行，支持「替换」与「全部替换」。
  - **完整中英文双语同步**：搜索与替换栏内所有按钮、占位符、提示与跳转行弹窗均跟随 MicaNote 语言设置（中文版全中文、英文版全英文），搜索栏打开状态下切换语言即时更新且不丢失已输入内容；同时优化中文拼音输入法选词与深浅色高亮配色。
- 🎨 **选中文字支持设置文字颜色与背景高亮**：
  - **悬浮工具栏 + 右键菜单双入口**：选中一段文字后，通过悬浮工具栏的「文字颜色」与「背景颜色」按钮或右键菜单，即可一键应用或叠加 8 种精选文字颜色与 8 种柔和背景高亮色，并支持一键「清除」恢复默认样式。
  - **快捷高亮与智能排版**：支持按 `⌘⇧H`（Windows 为 `Ctrl+Shift+H`）快速切换黄色背景高亮；支持深浅色主题自动护眼适配、加粗/斜体自动继承文字颜色、局部文字改色自然拆分，多行列表/待办批量着色时自动保留原有列表格式，同时分享与打印导出也完整保留颜色与高亮效果。
- 📦 **三平台安装包齐全**：macOS（Apple Silicon / M 系列芯片）、macOS（Intel 芯片）与 Windows 10/11（`.exe` / `.msi`）均已发布，支持应用内自动更新。

### English
- 🔍 **Obsidian-Style Top Find & Replace with Full Bilingual UI**:
  - **Pinned at the Top of Each Pane**: Press `⌘F` (`Ctrl+F` on Windows) or open **Find & Replace** from the pane More (`...`) menu to dock the search bar cleanly below the top bar — it stays fixed while scrolling long notes without obscuring text, works independently in split panes, and works in standalone external Markdown windows.
  - **Compact Find + Collapsible Replace**: Opens as a single compact Find row with live match counts (`1 / 12`, `No results`, `Invalid regex`), Match case (`Aa`), Whole word, and Regular expression toggles, plus Previous/Next navigation; click **Replace** or press `⌥⌘F` (`Ctrl+H` on Windows) to expand the Replace row with **Replace** and **Replace all**.
  - **Live Language Sync & Smoother Typing**: Every button, placeholder, tooltip, and status label matches MicaNote's active language (Simplified Chinese or English) and updates live when toggling languages without closing the bar or clearing your query, with smooth CJK input method handling and improved Light/Dark match highlights.
- 🎨 **Inline Text Color & Background Highlight on Selection**:
  - **Floating Toolbar & Context Menu**: Select any text to choose or combine 8 curated text colors and 8 soft background highlights from the floating toolbar or right-click menu, plus one-click **Clear** to reset back to default styling.
  - **Quick Highlight & Clean Formatting**: Toggle soft yellow highlight anytime with `⌘⇧H` (`Ctrl+Shift+H` on Windows); automatically adapts colors for crisp readability in both Light and Dark themes, preserves bold/italic styling, splits partial re-colored ranges cleanly, keeps list/task formatting intact on multi-line selections, and carries colors through cleanly to HTML share and print exports.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.8 — Public Beta（公测版） · 2026-12-30

### 简体中文
- ⏱️ **新增可配置的定时自动云同步**：
  - **默认开启、默认每 15 分钟同步一次**：配置好 GitHub、WebDAV 或 S3 / R2 后，打开笔记库约 15 秒自动同步一次，之后每隔 15 分钟在后台静默保持多设备笔记一致。
  - **设置页自由调整频率**：前往「设置 → 云同步」即可随时开关自动同步，支持 **5 / 10 / 15（推荐）/ 30 分钟、1 / 2 小时** 预设以及 **自定义分钟数（1–1440 分钟）**，保存后立即生效、无需重启。
  - **智能避让、安静不打扰**：录音中、应用锁屏或正在手动同步时自动跳过；刚完成手动或启动同步时不会重复连发；无改动时完全静默不弹窗、不刷新编辑器，遇到相同的后台网络报错也会去重提示避免刷屏。
  - **状态一目了然**：左下角同步按钮悬停时可查看当前自动同步频率。
- 📦 **三平台安装包齐全**：macOS（Apple Silicon / M 系列芯片）、macOS（Intel 芯片）与 Windows 10/11（`.exe` / `.msi`）均已发布，支持应用内自动更新。

### English
- ⏱️ **Configurable Scheduled Auto-Sync**:
  - **Enabled by Default Every 15 Minutes**: Once GitHub, WebDAV, or S3 / R2 is configured, MicaNote syncs automatically 15 seconds after opening your vault and every 15 minutes quietly in the background.
  - **Customizable in Settings**: Toggle auto-sync on/off anytime under **Settings → Sync** and pick from **5 / 10 / 15 (Recommended) / 30 min, 1 / 2 hours**, or a **custom interval (1–1440 minutes)** — changes apply immediately without restarting.
  - **Smart & Quiet Background Behavior**: Automatically skips while recording, locked, or syncing manually; avoids back-to-back runs right after a manual sync; stays silent with zero editor reloads when nothing changed; and deduplicates repeated background error notices.
  - **Clear Status Tooltip**: Hovering over the sidebar Sync button shows your active auto-sync interval.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.7 — Public Beta（公测版） · 2026-12-30

### 简体中文
- 🚀 **大笔记库云同步全面提速与断点续传**：
  - **先传文字笔记、再分批传附件**：当笔记库包含上千篇笔记与大量图片附件时，不再把所有文件塞进同一次全量上传。系统会优先快速上传轻量的文字笔记，再分批平稳上传图片与文档附件。
  - **每批自动保存进度、支持断点续传**：每完成一批上传就立刻保存进度；若中途因网络波动或 GitHub 频率限制中断，已上传的内容不会丢失，再次点击同步直接从断点继续，不再从头重来或只留下单个文件。
  - **遇到频率限制与网络波动自动重试**：同步 GitHub、WebDAV 与 S3 / R2 时，遇到临时繁忙或限流会自动等待并重试（真正的密码错误或权限不足仍会立刻提示，不会空等）。
  - **左下角实时同步进度与更清晰的提示**：同步按钮现在会实时显示 `已完成/总数` 或「限流等待…」，鼠标悬停可查看完整说明；同步完成与失败提示的停留时间也已延长，便于完整查看进度与排查信息。
- 📦 **三平台安装包齐全**：macOS（Apple Silicon / M 系列芯片）、macOS（Intel 芯片）与 Windows 10/11（`.exe` / `.msi`）均已发布，支持应用内自动更新。

### English
- 🚀 **Faster, Resumable Cloud Sync for Large Vaults**:
  - **Text Notes First, Attachments in Batches**: Large vaults with hundreds of notes and attachments no longer push everything in one fragile request. Lightweight text notes upload first, followed by smaller steady batches of images and documents.
  - **Per-Batch Checkpoints & Resume**: Progress is saved immediately after every completed batch. If sync is interrupted by a network hiccup or GitHub rate limit, completed files stay saved and clicking Sync again picks up right where it left off.
  - **Automatic Retry for Rate Limits & Temporary Errors**: GitHub, WebDAV, and S3 / R2 now automatically wait and retry on throttling or brief server glitches while still failing fast on real permission or credential errors.
  - **Live Progress & Longer Notifications**: The sidebar Sync button now displays live `completed/total` progress or `Rate limit…` with full details on hover, and sync success/error messages stay on screen longer so they are easy to read.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.6 — Public Beta（公测版） · 2026-12-30

### 简体中文
- ☁️ **云同步全面加固与体验优化**：
  - **GitHub 同步更省心**：支持直接粘贴仓库地址（如 `https://github.com/用户名/仓库名.git`）自动拆分填写用户名与仓库名；新建的空仓库或尚不存在的分支在首次同步时会自动完成初始化，不再报错中断；测试连接时会明确提示令牌无效、缺少写入权限或仓库不存在等问题。
  - **WebDAV 同步全面兼容坚果云等网盘**：改为逐层目录扫描，兼容坚果云、群晖、Nextcloud 等常见网盘服务；全面修复中文名与含空格、`#`、`?`、`%` 等特殊字符文件名的同步问题，避免重复建目录或同步死循环；连接失败时会给出通俗提示（例如坚果云需使用「应用密码」）。
  - **S3 / Cloudflare R2 / 阿里云 OSS / MinIO 自动适配**：自动识别不同服务商的域名格式与默认区域，自动去掉地址末尾重复的存储桶名，兼容仅授予子目录前缀权限的密钥；遇到密钥错误、区域不匹配、桶不存在或系统时间偏差时给出清晰的排查建议。
  - **端到端加密与数据安全增强**：勾选端到端加密但尚未设置加密口令时，会直接提醒并阻止同步，不再悄悄以未加密方式上传；切换同步服务、仓库或存储桶时自动隔离同步记录，避免误删本地笔记；同步时自动忽略云端无关隐藏文件；跨设备首次同步内容完全一致的笔记不再产生多余的冲突副本。
- 📦 **三平台安装包齐全**：macOS（Apple Silicon / M 系列芯片）、macOS（Intel 芯片）与 Windows 10/11（`.exe` / `.msi`）均已发布，支持应用内自动更新。

### English
- ☁️ **Major Cloud Sync Reliability & Usability Improvements**:
  - **Easier GitHub Sync**: Paste a repository URL (such as `https://github.com/user/repo.git`) to auto-fill Owner and Repository; empty repositories and missing branches are initialized automatically on first sync; connection tests now give clear guidance for invalid tokens, read-only permissions, or missing repositories.
  - **Better WebDAV Compatibility (Jianguoyun, NAS, Nextcloud, etc.)**: Switched to folder-by-folder scanning for broad server compatibility; properly handles Chinese filenames and special characters (spaces, `#`, `?`, `%`) to prevent duplicate folders or loops; connection failures now include clear hints (such as using an App Password on Jianguoyun).
  - **Smarter S3 / Cloudflare R2 / Aliyun OSS / MinIO Setup**: Automatically adapts endpoint styles and default regions, removes duplicated bucket names at the end of endpoint URLs, supports prefix-scoped access keys during connection tests, and displays actionable error guidance.
  - **Stronger Encryption & Safer Syncing**: Enabling end-to-end encryption without a saved passphrase now stops with a clear prompt instead of silently uploading unencrypted notes; switching sync targets resets the prior sync state safely to prevent accidental deletions; remote hidden/temporary files are skipped; and identical notes across devices no longer generate false conflict copies.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.5 — Public Beta（公测版） · 2026-12-30

### 简体中文
- 🖼️ **笔记图片右键菜单、多入口复制与大图预览**：
  - **像 Obsidian 一样顺手操作图片**：在笔记中右键点击图片不再回退成原始代码，弹出专属操作菜单，支持「复制图片」「复制 Markdown」「复制图片地址（网络图片）」「查看大图」「恢复原始大小（已缩放时）」「编辑图片语法」「使用默认应用 / 浏览器打开」「在访达 / 资源管理器中显示（本地图片）」「图片另存为…」和「删除图片」。
  - **多种快捷复制与剪切方式**：除了右键菜单，也可以直接点击选中图片后顶部悬浮工具栏里的「复制」按钮，或按 `⌘C` / `Ctrl+C` 复制、`⌘X` / `Ctrl+X` 剪切（可一步撤销）。支持本地笔记库图片、库外独立文档中的相对路径图片以及跨域网络图片。
  - **双击查看大图与自由缩放**：双击笔记里的图片或从右键菜单点击「查看大图」，即可打开独立预览灯箱，支持显示原始分辨率、滚轮缩放、`+` / `-` / `0` 快捷键、一键适应窗口、复制图片、另存为以及 `Esc` 或点击空白处关闭。
- 📋 **优化「标准会议纪要」模板，减少无效待办**：
  - 移除内置「标准会议纪要」模板中默认的 `- [ ] @负责人 待办事项（截止日期）` 占位行（保留 `## Action Items` 标题），新建会议不再自动生成大量无效待办。
  - 已有笔记库中未修改过的内置模板在重开应用后自动升级，完整保留用户自定义修改；同时忽略仅含空白字符的空待办行，避免误入待办列表。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 🖼️ **Image Right-Click Menu, Quick Copy & Lightbox Preview**:
  - **Obsidian-Style Context Menu**: Right-clicking an inline image keeps it rendered and selected while opening a dedicated menu with **Copy Image**, **Copy Markdown**, **Copy Image URL** (for web images), **View Full Size**, **Reset Size** (when resized), **Edit Markdown**, **Open in Default App / Open in Browser**, **Reveal in Finder / Show in File Explorer** (for local files), **Save Image As…**, and **Delete Image**.
  - **Copy & Cut Anywhere**: Copy images from the right-click menu, the selected image's floating toolbar **Copy** button, or `⌘C` / `Ctrl+C` (`⌘X` / `Ctrl+X` to cut in one undoable step). Works smoothly with local vault images, relative images in standalone external notes, and cross-origin web images.
  - **Double-Click Zoomable Lightbox**: Double-click any image or choose **View Full Size** to open an in-app preview showing original dimensions, scroll-wheel and `+` / `-` / `0` zoom controls, Fit, Copy Image, Save As, and `Esc` or backdrop dismiss.
- 📋 **Cleaner Standard Meeting Template**:
  - Removed the default `- [ ] @负责人 待办事项（截止日期）` placeholder task line from the built-in Standard Meeting template (keeping the `## Action Items` heading), so new meetings no longer add fake tasks.
  - Existing vaults with an unmodified built-in template auto-upgrade cleanly on next open while preserving user customizations; whitespace-only checklist lines are also ignored.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.4 — Public Beta（公测版） · 2026-12-30

### 简体中文
- 🗂️ **默认新页签打开 + 仿浏览器自动缩窄页签**：
  - **不再覆盖当前笔记**：点击左侧目录、收藏、模板、Skill、笔记内的双向链接、右侧反向链接、待办项、日历日记、命令面板或问答出处时，默认在新页签打开，保留当前阅读内容；已打开的笔记直接切过去不重复开，空白「新建页签」会自动复用。
  - **页签增多自动缩窄**：参考 Chrome 浏览器交互，普通页签会随数量增多等比缩窄（`200px` → `36px`），同时优先保持当前页签宽度清晰可读；较窄的非当前页签会自动隐藏关闭按钮，极窄时收起文字居中显示图标并保留悬停完整路径提示。
- 🖼️ **粘贴与插入的图片支持选中和拖动缩放**：
  - **像 Obsidian 一样自由调整大小**：点击笔记里的图片即可选中，拖动右侧或右下角手柄实时调整宽度（拖动时显示像素大小气泡，松手一次性保存、支持一步撤销）；顶部悬浮工具栏支持一键重置回原始宽度或切换编辑原文语法。
  - **快捷键顺手操作**：选中图片时支持 `Backspace` / `Delete` 删除、`Esc` 取消选中、`Enter` 在下方换行、方向键移到图片前后，点击空白处取消选中。
- ✅ **修复跨天顺延待办重复出现的问题**：
  - 日记自动带入前一天未完成待办后，待办列表、到期提醒、日历数字与统计现在只保留最新日记里的那一条，不再重复显示或重复提醒；在今天勾掉完成后，昨天旧日记里的未完成副本也不会再重新冒出来（历史日记原文完整保留不被改动）。
- 📝 **更新日志全面通俗化**：
  - 将本版及历史版本的更新说明全部改写为面向普通用户的日常语言，去掉晦涩的开发术语。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 🗂️ **Open in New Tab by Default & Browser-Style Shrinking Tabs**:
  - **Never Overwrites Your Current Note**: Clicking items in the sidebar (Files, Bookmarks, Templates, Skills), bidirectional links, backlinks, tasks, calendar daily notes, Command Palette, or Q&A citations now opens them in a new tab by default—focusing an already-open tab instead of duplicating it, and reusing a blank New Tab when active.
  - **Responsive Tab Compaction**: Like Chrome, tabs shrink smoothly (`200px` down to `36px`) as you open more notes while keeping the active tab comfortably readable; narrow inactive tabs hide the close button first, then collapse to a centered icon with a full-path tooltip on hover.
- 🖼️ **Selectable & Draggable Image Resizing**:
  - **Resize Right Inside Your Note**: Click any pasted or embedded image to select it, then drag the right-edge or bottom-right corner handle to resize smoothly with a live pixel readout (saves as one undoable step). A compact floating toolbar lets you reset to original size or edit the underlying text syntax.
  - **Convenient Keyboard Shortcuts**: With an image selected, press `Backspace` / `Delete` to remove it, `Esc` to deselect, `Enter` to add a new line below, or arrow keys to step before or after it.
- ✅ **Fixed Duplicate Daily Carry-Over Tasks**:
  - When unfinished tasks carry over into a new daily note, the Tasks list, reminders, calendar counts, and stats now show only the newest daily copy—and checking it off today prevents older copies from reappearing (historical daily note files stay completely intact).
- 📝 **Plain-Language Release Notes**:
  - Rewrote current and historical release notes into clear, everyday language without developer jargon.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.3 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 🛠️ **修复自定义 Skill 生成图文网页报告时把代码直接写进笔记的问题**：
  - **更准确理解你的格式要求**：修改内置「通用会议纪要」等 Skill 时，不再因为句子里出现「非常」「严禁编造」等常见表达而误判，也支持更多自然写法（如「用网页版」「使用 HTML 样式」「图文排版（HTML）」等）。
  - **自动识别并保存为独立报告**：即使只改了 Skill 正文，界面也会正确显示网页报告标识。无论是直接运行、工坊试跑、草稿微调还是点击采纳，只要模型生成了完整网页内容（包括格式略有残缺或内容较长被截断的情况），都会自动保存为独立报告文件，不再往笔记里塞入大段代码。
  - **清爽卡片 + 自动弹出预览**：笔记里只保留一个带 **预览** 按钮的交互式报告卡片和纯净文字摘要，生成完成后会自动弹出离线安全预览窗口（支持宽屏、阅读、手机宽度切换，也可在浏览器打开、另存为或定位文件）。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 🛠️ **Fixed Raw Markup Appearing in Notes When Generating Visual Reports**:
  - **Better Understanding of Format Requests**: Customizing built-in Skills (such as General Meeting Minutes) no longer misreads everyday phrasing (like "very clean layout" or "never invent facts"), and recognizes more natural ways to ask for a formatted web report.
  - **Automatic Standalone Report Saving**: Even when you only edit a Skill's instructions, MicaNote shows the web-report badge and automatically saves generated reports as standalone files across runs, workshop previews, draft edits, and apply actions—keeping notes free of raw markup.
  - **Clean Card & Instant Preview**: Notes now keep an interactive report card with a prominent **Preview** button plus a concise text summary. When generation finishes, a safe offline preview window opens automatically with width toggles (Full, Reading, Mobile), Open in Browser, Save As, and Reveal actions.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.2 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 🎧 **录音文件一键定位与导出**：
  - **快速找到录音位置**：在录后工具栏和逐字稿抽屉新增「定位音频」按钮与菜单，可直接打开混音、对方/系统声、麦克风音轨或整场录音文件夹（同时支持 macOS 和 Windows）。
  - **带标题导出与空间统计**：支持将任意音轨导出为「笔记标题-音轨.wav」；「设置 → 语音转写」新增「本机录音存储位置」卡片，一眼看到保存路径、录音场次与占用空间，原始录音留在系统目录，避免拖慢笔记库同步。
- 🌐 **Skill 支持生成离线图文网页报告**：
  - **离线可看的精美报告**：新增网页报告输出模式，自动生成排版清爽的卡片式单文件报告（含表格与简洁流程图），笔记里的本地图片会自动打包进报告，断网也能完整浏览。
  - **安全隔离预览与格式切换**：预览时自动屏蔽网页脚本与外部联网，提供自适应 / 阅读 / 手机宽度切换、浏览器打开、另存为和文件定位；运行前确认框新增「输出格式」开关，可临时切换或一键存回 Skill。
- 🔗 **双向链接更清晰**：将笔记内的双向链接调整为更醒目的标准链接蓝，并优化下划线、悬停反馈以及右侧反向链接卡片的高亮效果。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 🎧 **One-Click Recording Audio Reveal & Friendly Export**:
  - **Find Any Recording Instantly**: Added a **Locate Audio** button and menu to the post-recording bar and transcript drawer so you can reveal the mixed, system, or microphone track—or open the session folder—on macOS and Windows.
  - **Named Exports & Storage Overview**: Export any track as `<note-title>-<track>.wav`. Settings → ASR now shows the recordings folder path, session count, and disk usage while keeping raw audio outside your vault so syncing stays fast.
- 🌐 **Offline Visual Web Reports from Skills**:
  - **Self-Contained Reports**: Skills can now generate clean, card-based single-file web reports (with tables and crisp diagrams). Referenced local images are bundled inside the file so reports work completely offline.
  - **Safe Isolated Preview & Format Switcher**: Previews automatically strip scripts and block external connections, with width toggles (Full, Reading, Mobile), Open in Browser, Save As, and Reveal actions. The pre-run confirmation box also lets you switch output formats on the fly or save the choice back to the Skill.
- 🔗 **Clearer Bidirectional Links**: Updated bidirectional links to crisp standard link blue with clearer underlines, hover states, and matching backlink highlights.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.1 — Public Beta（公测版） · 2026-12-29

### 简体中文
- ⏰ **待办事项截止时间与双通道到期提醒**：
  - **兼容主流笔记写法**：支持为待办事项设置日期或具体时间（`📅 YYYY-MM-DD` / `📅 YYYY-MM-DD HH:mm`，也兼容常见的 `@due(...)` 等写法），跨天自动顺延未完成待办时保留原截止时间，打开旧笔记库会自动升级完成索引。
  - **应用内卡片 + 系统通知**：支持开机补发与定时检查，智能去重避免因修改正文位置而重复打扰；隐私文件夹中的待办默认在系统通知里隐藏具体内容，超过 3 条自动合并提示；提醒支持一键完成、稍后提醒（15 分钟 / 1 小时 / 明天 `09:00`）、跳转定位和忽略。
  - **编辑与侧栏联动**：编辑区将截止时间显示为可点击的彩色小标签（逾期 / 今日 / 未来 / 已完成），输入 `/due` 可快捷插入；左侧待办列表支持筛选与快捷添加，小日历标记到期圆点，并提供完整中英文设置选项。
- 📎 **兼容主流笔记的附件管理与美观卡片**：
  - **灵活存放位置**：支持统一放入 `_assets/` 附件文件夹、自定义文件夹、笔记库根目录、当前笔记同目录或子文件夹，重名自动编号不覆盖，单文件最大支持 200 MB。
  - **多种导入方式与安全保护**：支持直接拖入文件、从文件管理器复制粘贴 Word/PPT/Excel/PDF/图片等、弹窗选择或输入 `/file` 插入；自动拦截高风险可执行文件，支持另存为与在文件管理器中定位。
  - **交互式附件卡片与侧栏管理**：图片直接内联预览，其他附件展示为带类型标识、文件大小与快捷按钮的清爽卡片；左侧栏可按需开关「显示附件」，重命名自动更新全库引用，删除前提示引用数量。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- ⏰ **Task Due Dates, Times & Dual Reminders**:
  - **Open Plain-Text Format**: Add dates or times directly to task lines (`📅 YYYY-MM-DD` / `📅 YYYY-MM-DD HH:mm`, plus compatibility with common `@due(...)` formats). Unfinished daily tasks keep their deadlines when carried over, and existing vaults upgrade automatically.
  - **In-App Cards & System Notifications**: Checks on launch and periodically with smart deduplication so editing earlier lines will not trigger repeat alerts. Private folders hide task text in system notifications by default, more than 3 alerts collapse cleanly, and every reminder offers Complete, Snooze (15m / 1h / Tomorrow `09:00`), Open, and Dismiss.
  - **Seamless Editor, Sidebar & Calendar UX**: Deadlines render as clickable colored badges (overdue / today / upcoming / done) with `/due` quick insertion, sidebar filters, quick-add presets, mini-calendar deadline dots, and full Chinese/English settings.
- 📎 **Flexible Note Attachments & Rich Cards**:
  - **4 Storage Options**: Store attachments in `_assets/` (default), a custom folder, vault root, same folder as the note, or a note subfolder, with automatic duplicate numbering and a 200 MB per-file limit.
  - **Easy Import & Safety**: Drag and drop files, copy-paste Word/PPT/Excel/PDF/images from your file manager, use the file picker, or type `/file`. High-risk executable files are blocked from direct launch, with Save As and Reveal actions included.
  - **Interactive Cards & Sidebar Lifecycle**: Images preview inline while other files show crisp cards with type badges, file size, and quick buttons. Toggle **Show Attachments** in the sidebar, rename with automatic link updates across notes, and see reference counts before deleting.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.2.0 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 🧠 **AI 研究助手全面升级（安装包依然轻巧）**：
  - **内置 AI 研究助手更强大**：新增「深度研究」模式，可同时拆解最多 3 个子问题并行查找笔记（过程清晰可见）；修改或新建笔记前先给出直观的逐行对比预览，支持单条或批量应用、冲突提示和一键撤回；长对话自动精简提炼、支持对话分叉与过程导出，并新增默认关闭、纯本机运行的定时复盘/周报任务。
  - **支持本地隐私安全接口与可选外部高级引擎**：可在保持隐私边界（自动隔离私密目录、加密笔记、禁止 AI 读取内容和会议逐字稿）的前提下连接本地 AI 工具，也可在设置里按需接入外部高级 AI 引擎；安装包不捆绑额外运行环境，体积保持轻巧。
- 🔧 **连接稳定性与细节修复**：提升连接外部高级 AI 引擎时的对话解析与任务隔离稳定性，修复设置页在模型列表为空时的显示异常。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 🧠 **Upgraded AI Research Assistant (Still Lightweight)**:
  - **Stronger Built-In Assistant**: Adds **Deep Research** mode running up to 3 parallel sub-searches with clear step-by-step progress; shows line-by-line previews before creating or editing notes (with single/batch apply, conflict checks, and one-click undo); trims long chats smartly, supports branching and exporting conversations, and includes optional, off-by-default local scheduled recaps and weekly reports.
  - **Private Local Integration & Optional External Engine**: Lets local AI tools read permitted notes while strictly blocking private folders, locked notes, AI-Off notes, and meeting transcripts. You can also optionally connect an external advanced AI engine in Settings—nothing extra is bundled into the installer so downloads stay small.
- 🔧 **Reliability & Polish**: Improved stability and task separation when connecting an external AI engine, and fixed a Settings display edge case when the model list is empty.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.9 — Public Beta（公测版） · 2026-12-29

### 简体中文
- 📄 **双击或拖放直接打开本地 Markdown 文件**：支持在 macOS 和 Windows 上直接双击、拖入或用「打开方式」打开 `.md` 等本地文档。笔记库里的文件自动打开并同步；库外文件可直接独立编辑、原位保存、预览同目录图片、在文件管理器中定位或一键导入笔记库，不往外部文件夹乱塞杂项。
- 📋 **支持复制粘贴 Markdown 文件**：在文件管理器复制 `.md` 文件后，可直接粘贴进正文合并内容，或粘贴进左侧目录/空白区一键导入（重名自动编号）；同时修复编辑区右键粘贴偶尔无响应的问题。
- ✍️ **编辑器文字更清晰扎实**：优化主编辑区与标题的文字清晰度和笔画厚度，正文调整为舒适的 `15px`（行高 `1.68`），加深正文、标题、加粗与引用的对比度，微调列表圆点、复选框、光标和分隔线。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 📄 **Open Local Markdown Files Directly**: Double-click, drag in, or use "Open With" for `.md` and related documents on macOS and Windows. Files inside your vault sync naturally; external files open cleanly for editing and in-place saving without adding extra metadata folders, with relative image preview, Reveal in file manager, and one-click Import to Vault.
- 📋 **Copy & Paste Markdown Files**: Copy `.md` files in your file manager and paste directly into a note to merge content, or paste into the sidebar/workspace to import with automatic duplicate numbering. Also fixes occasional right-click Paste failures in the editor.
- ✍️ **Crisper, More Comfortable Typography**: Improved text sharpness and stroke weight in the editor and inline titles, tuned body text to `15px` (line height `1.68`), deepened contrast for text/headings/bold/quotes, and refined bullets, checkboxes, cursor width, and dividers.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.8 — Public Beta（公测版） · 2026-12-28

### 简体中文
- ✨ **左下角常驻版本与更新入口**：左侧栏底部始终显示精致的版本号（有新版本时会高亮闪烁提醒升级），当天重启应用也不会再漏掉更新提示。
- 🛡️ **精简「安全与隐私」设置页**：移除繁琐说明卡片，将「自动检查更新」开关统一放到更新弹窗底部（关闭后后台完全不发起网络请求）。
- 🎙️ **默认本地语音模型更稳妥**：默认自动选中轻量且识别准的本地语音模型，同时完整保留你自己切换过的模型选择。
- 🌐 **官网全新升级**：聚焦「通用 AI 懂世界，它只懂你」纯本地个人 AI 知识库定位，更清晰展示溯源问答、学习脑图与自测卡、自定义 AI 技能及本地大模型支持。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- ✨ **Always-Visible Bottom-Left Version & Update Pill**: The sidebar footer now quietly displays your current version and highlights when an update arrives, so same-day restarts never hide pending update prompts.
- 🛡️ **Cleaner Security & Privacy Settings**: Simplified the Security & Privacy tab and placed a clear "Automatically check for updates" toggle in the Software Update dialog footer (zero background requests when turned off).
- 🎙️ **Safer Default Speech Model**: Automatically falls back to the lightweight, accurate built-in local speech model when empty or invalid while keeping your chosen model untouched.
- 🌐 **Refreshed Website Positioning**: Updated `micanote.com` around "General AI knows the world; MicaNote knows you"—highlighting cited Q&A, study mind maps & flashcards, custom AI Skills, and local model support.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.7 — Public Beta（公测版） · 2026-12-28

### 简体中文
- ⚡ **外放会议录音防回声优化（macOS & Windows）**：开会不戴耳机时，转写前会自动对比并过滤麦克风录到的扬声器回声（不改动原始录音文件），大幅减少重复与无效识别，同时完整保留双方同时说话时的声音。
- 🧊 **离线转写静音降温模式（默认开启）**：让本地语音转写在后台低功耗运行，自动控制电脑负担并在段间留出缓冲，显著减少风扇噪音与发热。
- 🚀 **说话人区分更快更稳定**：全面提速长录音的说话人归类过程，合并过碎短句、跳过静音片段，让同一场录音多次归类的结果保持一致。
- 📊 **实时转写进度与温控提示**：「重新精转」按钮会实时显示完成百分比和当前阶段说明；「设置 → 语音转写」新增「离线转写静音降温模式」开关。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- ⚡ **Echo Filtering for Speakerphone Meetings (macOS & Windows)**: Automatically filters speaker playback leaking into your microphone before transcription (without touching original recordings), cutting duplicate words while preserving overlapping speech.
- 🧊 **Quiet Thermal Mode (On by Default)**: Runs offline transcription gently in the background with balanced pacing to reduce fan noise and laptop heat.
- 🚀 **Faster, More Consistent Speaker Separation**: Speeds up speaker grouping on long recordings, merges tiny fragments, skips silence, and keeps repeated runs consistent.
- 📊 **Live Progress & Helpful Guidance**: Shows real-time percentages and stage tooltips while re-transcribing, plus a **Quiet Thermal Mode** toggle in Settings → ASR.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.6 — Public Beta（公测版） · 2026-12-28

### 简体中文
- 📎 **回答角标直达原文与录音原声**：向笔记提问时，回答里会带上可点击的数字小角标（带时间标签的还能跳到原声），悬停即可预览出处摘要；点击自动打开对应笔记并高亮那一行，会议内容可一键播放对应时刻的原声。
- 🧠 **互动学习脑图与翻卡自测（仅「学习与科研」场景）**：根据笔记和课程逐字稿一键生成可折叠概念脑图与复习抽认卡（办公与极简场景不显示入口，保持清爽）；支持记录掌握情况、只看未掌握、随机打乱、快捷键复习及一键另存为笔记。
- 🎙️ **说话人识别与声纹更稳定**：优化多人对话区分与自定义姓名匹配，确保重复归类结果一致、降低串名误判；「设置 → 本地声纹库」新增一键清空按钮。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 📎 **Clickable Source Citations & Audio Jump**: Answers now include clickable inline badges (with timestamps for meetings and lectures). Hover to preview the exact excerpt, click to jump straight to the highlighted line, or play the matching audio moment immediately.
- 🧠 **Interactive Mind Maps & Flashcards (Study Setup Only)**: Generate collapsible concept mind maps and flip-card decks from notes and lecture transcripts (hidden in Work and Minimal setups to stay uncluttered). Tracks mastery, filters unmastered cards, shuffles, supports keyboard shortcuts, and saves as a Markdown note.
- 🎙️ **Steadier Speaker & Voiceprint Matching**: Improves multi-speaker consistency, avoids accidental name swaps, and adds a **Clear all** button in Settings → Voiceprints.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.5 — Public Beta（公测版） · 2026-12-28

### 简体中文
- 🛡️ **开始录音立即绑定笔记**：按下录音的一刻就会自动关联当前笔记并及时保存重点标记（录音期间重命名笔记也会同步更新），macOS 和 Windows 双平台均已生效。
- 📝 **实时字幕逐句及时保存**：每识别出一句就立即写入本地，修改说话人姓名也会同步更新，并修复监听启动时偶尔清空实时说话人信息的问题。
- 🩹 **意外中断检测与一键恢复**：如果录音因电脑崩溃或强退意外中断，下次打开时顶部会弹出恢复横幅，可修复录音文件并一键找回实时字幕，或保留音频自行处理。
- 🔒 **录音中误关窗口保护**：录音期间关闭窗口或退出应用会先弹出提醒，可选择「继续录音」「隐藏/最小化到后台继续录」或「停止、保存并退出」，防止误操作丢录音。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- 🛡️ **Instant Recording-to-Note Binding**: Links every recording to its note the moment you press Record and saves bookmarks continuously—even if you rename the note mid-meeting—across macOS and Windows.
- 📝 **Sentence-by-Sentence Live Caption Saving**: Saves each finalized caption right away, syncs speaker renames automatically, and fixes an issue that could clear active speaker tracking on start.
- 🩹 **Crash Detection & One-Click Recovery**: If a recording stops unexpectedly, MicaNote shows a recovery banner on next launch to repair the audio file and restore saved live captions—or dismiss while keeping your audio safe.
- 🔒 **Active Recording Exit Guard**: Warns before closing or quitting during a recording, letting you **Keep Recording**, **Hide / Minimize in Background**, or **Stop, Save & Quit**.
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.4 — Public Beta（公测版） · 2026-12-28

### 简体中文
- ✍️ **编辑区排版更清爽耐看**：将正文字号调整为更舒适的 `14px`（行高 `1.65`），大标题调整为 `22px`，并同步平衡了各级小标题、代码块、标签、列表圆点与待办勾选框的比例。
- 🛠️ **修复 macOS 更新重启后出现两个图标的问题**：优化更新后的重启衔接，确保程序坞只保留一个 MicaNote 图标（从本版本起升级后续版本生效）。
- 📦 **全平台就绪**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已上线，支持应用内自动更新。

### English
- ✍️ **Calmer Editor Typography Scale**: Tuned body text to a comfortable `14px` (`1.65` line height), inline title to `22px`, and rebalanced headings, code blocks, tags, bullets, and task checkboxes.
- 🛠️ **Fixed Duplicate macOS Dock Icon After Update**: Updated the post-update relaunch flow so macOS cleanly reuses your existing Dock icon (effective on updates starting from `v0.1.4`).
- 📦 **All Desktop Platforms Live**: macOS (Apple Silicon / M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all available with built-in auto-updates.

## v0.1.3 — Public Beta（公测版） · 2026-12-27

### 简体中文
- 🖼️ **支持看图整理与导出 Word 文档**：配合自定义 AI Skill，可读取笔记里的照片或截图并直接生成可点击打开或另存为的本地 Word（`.docx`）文档。
- 🔍 **更聪明的全库 AI 问答与历史记录**：可自主多轮查找相关笔记（过程透明可见、自动跳过私密目录、追问响应更快），新增「问答历史」抽屉和一键「存为笔记」。
- ✨ **运行前确认与草稿预览**：AI 复盘或 Skill 运行前可先调整要求和参考范围；结果先放进草稿卡片，满意再「采纳写入」，也能「一句追改」「存为常用规则」或「丢弃」。
- 🔒 **隐私保护与随时取消**：严格遵守单篇「禁止 AI 读取」与锁定加密规则（已解锁的加密笔记可手动运行 Skill）；AI 整理、问答与语音转写均支持中途随时取消。

### English
- 🖼️ **Image-Aware Skills & Word (`.docx`) Export**: Reads photos and screenshots in your notes so custom Skills can produce local Word (`.docx`) documents ready to open or save anywhere.
- 🔍 **Smarter Whole-Vault Q&A & History**: Searches across your notes in multiple steps with live progress, automatic exclusion of private folders, and faster follow-up replies—plus a Q&A History drawer and one-click **Save as Note**.
- ✨ **Pre-Run Confirmation & Draft Card**: Tweak instructions and note context before running a Skill, then review the result in a draft card to **Apply**, **Refine**, **Save Rule**, or **Discard**.
- 🔒 **Consistent Privacy & Mid-Run Cancel**: Respects **AI Off** and locked-note protections (unlocked notes allow manual Skill runs), and lets you cancel AI writing, Q&A, or transcription anytime.

## v0.1.2 — Public Beta（公测版） · 2026-12-26

### 简体中文
- 🔄 **应用内一键自动更新**：支持实时下载进度、自动校验安全性、一键重启升级，并在录音时提醒避免误中断。从本版本起无需再反复手动下载安装包（macOS 告别「已损坏」提示）。
- 🧭 **更克制的更新提醒**：没有新版本时安静不打扰；有更新时在左下角显示轻提示并在「设置」图标点亮蓝点，也可随时点左下角版本号或菜单栏 `MicaNote → Check for Updates…` 手动检查。
- 📦 **全平台正式上线**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）均已支持应用内自动更新。

### English
- 🔄 **One-Click In-App Auto-Updater**: Shows download progress, verifies update safety automatically, offers one-click restart, and warns if a recording is active. From v0.1.2 onward, updates install right inside MicaNote.
- 🧭 **Quiet Update Entry Points**: Stays out of the way when current; shows a gentle sidebar notice and small blue dot on Settings when a new version arrives. You can also check manually via the version badge or `MicaNote → Check for Updates…` on macOS.
- 📦 **All Desktop Builds Live**: macOS (Apple Silicon / all M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) all support built-in auto-updates.

## v0.1.1 — Public Beta（公测版） · 2026-12-26

### 简体中文
- 🖼️ **纯本地分享与导出中心**：一键生成高清分享长图（纸感 / 浅色 / 深色主题与可选水印）、复制图片粘贴到微信 / QQ，或导出 PDF、独立离线网页、纯文本与富文本，全程本机完成。
- 🔔 **可选匿名更新检查**：启动后静默检查新版本，有更新时在右下角轻提示；绝不发送笔记、录音或账号信息，可在「设置」里随时关闭或手动检查。
- 🧹 **界面更专注**：公测期隐藏暂未启用的订阅与云盘入口，聚焦清爽的纯本地体验。
- ✍️ **中文文案润色**：将会议模板与场景中的「1-on-1」统一改为更自然的「一对一沟通」。
- 📦 **全平台发布**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）三大平台全部上线。

### English
- 🖼️ **Pure Local Share & Export Center**: Create crisp share images (Paper / Light / Dark themes with optional watermark), copy straight to clipboard, or export PDF, standalone offline web pages, Markdown, or clean plain/rich text—100% locally.
- 🔔 **Optional Anonymous Update Check**: Quietly alerts you when a newer version arrives without ever sending notes, recordings, or account data. Turn it off anytime in Settings or check manually.
- 🧹 **Focused Beta Interface**: Hid inactive subscription and cloud entries during the free beta to keep the app calm and local-first.
- ✍️ **Copy Polish**: Updated Chinese meeting copy from `"1-on-1"` to natural `"一对一沟通"`.
- 📦 **All Desktop Builds Live**: macOS (Apple Silicon / all M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all live.

## v0.1.0 — Public Beta（公测版） · 2026-12-26

### 简体中文
- 🎉 **公测正式开放**：全功能免费使用，无需注册账号、无需绑卡，笔记与录音 100% 留在本地。
- 🧭 **三种开箱场景包**：启动时一键选择「职场办公」、「学习与科研」或「极简写作」，自动配好目录、模板与 AI 帮手；已有笔记文件夹打开即用，不乱塞文件。
- 🎙️ **免拉机器人双轨录音**：分开录制麦克风与系统声音，离线实时出字幕，记住一次声音后自动标出说话人姓名。
- 💬 **向笔记提问（`⌘J`）**：支持问单篇或全部笔记，每条回答附上原文卡片，点击直达出处。
- 🔒 **隐私保护升级**：单篇密码锁（锁定后搜索与 AI 均不可读取）与一键「禁止 AI 读取」开关。
- 📦 **安装包发布**：macOS（Apple Silicon / M 系列）、macOS（Intel）与 Windows 10/11（`.exe` / `.msi`）三大平台全部上线。
- ⚡ **macOS 免弹窗快速安装**：支持一键脚本与 Homebrew 安装，省去安全弹窗。
- 🌍 **双语下载源**：提供 GitHub 官方下载与 `micanote.com/dl` 国内高速下载。

### English
- 🎉 **Public Beta Launch**: Free access to all features with no account or credit card required. 100% local storage—notes and recordings never leave your device.
- 🧭 **3 Ready-Made Setups**: Choose **Work & Meetings**, **Study & Research**, or **Minimal Writing** on launch. Existing folders open cleanly without clutter.
- 🎙️ **Bot-Free Dual-Track Recording**: Separately captures your microphone and system audio with live offline captions and automatic speaker naming.
- 💬 **Ask Your Notes (`⌘J`)**: Query one note or your entire notebook with clickable source links straight back to the original text.
- 🔒 **Privacy Controls**: Per-note password lock (hidden from search and AI) and a one-click **AI Off** switch.
- 📦 **Desktop Builds**: macOS (Apple Silicon / all M-series), macOS (Intel), and Windows 10/11 (`.exe` / `.msi`) are all live.
- ⚡ **macOS Zero-Popup Quick Install**: Supports quick shell and Homebrew install without security popups.
- 🌍 **Dual Download Mirrors**: Available via GitHub Releases (global) and `micanote.com/dl` (China fast mirror).
