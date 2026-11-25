# Migration Guide

This page covers:

- [Migrating from v2.x to v3.x](#migrating-from-v2x-to-v3x) (breaking for the core SDKs)
- [Migrating from v3.0 to v3.1](#migrating-from-v30-to-v31) (no breaking changes)
- [Migrating from v3.1.0 to v3.1.1](#migrating-from-v310-to-v311) (fix release; changes only in Erlang and Elixir)
- [Moving between the upstream SDK and Supercharged](#moving-between-the-upstream-sdk-and-supercharged)
- [Version compatibility](#version-compatibility)

## Migrating from v2.x to v3.x

v3.0.0 (2026-11-22) moved all 40 SDKs to **SDK protocol 4**. Copilot CLI 1.0.113 and newer speak protocol 4 and reject the flat protocol 3 payloads, so every v2.x SDK fails at startup against a current CLI. **Upgrade the SDK and the Copilot CLI together.**

What you need to change depends on the SDK:

| SDK family | What changes |
|------------|--------------|
| **Core SDKs** (Node.js, Python, Go, .NET) | Breaking API changes from Microsoft Copilot SDK 2.0. Follow the steps below. |
| **36 additional SDKs** | No API breaks. Upgrade the Copilot CLI to 1.0.113 or newer. See [Additional SDKs](#additional-sdks-no-api-breaks). |

The full reference for the core SDKs is **[SDK v2 breaking changes](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)** in the repo (SDK v2 is the upstream package major version that Supercharged v3 ships). Migrate in this order: runtime ownership first, then client and session options, then provider routing. If you call JSON-RPC directly, update the lifecycle payloads too. Saved sessions don't need rewriting.

### Core SDKs

#### 1. Update package identities

| Language | v2.x | v3.x |
|----------|------|------|
| Node.js | `copilot-sdk-supercharged@2` | `copilot-sdk-supercharged@3`; import from `"copilot-sdk-supercharged"` as before. The runtime now ships in an optional `@microsoft/copilot-sdk-<platform>` package. |
| Python | `copilot-sdk-supercharged` 2.x | `copilot-sdk-supercharged>=3`; `import copilot` is unchanged |
| .NET | `CopilotSDK.Supercharged` 2.x, namespace `GitHub.Copilot` | `CopilotSDK.Supercharged` 3.x, namespace `Microsoft.Copilot` (generated RPC types in `Microsoft.Copilot.Rpc`) |
| Go | `github.com/github/copilot-sdk/go` | `github.com/microsoft/copilot-sdk/go/v2`; re-register the bundler with `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` |

#### 2. Choose a client mode

The default client mode is gone. Pick one explicitly: `coding-agent` (formerly `copilot-cli`) for CLI-like tools and defaults, or `empty` for multi-user services that enable each capability per session.

| Language | Before | After |
|----------|--------|-------|
| TypeScript | `new CopilotClient()` | `new CopilotClient({ mode: "coding-agent" })` |
| Python | `CopilotClient()` | `CopilotClient(mode="coding-agent")` |
| Go | `copilot.NewClient(nil)` | `copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})` |
| .NET | `new CopilotClient()` | `new CopilotClient(new() { Mode = CopilotClientMode.CodingAgent })` |

#### 3. Update runtime connections

The core SDKs now host the native runtime **in your process by default**. In-process hosting gives no crash isolation and no sandbox. To keep a child process, select a spawned stdio connection or set `COPILOT_SDK_DEFAULT_CONNECTION=stdio`.

The client option `connection` is now `runtime`, and the connection factories were renamed:

| SDK | Spawned stdio | Spawned TCP | Attached TCP |
|-----|---------------|-------------|--------------|
| TypeScript | `forStdio` to `forSpawnedStdio` | `forTcp` to `forSpawnedTcp` | `forUri(url)` to `forTcp(host, port)` |
| .NET | `ForStdio` to `ForSpawnedStdio` | `ForTcp` to `ForSpawnedTcp` | `ForUri(uri)` to `ForTcp(host, port)` |
| Python | `for_stdio` to `for_spawned_stdio` | `for_tcp` to `for_spawned_tcp` | `for_uri(uri)` to `for_tcp(host, port)` |
| Go | `StdioConnection` to `SpawnedStdioConnection` | `TCPConnection` to `SpawnedTCPConnection` | `URIConnection` to `TCPConnection` |

`forInProcess` (`for_inprocess` in Python, `InProcessConnection` in Go, `ForInProcess` in .NET) and `forDefault` complete the set. Process settings (`path`, `args`, `env`, `workingDirectory`) move onto spawned connections. `baseDirectory` and `sessionIdleTimeoutSeconds` move onto owned connections. When you attach to an existing runtime, remove startup-only settings such as `github.token` and `observability.logLevel`; the SDK rejects them.

#### 4. Regroup client options

| Before | After |
|--------|-------|
| `logLevel`, `telemetry`, `onGetTraceContext` | `observability.logLevel`, `observability.telemetry`, `observability.onGetTraceContext` |
| `gitHubToken`, `useLoggedInUser`, `onGitHubTelemetry` | `github.token`, `github.useLoggedInUser`, `github.onTelemetry` |
| `onListModels`, `requestHandler` | `models.onListModels`, `models.requestHandler` |
| `builtinPluginDirectories` | `plugins.builtinDirectories` |
| `extensionLaunchProvider` | `extensions.launchProvider` |
| `installationConfirmationHandler` | `installations.confirmationHandler` |
| `baseDirectory`, `sessionIdleTimeoutSeconds` | Owned `runtime` connection options |

`enableRemoteSessions` is removed. `entra`, `network`, `sessionFs`, and `clientInfo` stay at the root.

#### 5. Regroup session options

`SessionConfig` becomes `CreateSessionOptions` and `ResumeSessionConfig` becomes `ResumeSessionOptions` (Python uses keyword dictionaries). `model`, `workingDirectory`, `systemMessage`, `clientName`, `configDirectory`, and `enableConfigDiscovery` stay at the root. The most common moves:

| Before | After |
|--------|-------|
| `reasoningEffort` | `inference.reasoningEffort` |
| `tools`, `availableTools`, `excludedTools` | `tools.definitions`, `tools.availableTools`, `tools.excludedTools` |
| `onPermissionRequest` | `permissions.onRequest` |
| `onUserInputRequest`, `onElicitationRequest` | `interaction.onUserInputRequest`, `interaction.onElicitationRequest` |
| `streaming`, `onEvent` | `events.streaming`, `events.onEvent` |
| `customAgents`, `agent` | `agents.definitions`, `agents.selected` |
| `skillDirectories`, `disabledSkills` | `skills.directories`, `skills.disabledSkills` |
| `mcpServers`, `disabledMcpServers` | `mcp.servers`, `mcp.disabledServers` |
| `gitHubToken` (per session) | `github.token` |
| `hooks` | `hooks.handlers` |
| `infiniteSessions`, `memory` | `state.infiniteSessions`, `state.memory` |
| `sessionLimits` | `execution.limits` |

The breaking changes guide lists every option. Don't merge option objects with a shallow spread: `{ ...base, ...overrides }` replaces `base.inference` when `overrides.inference` exists.

Before (v2.x, Node.js):

```typescript
const client = new CopilotClient({ logLevel: "debug" });
const session = await client.createSession({
    model: "gpt-5",
    reasoningEffort: "medium",
    streaming: true,
    onPermissionRequest: approveAll,
});
```

After (v3.x):

```typescript
import { approveAll, CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({
    mode: "coding-agent",
    observability: { logLevel: "debug" },
});
const session = await client.createSession({
    model: "gpt-5",
    inference: { reasoningEffort: "medium" },
    events: { streaming: true },
    permissions: { onRequest: approveAll },
});
```

#### 6. Replace `provider` with named providers

The single session `provider` option is no longer accepted. Declare connections in `inference.providers`, optional model definitions in `inference.models` (selected as `provider/id`), and an optional pass-through connection in `inference.defaultProvider`. Adding a provider no longer turns off Copilot API models; set `github.capi.enabled` to `false` for a BYOK-only catalog. See [BYOK](BYOK).

#### 7. Other changes to check

- **Model listing** returns the generated `Model` type instead of `ModelInfo`, including in custom `onListModels` callbacks.
- **Failed operations:** `session.abort`, `session.delete`, and `session.setForeground` failures now arrive as JSON-RPC errors instead of results with `success: false`.
- **Events:** `tool.execution_partial_result` is replaced by `tool.shell_output` (append-only chunks). Sub-agent attribution comes from the envelope's `agentId` instead of `data.parentToolCallId` on assistant and tool events.
- **Startup:** Go, TypeScript, and Python convenience methods (ping, status, model listing, session management) start the client when needed.
- **Python:** `copilot.generated` moved to the private `copilot._generated`; import from `copilot`, `copilot.rpc`, or `copilot.session_events`, and build generated dataclasses with keyword arguments. `ping()` returns a `PingResult`, and `GetAuthStatusResponse` uses `is_authenticated`, `auth_type`, and `status_message`.
- **.NET:** every public API that takes a `CancellationToken` takes it last with `= default`, and server RPC rejections surface as `RemoteRpcException`.
- **Go:** use one `CreateSession(ctx, options)` and one `ResumeSession(ctx, sessionID, options)`. Generated RPC methods take one explicit argument (pass `nil` for an all-optional request), and generated types need keyed struct literals.
- **Microsoft Agent Framework:** the existing .NET and Python adapters depend on the previous SDK and are not compatible with SDK 2.0. Keep those applications on v2.x until compatible adapters ship. See [Microsoft Agent Framework](Microsoft-Agent-Framework).

### Additional SDKs: no API breaks

The 36 additional SDKs keep their v2.x APIs:

- Each SDK declares protocol 4 and translates its flat options into the grouped protocol 4 payload right before `session.create` and `session.resume`.
- The legacy single BYOK `provider` maps to a named `"default"` connection with Copilot API models turned off, matching v2 behavior.
- They need **Copilot CLI 1.0.113 or newer**. Older CLIs are rejected at startup with a protocol version mismatch error.
- v3.0.0 added new options to every SDK: named BYOK providers and model definitions, idempotent tools, client turn IDs, explicit client mode, `tool.shell_output` events, shell authentication prompts, a memory store callback, network proxy and authentication callbacks, Policy Helper failure details and recheck, and the permission-mode refusal reason.
- Not ported (documented in each README): the experimental runtime-supervised AHP host, and in-process hosting as the default connection.
- Elixir users should depend on `{:copilot_sdk_supercharged, "~> 3.1"}`.

## Migrating from v3.0 to v3.1

v3.1.0 has no breaking changes; existing handlers compile and behave as before. Things to know:

- **New experimental RPCs:** the MCP secret store (`mcp.secrets.save`, `delete`, `deleteServer`) and plugin extension approvals (`permissions.extensionApprovals.grant`, `list`, `revoke`) need Copilot CLI 1.0.116 or newer. The core SDK runtime pin stays at 1.0.113, which rejects them as unknown methods.
- **Image answers in Rust, Haskell, and Ada** use a new type and handler option so text-only handlers stay unchanged: `UserInputImageResponse` with `on_user_input_request_with_images` (Rust), `UserInputImageResponse` with `scOnUserInputImageRequest` and `rscOnUserInputImageRequest` (Haskell), and `User_Input_Image_Response` with `On_User_Input_Image_Request` (Ada).
- **User input request types gained fields** (request ID, image constraints, and `_meta`). Code that builds a request value itself, such as a Rust struct literal or a Haskell positional pattern in tests, must account for them.
- **Ask-user handlers:** Objective-C, Crystal, Nim, V, D, MATLAB, COBOL, F#, OCaml, Fortran, Shell, Tcl, Julia, and Zig gained an ask-user handler option, and Visual Basic, Ada, Delphi, and Erlang now route `userInput.request` to their existing handler.

## Migrating from v3.1.0 to v3.1.1

v3.1.1 is a fix release with no API changes outside the Erlang and Elixir SDKs. For the other 38 SDKs, update the version and you're done.

**Erlang:**

- The JSON-RPC process (`copilot_jsonrpc`) now opens and owns the CLI port, so the SDK completes the handshake with a real Copilot CLI. Earlier 3.x releases never could.
- Permissions use SDK protocol 4. With an `on_permission_request` handler, the SDK sends `permissions.request` and answers `permission.requested` events with `session.permissions.handlePendingPermissionRequest`. `copilot_types:permission_result/1,2` returns the protocol 4 kinds (`approve_once`, `approve_for_session`, `reject`, `{reject, Feedback}`, `user_not_available`, and `no_result`). `approved` and `denied` still work as aliases of `approve_once` and `reject`; `denied` used to send the kind `"denied"`.
- The new `on_exit_plan_mode_request` session option answers plan approval requests for its own session. Before this release, such a request crashed the handler.
- User input requests go to the handler of the session that asked.
- New client options: `env` (environment for the CLI process) and `cwd` (its working directory). `github_token` reaches the CLI through the `COPILOT_SDK_AUTH_TOKEN` environment variable, never the command line.
- The SDK isn't on Hex. Install it as a rebar3 project application from the v3.1.1 tag; see [Installation](Installation).

**Elixir:**

- `Copilot.JsonRpcClient` now opens and owns the CLI port, so the first request no longer hangs.
- A CLI exit, timeout, or stopped client returns an error tuple, and with `auto_start: true` the next call starts a new CLI.

**Install instructions:** if you installed an SDK by following its README before v3.1.1, check the steps again. SDKs that aren't in a registry yet now document installing from a clone, and Java (3.1.1) and Rust (`"3.1"`) pin the current version. See [Installation](Installation).

## Moving between the upstream SDK and Supercharged

The core SDKs share upstream's Microsoft Copilot SDK 2.0 API, so moving from upstream is mostly a package swap:

| Language | Upstream | Supercharged | Code changes |
|----------|----------|--------------|--------------|
| Node.js | `@microsoft/copilot-sdk` | `copilot-sdk-supercharged` | Change the import specifier |
| Python | `microsoft-copilot-sdk` | `copilot-sdk-supercharged` | None; uninstall the other distribution first because both provide `copilot` |
| .NET | `Microsoft.Copilot.SDK` | `CopilotSDK.Supercharged` | None; the namespace is `Microsoft.Copilot` in both |
| Go | `github.com/microsoft/copilot-sdk/go/v2` | `github.com/microsoft/copilot-sdk/go/v2` | None |

Java and Rust are different: the Supercharged Java (`io.github.jeremiahjordanisaacson:copilot-sdk-supercharged`, package `com.github.copilot`) and Rust (`copilot-sdk-supercharged`) SDKs are fork-owned with their own APIs. They are not drop-in replacements for upstream's `com.microsoft:copilot-sdk` or `copilot-sdk` crate.

## Version compatibility

| Supercharged version | Copilot CLI | SDK protocol |
|----------------------|-------------|--------------|
| v3.1.x | 1.0.113 or newer (1.0.116 or newer for the MCP secret store and extension approvals) | 4 |
| v3.0.x | 1.0.113 or newer | 4 |
| v2.x | Earlier CLIs that speak protocol 3 (fails against 1.0.113 and newer) | 3 |
