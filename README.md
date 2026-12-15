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

## What the tools can do (side effects)

Postgale's MCP tools act on the social accounts you connect, in your name. Many of them publish, send, delete or change settings, on the networks or in your Postgale workspace. Every tool declares MCP annotations (read-only, destructive, open-world) so clients can ask for confirmation before writes. This section lists all 121 tools of full mode; a tool that does several things is listed under each kind of action it can take.

In plain words, with these tools an agent can:

- **Send** direct messages, WhatsApp, Telegram and Discord messages, WhatsApp broadcasts, and public replies to comments, mentions and reviews, in your name. Other people see them.
- **Publish** posts on the networks you connected (now or scheduled), and edit, like, pin or repost published content. Posts are live as soon as they are published.
- **Delete** Postgale's records (posts, media, stored conversations, webhooks, contacts), and, with the matching tool, live posts, comments, messages, WhatsApp templates and groups, and Discord messages, roles and events on the network itself.
- **Pay**: nothing. No tool charges a card, takes a payment or changes the plan. Billing tools only read the plan or return a link that a person opens and confirms. Meta may charge for WhatsApp template messages and broadcasts.
- **Change access**: nothing that grants access. No tool creates, revokes or changes API keys, connected apps, members or roles, and none can turn approval off. An agent can register webhooks, turn approval or the automated-message notice on, and change the public settings of the accounts you connected.

### Human approval queue

- **Default.** Human approval is off for new workspaces (since December 2026), so until a person turns it on, these tools act right away (except the always-held cases below). Existing workspaces kept the setting they had.
- **Scope.** An owner or admin can require approval for the whole workspace, or only for specific accounts, API keys or connected apps. `get_workspace_settings` and `get_api_key_info` show what applies.
- **Held while approval applies.** New posts from `create_post`, `publish_post`, `retry_post` and `bulk_upload_posts` become `pending_approval`. Outward actions return `{id, status: pending_approval}` and nothing is sent until a person approves: `reply_to_comment`, `moderate_comment`, `reply_to_mention`, `reply_to_review`, `send_message`, `start_conversation`, `whatsapp_send_message`, `whatsapp_send_flow`, `broadcasts` (send and schedule), `discord_message`, `discord_send_dm`, `discord_pins`, `pin_post`, `like_post`, `social_engagement`, `x_engagement`, `manage_published_post`, `manage_message`, `meta_conversation_action` (accept), `whatsapp_delete_template`, `telegram_bot_commands` (set and delete), `meta_account_settings` (set and delete), `tiktok_business_ad_authorization`, `create_webhook`, and Discord role, event and settings changes (`discord_roles`, `discord_events`, `discord_settings`).
- **Refused, not queued, while approval applies.** WhatsApp Business account writes answer `approval_required`, for example `whatsapp_block_users`, `whatsapp_business_profile`, `whatsapp_automation`, `whatsapp_groups`, `whatsapp_commerce` and `whatsapp_flows`.
- **Act at once even while approval applies.** `delete_post` (deletes only Postgale's record and cancels a scheduled or pending post; it never removes a live post), `delete_media`, `delete_conversation` (deletes Postgale's stored copy, cannot be undone, nothing is deleted on the platform), `send_typing`, `mark_conversation_read` and `whatsapp_mark_read` (typing indicators and read receipts are visible to the other person), `upload_media`, the sync tools, and Postgale-internal data (`contacts`, `manage_profiles`, `manage_account_groups`, `update_account` labels).
- **Always held, whatever the switch says.** Direct TikTok posts from an agent, and everything from an app connected (OAuth) by a workspace member who is not an owner or admin.
- **Who approves.** Only an owner or admin approves, edits or rejects, in **Dashboard → Approvals**. No MCP tool approves. `update_workspace_settings` can only turn approval (or the automated-message notice) on; turning it off returns a link (`needsPerson`) for an owner or admin.

### Publish or schedule posts

