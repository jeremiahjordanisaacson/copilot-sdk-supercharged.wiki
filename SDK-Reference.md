# SDK Reference by Language

Every SDK exposes the same model: a **client** that owns the connection to the Copilot runtime, and **sessions** that hold conversations. Names follow each language's conventions. This page is a map; each SDK's README in the repo is the full API reference.

There are two API families in v3.1.1:

- **Core SDKs (Node.js, Python, Go, .NET)** follow Microsoft Copilot SDK 2.0: an explicit client mode, runtime connection objects, and grouped options.
- **36 additional SDKs** keep their existing flat options and translate them to the SDK protocol 4 payload internally. Their client mode is optional and defaults to `coding-agent`.

## Core SDKs

### Client

| Operation | Node.js | Python | Go | .NET |
|-----------|---------|--------|----|------|
| Start | `start` | `start` | `Start` | `StartAsync` |
| Stop | `stop` | `stop` | `Stop` | `StopAsync` |
| Force stop | `forceStop` | `force_stop` | `ForceStop` | `ForceStopAsync` |
| Create a session | `createSession` | `create_session` | `CreateSession` | `CreateSessionAsync` |
| Resume a session | `resumeSession` | `resume_session` | `ResumeSession` | `ResumeSessionAsync` |
| List sessions | `listSessions` | `list_sessions` | `ListSessions` | `ListSessionsAsync` |
| Delete a session | `deleteSession` | `delete_session` | `DeleteSession` | `DeleteSessionAsync` |
| Session metadata | `getSessionMetadata` | `get_session_metadata` | `GetSessionMetadata` | `GetSessionMetadataAsync` |
| Last session ID | `getLastSessionId` | `get_last_session_id` | `GetLastSessionID` | `GetLastSessionIdAsync` |
| Ping | `ping` | `ping` | `Ping` | `PingAsync` |
| Runtime status | `getStatus` | `get_status` | `GetStatus` | `GetStatusAsync` |
| Auth status | `getAuthStatus` | `get_auth_status` | `GetAuthStatus` | `GetAuthStatusAsync` |
| List models | `listModels` | `list_models` | `ListModels` | `ListModelsAsync` |

Generated RPC namespaces are available as `client.rpc` and `session.rpc` (Node.js and Python), `client.RPC` (Go), and `client.Rpc` (.NET). The server-scoped RPCs added in v3.1.0 live there, for example `client.rpc.mcp.secrets.save(...)` in Node.js.

### Session

| Operation | Node.js | Python | Go | .NET |
|-----------|---------|--------|----|------|
| Send | `send` | `send` | `Send` | `SendAsync` |
| Send and wait | `sendAndWait` | `send_and_wait` | `SendAndWait` | `SendAndWaitAsync` |
| Subscribe to events | `on` | `on` | `On` | `On<T>` |
| Event history | `getEvents` | `get_events` | `GetEvents` | `GetEventsAsync` |
| Abort the current turn | `abort` | `abort` | `Abort` | `AbortAsync` |
| Switch model | `setModel` | `set_model` | `SetModel` | `SetModelAsync` |
| Disconnect | `disconnect` | `disconnect` | `Disconnect` | `DisposeAsync` |

`disconnect` releases the session but keeps its data on disk so you can resume it. `deleteSession` removes it permanently.

### Client options

| Option | Purpose |
|--------|---------|
| `mode` | Required. `"coding-agent"` (CLI-like tools and defaults) or `"empty"` (enable each capability explicitly) |
| `runtime` | How to reach the runtime: `RuntimeConnection.forInProcess()` (the default), `forSpawnedStdio()`, `forSpawnedTcp()`, `forTcp(host, port)`, or `forDefault()` |
| `observability` | `logLevel`, `telemetry`, `onGetTraceContext` |
| `github` | `token`, `useLoggedInUser`, `onTelemetry` |
| `models` | `onListModels`, `requestHandler` |
| `plugins`, `extensions`, `installations` | Built-in plugin directories, the extension launch provider, the installation confirmation handler |
| `sessionFs`, `network`, `entra`, `clientInfo` | Stay at the root |

