<h1 align="center">Postgale</h1>

<h3 align="center">Connect your AI agent to your social media</h3>

<p align="center">
  Let ChatGPT, Claude or your own agent post and schedule on Instagram, TikTok, LinkedIn and more via MCP or REST API. You choose what needs a review.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2E5A10" alt="License: MIT"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.postgale/mcp"><img src="https://img.shields.io/badge/MCP%20Registry-com.postgale%2Fmcp-C4F77E?labelColor=2E5A10" alt="MCP Registry: com.postgale/mcp"></a>
</p>

<p align="center">
  <a href="https://postgale.com/docs/mcp">Docs</a> · <a href="https://postgale.com">Website</a> · <a href="https://postgale.com/signup">Sign up</a>
</p>

Postgale is the social media MCP server and API for AI agents. It is hosted by Logic Minds LLC, so there is nothing to install or run: connect your MCP client to the hosted endpoint. This repository contains documentation and the registry `server.json` only, no code.

## What the tools can do

Postgale's MCP tools act on the social accounts you connect, in your name. Many of them publish, send, delete or change access. This is every tool the server offers in full mode (123 tools). A tool that does several things is listed under each kind of action it can take.

**Publish, schedule or send.** These put posts, replies or messages live, now or at a scheduled time: `create_post`, `publish_post`, `retry_post`, `bulk_upload_posts`, `reply_to_comment`, `reply_to_mention`, `reply_to_review`, `send_message`, `start_conversation`, `whatsapp_send_message`, `whatsapp_send_flow`, `broadcasts`, `discord_send_dm`, `send_typing`.

**Edit or manage published content.** These change posts, comments and messages that already exist, or act on them (pin, like, repost, follow, hide, hand over a conversation): `update_post`, `manage_published_post`, `pin_post`, `moderate_comment`, `like_post`, `social_engagement`, `x_engagement`, `manage_message`, `mark_conversation_read`, `whatsapp_mark_read`, `discord_pins`, `discord_message`, `meta_conversation_action`, `tiktok_business_ad_authorization`. `x_engagement` is marked coming soon.

