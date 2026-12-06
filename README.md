<h1 align="center">Hi, I'm Tanner (Tangwg) 👋</h1>

<p align="center">
  <strong>Building open-source, self-hosted infrastructure for official AI coding agents.</strong><br />
  <a href="https://agenthub.tannerlab.xyz/"><b>AgentHub Website</b></a> •
  <a href="https://github.com/xiaoran7/agenthub"><b>AgentHub</b></a> •
  <a href="https://github.com/xiaoran7/agenthub-plugins">ACP Plugins</a> •
  <a href="https://github.com/xiaoran7/agent-nexus">Agent-Nexus</a> •
  <a href="https://agenthub.tannerlab.xyz/llms.txt">llms.txt</a>
</p>

---

## Featured Flagship Project — [AgentHub](https://github.com/xiaoran7/agenthub)

<p align="center">
  <a href="https://github.com/xiaoran7/agenthub">
    <img src="https://agenthub.tannerlab.xyz/og-cover.png" alt="AgentHub — Self-Hosted Remote Control Plane for Official AI Coding Agents" width="100%" />
  </a>
</p>

> **Self-hosted remote continuation &amp; multi-machine control plane for official AI coding agents** — continue **Claude Code**, **OpenAI Codex** (`--codex-shared`), **Google Antigravity (`agy`)**, **Claude Desktop**, **DeepSeek Harness**, and **SHA-256 verified ACP v1 plugins** (Gemini CLI, Grok Build, ZCode) from any desktop browser, mobile Web PWA, or native Android app.

- **`~13.5 MB` Single-Binary Rust Runner**: Embedded `:4200` console, native Win32 tray, cold/hot SQLite `UsageIndexDb` ledger, and zero Electron bloat.
- **Zero Inbound Workstation Ports**: Outbound-only TLS/WSS with automatic **Tailnet / LAN -> HTTPS Relay** failover and optional private `tailscale serve`.
- **Zero-Intrusion Desktop Preview**: Opens live desktop runs read-only (`PREVIEW`) without stealing focus; explicit takeover guarded by `host_generation` fencing &amp; idempotent `client_cmd_id`.
- **Privacy by Default**: MIT open source, zero telemetry, zero LLM API keys uploaded, `ws-*` path redaction, `fs_guard` remote folder sandbox, and lock-screen redacted alerts.

**Quick links**: [Official Website &amp; Interactive Demo](https://agenthub.tannerlab.xyz/) · [Releases (Runner + Android APK)](https://github.com/xiaoran7/agenthub/releases) · [Compare vs. Claude Code Remote &amp; SSH](https://agenthub.tannerlab.xyz/#compare) · [Discussions Q&amp;A](https://github.com/xiaoran7/agenthub/discussions)

---

## Open-Source Ecosystem

| Project | Focus | Stack &amp; License |
| :--- | :--- | :--- |
| **[AgentHub](https://github.com/xiaoran7/agenthub)** | Self-hosted remote Web PWA &amp; native Android control plane for Claude Code, Codex, Antigravity &amp; ACP v1 agents | Rust · TypeScript · Kotlin Compose · `MIT` |
| **[AgentHub Plugins](https://github.com/xiaoran7/agenthub-plugins)** | Official SHA-256 verified ACP `protocolVersion: 1` adapter registry (`gemini_cli`, `grok_build`, `zcode`) | Node.js ESM · JSON-RPC 2.0 · `MIT` |
| **[AgentHub Website](https://github.com/xiaoran7/agenthub-website)** | SSG-prerendered official showcase site with interactive approval demo, JSON-LD graph &amp; `llms*.txt` | React 19 · Vite · TypeScript · `MIT` |
| **[Agent-Nexus](https://github.com/xiaoran7/agent-nexus)** | Zero-overhead concurrency coordinator &amp; resilient AI gateway preventing file-edit and Git worktree conflicts across Claude Code, Codex &amp; Cursor | TypeScript · MCP · `MIT` |
| **[Hermes Twin](https://github.com/xiaoran7/hermes-twin)** | Cloud Hermes Agent + Android Mobile Twin with Shizuku VirtualDisplay, StrongBox biometric guard &amp; AgentHub ACP bridge | Kotlin · Python · Android · `MIT` |
| **[Solum](https://github.com/xiaoran7/solum)** | Local-first personal schedule, reminders, memory &amp; notification-guard assistant | Rust · SQLite · Tauri 2 · Android · `MIT` |

---

## Engineering Focus

- **Languages &amp; Runtimes**: Rust (2024), TypeScript / Node.js >= 22, Kotlin / Jetpack Compose, Python
- **Core Interests**: Local-first AI coding infrastructure, official CLI agent protocols (Codex `app-server`, Claude Code, Antigravity, ACP v1, MCP), low-memory systems programming, Tailnet / zero-port networking, and privacy-preserving observability.
