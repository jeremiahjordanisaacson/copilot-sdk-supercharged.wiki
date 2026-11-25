# Security

## Supply chain

### Trusted publishing

npm, PyPI, NuGet, RubyGems, and crates.io publish through trusted publishing. Each publish job exchanges its GitHub Actions OIDC token for a short-lived registry credential, so the repository stores no long-lived API keys for these registries.

| Registry | Workflow | Credential |
|----------|----------|------------|
| npm | `npm-publish.yml` | OIDC trusted publishing, with npm provenance |
| PyPI | `pypi-publish.yml` | OIDC trusted publishing through `pypa/gh-action-pypi-publish`, with PEP 740 attestations |
| NuGet | `nuget-publish.yml` | `NuGet/login` exchanges the OIDC token for a one-hour API key |
| RubyGems | `rubygems-publish.yml` | `rubygems/configure-rubygems-credentials` issues a short-lived credential |
| crates.io | `cargo-publish.yml` | `rust-lang/crates-io-auth-action` issues a temporary token, revoked when the job ends |

The RubyGems and crates.io workflows have a `dry_run` input that checks that the registry issues credentials without publishing anything. The pub.dev workflow also uses OIDC, once the package exists on pub.dev. The Maven Central, Clojars, Hex, Hackage, CPAN, LuaRocks, and Packagist workflows still authenticate with repository secrets.

### Build provenance

Every publish workflow except npm and PyPI runs [`actions/attest-build-provenance`](https://github.com/actions/attest-build-provenance) to create a [SLSA](https://slsa.dev/) build provenance attestation for the artifact it builds. The attestation proves the file was built by this repository's GitHub Actions workflow. Verify a downloaded package with the GitHub CLI, for example the RubyGems package:

```bash
gh attestation verify copilot-sdk-supercharged-3.1.1.gem \
  --repo jeremiahjordanisaacson/copilot-sdk-supercharged
```

In the NuGet, crates.io, Maven Central, and pub.dev workflows, a failed attestation step doesn't stop the release, so check that an attestation exists before you depend on it.

### Dependency updates

Dependabot ([`.github/dependabot.yaml`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/.github/dependabot.yaml)) opens weekly version updates for minor and patch releases. Major version bumps are ignored and applied by hand. It covers:

- npm in `nodejs/`, `test/harness/`, and `java/scripts/codegen/`
- uv in `python/`
- Go modules in `go/`
- NuGet in `dotnet/`
- Maven in `java/`

The Copilot runtime packages (`@github/copilot` and the platform runtime packages) are excluded because they move with upstream syncs. GitHub Actions aren't part of the version updates; security alerts for actions still come from the dependency graph.

### Code scanning

CodeQL ([`codeql.yml`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/.github/workflows/codeql.yml)) runs on every pull request to `main`, on every push to `main`, and weekly. It analyzes eight language groups: JavaScript and TypeScript, Python, Go, C#, Java and Kotlin, Ruby, Swift, and C and C++.

## Authentication

### Token handling

- Never hardcode tokens in source code.
- Use environment variables. The runtime checks `COPILOT_GITHUB_TOKEN`, then `GH_TOKEN`, then `GITHUB_TOKEN`. With a standalone runtime server, set the token on the server process.
- For BYOK, keep provider keys in a secret store. Each named provider takes `bearerTokenProvider`, `bearerToken`, `apiKeyCommand`, or `apiKey`, in that order of precedence. Callbacks and commands fetch a fresh credential before each request. Credentials aren't saved in session history, so supply them again when you resume a session. See [BYOK](BYOK) and [Azure Managed Identity](Setup-Azure-Managed-Identity).
- For MCP servers that use legacy configuration credentials, v3.1.0 adds a secret store. `client.rpc.mcp.secrets.save` keeps the credential in the OS keychain, or in the runtime's file backend when `usedKeychain` comes back `false`. Never log the value. This API is experimental and needs Copilot CLI 1.0.116 or newer.

### Per-session identity

In a multi-user app, give each session its own GitHub identity:

```typescript
const session = await client.createSession({
    model: "auto",
    github: { token: userToken }, // this session runs as this user
});
```

For short-lived tokens, use `github.tokenProvider` instead; it can't be combined with `github.token`. See [Multi-Tenant Architecture](Multi-Tenant-Architecture).

## Least privilege

### Choose the client mode

Every client declares a mode. `coding-agent` turns on CLI-like coding tools, including tools that can read and write the host filesystem, and suits a single user's coding assistant. For a service that handles more than one user, use `empty`, which turns off ambient tools so each session opts in to what it needs:

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "empty" });

const session = await client.createSession({
    model: "auto",
    tools: {
        availableTools: ["custom:lookupOrder", "custom:createTicket"],
    },
    github: { token: user.githubToken },
});
```

### Limit tools

`tools.availableTools` is an allowlist and `tools.excludedTools` a blocklist; an exclusion always wins. Both accept bare names and source-qualified patterns such as `builtin:view`, `custom:*`, and `mcp:<server>-<tool>`. To keep a coding-agent session from running shell commands or fetching URLs:

```typescript
const session = await client.createSession({
    model: "auto",
    // The shell tool is "bash" on Linux and macOS and "powershell" on Windows.
    tools: { excludedTools: ["bash", "powershell", "web_fetch"] },
});
```

Tool filters decide which tools exist. They don't grant permission. The 36 additional SDKs keep their flat option names (for example `excludedTools` or `excluded_tools`); see each SDK's README.

### Handle permission requests

`permissions.onRequest` runs before each tool execution. Without a handler, permission requests stay pending until your app resolves them; they aren't approved or denied automatically. `approveAll` approves everything, and it throws when the session fetches managed settings. A custom handler can apply your own rules:

```typescript
const session = await client.createSession({
    model: "auto",
    permissions: {
        onRequest: (request) => {
            if ("managedApprovalRequired" in request && request.managedApprovalRequired === true) {
                return { kind: "no-result" }; // leave it for a person to confirm
            }
            if (request.kind === "shell") {
                return { kind: "reject", feedback: "Shell commands are not allowed." };
            }
            return { kind: "approve-once" };
        },
    },
});
```

### Isolate the runtime

- In-process hosting, the core SDKs' default, is not a sandbox and gives no crash isolation: a native runtime crash can end your application. To run the runtime in a child process, use `RuntimeConnection.forSpawnedStdio()` or set `COPILOT_SDK_DEFAULT_CONNECTION=stdio`.
- A standalone runtime server (`copilot-runtime --server`) accepts only loopback connections by default. Binding to another address with `--host` requires a `COPILOT_CONNECTION_TOKEN`, which clients pass as `connectionToken`. The connection is plaintext JSON-RPC over TCP with no TLS, so keep it on a private network or behind an authenticating reverse proxy. See [Backend Services](Setup-Backend-Services).

## Reporting vulnerabilities

Don't report security vulnerabilities in public issues, discussions, or pull requests. Open a [private security advisory](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/security/advisories/new) instead. The maintainers aim to acknowledge reports within 48 hours, and fixes go into the latest release. See [SECURITY.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/SECURITY.md) for what to include in a report.
