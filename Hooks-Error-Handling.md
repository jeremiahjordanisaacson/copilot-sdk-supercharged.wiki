# Error Handling Hook

The `onErrorOccurred` hook is called when errors occur during session execution. Use it to:

- Implement custom error logging
- Track error patterns
- Provide user-friendly error messages
- Trigger alerts for critical errors

## Hook Signature

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
type ErrorOccurredHandler = (
  input: ErrorOccurredHookInput,
  invocation: HookInvocation
) => Promise<ErrorOccurredHookOutput | null | undefined>;
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
ErrorOccurredHandler = Callable[
    [ErrorOccurredHookInput, dict[str, str]],
    Awaitable[ErrorOccurredHookOutput | None]
]
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
type ErrorOccurredHandler func(
    input ErrorOccurredHookInput,
    invocation HookInvocation,
) (*ErrorOccurredHookOutput, error)
```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
public delegate Task<ErrorOccurredHookOutput?> ErrorOccurredHandler(
    ErrorOccurredHookInput input,
    HookInvocation invocation);
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
// Pass a SessionHooks.HookHandler to new SessionHooks().onErrorOccurred(...).
// Input and output are JSON-shaped maps; return null for default error handling.
@FunctionalInterface
public interface HookHandler {
    Map<String, Object> handle(Map<String, Object> input, String sessionId) throws Exception;
}
```

</details>

<details>
<summary><strong>Rust</strong></summary>

```rust
// One callback handles every hook type. Set `hooks: Some(true)` on SessionConfig and
// register the callback with session.register_hooks_handler(...). It receives
// (hook_type, input, session_id) and returns Ok(None) for default handling.
pub type HooksHandlerFn = Arc<
    dyn Fn(
            String,
            Value,
            String,
        ) -> Pin<Box<dyn Future<Output = Result<Option<Value>, CopilotError>> + Send>>
        + Send
        + Sync,
>;
```

</details>

<details>
<summary><strong>Ruby</strong></summary>

```ruby
# on_error_occurred receives the input hash (string keys) and { session_id: },
# and returns an output hash or nil.
on_error_occurred = ->(input, invocation) { nil }
```

</details>

<details>
<summary><strong>PHP</strong></summary>

```php
// ErrorOccurredHandler receives $input and $invocation arrays,
// returns an ErrorOccurredHookOutput array or null.
$onErrorOccurred = function (array $input, array $invocation): ?array {
    return null;
};
```

</details>

<details>
<summary><strong>Swift</strong></summary>

```swift
// The second argument is the session ID.
public typealias ErrorOccurredHandler = @Sendable (ErrorOccurredHookInput, String) async throws
    -> ErrorOccurredHookOutput?
```

</details>

<details>
<summary><strong>Kotlin</strong></summary>

```kotlin
// Every hook uses HookHandler: input and output are maps; return null for default handling.
typealias HookHandler = suspend (input: Map<String, Any?>, sessionId: String) -> Map<String, Any?>?
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
using ErrorOccurredHandler = std::function<std::optional<ErrorOccurredHookOutput>(
    const ErrorOccurredHookInput& input, const std::string& sessionId)>;
```

</details>

