# Postgale plugin for Hermes Agent

The [Postgale](https://postgale.com) plugin for [Hermes Agent](https://hermes-agent.nousresearch.com) and other clients that read [Agent Plugins](https://agent-plugins.org) packages. Publish and schedule posts to Instagram, Facebook Pages, Threads, TikTok, LinkedIn, Bluesky, Mastodon, Telegram and Discord, and send WhatsApp Business messages, through Postgale's hosted Model Context Protocol server.

You choose what needs a human review. Approval is off by default for new workspaces; an owner or admin turns it on for the whole workspace, or requires it only for specific accounts, API keys or AI apps.

What each tool can do, and what waits for approval: [What the tools can do (side effects)](https://github.com/postgale/postgale-mcp#what-the-tools-can-do-side-effects).

This is a portable Agent Plugins v1 package: plugin metadata, the hosted MCP server address (https://postgale.com/mcp, Streamable HTTP) and one `postgale` skill. There is no plugin code and no API key in the package: you sign in with your Postgale account through OAuth in the browser.

## What you need

- A Postgale account: https://postgale.com/signup. There is a 7-day free trial, no card needed (one account and 10 of each action), then US$5 per connected account per month (accounts 1-10) and US$3 from the 11th, plus taxes. No free plan.
- At least one social account connected in Postgale. The skill hands you a connect link if none is.
- Hermes Agent 1.0.0 or newer with MCP support.

## Hermes Agent

Install and enable the `postgale` plugin from the Hermes plugin catalog, then sign in to Postgale from Hermes's MCP login, which opens the Postgale sign-in in your browser.

On the consent page, pick the workspace Hermes may use. **Hold posts from this app for approval** is pre-ticked only when that workspace already requires approval, or when you are not an owner or admin there (then it is ticked and locked). Otherwise it starts unticked: tick it to hold everything Hermes creates for a person's review. Start a new Hermes session after signing in.

Try it: *"List my connected Postgale accounts"* (read-only), then *"Draft a LinkedIn post about our launch and schedule it for tomorrow at 9am"*.

### API key instead of OAuth

If you prefer an API key (from **Dashboard → API keys**; it can be read-only or limited to some accounts), follow the Hermes guide: https://postgale.com/guides/hermes

## Human review

- The package marks the server untrusted, so Hermes asks before each Postgale tool call (Once, Session or Always) and refuses them in unattended runs such as cron or a gateway with nobody to answer.
- Postgale's own review applies on top of that, on Postgale's side. While approval applies, new posts are held as `pending_approval`, and comment replies, moderation, DMs, edits to live posts, WhatsApp sends and other outward actions queue as actions; some WhatsApp Business writes are refused instead, and a few tools act at once (see the link above).
- Only an owner or admin can approve, edit or reject, in **Dashboard → Approvals**. The MCP server has no approve tool, and the approve endpoint answers `403` to API keys and connected apps.

## Other agents

Any client that reads Agent Plugins packages can use this folder as is. Otherwise, add `https://postgale.com/mcp` as a Streamable HTTP MCP server with OAuth and copy `skills/postgale`. Setup guides for other clients: https://postgale.com/guides

## Disclosure

- Every tool call goes to Postgale's hosted server (`postgale.com`) and acts on the signed-in user's Postgale workspace. The tool set is served by that server at runtime and is not part of this package.
- Publishing and scheduling tools post publicly to the user's connected social accounts. Other tools reply to or moderate comments, send direct messages and WhatsApp Business messages, edit or delete posts, connect accounts and manage webhooks. No tool disconnects an account.
- Sign-in is handled by Hermes through OAuth. Connected apps can be revoked at any time under **Dashboard → Connected apps**.
- This package has no code, scripts or background processes, reads no local files, and sends no telemetry.

## Links

- [MCP server docs](https://postgale.com/docs/mcp)
- [Hermes guide](https://postgale.com/guides/hermes)
- [Privacy policy](https://postgale.com/privacy)
- [Terms of service](https://postgale.com/terms)
- [Support](https://postgale.com/support)

## License

The plugin files are licensed under the [MIT License](LICENSE). Use of the Postgale service is governed by Postgale's terms and privacy policy.
