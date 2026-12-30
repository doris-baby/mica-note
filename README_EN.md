<div align="center">

# MicaNote

**General AI knows the world. MicaNote actually knows you.**

Build a 100% local personal AI knowledge base on your own computer. Offline dual-track audio & speaker ID, cited cross-vault Q&A, custom AI Skills (with offline visual web reports & Word export), study mind maps & flashcards—bring any major LLM or local Ollama, with zero cloud upload.

[![Latest Release](https://img.shields.io/github/v/release/doris-baby/mica-note?label=latest&color=0ea5e9)](https://github.com/doris-baby/mica-note/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/doris-baby/mica-note/total?label=downloads&color=06b6d4)](https://github.com/doris-baby/mica-note/releases)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-38bdf8)
![Price](https://img.shields.io/badge/public%20beta-free-10b981)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local-059669)

[简体中文](./README.md) · **English**

</div>

---

## 🌐 Official Website & Links

| Link | URL |
| :--- | :--- |
| 🇺🇸 **English Website** | https://micanote.com/?lang=en |
| 🇨🇳 **中文官网** | https://micanote.com/?lang=zh |
| ⬇️ **Downloads** | https://micanote.com/#download |
| 🔒 **Local-First Privacy** | https://micanote.com/#privacy |
| 📦 **All Releases & Checksums** | https://github.com/doris-baby/mica-note/releases |

---

## ✨ Preview

### Personal AI Knowledge Base & Cited Vault Q&A

![MicaNote Hero and Cited Q&A Preview](./assets/preview-hero-en.png)

### Four Core Pillars: Audio Capture, Cited Q&A, Study Studio & Local Ownership

![MicaNote Core Capabilities Preview](./assets/preview-features-en.png)

### 100% Local-First Architecture & Model Freedom

![100% Local-First Architecture](./assets/preview-local-first-en.png)

---

## 🚀 Highlights

- **100% Local · Your Data Stays Yours, Any Model Welcome**
  No account required—every note and recording is an ordinary local file on your drive, compatible with existing Obsidian folders. Connect DeepSeek, Claude, GPT, or run fully offline with local Ollama. Write, record, and search even without Wi-Fi, with zero lock-in.
- **3 Ready-Made Knowledge Base Starters**
  Pick **Work Knowledge Base**, **Study & Research KB**, or **Personal Thinking KB** on launch to get clean folders, templates, and AI Skills. Existing note folders open cleanly as-is without extra files dropped in.
- **Bot-Free Dual-Track Recording, Speaker ID & One-Click Audio Reveal**
  Captures your voice and remote audio separately without inviting any bot to the call. Live offline captions run locally and recognize named speakers automatically—complete with speakerphone echo filtering, quiet thermal mode, crash recovery, one-click audio reveal, and named export.
- **Cited Cross-Vault Q&A & Deep Research (`⌘J`)**
  Ask about one note or your entire vault—every answer includes clickable numbered citations that jump straight to the highlighted line or exact audio timestamp. Deep Research runs parallel lookups and previews line-by-line edits before changing any note.
- **Custom AI Skill Workshop, Mind Maps & Flashcards**
  Shape meeting recaps, weekly digests, or reading workflows in plain language. Skills can read note images and produce local Word (`.docx`) files or self-contained offline visual web reports. The Study setup also includes interactive mind maps and active-recall flashcards.
- **Thoughtful Everyday Editing & Tasks**
  Clicking sidebar items or bidirectional links opens them in a new tab without replacing your current note, and tabs shrink smoothly like a browser as you open more. Drag-and-drop or copy-paste attachments into crisp cards, click and drag images to resize, track task due dates with reminders (clean daily carry-over with zero duplicates), and create local share cards and exports.
- **Layered Privacy & Free Public Beta**
  Lock sensitive notes behind a password so neither search nor AI can read them, or switch AI access off per note with one click. No credit card, no sign-up, and no note or recording limits during beta—and the local core stays free and readable forever.

---

## ⬇️ Download (v0.2.6 Public Beta)

### Recommended for macOS: Zero-Popup Quick Install

Early public beta builds are not yet Apple-notarized, so browser-downloaded DMGs may show a Gatekeeper warning. Use either command below to **auto-detect Apple Silicon or Intel and launch cleanly with zero popups** (starting with v0.1.2, future releases support one-click in-app updates):

```bash
# Option 1: One-line auto installer (all Macs)
curl -fsSL https://micanote.com/install.sh | sh

# Option 2: Homebrew Cask
brew install --cask --no-quarantine doris-baby/tap/micanote
```

### Direct Installers

Global users can grab installers directly from **GitHub Releases**. Users in mainland China can use the **Fast Mirror**.

| Platform | File | 🌍 Global (GitHub) | 🇨🇳 China Fast Mirror | Status |
| :--- | :--- | :--- | :--- | :---: |
| **macOS (Apple Silicon / M-series)** | `MicaNote_0.2.6_aarch64.dmg` | [Download](https://github.com/doris-baby/mica-note/releases/download/v0.2.6/MicaNote_0.2.6_aarch64.dmg) | [Fast Mirror](https://micanote.com/dl/v0.2.6/MicaNote_0.2.6_aarch64.dmg) | ✅ Available |
| **macOS (Intel)** | `MicaNote_0.2.6_x64.dmg` | [Download](https://github.com/doris-baby/mica-note/releases/download/v0.2.6/MicaNote_0.2.6_x64.dmg) | [Fast Mirror](https://micanote.com/dl/v0.2.6/MicaNote_0.2.6_x64.dmg) | ✅ Available |
| **Windows 10 / 11 (x64)** | `MicaNote_0.2.6_x64-setup.exe` | [Download](https://github.com/doris-baby/mica-note/releases/download/v0.2.6/MicaNote_0.2.6_x64-setup.exe) | [Fast Mirror](https://micanote.com/dl/v0.2.6/MicaNote_0.2.6_x64-setup.exe) | ✅ Available |
| **iOS / Android** | — | — | — | 🗓️ Coming Soon |

> - Windows `.msi` package is also attached on [GitHub Releases](https://github.com/doris-baby/mica-note/releases/tag/v0.2.6).

> - All releases & changelogs: [GitHub Releases](https://github.com/doris-baby/mica-note/releases)
> - Checksums (SHA-256): [releases/v0.2.6/SHA256SUMS.txt](./releases/v0.2.6/SHA256SUMS.txt)
> - Desktop installers stay around 20 MB; speech packs download on demand the first time you record.

---

## 🛠️ First-Launch Notes

Early public beta builds are not yet store-notarized, so your OS may show a one-time prompt:

- **macOS**: Drag MicaNote to Applications. If Gatekeeper blocks first launch, run:
  ```bash
  xattr -cr /Applications/MicaNote.app
  ```
  On macOS 14.2+, allow System Audio Recording and Microphone when prompted for quiet call capture.
- **Windows**: If SmartScreen appears, choose **More info** → **Run anyway**.

Full instructions and SHA-256 verification steps: [docs/INSTALL_GUIDE.md](./docs/INSTALL_GUIDE.md).

---

## ❓ FAQ

**Are there note or recording limits during the free beta?**
None at all. Everything stays on your computer—write as much and record as long as you need for free.

**Will my notes ever get locked if paid cloud features launch later?**
Never. Every note is a plain file on your drive, and the local core stays free and readable forever.

**Do I really need no account and zero cloud uploads?**
Yes—just download and open. Notes, recordings, and images stay strictly on your computer with no account required. Run fully offline with local Ollama, or optionally connect your own LLM or backup drive. MicaNote only performs lightweight anonymous update checks (never notes or personal content), which you can turn off anytime in the Software Update window.

---

## 💬 Feedback

- Bugs & feature requests: [GitHub Issues](https://github.com/doris-baby/mica-note/issues)
- Release notes: [CHANGELOG.md](./CHANGELOG.md)
- Website: [https://micanote.com](https://micanote.com)

<div align="center">

*Light, layered, and calm. Your data stays yours.*

</div>
