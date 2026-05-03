# Error Handling

## Common Error Types

### Connection Errors

When the CLI process fails to start or the connection drops:

**Node.js:**
```typescript
try {
  await client.start();
} catch (e) {
  if (e.code === 'ENOENT') {
    console.error("CLI binary not found. Set cliPath or install the CLI.");
  } else if (e.code === 'ECONNREFUSED') {
    console.error("CLI server not responding. Check if port is available.");
  }
}
```

**Python:**
```python
try:
    await client.start()
except FileNotFoundError:
    print("CLI binary not found")
except ConnectionRefusedError:
    print("CLI server not responding")
```

**Go:**
```go
client, err := copilot.NewClient(opts)
if err != nil {
    log.Fatalf("Failed to create client: %v", err)
}
```

### Session Errors

Session-level errors are delivered as events:

```typescript
session.on("session.error", (event) => {
  console.error(`Session error: ${event.data.message}`);
  console.error(`Code: ${event.data.code}`);
});
```

Common session error codes:
| Code | Meaning |
|------|---------|
| `model_not_found` | Requested model doesn't exist or isn't available |
| `rate_limited` | Too many requests — back off and retry |
| `context_overflow` | Context window exceeded — enable compaction |
| `auth_required` | Authentication token expired or missing |
| `tool_error` | A tool invocation failed |

### Tool Errors

When a custom tool handler throws:

```typescript
const session = await client.createSession({
  tools: [{
    name: "risky_tool",
    description: "Might fail",
    parameters: { type: "object", properties: {} },
    handler: async () => {
      throw new Error("Something went wrong");
      // SDK catches this and returns a failure ToolResult to the agent
      // The agent sees the error and can retry or take alternative action
    }
  }]
});
```

### RPC Errors

JSON-RPC level errors (malformed requests, protocol issues):

```typescript
try {
  const result = await session.sendAndWait("Hello");
} catch (e) {
  if (e.code === -32600) console.error("Invalid request");
  if (e.code === -32601) console.error("Method not found");
  if (e.code === -32602) console.error("Invalid params");
  if (e.code === -32603) console.error("Internal error");
}
```

## Retry Strategies

### Exponential Backoff

```typescript
async function sendWithRetry(session, message, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await session.sendAndWait(message);
    } catch (e) {
      if (i === maxRetries - 1) throw e;
      const delay = Math.pow(2, i) * 1000;
      console.log(`Retry ${i + 1} in ${delay}ms...`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

### Circuit Breaker Pattern

```typescript
class CircuitBreaker {
  private failures = 0;
  private lastFailure = 0;
  private readonly threshold = 5;
  private readonly resetMs = 60000;

  async call<T>(fn: () => Promise<T>): Promise<T> {
    if (this.failures >= this.threshold) {
      if (Date.now() - this.lastFailure < this.resetMs) {
        throw new Error("Circuit open — too many failures");
      }
      this.failures = 0; // Reset after cooldown
    }
    try {
      const result = await fn();
      this.failures = 0;
      return result;
    } catch (e) {
      this.failures++;
      this.lastFailure = Date.now();
      throw e;
    }
  }
}
```

## Graceful Shutdown

Always clean up resources on process exit:

```typescript
process.on("SIGINT", async () => {
  console.log("Shutting down...");
  for (const session of activeSessions) {
    await session.destroy().catch(() => {});
  }
  await client.stop().catch(() => {});
  process.exit(0);
});
```
