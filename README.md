<img src="./assets/header.svg" alt="fuih — systems, security &amp; tooling" width="100%" />

### $ ls ~/featured

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[`stu-packet-tracer-mcp`](https://github.com/fuih/stu-packet-tracer-mcp)** | 72-tool MCP server for Cisco Packet Tracer 9: batched IPC (~26–117 ms), resilient IOS CLI engine, vector SVG/PNG terminal captures, and one-command DOCX/HTML/MD lab reports. | `TypeScript` `Bun` `MCP` |
| **[`sv`](https://github.com/fuih/sv)** *(SecureVault)* | Local-first cross-platform password manager (**Argon2id** 64 MiB KDF, **AES-256-GCM**, `zeroize`, encrypted SQLite) + Manifest V3 browser autofill extension & native messaging host ([Releases](https://github.com/fuih/sv/releases)). | `Rust` `Tauri v2` `React` |
| **[`webetu-apk`](https://github.com/fuih/webetu-apk)** | Offline-resilient Flutter Android app automating daily Algerian university meal reservations (PROGRES / ONOU) with WorkManager scheduling & automatic mirror failover ([Releases](https://github.com/fuih/webetu-apk/releases)). | `Dart` `Flutter` `Android` |
| **[`webetu-bot`](https://github.com/fuih/webetu-bot)** | Reverse-engineered WebEtu (**Hermes bytecode v96**) API specification, HMAC-SHA256 anti-replay signing client, and Dockerized reservation automation. | `Python` `Docker` `RE` |
| **[`mawidi`](https://github.com/fuih/mawidi)** *(Tabibak)* | Full-stack medical appointment booking SaaS with async FastAPI, PostgreSQL/SQLAlchemy 2.0, React/TypeScript, and Docker Compose ([Live](https://mawidi-1.vercel.app)). | `TypeScript` `FastAPI` `PostgreSQL` |

### $ cat ~/.toolchain

| Domain | Technologies |
| :--- | :--- |
| **Systems & Security** | Rust, Tauri v2, Argon2id / AES-256-GCM, Hermes bytecode RE, Linux |
| **Backend & Tooling** | TypeScript, Bun, Node.js, Python, FastAPI, PostgreSQL, SQLAlchemy, Docker, MCP |
| **Frontend & Mobile** | Dart, Flutter, React, Vite, Tailwind CSS, Browser Extensions (MV3) |

### $ cat ~/.principles

- **Local-first crypto & minimal trust surfaces** — derive keys in-memory, wipe secrets on drop, and keep user credentials off third-party servers.
- **Reverse-engineer brittle portals, ship reliable clients** — turn undocumented APIs and flaky endpoints into resilient, offline-aware workflows.
- **Compress multi-step friction into deterministic commands** — batch slow IPC round-trips, automate verification, and emit ready-to-use artifacts.

---

<sub>PRs, issues, and technical discussions welcome.</sub>
