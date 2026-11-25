# MCP Server Integration

## What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) is an open standard for connecting AI assistants to external tools and data. MCP servers can query databases, call APIs, access file systems, run scripts, and more. The Copilot agent can call the tools that MCP servers expose.

| Server type | How it runs | Use case |
|-------------|-------------|----------|
| **Local / stdio** | A subprocess that talks over stdin and stdout | Local tools, file access, custom scripts |
| **HTTP / SSE** | A remote server reached over HTTP | Shared services, cloud-hosted tools |

## Configuring MCP servers (core SDKs)

In the core SDKs, MCP servers go in `mcp.servers`, a map from server name to configuration.

### Node.js / TypeScript

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "gpt-5",
    mcp: {
        servers: {
            // Local MCP server (stdio)
            "my-local-server": {
                type: "local",
                command: "node",
                args: ["./mcp-server.js"],
                env: { DEBUG: "true" },
                workingDirectory: "./servers",
                tools: ["*"], // "*" = all tools, [] = none, or a list of tool names
                timeout: 30000,
            },
            // Remote MCP server (HTTP)
            github: {
                type: "http",
                url: "https://api.githubcopilot.com/mcp/",
                headers: { Authorization: "Bearer ${TOKEN}" },
                tools: ["*"],
            },
        },
    },
});
```

### Python

```python
session = await client.create_session(
    model="gpt-5",
    permissions={"on_request": PermissionHandler.approve_all},
    mcp={
        "servers": {
            "my-local-server": {
                "type": "local",
                "command": "python",
                "args": ["./mcp_server.py"],
                "tools": ["*"],
            },
        }
    },
)
```

### Go

```go
session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
	Model: "gpt-5",
	MCP: copilot.SessionMCPOptions{
		Servers: map[string]copilot.MCPServerConfig{
			"my-local-server": copilot.MCPStdioServerConfig{
				Command: "node",
				Args:    []string{"./mcp-server.js"},
				Tools:   []string{"*"},
			},
		},
	},
})
```

### .NET

```csharp
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "gpt-5",
    Mcp = new SessionMcpOptions
    {
        Servers = new Dictionary<string, McpServerConfig>
        {
            ["my-local-server"] = new McpStdioServerConfig
            {
                Command = "node",
                Args = new List<string> { "./mcp-server.js" },
                Tools = new List<string> { "*" },
            },
        }
    }
});
```

### Server options

| Option | Applies to | Description |
|--------|------------|-------------|
| `type` | Both | `"local"` or `"stdio"` for subprocess servers (the default), `"http"` or `"sse"` for remote servers |
| `command`, `args` | Local | The command to start the server |
| `env`, `workingDirectory` | Local | Environment and working directory for the server process |
| `url`, `headers` | Remote | Server URL and HTTP headers |
| `tools` | Both | Tools to include: omit or `["*"]` for all, `[]` for none, or specific names |
| `timeout` | Both | Tool call timeout in milliseconds |

## Targeting MCP tools

The runtime names MCP tools `<server-key>-<tool-name>`. In `tools.availableTools` and `tools.excludedTools`, use the source-qualified form `mcp:<server-key>-<tool-name>` (Node.js also offers `new ToolSet().addMcp("<server-key>-<tool-name>")`). In custom agent tool lists, use `<server-key>-<tool-name>` directly.

## Other MCP session options

| Option | Description |
|--------|-------------|
| `mcp.disabledServers` | Exact server names that must not start in this session. Disabled servers aren't started or authenticated on create or cold resume |
| `mcp.onAuthRequest` | Handler that answers MCP OAuth requests with host-provided tokens |
| `mcp.oauthTokenStorage` | `"in-memory"` (default) or `"persistent"` (OS keychain, shared across sessions) |
| `mcp.authClientIdMetadataUrl` | OAuth Client ID Metadata Document URL that identifies your host |
| `mcp.enableApps` | Experimental MCP Apps UI passthrough; set it only when you can render `ui://` bundles |
| `github.mcp` | Configuration for the built-in GitHub MCP server |

Discovered configuration (for example MCP servers defined in the workspace) loads only when you set `enableConfigDiscovery: true`. It is off by default.

## Additional SDKs

The 36 additional SDKs keep the flat `mcpServers` option (named for each language) and send it in the protocol 4 shape for you. Java example:

```java
Types.MCPServerConfig server = new Types.MCPServerConfig();
server.type = "local";
server.command = "node";
server.args = List.of("./mcp-server.js");
server.tools = List.of("*");

CopilotSession session = client.createSession(
    new SessionConfig().mcpServers(Map.of("my-local-server", server))
);
```

## MCP secret store (v3.1.0, experimental)

Hosts that manage legacy MCP configuration credentials can store them in the runtime's secret store. The runtime uses the OS keychain when it can, or its file backend otherwise. These server-scoped RPCs need **Copilot CLI 1.0.116 or newer**; older runtimes reject them as unknown methods. They are available in all 40 SDKs.

```typescript
// Save a credential. usedKeychain is false when the runtime used its file backend.
// Never log the value.
const { usedKeychain } = await client.rpc.mcp.secrets.save({
    secretId: "github-mcp-token",
    value: process.env.GITHUB_MCP_TOKEN ?? "",
});

// Remove one secret, or every credential indexed for a legacy MCP server.
await client.rpc.mcp.secrets.delete({ secretId: "github-mcp-token" });
await client.rpc.mcp.secrets.deleteServer({ serverName: "github" });
```

Each method accepts an optional `configDir`. Other SDKs use their own names, for example `client.rpc.mcp.secrets.delete_server` in Python, `client.RPC.MCP.Secrets().DeleteServer` in Go, `client.Rpc.Mcp.Secrets.DeleteServerAsync` in .NET, and `client.mcpSecretsDeleteServer` in Java.

## MCP events

| Event | Meaning |
|-------|---------|
| `session.mcp_servers_loaded` | MCP servers were initialized |
| `session.mcp_server_status_changed` | A server's status changed |
| `session.mcp_server_tools_loaded` | A server's tools were loaded |
| `mcp.oauth_required` | A server needs OAuth authentication |
| `mcp.oauth_completed` | The OAuth flow finished |

## More detail

- [Using MCP servers](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/mcp.md): prompts, sandbox policy, OAuth ownership, diagnostics, and troubleshooting
- [MCP Debugging](MCP-Debugging)
