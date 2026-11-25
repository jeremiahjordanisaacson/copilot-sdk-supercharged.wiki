# Changelog

## v3.1.1 (2026-11-24)

Fix release. The Erlang and Elixir SDKs now complete the handshake with a real Copilot CLI, and install instructions are corrected across the SDK READMEs.

- **Erlang:** the JSON-RPC process owns the CLI port; SDK protocol 4 permissions (`permission.requested` answered through `session.permissions.handlePendingPermissionRequest`); new `on_exit_plan_mode_request`; install as a rebar3 application (Erlang isn't on Hex).
- **Elixir:** `JsonRpcClient` owns the CLI port, so the first request no longer hangs.
- **Tests:** the Erlang and Elixir CI jobs now drive the real Copilot CLI binary.
- **Docs:** a working Java Quick Start, Rust `"3.1"`, Elixir `"~> 3.1"`, and correct install steps for the other SDKs. LuaRocks serves 3.1.1 again.
- **CI:** `scripts/verify-sdk-coverage.mjs` runs on every pull request.

Full notes: [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md) and the [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1).

## v3.1.0 (2026-11-24)

Upstream sync with Microsoft Copilot SDK 2.0.3-preview.0, ported to all 40 SDKs. Existing handlers compile unchanged.

- **MCP secret store:** `mcp.secrets.save`, `delete`, and `deleteServer` (experimental, Copilot CLI 1.0.116 or newer).
- **Plugin extension approvals:** `permissions.extensionApprovals.grant`, `list`, and `revoke` (experimental, Copilot CLI 1.0.116 or newer).
- **Ask-user image answers:** `imageAttachmentConstraints` on requests and base64 image `attachments` on responses. Rust, Haskell, and Ada use a separate image response type and handler option.
- **Ask-user handlers** added or wired in 18 additional SDKs where `userInput.request` never reached a handler before.
- **Elicitation metadata:** `requestId` and `_meta` passthrough in the SDKs that dispatch elicitation requests.
- **Publishing:** npm, PyPI, NuGet, RubyGems, and crates.io publish with trusted publishing (OIDC).
- **Known issue (fixed in v3.1.1):** the Erlang and Elixir SDKs couldn't complete a handshake with a real Copilot CLI (predates v3.1.0).

Full notes: [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md) and the [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.0).

## v3.0.0 (2026-11-23)

SDK protocol 4 in all 40 SDKs (Copilot CLI 1.0.113 or newer), the Microsoft Copilot SDK 2.0 sync for the core SDKs (breaking changes, see the [Migration Guide](Migration-Guide)), and the v2.6 feature wave in the 36 additional SDKs.

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.0.0) for full details.

## v2.5.3 (2026-08-22)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.5.3) for full details.

## v2.5.2 (2026-08-21)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.5.2) for full details.

## v2.5.1 (2026-08-21)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.5.1) for full details.

## v2.5.0 (2026-08-21)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.5.0) for full details.

## v2.4.0 (2026-07-08)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.4.0) for full details.

## v2.3.0 (2026-05-25)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.3.0) for full details.

## v2.2.1 (2026-05-06)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.2.1) for full details.

## v2.2.0 (2026-05-04)

See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v2.2.0) for full details.
## v2.1.2 (2026-05-03)

### Fixed
- **CI:** Go SDK tests: bump go-version to 1.25, use `reflect.Pointer`
- **CI:** Node.js SDK tests: add `ignoreDeprecations: "6.0"`, `rootDir`, `forceExit` for Vitest
- **CI:** Python SDK tests: make `ty` check non-blocking
- **Publish:** CRAN R escape syntax fix
- **Publish:** Hackage cabal sdist module path fix (CopilotE2E.TestHarness)

### Added
- Event envelope fields (`agentId`, `ephemeral`, `id`, `parentId`, `timestamp`) to 18 additional SDKs
- SLSA build attestations on all 14 per-registry publish workflows
- Standardized workflow naming convention (`Agent:`, `CI:`, `Publish:`, `Release:`, `Test:`)
- Wiki documentation (8 pages)
- Missing `session_fs_provider` E2E test for Perl SDK

### Updated
- README trusted-by count to 20,000+

## v2.1.1 (2026-05-02)

### Added
- E2E test suites expanded to 20 tests per SDK across all 36 additional SDKs

## v2.1.0 (2026-05-01)

### Added
- Synced with upstream `github/copilot-sdk` v0.3.0
- Per-session GitHub authentication
- Session idle timeout
- SessionFs (10 I/O operations)
- Commands & UI Elicitation
- System prompt customization (append/replace/customize)
- Per-agent skills and tool visibility
- Runtime request headers
- Model capabilities override
- Config discovery (MCP servers, skill directories)
- Sub-agent streaming events
- Image generation support

## v2.0.0 (2026-04-25)

### Added
- 36 additional language SDKs (40 total)
- Full JSON-RPC protocol support across all SDKs
- Cookbooks and examples per language
- Published to 9 package registries
