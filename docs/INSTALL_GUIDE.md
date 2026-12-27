# 安装与校验指南 / Installation & Verification Guide

[简体中文](./../README.md) · [English](./../README_EN.md)

---

## 简体中文

### 1. macOS 安装与首次打开
**推荐免弹窗方式（自动识别 M 系列 / Intel 芯片，无需手动输修复命令）：**
```bash
# 方式 A：一行命令自动安装
curl -fsSL https://micanote.com/install.sh | sh

# 方式 B：Homebrew 安装
brew install --cask --no-quarantine doris-baby/tap/micanote
```

**手动下载 DMG 方式：**
1. 下载对应芯片的安装包：
   - **所有 M 系列芯片（Apple Silicon，含 M1–M5 及更新）**：`MicaNote_0.1.3_aarch64.dmg`
   - **Intel 芯片**：`MicaNote_0.1.3_x64.dmg`
2. 双击打开 `.dmg`，将 `MicaNote` 拖入「应用程序（Applications）」文件夹。
3. 公测版尚未完成苹果商店签名，首次打开若出现「无法验证开发者」或「已损坏，无法打开」提示，请任选以下方式处理：
   - **方法一（推荐，打开「终端」执行一次即可）**：
     ```bash
     xattr -cr /Applications/MicaNote.app
     ```
   - **方法二（图形界面）**：前往「系统设置」→「隐私与安全性」→ 向下滚动找到被拦截提示 → 点击「仍要打开」。
4. 首次使用会议/课堂录音时，按系统弹窗允许 **麦克风** 和 **系统音频录制** 权限（推荐 macOS 14.2 及以上系统）。

### 2. Windows 安装与首次打开
1. 下载 `MicaNote_0.1.3_x64-setup.exe`（Windows 10 / 11，64 位）。
2. 双击运行安装向导。若出现 Windows SmartScreen「已保护你的电脑」提示，点击「**更多信息**」→「**仍要运行**」。
3. 安装完成后启动 MicaNote，根据引导选择适合你的使用场景（职场办公 / 学习与科研 / 极简写作）。

### 3. 校验安装包完整性（SHA-256）
下载后可与对应版本的 `SHA256SUMS.txt` 核对哈希值，确保文件完整未被篡改：
- **macOS**：
  ```bash
  shasum -a 256 ~/Downloads/MicaNote_0.1.3_aarch64.dmg
  ```
- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash "$HOME\Downloads\MicaNote_0.1.3_x64-setup.exe" -Algorithm SHA256
  ```

---

## English

### 1. macOS
**Recommended (zero Gatekeeper popups, auto-detects Apple Silicon / Intel):**
```bash
# Option A: One-line auto installer
curl -fsSL https://micanote.com/install.sh | sh

# Option B: Homebrew Cask
brew install --cask --no-quarantine doris-baby/tap/micanote
```

**Manual DMG install:**
1. Download the build matching your Mac:
   - **Apple Silicon (All M-series, M1–M5+)**: `MicaNote_0.1.3_aarch64.dmg`
   - **Intel**: `MicaNote_0.1.3_x64.dmg`
2. Open the `.dmg` and drag `MicaNote` into **Applications**.
3. Public beta builds are not yet notarized. If macOS blocks the first launch:
   - **Option 1 (Terminal, run once)**:
     ```bash
     xattr -cr /Applications/MicaNote.app
     ```
   - **Option 2 (System Settings)**: Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
4. Grant **Microphone** and **System Audio Recording** permissions when prompted (macOS 14.2+ recommended).

### 2. Windows
1. Download `MicaNote_0.1.3_x64-setup.exe` (Windows 10 / 11, 64-bit).
2. Run the installer. If Windows SmartScreen appears, click **More info** → **Run anyway**.

### 3. Verify Integrity (SHA-256)
Compare your downloaded file against `releases/<version>/SHA256SUMS.txt`:
- **macOS**:
  ```bash
  shasum -a 256 ~/Downloads/MicaNote_0.1.3_aarch64.dmg
  ```
- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash "$HOME\Downloads\MicaNote_0.1.3_x64-setup.exe" -Algorithm SHA256
  ```
