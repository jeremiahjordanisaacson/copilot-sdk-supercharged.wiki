# Prompt Engineering with the SDK

## System messages

The system message is the strongest lever on agent behavior. It's set with `systemMessage` at the top level of the session options (it isn't part of a group).

### Modes

| Mode | Behavior |
|------|----------|
| `append` (default) | Keeps the SDK's system prompt, including environment context, tool instructions, and security guardrails, and adds your `content` after it |
| `replace` | Replaces the whole system prompt with your `content`. This removes the SDK's guardrails. |
| `customize` | Overrides individual sections of the default prompt and keeps the rest |

In `customize` mode, each section takes an action: `replace`, `remove`, `append`, `prepend`, or `preserve`, or a callback that receives the current section text and returns new text. Section IDs are `preamble`, `identity`, `tone`, `tool_efficiency`, `environment_context`, `code_change_rules`, `guidelines`, `safety`, `tool_instructions`, `custom_instructions`, `runtime_instructions`, and `last_instructions`. In Node.js, the `SYSTEM_MESSAGE_SECTIONS` export describes each one.

### Examples

**Code review agent** (customize the tone and guidelines, keep everything else):

```typescript
const session = await client.createSession({
    model: "auto",
    systemMessage: {
        mode: "customize",
        sections: {
            tone: {
                action: "replace",
                content: "Be concise: one sentence per issue.",
            },
            guidelines: {
                action: "append",
                content: `
* Focus on bugs, security issues, and performance
* Ignore style and formatting; that's the linter's job
* Rate each issue's severity: Critical, Warning, or Suggestion
* Always suggest a fix, not just the problem`,
            },
        },
    },
});
```

**Documentation generator** (a different persona, so replace the prompt):

```typescript
const session = await client.createSession({
    model: "auto",
    systemMessage: {
        mode: "replace",
        content: `You generate API documentation. For each function:
- One-line summary
- Parameters table (name, type, required, description)
- Return type and description
- Usage example
- Edge cases and gotchas
Output in Markdown.`,
    },
});
```

**Restricted assistant** (prompt rules plus enforced tool limits):

```typescript
const session = await client.createSession({
    model: "auto",
    systemMessage: {
        content: `You are a helpful assistant for an internal developer portal.
RULES:
- Only discuss topics related to our codebase
- If asked about topics outside your scope, politely decline`,
    },
    // Instructions don't enforce anything; tool filters do.
    tools: { availableTools: ["builtin:view", "builtin:grep", "builtin:glob"] },
});
```

A prompt can ask the model to stay away from the shell or certain files, but only tool filters, permission handlers, and hooks enforce it. See [Security](Security) and [Hooks](Hooks).

## Message strategies

### Chain of thought

```typescript
await session.send({
    prompt: `
Think step by step:
1. Read the error message
2. Identify the root cause
3. Find the relevant file
4. Propose a fix
5. Verify the fix doesn't break anything

Error: ${errorMessage}
`,
});
```

### Few-shot examples

```typescript
await session.send({
    prompt: `
Convert these requirements to TypeScript interfaces.

Example input: "A user has a name and email"
Example output:
\`\`\`typescript
interface User {
  name: string;
  email: string;
}
\`\`\`

Now convert: "${requirement}"
`,
});
```

### Structured output

Describing a JSON shape in the prompt works with any model:

```typescript
await session.send({
    prompt: `
Analyze this code and respond in JSON format:
{
  "bugs": [{"line": number, "description": string, "severity": "high"|"medium"|"low"}],
  "suggestions": [string],
  "overall_quality": number // 1-10
}

Code:
${code}
`,
});
```

To have the runtime enforce the shape, pass a schema instead. This is a preview feature that needs a runtime with structured output support. In TypeScript, pass a Zod schema as the second argument to `sendAndWait` to get a parsed, typed result:

```typescript
import { z } from "zod";

const reviewSchema = z.object({
    bugs: z.array(
        z.object({
            line: z.number(),
            description: z.string(),
            severity: z.enum(["high", "medium", "low"]),
        }),
    ),
    suggestions: z.array(z.string()),
    overallQuality: z.number(),
});

const review = await session.sendAndWait(`Analyze this code:\n${code}`, reviewSchema);
console.log(review.overallQuality);
```

Invalid JSON or a result that doesn't match the schema throws. For strict OpenAI output, every property must be required; use `.nullable()` rather than `.optional()` for a field the model may leave empty. Raw JSON Schema works too, through the `responseSchema` message option.

## Model and reasoning selection

There's no temperature setting in the SDK. The main levers are the model and the reasoning effort:

- `model: "auto"` lets Copilot route each request; `github.capi.autoTier` sets a preference (`"efficiency"`, `"balance"`, or `"intelligence"`).
- `inference.reasoningEffort` (`"low"`, `"medium"`, `"high"`, `"xhigh"`, or `"max"`) asks reasoning models to think harder on tasks such as security analysis or complex code generation.
- `client.listModels()` shows which models are available and which support reasoning effort.

```typescript
const session = await client.createSession({
    model: "auto",
    inference: { reasoningEffort: "high" },
});
```

## Beyond the system message

- **Skills** package reusable instructions in a `SKILL.md` file; when a session loads a skill, its content is added to the session context. See [Skills](Skills).
- **Custom agents** give sub-agents their own prompts and tool lists. See [Custom Agents](Custom-Agents).
- **Hooks** can rewrite a prompt before the agent sees it. See [User Prompt Submitted hooks](Hooks-User-Prompt-Submitted).
