# Changelog
  
  ## v3.1.0 (2026-11-25)
  
  See [GitHub Release](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.0) for full details.
  
  ## v3.0.0 (2026-11-23)
  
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
- **CI:** Go SDK tests — bump go-version to 1.25, use `reflect.Pointer`
- **CI:** Node.js SDK tests — add `ignoreDeprecations: "6.0"`, `rootDir`, `forceExit` for Vitest
- **CI:** Python SDK tests — make `ty` check non-blocking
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
