# Session Lifecycle

## Overview

A session is one conversation with the Copilot agent. It holds the conversation history, tool state, and planning context. The runtime saves a session to disk once it handles its first message, so you can resume it later by ID, from the same client or a different one.

Examples on this page use the Node.js SDK (v3.x grouped options). Python, Go, and .NET use the same names in their own casing; see [SDK Reference](SDK-Reference). The 36 additional SDKs use flat options and their own method names (many still call `disconnect` "destroy").

## Lifecycle

```
createSession() → Active → send() / sendAndWait() → events → session.idle
                    ↓
              disconnect() → saved on disk → resumeSession(id) → Active
                    ↓
         client.deleteSession(id) → permanently removed
```

| State | What happens |
|-------|--------------|
| **Create** | `createSession(options)` returns a session with a `sessionId` (yours or a generated one) |
| **Active** | You send prompts; the agent streams events, calls tools, and asks for permissions |
| **Disconnected** | `disconnect()` releases in-memory resources; the data stays on disk |
| **Resumed** | `resumeSession(sessionId, options)` loads the saved state |
| **Deleted** | `deleteSession(sessionId)` removes everything, including files on disk; it can't be resumed |

## Creating a session

```typescript
import { approveAll, CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });

const session = await client.createSession({
    sessionId: "user-123-task-456", // optional; generated when omitted
    model: "gpt-5",
    workingDirectory: "/path/to/project",
    systemMessage: {
        content: "Always check for security vulnerabilities.",
    },
    permissions: { onRequest: approveAll },
    events: { streaming: true },
});
```

`systemMessage.content` is appended to the default prompt. Use `mode: "replace"` or `mode: "customize"` to change more of it.

### Common session options (core SDKs)

| Option | Description |
|--------|-------------|
| `model` | Model to use, such as `"gpt-5"` or `"auto"` |
| `sessionId`, `name` | Custom ID and name (create only) |
| `workingDirectory` | Directory for tool operations |
| `systemMessage` | System prompt configuration (append by default, or `replace`, `customize`) |
| `permissions.onRequest` | Permission handler; when omitted, requests stay pending for your app to resolve |
| `events.streaming`, `events.onEvent` | Delta events, and a handler registered before the session starts |
| `tools.definitions`, `tools.availableTools`, `tools.excludedTools` | Custom tools and tool filtering |
| `skills.directories`, `skills.disabledSkills` | Skill loading |
| `mcp.servers` | MCP server configurations |
| `agents.definitions` | Custom agents |
| `hooks.handlers` | Session hooks |
| `state.infiniteSessions` | Automatic context compaction (on by default) |
| `execution.limits` | Per-session AI credit budget |

The additional SDKs use flat names such as `model`, `streaming`, `tools`, `skillDirectories`, and `mcpServers` (casing varies by language).

## Sending messages

### Subscribe, then send

```typescript
session.on("assistant.message", (event) => {
    console.log(event.data.content);
});
session.on("session.idle", () => {
    console.log("Agent finished");
});

await session.send({ prompt: "Explain this codebase" });
```

`send` returns the message ID as soon as the message is queued. `session.on(handler)` with no event type subscribes to every event and returns an unsubscribe function.

### Send and wait

```typescript
const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
console.log(response?.data.content); // "4"
```

`sendAndWait` resolves with the final assistant message, or `undefined` if there was none. It accepts an optional timeout in milliseconds.

### Multi-turn conversations

```typescript
await session.sendAndWait({ prompt: "Remember: my name is Alice" });
const reply = await session.sendAndWait({ prompt: "What's my name?" });
// reply?.data.content mentions "Alice"
```

### Other session methods

- `abort()` stops the message currently being processed.
- `getEvents()` returns the session's events.
- `setModel(model)` switches the session's model.

## Events during a turn

A typical turn emits events in this order:

```
assistant.turn_start          Turn begins
├── assistant.intent          What the agent plans to do (ephemeral)
├── assistant.reasoning_delta Streaming thinking chunks (ephemeral, repeated)
├── assistant.reasoning       Complete thinking block
├── assistant.message_delta   Streaming response chunks (ephemeral, repeated)
├── assistant.message         Complete response (may include tool requests)
├── assistant.usage           Token usage for the model call (ephemeral)
├── [If tools were requested:]
│   ├── tool.execution_start      Tool call announced (not yet approved)
│   ├── permission.requested      Approval needed
│   ├── permission.completed      Approval result
│   ├── tool.shell_output         Live shell output (ephemeral, repeated)
│   ├── tool.execution_progress   Progress updates (ephemeral)
│   └── tool.execution_complete   Tool finished
assistant.turn_end            Turn complete
session.idle                  Ready for the next message (ephemeral)
```

