<div align="center">

# MicaNote

**Fast local notes that listen, organize, and answer.**

Meetings, lectures, or daily writing—ready on day one. Live offline captions, instant takeaways, and 100% of your files stay on your computer.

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

![MicaNote Hero Preview](./assets/preview-hero-en.png)

![100% Local-First Architecture](./assets/preview-local-first-en.png)

---

## 🚀 Highlights

- **100% Local · Zero Cloud Upload**
  No account required and never routed through third-party servers. Write, record, and transcribe smoothly even offline on flights or trains; keep confidential meetings and personal drafts strictly on your own drive.
- **3 Ready-Made Setups**
  Pick **Work & Meetings**, **Study & Research**, or **Minimal Writing** on launch to get clean folders, templates, and AI helpers. Existing note folders open cleanly as-is without extra files dropped in.
- **Bot-Free Dual-Track Recording & Speaker ID**
  Captures your voice and remote audio separately without inviting any bot to the call. Live offline captions run locally, and naming a speaker once lets MicaNote recognize them next time.
- **Ask Your Notes, Jump Straight to Proof**
  Press `⌘J` to ask about one note or your whole notebook—every answer includes source cards that jump directly back to the original passage.
- **Password Lock & One-Click AI Off Switch**
  Lock sensitive notes behind a password so neither search nor AI can read them, or switch AI access off per note with one click.
- **Free During Public Beta**
  No credit card, no sign-up, and no note or recording limits. Even if optional cloud perks arrive later, local writing, offline core features, and all your notes stay free and readable forever.

---

## ⬇️ Download (v0.1.5 Public Beta)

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
| **macOS (Apple Silicon / M-series)** | `MicaNote_0.1.5_aarch64.dmg` | [Download](https://github.com/doris-baby/mica-note/releases/download/v0.1.5/MicaNote_0.1.5_aarch64.dmg) | [Fast Mirror](https://micanote.com/dl/v0.1.5/MicaNote_0.1.5_aarch64.dmg) | ✅ Available |
| **macOS (Intel)** | `MicaNote_0.1.5_x64.dmg` | [Download](https://github.com/doris-baby/mica-note/releases/download/v0.1.5/MicaNote_0.1.5_x64.dmg) | [Fast Mirror](https://micanote.com/dl/v0.1.5/MicaNote_0.1.5_x64.dmg) | ✅ Available |
| **Windows 10 / 11 (x64)** | `MicaNote_0.1.5_x64-setup.exe` | [Download](https://github.com/doris-baby/mica-note/releases/download/v0.1.5/MicaNote_0.1.5_x64-setup.exe) | [Fast Mirror](https://micanote.com/dl/v0.1.5/MicaNote_0.1.5_x64-setup.exe) | ✅ Available |
| **iOS / Android** | — | — | — | 🗓️ Coming Soon |

> - Windows `.msi` package is also attached on [GitHub Releases](https://github.com/doris-baby/mica-note/releases/tag/v0.1.5).

> - All releases & changelogs: [GitHub Releases](https://github.com/doris-baby/mica-note/releases)
> - Checksums (SHA-256): [releases/v0.1.5/SHA256SUMS.txt](./releases/v0.1.5/SHA256SUMS.txt)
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
Yes—just download and open. Notes, recordings, and images stay strictly on your computer with no account required. To alert you about new beta builds, MicaNote performs at most one optional anonymous update check per day (random ID, app version, OS, and chip only—no notes or audio), which you can turn off anytime in Settings. Network access for backups or AI only happens when you configure your own services.

---

## 💬 Feedback

- Bugs & feature requests: [GitHub Issues](https://github.com/doris-baby/mica-note/issues)
- Release notes: [CHANGELOG.md](./CHANGELOG.md)
- Website: [https://micanote.com](https://micanote.com)

<div align="center">

*Light, layered, and calm. Your data stays yours.*

</div>
