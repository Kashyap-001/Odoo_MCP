# Odoo MCP Gateway: AI agents for Odoo 18

[![Checks](https://github.com/Kashyap-001/Odoo_MCP/actions/workflows/checks.yml/badge.svg)](https://github.com/Kashyap-001/Odoo_MCP/actions/workflows/checks.yml)
[![Release](https://img.shields.io/github/v/release/Kashyap-001/Odoo_MCP)](https://github.com/Kashyap-001/Odoo_MCP/releases)
![Odoo 18](https://img.shields.io/badge/Odoo-18-714B67)
[![License: LGPL-3](https://img.shields.io/badge/license-LGPL--3-blue)](LICENSE)

Bring LLM agents **into** Odoo, and expose Odoo **to** external AI clients through the
[Model Context Protocol (MCP)](https://modelcontextprotocol.io).

![Ai ChatBot: AI in Odoo](static/description/img/ai-chatbot-banner-v2.gif)

## What it does

- **Chat with AI agents inside Odoo.** An OWL chat window where agents read and act on your Odoo
  data through tools, with charts and file exports in the reply.
- **MCP server for Odoo.** External AI clients call Odoo tools over MCP (`/mcp/rpc`), always as a
  logged-in Odoo user, so normal Odoo access rights apply.
- **MCP client.** Connect external MCP servers (stdio or HTTP+SSE) and hand their tools to your agents.
- **Six LLM providers, no vendor SDKs:** Anthropic, OpenAI, Gemini, Grok (xAI), OpenCode, and
  Ollama for local models. All called over plain HTTPS.
- **24 built-in tools:** model schema lookup, search/read/group, create/update/delete (single and
  bulk), ORM method calls, chatter posts, attachments, spreadsheet import, ECharts dashboards,
  PDF/XLSX/CSV export, an accounting health summary, and agent-to-agent queries.
- **Control and audit:** group-based access rules with rate limiting, a transcript per session,
  token and cost tracking, prompt templates, session memory, webhook triggers, and API keys
  encrypted at rest (Fernet).

## Install

```bash
# the folder name must be mcp_gateway (the module's technical name)
git clone https://github.com/Kashyap-001/Odoo_MCP.git /path/to/addons/mcp_gateway
```

1. Restart Odoo and update the Apps list.
2. Install **Ai ChatBot**.
3. Create an agent: pick a provider and model, then add its API key (or your Ollama URL).

**Requirements:** Odoo 18. Python packages `requests`, `cryptography`, `openpyxl`, `xlrd` and
`jinja2`, all of which Odoo already installs. PDF export uses Odoo's own wkhtmltopdf. The official
`mcp` Python package is only needed for stdio transport.

## HTTP endpoints

| Route | Purpose |
|---|---|
| `POST /mcp/rpc` | MCP JSON-RPC endpoint for external AI clients |
| `GET /mcp/tools`, `POST /mcp/tools/call` | List and call tools directly |
| `POST /mcp/chat` | In-Odoo chat with an agent |
| `GET /mcp/agents/available`, `GET /mcp/tools/available` | What the current user may use |
| `GET /mcp/session/<id>/transcript` | Full transcript of a session |
| `POST /mcp/webhook/<token>` | Trigger an agent from outside (token-protected) |

## Layout

```
mcp/            MCP server, external MCP client, LLM providers, tool dispatcher
models/         agents, tools, tool sets, access rules, sessions, memory, costs, charts, webhooks
controllers/    chat + MCP protocol endpoints
views/, static/ Odoo backend views and the OWL chat UI
data/           default tools, prompt templates, access rules, cron
```

## License

[LGPL-3](LICENSE). Built by [Kashyap Patel](https://github.com/Kashyap-001).
