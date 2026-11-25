> [English](Installation) | [Español](es-Installation) | [Français](fr-Installation) | [Deutsch](de-Installation) | [Português](pt-Installation) | [日本語](ja-Installation) | [中文](zh-Installation) | [한국어](ko-Installation) | [Italiano](it-Installation) | [हिन्दी](hi-Installation)

# 설치

현재 버전: **v3.1.1**(2026-11-24). v3.0.0부터 모든 SDK는 SDK 프로토콜 4를 사용하며, **Copilot CLI 1.0.113 이상**이 필요합니다.

## 코어 SDK

| 언어 | 설치 | Copilot 런타임 | README |
|---|---|---|---|
| **Node.js / TypeScript** | `npm install copilot-sdk-supercharged` | 선택적 `@microsoft/copilot-sdk-<platform>` 패키지를 통해 자동 설치 | [`nodejs/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md) |
| **Python** | `pip install copilot-sdk-supercharged` | Copilot CLI 1.0.113 이상 또는 `COPILOT_CLI_PATH`(`python -m copilot download-runtime --in-process`도 사용 가능) | [`python/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md) |
| **Go** | `go get github.com/microsoft/copilot-sdk/go/v2` | `COPILOT_CLI_PATH`(Copilot CLI 1.0.113 이상) 또는 `go tool bundler`로 CLI 포함 | [`go/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md) |
| **.NET / C#** | `dotnet add package CopilotSDK.Supercharged` | 빌드 시점에 다운로드 | [`dotnet/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md) |

코어 SDK는 v3 API, 즉 명시적 클라이언트 모드(`coding-agent` 또는 `empty`)와 그룹화된 세션 옵션을 사용합니다. 예제는 [시작하기](ko-Getting-Started)를 참조하세요.

## 추가 SDK(36개 언어)

이 SDK들은 Copilot CLI를 자식 프로세스로 실행합니다. [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 이상을 설치하거나 `COPILOT_CLI_PATH`를 설정하세요. v3.0.0부터는 기존 옵션을 내부적으로 프로토콜 4로 변환하므로 API는 바뀌지 않습니다. 대부분의 SDK는 CLI 경로 옵션도 지원합니다(각 SDK의 README 참조). Rust SDK에는 항상 `cli_path`가 필요합니다.

| 언어 | 설치 | README |
|---|---|---|
| **Ada** | Alire(클론에 고정) | [`ada/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ada/README.md) |
| **C** | CMake | [`c/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/c/README.md) |
| **C++** | CMake | [`cpp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cpp/README.md) |
| **Clojure** | `net.clojars.jeremiahisaacson/copilot-sdk-supercharged` | [`clojure/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/clojure/README.md) |
| **COBOL** | GnuCOBOL | [`cobol/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/cobol/README.md) |
| **Crystal** | `shards install`(경로 의존성) | [`crystal/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/crystal/README.md) |
| **D** | `dub.json`: `"copilot-sdk": { "path": "../dlang" }` | [`dlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dlang/README.md) |
| **Dart** | pub(경로 의존성) | [`dart/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dart/README.md) |
| **Delphi / Object Pascal** | 수동(`delphi/src`를 검색 경로에 추가) | [`delphi/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/delphi/README.md) |
| **Elixir** | `{:copilot_sdk_supercharged, "~> 3.1"}` | [`elixir/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/elixir/README.md) |
| **Erlang** | `apps/copilot_sdk`(`erlang/src` + `rebar.config` 복사) | [`erlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/erlang/README.md) |
| **F#** | `dotnet add reference`(클론에서) | [`fsharp/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fsharp/README.md) |
| **Fortran** | `fpm` | [`fortran/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/fortran/README.md) |
| **Groovy** | Gradle(클론에서 `publishToMavenLocal` 실행) | [`groovy/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/groovy/README.md) |
| **Haskell** | Cabal(`cabal.project`에 경로 지정) | [`haskell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/haskell/README.md) |
| **Java** | `io.github.jeremiahjordanisaacson:copilot-sdk-supercharged` | [`java/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/java/README.md) |
| **Julia** | `Pkg.add(url=..., subdir="julia")` | [`julia/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/julia/README.md) |
| **Kotlin** | Gradle(클론에서 `publishToMavenLocal` 실행) | [`kotlin/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/kotlin/README.md) |
| **Lua** | `luarocks install copilot-sdk-supercharged` | [`lua/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/lua/README.md) |
| **MATLAB** | `addpath` | [`matlab/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/matlab/README.md) |
| **Nim** | `nimble install`(클론에서) | [`nim/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nim/README.md) |
| **Objective-C** | SPM / CocoaPods(로컬 패키지) | [`objc/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/objc/README.md) |
| **OCaml** | `opam install .`(클론에서) | [`ocaml/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ocaml/README.md) |
| **Perl** | `cpanm --installdeps .`(클론에서) | [`perl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/perl/README.md) |
| **PHP** | Composer(path 유형 저장소) | [`php/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/php/README.md) |
| **R** | 소스에서 설치 | [`r/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/r/README.md) |
| **Ruby** | `gem install copilot-sdk-supercharged` | [`ruby/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/ruby/README.md) |
| **Rust** | `cargo add copilot-sdk-supercharged` | [`rust/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/rust/README.md) |
| **Scala** | sbt | [`scala/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/scala/README.md) |
| **Shell / Bash** | Source | [`shell/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/shell/README.md) |
| **Solidity** | `cd solidity && npm install && npm run build` | [`solidity/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/solidity/README.md) |
| **Swift** | Swift Package Manager | [`swift/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/swift/README.md) |
| **Tcl** | `package require copilot::client` | [`tcl/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/tcl/README.md) |
| **V (Vlang)** | `import copilot` (`vlang/src`) | [`vlang/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/vlang/README.md) |
| **Visual Basic** | `dotnet add reference`(클론에서) | [`visualbasic/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/visualbasic/README.md) |
| **Zig** | `zig build`(클론에서) | [`zig/`](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/zig/README.md) |

Erlang SDK는 Hex에 게시되어 있지 않습니다(Hex의 `copilot_sdk_supercharged` 패키지는 Elixir SDK입니다). 릴리스 태그(예: `v3.1.1`)의 `erlang/src`와 `erlang/rebar.config`를 rebar3 프로젝트의 `apps/copilot_sdk`에 복사하세요.

표에 명령 대신 도구 이름(예: CMake, Gradle, Source)이 적혀 있으면 해당 SDK README의 설정 단계를 따르세요. 이 명령들의 기준은 [README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#available-sdks)의 "Available SDKs" 표입니다.
