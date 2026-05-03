# Authentication

## Methods

### 1. GitHub Signed-in User (Default)
Uses stored OAuth credentials from `copilot` CLI login:
```bash
copilot auth login
```

### 2. Environment Variables
Set one of:
- `COPILOT_GITHUB_TOKEN`
- `GH_TOKEN`
- `GITHUB_TOKEN`

### 3. OAuth GitHub App
Pass user tokens from your GitHub OAuth app when creating sessions.

### 4. Per-Session Auth Tokens
Scope auth tokens per session for multi-tenant apps:
> **Node.js / TypeScript** -- `nodejs/src/client.ts`

```typescript
const session = await client.createSession({
  authToken: userSpecificToken,
});
```

### 5. BYOK (Bring Your Own Key)
Use your own API keys from supported LLM providers — no GitHub auth required:

> **Node.js / TypeScript** -- `nodejs/src/client.ts`

```typescript
const client = new CopilotClient({
  provider: {
    type: "openai",
    baseUrl: "https://api.openai.com/v1",
    apiKey: process.env.OPENAI_API_KEY,
  },
});
```

Supported BYOK providers:
- OpenAI
- Azure AI Foundry
- Anthropic

See the [BYOK documentation](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/auth/byok.md) for setup instructions.

## Billing

SDK usage counts toward your Copilot premium request quota. See [GitHub Copilot pricing](https://github.com/features/copilot#pricing) for details. BYOK usage is billed by your LLM provider.
