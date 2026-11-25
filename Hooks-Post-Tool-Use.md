# Post-Tool Use Hook

The `onPostToolUse` hook is called **after** a tool executes **successfully**. Use it to:

* Transform or filter tool results
* Log tool execution for auditing
* Add context based on results
* Suppress results from the conversation

> [!NOTE]
> **Failure variant**: `onPostToolUse` only fires for successful tool executions. To observe **failed** tool calls, register `onPostToolUseFailure` (`on_post_tool_use_failure` in Python, `OnPostToolUseFailure` in Go/.NET; in Rust, handle the `postToolUseFailure` hook type in the callback you pass to `register_hooks_handler`). The handler receives the originating session, tool name and arguments, and an `error` string extracted from the failure result. It can return `{ additionalContext: string }` to inject guidance for the model. The same optional tool-call and tracing metadata described in [Hook metadata](Hooks#hook-metadata) is available on both success and failure hooks. Other outcomes can invoke neither hook; a pre-hook does not guarantee a matching post-hook.
> <a id="failure-variant"></a>

## Hook signature

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
type PostToolUseHandler = (
  input: PostToolUseHookInput,
  invocation: HookInvocation,
) => Promise<PostToolUseHookOutput | null | undefined>;
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
PostToolUseHandler = Callable[
    [PostToolUseHookInput, dict[str, str]],
    Awaitable[PostToolUseHookOutput | None]
]
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
type PostToolUseHandler func(
    input PostToolUseHookInput,
    invocation HookInvocation,
) (*PostToolUseHookOutput, error)
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
public delegate Task<PostToolUseHookOutput?> PostToolUseHandler(
    PostToolUseHookInput input,
    HookInvocation invocation);
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
// Pass a SessionHooks.HookHandler to new SessionHooks().onPostToolUse(...).
// Input and output are JSON-shaped maps; return null for no changes.
@FunctionalInterface
public interface HookHandler {
    Map<String, Object> handle(Map<String, Object> input, String sessionId) throws Exception;
}
```

</details>

> **40 languages supported.** See the [full SDK list](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged#available-sdks) with cookbooks for Objective-C, F#, Groovy, Julia, COBOL, OCaml, Zig, Nim, D, Erlang, Crystal, Tcl, Solidity, V, and 18 more.

## Input

| Field              | Type               | Description                            |
| ------------------ | ------------------ | -------------------------------------- |
| `timestamp`        | SDK timestamp type | When the hook was triggered            |
| `workingDirectory` | string             | Current working directory              |
| `sessionId`        | string             | Session reported by the hook input, not necessarily the callback owner's session |
| `toolCallId`       | string (optional)  | Original tool-call ID, unchanged by pre-hook argument modifications |
| `traceparent`      | string (optional)  | Existing W3C trace context |
| `tracestate`       | string (optional)  | Existing W3C vendor trace state |
| `toolName`         | string             | Name of the tool that was called       |
| `toolArgs`         | object             | Arguments that were passed to the tool |
| `toolResult`       | object             | Result returned by the tool            |

Tracing fields are exposed in TypeScript, Python, and Go, not .NET. Java and Rust
hooks receive the raw input map, so these fields appear there when the runtime sends them.
See [Hook metadata](Hooks#hook-metadata) for language-specific
accessors and compatibility with older runtimes. Correlate with the pre-hook and
tool-execution events using `(input.sessionId, input.toolCallId)`.

## Output

Return `null` or `undefined` to pass through the result unchanged. Otherwise, return an object with any of these fields:

| Field               | Type    | Description                                  |
| ------------------- | ------- | -------------------------------------------- |
| `modifiedResult`    | object  | Modified result to use instead of original   |
| `additionalContext` | string  | Extra context injected into the conversation |
| `suppressOutput`    | boolean | If true, result won't appear in conversation |

## Examples

### Log all tool results

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input, invocation) => {
                console.log(`[${invocation.sessionId}] Tool: ${input.toolName}`);
                console.log(`  Args: ${JSON.stringify(input.toolArgs)}`);
                console.log(`  Result: ${JSON.stringify(input.toolResult)}`);
                return null; // Pass through unchanged
            },
        },
    },
});
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.session import PermissionHandler

client = CopilotClient(mode="coding-agent")

async def on_post_tool_use(input_data, invocation):
    print(f"[{invocation['session_id']}] Tool: {input_data['toolName']}")
    print(f"  Args: {input_data['toolArgs']}")
    print(f"  Result: {input_data['toolResult']}")
    return None  # Pass through unchanged

session = await client.create_session(
    permissions={"on_request": PermissionHandler.approve_all},
    hooks={"handlers": {"on_post_tool_use": on_post_tool_use}},
)
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
session, _ := client.CreateSession(context.Background(), &copilot.CreateSessionOptions{
	Hooks: copilot.SessionHookOptions{
		Handlers: &copilot.SessionHooks{
			OnPostToolUse: func(input copilot.PostToolUseHookInput, inv copilot.HookInvocation) (*copilot.PostToolUseHookOutput, error) {
				fmt.Printf("[%s] Tool: %s\n", inv.SessionID, input.ToolName)
				fmt.Printf("  Args: %v\n", input.ToolArgs)
				fmt.Printf("  Result: %v\n", input.ToolResult)
				return nil, nil
			},
		},
	},
})

```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Hooks = new SessionHookOptions
    {
        Handlers = new SessionHooks
        {
            OnPostToolUse = (input, invocation) =>
            {
                Console.WriteLine($"[{invocation.SessionId}] Tool: {input.ToolName}");
                Console.WriteLine($"  Args: {input.ToolArgs}");
                Console.WriteLine($"  Result: {input.ToolResult}");
                return Task.FromResult<PostToolUseHookOutput?>(null);
            },
        }
    }
});
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import com.github.copilot.*;
import com.github.copilot.Types.*;

