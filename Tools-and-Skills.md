# Tools and Skills

## Custom Tools

Tools extend what the agent can do. You define a tool with a name, description, JSON Schema parameters, and a handler function.

### Registering a Tool

**Node.js:**
```typescript
const session = await client.createSession({
  tools: [{
    name: "get_weather",
    description: "Get current weather for a city",
    parameters: {
      type: "object",
      properties: {
        city: { type: "string", description: "City name" }
      },
      required: ["city"]
    },
    handler: async (params) => {
      return { temperature: 72, condition: "sunny" };
    }
  }]
});
```

**Python:**
```python
def get_weather(city: str) -> dict:
    return {"temperature": 72, "condition": "sunny"}

session = await client.create_session(
    tools=[{
        "name": "get_weather",
        "description": "Get current weather for a city",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name"}
            },
            "required": ["city"]
        },
        "handler": get_weather
    }]
)
```

**Go:**
```go
tool := copilot.DefineTool("get_weather", "Get weather for a city",
    func(params struct{ City string }) (any, error) {
        return map[string]any{"temperature": 72, "condition": "sunny"}, nil
    },
)
session, _ := client.CreateSession(copilot.SessionConfig{Tools: []copilot.Tool{tool}})
```

### Tool Results

Tool handlers return a `ToolResult` with:
- `textResultForLlm` — Text the agent sees
- `resultType` — `success` or `failure`
- `error` — Error message (if failure)

### Tool Visibility

Control which built-in tools the agent can access:

```typescript
// Only allow specific tools
const session = await client.createSession({
  allowedTools: ["readFile", "writeFile", "git"],
});

// Block specific tools
const session = await client.createSession({
  excludedTools: ["shell", "webFetch"],
});
```

## Skills

Skills are pre-loaded content that provides domain knowledge to the agent:

```typescript
const session = await client.createSession({
  skills: [{
    name: "project-conventions",
    content: "Use TypeScript strict mode. Always add JSDoc comments..."
  }]
});
```

Skills are injected into the agent's context at session startup, giving it specialized knowledge without requiring explicit prompting.

### Skill Discovery

The SDK can auto-discover skills from your workspace:

```typescript
const client = new CopilotClient({
  discoverSkills: true, // Auto-discover .copilot/skills/ directory
});
```

## Tool Events

When the agent invokes a tool, you receive these events:

1. `tool.execution_start` — Tool invocation begins
2. `tool.execution_progress` — Progress updates (optional)
3. `tool.execution_complete` — Tool finished with result

```typescript
session.on("tool.execution_start", (e) => {
  console.log(`Tool: ${e.data.toolName} called`);
});
session.on("tool.execution_complete", (e) => {
  console.log(`Tool result: ${e.data.result}`);
});
```