> **40 languages supported.** See the [full SDK list](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged#available-sdks) with cookbooks for Objective-C, F#, Groovy, Julia, COBOL, OCaml, Zig, Nim, D, Erlang, Crystal, Tcl, Solidity, V, and 18 more.

## Input

| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | SDK timestamp type | When the error occurred |
| `workingDirectory` | string | Current working directory |
| `error` | string | Error message |
| `errorContext` | string | Where the error occurred: `"model_call"`, `"tool_execution"`, `"system"`, or `"user_input"` |
| `recoverable` | boolean | Whether the error can potentially be recovered from |

## Output

Return `null` or `undefined` to use default error handling. Otherwise, return an object with:

| Field | Type | Description |
|-------|------|-------------|
| `suppressOutput` | boolean | If true, don't show error output to user |
| `errorHandling` | string | How to handle: `"retry"`, `"skip"`, or `"abort"` |
| `retryCount` | number | Number of times to retry (if errorHandling is `"retry"`) |
| `userNotification` | string | Custom message to show the user |

## Examples

### Basic Error Logging

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input, invocation) => {
                console.error(`[${invocation.sessionId}] Error: ${input.error}`);
                console.error(`  Context: ${input.errorContext}`);
                console.error(`  Recoverable: ${input.recoverable}`);
                return null;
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

async def on_error_occurred(input_data, invocation):
    print(f"[{invocation['session_id']}] Error: {input_data['error']}")
    print(f"  Context: {input_data['errorContext']}")
    print(f"  Recoverable: {input_data['recoverable']}")
    return None

session = await client.create_session(
    permissions={"on_request": PermissionHandler.approve_all},
    hooks={"handlers": {"on_error_occurred": on_error_occurred}},
)
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
session, _ := client.CreateSession(context.Background(), &copilot.CreateSessionOptions{
	Hooks: copilot.SessionHookOptions{
		Handlers: &copilot.SessionHooks{
			OnErrorOccurred: func(input copilot.ErrorOccurredHookInput, inv copilot.HookInvocation) (*copilot.ErrorOccurredHookOutput, error) {
				fmt.Printf("[%s] Error: %s\n", inv.SessionID, input.Error)
				fmt.Printf("  Context: %s\n", input.ErrorContext)
				fmt.Printf("  Recoverable: %v\n", input.Recoverable)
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
            OnErrorOccurred = (input, invocation) =>
            {
                Console.Error.WriteLine($"[{invocation.SessionId}] Error: {input.Error}");
                Console.Error.WriteLine($"  Context: {input.ErrorContext}");
                Console.Error.WriteLine($"  Recoverable: {input.Recoverable}");
                return Task.FromResult<ErrorOccurredHookOutput?>(null);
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

SessionHooks hooks = new SessionHooks()
        .onErrorOccurred((input, sessionId) -> {
            System.err.println("[" + sessionId + "] Error: " + input.get("error"));
            System.err.println("  Context: " + input.get("errorContext"));
            System.err.println("  Recoverable: " + input.get("recoverable"));
            return null;
        });

CopilotSession session = client.createSession(new SessionConfig().hooks(hooks));
```

</details>

<details>
<summary><strong>Rust</strong></summary>

```rust
use copilot_sdk::*;
use std::sync::Arc;

let session = client
    .create_session(SessionConfig {
        hooks: Some(true),
        ..Default::default()
    })
    .await?;

session
    .register_hooks_handler(Arc::new(|hook_type, input, session_id| {
        Box::pin(async move {
            if hook_type == hook_types::ERROR_OCCURRED {
                eprintln!("[{}] Error: {}", session_id, input["error"]);
                eprintln!("  Context: {}", input["errorContext"]);
                eprintln!("  Recoverable: {}", input["recoverable"]);
            }
            Ok(None)
        })
    }))
    .await;
```

</details>

<details>
<summary><strong>Ruby</strong></summary>

```ruby
hooks = Copilot::SessionHooks.new(
  on_error_occurred: ->(input, invocation) {
    warn "[#{invocation[:session_id]}] Error: #{input['error']}"
    warn "  Context: #{input['errorContext']}"
    warn "  Recoverable: #{input['recoverable']}"
    nil
  }
)

session = client.create_session(hooks: hooks)
```

</details>

<details>
<summary><strong>PHP</strong></summary>

```php
use GitHub\Copilot\SessionConfig;
use GitHub\Copilot\SessionHooks;

$session = $client->createSession(new SessionConfig(
    hooks: new SessionHooks(
        onErrorOccurred: function (array $input, array $invocation): ?array {
            fwrite(STDERR, "[{$invocation['sessionId']}] Error: {$input['error']}\n");
            fwrite(STDERR, "  Context: {$input['errorContext']}\n");
            fwrite(STDERR, "  Recoverable: " . var_export($input['recoverable'], true) . "\n");
            return null;
        },
    ),
));
```

</details>

<details>
<summary><strong>Swift</strong></summary>

```swift
let session = try await client.createSession(SessionConfig(
    hooks: SessionHooks(
        onErrorOccurred: { input, sessionId in
            print("[\(sessionId)] Error: \(input.error)")
            print("  Context: \(input.errorContext)")
            print("  Recoverable: \(input.recoverable)")
            return nil
        }
    )
))
```

</details>

<details>
<summary><strong>Kotlin</strong></summary>

```kotlin
val session = client.createSession(SessionConfig(
    hooks = SessionHooks(
        onErrorOccurred = { input, sessionId ->
            System.err.println("[$sessionId] Error: ${input["error"]}")
            System.err.println("  Context: ${input["errorContext"]}")
            System.err.println("  Recoverable: ${input["recoverable"]}")
            null
        }
    )
))
```

</details>

<details>
<summary><strong>C++</strong></summary>

```cpp
copilot::SessionHooks hooks;
hooks.onErrorOccurred = [](const copilot::ErrorOccurredHookInput& input,
                           const std::string& sessionId)
    -> std::optional<copilot::ErrorOccurredHookOutput> {
    std::cerr << "[" << sessionId << "] Error: " << input.error << "\n";
    std::cerr << "  Context: " << input.errorContext << "\n";
    std::cerr << "  Recoverable: " << input.recoverable << "\n";
    return std::nullopt;
};

copilot::SessionConfig config;
config.hooks = hooks;
auto session = client.createSession(config);
```

</details>

### Send Errors to Monitoring Service

```typescript
import { captureException } from "@sentry/node"; // or your monitoring service

const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input, invocation) => {
                captureException(new Error(input.error), {
                    tags: {
                        sessionId: invocation.sessionId,
                        errorContext: input.errorContext,
                    },
                    extra: {
                        error: input.error,
                        recoverable: input.recoverable,
                        cwd: input.workingDirectory,
                    },
                });

                return null;
            },
        },
    },
});
```

### User-Friendly Error Messages

```typescript
const ERROR_MESSAGES: Record<string, string> = {
    model_call: "There was an issue communicating with the AI model. Please try again.",
    tool_execution: "A tool failed to execute. Please check your inputs and try again.",
    system: "A system error occurred. Please try again later.",
    user_input: "There was an issue with your input. Please check and try again.",
};

const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input) => {
                const friendlyMessage = ERROR_MESSAGES[input.errorContext];

                if (friendlyMessage) {
                    return {
                        userNotification: friendlyMessage,
                    };
                }

                return null;
            },
        },
    },
});
```

### Suppress Non-Critical Errors

```typescript
const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input) => {
                // Suppress tool execution errors that are recoverable
                if (input.errorContext === "tool_execution" && input.recoverable) {
                    console.log(`Suppressed recoverable error: ${input.error}`);
                    return { suppressOutput: true };
                }
                return null;
            },
        },
    },
});
```

### Add Recovery Context

```typescript
const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input) => {
                if (input.errorContext === "tool_execution") {
                    return {
                        userNotification: `
The tool failed. Here are some recovery suggestions:
- Check if required dependencies are installed
- Verify file paths are correct
- Try a simpler approach
          `.trim(),
                    };
                }

                if (input.errorContext === "model_call" && input.error.includes("rate")) {
                    return {
                        errorHandling: "retry",
                        retryCount: 3,
                        userNotification: "Rate limit hit. Retrying...",
                    };
                }

                return null;
            },
        },
    },
});
```

### Track Error Patterns

```typescript
interface ErrorStats {
    count: number;
    lastOccurred: Date;
    contexts: string[];
}

