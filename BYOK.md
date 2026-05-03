# BYOK (Bring Your Own Key)

Use your own API keys from supported LLM providers — no GitHub Copilot subscription required.

## Supported Providers

| Provider | Config Type |
|----------|-------------|
| **OpenAI** | `openai` |
| **Azure AI Foundry** | `azure` |
| **Anthropic** | `anthropic` |

## Configuration

### Node.js
```typescript
const client = new CopilotClient({
  provider: {
    type: "openai",
    baseUrl: "https://api.openai.com/v1",
    apiKey: process.env.OPENAI_API_KEY,
  },
});
```

### Python
```python
client = CopilotClient(provider={
    "type": "openai",
    "base_url": "https://api.openai.com/v1",
    "api_key": os.environ["OPENAI_API_KEY"],
})
```

### Go
```go
client, _ := copilot.NewClient(copilot.ClientOptions{
    Provider: &copilot.ProviderConfig{
        Type:    "openai",
        BaseURL: "https://api.openai.com/v1",
        APIKey:  os.Getenv("OPENAI_API_KEY"),
    },
})
```

## Azure AI Foundry
```typescript
const client = new CopilotClient({
  provider: {
    type: "azure",
    baseUrl: "https://your-resource.openai.azure.com",
    apiKey: process.env.AZURE_API_KEY,
  },
});
```

## Anthropic
```typescript
const client = new CopilotClient({
  provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY,
  },
});
```

## Limitations

- BYOK uses **key-based authentication only**
- Microsoft Entra ID (Azure AD), managed identities, and third-party identity providers are **not supported**
- Model availability depends on your provider plan
