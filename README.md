# PlayThru

**Best MCP review pending as of December 24, 2026.** The directory requires this badge during review. [Check listing status](https://bestmcp.it/?search=playthru)

[![Listed on Best MCP](https://bestmcp.it/badge/listed.svg)](https://bestmcp.it/?utm_source=badge&utm_medium=site&utm_campaign=badge)

[PlayThru](https://playthru.io/) compares pregame sportsbook prices and sends email alerts. Connect your assistant to ask about your plan, compare prices across your books or look up your own recent alerts.

**US adults 21+ only. A paid PlayThru subscription is required.** Prices from [TheRundown](https://therundown.io/) are delayed by about a minute. PlayThru never places bets, holds funds or accesses sportsbook accounts.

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
| Which sports and books are in my plan? How many refreshes do I have left? | `get_account_status` |
| How do pregame NBA prices compare across my books? | `compare_prices` |
| What was the provider status of my last three alerts? | `get_alert_history` |

Comparisons can use a refresh from your rolling 24-hour allowance. A matching capture less than 60 seconds old can be reused. Prices use American odds or exchange contract prices. Gaps and promotion values are percentages. The assistant provides no stake amounts. Alert history shows queue time and provider status, which cannot confirm inbox delivery.

Disconnect or revoke a key in **AI Connections**. Removing a plugin leaves your PlayThru subscription and alert settings unchanged.

[Setup and tool reference](https://playthru.io/learn/assistants/mcp-server-overview) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.playthru%2Fplaythru/versions/latest) · [Glama](https://glama.ai/mcp/connectors/io.playthru/playthru) · [Privacy](https://playthru.io/privacy) · [Terms](https://playthru.io/terms)

Information only. Prices move, and each sportsbook sets its own rules and limits. 21+. Gambling problem? Call 1-800-GAMBLER.
