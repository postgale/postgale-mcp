# Installing the Postgale MCP server in Cline

Postgale is a hosted MCP server. There is nothing to download, build or run locally: you only add a remote server entry that points at `https://postgale.com/mcp`.

## 1. Get an API key

1. Ask the user to sign in (or sign up) at https://postgale.com.
2. Ask them to open **Dashboard → API keys**, create a key and give it to you. Keys start with `sk_`.
3. Never print the key back in the chat or write it anywhere except the settings file below.

## 2. Edit `cline_mcp_settings.json`

Add a `postgale` entry under `mcpServers`, keeping any servers that are already there:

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

Replace `sk_…` with the user's key.

- `"type": "streamableHttp"` is required, with exactly that spelling. If it is missing, Cline falls back to the legacy SSE transport and the server answers `405`.
- Keep the space between `Bearer` and the key.

## 3. Check the connection

1. Make sure the `postgale` server shows as connected in Cline's MCP servers list.
2. List its tools. By default 16 tools are listed (fewer with a read-only key), including `list_accounts`, `create_post`, `search_tools`, `describe_tool` and `call_tool`.
3. Call `list_accounts`. It is read-only and safe; it returns the social accounts connected to the user's workspace (an empty list is fine for a new workspace).

If you get `401`, the key is missing, mistyped or revoked. If you get `405`, check the `type` field.

## Notes

- New posts may be held for human approval before they go live; this is expected. Only a person can approve them in **Dashboard → Approvals**.
- Docs: https://postgale.com/docs/mcp
