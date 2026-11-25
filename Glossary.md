# Glossary

Terms used across the wiki and the SDK docs, current as of v3.1.1.

| Term | Definition |
|------|-----------|
| **Additional SDKs** | The 36 SDKs this fork adds beyond the four core SDKs, including Java and Rust. They start the Copilot CLI as a child process (or attach to a CLI server) and translate their existing flat options into the SDK protocol 4 payload, so their public APIs didn't break in v3.0.0. |
| **Agent** | An AI assistant that can plan, reason, and call tools to complete a task. |
| **Auto** | The `auto` model value. Copilot picks the model for each request, and an optional Auto tier sets the routing preference. |
| **BYOK** | Bring Your Own Key. Sessions send model requests to your own provider (OpenAI, Microsoft Foundry or Azure OpenAI, Anthropic, and others) through named providers instead of the Copilot API. See [BYOK](BYOK). |
| **CAPI** | Copilot API, the GitHub service that serves Copilot models. Set `github.capi.enabled` to `false` for a BYOK-only session. |
| **Client mode** | A required client option since v3.0.0. `coding-agent` turns on CLI-like coding tools and defaults, including tools that can access the host filesystem. `empty` turns off ambient tools so each session opts in to what it needs. Use `empty` for multi-user services. |
| **CLI** | GitHub Copilot CLI. The additional SDKs start it in server mode and talk to it over JSON-RPC. v3.x needs version 1.0.113 or newer. |
| **Compaction** | Summarizing older conversation history so a long session fits in the model's context window. Infinite sessions compact in the background and emit `session.compaction_start` and `session.compaction_complete`. |
| **Context window** | The maximum number of tokens a model can process in one request. |
| **Core SDKs** | Node.js, Python, Go, and .NET. They carry upstream's Microsoft Copilot SDK 2.0 code: explicit client mode, grouped session options, and in-process hosting by default. |
| **Coverage check** | `scripts/verify-sdk-coverage.mjs`, the parity gate. It checks each of the 36 additional SDKs for 13 required RPC methods, 87 features, and an SDK protocol 4 constant. The "CI: SDK Feature Parity" workflow runs it on every pull request and push to main. |
| **E2E** | End-to-end tests that run an SDK against a real Copilot CLI while the replay proxy answers model requests from recorded snapshots. |
| **Elicitation** | A request for structured input (a form or a URL) that the runtime sends to your app on behalf of the agent or an MCP server. Since v3.1.0, handlers in the SDKs that dispatch elicitation requests receive the runtime's `requestId` and `_meta`. |
| **Envelope** | The fields every session event shares: `id`, `timestamp`, `parentId`, `type`, `data`, and the optional `agentId` and `ephemeral`. See [Event Envelope Schema](Event-Envelope-Schema). |
| **Ephemeral event** | An event that isn't saved to the session's event log, such as `assistant.message_delta`. Its envelope has `ephemeral: true`. |
| **Extension approvals** | Saved approvals for plugin extension permissions, managed with `permissions.extensionApprovals.grant`, `list`, and `revoke`. Added in v3.1.0 as an experimental API that needs Copilot CLI 1.0.116 or newer. |
| **Hook** | A callback that runs at a defined point, such as before a tool runs, and can observe or change what the agent does. See [Hooks](Hooks). |
| **Idle timeout** | How long a session can stay inactive before the runtime cleans it up. Set `sessionIdleTimeoutSeconds` on an SDK-owned runtime connection, or pass `--session-idle-timeout` to a runtime server. Off by default. |
| **In-process runtime** | The core SDKs' default since v3.0.0. The native Copilot runtime loads into your application process and exchanges JSON-RPC over an in-memory C ABI connection. There's no child process, and no crash isolation. |
| **Infinite sessions** | On by default. The runtime compacts context in the background and keeps a workspace under `~/.copilot/session-state/{sessionId}`. |
| **JSON-RPC** | JSON Remote Procedure Call 2.0, the message protocol between an SDK and the runtime. |
| **MCP** | Model Context Protocol, the standard for connecting agents to external tools and data. See [MCP Server Integration](MCP-Server-Integration). |
| **MCP secret store** | `mcp.secrets.save`, `delete`, and `deleteServer`, added in v3.1.0. They store legacy MCP configuration credentials in the OS keychain (or the runtime's file backend) and remove them. Experimental; needs Copilot CLI 1.0.116 or newer. |
| **Microsoft Copilot SDK** | The current name of the official SDK, previously GitHub Copilot SDK. Version 2.0 is the base of this fork's core SDKs. |
| **Named provider** | A BYOK connection listed in `inference.providers`. Model definitions in `inference.models` reference it by name, and you select a model as `provider/id`. In the core SDKs it replaces the single `provider` option; the additional SDKs map their legacy `provider` option to a named default provider internally. |
| **Replay proxy** | The test harness server (`test/harness/server.ts`) that answers model requests from YAML snapshots, so E2E tests are deterministic and don't need real credentials. |
| **RPC** | Remote Procedure Call: one request and its response between the SDK and the runtime. |
| **Runtime** | The Copilot agent engine that every SDK drives. It runs in your process, as a child process, or as a standalone server. |
| **Runtime connection** | How a client reaches the runtime: in process (`RuntimeConnection.forInProcess()`), a spawned child over stdio or TCP (`forSpawnedStdio()`, `forSpawnedTcp()`), or an existing server (`forTcp(host, port)`). Names vary by language. |
| **Runtime server** | A standalone runtime started with `copilot-runtime --server`. Many SDK clients and sessions can attach to one server over TCP. See [Backend Services](Setup-Backend-Services). |
| **SDK protocol** | The version of the contract between SDK and runtime, checked when a client starts. All 40 SDKs use protocol 4, which needs Copilot CLI 1.0.113 or newer. A mismatched pair fails at startup. |
| **Session** | A conversation with an agent, with its own history, state, and configuration. |
| **Session option groups** | Since v3.0.0, the core SDKs group session settings into `inference`, `tools`, `permissions`, `interaction`, `events`, `hooks`, and other groups. `model`, `systemMessage`, and `workingDirectory` stay at the top level. |
| **SessionFs** | A client option (`sessionFs`) that routes session storage through your own filesystem provider instead of local disk. |
| **Skill** | A named directory with a `SKILL.md` file. When a session loads a skill, its instructions are added to the session context. See [Skills](Skills). |
| **SLSA** | Supply-chain Levels for Software Artifacts, a framework for build provenance. Most publish workflows attach build provenance attestations. See [Security](Security). |
| **Snapshot** | A YAML file in `test/snapshots/` that records the model exchanges for one E2E test. |
| **Stdio** | Standard input and output. With a spawned stdio connection, the SDK starts the runtime and exchanges JSON-RPC over its stdin and stdout. |
| **Sub-agent** | A secondary agent that the main agent starts for a delegated task. Its events carry an `agentId`. |
| **Supercharged** | This fork, which brings the official Copilot SDK to 40 languages. |
| **TCP** | A network socket transport, either to a runtime the SDK spawns (`forSpawnedTcp`) or to one that's already running (`forTcp`). Plaintext; a runtime server on a non-loopback address requires a connection token. |
| **Tool** | A function the agent can call, defined by a name, a description, and a JSON Schema for its parameters. |
| **Trusted publishing** | Publishing from GitHub Actions with a short-lived OIDC credential instead of a stored registry key. npm, PyPI, NuGet, RubyGems, and crates.io publish this way. |
| **Turn** | One request and response cycle: a user message, the agent's work (including tool calls), and its reply. |
| **Upstream** | The official SDK repository this fork syncs from: `github/copilot-sdk`, which now redirects to `microsoft/copilot-sdk`. |