Owned runtime connections also take `baseDirectory` and `sessionIdleTimeoutSeconds`. Only spawned connections take `path`, `args`, `env`, and `workingDirectory`. Names above are Node.js; Python uses `snake_case` keyword arguments and Go and .NET use `PascalCase` fields.

### Session options

`model`, `workingDirectory`, `systemMessage`, `clientName`, `configDirectory`, and `enableConfigDiscovery` stay at the root. Everything else is grouped:

| Group | Examples |
|-------|----------|
| `inference` | `reasoningEffort`, `providers`, `models`, `defaultProvider`, `enableCitations` |
| `tools` | `definitions`, `availableTools`, `excludedTools`, `search` |
| `permissions` | `onRequest`, `mode`, `sandbox` |
| `interaction` | `onUserInputRequest`, `onElicitationRequest`, `onShellAuthenticationRequest`, `commands`, `askUserVariant` |
| `events` | `streaming`, `includeSubAgentStreamingEvents`, `onEvent` |
| `agents` | `definitions`, `default`, `selected`, `directories` |
| `skills` | `directories`, `disabledSkills`, `provider`, `enabled` |
| `mcp` | `servers`, `disabledServers`, `onAuthRequest`, `oauthTokenStorage` |
| `github` | `token`, `tokenProvider`, `capi`, `mcp` |
| `filesystem` | `additionalDirectories`, `trackFileChanges`, `trustWorkingDirectory` (create only) |
| `execution` | `limits`, `autopilot` |
| `instructions` | `directories`, `skipCustomInstructions` |
| `hooks` | `handlers`, `directories`, `enableRepositoryHooks` |
| `git` | `coauthorEnabled`, `enableHostGitOperations` |
| `state` | `infiniteSessions`, `memory`, `createSessionFsProvider` |
| `plugins`, `canvases`, `extensions`, `experiments`, `policy` | Plugin directories, canvases, extension identity, feature flags, managed policy |

`sessionId`, `name`, and `cloud` are create-only. Resume adds `continuePendingWork`, `allowTranscriptRecovery`, and `suppressResumeEvent`. The [v2 breaking changes guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md) maps every old flat option to its group.

### Example (Node.js)

```typescript
import { approveAll, CopilotClient, RuntimeConnection } from "copilot-sdk-supercharged";

const client = new CopilotClient({
    mode: "coding-agent",
    runtime: RuntimeConnection.forSpawnedStdio(), // omit to host the runtime in-process
    observability: { logLevel: "debug" },
    github: { token: process.env.COPILOT_GITHUB_TOKEN },
});

const session = await client.createSession({
    model: "gpt-5",
    permissions: { onRequest: approveAll },
    inference: { reasoningEffort: "medium" },
    events: { streaming: true },
});

session.on("assistant.message", (event) => console.log(event.data.content));
await session.sendAndWait({ prompt: "Hello!" });

await session.disconnect();
await client.stop();
```

### Python

```python
from copilot import CopilotClient
from copilot.session import PermissionHandler

async with CopilotClient(mode="coding-agent") as client:
    async with await client.create_session(
        model="gpt-5",
        permissions={"on_request": PermissionHandler.approve_all},
        inference={"reasoning_effort": "medium"},
        events={"streaming": True},
    ) as session:
        response = await session.send_and_wait("Hello!")
```

### Go

```go
client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
if err := client.Start(ctx); err != nil {
	log.Fatal(err)
}
defer client.Stop()

session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
	Model:       "gpt-5",
	Permissions: copilot.SessionPermissionOptions{OnRequest: copilot.PermissionHandler.ApproveAll},
	Events:      copilot.SessionEventOptions{Streaming: copilot.Bool(true)},
})
if err != nil {
	log.Fatal(err)
}
defer session.Disconnect()

response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Hello!"})
```

### .NET

```csharp
using Microsoft.Copilot;

await using var client = new CopilotClient(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent });
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "gpt-5",
    Permissions = new SessionPermissionOptions { OnRequest = PermissionHandler.ApproveAll },
    Events = new SessionEventOptions { Streaming = true },
});
var response = await session.SendAndWaitAsync(new MessageOptions { Prompt = "Hello!" });
Console.WriteLine(response?.Data.Content);
```

## Additional SDKs (36 languages)

