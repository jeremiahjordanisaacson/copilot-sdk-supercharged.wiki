> [English](Installation) | [Español](es-Installation) | [Français](fr-Installation) | [Deutsch](de-Installation) | [Português](pt-Installation) | [日本語](ja-Installation) | [中文](zh-Installation) | [한국어](ko-Installation) | [Italiano](it-Installation) | [हिन्दी](hi-Installation)

# Installation

Aktuelle Version: **v3.1.1** (2026-11-24). Seit v3.0.0 nutzen alle SDKs das SDK-Protokoll 4 und benötigen **Copilot CLI 1.0.113 oder neuer**.

## Kern-SDKs

| Sprache | Installation | Copilot-Laufzeitumgebung | README |
|---|---|---|---|
| **Node.js / TypeScript** | `npm install copilot-sdk-supercharged` | Wird automatisch über ein optionales `@microsoft/copilot-sdk-<platform>`-Paket installiert | [`nodejs/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md) |
| **Python** | `pip install copilot-sdk-supercharged` | Copilot CLI 1.0.113 oder neuer oder `COPILOT_CLI_PATH` (alternativ `python -m copilot download-runtime --in-process`) | [`python/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md) |
| **Go** | `go get github.com/microsoft/copilot-sdk/go/v2` | `COPILOT_CLI_PATH` (Copilot CLI 1.0.113 oder neuer) oder die mit `go tool bundler` eingebettete CLI | [`go/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md) |
| **.NET / C#** | `dotnet add package CopilotSDK.Supercharged` | Wird beim Build heruntergeladen | [`dotnet/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md) |

Die Kern-SDKs verwenden die v3-API: einen expliziten Client-Modus (`coding-agent` oder `empty`) und gruppierte Sitzungsoptionen. Beispiele finden Sie unter [Erste Schritte](de-Getting-Started).

## Weitere SDKs (36 Sprachen)

Diese SDKs starten die Copilot CLI als Kindprozess: Installieren Sie [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 oder neuer, oder setzen Sie `COPILOT_CLI_PATH`. Seit v3.0.0 übersetzen sie ihre bisherigen Optionen intern in das Protokoll 4, ihre API bleibt also unverändert. Die meisten SDKs akzeptieren außerdem eine Option für den CLI-Pfad (siehe README des SDKs); das Rust SDK benötigt immer `cli_path`.

| Sprache | Installation | README |
|---|---|---|
| **Ada** | Alire (auf einen Klon gepinnt) | [`ada/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md) |
| **C** | CMake | [`c/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md) |
| **C++** | CMake | [`cpp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md) |
| **Clojure** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` | [`clojure/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md) |
| **COBOL** | GnuCOBOL | [`cobol/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md) |
| **Crystal** | `shards install` (Pfadabhängigkeit) | [`crystal/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md) |
| **D** | `dub.json`: `"copilot-sdk": { "path": "../dlang" }` | [`dlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md) |
| **Dart** | pub (Pfadabhängigkeit) | [`dart/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md) |
| **Delphi / Object Pascal** | Manuell (`delphi/src` im Suchpfad) | [`delphi/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md) |
| **Elixir** | `{:copilot_sdk_supercharged, "~> 3.1"}` | [`elixir/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md) |
| **Erlang** | `apps/copilot_sdk` (`erlang/src` + `rebar.config` kopieren) | [`erlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md) |
| **F#** | `dotnet add reference` (aus einem Klon) | [`fsharp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md) |
| **Fortran** | `fpm` | [`fortran/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md) |
| **Groovy** | Gradle (`publishToMavenLocal` aus einem Klon) | [`groovy/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md) |
| **Haskell** | Cabal (Pfad in `cabal.project`) | [`haskell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md) |
| **Java** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` | [`java/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) |
| **Julia** | `Pkg.add(url=..., subdir="julia")` | [`julia/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md) |
| **Kotlin** | Gradle (`publishToMavenLocal` aus einem Klon) | [`kotlin/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md) |
| **Lua** | `luarocks install copilot-sdk-supercharged` | [`lua/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md) |
| **MATLAB** | `addpath` | [`matlab/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md) |
| **Nim** | `nimble install` (aus einem Klon) | [`nim/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md) |
| **Objective-C** | SPM / CocoaPods (lokales Paket) | [`objc/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md) |
| **OCaml** | `opam install .` (aus einem Klon) | [`ocaml/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md) |
| **Perl** | `cpanm --installdeps .` (aus einem Klon) | [`perl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md) |
| **PHP** | Composer (Repository vom Typ path) | [`php/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md) |
| **R** | Aus dem Quellcode | [`r/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md) |
| **Ruby** | `gem install copilot-sdk-supercharged` | [`ruby/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md) |
| **Rust** | `cargo add copilot-sdk-supercharged` | [`rust/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md) |
| **Scala** | sbt | [`scala/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md) |
| **Shell / Bash** | Source | [`shell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md) |
| **Solidity** | `cd solidity && npm install && npm run build` | [`solidity/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md) |
| **Swift** | Swift Package Manager | [`swift/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md) |
| **Tcl** | `package require copilot::client` | [`tcl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md) |
| **V (Vlang)** | `import copilot` (`vlang/src`) | [`vlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md) |
| **Visual Basic** | `dotnet add reference` (aus einem Klon) | [`visualbasic/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md) |
| **Zig** | `zig build` (aus einem Klon) | [`zig/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md) |

Das Erlang SDK ist nicht auf Hex veröffentlicht (das Hex-Paket `copilot_sdk_supercharged` ist das Elixir SDK). Kopieren Sie `erlang/src` und `erlang/rebar.config` aus dem Release-Tag (zum Beispiel `v3.1.1`) nach `apps/copilot_sdk` in Ihrem rebar3-Projekt.

Nennt die Tabelle ein Werkzeug statt eines Befehls (zum Beispiel CMake, Gradle oder Source), folgen Sie der Einrichtung im README des jeweiligen SDKs. Maßgeblich ist die Tabelle „Available SDKs“ im [README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#available-sdks).
