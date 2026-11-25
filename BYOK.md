# BYOK (Bring Your Own Key)

Use your own API keys from a model provider. BYOK doesn't need a GitHub Copilot subscription for inference, and your provider bills the usage.

Since v3.0.0 the core SDKs (Node.js, Python, Go, .NET) configure BYOK with **named provider connections** and optional **model definitions**. The single `provider` option from v2.x is gone in the core SDKs. The 36 additional SDKs still accept the legacy single `provider` and also support named providers.

## Supported providers

| Provider | `type` value | Notes |
|----------|--------------|-------|
| OpenAI | `"openai"` | OpenAI API and OpenAI-compatible endpoints |
| Microsoft Foundry / Azure OpenAI | `"openai"` or `"azure"` | Use `"openai"` for `/openai/v1/` endpoints; use `"azure"` for native Azure endpoints |
| Anthropic | `"anthropic"` | Claude models |
| Google | `"google"` | Gemini models through Google's native Gemini Interactions API (experimental) |
| Ollama | `"openai"` | Local models through the OpenAI-compatible API |
| Microsoft Foundry Local | `"openai"` | Local models through the OpenAI-compatible API |
| Other OpenAI-compatible | `"openai"` | vLLM, LiteLLM, and similar |

## How it fits together (core SDKs)

- `inference.providers`: connections. Each has a `name`, `type`, `baseUrl`, and credentials (`apiKey`, `apiKeyCommand`, `bearerToken`, or `bearerTokenProvider`), plus optional `wireApi` (`"completions"` or `"responses"`) and `transport` (`"http"` or `"websockets"`).
- `inference.models`: optional model definitions. Each references a connection by `provider` and has an `id`; select it as `provider/id` (for example `gateway/chat`). `wireModel` sets the model or deployment name sent to the provider.
- `inference.defaultProvider`: optional pass-through connection for unqualified model names. It requires Copilot API (CAPI) models to be disabled.
- `github.capi.enabled: false`: keep a BYOK-only catalog. Adding a provider no longer turns off Copilot API models by itself.
- `model` is required with BYOK.

## Node.js / TypeScript

```typescript
import { approveAll, CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "gateway/chat",
    permissions: { onRequest: approveAll },
    inference: {
        providers: [
            {
                name: "gateway",
                type: "openai",
                baseUrl: "https://models.example.com/v1",
                apiKey: process.env.MODEL_API_KEY,
            },
        ],
        models: [{ provider: "gateway", id: "chat", wireModel: "my-deployment" }],
    },
    github: { capi: { enabled: false } },
});
```

## Python

```python
import os

from copilot import CopilotClient
from copilot.session import PermissionHandler

client = CopilotClient(mode="coding-agent")
await client.start()

session = await client.create_session(
    model="gateway/chat",
    permissions={"on_request": PermissionHandler.approve_all},
    inference={
        "providers": [
            {
                "name": "gateway",
                "type": "openai",
                "base_url": "https://models.example.com/v1",
                "api_key": os.environ["MODEL_API_KEY"],
            }
        ],
        "models": [{"provider": "gateway", "id": "chat", "wire_model": "my-deployment"}],
    },
    github={"capi": {"enabled": False}},
)
```

## Go

```go
session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
	Model:       "gateway/chat",
	Permissions: copilot.SessionPermissionOptions{OnRequest: copilot.PermissionHandler.ApproveAll},
	Inference: copilot.SessionInferenceOptions{
		Providers: []copilot.NamedProviderConfig{{
			Name:    "gateway",
			Type:    "openai",
			BaseURL: "https://models.example.com/v1",
			APIKey:  os.Getenv("MODEL_API_KEY"),
		}},
		Models: []copilot.ProviderModelConfig{{Provider: "gateway", ID: "chat", WireModel: "my-deployment"}},
	},
	GitHub: copilot.SessionGitHubOptions{Capi: &copilot.CapiSessionOptions{Enabled: copilot.Bool(false)}},
})
```

## .NET

