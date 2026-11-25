# Comparison with Official SDK

The upstream project is [github/copilot-sdk](https://github.com/github/copilot-sdk), which is becoming the **Microsoft Copilot SDK**. Its current major version is Microsoft Copilot SDK 2.0, which speaks SDK protocol 4. **copilot-sdk-supercharged** is a community fork that tracks upstream's four core SDKs and adds 36 more languages.

## At a glance

| | Microsoft Copilot SDK (upstream) | Supercharged |
|--|----------------------------------|--------------|
| **Core SDKs** | Node.js / TypeScript, Python, Go, .NET | The same four, synced from upstream's SDK 2.0 code |
| **Total language SDKs** | Upstream also publishes Java and Rust SDKs | **40**: the 4 core SDKs plus 36 fork-owned SDKs, including the fork's own Java and Rust SDKs |
| **Protocol** | SDK protocol 4 | SDK protocol 4 in all 40 SDKs |
| **Feature parity** | Per upstream SDK | Enforced in CI: `scripts/verify-sdk-coverage.mjs` checks 13 RPC methods and 87 features in every additional SDK on every pull request and push to main |
| **Package registries** | npm, PyPI, NuGet, crates.io, Maven Central (plus the Go module) | npm, PyPI, crates.io, NuGet, Maven Central, RubyGems, Hex, Clojars, LuaRocks (plus the Go module) |
| **Trusted publishing (OIDC)** | Not covered here | npm, PyPI, NuGet, RubyGems, crates.io |
| **Code scanning** | Not covered here | CodeQL for JavaScript/TypeScript, Python, Go, C#, Java/Kotlin, Ruby, Swift, and C/C++ |

## Package names

| Language | Upstream | Supercharged |
|----------|----------|--------------|
| Node.js | `@microsoft/copilot-sdk` | `copilot-sdk-supercharged` |
| Python | `microsoft-copilot-sdk` | `copilot-sdk-supercharged` (import package `copilot` in both) |
| .NET | `Microsoft.Copilot.SDK` | `CopilotSDK.Supercharged` (namespace `Microsoft.Copilot` in both) |
| Go | `github.com/microsoft/copilot-sdk/go/v2` | `github.com/microsoft/copilot-sdk/go/v2` |
| Java | `com.microsoft:copilot-sdk` | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` (package `com.github.copilot`) |
| Rust | `copilot-sdk` | `copilot-sdk-supercharged` (library `copilot_sdk`) |

## API compatibility

- **Core SDKs:** the same Microsoft Copilot SDK 2.0 API: explicit client mode (`coding-agent` or `empty`), runtime connection objects with in-process hosting by default, and grouped options (`inference`, `tools`, `permissions`, `interaction`, `events`, and more). Code written for upstream only needs its package reference and, for Node.js, its import specifier changed.
- **Java and Rust:** fork-owned implementations with their own APIs (for example `SessionConfig` and `MessageOptions`), not upstream's Java and Rust SDKs. Use the fork's [Java README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) and [Rust README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md).
- **The other 34 additional SDKs:** the same JSON-RPC protocol and feature set, with flat options that each SDK translates to protocol 4 internally. Upgrading them from v2.x needs no code changes, only Copilot CLI 1.0.113 or newer.

## What Supercharged adds

1. **36 additional language SDKs:** Ada, C, C++, Clojure, COBOL, Crystal, D, Dart, Delphi, Elixir, Erlang, F#, Fortran, Groovy, Haskell, Java, Julia, Kotlin, Lua, MATLAB, Nim, Objective-C, OCaml, Perl, PHP, R, Ruby, Rust, Scala, Shell/Bash, Solidity, Swift, Tcl, V, Visual Basic, and Zig.
2. **Enforced feature parity:** new upstream public features are ported to all 36 additional SDKs (each README documents any exception), and the "CI: SDK Feature Parity" workflow runs the coverage script on every pull request and push to main, so a parity gap fails CI. v3.1.0's MCP secret store, plugin extension approvals, and ask-user image answers shipped in all 40 SDKs at once.
3. **More registries:** nine package registries instead of five.
4. **Testing:** E2E suites for the additional SDKs run the Copilot CLI against a shared replay proxy (the Erlang and Elixir suites do too, since v3.1.1), and a core SDK test workflow covers Node.js, Python, Go, and .NET.
5. **Documentation:** per-language READMEs and cookbooks, plus this wiki.

## Upstream sync

The fork syncs `github/copilot-sdk:main` regularly and ports new features to all 40 SDKs. v3.1.0 synced Microsoft Copilot SDK 2.0.2-preview.7 and 2.0.3-preview.0; v3.0.0 synced 284 upstream commits and the move to SDK 2.0. An automated workflow watches for new upstream commits.

See [Migration Guide](Migration-Guide) for moving between upstream and Supercharged, or from v2.x to v3.x.
