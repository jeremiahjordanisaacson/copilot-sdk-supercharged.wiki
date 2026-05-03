# Performance Best Practices

## Connection Management

### Reuse Clients
Don't create a new client for every request. The client manages a CLI process — spawning is expensive.

```typescript
// ❌ Bad — spawns a new CLI process per request
async function handleRequest(message: string) {
  const client = new CopilotClient();
  await client.start();
  const session = await client.createSession({});
  const result = await session.sendAndWait(message);
  await client.stop();
  return result;
}

// ✅ Good — reuse the client
const client = new CopilotClient();
await client.start();

async function handleRequest(message: string) {
  const session = await client.createSession({});
  const result = await session.sendAndWait(message);
  session.destroy();
  return result;
}
```

### Session Pooling
For high-throughput scenarios, maintain a pool of sessions:

```typescript
const sessionPool: CopilotSession[] = [];

async function getSession() {
  if (sessionPool.length > 0) {
    return sessionPool.pop()!;
  }
  return await client.createSession({ model: "gpt-5" });
}

function releaseSession(session: CopilotSession) {
  sessionPool.push(session);
}
```

## Streaming vs. Batch

### Use Streaming for UX
Stream responses for interactive applications:

```typescript
session.on("assistant.message_delta", (e) => {
  process.stdout.write(e.data.content);
});
await session.send("Explain this code");
```

### Use SendAndWait for Automation
For scripts and pipelines, `sendAndWait` is simpler:

```typescript
const result = await session.sendAndWait("Fix the bug in main.ts");
console.log(result.data.content);
```

## Model Selection

| Model | Speed | Quality | Cost | Use Case |
|-------|-------|---------|------|----------|
| `gpt-5` | Medium | Highest | High | Complex reasoning, code generation |
| `gpt-5-mini` | Fast | Good | Low | Quick tasks, simple queries |
| `claude-sonnet-4` | Medium | High | Medium | Balanced performance |

## Memory Management

### Idle Timeouts
Set idle timeouts to avoid memory leaks from abandoned sessions:

```typescript
const session = await client.createSession({
  idleTimeout: 300000, // 5 minutes
});
```

### Explicit Cleanup
Always destroy sessions when done:

```typescript
try {
  const session = await client.createSession({});
  // ... use session ...
} finally {
  await session.destroy();
}
```

### Compaction
For long-running sessions, use compaction to manage context window:

```typescript
session.on("session.compaction_start", () => {
  console.log("Compacting context...");
});
session.on("session.compaction_complete", () => {
  console.log("Context compacted");
});
```

## Concurrency

### Multi-Client
Run multiple CLI instances for parallel workloads:

```typescript
const clients = await Promise.all(
  Array(4).fill(null).map(async () => {
    const c = new CopilotClient();
    await c.start();
    return c;
  })
);
```

### Multi-Session
A single client can manage multiple sessions:

```typescript
const sessions = await Promise.all([
  client.createSession({ model: "gpt-5" }),
  client.createSession({ model: "gpt-5" }),
  client.createSession({ model: "gpt-5" }),
]);
```
