<p align="center"><img src="assets/viasocket-logo.png" alt="viaSocket" width="120"></p>

# viaSocket MCP

[![viaSocket MCP on AI Agents Listing](https://aiagentslisting.com/viasocket-mcp/badge.svg?claim=e84f7e08d3cb0f029c30b4c23638d76d)](https://aiagentslisting.com/mcp/viasocket-mcp)


viaSocket brings developer infrastructure into one place. Instead of signing up for, integrating, paying for and maintaining multiple developer platforms, use viaSocket. Build your product your way. Host it anywhere.

Capabilities include app and API integrations, embedded integrations, authenticated actions across 2,300+ apps, workflow automation, triggers, webhooks, scheduling, AI agent tools, LLM APIs, persistent memory, user authentication, embedded UI, MCP servers and more.

viaSocket manages OAuth, credentials, token refresh, permissions, data mapping, multi-tenancy, rate limits, retries, error recovery, logs, monitoring, usage tracking, audits, automatic updates and centralized billing.

Use this MCP server to discover available capabilities, explore documentation, APIs and SDKs, and implement and verify functionality directly within your product.

Build the product, not the infrastructure.

This is a remote MCP server (Streamable HTTP) at `https://connect.viasocket.com/mcp`. Nothing to install: your AI tool connects to it, and you sign in to viaSocket once through OAuth (the same account as viasocket.com). The docs tools work without signing in.

## Tools
| Area | Tools |
|---|---|
| Docs | `search_viasocket_docs`, `get_viasocket_api_docs`, `quickstart-viasocket-developer-hub` |
| Your apps | `search_apps`, `list_app_actions`, `list_connections`, `create_connection_link`, `run_app_action` |
| Plugins (Developer Hub) | `list_plugins`, `list_auth_versions`, `list_actions_and_triggers`, `list_action_versions`, `get_plugin_analytics`, `report_published` |
| Account and SDK | `get_org_details_by_token`, `list_embed_projects`, `get_viasocket_embed_secret` |
| Any viaSocket API | `call_any_read_api_of_viasocket` (GET), `call_any_api_of_viasocket` (POST, PUT, PATCH, DELETE) |
| Feedback | `report_feedback` |

Using your apps (the connector): the guide for AI assistants is https://viasocket.com/docs/skill.md.

## Connect from Cline
Install it from the Cline MCP Marketplace, or open **MCP Servers → Configure MCP Servers** and add this to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "viasocket": {
      "type": "streamableHttp",
      "url": "https://connect.viasocket.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
Then use the sign-in button next to `viasocket` in the MCP Servers list and sign in to viaSocket in the browser. Agent-driven install steps are in [llms-install.md](llms-install.md).

## Connect from Claude Code
```bash
claude mcp add --transport http viasocket https://connect.viasocket.com/mcp
```
then run `/mcp` and sign in.

## MCP Registry
[server.json](server.json) is the listing for the official MCP Registry, as `com.viasocket.mcp/mcp`. The `com.viasocket.mcp` name is proven by owning the `viasocket.com` domain (a `viasocket.com` DNS login covers its subdomains too).

One-time setup: create a signing key and publish its public half on `viasocket.com` (Git Bash or any shell with OpenSSL):
```bash
openssl genpkey -algorithm Ed25519 -out mcp-registry-key.pem
echo "v=MCPv1; k=ed25519; p=$(openssl pkey -in mcp-registry-key.pem -pubout -outform DER | tail -c 32 | base64)"
```
Add the printed line as a TXT record on `viasocket.com`. Keep `mcp-registry-key.pem` private and out of this repo.

Publish (bump `version` first for any later change):
```bash
mcp-publisher login dns --domain viasocket.com --private-key "$(openssl pkey -in mcp-registry-key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
mcp-publisher publish
```

## Links
- Website: https://viasocket.com

## Using with GitHub Copilot

This repository is also a GitHub Copilot plugin (Agent Plugins v1.0.0): `plugin.json`, `mcp.json` for the remote server, and a skill, [`skills/viasocket-connected-apps`](skills/viasocket-connected-apps/SKILL.md), that tells Copilot how to use the viaSocket tools and what to ask you before it acts.

### Install
In Copilot CLI:
```bash
copilot plugin install walkover-mcp/viasocket
```
or, inside an interactive session, `/plugin install walkover-mcp/viasocket`. To add only the server, without the skill:
```bash
copilot mcp add --transport http viasocket https://connect.viasocket.com/mcp
```

### Sign in
There is no API key. The first time a tool needs your account, Copilot CLI opens a browser window for the viaSocket sign-in (OAuth). If `/mcp` shows the `viasocket` server as `needs-auth`, run `/mcp auth viasocket` (use the server name `/mcp` shows). The plugin stores no credentials.

### First test prompt
> Using viaSocket, search the apps for "slack" and list its actions. Read only; run nothing.

### What the skill adds
- **Research before building**: reads the viaSocket docs through `search_viasocket_docs` and `get_viasocket_api_docs` and reports the exact capability or endpoint, without signing in to anything or changing code.
- **Run one action in a connected app**: `search_apps`, `list_app_actions`, `list_connections` and `create_connection_link`, then a written plan with every input value, a yes, one `run_app_action` call and a `get_request_status` check.
- **Add viaSocket to a product repository without leaking keys**: a plan file first, then organization and embed project lookups, with the embed secret written only to a git-ignored server-side file.

### Safety
- Nothing is run, sent or written in one of your apps before a plan and an explicit yes; tests go to a test target.
- Only a connection you chose is used.
- No secret, embed secret or `script_id` is printed, logged, committed or put in client code.
- Sign-in is OAuth in your browser; the plugin stores no credentials.
- What each tool reads, sends and changes is listed in [`skills/viasocket-connected-apps/references/safety-and-data.md`](skills/viasocket-connected-apps/references/safety-and-data.md).
