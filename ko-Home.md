> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

**copilot-sdk-supercharged** 공식 위키에 오신 것을 환영합니다. 40개 언어, 하나의 SDK, 모든 앱을 위한 에이전트.

> **전 세계 100,000명 이상의 개발자가 신뢰하고 있으며, 그 수는 매일 늘어나고 있습니다.**

**최신 릴리스: [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24).** 모든 SDK는 v3.0.0에서 도입된 SDK 프로토콜 4를 사용하며, Copilot CLI 1.0.113 이상이 필요합니다.

## 무엇인가요?

GitHub Copilot SDK는 Copilot CLI를 구동하는 것과 동일한 엔진, 즉 프로덕션에서 검증된 에이전트 런타임을 프로그래밍 방식으로 호출할 수 있게 해 줍니다. 에이전트의 동작을 정의하면 계획 수립, 도구 호출, 파일 편집 등은 Copilot이 처리합니다. 이 **Supercharged** 에디션은 공식 SDK를 4개 언어에서 **40개 언어**로 확장합니다.

## v3.1.1의 변경 사항

- **Erlang 및 Elixir**: 두 SDK 모두 이제 실제 Copilot CLI와 핸드셰이크를 완료합니다(이전에는 Elixir에서 첫 요청이 응답 없이 멈췄습니다). Erlang은 SDK 프로토콜 4 방식의 권한 처리도 지원하며, 새 `on_exit_plan_mode_request` 옵션이 추가되었습니다.
- **설치 안내**: SDK별 README의 설치 안내를 수정했습니다(예: Java 안내는 이제 버전 3.1.1을 사용합니다).

## v3.1.0의 새로운 기능

- **MCP 시크릿 저장소**(실험적): `mcp.secrets.save`, `delete`, `deleteServer`.
- **플러그인 확장 승인**(실험적): `permissions.extensionApprovals.grant`, `list`, `revoke`.
- **ask-user 이미지 응답**: 요청에 `imageAttachmentConstraints`가 포함되며, 핸들러는 base64 이미지를 `attachments`에 담아 응답할 수 있습니다.
- **ask-user 지원 SDK 확대**: 18개의 추가 SDK가 이제 `userInput.request`에 응답합니다.
- **Elicitation 메타데이터**: 핸들러가 `requestId`와 `_meta`를 받습니다(코어 SDK와 Kotlin, Groovy, Erlang, R, Shell, Solidity).

두 가지 실험적 기능에는 Copilot CLI 1.0.116 이상이 필요하며, 코어 SDK의 런타임은 여전히 1.0.113으로 고정되어 있습니다. 자세한 내용은 [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md)를 참조하세요.

## 빠른 시작

- [시작하기](ko-Getting-Started): Node.js, Python, Go, .NET으로 첫 앱 만들기
- [설치](ko-Installation): 40개 언어 전체의 설치 명령
- [자주 묻는 질문](ko-FAQ)
- [GitHub 저장소](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

영어로 된 전체 문서는 [Home](Home)을 참조하세요.
