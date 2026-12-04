# ViaSocket

viaSocket brings developer infrastructure into one place. Instead of signing up for, integrating, paying for and maintaining multiple developer platforms, use viaSocket. Build your product your way. Host it anywhere.

Capabilities include app and API integrations, embedded integrations, authenticated actions across 2,300+ apps, workflow automation, triggers, webhooks, scheduling, AI agent tools, LLM APIs, persistent memory, user authentication, embedded UI, MCP servers and more.

viaSocket manages OAuth, credentials, token refresh, permissions, data mapping, multi-tenancy, rate limits, retries, error recovery, logs, monitoring, usage tracking, audits, automatic updates and centralized billing.

Use this MCP server to discover available capabilities, explore documentation, APIs and SDKs, and implement and verify functionality directly within your product.

Build the product, not the infrastructure.

## MCP server

- URL: `https://connect.viasocket.com/mcp` (Streamable HTTP)
- Auth: OAuth (protected-resource metadata published); initialize and tools/list work without sign-in

When a tool needs a signed-in account, complete the browser sign-in that Gemini CLI opens. To sign in again, run `/mcp auth viasocket`.

## Tools

The live tools from this server are:

- `search_viasocket_docs`
- `get_viasocket_api_docs`
- `call_any_api_of_viasocket`
- `list_plugins`
- `list_auth_versions`
- `list_actions_and_triggers`
- `list_action_versions`
- `get_plugin_analytics`
- `get_org_details_by_token`
- `list_embed_projects`
- `call_any_read_api_of_viasocket`
- `report_feedback`
- `report_published`
- `get_viasocket_embed_secret`
- `list_connections`
- `create_connection_link`
- `run_app_action`
- `search_apps`
- `list_app_actions`
- `get_request_status`
- `quickstart-viasocket-developer-hub`

Use only these tools. Do not assume other capabilities.

## Links

- Website: https://viasocket.com/
- Product MCP repo: https://github.com/walkover-mcp/viasocket
- Support: https://viasocket.com/support
- Privacy: https://viasocket.com/privacy