- `create_post`: saves a draft, schedules a post, or with `publishNow` publishes it LIVE right away.
- `publish_post`: publishes a draft, scheduled or failed post LIVE now.
- `retry_post`: publishes a failed or partially published post again now.
- `bulk_upload_posts`: creates one post per CSV row (`dryRun` only validates).
- `update_post`: replaces the text of a post that is not published yet (draft, scheduled, pending approval or failed).
- `upload_media`, `whatsapp_upload_media`: store a file in Postgale, or upload it to WhatsApp for the number, for use in posts and messages.

### Delete posts and other data

- `manage_published_post` (delete): removes a LIVE post from Facebook (not stories), Threads, X, LinkedIn, Telegram, Discord, Bluesky and Mastodon. Not Instagram or TikTok: a person deletes those in the app.
- `delete_post`: deletes only Postgale's record (and cancels a scheduled or pending post); a live post stays on the platform.
- `delete_media`, `delete_webhook`: delete an uploaded file or a webhook endpoint.
- `delete_conversation`: deletes Postgale's stored copy of a conversation and its messages; nothing is deleted on the platform.
- `manage_message` (delete): deletes a message on the platform.
- `moderate_comment` (delete, hide): deletes or hides comments.
- `whatsapp_delete_template`, `whatsapp_manage_templates` (delete_variant): delete WhatsApp message templates.
- `discord_message` (delete), `discord_roles` (delete), `discord_events` (delete, cancel): delete Discord messages, roles and events.
- `whatsapp_groups` (delete, remove_participants): delete WhatsApp groups or remove participants.
- `contacts`, `manage_profiles`, `manage_account_groups`: delete contacts, profiles and account groups (deleting a profile or group leaves its accounts connected).
- `telegram_bot_commands` (delete): clears a Telegram bot's commands.
- `broadcasts` (cancel): cancels a WhatsApp broadcast.

### Send messages and replies

These are LIVE and visible to other people.

- `send_message`: a direct message on Instagram, Messenger, WhatsApp, X, Telegram, Bluesky or TikTok Business. In general it cannot be edited or deleted afterwards; Telegram messages can, with `manage_message`.
- `start_conversation`: the first direct message to someone on Bluesky (X is coming soon).
- `whatsapp_send_message`, `whatsapp_send_flow`: a WhatsApp message, or an interactive WhatsApp Flow message.
- `broadcasts`: one LIVE WhatsApp template message per recipient, now or scheduled. Meta may charge your WhatsApp Business Account.
- `discord_send_dm`, `discord_message`: a Discord direct message from Postgale's bot; threads and crossposts in a channel.
- `reply_to_comment`, `moderate_comment`, `reply_to_mention`, `reply_to_review`: public replies and comments.
- `meta_conversation_action` (accept): accepts an Instagram or Messenger message request by replying to it.
- `send_typing`, `mark_conversation_read`, `whatsapp_mark_read`: typing indicators and read receipts the other person sees.
- `whatsapp_calling` (request_permission, call): sends a call-permission prompt or places a business-initiated call.

### Billing and checkout links

- `get_billing`, `get_credits`: read the plan and trial, and the prepaid X credit.
- `get_billing_link`: returns a link for the person to open (pay or start the trial, add an account, manage card and invoices, cancel). Only an owner or admin can pay or cancel there, and the person confirms on the page.
- No tool charges a card, takes a payment or changes the plan. X actions (coming soon) debit the workspace's prepaid X credit at X's price and fail with `402 insufficient_x_credit` when it does not cover them; a person tops up. Meta may charge for WhatsApp template messages and broadcasts.

### Workspace settings and access

- `update_workspace_settings`: turns approval or the automated-message notice on (audited); it cannot turn them off.
- `create_webhook`: registers a webhook endpoint; the signing secret is shown once.
- `webhook_deliveries`: lists, redelivers or tests webhook deliveries.
- `delete_webhook`: deletes a webhook endpoint.
- No tool creates, revokes or changes API keys or connected apps, changes members or roles, or approves. Read-only keys and apps don't see write tools (calling one by name returns `403 read_only_key`). A key or app limited to some accounts can act only on those.

### Connect and disconnect accounts

