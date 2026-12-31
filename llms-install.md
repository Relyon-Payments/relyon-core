# Install Relyon Core in Cline

Open Cline's **MCP Servers** settings, choose **Configure MCP Servers**, and add this remote server:

```json
{
  "mcpServers": {
    "relyon": {
      "type": "streamableHttp",
      "url": "https://core.getrelyon.com/mcp"
    }
  }
}
```

Save the configuration and enable the server. No API key, local startup command, or local MCP package is needed.

On first use, Cline opens browser authentication. Sign in and select the Relyon workspace and project space you want the agent to use. Never put credentials in the configuration or chat.

See the [Core MCP documentation](https://core.getrelyon.com/docs/mcp) for tools and workflows.

## Troubleshooting

- If the server does not connect, confirm the URL is exactly `https://core.getrelyon.com/mcp`, save the MCP configuration, and reconnect.
- If authentication expires, repeat the browser sign-in and select the intended workspace and project space.
- If tools do not appear, check that the `relyon` server is enabled, then restart the MCP connection from Cline's MCP settings.
