# MCP Server Integration

## What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) allows the Copilot agent to connect to external tool servers. MCP servers provide additional capabilities like database access, API integrations, or custom workflows.

## Configuring MCP Servers

### Stdio Transport

```typescript
const session = await client.createSession({
  mcpServers: [{
    name: "my-server",
    transport: {
      type: "stdio",
      command: "node",
      args: ["./my-mcp-server.js"],
    }
  }]
});
```

### HTTP Transport

```typescript
const session = await client.createSession({
  mcpServers: [{
    name: "remote-server",
    transport: {
      type: "http",
      url: "https://my-mcp-server.example.com",
    }
  }]
});
```

## Auto-Discovery

The SDK can auto-discover MCP servers from workspace configuration:

```typescript
const client = new CopilotClient({
  discoverMcpServers: true, // Reads .copilot/mcp.json
});
```

### `.copilot/mcp.json` format:
```json
{
  "servers": [
    {
      "name": "database",
      "transport": {
        "type": "stdio",
        "command": "npx",
        "args": ["@my-org/db-mcp-server"]
      }
    }
  ]
}
```

## MCP Events

- `mcp.oauth_required` — Server requires OAuth authentication
- `mcp.oauth_completed` — OAuth flow completed

## Server Status

Monitor MCP server health:
- `session.mcp_servers_loaded` — Servers initialized
- `session.mcp_server_status_changed` — Server status change
