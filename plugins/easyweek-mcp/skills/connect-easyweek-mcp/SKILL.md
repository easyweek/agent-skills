---
name: connect-easyweek-mcp
description: Connects the EasyWeek MCP server to Claude Code, Cursor, VS Code, claude.ai or ChatGPT. Use when the user wants to manage their EasyWeek bookings from an AI assistant.
license: MIT
---

# Connect the EasyWeek MCP server

The EasyWeek MCP server lets an AI assistant read and manage an EasyWeek business: bookings, free time, clients, services, staff and working hours, point-of-sale orders, reviews and reminders. Tool list: https://mcp.easyweek.io/en/docs

- URL: `https://mcp.easyweek.io/mcp` (Streamable HTTP)
- Sign-in: OAuth with the user's EasyWeek account. There is no API key. Never ask the user for a password or a token.

## Steps

1. Ask which client the user wants to connect, if it is not clear from where you run.
2. Connect it:

**Claude Code**

```bash
claude mcp add --transport http easyweek --scope user https://mcp.easyweek.io/mcp
```

Then the user runs `/mcp` in a session and signs in. Without `--scope user` the server is added only for the current project.

**Cursor**: add the entry to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project). Keep the servers that are already there.

```json
{ "mcpServers": { "easyweek": { "url": "https://mcp.easyweek.io/mcp" } } }
```

**VS Code**: add the entry to `.vscode/mcp.json` under `servers`. Keep the servers that are already there.

```json
{ "servers": { "easyweek": { "type": "http", "url": "https://mcp.easyweek.io/mcp" } } }
```

**claude.ai and Claude Desktop**: the user does it in the web settings. Tell them: menu at the bottom left › Customize › Connectors › + › name "EasyWeek", URL `https://mcp.easyweek.io/mcp` › sign in with the EasyWeek account.

**ChatGPT**: the user adds a custom MCP server with the URL `https://mcp.easyweek.io/mcp` and OAuth sign-in; the place of the setting depends on the plan: https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

3. Check with a read-only request, for example "show today's bookings in EasyWeek". If the client reports 401 or asks to authenticate, the user still has to sign in.

## Notes

- One connection can work in several businesses of the same person: the assistant lists them and passes the one to use.
- Times in requests are the local time of the location; do not convert them to UTC.
- Tools that change or delete data (cancel, refund, update) are marked as such: confirm with the user before you call them.
- People who want to book at a salon, not run one, use the separate EasyWeek Booking app from the Claude connectors directory or the ChatGPT apps directory.
