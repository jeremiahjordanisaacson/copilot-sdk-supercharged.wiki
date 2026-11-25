# Installation

This page covers v3.1.0. Every SDK speaks **SDK protocol 4**, so it needs a Copilot runtime from **Copilot CLI 1.0.113 or newer**.

## Requirements

- **Copilot runtime:** Copilot CLI 1.0.113 or newer. Older runtimes fail the protocol check when the client starts.
- **Experimental v3.1.0 RPCs:** the MCP secret store (`mcp.secrets.*`) and plugin extension approvals (`permissions.extensionApprovals.*`) need Copilot CLI 1.0.116 or newer. v3.1.0 still pins the core SDK runtime at 1.0.113, which rejects these methods as unknown, so point the SDK at a newer CLI to use them.
- **Account:** a GitHub Copilot subscription, or a [BYOK](BYOK) provider. See [Authentication](Authentication).

### How each SDK gets its runtime

| SDK | Runtime |
|-----|---------|
| **Node.js** | Installed with the SDK through an optional `@microsoft/copilot-sdk-<platform>` package, so startup downloads nothing. Set `COPILOT_CLI_PATH` to use an existing installation instead. |
| **.NET** | The package downloads the pinned CLI runtime for your build's runtime identifier at build time and verifies it against `SHA256SUMS.txt`. |
| **Python** | Install the Copilot CLI or set `COPILOT_CLI_PATH`. Published packages can also download the pinned runtime: `python -m copilot download-runtime --in-process`. |
| **Go** | Install the Copilot CLI and set `COPILOT_CLI_PATH`, or embed the runtime in your binary with the bundler (below). The Go SDK does not search `PATH`. |
| **36 additional SDKs** | Install the Copilot CLI and put it on `PATH`, set `COPILOT_CLI_PATH`, or pass the SDK's CLI path option. The Rust SDK always needs `cli_path`. |

