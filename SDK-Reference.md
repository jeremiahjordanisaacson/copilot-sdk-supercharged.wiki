# SDK Reference by Language

Each SDK implements the same core API surface adapted to its language idioms. This page provides a quick reference for all 40 SDKs.

## Core API Surface

Every SDK exposes these primary interfaces:

### Client
| Method | Description |
|--------|-------------|
| `new` / `create` | Create a client instance with options |
| `start()` | Start the CLI server process |
| `stop()` | Stop the CLI server and clean up |
| `createSession(config)` | Create a new conversational session |
| `listSessions()` | List active sessions |
| `ping()` | Health check the CLI server |
| `getAuthStatus()` | Check authentication state |
| `listModels()` | List available LLM models |

### Session
| Method | Description |
|--------|-------------|
| `send(message, options?)` | Send a message to the agent |
| `sendAndWait(message)` | Send and wait for complete response |
| `on(eventType, handler)` | Subscribe to session events |
| `getMessages()` | Get session message history |
| `getMetadata()` | Get session metadata |
| `destroy()` / `disconnect()` | End the session |
| `resume(sessionId)` | Resume a previous session |

### Session Config
| Option | Type | Description |
|--------|------|-------------|
| `model` | string | LLM model to use |
| `agent` | string | Agent identifier |
| `systemMessage` | object | System prompt configuration |
| `allowedTools` / `excludedTools` | string[] | Tool visibility control |
| `workingDirectory` | string | Working directory for file operations |
| `env` | map | Environment variables |
| `skills` | object[] | Preloaded skill content |
| `mcpServers` | object[] | MCP server configurations |
| `sessionFs` | object | Session-scoped filesystem config |
| `idleTimeout` | number | Auto-cleanup timeout (ms) |

## Base SDKs (4 languages)

### Node.js / TypeScript
```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ cliPath: "/path/to/copilot" });
await client.start();
const session = await client.createSession({ model: "gpt-5" });
session.on("assistant.message", (e) => console.log(e.data.content));
await session.send("Hello!");
session.destroy();
await client.stop();
```

### Python
```python
from copilot import CopilotClient

async with CopilotClient() as client:
    async with await client.create_session(model="gpt-5") as session:
        session.on(on_event)
        await session.send("Hello!")
```

### Go
```go
client, _ := copilot.NewClient(copilot.ClientOptions{CLIPath: cliPath})
defer client.Stop()
session, _ := client.CreateSession(copilot.SessionConfig{Model: "gpt-5"})
defer session.Disconnect()
result, _ := session.SendAndWait("Hello!")
```

### .NET / C#
```csharp
using var client = new CopilotClient(new() { CliPath = cliPath });
await client.StartAsync();
var session = await client.CreateSessionAsync(new() { Model = "gpt-5" });
session.OnEvent += (s, e) => Console.WriteLine(e.Data);
await session.SendAsync("Hello!");
```

## Additional SDKs (36 languages)

| Language | Entry Point | Key Types |
|----------|-------------|-----------|
| **Java** | `CopilotClient`, `CopilotSession` | `Types.SessionEvent`, `SessionConfig` |
| **Rust** | `CopilotClient`, `Session` | `SessionEvent`, `SessionConfig` |
| **Ruby** | `Copilot::Client`, `Copilot::Session` | `Types::SessionEvent` |
| **PHP** | `CopilotClient`, `CopilotSession` | `Types\SessionEvent` |
| **Kotlin** | `CopilotClient`, `CopilotSession` | `Types.SessionEvent` |
| **Dart** | `CopilotClient`, `CopilotSession` | `SessionEvent`, `SessionConfig` |
| **Lua** | `copilot.client`, `copilot.session` | `types.SessionEvent` |
| **Swift** | `CopilotClient`, `CopilotSession` | `SessionEvent`, `SessionConfig` |
| **C++** | `copilot::Client`, `copilot::Session` | `SessionEvent` |
| **C** | `copilot_client_t`, `copilot_session_t` | `copilot_session_event_t` |
| **Scala** | `CopilotClient`, `CopilotSession` | `Types.SessionEvent` |
| **R** | `CopilotClient`, `CopilotSession` | `SessionEvent` (R6 class) |
| **Perl** | `GitHub::Copilot::Client` | `Types::SessionEvent` |
| **Elixir** | `Copilot.Client`, `Copilot.Session` | `%{type, data, ...}` map |
| **Shell** | `copilot_start`, `copilot_send` | JSON via `jq` |
| **Haskell** | `Copilot.Client`, `Copilot.Session` | `SessionEvent` record |
| **Clojure** | `copilot.client`, `copilot.session` | map with `:type`, `:data` |
| **MATLAB** | `copilot.CopilotClient` | `copilot.CopilotSession` |
| **Delphi** | `TCopilotClient`, `TCopilotSession` | `TSessionEvent` record |
| **Ada** | `Copilot.Client`, `Copilot.Session` | `Session_Event` record |
| **V** | `copilot.Client`, `copilot.Session` | `SessionEvent` struct |
| **Crystal** | `CopilotSDK::Client` | `SessionEvent` class |
| **OCaml** | `Copilot.Client`, `Copilot.Session` | `session_event` record |
| **D** | `CopilotClient`, `CopilotSession` | `SessionEvent` struct |
| **COBOL** | `COPILOT-CLIENT` | `SESSION-EVENT` record |
| **Erlang** | `copilot_client`, `copilot_session` | `#session_event{}` record |
| **Groovy** | `CopilotClient`, `CopilotSession` | `Types.SessionEvent` |
| **Nim** | `CopilotClient`, `CopilotSession` | `SessionEvent` object |
| **Tcl** | `copilot::client`, `copilot::session` | dict with `type`, `data` |
| **Visual Basic** | `CopilotClient`, `CopilotSession` | `SessionEvent` class |
| **Fortran** | `copilot_client`, `copilot_session` | `session_event` type |
| **Objective-C** | `CPCopilotClient`, `CPCopilotSession` | `CPSessionEvent` |
| **F#** | `CopilotClient`, `CopilotSession` | `SessionEvent` DU |
| **Julia** | `CopilotClient`, `CopilotSession` | `SessionEvent` struct |
| **Zig** | `CopilotClient`, `Session` | `SessionEvent` struct |
| **Solidity** | Wraps Node.js SDK | `SessionEvent` (TS) |

See each SDK's README in the repo for detailed API documentation and examples.
