<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/phynoma-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/phynoma-lockup-light.svg" />
    <img alt="Phynoma" src="assets/phynoma-lockup-light.svg" width="300" />
  </picture>

  <h3>本地优先的多引擎 AI 编程与远程操控工作台</h3>

  <p>
    在一个工作台里统一驾驭 <strong>Claude Code</strong>、<strong>OpenAI Codex</strong>、<strong>DeepSeek Harness</strong>、<strong>ACP 代理</strong> 与 <strong>多模型协作</strong>——<br />
    无缝衔接 <strong>桌面端</strong>、<strong>VS Code</strong>、<strong>手机端（Android / iOS）</strong> 与 <strong>SSH 远程开发机</strong>。
  </p>

  <p>
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest">
      <img alt="Latest Release" src="https://img.shields.io/github/v/release/Tw6249/phynoma-releases?style=flat-square&label=RELEASE&color=1020B8&labelColor=0A0D16" />
    </a>
    <a href="https://github.com/Tw6249/phynoma-releases/releases">
      <img alt="Downloads" src="https://img.shields.io/github/downloads/Tw6249/phynoma-releases/total?style=flat-square&label=DOWNLOADS&color=007A3C&labelColor=0A0D16" />
    </a>
    <img alt="Platforms" src="https://img.shields.io/badge/PLATFORMS-Win%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20VS%20Code-1020B8?style=flat-square&labelColor=0A0D16" />
    <img alt="Local First" src="https://img.shields.io/badge/ARCHITECTURE-LOCAL--FIRST%20%C2%B7%20ZERO%20TELEMETRY-0A0D16?style=flat-square&labelColor=1020B8" />
  </p>

  <p>
    <strong>简体中文</strong> ·
    <a href="./README.en.md">English</a> ·
    <a href="#立即下载v070">立即下载</a> ·
    <a href="#核心能力">核心能力</a> ·
    <a href="#外部引擎能力矩阵">引擎矩阵</a> ·
    <a href="#快速开始">快速开始</a> ·
    <a href="https://github.com/Tw6249/phynoma-releases/releases">Releases</a> ·
    <a href="https://github.com/Tw6249/phynoma-releases/issues">Issues</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png" />
    <img alt="Phynoma KLEIN-22 Workbench" src="assets/hero-light.png" width="100%" />
  </picture>
</p>

---

## 立即下载（v0.7.1）

> **桌面端零依赖开箱即用**：Windows / macOS / Linux 安装包均已内置 **Python 3.12 运行时 + 后端依赖** 与 **Node.js 运行时**，下载双击即用，无需预先配置开发环境。

| 平台 | 推荐下载 | 其他格式 / 架构 |
| --- | --- | --- |
| **Windows** | [x64 安装版 `.exe`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-win-x64-setup.exe) | [ARM64 安装版](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-win-arm64-setup.exe) · [x64 便携版](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-win-x64-portable.exe) |
| **macOS** | [Apple Silicon `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-mac-arm64.dmg) | [Intel `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-mac-x64.dmg) · [arm64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-mac-arm64.zip) · [x64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-mac-x64.zip) |
| **Linux** | [x86_64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-linux-x86_64.AppImage) · [amd64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-linux-amd64.deb) | [arm64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-linux-arm64.AppImage) · [arm64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-linux-arm64.deb) · [x64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-linux-x64.tar.gz) · [arm64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-0.7.1-linux-arm64.tar.gz) |
| **Android / iOS** | [`Phynoma-android.apk`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/Phynoma-android.apk) | 局域网 / 内置免 VPN Tailscale（`tsnet`）扫码即连，支持 OTA 热更新；iOS 支持 Safari PWA 与 Xcode 构建 |
| **VS Code** | [`phynoma-0.7.1.vsix`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/phynoma-0.7.1.vsix) | 完整校验和：[`SHA256SUMS.txt`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.1/SHA256SUMS.txt) |

<details>
<summary><strong>各平台安装与首次启动说明</strong></summary>

