# Error Handling

## Startup errors

`client.start()` fails when the SDK can't load, start, or reach the runtime. Common causes:

- **No runtime.** The core SDKs need a native runtime that matches the platform: the Node.js platform package, the .NET build download, Python's runtime download, or Go's bundler. The 36 additional SDKs need Copilot CLI 1.0.113 or newer on `PATH`, or `COPILOT_CLI_PATH`.
- **Old runtime.** v3.x speaks SDK protocol 4, which needs Copilot CLI 1.0.113 or newer. The core SDKs refuse an older runtime at startup with an `SDK protocol version mismatch` error. Upgrade the SDK and runtime together.
- **Unreachable server.** With `RuntimeConnection.forTcp(host, port)`, check the host, the port, and the connection token.

**Node.js:**
```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
try {
    await client.start();
} catch (error) {
    console.error("Copilot runtime failed to start:", error instanceof Error ? error.message : error);
    process.exit(1);
}
```

**Python:**
```python
from copilot import CopilotClient

client = CopilotClient(mode="coding-agent")
try:
    await client.start()
except Exception as error:
    print(f"Copilot runtime failed to start: {error}")
    raise
```

**Go:**
```go
// NewClient panics if Mode isn't ModeCodingAgent or ModeEmpty; Start returns startup errors.
client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
if err := client.Start(ctx); err != nil {
    log.Fatalf("Copilot runtime failed to start: %v", err)
}
defer client.Stop()
```

## Session errors

Failures during a turn arrive as `session.error` events. `errorType` gives the category, for example `authentication`, `authorization`, `policy`, `quota`, `rate_limit`, `context_limit`, `query`, or `session_limits`. The optional `errorCode` gives detail.

```typescript
session.on("session.error", (event) => {
    const { errorType, errorCode, statusCode, message } = event.data;
    console.error(`Session error [${errorType}${errorCode ? `/${errorCode}` : ""}] ${message}`);
    if (statusCode) console.error(`HTTP status: ${statusCode}`);
});
```

| `errorCode` | Meaning |
|-------------|---------|
| `rate_limited`, `user_model_rate_limited`, `user_global_rate_limited`, `user_weekly_rate_limited`, `integration_rate_limited` | Rate limits (`errorType: "rate_limit"`). See [Rate Limiting](Rate-Limiting). |
| `no_account` | `errorType: "authentication"`. The session has no account, or no credential resolves for it, so no request was sent. |
| `ai_credit_soft_cap_exhausted` | `errorType: "session_limits"`. The session used up its AI Credits limit (`execution.limits`). |
| `misalignment_policy_violation`, `cyber_policy` | A policy blocked the request. |

