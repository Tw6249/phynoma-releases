<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/phynoma-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/phynoma-lockup-light.svg" />
    <img alt="Phynoma" src="assets/phynoma-lockup-light.svg" width="300" />
  </picture>

  <h3>Local-First Multi-Engine AI Coding &amp; Remote Workbench</h3>

  <p>
    One control plane for <strong>Claude Code</strong>, <strong>OpenAI Codex</strong>, <strong>DeepSeek Harness</strong>, <strong>ACP agents</strong>, and <strong>multi-model collaboration</strong> —<br />
    across <strong>Desktop</strong>, <strong>VS Code</strong>, <strong>Mobile (Android / iOS)</strong>, and <strong>SSH remote dev machines</strong>.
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
    <a href="./README.md">简体中文</a> ·
    <strong>English</strong> ·
    <a href="#download-v070">Download</a> ·
    <a href="#highlights">Highlights</a> ·
    <a href="#supported-engines-matrix">Engines Matrix</a> ·
    <a href="#quick-start">Quick Start</a> ·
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

## Download (v0.7.0)

> **Zero-dependency desktop installers**: Windows, macOS, and Linux packages bundle a standalone **Python 3.12 runtime + backend dependencies** and reuse the embedded **Node.js runtime** — download and launch immediately with no environment setup.

