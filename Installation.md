# Installation

This page covers v3.1.1. Every SDK speaks **SDK protocol 4**, so it needs a Copilot runtime from **Copilot CLI 1.0.113 or newer**.

## Requirements

- **Copilot runtime:** Copilot CLI 1.0.113 or newer. Older runtimes fail the protocol check when the client starts.
- **RPCs added in v3.1.0:** the MCP secret store (`mcp.secrets.*`) and plugin extension approvals (`permissions.extensionApprovals.*`) are experimental and need Copilot CLI 1.0.116 or newer. v3.1.1 still pins the core SDK runtime at 1.0.113, which rejects these methods as unknown, so point the SDK at a newer CLI to use them.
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

These SDKs keep their existing APIs and translate their options to protocol 4 internally. Many of them aren't in a package registry yet; for those, the table shows how to install from a clone of the repository:

```bash
git clone https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged.git
```

Paths in the table are examples; point them at your clone.

| Language | Install | Notes |
|----------|---------|-------|
| **[Ada](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md)** | Alire, pinned to a clone | The crate `copilot_sdk_supercharged` isn't in the Alire index yet. In `alire.toml`, add `copilot_sdk_supercharged = "^3.1.0"` under `[[depends-on]]` and a `[[pins]]` path to the clone's `ada/` directory |
| **[C](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md)** | CMake | Build from a clone; cJSON is fetched automatically |
| **[C++](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md)** | CMake | Build from a clone; nlohmann/json is fetched automatically |
| **[Clojure](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md)** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged {:mvn/version "3.1.1"}` | Clojars. Leiningen: `[net.clojars.jeremiahisaacson/copilot-sdk-supercharged "3.1.1"]` |
| **[COBOL](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md)** | GnuCOBOL | Build from a clone: `make all` in `cobol/` |
| **[Crystal](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md)** | `shards install` | Path dependency `copilot-sdk-supercharged` on the clone's `crystal/` directory, then `require "copilot-sdk-supercharged/copilot_sdk"` |
| **[D](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md)** | `dub.json` path dependency | `"copilot-sdk": { "path": "../dlang" }` |
| **[Dart](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md)** | `pubspec.yaml` path dependency | Not on pub.dev yet: `copilot_sdk_supercharged` with `path: ../copilot-sdk-supercharged/dart` |
| **[Delphi / Object Pascal](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md)** | Manual | Not a Boss package: add the clone's `delphi/src` to your project's search path |
| **[Elixir](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md)** | `{:copilot_sdk_supercharged, "~> 3.1"}` | Hex |
| **[Erlang](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md)** | rebar3 project application | Not on Hex: copy `erlang/src` and `erlang/rebar.config` from the release tag into `apps/copilot_sdk` of your project ([details](#erlang)) |
| **[F#](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md)** | Project reference | Not on NuGet yet: `dotnet add reference path/to/copilot-sdk-supercharged/fsharp/src/CopilotSDK.Supercharged.FSharp.fsproj` |
| **[Fortran](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md)** | `fpm` path dependency | Not in the fpm registry: `copilot-sdk-supercharged = { path = "../copilot-sdk-supercharged/fortran" }` |
| **[Groovy](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md)** | Gradle, from `mavenLocal()` | Not on Maven Central yet: run `gradle publishToMavenLocal` in the clone's `groovy/`, then depend on `io.github.jeremiahjordanisaacson:copilot-sdk-groovy:3.1.1` |
| **[Haskell](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md)** | Cabal, from a clone | Not on Hackage yet: list the clone's `haskell/` directory under `packages:` in `cabal.project`, then `build-depends: copilot-sdk-supercharged` |
| **[Java](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md)** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged:3.1.1` | Maven Central; Java 17+ ([details](#java)) |
| **[Julia](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md)** | `Pkg.add(url="https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged", subdir="julia", rev="v3.1.1")` | Not in the General registry yet. From a clone: `Pkg.develop(path="julia")` |
| **[Kotlin](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md)** | Gradle, from `mavenLocal()` | Not on Maven Central yet: run `gradle publishToMavenLocal` in the clone's `kotlin/`, then depend on `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged-kotlin:3.1.1` plus `kotlinx-coroutines-core` and `kotlinx-serialization-json` |
| **[Lua](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md)** | `luarocks install copilot-sdk-supercharged` | LuaRocks serves 3.1.1. From a clone, run `luarocks make copilot-sdk-supercharged-3.1.1-1.rockspec` in `lua/` |
| **[MATLAB](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md)** | `addpath` | `addpath('/path/to/copilot-sdk-supercharged/matlab')` |
| **[Nim](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md)** | `nimble install` in the clone's `nim/` | Not in the Nimble package directory yet. Then `requires "copilot_sdk >= 3.1.0"` |
| **[Objective-C](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md)** | Local SPM package or CocoaPods `:path` | Not in a registry: `.package(path: "../objc")` with the `CopilotObjCSDK` product, or `pod 'CopilotObjCSDK', :path => '../objc/CopilotSDK.podspec'` |
| **[OCaml](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md)** | `opam install .` in the clone's `ocaml/` | Not in the opam repository yet. Then `(libraries copilot-sdk-supercharged)` in your `dune` file |
| **[Perl](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md)** | From a clone | The `GitHub-Copilot` distribution isn't on CPAN yet. In `perl/`: `cpanm --installdeps .`, then `perl Makefile.PL`, `make`, `make test`, and `make install` |
| **[PHP](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md)** | Composer path repository | `github/copilot-sdk-supercharged` isn't on Packagist yet: `composer config repositories.copilot-sdk-supercharged path ../copilot-sdk-supercharged/php`, then `composer require "github/copilot-sdk-supercharged:*@dev"` |
| **[R](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md)** | From source | `install.packages("path/to/copilot-sdk-supercharged/r", repos = NULL, type = "source")`; package `copilot.sdk.supercharged` |
| **[Ruby](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md)** | `gem install copilot-sdk-supercharged` | RubyGems |
| **[Rust](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md)** | `copilot-sdk-supercharged = "3.1"` | crates.io; import as `copilot_sdk` ([details](#rust)) |
| **[Scala](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md)** | sbt, after `sbt publishLocal` | `libraryDependencies += "io.github.jeremiahjordanisaacson" %% "copilot-sdk-supercharged" % "3.1.1"`, or a `ProjectRef` to the clone's `scala/` |
| **[Shell / Bash](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md)** | Source | `source shell/lib/copilot_sdk.sh`; needs bash 4+ and `jq` |
| **[Solidity](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md)** | From source | Not on npm yet: `npm install` and `npm run build` in the clone's `solidity/`, then `npm install ../copilot-sdk-supercharged/solidity`. Built on the Node.js SDK |
| **[Swift](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md)** | Swift Package Manager | `.package(url: "https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged", from: "3.1.0")`, product `CopilotSDK` |
| **[Tcl](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md)** | `package require copilot::client` | Add the clone's `tcl/lib` to `auto_path` |
| **[V (Vlang)](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md)** | From a clone | Not on VPM: link the clone's `vlang/src` to `~/.vmodules/copilot`, then `import copilot` |
| **[Visual Basic](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md)** | Project reference | Not on NuGet yet: `dotnet add reference path/to/copilot-sdk-supercharged/visualbasic/CopilotSDK.Supercharged.VB.vbproj` |
| **[Zig](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md)** | From a clone | Build with `zig build` in `zig/` |

Each language name links to that SDK's README, which has full install steps and examples.

### Java

Java and Rust are fork-owned SDKs. They are not the upstream Microsoft Java and Rust SDKs, so use their own READMEs ([Java](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md), [Rust](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md)).

Maven:

```xml
<dependency>
    <groupId>io.github.jeremiahjordanisaacson</groupId>
    <artifactId>copilot-sdk-supercharged</artifactId>
    <version>3.1.1</version>
</dependency>
```

Gradle:

```groovy
implementation 'io.github.jeremiahjordanisaacson:copilot-sdk-supercharged:3.1.1'
```

The Java package is `com.github.copilot`.

### Rust

Add to your `Cargo.toml`:

```toml
[dependencies]
copilot-sdk-supercharged = "3.1"
tokio = { version = "1", features = ["full"] }
serde_json = "1"
```

The package is `copilot-sdk-supercharged`, but its library crate is named `copilot_sdk`, so code imports `use copilot_sdk::*;`.

### Erlang

The Erlang SDK isn't published to Hex (the `copilot_sdk_supercharged` package on Hex is the Elixir SDK). Add it to your rebar3 project as an application: copy `src/` and `rebar.config` from the `erlang/` directory of a release tag to `apps/copilot_sdk`. The directory must be named `copilot_sdk`.

```bash
git clone --depth 1 --branch v3.1.1 https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged.git copilot-sdk-src
mkdir -p apps/copilot_sdk
cp -R copilot-sdk-src/erlang/src copilot-sdk-src/erlang/rebar.config apps/copilot_sdk/
rm -rf copilot-sdk-src
rebar3 compile
```

The OTP application is `copilot_sdk`: list it in the `applications` of your `.app.src`. Its only dependency, `jsx`, is declared in `apps/copilot_sdk/rebar.config` and fetched from Hex. The Erlang SDK finds the CLI through the `cli_path` client option, then `COPILOT_CLI_PATH`, then `copilot` on `PATH`.

## Published registries

| Registry | Package |
|----------|---------|
| [npm](https://www.npmjs.com/package/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [PyPI](https://pypi.org/project/copilot-sdk-supercharged/) | `copilot-sdk-supercharged` |
| [crates.io](https://crates.io/crates/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [NuGet](https://www.nuget.org/packages/CopilotSDK.Supercharged) | `CopilotSDK.Supercharged` |
| [Maven Central](https://central.sonatype.com/artifact/io.github.jeremiahjordanisaacson/copilot-sdk-supercharged) | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` (Java) |
| [RubyGems](https://rubygems.org/gems/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |
| [Hex](https://hex.pm/packages/copilot_sdk_supercharged) | `copilot_sdk_supercharged` (Elixir) |
| [Clojars](https://clojars.org/net.clojars.jeremiahisaacson/copilot-sdk-supercharged) | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` |
| [LuaRocks](https://luarocks.org/modules/jeremiahisaacson/copilot-sdk-supercharged) | `copilot-sdk-supercharged` |

npm, PyPI, NuGet, RubyGems, and crates.io releases use trusted publishing (OIDC), so no long-lived registry API keys are stored.

## Next steps

- [Getting Started](Getting-Started)
- [Quick Start: All 40 Languages](Quick-Start-All-Languages)
- [Authentication](Authentication)
- [Migration Guide](Migration-Guide) if you are upgrading from v2.x or v3.1.0