**Delete, remove or block.** These delete posts (on the network where it allows it, or Postgale's record), comments, messages, media, webhooks, stored conversations, WhatsApp templates, Discord messages, roles and events, WhatsApp groups and participants, contacts, profiles and account groups, cancel broadcasts, or block WhatsApp users: `delete_post`, `delete_media`, `delete_webhook`, `delete_conversation`, `whatsapp_delete_template`, `whatsapp_manage_templates`, `whatsapp_block_users`, `manage_published_post`, `moderate_comment`, `manage_message`, `discord_message`, `discord_roles`, `discord_events`, `whatsapp_groups`, `contacts`, `manage_profiles`, `manage_account_groups`, `broadcasts`, `telegram_bot_commands`, `tiktok_business_ad_authorization`.

**Change accounts, access and settings.**

- Accounts and connections: `connect_account`, `select_connection`, `whatsapp_connect_number`, `whatsapp_register_number`, `discord_connect_channel`, `update_account`, `linkedin_organizations`, `manage_profiles`, `manage_account_groups`. No tool disconnects an account; a person does that in the dashboard.
- Workspace, approval and webhooks: `update_workspace_settings`, `create_webhook`, `webhook_deliveries`. `update_workspace_settings` can only turn approval or the automated-message notice on; turning them off returns a link for an owner or admin. `create_webhook` returns the signing secret once. No tool creates, revokes or changes API keys or connected apps, and no tool approves.
- Network settings: `bluesky_settings`, `telegram_bot_commands`, `meta_account_settings`, `discord_settings`, `discord_roles`, `discord_events`, `whatsapp_business_profile`, `whatsapp_automation`, `whatsapp_groups`, `whatsapp_calling`, `whatsapp_commerce`, `whatsapp_conversions`, `whatsapp_sandbox`. These change Discord roles and events, WhatsApp groups, business profile, automation, calling and commerce settings, Instagram and Messenger DM menus, Telegram bot commands and Bluesky languages, and send click-to-WhatsApp conversion events to Meta.
- Media, templates, flows and contacts: `upload_media`, `whatsapp_upload_media`, `whatsapp_create_template`, `whatsapp_manage_templates`, `whatsapp_flows`, `contacts`.
- Sync stored data from the networks: `sync_external_posts`, `sync_conversations`, `tiktok_business_insights`, `tiktok_business_check_permissions`.

**Billing and payments.** `get_billing`, `get_billing_link`, `get_credits` only read: the plan and trial, a link for the person to open to pay, add an account or cancel, and the prepaid X credit. No tool takes a payment, charges a card or changes the plan. Meta may charge your WhatsApp Business Account for template messages and broadcasts.

**Read only.** These only read: `get_status`, `wait_for_connection`, `get_workspace_settings`, `get_api_key_info`, `list_content_rules`, `list_accounts`, `get_account_health`, `get_analytics_report`, `list_media`, `get_media`, `list_posts`, `list_actions`, `get_action`, `get_post`, `validate_post`, `list_post_comments`, `list_comments`, `list_platform_posts`, `get_analytics`, `list_mentions`, `social_connections`, `social_search`, `list_inbox_mentions`, `list_inbound_events`, `list_conversations`, `get_conversation_messages`, `x_search_posts`, `x_lookup`, `search_conversations`, `get_message_attachment`, `whatsapp_get_phone_number`, `whatsapp_list_templates`, `whatsapp_get_template`, `whatsapp_get_media`, `discord_members`, `whatsapp_insights`, `tiktok_get_creator_info`, `tiktok_business_get_settings`, `tiktok_business_get_profile`, `tiktok_business_list_videos`, `tiktok_business_search_hashtags`, `tiktok_business_list_music`, `tiktok_business_search_locations`, `tiktok_get_profile`, `tiktok_list_videos`, `instagram_lookup`, `facebook_page_data`, `list_reviews`, `linkedin_resolve_mention`, `linkedin_analytics`, `list_webhooks`. `x_search_posts` and `x_lookup` are marked coming soon.

Read-only API keys and connected apps never see the write tools, and calling one by name returns `403 read_only_key`. A key or app limited to some accounts can only act on those accounts.

Human approval can be required for the whole workspace, or only for specific accounts, API keys or AI apps. It is off by default for new workspaces, so until a person turns it on these tools act right away. While approval applies, posts and actions wait for an owner or admin in **Dashboard → Approvals** (see [Human review where you choose](#human-review-where-you-choose)). Direct TikTok posts from an agent always wait for a person.

## Endpoint and transport

```
https://postgale.com/mcp
```

- Alias: `https://postgale.com/api/mcp`
- Transport: Streamable HTTP, stateless
- An unauthenticated `initialize` or `tools/list` returns `401`. This is expected: the client has to sign in or send an API key.

## Authentication

**Sign in (OAuth 2.1).** Clients that support MCP authorization only need the URL. They open a Postgale sign-in and consent page in the browser and refresh their access on their own.

- Scope `mcp` (plus `offline_access`), bearer token in the `Authorization` header
- PKCE (S256), dynamic client registration (`/oauth/register`) and Client ID Metadata Documents (CIMD)
- Grants: `authorization_code` and `refresh_token`
- On the consent page you pick the workspace the app may use. Tick **Hold posts from this app for approval** to require human review for everything it creates.
- Connected apps are listed, and can be revoked, under **Dashboard → Connected apps**.
- OAuth tokens work on the MCP server only, not on the REST API.

**API key.** Send `Authorization: Bearer sk_…` with a key from **Dashboard → API keys**. A key acts for one organization (workspace), can be revoked, and can be read-only or limited to some accounts.

**Rate limit.** Shared with the REST API: by default 60 requests per minute per key or connected app.

## Human review where you choose

- You choose what needs a human review. A person turns approval on or off for the whole workspace, or requires it only for specific accounts, API keys or AI apps.
- While approval applies, new posts are held as `pending_approval`. Comment replies, moderation, DMs, edits to live posts, WhatsApp sends and other writes queue as actions.
- Only an owner or admin can approve, edit or reject, in **Dashboard → Approvals**. The MCP server has no approve tool, and API keys get `403` on the approve endpoint.
- Direct TikTok posts from an agent always wait for a person.
- Every MCP write is recorded in the audit log. Signed webhooks report `post.published`, `post.failed` and `action.*` events.
- Social network tokens are stored encrypted. The agent never sees passwords.

## Supported networks

| Network | Notes |
|---|---|
| Instagram | Professional accounts |
| Facebook Pages | Also used for Meta Ads |
| Threads | |
| TikTok | TikTok Business accounts only. Videos are always public; photo posts use a privacy level the account allows. |
| LinkedIn | Personal profiles. Company Pages coming soon; some features pending LinkedIn approval. |
| WhatsApp Business | Messaging, not posts |
| Telegram | |
| Discord | |
| Bluesky | |
| Mastodon | |

## Connect your client

Create an account first: https://postgale.com/signup

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → **Add custom connector**, paste `https://postgale.com/mcp`, then **Connect**. This works in claude.ai, Claude Desktop and mobile. Guide: https://postgale.com/guides/claude

To use an API key in Claude Desktop instead, go through the `mcp-remote` bridge. Keep the key in the environment so it is not split on the space. `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "postgale": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://postgale.com/mcp", "--header", "Authorization:${POSTGALE_AUTH}"],
      "env": { "POSTGALE_AUTH": "Bearer sk_…" }
    }
  }
}
```

### ChatGPT

Settings → Apps & Connectors → Advanced → **Developer mode**, then **Create** (or **Add connector**), paste `https://postgale.com/mcp` and choose OAuth authentication. Guide: https://postgale.com/guides/chatgpt

### Cursor

One click: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=postgale&config=eyJ1cmwiOiJodHRwczovL3Bvc3RnYWxlLmNvbS9tY3AifQ%3D%3D)

If the link does not open from your browser, paste this into the address bar:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=postgale&config=eyJ1cmwiOiJodHRwczovL3Bvc3RnYWxlLmNvbS9tY3AifQ%3D%3D
```

Or add it to `mcp.json` with only the URL; Cursor shows a sign-in prompt:

```json
{
  "mcpServers": {
    "postgale": {
      "url": "https://postgale.com/mcp"
    }
  }
}
```

With an API key:

```json
{
  "mcpServers": {
    "postgale": {
      "url": "https://postgale.com/mcp",
      "headers": { "Authorization": "Bearer sk_…" }
    }
  }
}
```

Guide: https://postgale.com/guides/cursor

### VS Code

`.vscode/mcp.json` with only the URL; VS Code shows a sign-in prompt:

```json
{
  "servers": {
    "postgale": {
      "type": "http",
      "url": "https://postgale.com/mcp"
    }
  }
}
```

With an API key, add `"headers": { "Authorization": "Bearer sk_…" }` to the `postgale` entry. Guide: https://postgale.com/guides/vscode

### Claude Code

```bash
claude mcp add --transport http postgale https://postgale.com/mcp
```

Then run `/mcp` in Claude Code and choose **Authenticate**. With an API key instead:

```bash
claude mcp add --transport http postgale https://postgale.com/mcp --header "Authorization: Bearer sk_…"
```

Or install it as a Claude Code plugin (MCP server plus the Postgale skill):

```text
/plugin marketplace add postgale/postgale-mcp
/plugin install postgale@postgale
```

On Claude Code 2.1.275 or later, one step: `/plugin install postgale --marketplace postgale/postgale-mcp`. Then run `/mcp` and choose **Authenticate**.

Docs: https://postgale.com/docs/mcp

### Cline

Create an API key in **Dashboard → API keys** at https://postgale.com, then add this to `cline_mcp_settings.json` (in the extension: MCP Servers → Configure → **Configure MCP Servers**; in Cline CLI: `~/.cline/data/settings/cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "postgale": {
      "type": "streamableHttp",
      "url": "https://postgale.com/mcp",
      "headers": { "Authorization": "Bearer sk_…" },
      "disabled": false
    }
  }
}
```

`"type": "streamableHttp"` is **required**. Without it Cline falls back to the legacy SSE transport and the server answers `405`.

With Cline CLI:

```bash
cline mcp add postgale --transport streamableHttp --header "Authorization: Bearer sk_…" --yes https://postgale.com/mcp
```

Install steps written for agents: [llms-install.md](llms-install.md)

### OpenClaw

```bash
openclaw mcp set postgale '{"url":"https://postgale.com/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login postgale
```

`login` prints a Postgale sign-in link; approve it in the browser. On a server without a browser, use an API key instead, read from the `POSTGALE_API_KEY` environment variable so the key does not land in your shell history: `openclaw mcp set postgale '{"url":"https://postgale.com/mcp","transport":"streamable-http","headers":{"Authorization":"Bearer '"$POSTGALE_API_KEY"'"}}'`. Guide: https://postgale.com/guides/openclaw

### Any other client

Point the client at `https://postgale.com/mcp` (Streamable HTTP). If it supports MCP authorization, it will offer the sign-in. Otherwise send the header:

