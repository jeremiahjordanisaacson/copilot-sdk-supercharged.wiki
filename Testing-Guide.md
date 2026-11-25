# Testing Guide

## Overview

The repository tests its 40 SDKs in three ways:

- **Additional SDKs (36):** E2E suites run each SDK against a real Copilot CLI (the pinned 1.0.113) while a shared replay proxy answers model requests from recorded snapshots.
- **Core SDKs (Node.js, Python, Go, .NET):** they carry upstream's Microsoft Copilot SDK test suites. Upstream no longer publishes its test infrastructure, so this fork's CI runs their build, lint, and unit tests and skips the tests that need that infrastructure.
- **Parity and version checks:** scripts that confirm every additional SDK implements the required features and that version strings agree.

## Prerequisites

The E2E suites need the pinned Copilot CLI and the replay proxy. From the repository root:

```bash
# Node SDK dependencies, including the pinned Copilot CLI (@github/copilot 1.0.113)
cd nodejs && npm install --ignore-scripts && cd ..

# The shared replay proxy
cd test/harness && npm install --ignore-scripts && cd ../..

# Point the E2E harnesses at the pinned CLI, as CI does
export COPILOT_CLI_PATH="$PWD/nodejs/node_modules/.bin/copilot"
```

Then install the toolchain for the SDK you're testing. [CONTRIBUTING.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CONTRIBUTING.md) lists the prerequisites per language.

## Core SDKs

These are the commands that [`core-sdk-tests.yml`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/.github/workflows/core-sdk-tests.yml) runs. Start each block from the repository root:

```bash
# Node.js: type check and build (there is no npm test script in this fork)
cd nodejs && npm run typecheck && npm run build

# Python 3.11+: lint and unit tests
cd python && uv sync --all-extras --dev
uv run ruff format --check . && uv run ruff check
uv run pytest --ignore=e2e

# Go: build, vet, and unit tests
cd go && go build ./... && go vet -unsafeptr=false ./...
go test $(go list ./... | grep -v /internal/e2e)

# .NET (SDK 10): build and unit tests
cd dotnet && dotnet build test/Microsoft.Copilot.SDK.Test.csproj -p:CopilotSkipCliDownload=true
dotnet test test/Microsoft.Copilot.SDK.Test.csproj --no-build -f net10.0 -p:CopilotSkipCliDownload=true --filter "FullyQualifiedName!~.E2E."
```

CI also skips a few Python, Go, and .NET tests that need a downloaded native runtime, a newer runtime than the pinned one, or upstream's unpublished test scripts. It points the Python tests at the pinned CLI with `COPILOT_CLI_PATH`, and the Go tests at the native binary inside that package. Copy the exact flags from the workflow to match CI.

## Additional SDKs

Run these from the repository root. Most E2E harnesses start the replay proxy themselves.

| SDK | Command |
|-----|---------|
| Java | `cd java && mvn test` |
| Rust | `cd rust && cargo test` |
| Ruby | `cd ruby && bundle exec rake test` |
| PHP | `cd php && composer install && composer test` |
| Kotlin | `cd kotlin && gradle test` |
| Groovy | `cd groovy && gradle test` |
| Scala | `cd scala && sbt test` |
| Clojure | `cd clojure && clojure -X:test` |
| Dart | `cd dart && dart pub get && dart test` |
| Swift | `cd swift && swift test` |
| Objective-C | `cd objc && xcodebuild test -scheme CopilotSDK -destination 'platform=macOS'` |
| Elixir | `cd elixir && mix deps.get && mix test` |
| Erlang | `cd erlang && rebar3 ct` |
| Haskell | `cd haskell && cabal test` |
| OCaml | `cd ocaml && opam exec -- dune test` |
| F# | `cd fsharp && dotnet test tests/CopilotSDK.Supercharged.FSharp.Tests.fsproj` |
| Visual Basic | `cd visualbasic && dotnet test` |
| C++ | `cd cpp && cmake -B build && cmake --build build && ctest --test-dir build` |
| C | `cd c && cmake -B build && cmake --build build && ctest --test-dir build` |
| Crystal | `cd crystal && shards install && crystal spec` |
| Julia | `cd julia && julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.test()'` |
| Nim | `cd nim && nimble test` |
| D | `cd dlang && dub test` |
| Zig | `cd zig && zig build test` |
| Fortran | `cd fortran && fpm test` |
| Lua | `cd lua && busted` |
| R | `cd r && Rscript -e "devtools::test()"` |
| Perl | `cd perl && prove -l e2e/` |
| Solidity | `cd nodejs && npm run build`, then `cd solidity && npm install --legacy-peer-deps && npm test` |
| Tcl | `cd tcl && make test` |
| COBOL | `cd cobol && make test` |
| V | `cd vlang && v test src/` |
| Ada | `cd ada/tests && gnatmake test_client.adb -I../src -aI../src && ./test_client` |
| MATLAB | `cd matlab && matlab -batch "runtests('tests')"` |
| Shell | `cd shell && bash -n lib/*.sh` (syntax check) |
| Delphi | `cd delphi && fpc -Sd -v0 src/*.pas` (Free Pascal syntax check, as in CI) |

Kotlin and Groovy have no Gradle wrapper in the repository, so use an installed `gradle`. The Solidity SDK is a TypeScript package that depends on the local Node SDK build.

