# External Resources & Official Documentation

Quick links to official documentation for every language and tool in the SDK ecosystem.

## GitHub Copilot

| Resource | Link |
|----------|------|
| GitHub Copilot docs | [docs.github.com/copilot](https://docs.github.com/en/copilot) |
| Copilot CLI docs | [docs.github.com/copilot/how-tos/copilot-cli](https://docs.github.com/en/copilot/how-tos/copilot-cli) |
| Copilot CLI repository | [github.com/github/copilot-cli](https://github.com/github/copilot-cli) |
| Copilot CLI releases (including `copilot-runtime` packages) | [github.com/github/copilot-cli/releases](https://github.com/github/copilot-cli/releases) |
| Microsoft Copilot SDK (upstream, formerly `github/copilot-sdk`) | [github.com/microsoft/copilot-sdk](https://github.com/microsoft/copilot-sdk) |
| Copilot pricing | [github.com/features/copilot#pricing](https://github.com/features/copilot#pricing) |
| Requests and billing | [docs.github.com/copilot/concepts/billing](https://docs.github.com/en/copilot/concepts/billing/copilot-requests) |
| Awesome Copilot (includes the SDK cookbook) | [github.com/github/awesome-copilot](https://github.com/github/awesome-copilot) |

## Protocols & standards

| Resource | Link |
|----------|------|
| JSON-RPC 2.0 specification | [jsonrpc.org/specification](https://www.jsonrpc.org/specification) |
| Model Context Protocol (MCP) | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| OpenTelemetry | [opentelemetry.io](https://opentelemetry.io) |
| SLSA framework | [slsa.dev](https://slsa.dev) |
| OpenID Connect in GitHub Actions (trusted publishing) | [docs.github.com](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect) |
| Artifact attestations | [docs.github.com](https://docs.github.com/en/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds) |
| `gh attestation verify` | [cli.github.com/manual](https://cli.github.com/manual/gh_attestation_verify) |

## Core SDK languages

| Language | Official docs | Package | Identity |
|----------|---------------|---------|----------|
| **Node.js / TypeScript** | [nodejs.org/docs](https://nodejs.org/docs/latest/api/) · [typescriptlang.org](https://www.typescriptlang.org/docs/) | [npm](https://www.npmjs.com/package/copilot-sdk-supercharged) | `copilot-sdk-supercharged`; runtime in `@microsoft/copilot-sdk-<platform>` |
| **Python** | [docs.python.org](https://docs.python.org/3/) · [asyncio](https://docs.python.org/3/library/asyncio.html) | [PyPI](https://pypi.org/project/copilot-sdk-supercharged/) | `copilot-sdk-supercharged`; `import copilot` |
| **Go** | [go.dev/doc](https://go.dev/doc/) | [pkg.go.dev](https://pkg.go.dev/github.com/microsoft/copilot-sdk/go/v2) | Module `github.com/microsoft/copilot-sdk/go/v2` |
| **.NET / C#** | [learn.microsoft.com/dotnet](https://learn.microsoft.com/en-us/dotnet/) | [NuGet](https://www.nuget.org/packages/CopilotSDK.Supercharged) | `CopilotSDK.Supercharged`; namespace `Microsoft.Copilot` |

## Additional SDK languages

| Language | Official docs | Install (per the READMEs) | Key libraries |
|----------|---------------|-------------------------------|---------------|
| **Java** | [docs.oracle.com/javase](https://docs.oracle.com/en/java/) | [Maven Central](https://central.sonatype.com/artifact/io.github.jeremiahjordanisaacson/copilot-sdk-supercharged) | Jackson, Maven |
| **Rust** | [doc.rust-lang.org](https://doc.rust-lang.org/book/) | [crates.io](https://crates.io/crates/copilot-sdk-supercharged) | tokio, serde |
| **Ruby** | [ruby-doc.org](https://ruby-doc.org/) | [RubyGems](https://rubygems.org/gems/copilot-sdk-supercharged) | Ruby standard library |
| **PHP** | [php.net/docs](https://www.php.net/docs.php) | Composer path repository (not on Packagist yet) | PSR-4 |
| **Kotlin** | [kotlinlang.org/docs](https://kotlinlang.org/docs/home.html) | Gradle from `mavenLocal()` (not on Maven Central yet) | Coroutines, kotlinx.serialization |
| **Dart** | [dart.dev/docs](https://dart.dev/docs) | `pubspec.yaml` path dependency (not on pub.dev yet) | Streams, Completers |
| **Lua** | [lua.org/manual](https://www.lua.org/manual/5.4/) | [LuaRocks](https://luarocks.org/modules/jeremiahisaacson/copilot-sdk-supercharged): `luarocks install copilot-sdk-supercharged` | lua-cjson |
| **Swift** | [swift.org/documentation](https://www.swift.org/documentation/) | Swift Package Manager | Actors, async/await, Codable |
| **C++** | [cppreference.com](https://en.cppreference.com/) | CMake | nlohmann/json |
| **C** | [cppreference.com/c](https://en.cppreference.com/c) | CMake | cJSON, pthreads |
| **Scala** | [docs.scala-lang.org](https://docs.scala-lang.org/) | sbt `publishLocal` or a `ProjectRef` to a clone | circe, Futures |
| **R** | [cran.r-project.org](https://cran.r-project.org/manuals.html) | From source | R6, processx, jsonlite |
| **Perl** | [perldoc.perl.org](https://perldoc.perl.org/) | From a clone (not on CPAN yet) | Moo, IPC::Open3 |
| **Elixir** | [elixir-lang.org/docs](https://elixir-lang.org/docs.html) | [Hex](https://hex.pm/packages/copilot_sdk_supercharged) | GenServer, Port, Jason |
| **Shell / Bash** | [gnu.org/software/bash](https://www.gnu.org/software/bash/manual/) | Source | coproc, jq |
| **Haskell** | [haskell.org/documentation](https://www.haskell.org/documentation/) | Cabal, from a clone (not on Hackage yet) | STM, async, aeson |
| **Clojure** | [clojure.org/reference](https://clojure.org/reference/reader) | [Clojars](https://clojars.org/net.clojars.jeremiahisaacson/copilot-sdk-supercharged) | core.async, cheshire |
| **MATLAB** | [mathworks.com/help](https://www.mathworks.com/help/matlab/) | `addpath` | handle classes, Java I/O |
| **Delphi / Object Pascal** | [docwiki.embarcadero.com](https://docwiki.embarcadero.com/RADStudio/) | Manual (`delphi/src` on the search path) | TTask, TEvent |
| **Ada** | [learn.adacore.com](https://learn.adacore.com/) | Alire, pinned to a clone | tagged types, tasks |
| **V (Vlang)** | [V documentation](https://github.com/vlang/v/blob/master/doc/docs.md) | `import copilot` (`vlang/src`) | spawn, chan |
| **Crystal** | [crystal-lang.org/docs](https://crystal-lang.org/docs/) | `shards install` with a path dependency | fibers, channels |
| **OCaml** | [ocaml.org/docs](https://ocaml.org/docs) | `opam install .` from a clone | Lwt, Yojson |
| **D** | [dlang.org/documentation](https://dlang.org/documentation.html) | `dub.json`: `"copilot-sdk": { "path": "../dlang" }` | std.json, std.process |
| **COBOL** | [gnucobol.sourceforge.io](https://gnucobol.sourceforge.io/) | GnuCOBOL | STRING/UNSTRING, CALL |
| **Erlang** | [erlang.org/doc](https://www.erlang.org/doc/) | rebar3 project application (not on Hex) | gen_server, jsx |
| **Groovy** | [groovy-lang.org/documentation](https://groovy-lang.org/documentation.html) | Gradle from `mavenLocal()` (not on Maven Central yet) | closures, JsonSlurper |
| **Nim** | [nim-lang.org/documentation](https://nim-lang.org/documentation.html) | `nimble install` from a clone | asyncdispatch, osproc |
| **Tcl** | [tcl-lang.org/doc](https://www.tcl-lang.org/doc/) | `package require copilot::client` | namespaces, dicts, fileevent |
| **Visual Basic** | [learn.microsoft.com/visual-basic](https://learn.microsoft.com/en-us/dotnet/visual-basic/) | Project reference (not on NuGet yet) | Async/Await, Events |
| **Fortran** | [fortran-lang.org/learn](https://fortran-lang.org/learn/) | [fpm](https://fpm.fortran-lang.org/) path dependency | iso_c_binding |
| **Objective-C** | [developer.apple.com](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/) | Local SPM package or CocoaPods `:path` | Foundation, NSTask, GCD |
| **F#** | [fsharp.org](https://fsharp.org/) · [learn.microsoft.com/fsharp](https://learn.microsoft.com/en-us/dotnet/fsharp/) | Project reference (not on NuGet yet) | Async workflows, discriminated unions |
| **Julia** | [docs.julialang.org](https://docs.julialang.org/) | `Pkg.add(url=..., subdir="julia", rev="v3.1.1")` | Tasks, JSON3 |
| **Zig** | [ziglang.org/documentation](https://ziglang.org/documentation/master/) | From a clone (`zig build`) | comptime, allocators |
| **Solidity** | [docs.soliditylang.org](https://docs.soliditylang.org/) | Build from source: `cd solidity && npm install && npm run build` | TypeScript helpers on top of the Node.js SDK |

The main README's registry badges cover npm, PyPI, crates.io, NuGet, Maven Central, RubyGems, Hex, Clojars, and LuaRocks. The Hex package is the Elixir SDK. The other additional SDKs aren't in a registry yet, so install them from source or a clone of the repository; see [Installation](Installation).

## Model providers (BYOK)

| Provider | API docs | Console |
|----------|----------|---------|
| **OpenAI** | [developers.openai.com/api/docs](https://developers.openai.com/api/docs) | [platform.openai.com](https://platform.openai.com) |
| **Microsoft Foundry / Azure OpenAI** | [learn.microsoft.com/azure/foundry](https://learn.microsoft.com/en-us/azure/foundry/) | [ai.azure.com](https://ai.azure.com) |
| **Anthropic** | [platform.claude.com/docs](https://platform.claude.com/docs/en/home) | [platform.claude.com](https://platform.claude.com/) |
| **Google Gemini** (experimental) | [ai.google.dev/gemini-api/docs](https://ai.google.dev/gemini-api/docs) | [aistudio.google.com](https://aistudio.google.com) |
| **Ollama** (local) | [ollama.com](https://ollama.com) | |
| **Microsoft Foundry Local** | [foundrylocal.ai](https://foundrylocal.ai) | |

Other OpenAI-compatible endpoints, such as vLLM or LiteLLM, work with the `openai` provider type. See [BYOK](BYOK).

## GitHub Actions used

| Action | Purpose | Docs |
|--------|---------|------|
| `actions/checkout@v6` | Repository checkout | [GitHub](https://github.com/actions/checkout) |
| `actions/setup-node@v6` | Node.js setup | [GitHub](https://github.com/actions/setup-node) |
| `actions/setup-python@v6` | Python setup | [GitHub](https://github.com/actions/setup-python) |
| `astral-sh/setup-uv@v7` | uv for the Python SDK | [GitHub](https://github.com/astral-sh/setup-uv) |
| `actions/setup-go@v6` | Go setup | [GitHub](https://github.com/actions/setup-go) |
| `actions/setup-dotnet@v4`, `@v5` | .NET, F#, and Visual Basic setup | [GitHub](https://github.com/actions/setup-dotnet) |
| `actions/setup-java@v4`, `@v5` | JDK for Java, Kotlin, Scala, and Groovy | [GitHub](https://github.com/actions/setup-java) |
| `actions/attest-build-provenance@v2` | SLSA build provenance | [GitHub](https://github.com/actions/attest-build-provenance) |
| `github/codeql-action@v3` | CodeQL scanning | [GitHub](https://github.com/github/codeql-action) |
| `pypa/gh-action-pypi-publish@release/v1` | PyPI trusted publishing | [GitHub](https://github.com/pypa/gh-action-pypi-publish) |
| `NuGet/login@v1` | NuGet trusted publishing | [GitHub](https://github.com/NuGet/login) |
| `rubygems/configure-rubygems-credentials@v2.1.0` | RubyGems trusted publishing | [GitHub](https://github.com/rubygems/configure-rubygems-credentials) |
| `rust-lang/crates-io-auth-action@v1` | crates.io trusted publishing | [GitHub](https://github.com/rust-lang/crates-io-auth-action) |
| `dtolnay/rust-toolchain@stable` | Rust setup | [GitHub](https://github.com/dtolnay/rust-toolchain) |
| `ruby/setup-ruby@v1` | Ruby setup | [GitHub](https://github.com/ruby/setup-ruby) |
| `shivammathur/setup-php@v2` | PHP setup | [GitHub](https://github.com/shivammathur/setup-php) |
| `gradle/actions/setup-gradle@v4` | Gradle for Kotlin and Groovy | [GitHub](https://github.com/gradle/actions) |
| `sbt/setup-sbt@v1` | sbt for Scala | [GitHub](https://github.com/sbt/setup-sbt) |
| `dart-lang/setup-dart@v1` | Dart setup | [GitHub](https://github.com/dart-lang/setup-dart) |
| `r-lib/actions/setup-r@v2` | R setup | [GitHub](https://github.com/r-lib/actions) |
| `erlef/setup-beam@v1` | Elixir and Erlang setup | [GitHub](https://github.com/erlef/setup-beam) |
| `crystal-lang/install-crystal@v1` | Crystal setup | [GitHub](https://github.com/crystal-lang/install-crystal) |
| `julia-actions/setup-julia@v2` | Julia setup | [GitHub](https://github.com/julia-actions/setup-julia) |
| `haskell-actions/setup@v2` | Haskell (GHC and Cabal) setup | [GitHub](https://github.com/haskell-actions/setup) |
| `ocaml/setup-ocaml@v3` | OCaml setup | [GitHub](https://github.com/ocaml/setup-ocaml) |
