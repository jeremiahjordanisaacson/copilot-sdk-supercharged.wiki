# GitHub Copilot SDK Supercharged

Welcome to the wiki for **copilot-sdk-supercharged**: 40 languages, one SDK, agents for every app.

> **Trusted by 100,000+ developers globally and growing daily.**

The SDK gives your application the same agent runtime that powers the Copilot CLI. You define the agent's behavior; Copilot handles planning, tool calls, file edits, and more. All 40 SDKs talk to the Copilot runtime over JSON-RPC using **SDK protocol 4**.

> ⭐ If the SDK is useful to you, [star the repo](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/stargazers). It helps others find it.

## Current release: v3.1.1

v3.1.1 (2026-11-24) is a fix release. There are no API changes outside the Erlang and Elixir SDKs.

- **Erlang and Elixir connect to a real Copilot CLI**: in both SDKs the JSON-RPC process now owns the CLI port, so the Erlang SDK completes the handshake and the Elixir SDK's first request no longer hangs. Before this release, neither SDK could talk to a real CLI.
- **Erlang permissions and plan approvals**: `permission.requested` events are answered with `session.permissions.handlePendingPermissionRequest` (SDK protocol 4), and the new `on_exit_plan_mode_request` option answers plan approval requests.
- **Real CLI tests**: the Erlang and Elixir CI jobs now run end-to-end tests against the real Copilot CLI binary.
- **Install docs**: install instructions are fixed across the SDK READMEs, including a working Java Quick Start pinned to 3.1.1, the Rust crate version (`"3.1"`), Erlang as a rebar3 project application (it isn't on Hex), and from-clone steps for SDKs that aren't in a registry yet. See [Installation](Installation).
- **Parity in CI**: the new "CI: SDK Feature Parity" workflow runs `scripts/verify-sdk-coverage.mjs` on every pull request and push to main.

### v3.1.0 highlights

v3.1.0 (2026-11-24) syncs with Microsoft Copilot SDK 2.0.3-preview.0 and ports the new public APIs to all 40 SDKs. Existing handlers compile unchanged.

- **MCP secret store** (experimental): `mcp.secrets.save`, `mcp.secrets.delete`, and `mcp.secrets.deleteServer` store legacy MCP configuration credentials in the OS keychain (or the runtime's file backend) and remove them by secret or by server.
- **Plugin extension approvals** (experimental): `permissions.extensionApprovals.grant`, `list`, and `revoke` persist the approval for a live extension permission request, list persisted approvals, and revoke one installation's approval.
- **Image answers for ask-user**: user input requests carry `imageAttachmentConstraints` when the runtime accepts images, and handlers can answer with base64 image `attachments`. Text-only handlers keep working.
- **Ask-user works everywhere**: 18 additional SDKs whose ask-user handler was missing or never reached by `userInput.request` now answer it.
- **Elicitation metadata**: in the SDKs that dispatch elicitation requests, handlers receive the runtime's `requestId` and `_meta`, and a result's `_meta` goes back unchanged.
- **Publishing**: npm, PyPI, NuGet, RubyGems, and crates.io publish through trusted publishing (OIDC) with no stored API keys.
- **Parity checks**: `scripts/verify-sdk-coverage.mjs` now checks 87 features and 13 RPC methods in every additional SDK.

The secret store and extension approval RPCs need **Copilot CLI 1.0.116 or newer**, and image answers appear only when the runtime accepts images. Everything else works with Copilot CLI 1.0.113 or newer.

Release history: [Changelog](Changelog) and the [repo CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

### Upgrading from v2.x

v3.0.0 moved all 40 SDKs to SDK protocol 4 and moved the core SDKs (Node.js, Python, Go, .NET) to Microsoft Copilot SDK 2.0, which has breaking API changes. Read the **[Migration Guide](Migration-Guide)** before you upgrade. The 36 additional SDKs keep their existing APIs; they only need Copilot CLI 1.0.113 or newer.

## Requirements at a glance

| Item | Requirement |
|------|-------------|
| Copilot runtime | Copilot CLI 1.0.113 or newer (SDK protocol 4) |
| MCP secret store and extension approvals | Copilot CLI 1.0.116 or newer |
| Node.js SDK | Runtime installed with the SDK through an optional `@microsoft/copilot-sdk-<platform>` package |
| .NET SDK | Downloads the CLI runtime at build time |
| Python, Go, and the 36 additional SDKs | Install the Copilot CLI or set `COPILOT_CLI_PATH`. Python can also run `python -m copilot download-runtime --in-process` |
| Account | A GitHub Copilot subscription, or [BYOK](BYOK) |

Details for every language: [Installation](Installation).

## Getting Started
- [Getting Started](Getting-Started)
- [Installation (all 40 languages)](Installation)
- [Quick Start: All 40 Languages](Quick-Start-All-Languages)
- [Architecture](Architecture)
- [Migration Guide (v2.x to v3.x)](Migration-Guide)

## Authentication & Setup
- [Authentication Overview](Authentication)
- [BYOK (Bring Your Own Key)](BYOK)
- [Bundled CLI Setup](Setup-Bundled-CLI)
- [Local CLI Setup](Setup-Local-CLI)
- [GitHub OAuth](Setup-GitHub-OAuth)
- [Azure Managed Identity](Setup-Azure-Managed-Identity)
- [Backend Services](Setup-Backend-Services)
- [Scaling](Setup-Scaling)

## Features
- [Session Lifecycle](Session-Lifecycle)
- [Session Persistence](Session-Persistence)
- [Streaming Events](Streaming-Events)
- [Tools & Skills](Tools-and-Skills)
- [Skills](Skills)
- [Hooks](Hooks)
  - [Pre-Tool Use](Hooks-Pre-Tool-Use)
  - [Post-Tool Use](Hooks-Post-Tool-Use)
  - [Session Lifecycle Hooks](Hooks-Session-Lifecycle)
  - [User Prompt Submitted](Hooks-User-Prompt-Submitted)
  - [Error Handling](Hooks-Error-Handling)
- [Custom Agents](Custom-Agents)
- [Agent Loop](Agent-Loop)
- [Steering & Queueing](Steering-and-Queueing)
- [Image Input](Image-Input)
- [MCP Server Integration](MCP-Server-Integration)

## Observability
- [OpenTelemetry](OpenTelemetry)

## Integrations
- [Microsoft Agent Framework](Microsoft-Agent-Framework)

## Reference
- [SDK Reference (all 40 languages)](SDK-Reference)
- [Event Envelope Schema](Event-Envelope-Schema)
- [Glossary](Glossary)

## Troubleshooting
- [Troubleshooting](Troubleshooting)
- [Debugging](Debugging)
- [Compatibility](Compatibility)
- [MCP Debugging](MCP-Debugging)

## Production
- [Error Handling](Error-Handling)
- [Rate Limiting](Rate-Limiting)
- [Multi-Tenant Architecture](Multi-Tenant-Architecture)
- [Deployment Guide](Deployment-Guide)
- [Webhooks & Event Forwarding](Webhooks-and-Notifications)

## Advanced
- [Performance Best Practices](Performance-Best-Practices)
- [Recipes & Examples](Recipes)
- [Testing Guide](Testing-Guide)
- [Comparison with Official SDK](Comparison-With-Official-SDK)

## Techniques
- [Prompt Engineering](Prompt-Engineering)

## Security
- [Security](Security)

## Community
- [FAQ](FAQ)
- [Contributing](Contributing)
- [Changelog](Changelog)
- [Translations](Language-Selector)

## External
- [External Resources & Official Docs](External-Resources)

## Package Registries

The README badges track these registries:

| Registry | Package |
|----------|---------|
| [npm](https://www.npmjs.com/package/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [PyPI](https://pypi.org/project/copilot-sdk-supercharged/) | `copilot-sdk-supercharged` |
| [crates.io](https://crates.io/crates/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [NuGet](https://www.nuget.org/packages/CopilotSDK.Supercharged) | `CopilotSDK.Supercharged` |
| [Maven Central](https://central.sonatype.com/artifact/io.github.jeremiahjordanisaacson/copilot-sdk-supercharged) | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` |
| [RubyGems](https://rubygems.org/gems/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [Hex](https://hex.pm/packages/copilot_sdk_supercharged) | `copilot_sdk_supercharged` |
| [Clojars](https://clojars.org/net.clojars.jeremiahisaacson/copilot-sdk-supercharged) | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` |
| [LuaRocks](https://luarocks.org/modules/jeremiahisaacson/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |

The Go module is `github.com/microsoft/copilot-sdk/go/v2`. The Hex package is the Elixir SDK; the Erlang SDK isn't on Hex. The other SDKs install with their language's own tooling or from a clone; see [Installation](Installation).
