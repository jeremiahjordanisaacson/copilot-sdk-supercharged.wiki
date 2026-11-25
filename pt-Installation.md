> [English](Installation) | [Español](es-Installation) | [Français](fr-Installation) | [Deutsch](de-Installation) | [Português](pt-Installation) | [日本語](ja-Installation) | [中文](zh-Installation) | [한국어](ko-Installation) | [Italiano](it-Installation) | [हिन्दी](hi-Installation)

# Instalação

Versão atual: **v3.1.1** (2026-11-24). Desde a v3.0.0, todos os SDKs usam o protocolo SDK 4 e exigem o **Copilot CLI 1.0.113 ou mais recente**.

## SDKs principais

| Linguagem | Instalação | Runtime do Copilot | README |
|---|---|---|---|
| **Node.js / TypeScript** | `npm install copilot-sdk-supercharged` | Instalado automaticamente por meio de um pacote opcional `@microsoft/copilot-sdk-<platform>` | [`nodejs/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md) |
| **Python** | `pip install copilot-sdk-supercharged` | Copilot CLI 1.0.113 ou mais recente, ou `COPILOT_CLI_PATH` (você também pode executar `python -m copilot download-runtime --in-process`) | [`python/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md) |
| **Go** | `go get github.com/microsoft/copilot-sdk/go/v2` | `COPILOT_CLI_PATH` (Copilot CLI 1.0.113 ou mais recente), ou o CLI incorporado com `go tool bundler` | [`go/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md) |
| **.NET / C#** | `dotnet add package CopilotSDK.Supercharged` | Baixado durante o build | [`dotnet/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md) |

Os SDKs principais usam a API v3: um modo de cliente explícito (`coding-agent` ou `empty`) e opções de sessão agrupadas. Veja exemplos em [Primeiros passos](pt-Getting-Started).

## SDKs adicionais (36 linguagens)

Esses SDKs iniciam o Copilot CLI como processo filho: instale o [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 ou mais recente, ou defina `COPILOT_CLI_PATH`. Desde a v3.0.0, eles convertem internamente as opções existentes para o protocolo 4, então a API deles não muda. A maioria dos SDKs também aceita uma opção com o caminho do CLI (veja o README do SDK); o SDK para Rust sempre exige `cli_path`.

| Linguagem | Instalação | README |
|---|---|---|
| **Ada** | Alire (fixado em um clone) | [`ada/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md) |
| **C** | CMake | [`c/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md) |
| **C++** | CMake | [`cpp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md) |
| **Clojure** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` | [`clojure/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md) |
| **COBOL** | GnuCOBOL | [`cobol/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md) |
| **Crystal** | `shards install` (dependência de caminho) | [`crystal/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md) |
| **D** | `dub.json`: `"copilot-sdk": { "path": "../dlang" }` | [`dlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md) |
| **Dart** | pub (dependência de caminho) | [`dart/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md) |
| **Delphi / Object Pascal** | Manual (`delphi/src` no caminho de pesquisa) | [`delphi/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md) |
| **Elixir** | `{:copilot_sdk_supercharged, "~> 3.1"}` | [`elixir/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md) |
| **Erlang** | `apps/copilot_sdk` (copie `erlang/src` + `rebar.config`) | [`erlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md) |
| **F#** | `dotnet add reference` (a partir de um clone) | [`fsharp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md) |
| **Fortran** | `fpm` | [`fortran/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md) |
| **Groovy** | Gradle (`publishToMavenLocal` a partir de um clone) | [`groovy/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md) |
| **Haskell** | Cabal (caminho no `cabal.project`) | [`haskell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md) |
| **Java** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` | [`java/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) |
| **Julia** | `Pkg.add(url=..., subdir="julia")` | [`julia/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md) |
| **Kotlin** | Gradle (`publishToMavenLocal` a partir de um clone) | [`kotlin/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md) |
| **Lua** | `luarocks install copilot-sdk-supercharged` | [`lua/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md) |
| **MATLAB** | `addpath` | [`matlab/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md) |
| **Nim** | `nimble install` (a partir de um clone) | [`nim/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md) |
| **Objective-C** | SPM / CocoaPods (pacote local) | [`objc/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md) |
| **OCaml** | `opam install .` (a partir de um clone) | [`ocaml/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md) |
| **Perl** | `cpanm --installdeps .` (a partir de um clone) | [`perl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md) |
| **PHP** | Composer (repositório do tipo path) | [`php/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md) |
| **R** | A partir do código-fonte | [`r/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md) |
| **Ruby** | `gem install copilot-sdk-supercharged` | [`ruby/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md) |
| **Rust** | `cargo add copilot-sdk-supercharged` | [`rust/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md) |
| **Scala** | sbt | [`scala/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md) |
| **Shell / Bash** | Source | [`shell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md) |
| **Solidity** | `cd solidity && npm install && npm run build` | [`solidity/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md) |
| **Swift** | Swift Package Manager | [`swift/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md) |
| **Tcl** | `package require copilot::client` | [`tcl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md) |
| **V (Vlang)** | `import copilot` (`vlang/src`) | [`vlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md) |
| **Visual Basic** | `dotnet add reference` (a partir de um clone) | [`visualbasic/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md) |
| **Zig** | `zig build` (a partir de um clone) | [`zig/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md) |

O SDK para Erlang não é publicado no Hex (o pacote `copilot_sdk_supercharged` do Hex é o SDK para Elixir). Copie `erlang/src` e `erlang/rebar.config` da tag da versão (por exemplo, `v3.1.1`) para `apps/copilot_sdk` no seu projeto rebar3.

Quando a tabela indica uma ferramenta em vez de um comando (por exemplo, CMake, Gradle ou Source), siga os passos de configuração no README do SDK. A referência é a tabela "Available SDKs" do [README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#available-sdks).