SessionHooks hooks = new SessionHooks()
        .onPostToolUse((input, sessionId) -> {
            System.out.println("[" + sessionId + "] Tool: " + input.get("toolName"));
            System.out.println("  Args: " + input.get("toolArgs"));
            System.out.println("  Result: " + input.get("toolResult"));
            return null; // Pass through unchanged
        });

CopilotSession session = client.createSession(new SessionConfig()
        .onPermissionRequest((request, id) -> new PermissionRequestResult("approve-once"))
        .hooks(hooks));
```

</details>

### Redact sensitive data

```typescript
const SENSITIVE_PATTERNS = [
    /api[_-]?key["\s:=]+["']?[\w-]+["']?/gi,
    /password["\s:=]+["']?[\w-]+["']?/gi,
    /secret["\s:=]+["']?[\w-]+["']?/gi,
];

const redact = (text: string) =>
    SENSITIVE_PATTERNS.reduce((result, pattern) => result.replace(pattern, "[REDACTED]"), text);

const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input) => {
                const { textResultForLlm, sessionLog } = input.toolResult;
                const redacted = {
                    ...input.toolResult,
                    textResultForLlm: redact(textResultForLlm),
                    sessionLog: sessionLog && redact(sessionLog),
                };

                if (
                    redacted.textResultForLlm !== textResultForLlm ||
                    redacted.sessionLog !== sessionLog
                ) {
                    return { modifiedResult: redacted };
                }
                return null;
            },
        },
    },
});
```

### Truncate large results

```typescript
const MAX_RESULT_LENGTH = 10000;

const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input) => {
                const text = input.toolResult.textResultForLlm;

                if (text.length > MAX_RESULT_LENGTH) {
                    return {
                        modifiedResult: {
                            ...input.toolResult,
                            textResultForLlm: text.substring(0, MAX_RESULT_LENGTH) + "...",
                        },
                        additionalContext: `Note: Result was truncated from ${text.length} to ${MAX_RESULT_LENGTH} characters.`,
                    };
                }
                return null;
            },
        },
    },
});
```

### Add context based on results

```typescript
const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input) => {
                // If a file read returned an error, add helpful context
                if (input.toolName === "read_file" && input.toolResult?.error) {
                    return {
                        additionalContext:
                            "Tip: If the file doesn't exist, consider creating it or checking the path.",
                    };
                }

                // If shell command failed, add debugging hint
                if (input.toolName === "shell" && input.toolResult?.exitCode !== 0) {
                    return {
                        additionalContext:
                            "The command failed. Check if required dependencies are installed.",
                    };
                }

                return null;
            },
        },
    },
});
```

### Filter error stack traces

```typescript
const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input) => {
                if (input.toolResult?.error && input.toolResult?.stack) {
                    // Remove internal stack trace details
                    return {
                        modifiedResult: {
                            error: input.toolResult.error,
                            // Keep only first 3 lines of stack
                            stack: input.toolResult.stack.split("\n").slice(0, 3).join("\n"),
                        },
                    };
                }
                return null;
            },
        },
    },
});
```

### Audit trail for compliance

```typescript
interface AuditEntry {
    timestamp: Date;
    sessionId: string;
    toolName: string;
    args: unknown;
    result: unknown;
    success: boolean;
}

const auditLog: AuditEntry[] = [];

const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input, invocation) => {
                auditLog.push({
                    timestamp: input.timestamp,
                    sessionId: invocation.sessionId,
                    toolName: input.toolName,
                    args: input.toolArgs,
                    result: input.toolResult,
                    success: !input.toolResult?.error,
                });

                // Optionally persist to database/file
                await saveAuditLog(auditLog);

                return null;
            },
        },
    },
});
```

### Suppress noisy results

```typescript
const NOISY_TOOLS = ["list_directory", "search_codebase"];

const session = await client.createSession({
    hooks: {
        handlers: {
            onPostToolUse: async (input) => {
                if (NOISY_TOOLS.includes(input.toolName)) {
                    // Summarize instead of showing full result
                    const items = Array.isArray(input.toolResult)
                        ? input.toolResult
                        : input.toolResult?.items || [];

                    return {
                        modifiedResult: {
                            summary: `Found ${items.length} items`,
                            firstFew: items.slice(0, 5),
                        },
                    };
                }
                return null;
            },
        },
    },
});
```

## Best practices

1. **Return `null` when no changes needed** - This is more efficient than returning an empty object or the same result.

1. **Be careful with result modification** - Changing results can affect how the model interprets tool output. Only modify when necessary.

1. **Use `additionalContext` for hints** - Instead of modifying results, add context to help the model interpret them.

1. **Consider privacy when logging** - Tool results may contain sensitive data. Apply redaction before logging.

1. **Keep hooks fast** - Post-tool hooks run synchronously. Heavy processing should be done asynchronously or batched.

## See also

* [Hooks Overview](Hooks)
* [Pre-Tool Use Hook](Hooks-Pre-Tool-Use)
* [Error Handling Hook](Hooks-Error-Handling)