Delta events arrive only when `events.streaming` is `true`. See [Streaming Events](Streaming-Events) and [Event Envelope Schema](Event-Envelope-Schema).

## Disconnecting, resuming, and deleting

```typescript
// Release in-memory resources; the session stays on disk
await session.disconnect();

// Later, from this client or another one
const resumed = await client.resumeSession("user-123-task-456", {});
await resumed.sendAndWait({ prompt: "What did we discuss earlier?" });

// Permanently remove the session and its files
await client.deleteSession("user-123-task-456");
```

Each core SDK also has an automatic cleanup pattern: `await using` in TypeScript, `async with` in Python, `await using` (`IAsyncDisposable`) in C#, and `defer session.Disconnect()` in Go.

On resume, supply again anything that isn't persisted: callbacks (permission, tool, and token handlers), BYOK provider connections after a runtime restart, and skill providers. Resume options also include `continuePendingWork`, `allowTranscriptRecovery`, and `suppressResumeEvent`. See [Session Persistence](Session-Persistence).

## Listing sessions and metadata

```typescript
const sessions = await client.listSessions();
for (const s of sessions) {
    console.log(`${s.sessionId} (started ${s.startTime.toISOString()})`);
}

const repoSessions = await client.listSessions({ repository: "owner/repo" });
const metadata = await client.getSessionMetadata("user-123-task-456");
const lastId = await client.getLastSessionId();
```

## Foreground session (TUI and server mode)

When the client connects to a runtime running in TUI and server mode, `getForegroundSessionId()` returns the session shown in the terminal UI, and `setForegroundSessionId(id)` asks the UI to switch. Subscribe with `client.onLifecycle(...)` to `session.created`, `session.deleted`, `session.updated`, `session.foreground`, and `session.background` events.

## Idle timeout

Sessions have no idle timeout by default. To clean them up automatically, set `sessionIdleTimeoutSeconds` on an owned runtime connection:

```typescript
import { CopilotClient, RuntimeConnection } from "copilot-sdk-supercharged";

const client = new CopilotClient({
    mode: "coding-agent",
    runtime: RuntimeConnection.forDefault({ sessionIdleTimeoutSeconds: 30 * 60 }),
});
```

Set it to `0` or leave it out to disable cleanup. Sessions with active work are never cleaned up for idleness. When attached to an existing runtime with `RuntimeConnection.forTcp`, the server's own timeout applies. The additional SDKs expose a client option with the same meaning (for example `sessionIdleTimeoutSeconds` in Java).

## Infinite sessions

Infinite sessions are on by default. They manage the context window with background compaction (`session.compaction_start` and `session.compaction_complete` events) and keep a workspace for the session:

```typescript
const session = await client.createSession({
    model: "gpt-5",
    state: {
        infiniteSessions: {
            enabled: true,
            backgroundCompactionThreshold: 0.8, // start compacting at 80% context usage
            bufferExhaustionThreshold: 0.95, // block at 95% until compaction completes
        },
    },
});

console.log(session.workspacePath); // ~/.copilot/session-state/{sessionId}/
```

Disable them with `state: { infiniteSessions: { enabled: false } }`.

## Session filesystem (SessionFs)

A SessionFs provider stores session state in your own storage instead of the runtime's local disk. Configure it on the client and create a provider per session:

```typescript
const client = new CopilotClient({
    mode: "coding-agent",
    sessionFs: {
        initialCwd: "/workspace",
        sessionStatePath: "/session-state",
        conventions: "posix",
    },
});

const session = await client.createSession({
    model: "gpt-5",
    state: {
        createSessionFsProvider: (session) => new MyStorageProvider(session.sessionId),
    },
});
```

A provider implements `readFile`, `writeFile`, `appendFile`, `exists`, `stat`, `mkdir`, `readdir`, `readdirWithTypes`, `rm`, and `rename`. Binary operations (`readFileBytes`, `writeFileBytes`) are optional; declare `capabilities.binary: true` when you provide them.

## Session management (experimental)

Root sessions can discover, message, and close other local sessions through `session.rpc.management`; among the core SDKs, only Node.js can also create them. It is experimental and off by default. See [Session management](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/session-management.md).