```csharp
using Microsoft.Copilot;

#pragma warning disable MCPSDK001 // Named providers are experimental.
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "gateway/chat",
    Permissions = new SessionPermissionOptions { OnRequest = PermissionHandler.ApproveAll },
    Inference = new SessionInferenceOptions
    {
        Providers = [new NamedProviderConfig
        {
            Name = "gateway",
            Type = "openai",
            BaseUrl = "https://models.example.com/v1",
            ApiKey = Environment.GetEnvironmentVariable("MODEL_API_KEY"),
        }],
        Models = [new ProviderModelConfig { Provider = "gateway", Id = "chat", WireModel = "my-deployment" }],
    },
    GitHub = new SessionGitHubOptions { Capi = new CapiSessionOptions { Enabled = false } },
});
#pragma warning restore MCPSDK001
```

## Pass-through gateway (no model definitions)

For a gateway that accepts any model name, set a default connection and select the model directly. The selected ID is reported as `gateway/deployment`:

```typescript
const session = await client.createSession({
    model: "deployment",
    github: { capi: { enabled: false } },
    inference: {
        providers: [
            {
                name: "gateway",
                type: "openai",
                baseUrl: "https://models.example.com/v1",
                apiKey: process.env.MODEL_API_KEY,
            },
        ],
        defaultProvider: "gateway",
    },
});
```

## Provider examples

```typescript
// Azure OpenAI (native Azure endpoint)
{ name: "byok", type: "azure", baseUrl: "https://my-resource.openai.azure.com", apiKey: process.env.AZURE_OPENAI_KEY, azure: { apiVersion: "2024-10-21" } }

// Microsoft Foundry (OpenAI-compatible endpoint)
{ name: "byok", type: "openai", baseUrl: "https://<resource-name>.openai.azure.com/openai/v1/", apiKey: process.env.FOUNDRY_API_KEY, wireApi: "responses" }

// Anthropic
{ name: "byok", type: "anthropic", baseUrl: "https://api.anthropic.com", apiKey: process.env.ANTHROPIC_API_KEY }

// Ollama (local, no API key)
{ name: "byok", type: "openai", baseUrl: "http://localhost:11434/v1" }
```

## Credentials

Credential precedence on a connection is `bearerTokenProvider`, then `bearerToken`, then `apiKeyCommand`, then `apiKey`.

- `bearerToken` is a static token; the SDK does not refresh it.
- `bearerTokenProvider` is a callback that returns a token for each request and owns caching and refresh. Callback errors fail the request instead of falling back to static credentials.
- `apiKeyCommand` runs a command before each provider request to get a fresh key.

BYOK has no built-in Microsoft Entra ID or managed identity sign-in. To use Entra tokens, acquire them yourself and supply them with `bearerTokenProvider`; see [Azure Managed Identity](Setup-Azure-Managed-Identity).

Credentials are not saved with the session. Supply providers again when you resume a session after a runtime restart, and re-register callbacks on every resume.

## Additional SDKs (36 languages)

The legacy single `provider` option still works. The SDK maps it to a named `"default"` connection that is also the default provider, with Copilot API models turned off, which matches v2 behavior. Java example:

```java
Types.ProviderConfig provider = new Types.ProviderConfig();
provider.type = "openai";
provider.baseUrl = "http://localhost:11434/v1";

CopilotSession session = client.createSession(
    new SessionConfig().model("llama3").provider(provider)
);
```

Named providers and model definitions are available too:

```java
CopilotSession session = client.createSession(new SessionConfig()
    .model("gateway/chat")
    .providers(List.of(new Types.NamedProviderConfig("gateway", "https://models.example.com/v1")
        .apiKeyCommand("print-model-key")
        .wireApi("responses")))
    .models(List.of(new Types.ProviderModelConfig("gateway", "chat")
        .wireModel("my-deployment")
        .maxOutputTokens(8192)))
    .capi(new Types.CapiConfig(false)));
```

Option names follow each language (for example `providers`, `models`, `default_provider`, and `capi` in Rust). See each SDK's README.

## Limitations

- Only models your provider supports are available.
- Rate limits and usage tracking come from your provider, not GitHub Copilot.
- BYOK requests don't count against Copilot premium request quotas.

## More detail

- [BYOK guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/auth/byok.md): every field, Google and Foundry Local setup, custom model listing, and troubleshooting
- [v2 breaking changes: named providers](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md#named-provider-connections-and-model-definitions)
