# Comparison with Official SDK

## Feature Matrix

| Feature | Official SDK | Supercharged |
|---------|-------------|-------------|
| **Languages** | 4 (Node.js, Python, Go, .NET) | **40** |
| **Package Registries** | 4 (npm, PyPI, Go, NuGet) | **14** |
| **E2E Test Coverage** | 4 SDKs | **40 SDKs** |
| **CI Test Workflows** | 4 | **41** (4 base + 37 additional) |
| **Build Attestations** | ❌ | ✅ (SLSA on all 14 registries) |
| **CodeQL Scanning** | ✅ | ✅ (7 languages) |
| **Wiki Documentation** | ❌ | ✅ (34 pages) |
| **Total Downloads** | N/A (bundled) | **20,000+** |

## API Compatibility

Supercharged is a **superset** of the official SDK. All official SDK APIs work identically. The additional 36 SDKs follow the same JSON-RPC protocol and implement the same API surface.

## What Supercharged Adds

1. **36 Additional Language SDKs** — Java, Rust, Ruby, PHP, Kotlin, Dart, Lua, Swift, C++, C, Scala, R, Perl, Elixir, Shell, Haskell, Clojure, MATLAB, Delphi, Ada, V, Crystal, OCaml, D, COBOL, Erlang, Groovy, Nim, Tcl, Visual Basic, Fortran, Objective-C, F#, Julia, Zig, Solidity

2. **Full Feature Parity** — Every SDK implements SessionFs, idle timeout, skills, session metadata, commands/elicitation, streaming, and all RPC methods

3. **Comprehensive Testing** — 20+ E2E tests per SDK, CI workflows for every language

4. **Supply Chain Security** — SLSA attestations on every published package

5. **Documentation** — 34-page wiki, per-language cookbooks, migration guide

## Upstream Sync

We regularly sync with `github/copilot-sdk:main` and port new features to all 40 SDKs. The sync is tracked via automated GitHub Actions workflows.
