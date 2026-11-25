# Performance Best Practices

## Connection management

### Reuse clients

Create one client per process and reuse it. Starting a client is expensive: the core SDKs load the native Copilot runtime into your process by default, and the 36 additional SDKs start a Copilot CLI child process. Either way, the client then performs a protocol handshake.

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

// Bad: starts and stops a client for every request
async function handleRequestSlow(message: string) {
    const client = new CopilotClient({ mode: "coding-agent" });
    await client.start();
    const session = await client.createSession({ model: "auto" });
    const result = await session.sendAndWait({ prompt: message });
    await client.stop();
    return result;
}

// Good: one client, a session per conversation
const client = new CopilotClient({ mode: "coding-agent" });
await client.start();

async function handleRequest(message: string) {
    const session = await client.createSession({ model: "auto" });
    try {
        return await session.sendAndWait({ prompt: message });
    } finally {
        await session.disconnect();
    }
}
```

In process, the native runtime library stays loaded until the application exits, and only one runtime version can be loaded per process. Clients in the same process share it.

### Reuse sessions per conversation

A session keeps its conversation history, so reuse a session only for the same user and conversation. Sharing a session across users mixes their context. To continue a conversation later, keep its ID and call `client.resumeSession(sessionId, options)` instead of replaying the history. See [Session Persistence](Session-Persistence).

## Streaming vs. waiting

### Stream for interactive UIs

Streaming is off by default. Turn it on with `events.streaming` and print the deltas as they arrive:

```typescript
const session = await client.createSession({
    model: "auto",
    events: { streaming: true },
});

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});
await session.send({ prompt: "Explain this code" });
```

The final `assistant.message` event is sent whether or not streaming is on.

### Wait for scripts and pipelines

For automation, `sendAndWait` is simpler. It waits 60 seconds by default; pass a longer timeout for long tasks:

```typescript
const result = await session.sendAndWait({ prompt: "Fix the bug in main.ts" }, 300_000);
console.log(result?.data.content);
```

## Model selection

Model availability changes over time, so pick models at runtime instead of hard-coding a list:

- `model: "auto"` lets Copilot route each request. With Auto, you can set a routing preference with `github.capi.autoTier`: `"efficiency"`, `"balance"`, or `"intelligence"` (the runtime must support Auto tiers).
- `client.listModels()` returns the models available to the current user, including which ones support reasoning effort.
- `inference.reasoningEffort` (`"low"`, `"medium"`, `"high"`, `"xhigh"`, or `"max"`) trades latency for deeper reasoning on models that support it.

```typescript
const session = await client.createSession({
    model: "auto",
    github: { capi: { autoTier: "efficiency" } },
});
```

## Memory and cleanup

### Idle timeouts

Idle cleanup is off by default. Set it once for the runtime the client owns, in seconds:

```typescript
import { CopilotClient, RuntimeConnection } from "copilot-sdk-supercharged";

const client = new CopilotClient({
    mode: "coding-agent",
    // forDefault keeps the deployment's in-process or stdio choice
    runtime: RuntimeConnection.forDefault({ sessionIdleTimeoutSeconds: 300 }),
});
```

For a standalone runtime server, pass `--session-idle-timeout <seconds>` to `copilot-runtime --server` instead.

### Explicit cleanup

Disconnect sessions when you're done with them. `disconnect()` frees the session but keeps its data on disk, so it can be resumed; `client.deleteSession(sessionId)` removes it.

```typescript
const session = await client.createSession({ model: "auto" });
try {
    // ... use the session ...
} finally {
    await session.disconnect();
}
```

In TypeScript 5.2 and later, `await using session = await client.createSession({ ... })` disconnects automatically at the end of the scope.

### Compaction

Infinite sessions are on by default: the runtime compacts context in the background and emits events you can surface in your UI:

```typescript
session.on("session.compaction_start", () => {
    console.log("Compacting context...");
});
session.on("session.compaction_complete", () => {
    console.log("Context compacted");
});
```

Tune the thresholds with `state.infiniteSessions` (for example `backgroundCompactionThreshold: 0.8` and `bufferExhaustionThreshold: 0.95`), or disable it with `state: { infiniteSessions: { enabled: false } }`.

## Concurrency

### Many sessions, one client

A single client can run many sessions at once:

```typescript
const sessions = await Promise.all([
    client.createSession({ model: "auto" }),
    client.createSession({ model: "auto" }),
    client.createSession({ model: "auto" }),
]);
```

### Separate runtimes

Clients in one process share the in-process runtime and its worker pool. When you need separate processes, for crash isolation or independent restarts, give each client a spawned connection:

```typescript
import { CopilotClient, RuntimeConnection } from "copilot-sdk-supercharged";

const clients = await Promise.all(
    Array.from({ length: 4 }, async () => {
        const c = new CopilotClient({
            mode: "coding-agent",
            runtime: RuntimeConnection.forSpawnedStdio(),
        });
        await c.start();
        return c;
    }),
);
```

To scale across machines, run standalone runtime servers and attach with `RuntimeConnection.forTcp(host, port)`. See [Scaling](Setup-Scaling) and [Backend Services](Setup-Backend-Services).