| Platform | Recommended | Other Formats / Architectures |
| --- | --- | --- |
| **Windows** | [x64 Setup `.exe`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-win-x64-setup.exe) | [ARM64 Setup](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-win-arm64-setup.exe) · [x64 Portable](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-win-x64-portable.exe) |
| **macOS** | [Apple Silicon `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-mac-arm64.dmg) | [Intel `.dmg`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-mac-x64.dmg) · [arm64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-mac-arm64.zip) · [x64 `.zip`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-mac-x64.zip) |
| **Linux** | [x86_64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-linux-x86_64.AppImage) · [amd64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-linux-amd64.deb) | [arm64 `.AppImage`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-linux-arm64.AppImage) · [arm64 `.deb`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-linux-arm64.deb) · [x64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-linux-x64.tar.gz) · [arm64 `.tar.gz`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-0.7.0-linux-arm64.tar.gz) |
| **Android / iOS** | [`Phynoma-android.apk`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/Phynoma-android.apk) | LAN + embedded userspace Tailscale (`tsnet`, coexists with OS VPN) QR pairing & live OTA sync; iOS via PWA or Xcode build |
| **VS Code** | [`phynoma-0.7.0.vsix`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/phynoma-0.7.0.vsix) | Checksums: [`SHA256SUMS.txt`](https://github.com/Tw6249/phynoma-releases/releases/download/v0.7.0/SHA256SUMS.txt) |

<details>
<summary><strong>Platform installation &amp; first-launch notes</strong></summary>

- **Windows**: The setup installer supports in-app upgrades via **Settings → General → Check for Updates** with SHA-256 verification.
- **macOS**: After dragging into `Applications`, if Gatekeeper warns about an unsigned app, run `xattr -cr /Applications/Phynoma.app` once.
- **Linux**: AppImage: `chmod +x Phynoma-0.7.0-linux-*.AppImage && ./Phynoma-0.7.0-linux-*.AppImage`; Debian/Ubuntu: `sudo apt install ./Phynoma-0.7.0-linux-*.deb`; pass `--native-frame` for tiling WMs (Hyprland / i3 / Sway).
- **VS Code**: `code --install-extension phynoma-0.7.0.vsix --force` *(requires local Python 3.10+)*.
- **Headless Dev Servers**: Run `phynoma-server` / `python -m studio.daemon` on Linux/macOS boxes and connect from Desktop (SSH tunnel) or Mobile.

</details>

---

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>01 · Zero-Gateway BYOS for All Your CLI Engines</h4>
      <p>
        Already signed in to <strong>Claude Code</strong> or <strong>OpenAI Codex</strong>? Start coding immediately with zero API keys — Phynoma reuses your native subscription and auto-discovers <strong>DeepSeek Harness</strong>, <strong>Antigravity</strong>, <strong>OpenCode</strong>, <strong>Gemini CLI</strong>, <strong>Cursor Agent</strong>, and custom ACP agents. Includes multi-account profile switching, a <strong>Warm ACP Session Pool</strong> (zero per-turn cold starts), on-demand <strong>Engine Doctor</strong> diagnostics, and 1-click context failover on quota/429 errors.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>02 · Mobile &amp; Remote Control That Feels Native</h4>
      <p>
        Powered by a 0ms multiplexed WebSocket control plane (<code>/api/ws</code>) and real cross-platform <strong>Live PTY</strong> mirroring (Win32 ConPTY / POSIX pty) between desktop and phone. Approve or reject Claude/Agent commands remotely with <strong>"Deny with Guidance Note"</strong>. Connects over LAN, embedded userspace Tailscale (<code>tsnet</code>, never hijacks OS VPN), on-demand Cloudflare HTTPS tunnel, or SSH — secured by RFC 9449 DPoP device proofs, E2EE Bark push, and offline outbox recovery.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>03 · Multi-Engine Worktree Arena &amp; Orchestration</h4>
      <p>
        Pit 2–4 engines against each other on the same task with <strong>Parallel Arena (<code>/arena</code>)</strong>: each contestant runs inside an isolated Git Worktree without touching your main tree, presenting interactive side-by-side diffs with <strong>1-click undoable Apply Winner</strong>. Bind external engines per role in Collab &amp; Council modes, steer active runs mid-flight, take over live terminal sessions in 1 click, auto-sync via <code>mtime</code>, and jump back to CLI via <code>--resume</code>.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>04 · Full-Stack Engineering &amp; Research Workbench</h4>
      <p>
        Crafted in the <strong>KLEIN-22</strong> rectilinear pixel-instrument design system (7 WCAG AA palettes) with file tree, CodeMirror editor, Git branches/worktrees/diffs, built-in browser, native PDF / CSV / JSON / media / zoomable image viewers, LSP diagnostics, persistent memory, Skills &amp; MCP Hub, and modular extensions (<strong>ScholarDeck</strong> dual-engine PPTX + Typst decks, Academic Writing, Prompt Armor, Computer Use, and REA Reverse Engineering).
      </p>
    </td>
  </tr>
</table>

---

## Supported Engines Matrix

| Engine | Zero-Gateway BYOS | Multimodal Images | Remote Approval &amp; Deny Note | Live Steering | Terminal Live Sync &amp; `--resume` | Worktree Arena |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phynoma Built-in Agent** (Multi-Protocol Gateway) | Gateway models | Yes | Yes | Yes | Native threads | Yes |
| **Claude Code CLI** | Native auth / Profiles | `stream-json` Base64 | `phynoma_guard` MCP bridge | Interrupt &amp; native resume | Auto-sync + `claude --resume` | Yes |
| **OpenAI Codex CLI** | Dual-track (Gateway / `~/.codex`) | `-i` staged images | Policy + OS sandbox | Interrupt &amp; native resume | Auto-sync + `codex resume` | Yes |
| **DeepSeek Harness (DSH)** | Dual-track (Gateway / Native) | Text context | Protocol approval + note | Interrupt &amp; resume | Resume + plugin ecosystem | Yes |
| **Local ACP Agents** (Antigravity / OpenCode / Gemini / Kiro / Custom) | Native auth / Profiles | ACP `image` blocks | Protocol approval + note | Warm-pool resume | **Warm Pool zero cold-start** | Yes |

> Unified `/review`, `/plan`, `/init`, `/compact`, and `/arena` slash commands work across every external engine, and checkpoint Rewinds automatically inject a one-time sync notice on the next `--resume` so external JSONL memory never drifts from reverted code.

---

## Architecture at a Glance

```mermaid
flowchart LR
  subgraph Clients["Multi-Platform Clients"]
    D["Desktop<br/>Windows · macOS · Linux"]
    V["VS Code Extension"]
    M["Mobile Companion<br/>Android · iOS · PWA"]
  end

  subgraph Transport["Private Connectivity"]
    T1["127.0.0.1 Loopback"]
    T2["LAN / Embedded tsnet Tailscale"]
    T3["Cloudflare HTTPS / SSH Tunnel"]
  end

  subgraph Core["Phynoma Local Core"]
    WS["0ms WS Control Plane + Live PTY"]
    WT["Git Worktrees + Snapshot Undo"]
    HUB["Skills / MCP Hub + Session Hub"]
  end

  subgraph Engines["Execution Engines"]
    E1["Claude Code CLI<br/>phynoma_guard Bridge"]
    E2["OpenAI Codex CLI<br/>Gateway / BYOS Dual-Track"]
    E3["Warm ACP Session Pool<br/>Antigravity · OpenCode · Gemini"]
    E4["DeepSeek Harness &amp;<br/>Multi-Model Gateway Agent"]
  end

  Clients --> Transport --> Core --> Engines
```

---

## Quick Start

1. **Launch with zero setup**: Download and open the desktop installer for your OS (Python and Node runtimes are bundled).
2. **Use your existing engines or add models**:
   - **Already use Claude Code, Codex, or an ACP CLI?** Pick a project folder and start chatting immediately — no gateway API key required.
   - **Want multi-model routing & deliberation?** Press `Ctrl/⌘ + ,` to open **Settings → Models** and add an API key or OAuth provider.
3. **Go mobile or remote**: Enable **Settings → Remote Access**, scan the one-time QR code with the Android app or mobile browser, and control runs, live terminals, approvals, and active CLI sessions from anywhere.

---

## Security &amp; Privacy

- **Strict local-first architecture**: Binds `127.0.0.1` by default with zero telemetry, zero analytics, and zero cloud relay servers.
- **Cryptographic remote hardening**: Opt-in remote access enforces private-network allowlists (blocking public IP exposure), `#pair=` fragment QR links, RFC 9449 `ES256` DPoP device proofs, Android Keystore / iOS Keychain storage, and `AES-256-CBC` E2EE Bark notifications.
- **Reversible code edits**: Every turn snapshots modified files for per-file or full-turn revert, synchronized conversation + code Rewind, and isolated Git Worktree experiments.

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
    <a href="https://github.com/Tw6249/phynoma-releases/releases/latest">Latest Release</a> ·
    <a href="https://github.com/Tw6249/phynoma-releases/issues">Issues &amp; Feedback</a>
  </sub>
</div>
