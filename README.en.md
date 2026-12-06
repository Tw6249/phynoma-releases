<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/phynoma-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/phynoma-lockup-light.svg" />
    <img alt="Phynoma — Natural Intelligence" src="assets/phynoma-lockup-light.svg" width="340" />
  </picture>

  <p><strong>Local-first multi-model collaboration and agentic workbench.</strong><br />Available as a standalone desktop app (Windows / macOS / Linux) and VS Code extension, with a built-in multi-protocol gateway, automatic snapshots, and one-click undo.</p>

  <p>
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/Tw6249/phynoma-releases?color=0D9488&style=flat-square&label=release" /></a>
    <a href="#download"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4F46E5?style=flat-square" /></a>
    <a href="#vs-code-extension"><img alt="VS Code Extension" src="https://img.shields.io/badge/VS%20Code-Extension-007ACC?style=flat-square" /></a>
  </p>

  <p>
    <a href="./README.md">简体中文</a> · <strong>English</strong>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest">Latest Release</a> · <a href="#installation">Installation</a> · <a href="https://github.com/Tw6249/phynoma-releases/issues">Issues</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png" />
    <img alt="Phynoma workbench preview" src="assets/hero-light.png" width="100%" />
  </picture>
</p>

---

> This is the **official Phynoma distribution repository** for compiled installers, the VS Code extension (`.vsix`), and SHA-256 checksums. Source code is not hosted here.

## Download

Visit **[GitHub Releases (Latest)](https://github.com/Tw6249/phynoma-releases/releases/latest)** or download `v0.4.0` directly below:

> **Zero-dependency desktop installers**: Windows, macOS, and Linux desktop packages bundle a standalone **Python 3.12 runtime + backend dependencies** and reuse the embedded **Node.js runtime** — no manual Python or Node.js installation required.

| Platform | Recommended Installer | Other Builds |
| --- | --- | --- |
| **Windows** | [x64 Setup `.exe`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-x64-setup.exe) | [ARM64 Setup](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-arm64-setup.exe) · [x64 Portable](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-x64-portable.exe) |
| **macOS** | [Apple Silicon `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-arm64.dmg) | [Intel `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-x64.dmg) · [arm64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-arm64.zip) · [x64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-x64.zip) |
| **Linux** | [x86_64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-x86_64.AppImage) · [amd64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-amd64.deb) | [arm64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.AppImage) · [arm64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.deb) · [x64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-x64.tar.gz) · [arm64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.tar.gz) |
| **VS Code** | [`phynoma-0.4.0.vsix`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/phynoma-0.4.0.vsix) | SHA-256 Checksums: [`SHA256SUMS.txt`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/SHA256SUMS.txt) |

## Installation

### Windows
- **Installer (recommended)**: Run `Phynoma-*-win-x64-setup.exe` (or `*-win-arm64-setup.exe` on ARM64). Supports in-app update checking with SHA-256 verification.
- **Portable**: Run `Phynoma-*-win-x64-portable.exe` directly.

### macOS
- **Apple Silicon (M1/M2/M3/M4)**: Download `Phynoma-*-mac-arm64.dmg` (or `.zip`).
- **Intel Mac**: Download `Phynoma-*-mac-x64.dmg` (or `.zip`).
- After dragging to `Applications`, if macOS shows an unnotarized app warning, run once:
  ```bash
  xattr -cr /Applications/Phynoma.app
  ```

### Linux
- **AppImage (recommended)**:
  ```bash
  chmod +x Phynoma-*-linux-*.AppImage && ./Phynoma-*-linux-*.AppImage
  ```
- **Debian / Ubuntu**: `sudo apt install ./Phynoma-*-linux-*.deb`
- **Tarball**: Extract `.tar.gz` and run `./phynoma` (pass `--native-frame` on tiling WMs like Hyprland / i3 / Sway).

### VS Code Extension
The standalone `.vsix` requires local Python 3.10+:
```bash
code --install-extension phynoma-0.4.0.vsix --force
```
Or open the Extensions sidebar `···` menu → **Install from VSIX…**.

---

<sub>Phynoma · Natural Intelligence — Found a bug or have feedback? Open an <a href="https://github.com/Tw6249/phynoma-releases/issues">Issue</a>.</sub>
