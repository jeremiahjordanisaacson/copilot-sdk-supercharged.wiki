> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# 자주 묻는 질문

## 현재 버전은 무엇인가요?

**v3.1.1**(2026-11-24)입니다. v3.0.0에서 40개 SDK가 모두 SDK 프로토콜 4로 전환되었으므로, 모든 SDK에 Copilot CLI 1.0.113 이상이 필요합니다. 자세한 내용은 [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md)를 참조하세요.

## v2.x를 사용 중입니다. 어떻게 업그레이드하나요?

[v2 호환성이 깨지는 변경 사항 가이드](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)를 따르세요. 이 가이드는 코어 SDK(Node.js, Python, Go, .NET)에 적용됩니다. 36개 추가 SDK는 기존 API를 그대로 유지하지만, 마찬가지로 Copilot CLI 1.0.113 이상이 필요합니다.

## GitHub Copilot 구독이 필요한가요?

네. 단, BYOK(Bring Your Own Key)를 사용하는 경우는 예외입니다. BYOK를 사용하면 지원되는 LLM 공급자의 API 키를 직접 구성하여 GitHub 인증 없이 SDK를 사용할 수 있습니다. 일반적인 사용에 대해서는 무료 플랜이 포함된 [GitHub Copilot 요금](https://github.com/features/copilot#pricing)을 참조하세요.

## 요금은 어떻게 청구되나요?

Copilot CLI와 마찬가지로 각 프롬프트가 프리미엄 요청 할당량에 포함됩니다. [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)을 참조하세요.

## Copilot CLI를 별도로 설치해야 하나요?

SDK에 따라 다릅니다.

- **Node.js**: 아니요. 런타임은 선택적 `@microsoft/copilot-sdk-<platform>` 패키지로 제공됩니다.
- **.NET**: 아니요. 패키지가 빌드 시점에 CLI를 다운로드합니다.
- **Python, Go 및 나머지 36개 SDK**: Copilot CLI 1.0.113 이상을 설치하거나 `COPILOT_CLI_PATH`를 설정하세요.

Python 패키지는 버전이 고정된 런타임을 다운로드할 수도 있습니다(`python -m copilot download-runtime --in-process`). Go SDK는 `PATH`에서 CLI를 찾지 않으므로 `COPILOT_CLI_PATH`를 설정하거나 `go tool bundler`로 CLI를 포함하세요. Rust SDK에는 항상 `cli_path` 옵션이 필요합니다.

## 클라이언트 모드란 무엇인가요?

v3부터 모든 클라이언트에 명시적인 모드가 필요합니다. CLI와 같은 도구와 기본값을 사용하려면 `coding-agent`를, 각 기능을 명시적으로 활성화하는 다중 사용자 서비스에는 `empty`를 사용하세요.

## 기본적으로 활성화되는 도구는 무엇인가요?

`coding-agent` 모드에서는 모든 기본 제공 도구가 활성화됩니다(`--allow-all`과 동일). 여기에는 파일 시스템 작업, Git 작업, 웹 요청이 포함됩니다. 사용할 수 있는 도구는 그룹화된 `tools` 세션 옵션으로 선택합니다. `empty` 모드에서는 각 기능을 직접 활성화합니다.

## 사용자 지정 에이전트, 스킬, 도구를 사용할 수 있나요?

네. 40개 SDK 모두 사용자 지정 도구를 지원하며, 세션별로 사용자 지정 에이전트와 스킬을 구성할 수 있습니다.

## 어떤 모델이 지원되나요?

Copilot CLI에서 사용할 수 있는 모든 모델과 BYOK로 구성한 모델입니다. SDK는 런타임에 사용 가능한 모델 목록을 가져올 수 있습니다(예: Node.js의 `client.listModels()`).

## 공식 SDK와는 어떤 관계인가요?

[github/copilot-sdk](https://github.com/github/copilot-sdk)(Microsoft Copilot SDK)의 **커뮤니티 포크**로, 지원 언어를 4개에서 40개로 확장했습니다. v3.1.0은 Microsoft Copilot SDK 2.0.3-preview.0과 동기화되어 있으며, 새 기능은 40개 SDK 모두에 이식됩니다.

## 문제는 어떻게 보고하나요?

[GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues)에서 이슈를 등록하세요.
