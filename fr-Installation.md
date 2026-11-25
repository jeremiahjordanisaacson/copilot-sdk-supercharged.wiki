> [English](Installation) | [Español](es-Installation) | [Français](fr-Installation) | [Deutsch](de-Installation) | [Português](pt-Installation) | [日本語](ja-Installation) | [中文](zh-Installation) | [한국어](ko-Installation) | [Italiano](it-Installation) | [हिन्दी](hi-Installation)

# Installation

Version actuelle : **v3.1.1** (2026-11-24). Depuis la v3.0.0, tous les SDK utilisent le protocole SDK 4 et nécessitent **Copilot CLI 1.0.113 ou une version ultérieure**.

## SDK principaux

| Langage | Installation | Runtime Copilot | README |
|---|---|---|---|
| **Node.js / TypeScript** | `npm install copilot-sdk-supercharged` | Installé automatiquement via un paquet optionnel `@microsoft/copilot-sdk-<platform>` | [`nodejs/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md) |
| **Python** | `pip install copilot-sdk-supercharged` | Copilot CLI 1.0.113 ou ultérieure, ou `COPILOT_CLI_PATH` (vous pouvez aussi exécuter `python -m copilot download-runtime --in-process`) | [`python/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md) |
| **Go** | `go get github.com/microsoft/copilot-sdk/go/v2` | `COPILOT_CLI_PATH` (Copilot CLI 1.0.113 ou ultérieure), ou la CLI intégrée avec `go tool bundler` | [`go/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md) |
| **.NET / C#** | `dotnet add package CopilotSDK.Supercharged` | Téléchargé au moment de la compilation | [`dotnet/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md) |

Les SDK principaux utilisent l'API v3 : un mode client explicite (`coding-agent` ou `empty`) et des options de session groupées. Vous trouverez des exemples dans [Prise en main](fr-Getting-Started).

## SDK supplémentaires (36 langages)

Ces SDK lancent Copilot CLI comme processus enfant : installez [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 ou une version ultérieure, ou définissez `COPILOT_CLI_PATH`. Depuis la v3.0.0, ils traduisent en interne leurs options existantes vers le protocole 4 : leur API reste donc inchangée. La plupart des SDK acceptent aussi une option de chemin de la CLI (voir le README du SDK) ; le SDK Rust exige toujours `cli_path`.

| Langage | Installation | README |
|---|---|---|
| **Ada** | Alire (épinglé sur un clone) | [`ada/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md) |
| **C** | CMake | [`c/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md) |
| **C++** | CMake | [`cpp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md) |
| **Clojure** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` | [`clojure/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md) |
| **COBOL** | GnuCOBOL | [`cobol/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md) |
| **Crystal** | `shards install` (dépendance par chemin) | [`crystal/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md) |
| **D** | `dub.json`: `"copilot-sdk": { "path": "../dlang" }` | [`dlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md) |
| **Dart** | pub (dépendance par chemin) | [`dart/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md) |
| **Delphi / Object Pascal** | Manuelle (`delphi/src` dans le chemin de recherche) | [`delphi/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md) |
| **Elixir** | `{:copilot_sdk_supercharged, "~> 3.1"}` | [`elixir/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md) |
| **Erlang** | `apps/copilot_sdk` (copiez `erlang/src` + `rebar.config`) | [`erlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md) |
| **F#** | `dotnet add reference` (depuis un clone) | [`fsharp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md) |
| **Fortran** | `fpm` | [`fortran/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md) |
| **Groovy** | Gradle (`publishToMavenLocal` depuis un clone) | [`groovy/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md) |
| **Haskell** | Cabal (chemin dans `cabal.project`) | [`haskell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md) |
| **Java** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` | [`java/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) |
| **Julia** | `Pkg.add(url=..., subdir="julia")` | [`julia/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md) |
| **Kotlin** | Gradle (`publishToMavenLocal` depuis un clone) | [`kotlin/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md) |
| **Lua** | `luarocks install copilot-sdk-supercharged` | [`lua/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md) |
| **MATLAB** | `addpath` | [`matlab/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md) |
| **Nim** | `nimble install` (depuis un clone) | [`nim/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md) |
| **Objective-C** | SPM / CocoaPods (paquet local) | [`objc/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md) |
| **OCaml** | `opam install .` (depuis un clone) | [`ocaml/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md) |
| **Perl** | `cpanm --installdeps .` (depuis un clone) | [`perl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md) |
| **PHP** | Composer (dépôt de type path) | [`php/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md) |
| **R** | Depuis les sources | [`r/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md) |
| **Ruby** | `gem install copilot-sdk-supercharged` | [`ruby/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md) |
| **Rust** | `cargo add copilot-sdk-supercharged` | [`rust/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md) |
| **Scala** | sbt | [`scala/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md) |
| **Shell / Bash** | Source | [`shell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md) |
| **Solidity** | `cd solidity && npm install && npm run build` | [`solidity/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md) |
| **Swift** | Swift Package Manager | [`swift/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md) |
| **Tcl** | `package require copilot::client` | [`tcl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md) |
| **V (Vlang)** | `import copilot` (`vlang/src`) | [`vlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md) |
| **Visual Basic** | `dotnet add reference` (depuis un clone) | [`visualbasic/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md) |
| **Zig** | `zig build` (depuis un clone) | [`zig/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md) |

Le SDK Erlang n'est pas publié sur Hex (le paquet Hex `copilot_sdk_supercharged` est le SDK Elixir). Copiez `erlang/src` et `erlang/rebar.config` depuis le tag de la version (par exemple `v3.1.1`) dans `apps/copilot_sdk` de votre projet rebar3.

Lorsque le tableau indique un outil plutôt qu'une commande (par exemple CMake, Gradle ou Source), suivez les étapes de configuration du README du SDK concerné. La référence est le tableau « Available SDKs » du [README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#available-sdks).