const errorStats = new Map<string, ErrorStats>();

const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input, invocation) => {
                const key = `${input.errorContext}:${input.error.substring(0, 50)}`;

                const existing = errorStats.get(key) || {
                    count: 0,
                    lastOccurred: input.timestamp,
                    contexts: [],
                };

                existing.count++;
                existing.lastOccurred = input.timestamp;
                existing.contexts.push(invocation.sessionId);

                errorStats.set(key, existing);

                // Alert if error is recurring
                if (existing.count >= 5) {
                    console.warn(`Recurring error detected: ${key} (${existing.count} times)`);
                }

                return null;
            },
        },
    },
});
```

### Alert on Critical Errors

```typescript
const CRITICAL_CONTEXTS = ["system", "model_call"];

const session = await client.createSession({
    hooks: {
        handlers: {
            onErrorOccurred: async (input, invocation) => {
                if (CRITICAL_CONTEXTS.includes(input.errorContext) && !input.recoverable) {
                    await sendAlert({
                        level: "critical",
                        message: `Critical error in session ${invocation.sessionId}`,
                        error: input.error,
                        context: input.errorContext,
                        timestamp: input.timestamp.toISOString(),
                    });
                }

                return null;
            },
        },
    },
});
```

### Combine with Other Hooks for Context

```typescript
const sessionContext = new Map<string, { lastTool?: string; lastPrompt?: string }>();

const session = await client.createSession({
    hooks: {
        handlers: {
            onPreToolUse: async (input, invocation) => {
                const ctx = sessionContext.get(invocation.sessionId) || {};
                ctx.lastTool = input.toolName;
                sessionContext.set(invocation.sessionId, ctx);
                return { permissionDecision: "allow" };
            },

            onUserPromptSubmitted: async (input, invocation) => {
                const ctx = sessionContext.get(invocation.sessionId) || {};
                ctx.lastPrompt = input.prompt.substring(0, 100);
                sessionContext.set(invocation.sessionId, ctx);
                return null;
            },

            onErrorOccurred: async (input, invocation) => {
                const ctx = sessionContext.get(invocation.sessionId);

                console.error(`Error in session ${invocation.sessionId}:`);
                console.error(`  Error: ${input.error}`);
                console.error(`  Context: ${input.errorContext}`);
                if (ctx?.lastTool) {
                    console.error(`  Last tool: ${ctx.lastTool}`);
                }
                if (ctx?.lastPrompt) {
                    console.error(`  Last prompt: ${ctx.lastPrompt}...`);
                }

                return null;
            },
        },
    },
});
```

## Best Practices

1. **Always log errors** - Even if you suppress them from users, keep logs for debugging.

1. **Categorize errors** - Use `errorContext` to handle different errors appropriately.

3. **Don't swallow critical errors** - Only suppress errors you're certain are non-critical.

4. **Keep hooks fast** - Error handling shouldn't slow down recovery.

1. **Provide helpful context** - When a tool call fails, return `additionalContext` from an [`onPostToolUseFailure`](Hooks-Post-Tool-Use#failure-variant) hook to help the model recover.

6. **Monitor error patterns** - Track recurring errors to identify systemic issues.

## See Also

- [Hooks Overview](Hooks)
- [Session Lifecycle Hooks](Hooks-Session-Lifecycle)
- [Debugging Guide](Debugging)