Get the CLI from [github.com/features/copilot/cli](https://github.com/features/copilot/cli).

## Core SDKs (4 languages)

The core SDKs follow Microsoft Copilot SDK 2.0.

| Language | Install | Language runtime |
|----------|---------|------------------|
| **[Node.js / TypeScript](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md)** | `npm install copilot-sdk-supercharged` | Node.js ^20.19.0 or >=22.12.0 |
| **[Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md)** | `pip install copilot-sdk-supercharged` | Python 3.11+ |
| **[Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md)** | `go get github.com/microsoft/copilot-sdk/go/v2` | Go 1.26.0+ |
| **[.NET / C#](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)** | `dotnet add package CopilotSDK.Supercharged` | Any .NET Standard 2.0 implementation |

Package identities:

- **Node.js:** import from `"copilot-sdk-supercharged"`.
- **Python:** the import package is `copilot`. Add OpenTelemetry support with `pip install "copilot-sdk-supercharged[telemetry]"`.
- **Go:** import `copilot "github.com/microsoft/copilot-sdk/go/v2"`.
- **.NET:** the namespace is `Microsoft.Copilot`.

### Python runtime download

```bash
pip install copilot-sdk-supercharged
python -m copilot download-runtime --in-process
```

The command downloads the platform package, verifies it against the release's `SHA256SUMS.txt`, and stages the runtime locally. If you skip it, the SDK stages the runtime on first use. Set `COPILOT_SKIP_CLI_DOWNLOAD=1` to turn that off.

### Go bundler

```bash
go get github.com/microsoft/copilot-sdk/go/v2
go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler   # once per module
go tool bundler                                                   # before each build
```

Run the bundler from your `main` package directory. Without the bundler or `COPILOT_CLI_PATH`, `client.Start` fails with `managed Copilot runtime unavailable: the embedded bundle does not contain copilot-runtime`.

## Additional SDKs (36 languages)

These SDKs keep their existing APIs and translate their options to protocol 4 internally.

| Language | Install | Notes |
|----------|---------|-------|
| **[Ada](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md)** | Alire | Crate `copilot_sdk_supercharged` |
| **[C](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md)** | CMake | cJSON is fetched automatically |
| **[C++](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md)** | CMake | nlohmann/json is fetched automatically |
| **[Clojure](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md)** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` | Clojars |
| **[COBOL](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md)** | GnuCOBOL | `make all` in `cobol/` |
| **[Crystal](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md)** | `shards install` | |
| **[D](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md)** | DUB | Add `copilot-sdk` to `dub.json` |
| **[Dart](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md)** | pub | Package `copilot_sdk_supercharged` |
| **[Delphi / Object Pascal](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md)** | Boss / Manual | Add `delphi/src` to the search path |
| **[Elixir](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md)** | `{:copilot_sdk_supercharged, "~> 3.1"}` | Hex |
| **[Erlang](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md)** | Rebar3 | |
| **[F#](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md)** | `dotnet add package CopilotSDK.Supercharged.FSharp` | |
| **[Fortran](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md)** | `fpm` | |
| **[Groovy](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md)** | Gradle | |
| **[Haskell](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md)** | Cabal | Package `copilot-sdk-supercharged` |
| **[Java](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md)** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` | Maven Central; Java 17+ |
| **[Julia](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md)** | `Pkg.add("CopilotSDK")` | Or `Pkg.develop(path="julia")` from a clone |
| **[Kotlin](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md)** | Gradle | |
| **[Lua](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md)** | `luarocks install copilot-sdk-supercharged` | LuaRocks |
| **[MATLAB](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md)** | `addpath` | |
| **[Nim](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md)** | `nimble install copilot_sdk` | |
| **[Objective-C](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md)** | CocoaPods / SPM | |
| **[OCaml](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md)** | `opam install copilot-sdk-supercharged` | |
| **[Perl](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md)** | CPAN | Module `GitHub::Copilot::Client` |
| **[PHP](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md)** | Composer | Package `github/copilot-sdk-supercharged` |
| **[R](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md)** | CRAN | Package `copilot.sdk.supercharged` |
| **[Ruby](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md)** | `gem install copilot-sdk-supercharged` | RubyGems |
| **[Rust](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md)** | `cargo add copilot-sdk-supercharged` | crates.io; import as `copilot_sdk` |
| **[Scala](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md)** | sbt | |
| **[Shell / Bash](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md)** | Source | `source shell/lib/copilot_sdk.sh`; needs bash 4+ and `jq` |
| **[Solidity](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md)** | Source | Not on npm yet: `cd solidity && npm install && npm run build`; off-chain tooling built on the Node.js SDK |
| **[Swift](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md)** | Swift Package Manager | Product `CopilotSDK` |
| **[Tcl](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md)** | `package require copilot::client` | Add `tcl/lib` to `auto_path` |
| **[V (Vlang)](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md)** | Source | Clone the repo and `import copilot` from `vlang/src` |
| **[Visual Basic](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md)** | `dotnet add package CopilotSDK.Supercharged.VB` | |
| **[Zig](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md)** | `zig fetch` | |

Each language name links to that SDK's README, which has full install steps and examples.

### Java

Java and Rust are fork-owned SDKs. They are not the upstream Microsoft Java and Rust SDKs, so use their own READMEs ([Java](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md), [Rust](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md)).

Maven:

```xml
<dependency>
    <groupId>io.github.jeremiahjordanisaacson</groupId>
    <artifactId>copilot-sdk-supercharged</artifactId>
    <version>3.1.0</version>
</dependency>
```

Gradle:

```groovy
implementation 'io.github.jeremiahjordanisaacson:copilot-sdk-supercharged:3.1.0'
```

The Java package is `com.github.copilot`.

### Rust

```bash
cargo add copilot-sdk-supercharged
cargo add tokio --features full
```

The crate's library name is `copilot_sdk`, so code imports `use copilot_sdk::*;`.

## Published registries

| Registry | Package |
|----------|---------|
| [npm](https://www.npmjs.com/package/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [PyPI](https://pypi.org/project/copilot-sdk-supercharged/) | `copilot-sdk-supercharged` |
| [crates.io](https://crates.io/crates/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [NuGet](https://www.nuget.org/packages/CopilotSDK.Supercharged) | `CopilotSDK.Supercharged` |
| [Maven Central](https://central.sonatype.com/artifact/io.github.jeremiahjordanisaacson/copilot-sdk-supercharged) | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` |
| [RubyGems](https://rubygems.org/gems/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [Hex](https://hex.pm/packages/copilot_sdk_supercharged) | `copilot_sdk_supercharged` |
| [Clojars](https://clojars.org/net.clojars.jeremiahisaacson/copilot-sdk-supercharged) | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` |
| [LuaRocks](https://luarocks.org/modules/jeremiahisaacson/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |

npm, PyPI, NuGet, RubyGems, and crates.io releases use trusted publishing (OIDC), so no long-lived registry API keys are stored.

## Next steps

- [Getting Started](Getting-Started)
- [Quick Start: All 40 Languages](Quick-Start-All-Languages)
- [Authentication](Authentication)
- [Migration Guide](Migration-Guide) if you are upgrading from v2.x
