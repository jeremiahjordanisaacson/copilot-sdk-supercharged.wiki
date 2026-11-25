# Recipes & Examples

Short, complete examples for common tasks. They use the v3.x core SDK API: an explicit client mode and grouped session options. Node.js imports come from `copilot-sdk-supercharged`. For Python, Go, and .NET equivalents of each building block, see the [Getting Started guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md).

> [!NOTE]
> `approveAll` lets the agent run any tool, including shell commands and file edits, without asking. It's only valid when managed settings are off. For services that handle other people's requests, use `mode: "empty"`, allow only the tools a session needs, and write your own permission handler. See [Security](Security).

## Chat bot

A minimal interactive chat in the terminal:

```typescript
import * as readline from "node:readline/promises";
import { stdin as input, stdout as output } from "node:process";
import { CopilotClient, approveAll } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
await client.start();

const session = await client.createSession({
    model: "auto",
    permissions: { onRequest: approveAll },
});

const rl = readline.createInterface({ input, output });
while (true) {
    const prompt = await rl.question("You: ");
    if (prompt === "quit") break;
    const reply = await session.sendAndWait({ prompt });
    console.log(`Assistant: ${reply?.data.content ?? ""}\n`);
}

rl.close();
await session.disconnect();
await client.stop();
```

## Code review agent

Add review instructions to the system prompt and limit the session to read-only built-in tools:

```typescript
import { approveAll } from "copilot-sdk-supercharged";

const session = await client.createSession({
    model: "auto",
    // Default (append) mode keeps the SDK's guardrails and adds your text after them.
    systemMessage: {
        content: "You are a code review expert. Review code for bugs, security issues, and best practices. Be concise and actionable.",
    },
    tools: {
        // Only these built-in tools are available: read files and search the workspace.
        availableTools: ["builtin:view", "builtin:grep", "builtin:glob"],
    },
    permissions: { onRequest: approveAll },
});

// Wait up to 5 minutes; the default timeout is 60 seconds.
const review = await session.sendAndWait(
    { prompt: "Review src/auth.ts. Focus on security issues." },
    300_000,
);
console.log(review?.data.content);
```

## File processing pipeline

Analyze several files in one session with the Python SDK:

```python
import asyncio

from copilot import CopilotClient
from copilot.session import PermissionHandler
from copilot.session_events import AssistantMessageData


async def process_files(files: list[str]) -> None:
    async with CopilotClient(mode="coding-agent") as client:
        async with await client.create_session(
            model="auto", permissions={"on_request": PermissionHandler.approve_all}
        ) as session:
            for file in files:
                result = await session.send_and_wait(
                    f"Analyze {file} for potential improvements", timeout=300.0
                )
                print(f"\n=== {file} ===")
                if result and isinstance(result.data, AssistantMessageData):
                    print(result.data.content)


asyncio.run(process_files(["main.py", "utils.py", "config.py"]))
```

## Custom tool: database query

Expose your own function as a tool. `defineTool` accepts a Zod schema or a raw JSON Schema:

```typescript
import { approveAll, defineTool } from "copilot-sdk-supercharged";

const queryDatabase = defineTool("query_database", {
    description: "Execute a read-only SQL query against the application database",
    parameters: {
        type: "object",
        properties: {
            sql: { type: "string", description: "SQL SELECT query" },
        },
        required: ["sql"],
    },
    handler: async ({ sql }: { sql: string }) => {
        if (!sql.trim().toLowerCase().startsWith("select")) {
            // A failure result tells the model why, so it can correct itself.
            return {
                textResultForLlm: "Only SELECT queries are allowed.",
                resultType: "failure",
            };
        }
        const results = await db.query(sql); // db is your database client
        return { rows: results.rows, count: results.rowCount };
    },
});

const session = await client.createSession({
    model: "auto",
    tools: { definitions: [queryDatabase] },
    permissions: { onRequest: approveAll },
});

await session.sendAndWait({ prompt: "How many users signed up this week?" });
```

If the handler throws, the model only sees `Tool execution failed`; the thrown message never reaches it. Return a failure result when the model should know what went wrong.

## Multi-agent workflow

Two sessions with different system prompts, one writing code and one reviewing it, in Go:

```go
package main

import (
	"context"
	"fmt"
	"log"

	copilot "github.com/microsoft/copilot-sdk/go/v2"
)

// text returns the assistant's reply, or "" when there is none.
func text(event *copilot.SessionEvent) string {
	if event == nil {
		return ""
	}
	if d, ok := event.Data.(*copilot.AssistantMessageData); ok {
		return d.Content
	}
	return ""
}

func main() {
	ctx := context.Background()
	client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
	if err := client.Start(ctx); err != nil {
		log.Fatal(err)
	}
	defer client.Stop()

	coder, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
		Model: "auto",
		SystemMessage: &copilot.SystemMessageConfig{
			Mode:    "replace",
			Content: "You write code. Output only code blocks.",
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	reviewer, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
		Model: "auto",
		SystemMessage: &copilot.SystemMessageConfig{
			Mode:    "replace",
			Content: "You review code. Be critical and thorough.",
		},
	})
	if err != nil {
		log.Fatal(err)
	}

	code, err := coder.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Write a rate limiter in Go"})
	if err != nil {
		log.Fatal(err)
	}
	review, err := reviewer.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Review this code:\n" + text(code)})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(text(review))
}
```

To let one agent delegate to others inside a single session, define custom agents instead. See [Custom Agents](Custom-Agents).

## Streaming to a WebSocket

Stream each reply to a browser as it's generated. Streaming is off by default; turn it on with `events.streaming`:

```typescript
import { WebSocketServer } from "ws";
import { approveAll } from "copilot-sdk-supercharged";

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", async (ws) => {
    const session = await client.createSession({
        model: "auto",
        events: { streaming: true },
        permissions: { onRequest: approveAll },
    });

    session.on("assistant.message_delta", (event) => {
        ws.send(JSON.stringify({ type: "delta", content: event.data.deltaContent }));
    });
    session.on("session.idle", () => {
        ws.send(JSON.stringify({ type: "done" }));
    });

    ws.on("message", async (data) => {
        const { message } = JSON.parse(data.toString());
        await session.send({ prompt: message });
    });

    ws.on("close", () => {
        void session.disconnect();
    });
});
```

`disconnect()` releases the session but keeps its data on disk so you can resume it later. To delete it, call `client.deleteSession(sessionId)`.

## More recipes

- Core SDKs: the [Copilot SDK cookbook](https://github.com/github/awesome-copilot/blob/main/cookbook/copilot-sdk) in awesome-copilot.
- Additional SDKs: each SDK has a `cookbook/` folder, for example the [Rust cookbook](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/cookbook/README.md). The [main README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#available-sdks) links all of them.
