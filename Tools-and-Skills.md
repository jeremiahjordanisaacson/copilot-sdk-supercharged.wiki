# Tools and Skills

## Custom tools

Tools let the agent call your code. A tool has a name, a description, JSON Schema parameters, and a handler. In the core SDKs, tools go in `tools.definitions`; the 36 additional SDKs use their flat `tools` option.

### Node.js / TypeScript

Use `defineTool` with a Zod schema (raw JSON Schema works too):

```typescript
import { z } from "zod";
import { CopilotClient, defineTool } from "copilot-sdk-supercharged";

const getWeather = defineTool("get_weather", {
    description: "Get current weather for a city",
    parameters: z.object({
        city: z.string().describe("City name"),
    }),
    handler: async ({ city }) => ({ city, temperature: 72, condition: "sunny" }),
});

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "gpt-5",
    tools: { definitions: [getWeather] },
});
```

Handlers can return any JSON-serializable value, a string, or a `ToolResultObject` for full control.

### Python

Use the `@define_tool` decorator with a Pydantic model:

```python
from pydantic import BaseModel, Field
from copilot import define_tool
from copilot.session import PermissionHandler


class GetWeatherParams(BaseModel):
    city: str = Field(description="City name")


@define_tool(description="Get current weather for a city")
async def get_weather(params: GetWeatherParams) -> str:
    return f"72 degrees and sunny in {params.city}"


session = await client.create_session(
    model="gpt-5",
    permissions={"on_request": PermissionHandler.approve_all},
    tools={"definitions": [get_weather]},
)
```

### Go

```go
type GetWeatherParams struct {
	City string `json:"city" jsonschema:"City name"`
}

getWeather := copilot.DefineTool("get_weather", "Get current weather for a city",
	func(params GetWeatherParams, inv copilot.ToolInvocation) (any, error) {
		return map[string]any{"city": params.City, "temperature": 72}, nil
	})

session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
	Model: "gpt-5",
	Tools: copilot.SessionToolOptions{Definitions: []copilot.Tool{getWeather}},
})
```

### .NET

```csharp
using Microsoft.Copilot;
using Microsoft.Extensions.AI;
using System.ComponentModel;

var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "gpt-5",
    Tools = new SessionToolOptions
    {
        Definitions = [CopilotTool.DefineTool(([Description("City name")] string city) => $"72 degrees and sunny in {city}",
            factoryOptions: new AIFunctionFactoryOptions
            {
                Name = "get_weather",
                Description = "Get current weather for a city",
            })]
    }
});
```

### Additional SDKs

Each additional SDK has a `DefineTool` helper in its own style. Java example:

```java
Types.Tool weatherTool = DefineTool.create("get_weather")
    .description("Get weather for a location")
    .parameters(Map.of(
        "type", "object",
        "properties", Map.of(
            "location", Map.of("type", "string", "description", "City name")
        ),
        "required", List.of("location")
    ))
    .handler((args, invocation) -> {
        Map<String, Object> argMap = (Map<String, Object>) args;
        return "72 degrees in " + argMap.get("location");
    })
    .build();

CopilotSession session = client.createSession(
    new SessionConfig().tools(List.of(weatherTool))
);
```

## Tool results and failures

If a handler throws, the call fails and the model sees only the generic message `Tool execution failed`. The thrown message is logged by the runtime but never sent to the model, because exceptions can contain secrets. To tell the model why a call failed, return a failure result:

```typescript
return {
    textResultForLlm: `Issue ${id} was not found. Check the identifier and try again.`,
    resultType: "failure",
};
```

## Idempotent tools

Mark a tool as idempotent when repeating a call with the same arguments has no further effect. The runtime can then safely repeat a call whose outcome was lost. Permission checks are unchanged.

```typescript
const lookupIssue = defineTool("lookup_issue", {
    description: "Fetch issue details",
    parameters: z.object({ id: z.string() }),
    idempotent: true,
    handler: async ({ id }) => fetchIssue(id),
});
```

All 40 SDKs support idempotent tools (for example `.idempotent(true)` on Java's `DefineTool` builder).

## Overriding built-in tools

Registering a tool with the same name as a built-in tool (for example `edit_file` or `read_file`) throws an error unless you set `overridesBuiltInTool: true` on the definition.

## Tool visibility

Filter which tools the agent can use:

```typescript
// Expose only your own custom tools
const session = await client.createSession({
    tools: { availableTools: ["custom:*"] },
});

// Allow only specific built-in tools
const readOnly = await client.createSession({
    tools: { availableTools: ["view", "grep"] },
});
```

- `tools.excludedTools` blocks specific tools. Exclusions win over the allowlist.
- `availableTools: []` exposes no tools. Leaving it out doesn't install an empty allowlist.
- Tool filters are not permission grants; permission requests still go to `permissions.onRequest`.
- For MCP tools, use `mcp:<server-key>-<tool-name>` (see [MCP Server Integration](MCP-Server-Integration)).
- In `empty` client mode, every session must choose its tools explicitly.

## Skills

Skills are reusable prompt modules. A skill is a directory that contains a `SKILL.md` file; when the skill loads, its instructions join the session context.

```typescript
const session = await client.createSession({
    model: "auto",
    skills: {
        directories: ["./skills"],
        disabledSkills: ["experimental-feature"],
    },
});
```

`skills.directories` points at parent directories. The runtime searches them recursively and loads the topmost `SKILL.md` on each path:

```
skills/
├── code-review/
│   └── SKILL.md
└── documentation/
    └── SKILL.md
```

A `SKILL.md` file starts with a YAML frontmatter block (required, even if empty), followed by the instructions:

```markdown
---
name: code-review
description: Specialized code review capabilities
---

# Code Review Guidelines

When reviewing code, always check for security vulnerabilities, performance issues, and test coverage.
```

`name` defaults to the directory name and is what `skills.disabledSkills` matches.

Other skill options:

- `skills.enabled`: turn skill loading on or off.
- `skills.includedBuiltinSkills`: in `empty` mode, opt specific built-in skills back in.
- `skills.provider` (experimental): serve skills from your own storage instead of files. It isn't persisted, so pass it again when you resume.

The additional SDKs use flat names, for example Java's `new SessionConfig().skillDirectories(List.of("./skills")).disabledSkills(List.of("test-skill"))`.

See [Skills](Skills) and the [skills guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/skills.md).

## Tool events

When the agent calls a tool you receive:

1. `tool.execution_start`: the call is announced (permission is checked after this event)
2. `permission.requested` and `permission.completed`: when the call needs approval
3. `tool.shell_output`: live shell output chunks (ephemeral)
4. `tool.execution_progress`: progress updates (ephemeral)
5. `tool.execution_complete`: the call finished, with `success` and an optional `result` or `error`

```typescript
session.on("tool.execution_start", (e) => {
    console.log(`Tool called: ${e.data.toolName}`);
});
session.on("tool.execution_complete", (e) => {
    console.log(`Tool finished: ${e.data.toolCallId} success=${e.data.success}`);
});
```

## More detail

- [Custom Agents](Custom-Agents)
- [Hooks](Hooks) (pre-tool-use and post-tool-use)
- [Changing tools on a live session](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/changing-tools.md)
