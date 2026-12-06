<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/phynoma-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/phynoma-lockup-light.svg" />
    <img alt="Phynoma" src="assets/phynoma-lockup-light.svg" width="280" />
  </picture>

  <p>本地运行的 AI 编程与多模型协作工作台。</p>

  <p>
    <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="https://github.com/Tw6249/phynoma-releases/releases/latest">Releases</a> · <a href="https://github.com/Tw6249/phynoma-releases/issues">Issues</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png" />
    <img alt="Phynoma" src="assets/hero-light.png" width="100%" />
  </picture>
</p>

## 下载（v0.4.0）

桌面端已内置 Python 与 Node 运行时，下载后直接运行即可。

| 平台 | 推荐下载 | 其他格式 / 架构 |
| --- | --- | --- |
| **Windows** | [x64 安装版 `.exe`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-x64-setup.exe) | [ARM64 安装版](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-arm64-setup.exe) · [x64 便携版](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-win-x64-portable.exe) |
| **macOS** | [Apple Silicon `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-arm64.dmg) | [Intel `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-x64.dmg) · [arm64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-arm64.zip) · [x64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-mac-x64.zip) |
| **Linux** | [x86_64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-x86_64.AppImage) · [amd64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-amd64.deb) | [arm64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.AppImage) · [arm64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.deb) · [x64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-x64.tar.gz) · [arm64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/Phynoma-0.4.0-linux-arm64.tar.gz) |
| **VS Code** | [`phynoma-0.4.0.vsix`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/phynoma-0.4.0.vsix) | 校验和：[`SHA256SUMS.txt`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.4.0/SHA256SUMS.txt) |

- **macOS** 首次打开若提示未签名：`xattr -cr /Applications/Phynoma.app`
- **Linux** AppImage：`chmod +x Phynoma-0.4.0-linux-*.AppImage && ./Phynoma-0.4.0-linux-*.AppImage`
- **VS Code**：`code --install-extension phynoma-0.4.0.vsix --force`（需本机 Python 3.10+）
