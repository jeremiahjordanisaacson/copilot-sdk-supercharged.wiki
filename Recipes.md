# Recipes & Examples

## Chat Bot

Simple interactive chat bot:

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";
import * as readline from "readline";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });

const rl = readline.createInterface({ input: process.stdin, output: process.stdout });

function ask() {
  rl.question("You: ", async (input) => {
    if (input === "quit") {
      session.destroy();
      await client.stop();
      rl.close();
      return;
    }
    const reply = await session.sendAndWait(input);
    console.log(`Assistant: ${reply.data.content}\n`);
    ask();
  });
}

ask();
```

## Code Review Agent

```typescript
const session = await client.createSession({
  model: "gpt-5",
  systemMessage: {
    mode: "replace",
    content: "You are a code review expert. Review code for bugs, security issues, and best practices. Be concise and actionable."
  },
  allowedTools: ["readFile", "listFiles"],
});

const review = await session.sendAndWait(
  "Review the changes in the last commit. Focus on security issues."
);
console.log(review.data.content);
```

## File Processing Pipeline

```python
import asyncio
from copilot import CopilotClient

async def process_files(files: list[str]):
    async with CopilotClient() as client:
        async with await client.create_session(model="gpt-5") as session:
            for file in files:
                result = await session.send_and_wait(
                    f"Analyze {file} for potential improvements"
                )
                print(f"\n=== {file} ===")
                print(result.data["content"])

asyncio.run(process_files(["main.py", "utils.py", "config.py"]))
```

## Custom Tool: Database Query

```typescript
const session = await client.createSession({
  tools: [{
    name: "query_database",
    description: "Execute a read-only SQL query against the application database",
    parameters: {
      type: "object",
      properties: {
        sql: { type: "string", description: "SQL SELECT query" }
      },
      required: ["sql"]
    },
    handler: async ({ sql }) => {
      if (!sql.trim().toLowerCase().startsWith("select")) {
        return { error: "Only SELECT queries are allowed" };
      }
      const results = await db.query(sql);
      return { rows: results.rows, count: results.rowCount };
    }
  }]
});

await session.send("How many users signed up this week?");
```

## Multi-Agent Workflow

```go
// Create specialized agents
codeAgent, _ := client.CreateSession(copilot.SessionConfig{
    Model: "gpt-5",
    SystemMessage: &copilot.SystemMessage{
        Mode: "replace", Content: "You write code. Output only code blocks.",
    },
})

reviewAgent, _ := client.CreateSession(copilot.SessionConfig{
    Model: "gpt-5",
    SystemMessage: &copilot.SystemMessage{
        Mode: "replace", Content: "You review code. Be critical and thorough.",
    },
})

// Code agent writes, review agent reviews
code, _ := codeAgent.SendAndWait("Write a rate limiter in Go")
review, _ := reviewAgent.SendAndWait("Review this code:\n" + code.Data["content"].(string))
```

## Streaming to WebSocket

```typescript
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", async (ws) => {
  const session = await client.createSession({ model: "gpt-5" });

  session.on("assistant.message_delta", (e) => {
    ws.send(JSON.stringify({ type: "delta", content: e.data.content }));
  });
  session.on("session.idle", () => {
    ws.send(JSON.stringify({ type: "done" }));
  });

  ws.on("message", async (data) => {
    const { message } = JSON.parse(data.toString());
    await session.send(message);
  });

  ws.on("close", () => session.destroy());
});
```
