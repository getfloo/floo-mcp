# Installing the floo MCP server in Cline

floo is a remote (hosted) MCP server. Do not clone, build, or run anything locally.

## Steps

1. Ask the user for a floo API key, or tell them to sign in at https://getfloo.com and create one. The key is conventionally held in the `FLOO_KEY` environment variable. Never invent a key and never write a real key into a committed file.
2. Open Cline's MCP settings file, `cline_mcp_settings.json`.
3. Merge this entry into the top-level `mcpServers` object, replacing `YOUR_FLOO_KEY` with the user's key:

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FLOO_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

4. If the user has no API key, omit the `headers` block instead: the server at `https://api.getfloo.com/mcp` supports OAuth and the client will open a browser sign-in.
5. Save the file and refresh / restart the MCP servers in Cline.
6. Verify the install by calling the floo tool `list_orgs`, then `list_apps`. Success is a list of the user's floo organizations and apps, not an auth error.

## Troubleshooting

- 401 / unauthorized: the API key is missing, expired, or the `Bearer ` prefix was dropped. Re-check the header value.
- Tools do not appear: confirm the JSON is valid, the key in `mcpServers` is exactly `floo`, and Cline was refreshed after saving.
- Docs: https://getfloo.com/docs/guides/mcp
