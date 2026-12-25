# PlayThru

**Best MCP review pending as of December 24, 2026.** The directory requires this badge during review. [Check listing status](https://bestmcp.it/?search=playthru)

[![Listed on Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/?utm_source=badge&utm_medium=site&utm_campaign=badge)

[PlayThru](https://playthru.io/) sends pregame sportsbook alerts by email. Connect an assistant to check your own subscription, selected sports and books, alert settings and recent email activity.

**US adults 21+ only. A paid PlayThru subscription is required.** The connection is read-only. It cannot access sportsbooks, place wagers, change settings or retrieve market data.

## Connect

Use **https://playthru.io/mcp** with Streamable HTTP. Sign in to PlayThru and approve the read-only connection. This package contains the client configuration for the hosted service. It runs no local server or installation scripts.

### Claude Code

Run these commands inside Claude Code and then open `/mcp` to authenticate.

```text
/plugin marketplace add maddox-southard/playthru-plugin
/plugin install playthru@playthru
```

### Gemini CLI

```sh
gemini extensions install https://github.com/maddox-southard/playthru-plugin
```

Use `/mcp auth playthru` if prompted. The extension connects over HTTP with OAuth.

### Cursor and other clients

Add the following entry to your MCP server settings, keeping any other servers you already use.

```json
{
  "mcpServers": {
    "playthru": {
      "type": "http",
      "url": "https://playthru.io/mcp"
    }
  }
}
```

Clients without OAuth can use a revocable personal key from **AI Connections** under [Account](https://playthru.io/account). Use your client's secret storage for credentials. Never paste a key into a prompt, shared file or issue.

## Try it

| Question | Read-only tool |
| --- | --- |
| Which sports and books have I selected? | `get_account_status` |
| Is my subscription active? Are my emails paused? | `get_account_status` |
| How many of my last five alerts did the mail provider accept? | `get_alert_history` |

History includes only alert type, queue time and mail status. The default is 10 records, with a maximum of 25 from the past 30 days. Counts cover only the records returned. Mail acceptance does not confirm inbox delivery.

Version 2 removes price comparisons and email headlines. Refresh the tool list if your client still shows the old tools.

Disconnect or revoke a key in **AI Connections**. Removing a plugin leaves your PlayThru subscription and alert settings unchanged.

[Setup and tool reference](https://playthru.io/learn/assistants/mcp-server-overview) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.playthru%2Fplaythru/versions/latest) · [Glama](https://glama.ai/mcp/connectors/io.playthru/playthru) · [Privacy](https://playthru.io/privacy) · [Terms](https://playthru.io/terms)
