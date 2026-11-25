# Authentication

The SDK supports several ways to authenticate. Pick the one that fits your deployment.

| Method | Use case | Copilot subscription required |
|--------|----------|-------------------------------|
| [Signed-in user](#1-signed-in-user-default) | Interactive apps where users sign in with GitHub | Yes |
| [OAuth GitHub App token](#2-oauth-github-app-token) | Apps acting on behalf of users | Yes |
| [Environment variables](#3-environment-variables) | CI/CD, automation, server-to-server | Yes |
| [Per-session tokens](#4-per-session-tokens) | Multi-user services where each session has its own identity | Yes |
| [Server-to-server tokens](#5-server-to-server-tokens) | Organization-attributed automation | No user subscription; organization policy required |
| [BYOK](#6-byok-bring-your-own-key) | Your own model provider keys | No |

Examples below use the core SDK APIs (v3.x, grouped options). The 36 additional SDKs expose the same choices as flat options; see the note at the end.

## 1. Signed-in user (default)

The user signs in once with the Copilot CLI:

```bash
copilot login
```

Credentials are stored in the system keychain, and the SDK uses them automatically:

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

// Default: uses logged-in user credentials
const client = new CopilotClient({ mode: "coding-agent" });
```

## 2. OAuth GitHub App token

Pass a user access token from your OAuth GitHub App and turn off the stored-credential fallback.

**Node.js / TypeScript**

```typescript
const client = new CopilotClient({
    mode: "coding-agent",
    github: {
        token: userAccessToken,
        useLoggedInUser: false,
    },
});
```

**Python**

```python
client = CopilotClient(mode="coding-agent", github={"token": user_access_token, "use_logged_in_user": False})
await client.start()
```

**Go**

```go
client := copilot.NewClient(&copilot.ClientOptions{
	Mode: copilot.ModeCodingAgent,
	GitHub: copilot.ClientGitHubOptions{
		Token:           userAccessToken,
		UseLoggedInUser: copilot.Bool(false),
	},
})
```

**.NET**

```csharp
using Microsoft.Copilot;

await using var client = new CopilotClient(new CopilotClientOptions
{
    Mode = CopilotClientMode.CodingAgent,
    GitHub = new ClientGitHubOptions
    {
        Token = userAccessToken,
        UseLoggedInUser = false
    }
});
```

Supported token types: `gho_` (OAuth user access tokens), `ghu_` (GitHub App user access tokens), and `github_pat_` (fine-grained personal access tokens). Classic `ghp_` tokens are not supported. See [GitHub OAuth](Setup-GitHub-OAuth).

## 3. Environment variables

Set one of these (in priority order). No code changes are needed:

1. `COPILOT_GITHUB_TOKEN` (recommended for explicit Copilot use)
2. `GH_TOKEN` (GitHub CLI compatible)
3. `GITHUB_TOKEN` (GitHub Actions compatible)

## 4. Per-session tokens

For multi-user services, give each session its own GitHub identity. The session token is independent of the client token and decides the identity used for content exclusion, model routing, and quota checks.

```typescript
const session = await client.createSession({
    github: { token: userSpecificToken },
});
```

For rotating credentials, supply a token provider instead (never both). Every token result must include `expiresIn`, the seconds remaining, and more than one hour must remain after the runtime validates it:

```typescript
const session = await client.createSession({
    github: {
        tokenProvider: async ({ host, sessionId, reason }) => {
            const token = await acquireGitHubToken({ host, sessionId, reason });
            return {
                kind: "token",
                accessToken: token.value,
                expiresIn: token.secondsRemaining,
            };
        },
    },
});
```

See [Multi-Tenant Architecture](Multi-Tenant-Architecture).

## 5. Server-to-server tokens

Use GitHub Actions or GitHub App installation tokens for organization-attributed automation. See [Server-to-server authentication](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/auth/server-to-server-tokens.md).

## 6. BYOK (Bring Your Own Key)

Use your own keys from OpenAI, Microsoft Foundry or Azure OpenAI, Anthropic, Google (experimental), or any OpenAI-compatible endpoint. BYOK bypasses GitHub Copilot authentication for inference. See [BYOK](BYOK).

## Authentication priority

When several credentials are available, the SDK uses them in this order:

1. An explicit token passed to the SDK client or session configuration
2. A direct Copilot API token: `GITHUB_COPILOT_API_TOKEN` with `COPILOT_API_URL`
3. Environment variable tokens: `COPILOT_GITHUB_TOKEN`, then `GH_TOKEN`, then `GITHUB_TOKEN`
4. Stored OAuth credentials from a previous `copilot` CLI login
5. GitHub CLI (`gh auth`) credentials

## Disabling auto-login

Set `github.useLoggedInUser` to `false` (`use_logged_in_user` in Python, `UseLoggedInUser` in Go and .NET) to stop the SDK from using stored credentials or `gh` credentials. This also ignores environment variable tokens such as `COPILOT_GITHUB_TOKEN`, so pass a token explicitly.

When you attach to an existing runtime with `RuntimeConnection.forTcp(host, port)`, client-level `github.token` and `github.useLoggedInUser` are rejected. Configure authentication on the runtime itself, or use per-session tokens.

## Additional SDKs

The 36 additional SDKs keep flat option names. For example, Java uses `new CopilotClientOptions().githubToken(token).useLoggedInUser(false)` and `new SessionConfig().gitHubToken(token)`, and Rust uses `github_token` and `use_logged_in_user`. Check each SDK's README for its exact names.

## Billing

SDK usage counts toward your Copilot premium request quota. See [GitHub Copilot pricing](https://github.com/features/copilot#pricing). BYOK usage is billed by your model provider.

## More detail

- [Authenticate Copilot SDK](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/auth/authenticate.md) (examples in every core language)
- [BYOK guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/auth/byok.md)
