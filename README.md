<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/phynoma-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/phynoma-lockup-light.svg" />
    <img alt="Phynoma — Natural Intelligence" src="assets/phynoma-lockup-light.svg" width="340" />
  </picture>

  <p><strong>本地优先的多模型协作与智能体工作台</strong><br />支持桌面端（Windows / macOS / Linux）与 VS Code 插件，开箱即用，内置多协议模型网关、自动快照与一键撤销。</p>

  <p>
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/Tw6249/phynoma-releases?color=0D9488&style=flat-square&label=release" /></a>
    <a href="#下载安装"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4F46E5?style=flat-square" /></a>
    <a href="#vs-code-插件"><img alt="VS Code Extension" src="https://img.shields.io/badge/VS%20Code-Extension-007ACC?style=flat-square" /></a>
  </p>

  <p>
    <strong>简体中文</strong> · <a href="./README.en.md">English</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest">最新下载</a> · <a href="#安装说明">安装说明</a> · <a href="https://github.com/Tw6249/phynoma-releases/issues">问题反馈</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png" />
    <img alt="Phynoma 工作台界面" src="assets/hero-light.png" width="100%" />
  </picture>
</p>

---

> 本仓库为 **Phynoma 官方发布与下载仓库**，仅提供各平台正式版安装包、VS Code 插件（`.vsix`）及 SHA-256 校验文件，不包含源代码。

## 下载安装

前往 **[GitHub Releases（最新版本）](https://github.com/Tw6249/phynoma-releases/releases/latest)** 下载对应平台安装包，或直接点击下方 `v0.4.0` 快捷链接：

> **桌面端零依赖开箱即用**：Windows / macOS / Linux 桌面安装包已内置完整的 **Python 3.12 运行时与后端依赖**，并自动复用内置 **Node.js 运行时**，无需提前安装 Python 或 Node.js，下载双击即可使用。

| 平台 | 推荐安装包 | 其他格式 / 架构 |
| --- | --- | --- |
| **Windows** | [x64 安装版 `.exe`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-x64-setup.exe) | [ARM64 安装版](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-arm64-setup.exe) · [x64 便携版](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-x64-portable.exe) |
| **macOS** | [Apple Silicon `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-arm64.dmg) | [Intel `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-x64.dmg) · [arm64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-arm64.zip) · [x64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-x64.zip) |
| **Linux** | [x86_64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-x86_64.AppImage) · [amd64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-amd64.deb) | [arm64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.AppImage) · [arm64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.deb) · [x64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-x64.tar.gz) · [arm64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.tar.gz) |
| **VS Code** | [`phynoma-0.4.0.vsix`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/phynoma-0.4.0.vsix) | 全部校验和：[`SHA256SUMS.txt`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/SHA256SUMS.txt) |

## 安装说明

### Windows
- **安装版（推荐）**：双击 `Phynoma-*-win-x64-setup.exe`（ARM64 设备选 `*-win-arm64-setup.exe`）安装。支持在应用内 **设置 → 外观与通用 → 检查更新** 一键下载、校验 SHA-256 并重启升级。
- **便携版**：直接运行 `Phynoma-*-win-x64-portable.exe`。

### macOS
- **Apple Silicon (M1/M2/M3/M4)**：下载 `Phynoma-*-mac-arm64.dmg`（或 `.zip`）。
- **Intel Mac**：下载 `Phynoma-*-mac-x64.dmg`（或 `.zip`）。
- 拖入 `Applications` 后首次打开若触发未公证提示，在终端执行一次：
  ```bash
  xattr -cr /Applications/Phynoma.app
  ```

### Linux
- **AppImage（推荐）**：
  ```bash
  chmod +x Phynoma-*-linux-*.AppImage && ./Phynoma-*-linux-*.AppImage
  ```
- **Debian / Ubuntu**：`sudo apt install ./Phynoma-*-linux-*.deb`
- **通用压缩包**：解压 `.tar.gz` 后运行 `./phynoma`（Hyprland / i3 / Sway 等平铺窗口管理器可传入 `--native-frame`）。

### VS Code 插件
独立安装的 VS Code 插件需本机配备 Python 3.10+：
```bash
code --install-extension phynoma-0.4.0.vsix --force
```
或在 VS Code 扩展面板右上角 `···` → **从 VSIX 安装…** 选择下载的 `.vsix` 文件。

## 本地隐私与卸载

- **纯本机运行、零遥测**：所有会话、快照与配置仅保存在你的本机应用数据目录，不上传任何代码或使用数据。
- **应用数据目录与卸载**：

| 形态 | 数据目录 | 完整卸载方式 |
| --- | --- | --- |
| **Windows 桌面端** | `%APPDATA%\Phynoma\data\` | 在系统「已安装的应用」卸载，按需删除 `%APPDATA%\Phynoma\` |
| **macOS 桌面端** | `~/Library/Application Support/Phynoma/data/` | 将 `/Applications/Phynoma.app` 移入废纸篓，按需删除该目录 |
| **Linux 桌面端** | `~/.config/Phynoma/data/` | `sudo apt remove phynoma`（或删除 AppImage），按需删除该目录 |
| **VS Code 插件** | `.../globalStorage/phynoma.phynoma/data/` | `code --uninstall-extension phynoma.phynoma` |

---

<sub>Phynoma · Natural Intelligence — 遇到问题或有功能建议？欢迎在 <a href="https://github.com/Tw6249/phynoma-releases/issues">Issues</a> 中反馈。</sub>