- `connect_account`: returns an OAuth link (valid 10 minutes) the account owner opens; Telegram returns a one-time code. Bluesky has no OAuth and the tool takes no passwords: it returns a link to Dashboard → Accounts, where the owner enters the handle and a Bluesky app password (not the account password).
- `select_connection`: completes a pending connection (for example which Facebook Pages).
- WhatsApp numbers connect through Meta's Embedded Signup (`connect_account` with `whatsapp`). No MCP tool takes a WhatsApp access token or two-step PIN; connecting a number with an existing token and registering it are done over the REST API (POST /whatsapp/connect and POST /whatsapp/accounts/{id}/register).
- `discord_connect_channel`: binds Discord channels as accounts.
- `linkedin_organizations` (coming soon): switches a LinkedIn account between the personal profile and a company page.
- `update_account`: changes Postgale's labels for an account (reference, display overrides, profile).
- No tool disconnects an account; a person does that in the dashboard.

### Network and account settings

These change public settings of the connected accounts.

- `meta_account_settings`: Instagram and Messenger ice breakers, menus and greeting, and Facebook Page info.
- `bluesky_settings`: the Bluesky account's default post languages.
- `telegram_bot_commands`: the Telegram bot's command menu.
- `discord_settings`, `discord_roles`, `discord_events`: the Discord account's channel and webhook identity, server roles, and scheduled events.
- `whatsapp_business_profile`, `whatsapp_automation`, `whatsapp_groups`, `whatsapp_calling`, `whatsapp_commerce`: the WhatsApp number's public profile, automation, groups, calling and commerce settings.
- `whatsapp_block_users`: blocks or unblocks people on the WhatsApp number.
- `whatsapp_create_template`, `whatsapp_manage_templates`, `whatsapp_flows`: submit and change WhatsApp message templates and Flows (publishing a Flow cannot be undone).
- `whatsapp_conversions`: sends conversion events of Click-to-WhatsApp ad conversations to Meta.
- `whatsapp_sandbox`: starts a session on Postgale's shared sandbox number (sends the activation template to the phone).
- `tiktok_business_ad_authorization`: turns Spark Ads authorization of a TikTok Business post on or off.

### Edit or engage with published content

- `manage_published_post` (edit): replaces the text of a live post (Facebook, Telegram, Discord, X, LinkedIn).
- `moderate_comment` (hide, unhide, like): acts on comments publicly.
- `manage_message` (edit, react): edits a sent message or reacts to one.
- `like_post`, `pin_post`: like or pin a post, LIVE.
- `social_engagement`: repost, bookmark or follow on Bluesky and Mastodon.
- `x_engagement` (coming soon): repost, like, bookmark or follow on X.
- `discord_pins`, `discord_message` (thread, crosspost): pin Discord messages, start threads, crosspost announcements.
- `meta_conversation_action` (thread_control): passes or takes an Instagram or Messenger conversation between apps.

### Read only

These only read: `get_status`, `wait_for_connection`, `get_workspace_settings`, `get_api_key_info`, `list_content_rules`, `list_accounts`, `get_account_health`, `get_analytics_report`, `list_media`, `get_media`, `list_posts`, `list_actions`, `get_action`, `get_post`, `validate_post`, `list_post_comments`, `list_comments`, `list_platform_posts`, `get_analytics`, `list_mentions`, `social_connections`, `social_search`, `list_inbox_mentions`, `list_inbound_events`, `list_conversations`, `get_conversation_messages`, `x_search_posts`, `x_lookup`, `search_conversations`, `get_message_attachment`, `whatsapp_get_phone_number`, `whatsapp_list_templates`, `whatsapp_get_template`, `whatsapp_get_media`, `discord_members`, `whatsapp_insights`, `tiktok_get_creator_info`, `tiktok_business_get_settings`, `tiktok_business_get_profile`, `tiktok_business_list_videos`, `tiktok_business_search_hashtags`, `tiktok_business_list_music`, `tiktok_business_search_locations`, `tiktok_get_profile`, `tiktok_list_videos`, `instagram_lookup`, `facebook_page_data`, `list_reviews`, `linkedin_resolve_mention`, `linkedin_analytics`, `list_webhooks`, plus `get_billing`, `get_billing_link` and `get_credits` above. `x_search_posts` and `x_lookup` are marked coming soon.

