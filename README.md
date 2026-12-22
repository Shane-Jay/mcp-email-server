# mcp-email-server

<!-- mcp-name: io.github.Wh1isper/mcp-email-server -->

English | [简体中文](https://github.com/Wh1isper/mcp-email-server/blob/main/README.zh-CN.md) · [Documentation](https://mcp-email-server.wh1isper.top/) · [中文文档](https://mcp-email-server.wh1isper.top/zh/)

[![Release](https://img.shields.io/github/v/release/Wh1isper/mcp-email-server)](https://github.com/Wh1isper/mcp-email-server/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/Wh1isper/mcp-email-server/main.yml?branch=main)](https://github.com/Wh1isper/mcp-email-server/actions/workflows/main.yml)
[![Docs](https://img.shields.io/badge/docs-online-blue)](https://mcp-email-server.wh1isper.top/)
[![Python](https://img.shields.io/pypi/pyversions/mcp-email-server)](https://pypi.org/project/mcp-email-server/)
[![License](https://img.shields.io/github/license/Wh1isper/mcp-email-server)](https://github.com/Wh1isper/mcp-email-server/blob/main/LICENSE)
[![Glama](https://glama.ai/mcp/servers/Wh1isper/mcp-email-server/badges/score.svg)](https://glama.ai/mcp/servers/Wh1isper/mcp-email-server)

**Read, search, organize, and send email from your MCP client.**

- Connect multiple IMAP inboxes, search mail, handle attachments, save drafts, and send threaded SMTP replies.
- Control mailbox writes per account and restrict outgoing mail with a recipient allowlist.
- Set up accounts in the local UI on Windows, macOS, or Linux. Managed credentials use macOS Keychain or hardened local SQLite storage on Windows and Linux. MCP exposes no account-management tools or email credentials.

![Accounts view with two fictional email accounts and their receive and send capabilities](https://raw.githubusercontent.com/Wh1isper/mcp-email-server/main/.github/assets/ui-accounts.png)

_Fictional demo data. See also [Add account](https://raw.githubusercontent.com/Wh1isper/mcp-email-server/main/.github/assets/ui-add-account.png) and [Settings](https://raw.githubusercontent.com/Wh1isper/mcp-email-server/main/.github/assets/ui-settings.png)._

<details open>
<summary><strong>Sponsor</strong></summary>
<br/>
<a href="https://www.unipile.com/communication-api/email-api/?utm_source=partner&amp;utm_medium=referral&amp;utm_campaign=mcp-email-server">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Wh1isper/mcp-email-server/main/.github/assets/unipile-banner-email-dark.png">
    <img src="https://raw.githubusercontent.com/Wh1isper/mcp-email-server/main/.github/assets/unipile-banner-email-light.png" alt="Unipile: One API for every inbox — Fully hosted email API and MCP for developers" width="100%">
  </picture>
</a>

> [**Unipile**](https://www.unipile.com/communication-api/email-api/?utm_source=partner&utm_medium=referral&utm_campaign=mcp-email-server): fully hosted email API and MCP for Gmail, Microsoft and IMAP. GDPR, SOC 2 Type II, no CASA Tier 2 audit needed to get started. WhatsApp and LinkedIn also available.

</details>

## Quickstart

### 1. Add an email account

With [uv](https://docs.astral.sh/uv/) installed, run:

```bash
uvx mcp-email-server@latest ui
```

In **Accounts**, choose **Add account**. Enter your email address and the password,
app password, or authorization code from the [provider guide](https://mcp-email-server.wh1isper.top/providers/).

### 2. Connect your MCP client

In **Claude Desktop**, **Cursor**, or another client that uses `mcpServers`, add this local stdio server:

```json
{
  "mcpServers": {
    "mcp-email-server": {
      "command": "uvx",
      "args": ["mcp-email-server@latest", "stdio"]
    }
  }
}
```

In **Claude Code**, install the project plugin from inside the client:

```text
/plugin marketplace add https://github.com/Wh1isper/mcp-email-server.git
/plugin install mcp-email-server@mcp-email-server
```

For **Codex**, add the project marketplace from a terminal:

```bash
codex plugin marketplace add https://github.com/Wh1isper/mcp-email-server.git
```

Then install `mcp-email-server` from that marketplace in the ChatGPT desktop
Plugins Directory. The [plugin](https://mcp-email-server.wh1isper.top/guides/#optional-codex-and-claude-code-plugin)
hands account and credential setup back to your local UI or terminal. Keep
credentials and the one-time UI link out of chat.

For **OpenClaw**, register the local stdio server from a terminal:

```bash
openclaw mcp add mcp-email-server --command uvx --arg mcp-email-server@latest --arg stdio
```

If the Gateway is running, add `--no-probe`. See the [OpenClaw guide](https://mcp-email-server.wh1isper.top/clients/openclaw/) for setup and verification.

### 3. Check your inbox

Restart the client and ask: **“List my email accounts and show recent messages.”**
To send mail, use an SMTP-enabled account with the `send` grant and add an
allowed recipient in **Settings → Access & safety**.

## Email providers

[Gmail](https://mcp-email-server.wh1isper.top/providers/#gmail) · [iCloud](https://mcp-email-server.wh1isper.top/providers/#icloud) · [Yahoo](https://mcp-email-server.wh1isper.top/providers/#yahoo) · [Fastmail](https://mcp-email-server.wh1isper.top/providers/#fastmail) · [Zoho](https://mcp-email-server.wh1isper.top/providers/#zoho) · [Proton Mail Bridge](https://mcp-email-server.wh1isper.top/providers/#proton-mail-bridge) · [QQ Mail](https://mcp-email-server.wh1isper.top/providers/#qq-mail) · [NetEase](https://mcp-email-server.wh1isper.top/providers/#netease) · [Alibaba Mail](https://mcp-email-server.wh1isper.top/providers/#aliyun-mail) · [Tencent Exmail](https://mcp-email-server.wh1isper.top/providers/#tencent-exmail) · [Custom IMAP/SMTP](https://mcp-email-server.wh1isper.top/providers/#custom-imap-smtp)

[Outlook / Microsoft 365](https://mcp-email-server.wh1isper.top/providers/#outlook-microsoft-365) requires OAuth2 for IMAP.

## Other ways to run

- [Docker images](https://mcp-email-server.wh1isper.top/getting-started/#run-the-official-container-image)
- [Headless CLI](https://mcp-email-server.wh1isper.top/configuration/#managed-cli-setup) or [HTTP transports](https://mcp-email-server.wh1isper.top/transports/)

## Documentation

[Getting started](https://mcp-email-server.wh1isper.top/getting-started/) · [Configuration](https://mcp-email-server.wh1isper.top/configuration/) · [MCP tools](https://mcp-email-server.wh1isper.top/tools/) · [Security](https://mcp-email-server.wh1isper.top/security/) · [Troubleshooting](https://mcp-email-server.wh1isper.top/troubleshooting/)

<details>
<summary>Upgrading from 0.x?</summary>

Existing settings stay in use until you choose to import them. In the UI,
choose **Import legacy settings**. For a headless migration, initialize the
managed destination and review the import before applying:

```bash
uvx mcp-email-server@latest config init --database ~/.config/mcp-email-server/managed.sqlite3
uvx mcp-email-server@latest config import-legacy
uvx mcp-email-server@latest config import-legacy --apply
```

See the [upgrade guide](https://mcp-email-server.wh1isper.top/getting-started/#upgrading-to-local-email-app-v2).

</details>

## Self-hosted NAS quick start (this fork)

This tree also includes a self-hosted fork overlay documented in
[CHANGES-vs-upstream.md](CHANGES-vs-upstream.md), based on
Wh1isper/mcp-email-server 1.14.0 (BSD-3-Clause, `cb1191e4`); see
[LICENSE](LICENSE) and [NOTICE](NOTICE). It adds bearer-token HTTP auth,
`MCP_ALLOWED_HOSTS`, tool allow/deny lists, env multi-account configuration,
provider presets (`163`, `126`, `aliyun`, `icloud`, `qq`, `tsinghua`),
`reply_email`, `send_draft`, `read_attachment`, `attachments_inline`, an IMAP
connection pool, and a non-root read-only-rootfs container.

Run **one container** on a NAS as Streamable HTTP with a bearer token. Default
access mode is LAN (`0.0.0.0`); switch to `local` for loopback-only. Accounts
can be env-only; the local V2 UI is optional. No telemetry. Do not commit real
credentials.

```bash
cp env.example .env && chmod 600 .env
# Fill: bearer token, MCP_ALLOWED_HOSTS, recipient allowlist, account auth codes.
cp docker-compose.example.yml docker-compose.yml
docker compose build && docker compose up -d
```

MCP endpoint: `http://<NAS-LAN-IP-or-hostname>:9557/mcp`
Header: `Authorization: Bearer <token>`
Liveness: `GET /healthz` (no auth)

Locally:

```bash
uv sync
MCP_EMAIL_HTTP_BEARER_TOKEN=dev-token \
  uv run mcp-email-server streamable-http --host 127.0.0.1 --port 9557
```

Env accounts (163 / Aliyun / iCloud): see [env.example](env.example) and
[docs/OPERATIONS.md](docs/OPERATIONS.md). A reviewed Synology compose kit
(Docker secrets, `MCP_ACCESS_MODE=local|lan`, conservative tool list) is in
`deploy/synology/`. Presets never include passwords — use each provider's
IMAP authorization code, not the web login.

Security notes for this overlay:

- Do not publish port 9557 or the management UI on the public internet.
- Empty `MCP_EMAIL_SERVER_ALLOWED_RECIPIENTS` denies sending, including reply,
  forward, `save_draft`, and `send_draft`.
- `get_attachment_content` needs **both** `MCP_EMAIL_SERVER_ENABLE_ATTACHMENT_CONTENT=true`
  (or `enable_attachment_content = true` in TOML) **and** the tool allowed in
  the catalog. If you set `MCP_EMAIL_SERVER_TOOL_ALLOW`, include
  `get_attachment_content` there.
- Clients that drop embedded resources should use `read_attachment`
  (`MCP_EMAIL_SERVER_ENABLE_ATTACHMENT_READ=true`) and `attachments_inline`
  (`MCP_EMAIL_SERVER_ENABLE_INLINE_ATTACHMENTS=true`). After those are verified,
  `download_attachment` and `get_attachment_content` can leave `TOOL_ALLOW`.
- After `send_draft`, the default `MCP_EMAIL_SERVER_SEND_DRAFT=safe` deletes the
  draft only when this server saved a Sent copy; otherwise the draft is kept.
- Logs redact configured passwords, bearer tokens, and the cache key, and strip
  LOGIN/AUTH args. Full Python tracebacks stay off unless
  `MCP_EMAIL_SERVER_LOG_TRACEBACKS=true` (frame locals can contain secrets).
- The encrypted cache module is not on the live read path. Leave its key and
  volume unset. The module is still in the tree and is not a place to store
  credentials.

### 中文快速开始（自托管）

复制 `env.example` 为 `.env`（`chmod 600`），填写 Bearer 令牌、`MCP_ALLOWED_HOSTS`、
收件人白名单和 163/阿里云/iCloud 授权码。详见
[docs/OPERATIONS.md](docs/OPERATIONS.md) 和 `deploy/synology/`。默认 `lan` 绑定
`0.0.0.0`，局域网是明文 HTTP，优先走 WireGuard 或群晖反代 HTTPS。不要把 9557
或管理 UI 暴露到公网。空收件人白名单默认禁止发信。`get_attachment_content`
同时需要 `MCP_EMAIL_SERVER_ENABLE_ATTACHMENT_CONTENT=true`（或 TOML 里
`enable_attachment_content = true`）以及工具目录放行：若设置了
`MCP_EMAIL_SERVER_TOOL_ALLOW`，必须把 `get_attachment_content` 写进该列表。

Tests: `make test # unit + fake IMAP/SMTP (excludes GreenMail)` and
`make test-e2e # GreenMail (Docker compose, or Java standalone)`.

Fork documentation: [Operations (EN/中文)](docs/OPERATIONS.md) ·
[Synology kit](deploy/synology/README.md) ·
[Configuration (fork env and presets)](docs/configuration.md) ·
[Providers](docs/providers.md).

## Development and license

[Contributing](https://github.com/Wh1isper/mcp-email-server/blob/main/CONTRIBUTING.md) · [License](https://github.com/Wh1isper/mcp-email-server/blob/main/LICENSE)

BSD 3-Clause. Copyright (c) 2025-2026 wh1isper and contributors.