```
Authorization: Bearer sk_…
```

Guides for other clients, including Cline, Windsurf, Codex, n8n and Hermes: https://postgale.com/guides

## Agent skill

[`skills/postgale/SKILL.md`](skills/postgale/SKILL.md) is an [Agent Skill](https://agentskills.io) that teaches an agent how to use the Postgale tools safely: check the connection, pick the right account, validate, confirm with the user before publishing, and report posts waiting for approval. It works in any client that reads skills.

```bash
npx skills add postgale/postgale-mcp          # Claude Code, Cursor, Codex and other agents
clawhub install postgale                      # OpenClaw
```

The skill uses the MCP server above; add the server to your client first.

## Tools

Postgale's server has 123 tools. [What the tools can do](#what-the-tools-can-do) lists every one of them by kind of action. Each declares MCP annotations (read-only, destructive, open-world) so clients can ask for confirmation before writes.

**Default (core mode): 17 tools are listed**, so connecting does not load every schema into the agent's context.

- 14 core tools: `get_status`, `get_api_key_info`, `list_accounts`, `connect_account`, `get_account_health`, `list_media`, `upload_media`, `list_posts`, `list_actions`, `get_post`, `create_post`, `validate_post`, `list_platform_posts`, `get_analytics`
- 3 discovery tools for everything else: `search_tools` (find a tool by keywords or group), `describe_tool` (read its input schema and annotations), `call_tool` (run it)
- Every tool can still be called directly by name, listed or not.

**Full mode: all 123 tools are listed.** Use `https://postgale.com/mcp?mode=full` or send the header `X-Postgale-MCP-Mode: full`. The query parameter wins over the header.

**Connector directories (apps mode): 113 tools are listed.** Clients that publish Postgale as a reviewed app, such as the Claude connectors directory and ChatGPT apps, get one tool per operation and no discovery tools. They do not get `list_post_comments` (the same operation as `list_comments`), `get_billing`, `get_billing_link`, `get_credits`, `discord_members`, `social_connections`, `whatsapp_calling`, `whatsapp_connect_number`, `whatsapp_get_media` or `whatsapp_register_number`, and those tools cannot be called there.

The six agent tools (`get_status`, `get_billing`, `get_billing_link`, `wait_for_connection`, `get_workspace_settings` and `update_workspace_settings`) were turned on in December 2026. Before that, full mode listed 117 tools and apps mode 109.

Read-only API keys and connected apps never see write tools.

## REST API

The MCP server exposes the same operations as the REST API.

- Base URL: `https://postgale.com/api/v1`, with `Authorization: Bearer sk_…` (API keys only)
- OpenAPI 3.1: https://postgale.com/api/v1/openapi.json
- Reference: https://postgale.com/docs/api-reference

## Pricing

- 7-day free trial, no card needed: one account and 10 of each action (posts, messages, replies and comments). Nothing is charged until you add a card.
- Then US$5 a month for each connected social account (accounts 1–10) and US$3 for each account from the 11th, plus applicable taxes.
- Graduated, in one monthly subscription. There is no free plan.

Current pricing: https://postgale.com/pricing

## Official MCP Registry

Postgale is listed in the official MCP Registry as `com.postgale/mcp`, version `1.1.1`:
https://registry.modelcontextprotocol.io/v0/servers?search=com.postgale/mcp

[`server.json`](server.json) in this repository is identical to the one the product publishes.

## Links

- Website: https://postgale.com
- MCP docs: https://postgale.com/docs/mcp
- Sign up: https://postgale.com/signup
- Client guides: https://postgale.com/guides
- llms.txt: https://postgale.com/llms.txt
- Privacy: https://postgale.com/privacy
- Terms: https://postgale.com/terms
- Support: manu@postgale.com

## License

The documentation in this repository is released under the MIT License, © 2026 Logic Minds LLC. Use of the Postgale service itself is governed by its [Terms](https://postgale.com/terms).
