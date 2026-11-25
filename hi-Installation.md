> [English](Installation) | [Español](es-Installation) | [Français](fr-Installation) | [Deutsch](de-Installation) | [Português](pt-Installation) | [日本語](ja-Installation) | [中文](zh-Installation) | [한국어](ko-Installation) | [Italiano](it-Installation) | [हिन्दी](hi-Installation)

# इंस्टॉलेशन

वर्तमान संस्करण: **v3.1.1** (2026-11-24)। v3.0.0 से सभी SDK, SDK प्रोटोकॉल 4 का उपयोग करते हैं, और इनके लिए **Copilot CLI 1.0.113 या उससे नया संस्करण** आवश्यक है।

## कोर SDK

| भाषा | इंस्टॉल | Copilot रनटाइम | README |
|---|---|---|---|
| **Node.js / TypeScript** | `npm install copilot-sdk-supercharged` | वैकल्पिक `@microsoft/copilot-sdk-<platform>` पैकेज के ज़रिए अपने-आप इंस्टॉल | [`nodejs/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md) |
| **Python** | `pip install copilot-sdk-supercharged` | Copilot CLI 1.0.113 या नया, या `COPILOT_CLI_PATH` (आप `python -m copilot download-runtime --in-process` भी चला सकते हैं) | [`python/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md) |
| **Go** | `go get github.com/microsoft/copilot-sdk/go/v2` | `COPILOT_CLI_PATH` (Copilot CLI 1.0.113 या नया), या `go tool bundler` से एम्बेड किया गया CLI | [`go/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md) |
| **.NET / C#** | `dotnet add package CopilotSDK.Supercharged` | बिल्ड के समय डाउनलोड | [`dotnet/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md) |

कोर SDK, v3 API का उपयोग करते हैं: स्पष्ट क्लाइंट मोड (`coding-agent` या `empty`) और समूहित सेशन विकल्प। उदाहरणों के लिए [शुरू करें](hi-Getting-Started) देखें।

## अतिरिक्त SDK (36 भाषाएँ)

ये SDK, Copilot CLI को चाइल्ड प्रोसेस के रूप में शुरू करते हैं: [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 या उससे नया संस्करण इंस्टॉल करें, या `COPILOT_CLI_PATH` सेट करें। v3.0.0 से ये अपने मौजूदा विकल्पों को अंदर ही अंदर प्रोटोकॉल 4 में बदल देते हैं, इसलिए इनका API नहीं बदलता। ज़्यादातर SDK में CLI का पाथ देने का विकल्प भी होता है (SDK का README देखें); Rust SDK को हमेशा `cli_path` चाहिए।

| भाषा | इंस्टॉल | README |
|---|---|---|
| **Ada** | Alire (क्लोन पर पिन किया गया) | [`ada/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md) |
| **C** | CMake | [`c/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md) |
| **C++** | CMake | [`cpp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md) |
| **Clojure** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` | [`clojure/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md) |
| **COBOL** | GnuCOBOL | [`cobol/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md) |
| **Crystal** | `shards install` (पाथ डिपेंडेंसी) | [`crystal/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md) |
| **D** | `dub.json`: `"copilot-sdk": { "path": "../dlang" }` | [`dlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md) |
| **Dart** | pub (पाथ डिपेंडेंसी) | [`dart/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md) |
| **Delphi / Object Pascal** | मैन्युअल (`delphi/src` को सर्च पाथ में जोड़ें) | [`delphi/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md) |
| **Elixir** | `{:copilot_sdk_supercharged, "~> 3.1"}` | [`elixir/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md) |
| **Erlang** | `apps/copilot_sdk` (`erlang/src` + `rebar.config` कॉपी करें) | [`erlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md) |
| **F#** | `dotnet add reference` (क्लोन से) | [`fsharp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md) |
| **Fortran** | `fpm` | [`fortran/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md) |
| **Groovy** | Gradle (क्लोन में `publishToMavenLocal` चलाएँ) | [`groovy/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md) |
| **Haskell** | Cabal (`cabal.project` में पाथ जोड़ें) | [`haskell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md) |
| **Java** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` | [`java/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) |
| **Julia** | `Pkg.add(url=..., subdir="julia")` | [`julia/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md) |
| **Kotlin** | Gradle (क्लोन में `publishToMavenLocal` चलाएँ) | [`kotlin/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md) |
| **Lua** | `luarocks install copilot-sdk-supercharged` | [`lua/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md) |
| **MATLAB** | `addpath` | [`matlab/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md) |
| **Nim** | `nimble install` (क्लोन से) | [`nim/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md) |
| **Objective-C** | SPM / CocoaPods (लोकल पैकेज) | [`objc/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md) |
| **OCaml** | `opam install .` (क्लोन से) | [`ocaml/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md) |
| **Perl** | `cpanm --installdeps .` (क्लोन से) | [`perl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md) |
| **PHP** | Composer (path टाइप रिपॉज़िटरी) | [`php/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md) |
| **R** | सोर्स से | [`r/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md) |
| **Ruby** | `gem install copilot-sdk-supercharged` | [`ruby/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md) |
| **Rust** | `cargo add copilot-sdk-supercharged` | [`rust/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md) |
| **Scala** | sbt | [`scala/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md) |
| **Shell / Bash** | Source | [`shell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md) |
| **Solidity** | `cd solidity && npm install && npm run build` | [`solidity/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md) |
| **Swift** | Swift Package Manager | [`swift/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md) |
| **Tcl** | `package require copilot::client` | [`tcl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md) |
| **V (Vlang)** | `import copilot` (`vlang/src`) | [`vlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md) |
| **Visual Basic** | `dotnet add reference` (क्लोन से) | [`visualbasic/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md) |
| **Zig** | `zig build` (क्लोन से) | [`zig/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md) |

Erlang SDK, Hex पर प्रकाशित नहीं है (Hex पर `copilot_sdk_supercharged` पैकेज Elixir SDK है)। रिलीज़ टैग (जैसे `v3.1.1`) से `erlang/src` और `erlang/rebar.config` को अपने rebar3 प्रोजेक्ट के `apps/copilot_sdk` में कॉपी करें।

जहाँ तालिका में कमांड की जगह किसी टूल का नाम है (जैसे CMake, Gradle या Source), वहाँ उस SDK के README में दिए सेटअप चरणों का पालन करें। इन कमांड का आधिकारिक स्रोत [README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#available-sdks) की "Available SDKs" तालिका है।
