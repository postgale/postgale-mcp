<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/postgale-lockup-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/postgale-lockup-light.png">
    <img src="assets/postgale-lockup-light.png" width="360" alt="Postgale">
  </picture>
</p>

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

Postgale's MCP tools act on the social accounts you connect. Many of them send, publish, delete or change access, in your name. In plain words:

- **Publish and schedule posts.** Create, schedule and publish posts right away (`create_post`, `publish_post`, `retry_post`, `bulk_upload_posts`), and pin or unpin a published Facebook post (`pin_post`).
- **Edit or delete posts.** Replace the text of a post that is not published yet (`update_post`), delete a post from Postgale (`delete_post`), and edit or delete a live post where the network allows it (`manage_published_post`: edit on Facebook, Telegram and Discord; delete on Facebook, Threads, Telegram, Discord, Bluesky and Mastodon).
- **Send messages.** Send live direct messages on Instagram, Messenger, WhatsApp, Telegram and Bluesky (`send_message`, `start_conversation`), WhatsApp Business messages, templates and Flows (`whatsapp_send_message`, `whatsapp_send_flow`), WhatsApp template broadcasts to many contacts at once (`broadcasts`) and Discord DMs from the bot (`discord_send_dm`). Edit, delete or react to messages (`manage_message`), mark them read and show a typing indicator.
- **Reply to, moderate or delete comments.** Publish replies to comments, mentions and Facebook Page reviews (`reply_to_comment`, `reply_to_mention`, `reply_to_review`), hide, delete or pin comments (`moderate_comment`), like posts, and repost, bookmark or follow on Bluesky and Mastodon (`like_post`, `social_engagement`).
- **Upload or delete media.** `upload_media`, `delete_media` and `whatsapp_upload_media`.
- **Connect accounts and change access.** Start and finish connecting accounts (`connect_account`, `select_connection`, `whatsapp_connect_number`, `discord_connect_channel`). On Discord, create, edit and delete server roles and give or remove a member's role (`discord_roles`), and delete any message (`discord_message`). On WhatsApp, block or unblock users (`whatsapp_block_users`) and create, change or delete groups and their participants (`whatsapp_groups`). On Instagram and Messenger, accept message requests or hand a conversation over (`meta_conversation_action`).
- **Change settings and stored data.** Profiles and account groups, contacts (create, import, update, delete), webhooks (create, delete, redeliver), WhatsApp templates (submit, edit, delete), WhatsApp business profile, automation, calling and commerce settings, Instagram and Messenger DM menus, Telegram bot commands, Discord channel settings and scheduled events, TikTok Spark Ads authorization codes, click-to-WhatsApp conversion events sent to Meta, and Postgale's stored copy of a conversation (`delete_conversation`).
- **Payments.** No tool takes a payment, charges a card or changes your plan: billing is done by a person in the Postgale dashboard. Meta may charge your WhatsApp Business Account for template messages and broadcasts. The X tools are marked coming soon; when they apply, X actions are paid from the workspace's prepaid X credit, which `get_credits` only reads.
- **API keys and approval.** No tool creates, revokes or changes API keys, disconnects accounts, approves anything or changes approval settings. A person does that in the dashboard.
- **Read only.** The `list_`, `get_` and analytics tools only read.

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

Postgale has 130 tools. Each declares MCP annotations (read-only, destructive, open-world) so clients can ask for confirmation before writes.

**Default (core mode): 16 tools are listed**, so connecting does not load every schema into the agent's context.

- 13 core tools: `get_api_key_info`, `list_accounts`, `get_account_health`, `connect_account`, `upload_media`, `list_media`, `validate_post`, `create_post`, `get_post`, `list_posts`, `list_platform_posts`, `get_analytics`, `list_actions`
- 3 discovery tools for everything else: `search_tools` (find a tool by keywords or group), `describe_tool` (read its input schema and annotations), `call_tool` (run it)
- Every tool can still be called directly by name, listed or not.

**Full mode: all 130 tools are listed.** Use `https://postgale.com/mcp?mode=full` or send the header `X-Postgale-MCP-Mode: full`. The query parameter wins over the header.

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
