# Prompt Engineering with the SDK

## System Messages

The most powerful way to control agent behavior is through system messages:

### Modes

| Mode | Behavior |
|------|----------|
| `append` | Adds your content after the default system prompt |
| `replace` | Completely replaces the default system prompt |
| `customize` | Merges with the default, allowing selective overrides |

### Examples

**Code Review Agent:**
```typescript
const session = await client.createSession({
  systemMessage: {
    mode: "replace",
    content: `You are a senior code reviewer. Follow these rules:
1. Focus on bugs, security issues, and performance
2. Ignore style/formatting — that's the linter's job
3. Be concise — one sentence per issue
4. Rate severity: 🔴 Critical, 🟡 Warning, 🟢 Suggestion
5. Always suggest a fix, not just the problem`
  }
});
```

**Documentation Generator:**
```typescript
const session = await client.createSession({
  systemMessage: {
    mode: "replace",
    content: `You generate API documentation. For each function:
- One-line summary
- Parameters table (name, type, required, description)
- Return type and description
- Usage example
- Edge cases / gotchas
Output in Markdown.`
  }
});
```

**Restricted Assistant:**
```typescript
const session = await client.createSession({
  systemMessage: {
    mode: "replace",
    content: `You are a helpful assistant for an internal developer portal.
RULES:
- Only discuss topics related to our codebase
- Never execute shell commands
- Never modify files outside /src
- If asked about topics outside your scope, politely decline`
  },
  excludedTools: ["shell", "webFetch"],
});
```

## Message Strategies

### Chain of Thought
```typescript
await session.send(`
Think step by step:
1. Read the error message
2. Identify the root cause
3. Find the relevant file
4. Propose a fix
5. Verify the fix doesn't break anything

Error: ${errorMessage}
`);
```

### Few-Shot Examples
```typescript
await session.send(`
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
`);
```

### Structured Output
```typescript
await session.send(`
Analyze this code and respond in JSON format:
{
  "bugs": [{"line": number, "description": string, "severity": "high"|"medium"|"low"}],
  "suggestions": [string],
  "overall_quality": number // 1-10
}

Code:
${code}
`);
```

## Temperature and Model Selection

Different tasks benefit from different models:

| Task | Recommended Model | Why |
|------|------------------|-----|
| Code generation | `gpt-5` | Highest quality reasoning |
| Quick fixes | `gpt-5-mini` | Fast, good enough |
| Creative writing | `gpt-5` | Better creativity |
| Data extraction | `gpt-5-mini` | Structured, fast |
| Security analysis | `gpt-5` | Needs deep reasoning |