Error codes are open strings and may be absent, so handle values you don't recognize. A code alone doesn't decide whether to retry. Other useful fields: `providerErrorCode` (the provider's own code, including BYOK providers), `remediation` (a recovery action when the runtime knows one), and `providerCallId` and `serviceRequestId` for support requests.

When the error belongs to a `sendAndWait` call, the call rejects with an `Error` whose message is the error message and whose `data` property holds these fields.

## Tool errors

If a custom tool handler throws, the call fails and the model sees only `Tool execution failed`. The runtime logs the thrown message but never sends it to the model, because exceptions can contain secrets. When the model should know what went wrong, return a failure result instead:

```typescript
import { defineTool } from "copilot-sdk-supercharged";
import { z } from "zod";

const lookupIssue = defineTool("lookup_issue", {
    description: "Fetch issue details from our tracker",
    parameters: z.object({ id: z.string() }),
    handler: async ({ id }) => {
        const issue = await findIssue(id);
        if (!issue) {
            return {
                textResultForLlm: `Issue ${id} was not found. Check the identifier and try again.`,
                resultType: "failure",
            };
        }
        return issue;
    },
});
```

## RPC errors

JSON-RPC errors use the standard codes: `-32600` invalid request, `-32601` method not found, `-32602` invalid params, and `-32603` internal error. A common case is calling an API that the runtime doesn't implement yet. For example, the v3.1.0 MCP secret store and extension approval APIs need Copilot CLI 1.0.116 or newer, and older runtimes reject them as unknown methods:

```typescript
try {
    await client.rpc.mcp.secrets.save({ secretId: "github-mcp-token", value: token });
} catch (error) {
    if ((error as { code?: number }).code === -32601) {
        console.error("This runtime doesn't support the MCP secret store. Upgrade to Copilot CLI 1.0.116 or newer.");
    } else {
        throw error;
    }
}
```

Each core SDK exposes the code on its error type:

| SDK | Error type | Code |
|-----|------------|------|
| Node.js | The thrown error | `error.code` |
| Python | `copilot.JsonRpcError` | `error.code`, plus `message` and `data` |
| Go | `*copilot.RPCError` (use `errors.As`) | `Code`, plus `Message` and `Data` |
| .NET | `RemoteRpcException` | `ErrorCode`, plus `ErrorData` |

In .NET, remote RPC errors propagate as `RemoteRpcException`, and connection failures stay `IOException`:

```csharp
try
{
    await session.SendAsync(new MessageOptions { Prompt = "Hello" });
}
catch (RemoteRpcException remote)
{
    Console.Error.WriteLine($"RPC error {remote.ErrorCode}: {remote.Message}");
}
catch (IOException ex)
{
    Console.Error.WriteLine($"Communication error: {ex.Message}");
}
```

The error `data` can hold sensitive server details, so don't log it indiscriminately.

## Timeouts

`sendAndWait` waits 60 seconds by default and then throws, but the agent keeps working. Before you retry, call `session.abort()` so the same prompt doesn't run twice:

```typescript
try {
    return await session.sendAndWait({ prompt }, 120_000);
} catch (error) {
    await session.abort(); // stop the run that is still in progress
    throw error;
}
```

In Go, `SendAndWait` uses the context deadline, or 60 seconds when the context has none; it also stops waiting without stopping the agent.

## Retry strategies

### Exponential backoff

```typescript
import type { CopilotSession } from "copilot-sdk-supercharged";

async function sendWithRetry(session: CopilotSession, prompt: string, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            return await session.sendAndWait({ prompt });
        } catch (error) {
            if (i === maxRetries - 1) throw error;
            await session.abort(); // in case the failed attempt is still running
            const delay = Math.pow(2, i) * 1000;
            console.log(`Retry ${i + 1} in ${delay}ms...`);
            await new Promise((r) => setTimeout(r, delay));
        }
    }
}
```

Don't retry errors that won't go away on their own, such as `authentication` or `policy` errors.

### Circuit breaker

```typescript
class CircuitBreaker {
    private failures = 0;
    private lastFailure = 0;
    private readonly threshold = 5;
    private readonly resetMs = 60000;

    async call<T>(fn: () => Promise<T>): Promise<T> {
        if (this.failures >= this.threshold) {
            if (Date.now() - this.lastFailure < this.resetMs) {
                throw new Error("Circuit open: too many failures");
            }
            this.failures = 0; // reset after the cooldown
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

## Graceful shutdown

Clean up on exit. `disconnect()` releases a session and keeps its data so it can be resumed; `client.stop()` closes the remaining sessions, stops the runtime, and returns any cleanup errors:

```typescript
process.on("SIGINT", async () => {
    console.log("Shutting down...");
    for (const session of activeSessions) {
        await session.disconnect().catch(() => {});
    }
    const errors = await client.stop();
    if (errors.length > 0) console.error("Cleanup errors:", errors);
    process.exit(0);
});
```

If `stop()` takes too long, `client.forceStop()` stops without graceful cleanup. To log, track, or report errors from inside the session, use the `onErrorOccurred` hook; see [Hooks: Error Handling](Hooks-Error-Handling).