- **Windows**：安装版支持在应用内「设置 → 外观与通用 → 检查更新」一键下载、校验 SHA-256 并重启升级。
- **macOS**：拖入 `Applications` 后首次打开若提示未公证，执行一次 `xattr -cr /Applications/Phynoma.app`。
- **Linux**：AppImage 执行 `chmod +x Phynoma-0.7.1-linux-*.AppImage && ./Phynoma-0.7.1-linux-*.AppImage`；Debian/Ubuntu 执行 `sudo apt install ./Phynoma-0.7.1-linux-*.deb`；Hyprland / i3 / Sway 等平铺窗口管理器可加 `--native-frame`。
- **VS Code**：运行 `code --install-extension phynoma-0.7.1.vsix --force`（需本机 Python 3.10+）。
- **无头远程服务器**：支持 `phynoma-server` / `python -m studio.daemon` 常驻运行，并通过桌面端「SSH 远程环境」或手机端直连控制。

</details>

---

## 核心能力

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · 外部引擎免网关开箱即用（BYOS）</h4>
      <p>
        已安装 <strong>Claude Code</strong> 或 <strong>OpenAI Codex</strong>？无需配置任何中转 API Key，打开即直接复用你原有的登录态与订阅额度；自动发现 <strong>DeepSeek Harness</strong>、<strong>Antigravity</strong>、<strong>OpenCode</strong>、<strong>Gemini CLI</strong>、<strong>Cursor Agent</strong> 等本机 ACP 代理。支持多账号档案一键切换、<strong>ACP 热连接驻留池</strong>（消除每轮冷启动）、<strong>Engine Doctor</strong> 健康体检与 429/额度受限时一键携上下文容灾接力。
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>02 · 媲美本机的手机端与跨机远程操控</h4>
      <p>
        基于 0ms 多路复用 WebSocket 控制面（<code>/api/ws</code>）与跨平台真实交互终端（<strong>Live PTY</strong>，Win32 ConPTY / POSIX pty），桌面与手机同屏镜像终端输入输出。支持手机端远程审批 Claude/Agent 敏感命令并<strong>附言拒绝指导重做</strong>；原生内置用户态 Tailscale（<code>tsnet</code>，不抢占系统 VPN）、局域网、Cloudflare HTTPS 隧道与 SSH 远程开发机直连，配以 DPoP 设备证明、端到端加密 Bark 推送与弱网离线补发。
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 · 多引擎 Worktree 并行赛马与跨引擎编排</h4>
      <p>
        在 Git 仓库中一键选 2–4 个引擎开启<strong>并行赛马（Arena / <code>/arena</code>）</strong>：各引擎在独立隔离的 Git Worktree 中同题并发编码，零污染主工作区，结果以交互式 Diff 卡片同屏对比并支持<strong>一键可撤销采纳</strong>。协作（Collab）与圆桌众议（Council）模式支持按角色单独绑定不同外部引擎；支持运行中实时插话纠偏、终端活跃会话一键接管、<code>mtime</code> 自动增量同步与 <code>--resume</code> 导出回终端。
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>04 · 全功能工程与科研一体化工作台</h4>
      <p>
        采用 <strong>KLEIN-22</strong> 直角像素仪器设计语言（7 套通过 WCAG AA 校验的明暗配色），内置文件树、CodeMirror 编辑器、Git 分支/Worktree/Diff、内置浏览器、PDF / CSV / JSON / 音视频 / 高倍图像检视器、LSP 代码诊断、跨会话自动记忆、Skills 与 MCP 中心，以及可插拔扩展生态（<strong>ScholarDeck</strong> PPTX + Typst 双引擎学术汇报、讨论式论文写作、Prompt Armor、桌面控制与 REA 逆向工程）。
      </p>
    </td>
  </tr>
</table>

---

## 外部引擎能力矩阵