The Erlang and Elixir runs include end-to-end suites added in v3.1.1 (`erlang/test/copilot_cli_e2e_SUITE.erl` and `elixir/test/copilot/cli_e2e_test.exs`) that drive the real Copilot CLI binary against the replay proxy. They need the pinned CLI and the replay proxy from [Prerequisites](#prerequisites); locally, the Erlang suite is skipped when they're missing.

## Standard E2E test cases

The additional SDKs' E2E suites cover these 20 cases. Test names follow each language's conventions.

| # | Test | What it verifies |
|---|------|-----------------|
| 1 | `session_create_disconnect` | Session creation, ID assignment, clean disconnect |
| 2 | `send_message` | Send a prompt, receive the assistant response |
| 3 | `session_fs_config` | SessionFs configuration |
| 4 | `multi_turn_conversation` | Context preservation across turns |
| 5 | `session_resume` | Resume with the same session ID |
| 6 | `session_list` | List sessions |
| 7 | `session_metadata` | Retrieve session metadata |
| 8 | `session_delete` | Delete a session |
| 9 | `model_list` | List available models |
| 10 | `ping` | Runtime health check |
| 11 | `auth_status` | Authentication state |
| 12 | `client_lifecycle` | Client start and stop |
| 13 | `foreground_session` | Get and set the foreground session |
| 14 | `tools` | Custom tool registration |
| 15 | `streaming` | Streaming event delivery |
| 16 | `system_message_customization` | System prompt configuration |
| 17 | `session_fs_provider` | SessionFs provider I/O |
| 18 | `mcp_servers_config` | MCP server configuration |
| 19 | `skills_config` | Skills configuration |
| 20 | `compaction` | Context compaction |

## Parity and version checks

```bash
node scripts/verify-sdk-coverage.mjs
bash scripts/verify-version-sync.sh
```

- [`verify-sdk-coverage.mjs`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scripts/verify-sdk-coverage.mjs) checks each of the 36 additional SDKs for 13 required RPC methods, 87 features, and an SDK protocol version constant that matches `sdk-protocol-version.json` (4). It exits with an error if any SDK has a gap. The "CI: SDK Feature Parity" workflow (`sdk-coverage.yml`) runs it on every pull request and push to `main`, so a gap fails CI. Run it locally before you open a pull request that touches an additional SDK to catch gaps early.
- [`verify-version-sync.sh`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scripts/verify-version-sync.sh) treats the version in `python/pyproject.toml` as canonical and checks the Node.js, Ruby, Dart, Elixir, PHP, Kotlin, Java, and .NET manifests against it. It needs `python3` and `node`. CI runs it when a manifest changes.

## Test architecture

```
Test runner (language-specific)
       ↓
E2E test cases
       ↓
SDK test harness: starts the replay proxy, reads its "Listening: http://..." line,
and configures the CLI to use it
       ↓
SDK client → Copilot CLI → replay proxy → YAML snapshots (test/snapshots/)
```

### Replay proxy

The harness runs [`test/harness/server.ts`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/test/harness/server.ts) with `npx tsx`. It starts a replaying proxy for the Copilot API plus a CONNECT proxy that intercepts `api.githubcopilot.com`, `api.github.com`, `github.com`, and `api.mcp.github.com`, so tests don't need real credentials. CI sets `GH_TOKEN` and `GITHUB_TOKEN` to a placeholder value.

The server prints `Listening: http://...`, and each harness parses that URL. Before a test, the harness posts the test's snapshot path and working directory to the proxy's `/config` endpoint. The fork's recordings use the `claude-sonnet-4.5` model.

### Snapshots

Each test has one YAML file under `test/snapshots/<suite>/`. The proxy stores exchanges in a normalized form, without timestamps or local working directory paths, so diffs stay readable.

- In CI (`GITHUB_ACTIONS=true`), snapshots are read-only. A model request with no matching snapshot fails the test.
- Locally, without `GITHUB_ACTIONS=true`, an unmatched model request goes to the real Copilot API, and the proxy writes the new exchange to the test's snapshot file when the test finishes. Recording needs real Copilot authentication. Review the YAML diff before you commit it.
- To run locally in replay-only mode, set `GITHUB_ACTIONS=true`.

## CI workflows

| Workflow | What it runs | When |
|----------|--------------|------|
| `core-sdk-tests.yml` | Node.js type check and build; Python ruff and unit tests; Go build, vet, and unit tests; .NET build, unit tests, and pack | Pushes to `main` and pull requests that change core SDK paths, the harness, or `sdk-protocol-version.json`; manual runs |
| `additional-sdk-tests.yml` | 36 jobs, one per additional SDK, on `ubuntu-latest` except Swift and Objective-C (`macos-latest`) | Pushes to `main` and pull requests that change an additional SDK, `test/harness/`, or `test/snapshots/`; manual runs |
| `version-sync-check.yml` | `scripts/verify-version-sync.sh` | Pushes to `main` and pull requests that change a version manifest |
| `sdk-coverage.yml` ("CI: SDK Feature Parity") | `scripts/verify-sdk-coverage.mjs` | Every pull request, pushes to `main`, and manual runs |
| `codeql.yml` | CodeQL analysis for 8 language groups | Pushes to `main`, pull requests to `main`, and weekly |

In `additional-sdk-tests.yml`, the V, Ada, COBOL, Delphi, and MATLAB jobs only compile or syntax-check the sources (MATLAB loads under Octave), and the Shell job runs `bash -n`. The Objective-C, Tcl, V, Ada, COBOL, Delphi, and MATLAB steps report a failure as a warning instead of failing the job.
