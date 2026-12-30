<div align="center">

# MicaNote（云母笔记）

**通用 AI 懂世界，它只懂你。建在自己电脑里的个人 AI 知识库。**

把会议、课堂、阅读与灵感沉淀为纯本地知识资产。离线双轨录音认人、全库溯源问答、自定义 AI Skill（支持离线图文报告与 Word 导出）、研学脑图与复习卡——自由接入主流大模型或本地 Ollama，数据永远留在你电脑里。

[![Latest Release](https://img.shields.io/github/v/release/doris-baby/mica-note?label=最新版本&color=0ea5e9)](https://github.com/doris-baby/mica-note/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/doris-baby/mica-note/total?label=累计下载&color=06b6d4)](https://github.com/doris-baby/mica-note/releases)
![Platform](https://img.shields.io/badge/支持平台-macOS%20%7C%20Windows-38bdf8)
![Price](https://img.shields.io/badge/公测期-全功能免费-10b981)
![Privacy](https://img.shields.io/badge/隐私保护-100%25%20纯本地-059669)

**简体中文** · [English](./README_EN.md)

</div>

---

## 🌐 官网与直达链接

| 入口 | 链接 |
| :--- | :--- |
| 🇨🇳 **中文官网** | https://micanote.com/?lang=zh |
| 🇺🇸 **English Website** | https://micanote.com/?lang=en |
| ⬇️ **下载页直达** | https://micanote.com/#download |
| 🔒 **纯本地隐私承诺** | https://micanote.com/#privacy |
| 📦 **全部历史版本与校验值** | https://github.com/doris-baby/mica-note/releases |

---

## ✨ 界面预览

### 全库溯源问答与个人 AI 知识库

![MicaNote 首页与全库溯源问答预览](./assets/preview-hero.png)

### 四大核心能力：录音认人、溯源问答、脑图复习卡与 AI Skill 工坊

![MicaNote 四大核心能力预览](./assets/preview-features.png)

### 纯本地数据主权，模型自由切换

![纯本地不上传云端架构](./assets/preview-local-first.png)

---

## 🚀 核心亮点

- **100% 纯本地 · 数据永远属于你，模型自由选**
  无需注册账号，所有笔记与录音都是留在你电脑里的通用文件，可直接打开已有 Obsidian 文件夹；自由接入 DeepSeek、Claude、GPT 等主流大模型，或完全离线运行本地 Ollama。断网照样写、照样录、照样查，永不怕停服或锁死数据。
- **三种开箱知识库起点**
  首次打开只需选择「职场知识库」、「学习与科研库」或「个人思考库」，自动配好干净的目录、常用模板与 AI Skill。已有旧笔记文件夹打开即用，绝不往里面乱塞文件。
- **免拉机器人双轨录音 + 离线认人 + 一键定位导出**
  分开录制自己的声音和对方声音，无需拉任何机器人进会议；离线实时出字幕，记住一次声音后自动标出真实姓名。支持外放防回声与静音降温模式，意外中断可一键恢复，录完还能直接定位音频文件或按笔记标题导出。
- **全库溯源问答与深度研究（`⌘J`）**
  随时向单篇或整个知识库提问，每条回答都附上可点击的数字角标和原文出处卡片，点击直达对应行或会议原声时刻；支持多步骤深度研究，AI 修改或新建笔记前先展示逐行对比预览，满意再应用。
- **自定义 AI Skill 工坊 + 研学脑图与复习卡**
  用自然语言就能定制会议纪要、周报总结或精读流程，支持读取笔记里的图片并生成本地 Word（`.docx`）文档或可离线安全预览的图文网页报告；「学习与科研」场景还内置交互式思维导图与主动回忆复习卡。
- **顺手高效的日常笔记与待办体验**
  点击左侧目录、收藏、模板、Skill 或双向链接默认在新页签打开，不覆盖当前阅读内容，页签增多时像浏览器一样自动缩窄；支持拖放或复制粘贴附件生成交互式卡片、点击选中并拖动缩放图片、待办截止时间与到期提醒（跨天顺延自动去重），以及纯本地分享长图与多格式导出中心。
- **分级隐私保护 + 公测期全功能免费**
  敏感笔记可单独加密码锁（锁住后搜索和 AI 都不会读到），也能一键开启「禁止 AI 读取」。公测期无需绑卡或登录，无限笔记、无限录音；即使未来推出云端增值服务，本地核心能力与所有文件也永久免费可读。

---

## ⬇️ 下载安装包（v0.2.8 公测版）

### macOS 推荐：一行命令免弹窗快速安装

公测版尚未提交苹果商店公证，浏览器直接下载 DMG 可能会触发「已损坏」提示。用下面任一命令安装，**自动识别 M 系列或 Intel 芯片，零弹窗直接打开**（从 v0.1.2 起，后续版本支持在应用内一键自动更新）：

```bash
# 方式 1：一行命令自动安装（所有 Mac 通用，优先走国内高速源）
curl -fsSL https://micanote.com/install.sh | sh

# 方式 2：Homebrew 安装
brew install --cask --no-quarantine doris-baby/tap/micanote
```

### 各平台安装包直下

国内用户推荐使用**国内高速源**；海外用户或习惯使用 GitHub 的用户请点击 **GitHub 官方源**。

| 平台与芯片 | 安装包文件名 | 🇨🇳 国内用户高速源 | 🌍 海外 / GitHub 官方源 | 状态 |
| :--- | :--- | :--- | :--- | :---: |
| **macOS（Apple Silicon / M 系列芯片）** | `MicaNote_0.2.8_aarch64.dmg` | [高速下载](https://micanote.com/dl/v0.2.8/MicaNote_0.2.8_aarch64.dmg) | [GitHub 下载](https://github.com/doris-baby/mica-note/releases/download/v0.2.8/MicaNote_0.2.8_aarch64.dmg) | ✅ 立即下载 |
| **macOS（Intel 芯片）** | `MicaNote_0.2.8_x64.dmg` | [高速下载](https://micanote.com/dl/v0.2.8/MicaNote_0.2.8_x64.dmg) | [GitHub 下载](https://github.com/doris-baby/mica-note/releases/download/v0.2.8/MicaNote_0.2.8_x64.dmg) | ✅ 立即下载 |
| **Windows 10 / 11（64 位）** | `MicaNote_0.2.8_x64-setup.exe` | [高速下载](https://micanote.com/dl/v0.2.8/MicaNote_0.2.8_x64-setup.exe) | [GitHub 下载](https://github.com/doris-baby/mica-note/releases/download/v0.2.8/MicaNote_0.2.8_x64-setup.exe) | ✅ 立即下载 |
| **iOS / Android 手机端** | — | — | — | 🗓️ 公测筹备中 |

> - Windows 同时提供 `.msi` 企业安装包（[GitHub Releases](https://github.com/doris-baby/mica-note/releases/tag/v0.2.8)）。

> - 全部版本、更新日志与安装包下载：[GitHub Releases](https://github.com/doris-baby/mica-note/releases)
> - 文件完整性校验（SHA-256）：[releases/v0.2.8/SHA256SUMS.txt](./releases/v0.2.8/SHA256SUMS.txt)
> - 安装包保持约 20 MB 轻量体积，离线语音模型会在你首次使用时按需下载。

---

## 🛠️ 首次安装提示

公测早期安装包尚未完成商店签名，首次打开时系统可能会弹出安全提示：

- **macOS 用户**：拖入「应用程序」后，若提示「无法验证开发者」或「已损坏」，请在终端运行下面命令即可正常打开：
  ```bash
  xattr -cr /Applications/MicaNote.app
  ```
  使用免拉机器人录音功能时，macOS 14.2+ 系统会提示授权「系统音频录制」与「麦克风」，允许即可。
- **Windows 用户**：若 SmartScreen 弹出提示，点击「更多信息」→「仍要运行」。

详细图文指引与校验步骤请查看：[安装与常见问题指南（docs/INSTALL_GUIDE.md）](./docs/INSTALL_GUIDE.md)。

---

## ❓ 常见问题

**Q：公测期免费有笔记数量或录音时长限制吗？**
没有任何限制。笔记存在你自己的电脑里，写多少篇、录多久都完全免费。

**Q：以后推出收费功能，现在写的笔记会被锁住吗？**
绝对不会。所有内容都是保存在本机的通用文件，本地核心能力永久免费，随时可自由打开或带走。

**Q：真的不需要注册账号、也不上传数据吗？**
是的，下载打开就能直接用。笔记、录音、图片和私密想法全部只留在你自己的电脑里；我们不提供账号体系，也不收集任何内容。你可以完全离线运行本地 Ollama，或按需自行接入常用的大模型与网盘备份服务。为了让公测版及时收到更新提醒，应用仅做轻量匿名版本检查（不含任何笔记或个人信息），也可在软件更新窗口中随时关闭自动检查。

---

## 💬 反馈与交流

- 提交 Bug 或功能建议：[GitHub Issues](https://github.com/doris-baby/mica-note/issues)
- 查看更新记录：[CHANGELOG.md](./CHANGELOG.md)
- 官方网站：[https://micanote.com](https://micanote.com)

<div align="center">

*像云母一样轻薄、层理分明。你的数据永远属于你。*

</div>
