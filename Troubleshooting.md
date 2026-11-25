# Troubleshooting

Common problems with v3.1.0 and how to fix them. For deeper debugging, see [Debugging](Debugging), [Compatibility](Compatibility), and [MCP Debugging](MCP-Debugging).

## Protocol version mismatch

**Error:** `SDK protocol version mismatch` when the client starts.

**Cause:** every SDK in v3.x speaks SDK protocol 4, which needs Copilot CLI 1.0.113 or newer. v2.x SDKs speak protocol 3 and fail against current CLIs.

**Fix:** upgrade the SDK and the Copilot CLI together. Check the CLI with `copilot --version`. If you're on v2.x, follow the [Migration Guide](Migration-Guide).

## Copilot runtime not found

How each SDK finds its runtime is different:

- **Node.js:** the runtime comes from the optional `@microsoft/copilot-sdk-<platform>` package. If your package manager skipped optional dependencies, reinstall with them enabled, or set `COPILOT_CLI_PATH` to an installed Copilot CLI.
- **.NET:** the runtime downloads at build time. Rebuild with network access, or set `CopilotCliReleaseBaseUrl` (or `COPILOT_CLI_DOWNLOAD_BASE_URL`) to a mirror.
- **Python:** run `python -m copilot download-runtime --in-process`, or set `COPILOT_CLI_PATH`. If `COPILOT_SKIP_CLI_DOWNLOAD=1` is set, the SDK won't download anything.
- **Go:** the SDK does not search `PATH`. The error `managed Copilot runtime unavailable: the embedded bundle does not contain copilot-runtime` means you need to run `go tool bundler` before building, or set `COPILOT_CLI_PATH`.
- **36 additional SDKs:** install the Copilot CLI (1.0.113 or newer) and put it on `PATH`, set `COPILOT_CLI_PATH`, or pass the SDK's CLI path option. The Rust SDK fails with `cli_path is required` until you set `cli_path`. CLI entry points ending in `.js` (such as `npm-loader.js`) are run with `node` in SDKs that support it.

## "Method not found" for MCP secrets or extension approvals

**Error:** a JSON-RPC method-not-found error (code `-32601`) from `mcp.secrets.save`, `mcp.secrets.delete`, `mcp.secrets.deleteServer`, or `permissions.extensionApprovals.*`.

**Cause:** these experimental RPCs need Copilot CLI 1.0.116 or newer. v3.1.0 pins the core SDK runtime at 1.0.113.

**Fix:** point the SDK at a Copilot CLI 1.0.116 or newer, for example with `COPILOT_CLI_PATH`.

## Client mode is required

**Error:** client construction fails because no mode was given (core SDKs only).

**Fix:** pass `mode: "coding-agent"` (TypeScript), `mode="coding-agent"` (Python), `Mode: copilot.ModeCodingAgent` (Go), or `Mode = CopilotClientMode.CodingAgent` (.NET). Use `empty` for multi-user services. Replace any old `"copilot-cli"` value with `"coding-agent"`.

## Options from v2.x don't compile

**Cause:** the core SDKs group options in v3.x. For example, `onPermissionRequest` is now `permissions.onRequest`, `streaming` is `events.streaming`, `mcpServers` is `mcp.servers`, and the single `provider` is replaced by `inference.providers`.

**Fix:** follow the [Migration Guide](Migration-Guide) and the [v2 breaking changes guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md). The 36 additional SDKs did not change their options.

## Authentication failed

**Error:** `Not authenticated` or HTTP `401`.

**Fix:**
1. Run `copilot login` to sign in.
2. Or set `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN`.
3. Or pass a token in the client options (`github.token` in the core SDKs).
4. Or configure [BYOK](BYOK).

If you set `github.useLoggedInUser` to `false`, environment variable tokens are ignored too, so pass a token explicitly. See [Authentication](Authentication).

## The app crashed when the runtime crashed

**Cause:** the core SDKs host the runtime in your process by default, which gives no crash isolation.

**Fix:** run the runtime in a child process with `RuntimeConnection.forSpawnedStdio()` (or each SDK's equivalent), or set `COPILOT_SDK_DEFAULT_CONNECTION=stdio` before your app starts.

## Sessions are cleaned up, or never cleaned up

Sessions have no idle timeout by default. To clean them up automatically, set `sessionIdleTimeoutSeconds` on an owned runtime connection (core SDKs):

```typescript
import { CopilotClient, RuntimeConnection } from "copilot-sdk-supercharged";

const client = new CopilotClient({
    mode: "coding-agent",
    runtime: RuntimeConnection.forDefault({ sessionIdleTimeoutSeconds: 30 * 60 }),
});
```

The additional SDKs use a client option with the same meaning (for example `sessionIdleTimeoutSeconds` in Java). When you attach to an existing runtime with `forTcp`, the server's own timeout applies. Sessions with active work are never cleaned up for idleness.

## Port conflict (spawned TCP)

**Error:** `EADDRINUSE` or a similar "address in use" error.

**Fix:** leave the port unset (or `0`) so the runtime picks a free one, or choose a free port:

```typescript
const client = new CopilotClient({
    mode: "coding-agent",
    runtime: RuntimeConnection.forSpawnedTcp({ port: 0 }),
});
```

## Erlang SDK can't connect to a real CLI

**Known issue in v3.1.0:** the Erlang SDK opens the Copilot CLI port from the client process but reads JSON-RPC in a separate process, and the port uses line mode, so it can't complete the handshake with a real CLI. This predates v3.1.0. The Erlang E2E suite talks to the replay proxy directly, so CI didn't catch it. There is no workaround in the SDK yet.

## Go version too old

The Go SDK needs **Go 1.26.0 or later** (`go.mod` declares `go 1.26.0`). Update your Go toolchain.

## Getting help

- [Open an issue](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues)
- Search [existing issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues?q=is%3Aissue)
- Check the SDK's README for language-specific notes
