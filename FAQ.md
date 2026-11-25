# FAQ

## Which version is current?

v3.1.1 (2026-11-24), a fix release. The Erlang and Elixir SDKs now complete the handshake with a real Copilot CLI, and install instructions are corrected across the SDK READMEs. v3.1.0, released the same day, added the MCP secret store, plugin extension approvals, and image answers for ask-user to all 40 SDKs. See [Home](Home) for the summary and [Changelog](Changelog) for history.

## Do I need a GitHub Copilot subscription?

Yes, **unless you use BYOK** (Bring Your Own Key). With BYOK you configure your own model provider keys and don't need GitHub authentication for inference. For standard use, see [GitHub Copilot pricing](https://github.com/features/copilot#pricing), which includes a free tier with limited usage.

## How does billing work?

The same way as the Copilot CLI: each prompt counts toward your premium request quota. See [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests). With BYOK, your model provider bills you instead.

## Which Copilot CLI version do I need?

Copilot CLI **1.0.113 or newer**, which speaks SDK protocol 4. The experimental MCP secret store and plugin extension approval RPCs need **1.0.116 or newer**; older runtimes reject them as unknown methods. v3.1.1 still pins the core SDK runtime at 1.0.113, so point the SDK at a newer CLI (for example with `COPILOT_CLI_PATH`) to use those two features.

## Do I need to install the Copilot CLI separately?

It depends on the SDK:

- **Node.js:** no. The runtime installs with the SDK through an optional `@microsoft/copilot-sdk-<platform>` package.
- **.NET:** no. The package downloads the CLI runtime at build time.
- **Python:** install the CLI or set `COPILOT_CLI_PATH`, or let the published package download its pinned runtime with `python -m copilot download-runtime --in-process`.
- **Go:** install the CLI and set `COPILOT_CLI_PATH`, or embed the runtime with `go tool bundler`. Go does not search `PATH`.
- **The 36 additional SDKs:** yes. Put the CLI on `PATH`, set `COPILOT_CLI_PATH`, or pass the SDK's CLI path option (Rust always needs `cli_path`).

See [Installation](Installation).

## I'm on v2.x. Will my code still work?

- **Core SDKs (Node.js, Python, Go, .NET):** no. v3.0.0 moved them to Microsoft Copilot SDK 2.0, which requires an explicit client mode, groups options, and replaces the single BYOK `provider` with named providers. Follow the [Migration Guide](Migration-Guide).
- **The 36 additional SDKs:** yes. They keep their APIs and translate them to protocol 4 internally. Upgrade the Copilot CLI to 1.0.113 or newer; v2.x SDKs fail at startup against a current CLI.

## What tools are enabled by default?

It depends on the client mode. In `coding-agent` mode (required explicitly in the core SDKs, the default in the additional SDKs) the agent gets CLI-like coding tools, including file system operations, Git operations, and web requests. In `empty` mode, ambient tools and optional CLI behavior are off, and each session must enable what it needs. You can narrow tools further with available and excluded tool lists. See [Tools and Skills](Tools-and-Skills).

## Can I use custom agents, skills, or tools?

Yes, in all 40 SDKs. Define tools with JSON Schema parameters, load skills from directories, and configure custom agents per session. See [Tools and Skills](Tools-and-Skills), [Skills](Skills), and [Custom Agents](Custom-Agents).

## What models are supported?

All models available through the Copilot runtime for your account, plus models you configure with BYOK. Call `listModels()` (`list_models()` in Python, `ListModels` in Go, `ListModelsAsync` in .NET) to see them at runtime.

## Does the SDK support BYOK?

Yes. Core SDKs use named providers (`inference.providers`, `inference.models`, `inference.defaultProvider`). The additional SDKs keep the legacy single `provider` option and also support named providers. Supported provider types are `openai`, `azure`, `anthropic`, and `google` (experimental). See [BYOK](BYOK).

## Are there known issues?

The Erlang and Elixir transport issue is fixed in v3.1.1. Before v3.1.1, neither SDK could talk to a real Copilot CLI: the CLI port wasn't owned by the process that read JSON-RPC, so the Erlang SDK never completed the handshake and the Elixir SDK's first request hung. In v3.1.1 the JSON-RPC process owns the CLI port in both SDKs, and both CI jobs run end-to-end tests against the real CLI binary. If you use either SDK, upgrade to v3.1.1.

For other problems, see [Troubleshooting](Troubleshooting).

## How is feature parity enforced?

`scripts/verify-sdk-coverage.mjs` checks that each of the 36 additional SDKs implements 13 required RPC methods and 87 features, and that it declares SDK protocol 4. The "CI: SDK Feature Parity" workflow runs it on every pull request and push to main, so a parity gap fails CI.

## Is the SDK production-ready?

The SDK is in public preview. It works for development and testing, but it may not yet be suitable for production use, and APIs can change.

## How do I report issues?

Open an issue at [github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).

## What's the relationship to the official SDK?

This is a community fork of [github/copilot-sdk](https://github.com/github/copilot-sdk), which is becoming the Microsoft Copilot SDK. The fork's four core SDKs (Node.js, Python, Go, .NET) track upstream's Microsoft Copilot SDK 2.0 code, and the fork adds 36 more language SDKs, including its own Java and Rust SDKs. Upstream changes are synced regularly and ported to every SDK. See [Comparison with Official SDK](Comparison-With-Official-SDK).
