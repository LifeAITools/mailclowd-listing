<div align="center">

# MailClowd

**AI-Powered Email Management MCP Server**

Connect your AI agent to email in one command. Read, compose, search, and organize email with 24 MCP tools.

[![Website](https://img.shields.io/badge/Website-mailclowd.com-green)](https://mailclowd.com)
[![Docs](https://img.shields.io/badge/Docs-mailclowd.com%2Fdocs-blue)](https://mailclowd.com/docs)
[![MCP](https://img.shields.io/badge/MCP-Remote%20Server-purple)](https://mail.kiberos.ai/api/mail/mcp)

</div>

## Quick Start

### Claude Code / Claude Desktop
```bash
claude mcp add --transport http mailclowd https://mail.kiberos.ai/api/mail/mcp
```

### Cursor
Settings → MCP → Add Server → Type: HTTP → URL: `https://mail.kiberos.ai/api/mail/mcp`

### VS Code (Copilot)
Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "mailclowd": {
      "type": "http",
      "url": "https://mail.kiberos.ai/api/mail/mcp"
    }
  }
}
```

## Features

- **24 MCP Tools** — Full email lifecycle: list, read, search, send, draft, flag, move, archive, delete
- **Multi-Account Support** — Connect multiple email accounts (IMAP) through a single MCP server
- **OAuth 2.1 Authentication** — Secure access with PKCE, Google OAuth, and email/password login
- **RBAC & Audit Logging** — Fine-grained permissions with complete audit trail
- **AI-Assisted Drafts** — Smart draft suggestions powered by AI
- **Folder Management** — Create, rename, delete, and organize email folders
- **Grant System** — Request and manage access to shared email accounts

## Tool Reference

| Category | Tools |
|----------|-------|
| **Email** | `email_list`, `email_read`, `email_search`, `email_send`, `email_flag`, `email_move`, `email_archive`, `email_delete` |
| **Drafts** | `draft_create`, `draft_read`, `draft_update`, `draft_delete`, `draft_suggest` |
| **Folders** | `folder_list`, `folder_create`, `folder_rename`, `folder_delete` |
| **Accounts** | `accounts_list`, `account_add_imap` |
| **Security** | `permissions_get`, `audit_log`, `grant_request`, `grant_revoke` |
| **System** | `system_feedback` |

## Authentication

MailClowd uses **OAuth 2.1 with PKCE**. When you connect from Claude Code, Cursor, or VS Code:

1. Your MCP client sends a connection request
2. A browser window opens for authentication (Google OAuth or email/password)
3. After login, your client receives an access token
4. All subsequent tool calls are authenticated automatically

**OAuth Discovery:** `https://mail.kiberos.ai/.well-known/oauth-authorization-server`

## Pricing

| Plan | Price | Accounts | Tools |
|------|-------|----------|-------|
| **Community** | Free | 1 account | All 24 tools |
| **Cloud** | $12/mo | 5 accounts | All tools + priority support |
| **Enterprise** | Custom | Unlimited | All tools + SLA + dedicated instance |

## Links

- **Website:** [mailclowd.com](https://mailclowd.com)
- **Documentation:** [mailclowd.com/docs](https://mailclowd.com/docs)
- **Feedback:** [feedback@mailclowd.com](mailto:feedback@mailclowd.com)
- **MCP Endpoint:** `https://mail.kiberos.ai/api/mail/mcp`

## License

This listing repository is provided for MCP catalog discovery. MailClowd is a hosted service operated by [LifeAITools](https://github.com/LifeAITools).