| 执行引擎 | 免网关 BYOS | 多模态截图直传 | 远程审批 & 附言拒绝 | 运行中插话纠偏 | 终端实时同步 & `--resume` | Worktree 并行赛马 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phynoma 内置智能体**（多协议网关） | 网关模型 | 支持 | 支持 | 支持 | 原生会话 | 支持 |
| **Claude Code CLI** | 原生账号 / 多档案 | `stream-json` Base64 | `phynoma_guard` MCP 桥 | 中断并原生续接 | 增量同步 + `claude --resume` | 支持 |
| **OpenAI Codex CLI** | 双轨（网关 / `~/.codex`） | `-i` 临时图像直传 | 命令策略 + 沙箱 | 中断并原生续接 | 增量同步 + `codex resume` | 支持 |
| **DeepSeek Harness (DSH)** | 双轨（网关 / 原生） | 文本上下文 | 协议审批 + 附言 | 中断并续接 | 会话续接 + 插件生态 | 支持 |
| **本机 ACP 代理**（Antigravity / OpenCode / Gemini / Kiro / 自定义） | 原生账号 / 多档案 | ACP `image` 块 | 协议审批 + 附言 | 热池续接 | **Warm Pool 零冷启动** | 支持 |

> 所有外部引擎均统一支持 `/review`、`/plan`、`/init`、`/compact`、`/arena` 斜杠指令翻译，并在代码检查点回退（Rewind）后自动注入一次性同步提示，防止外部引擎记忆与已回滚文件冲突。

---

## 系统拓扑一览

```mermaid
flowchart LR
  subgraph Clients["多端交互客户端"]
    D["Desktop<br/>Windows · macOS · Linux"]
    V["VS Code Extension"]
    M["Mobile Companion<br/>Android · iOS · PWA"]
  end

  subgraph Transport["零公网暴露直连通道"]
    T1["127.0.0.1 本地回环"]
    T2["LAN / 内置 tsnet Tailscale"]
    T3["Cloudflare HTTPS / SSH 转发"]
  end

  subgraph Core["Phynoma Local Core"]
    WS["0ms WS 控制面 + Live PTY"]
    WT["Git Worktree 隔离 + 快照回退"]
    HUB["Skills / MCP Hub + Session Hub"]
  end

  subgraph Engines["多引擎执行层"]
    E1["Claude Code CLI<br/>phynoma_guard 审批桥"]
    E2["OpenAI Codex CLI<br/>网关 / BYOS 双轨"]
    E3["Warm ACP Session Pool<br/>Antigravity · OpenCode · Gemini"]
    E4["DeepSeek Harness &<br/>多模型网关智能体"]
  end

  Clients --> Transport --> Core --> Engines
```

---

## 快速开始

1. **打开即用**：下载并启动对应平台的桌面端安装包（已内置 Python 与 Node 运行时，无需额外安装）。
2. **接入你的引擎或模型**：
   - **已有 Claude Code / Codex / ACP CLI**：直接打开项目文件夹即可开始对话，无需填写网关 API Key。
   - **需要多模型网关**：按 `Ctrl/⌘ + ,` 打开「设置 → 模型源」，填入 API Key 或 OAuth 登录即可解锁多模型路由与协作模式。
3. **随时随地远程接管**：在「设置 → 远程访问」开启远程模式并生成一次性配对二维码，使用 Android App 或手机浏览器扫码即可在外查看进度、镜像终端、审批命令与一键接管工位上正在进行的终端会话。

---

## 本地优先与安全边界

- **严格本地优先**：后端默认仅监听 `127.0.0.1`，零遥测、零云端中转、零代码上传至第三方中继服务器。
- **密码学远程加固**：远程访问需显式开启并强制网段白名单（拒绝公网 IP 直连），配对码通过 `#pair=` Fragment 传递，支持 RFC 9449 `ES256` DPoP 设备私钥证明、Android Keystore / iOS Keychain 硬件存储与 Bark `AES-256-CBC` 端到端加密推送。
- **可逆代码修改**：每轮改动均自动记录文件级快照与 Git 差异，支持单文件或整轮一键撤销、对话与代码同步回退（Rewind），以及隔离 Git Worktree 并行实验。

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/social-preview-klein22.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/social-preview-klein22-light.png" />
    <img alt="Phynoma KLEIN-22" src="assets/social-preview-klein22-light.png" width="88%" />
  </picture>
</p>

<div align="center">
  <sub>
    Built with the <strong>KLEIN-22</strong> rectilinear pixel-instrument design system ·
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest">最新下载</a> ·
    <a href="https://github.com/Tw6249/phynoma-releases/issues">问题反馈与建议</a>
  </sub>
</div>