The sync tools `sync_external_posts`, `sync_conversations`, `tiktok_business_insights` and `tiktok_business_check_permissions` read from the networks and store the result in Postgale, so they are marked as writes.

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
- On the consent page you pick the workspace the app may use. **Hold posts from this app for approval** is pre-ticked only when that workspace already requires approval, or when you are not an owner or admin there (then it is ticked and locked). Otherwise it starts unticked: tick it to hold everything the app creates.
- Connected apps are listed, and can be revoked, under **Dashboard → Connected apps**.
- OAuth tokens work on the MCP server only, not on the REST API.

**API key.** Send `Authorization: Bearer sk_…` with a key from **Dashboard → API keys**. A key acts for one organization (workspace), can be revoked, and can be read-only or limited to some accounts.

**Rate limit.** Shared with the REST API: by default 60 requests per minute per key or connected app.

## Human review where you choose

- You choose what needs a human review. Approval is off by default for new workspaces; an owner or admin turns it on for the whole workspace, or requires it only for specific accounts, API keys or connected apps.
- While approval applies, new posts are held as `pending_approval` and outward actions (comment replies and moderation, DMs, WhatsApp sends, edits and deletes of live posts, likes, pins and other engagement) queue as actions. Some WhatsApp Business writes are refused instead, and a few tools act at once (Postgale-only deletes, typing indicators and read receipts, uploads, syncs, internal data). See [Human approval queue](#human-approval-queue).
- Only an owner or admin can approve, edit or reject, in **Dashboard → Approvals**. The MCP server has no approve tool, and API keys get `403` on the approve endpoint.
- Direct TikTok posts from an agent, and apps connected by a member who is not an owner or admin, are always held.
- Every MCP write is recorded in the audit log. Signed webhooks report `post.published`, `post.failed` and `action.*` events.
- Social network tokens are stored encrypted. No MCP tool takes a third-party password, access token or PIN: Bluesky (an app password), WhatsApp number tokens and PINs, and the SIP password of WhatsApp calling are entered in the dashboard or sent over the REST API (whichever the feature has), never through an agent's tool call.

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

Postgale's server has 121 tools. [What the tools can do (side effects)](#what-the-tools-can-do-side-effects) lists every one of them by kind of action. Each declares MCP annotations (read-only, destructive, open-world) so clients can ask for confirmation before writes.

**Default (core mode): 17 tools are listed**, so connecting does not load every schema into the agent's context.

- 14 core tools: `get_status`, `get_api_key_info`, `list_accounts`, `connect_account`, `get_account_health`, `list_media`, `upload_media`, `list_posts`, `list_actions`, `get_post`, `create_post`, `validate_post`, `list_platform_posts`, `get_analytics`
- 3 discovery tools for everything else: `search_tools` (find a tool by keywords or group), `describe_tool` (read its input schema and annotations), `call_tool` (run it)
- Every tool can still be called directly by name, listed or not.

**Full mode: all 121 tools are listed.** Use `https://postgale.com/mcp?mode=full` or send the header `X-Postgale-MCP-Mode: full`. The query parameter wins over the header.

**Directory clients (apps mode): 113 tools are listed.** Clients that list connectors in a curated directory (ChatGPT apps, for example) are recognised by the host of their OAuth redirect URI, not by their name, and get one tool per operation and no discovery tools. They do not get `list_post_comments` (the same operation as `list_comments`), `get_billing`, `get_billing_link`, `get_credits`, `discord_members`, `social_connections`, `whatsapp_calling` or `whatsapp_get_media`, and those tools cannot be called there.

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

## MCP Registry

Postgale is published in the MCP Registry as `com.postgale/mcp`, version `1.1.1`:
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
- Support: https://postgale.com/support and manu@postgale.com

## License

The documentation in this repository is released under the MIT License, © 2026 Logic Minds LLC. Use of the Postgale service itself is governed by its [Terms](https://postgale.com/terms).
