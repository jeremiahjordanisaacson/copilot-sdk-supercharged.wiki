# Session Lifecycle

## Overview

Sessions are the primary unit of conversation with the Copilot agent. Each session maintains its own context, message history, and state.

## Lifecycle States

```
[Not Created] → create() → [Active] → destroy() → [Destroyed]
                               ↓            ↑
                          suspend() → [Suspended] → resume()
                               ↓
                          idle timeout → [Destroyed]
```

## Creating a Session

```typescript
const session = await client.createSession({
  model: "gpt-5",
  workingDirectory: "/path/to/project",
  systemMessage: {
    mode: "append",
    content: "You are a helpful coding assistant."
  }
});
```

### Session Config Options

| Option | Description |
|--------|-------------|
| `model` | LLM model identifier |
| `agent` | Agent to use (default: main agent) |
| `systemMessage` | System prompt config (`append`, `replace`, `customize`) |
| `workingDirectory` | CWD for file operations |
| `env` | Environment variables map |
| `allowedTools` | Whitelist of tools |
| `excludedTools` | Blacklist of tools |
| `skills` | Pre-loaded skill content |
| `mcpServers` | MCP server configurations |
| `sessionFs` | Session-scoped filesystem |
| `idleTimeout` | Auto-destroy timeout (ms) |

## Sending Messages

### Fire and Subscribe
```typescript
session.on("assistant.message", (event) => {
  console.log(event.data.content);
});
session.on("session.idle", () => {
  console.log("Agent finished");
});
await session.send("Explain this codebase");
```

### Send and Wait
```typescript
const response = await session.sendAndWait("What is 2+2?");
console.log(response.data.content); // "4"
```

### Multi-turn Conversations
```typescript
await session.sendAndWait("Remember: my name is Alice");
const reply = await session.sendAndWait("What's my name?");
// reply.data.content contains "Alice"
```

## Streaming Events

Events arrive in order during a turn:

1. `assistant.turn_start` — Agent begins processing
2. `assistant.message_start` — Message stream begins
3. `assistant.message_delta` (repeated) — Streaming chunks
4. `assistant.message` — Complete message
5. `assistant.turn_end` — Turn complete
6. `session.idle` — Agent is idle, ready for next message

### Reasoning Events (if model supports it)
- `assistant.reasoning` — Complete reasoning
- `assistant.reasoning_delta` — Streaming reasoning chunks

## Suspending and Resuming

```typescript
// Suspend a session (preserves state to disk)
const sessionId = session.getSessionId();
await session.destroy();

// Later: resume the session
const resumed = await client.createSession({
  resumeSessionId: sessionId,
});
// Conversation context is restored
```

## Session Management

### List Sessions
```typescript
const sessions = await client.listSessions();
```

### Get Metadata
```typescript
const meta = await session.getMetadata();
// { sessionId, model, createdAt, ... }
```

### Delete Session
```typescript
await client.deleteSession(sessionId);
```

## Foreground Sessions

Foreground sessions are designed for interactive use — they keep the CLI process in the foreground:

```typescript
const session = await client.createForegroundSession({
  model: "gpt-5",
});
```

## Idle Timeout

Sessions can be configured to auto-destroy after a period of inactivity:

```typescript
const session = await client.createSession({
  idleTimeout: 300000, // 5 minutes
});
```

When the timeout fires, the session emits `session.idle` followed by cleanup.

## Session Filesystem (SessionFs)

SessionFs provides a session-scoped virtual filesystem with 10 I/O operations:

| Operation | Description |
|-----------|-------------|
| `readFile(path)` | Read file contents |
| `writeFile(path, content)` | Write file |
| `appendFile(path, content)` | Append to file |
| `exists(path)` | Check if path exists |
| `stat(path)` | Get file metadata |
| `readdir(path)` | List directory |
| `readdirWithTypes(path)` | List directory with types |
| `mkdir(path)` | Create directory |
| `rename(src, dest)` | Rename/move |
| `delete(path)` | Delete file/directory |

```typescript
const session = await client.createSession({
  sessionFs: {
    initialCwd: "/workspace",
  },
});
```
