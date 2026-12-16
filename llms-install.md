# Installing the Postgale MCP server in Cline

Postgale is a hosted MCP server. There is nothing to download, build or run locally: you only add a remote server that points at https://postgale.com/mcp.

## 1. Get an API key

1. Ask the user to sign in (or sign up) at https://postgale.com.
2. Ask them to open **Dashboard → API keys**, create a key and give it to you. Keys start with `sk_`.
3. Never repeat the key in the chat. Use it only in Cline's MCP server configuration.

## 2. Add the server in Cline

In Cline's MCP server configuration, add a remote server named `postgale`, keeping any servers that are already there:

- URL: https://postgale.com/mcp
- Transport: Streamable HTTP. This is required. Without it, Cline falls back to the legacy SSE transport and the server answers `405`.
- Authentication: the user's key, sent as a bearer token in the Authorization header (the word Bearer, a space, then the key).

## 3. Check the connection

1. Make sure the `postgale` server shows as connected in Cline's MCP servers list.
2. List its tools. By default 17 tools are listed (fewer with a read-only key), including `list_accounts`, `create_post`, `search_tools`, `describe_tool` and `call_tool`.
3. Call `list_accounts`. It is read-only and safe; it returns the social accounts connected to the user's workspace (an empty list is fine for a new workspace).

If you get `401`, the key is missing, mistyped or revoked. If you get `405`, check that the transport is Streamable HTTP.

## Notes

- New posts may be held for human approval before they go live; this is expected. Only a person can approve them in **Dashboard → Approvals**.
- Cline guide: https://postgale.com/guides/cline
- Docs: https://postgale.com/docs/mcp
