# FixList MCP server

[![mcptry](https://mcptry.com/badge/com.usefixlist/fixlist)](https://mcptry.com/servers/com.usefixlist/fixlist)
[![FixList MCP connector](https://glama.ai/mcp/connectors/com.usefixlist/fixlist/badges/score.svg)](https://glama.ai/mcp/connectors/com.usefixlist/fixlist)

The remote MCP server for [FixList](https://usefixlist.com), the website accessibility checker. It lets Claude, ChatGPT, Claude Code, Cursor and other MCP clients read your FixList reports: accessibility (WCAG 2.1 and 2.2 AA), SEO, security, speed and broken links, with an action plan and AI-ready fix briefs.

- **Server URL:** `https://app.usefixlist.com/mcp` (streamable HTTP)
- **Auth:** OAuth 2.1 sign-in (Claude, ChatGPT), or `Authorization: Bearer fxl_…`, a FixList API token
- **Registry name:** `com.usefixlist/fixlist` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Docs:** [usefixlist.com/accessibility-mcp-server](https://usefixlist.com/accessibility-mcp-server)

The server is hosted by FixList. There is nothing to install or run locally. This repository holds its documentation.

## Connect

### Claude and ChatGPT: sign in, no token

1. **Add a connector.** In Claude (claude.ai or the desktop app), open Settings → Connectors → Add custom connector. In ChatGPT, add a connector in developer mode.
2. **Paste the URL** `https://app.usefixlist.com/mcp`, with no token or header.
3. **Sign in to FixList** when it asks and approve the app. It shows in [Settings → Connected apps](https://app.usefixlist.com/settings/connected-apps), where you can disconnect it.

### Claude Code, Cursor and scripts: an API token

1. **Create a token.** In FixList, open [Settings → API tokens](https://app.usefixlist.com/settings/api-tokens) → Create. Give it the `read` ability and copy the `fxl_…` secret. It is shown once.
2. **Add the server** to your client (below).
3. **Ask about your site**, for example "Which pages on my site have critical issues?" The assistant starts with `list_sites` and works down from there.

#### Claude Code

```sh
claude mcp add --transport http fixlist \
    https://app.usefixlist.com/mcp \
    --header "Authorization: Bearer fxl_…"
```

#### Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project:

```json
{
  "mcpServers": {
    "fixlist": {
      "url": "https://app.usefixlist.com/mcp",
      "headers": {
        "Authorization": "Bearer fxl_…"
      }
    }
  }
}
```

#### Other clients

Any client that connects to a remote HTTP MCP server works: either sign in when it asks (OAuth 2.1 with dynamic client registration and PKCE) or send a fixed `Authorization` header.

Treat the token like a password: keep it out of your repository. Revoke it in Settings → API tokens.

## Tools

| Tool | What it returns |
| --- | --- |
| `list_sites` | Your sites and the latest report for each. Every other tool starts from a site id here. |
| `get_site_overview` | Health (0–100) and its five areas, findings by severity, blockers, top findings and worst pages, the WordPress panel. |
| `list_findings` | Findings, most important first. Filter by severity, category or blockers. |
| `get_finding` | One finding: what is wrong, why it matters, how to fix it, WCAG criteria, code before and after. |
| `get_finding_elements` | Every element of a finding: page, CSS selector, HTML. Paged. |
| `list_pages` | Pages with most findings or lowest Health first. |
| `get_action_plan` | The fix order: Fix now, Next and Later, with Health after each phase. |
| `get_fix_prompt` | The report, or one finding, as a Markdown brief for an AI to fix. |
| `list_scans` | Scan history with Health changes, new and fixed findings. |
| `get_scan` | One scan's status and results. |
| `start_scan` | Starts a scan now (Agency plan; a token with the `scan` ability, or an app connected by signing in). |

## Plans

The MCP server is included in the Solo and Agency plans (1,000 and 10,000 requests a day, 60 a minute). Agency adds the REST API and starting scans. See [pricing](https://usefixlist.com/pricing).

## Support

Questions and bugs: hello@usefixlist.com, or use Support in your FixList dashboard.
