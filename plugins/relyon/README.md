# Install Relyon Core for Claude Code

Install this repository's plugin to load the Relyon skills and the remote Core MCP server:

```text
/plugin marketplace add relyon-payments/relyon-core
/plugin install relyon@relyon
```

The plugin's `.mcp.json` configures this remote server, with no key or local server command:

```json
{
  "mcpServers": {
    "relyon": {
      "type": "http",
      "url": "https://core.getrelyon.com/mcp"
    }
  }
}
```

When Claude Code first connects, complete the browser authentication flow and choose the Relyon workspace and project space you want to use. Do not paste credentials into chat or this repository.

Read the [Core MCP documentation](https://core.getrelyon.com/docs/mcp) for available tools and setup guidance. If connection or authentication fails, ask Claude Code to reconnect to `relyon`, then repeat the browser flow. Confirm that you selected the intended workspace and project space before using workspace tools.
