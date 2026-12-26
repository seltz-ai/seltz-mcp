# Seltz MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-seltz-ai-seltz-mcp-d806a8e2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-seltz-ai-seltz-mcp-d806a8e2)

Fast, accurate web search and page fetching for AI agents, through the hosted Seltz MCP server.

Seltz hosts the server, so there is nothing to install or update. You need a Seltz account, which you can create in the [Seltz Console](https://console.seltz.ai).

- **Server URL:** `https://mcp.seltz.ai/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** sign in with the Seltz Console (OAuth), or send an API key
- **Documentation:** [docs.seltz.ai/mcp-server](https://docs.seltz.ai/mcp-server)

## Install

### Claude Code

```bash
claude mcp add --transport http seltz https://mcp.seltz.ai/mcp
```

Then run `/mcp`, select `seltz`, and sign in to the Seltz Console in the browser that opens.

### Claude Desktop and claude.ai

Open **Customize → Connectors**, search for Seltz on the Discover tab, and click **Connect**.

### Other clients

Add a remote MCP server with the URL `https://mcp.seltz.ai/mcp` and choose HTTP or Streamable HTTP if your client asks for a transport. The [documentation](https://docs.seltz.ai/mcp-server) has setup steps for VS Code, Codex, Cursor, Antigravity and clients that only run local servers.

## Authentication

| Method | How it works |
| --- | --- |
| Sign in with the Console | Your client opens the Seltz Console. Sign in, pick an organization, and click Allow. |
| API key | Send your key as `Authorization: Bearer YOUR_API_KEY` or in the `x-api-key` header. |

Every request is billed to one Seltz organization, at the same price as the matching Search and Fetch API calls.

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Searches the web in real time and returns each result's URL, publication date when known, and snippets. |
| `fetch` | Returns the full content of 1 to 5 web pages as Markdown, with navigation, footers and ads removed. |

## Privacy and terms

Seltz hosts the service. Usage is covered by the [Terms of Service](https://seltz.ai/terms) and the [Privacy Policy](https://seltz.ai/privacy-policy). See the [Trust Center](https://trust.seltz.ai) for security and compliance.

## About this repo

This is the public home of the Seltz MCP listing. It holds this guide. The search service runs on Seltz infrastructure; this repo contains no server code.

The files in this repo are licensed under [Apache 2.0](LICENSE).
