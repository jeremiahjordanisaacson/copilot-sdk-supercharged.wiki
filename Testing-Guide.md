# Testing Guide

## Overview

Every SDK has E2E tests that verify the full client → CLI → LLM pipeline. This guide covers running tests locally and understanding the test architecture.

## Running Tests

### All SDKs at Once
```bash
just test
```

### Base SDKs

| SDK | Command |
|-----|---------|
| Node.js | `cd nodejs && npm test` |
| Python | `cd python && uv run pytest` |
| Go | `cd go && go test ./...` |
| .NET | `cd dotnet && dotnet test` |

### Additional SDKs

| SDK | Command |
|-----|---------|
| Java | `cd java && mvn test` |
| Rust | `cd rust && cargo test` |
| Ruby | `cd ruby && bundle exec rake test` |
| PHP | `cd php && composer test` |
| Kotlin | `cd kotlin && ./gradlew test` |
| Dart | `cd dart && dart test` |
| Swift | `cd swift && swift test` |
| Scala | `cd scala && sbt test` |
| Elixir | `cd elixir && mix test` |
| C++ | `cd cpp && cmake -B build && cmake --build build && ctest --test-dir build` |
| C | `cd c && cmake -B build && cmake --build build && ctest --test-dir build` |
| Haskell | `cd haskell && cabal test` |
| Crystal | `cd crystal && crystal spec` |
| Julia | `cd julia && julia --project=. -e 'using Pkg; Pkg.test()'` |
| Nim | `cd nim && nimble test` |
| Lua | `cd lua && busted` |
| R | `cd r && Rscript -e "devtools::test()"` |
| Perl | `cd perl && prove -l t/ e2e/` |
| Groovy | `cd groovy && ./gradlew test` |
| Clojure | `cd clojure && clojure -X:test` |
| Erlang | `cd erlang && rebar3 ct` |
| D | `cd dlang && dub test` |
| OCaml | `cd ocaml && opam exec -- dune test` |
| F# | `cd fsharp && dotnet test` |
| VB.NET | `cd visualbasic && dotnet test` |
| Fortran | `cd fortran && fpm test` |
| Zig | `cd zig && zig build test` |
| Solidity | `cd solidity && npm test` |

## Standard E2E Test Cases

Every SDK implements these 20 test cases:

| # | Test | What It Verifies |
|---|------|-----------------|
| 1 | `session_create_disconnect` | Session creation, ID assignment, clean destroy |
| 2 | `send_message` | Send prompt, receive assistant response |
| 3 | `session_fs_config` | SessionFs configuration |
| 4 | `multi_turn_conversation` | Context preservation across turns |
| 5 | `session_resume` | Suspend and resume with same session ID |
| 6 | `session_list` | List active sessions |
| 7 | `session_metadata` | Retrieve session metadata |
| 8 | `session_delete` | Delete a session |
| 9 | `model_list` | List available models |
| 10 | `ping` | CLI server health check |
| 11 | `auth_status` | Authentication state |
| 12 | `client_lifecycle` | Client start/stop |
| 13 | `foreground_session` | Foreground session creation |
| 14 | `tools` | Custom tool registration |
| 15 | `streaming` | Streaming event delivery |
| 16 | `system_message_customization` | System prompt configuration |
| 17 | `session_fs_provider` | SessionFs I/O operations |
| 18 | `mcp_servers_config` | MCP server configuration |
| 19 | `skills_config` | Skills preloading |
| 20 | `compaction` | Context compaction |

## Test Architecture

```
Test Runner (language-specific)
       ↓
  E2E Test Cases
       ↓
  Test Harness (creates client, manages lifecycle)
       ↓
  SDK Client → Copilot CLI → Replaying CAPI Proxy
                                    ↓
                              YAML Snapshots (test/snapshots/)
```

### Replaying Proxy
Tests use a replaying CAPI proxy (`test/harness/`) that serves recorded API responses from YAML snapshots. This makes tests deterministic and doesn't require actual API credentials.

### Snapshots
Test snapshots live in `test/snapshots/`. Each snapshot captures a complete request/response exchange. To update snapshots:

```bash
cd test/harness && npm run capture
```

## CI Workflows

- **Base SDKs:** Individual workflows per SDK (Go, Node.js, .NET, Python)
- **Additional SDKs:** Matrix workflow `additional-sdk-tests.yml` with 37 jobs
- **Trigger:** Push to main, PRs, manual dispatch
- **Matrix:** Tests run on ubuntu-latest (most), macos-latest (Swift, Obj-C)
