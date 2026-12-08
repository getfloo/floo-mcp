# floo MCP Server

floo - build and run production web apps with your agent: hosting, Postgres, auth, scheduled jobs and storage, managed through MCP.

This is a remote MCP server. There is nothing to install or run locally: your MCP client connects to the hosted endpoint below and signs in.

| | |
| --- | --- |
| Endpoint | `https://api.getfloo.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth, or `Authorization: Bearer <your floo API key>` (env var `FLOO_KEY`) |
| Docs | https://getfloo.com/docs/guides/mcp |
| Website | https://getfloo.com |

## What you can do with it

With the floo MCP server (40 tools) an agent can, end to end:

- Create and deploy production web apps (`create_app`, `plan_deploy`, `deploys`)
- Use managed Postgres, file storage, secrets, and logs (`get_logs`, `search_api`)
- Set up sign-in for people and agents, scheduled jobs, and sandboxes
- Inspect organizations and apps (`list_orgs`, `list_apps`)

## Connect in Cline

1. Get a floo API key: sign in at https://getfloo.com and create an API key, or complete the OAuth sign-in when Cline opens the browser flow. Keep the key in the `FLOO_KEY` environment variable.
2. Add this entry to Cline's MCP settings file (`cline_mcp_settings.json`, opened from Cline's MCP Servers panel):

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

Replace `YOUR_FLOO_KEY` with your floo API key (the value of `FLOO_KEY`). Do not commit the real key to a repository.

3. Restart / refresh MCP servers in Cline. The floo tools should appear in the MCP Servers panel.
4. Test it: ask Cline to call `list_orgs`, then `list_apps`. A signed-in account returns its organizations and apps.

If no Authorization header is set, the server supports OAuth: Cline / the client will prompt a browser sign-in instead of using an API key.

## Other clients

Any MCP client that supports Streamable HTTP uses the same three values: the endpoint URL above, the `Authorization: Bearer` header with a floo API key (or OAuth), and the server name `floo`.

## Support

- Docs: https://getfloo.com/docs/guides/mcp
- Website: https://getfloo.com