Every additional SDK implements the same 13 RPC methods (`session.create`, `session.resume`, `session.delete`, `session.list`, `session.getLastId`, `session.getMetadata`, `session.getForeground`, `session.setForeground`, `sessionFs.setProvider`, `models.list`, `ping`, `status.get`, `auth.getStatus`) and the 87 features checked by [`scripts/verify-sdk-coverage.mjs`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scripts/verify-sdk-coverage.mjs), which CI runs on every pull request and push to main. Session options stay flat (for example Java's `new SessionConfig().model("gpt-5").streaming(true).mcpServers(...)`), and the SDK converts them into the grouped protocol 4 payload before `session.create` and `session.resume`.

| Language | Client entry point | Send and wait |
|----------|--------------------|---------------|
| **Ada** | `Copilot.Client.Create` | `Send_And_Wait` |
| **C** | `copilot_client_create` | `copilot_session_send_and_wait` |
| **C++** | `copilot::CopilotClient` | `sendAndWait` |
| **Clojure** | `copilot.client/create-client` | `copilot.session/send-and-wait!` |
| **COBOL** | `CALL "COPILOT-CLIENT-INIT"` | `CALL "COPILOT-SESSION"` with send options |
| **Crystal** | `CopilotSDK::CopilotClient` | `send_and_wait` |
| **D** | `copilot.CopilotClient` | `sendAndWait` |
| **Dart** | `CopilotClient` (`copilot_sdk_supercharged`) | `sendAndWait` |
| **Delphi** | `TCopilotClient` (unit `Copilot.Client`) | `SendAndWait` |
| **Elixir** | `Copilot.Client.start_link` | `Copilot.Session.send_and_wait` |
| **Erlang** | `copilot_client:start_link` | `copilot_session:send_and_wait` |
| **F#** | `CopilotClient.create` | `SendAndWaitAsync` |
| **Fortran** | `copilot_client_create` (`copilot_client_module`) | `session%send_and_wait` |
| **Groovy** | `com.github.copilot.CopilotClient` | `sendAndWait` |
| **Haskell** | `newCopilotClient` (`Copilot.Client`) | `sendAndWait` |
| **Java** | `com.github.copilot.CopilotClient` | `sendAndWait` |
| **Julia** | `CopilotClient` (`CopilotSDK`) | `send_and_wait` |
| **Kotlin** | `com.github.copilot.CopilotClient` | `sendAndWait` |
| **Lua** | `require("copilot.client").new` | `send_and_wait` |
| **MATLAB** | `copilot.CopilotClient` | `sendAndWait` |
| **Nim** | `newCopilotClient` (`copilot_sdk`) | `sendAndWait` |
| **Objective-C** | `CPCopilotClient` | `sendAndWait:timeout:completion:` |
| **OCaml** | `Copilot_sdk.Client.create` | `Session.send_and_wait` |
| **Perl** | `GitHub::Copilot::Client` | `send_and_wait` |
| **PHP** | `GitHub\Copilot\CopilotClient` | `sendAndWait` |
| **R** | `CopilotClient$new()` (`copilot.sdk.supercharged`) | `send_and_wait` |
| **Ruby** | `Copilot::CopilotClient` | `send_and_wait` |
| **Rust** | `copilot_sdk::CopilotClient` | `send_and_wait` |
| **Scala** | `com.github.copilot.CopilotClient` | `sendAndWait` |
| **Shell / Bash** | `copilot_client_start` | `copilot_session_send_and_wait` |
| **Solidity** | `CopilotSolidityClient` (wraps the Node.js SDK) | `auditContract` and other helpers |
| **Swift** | `CopilotClient` (module `CopilotSDK`) | `sendAndWait` |
| **Tcl** | `::copilot::client::new` | `::copilot::client::send_and_wait` |
| **V** | `copilot.new_client` | `send_and_wait` |
| **Visual Basic** | `GitHub.Copilot.SDK.CopilotClient` | `SendAndWaitAsync` |
| **Zig** | `copilot.CopilotClient.init` | `sendAndWait` |

Java and Rust are fork-owned SDKs with their own APIs (for example `SessionConfig` and `MessageOptions`). Use the repo's [Java README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) and [Rust README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md), not upstream Microsoft Java or Rust examples.

See [Quick Start: All 40 Languages](Quick-Start-All-Languages) for a runnable example in each language.
