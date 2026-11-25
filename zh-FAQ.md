> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# 常见问题

## 当前版本是什么？

**v3.1.1**（2026-11-24）。v3.0.0 已将全部 40 个 SDK 迁移到 SDK 协议 4，因此每个 SDK 都需要 Copilot CLI 1.0.113 或更高版本。详情请参阅 [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md)。

## 我在使用 v2.x，如何升级？

请按照 [v2 重大变更指南](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)操作。该指南适用于核心 SDK（Node.js、Python、Go、.NET）；其他 36 个 SDK 保留现有 API，但同样需要 Copilot CLI 1.0.113 或更高版本。

## 需要 GitHub Copilot 订阅吗？

需要，除非你使用 BYOK（自带密钥）。使用 BYOK 时，你可以配置受支持的 LLM 提供商的 API 密钥，无需 GitHub 身份验证即可使用 SDK。标准用法请参阅 [GitHub Copilot 定价](https://github.com/features/copilot#pricing)，其中包含免费套餐。

## 如何计费？

与 Copilot CLI 相同，每个提示都会计入你的高级请求配额。请参阅 [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)。

## 需要单独安装 Copilot CLI 吗？

取决于 SDK：

- **Node.js**：不需要。运行时来自可选的 `@microsoft/copilot-sdk-<platform>` 包。
- **.NET**：不需要。包会在构建时下载 CLI。
- **Python、Go 和其他 36 个 SDK**：请安装 Copilot CLI 1.0.113 或更高版本，或者设置 `COPILOT_CLI_PATH`。

Python 包也可以下载固定版本的运行时（`python -m copilot download-runtime --in-process`）。Go SDK 不会在 `PATH` 中查找 CLI：请设置 `COPILOT_CLI_PATH`，或使用 `go tool bundler` 嵌入 CLI。Rust SDK 始终需要 `cli_path` 选项。

## 什么是客户端模式？

从 v3 起，每个客户端都必须显式指定模式：需要与 CLI 类似的工具和默认设置时使用 `coding-agent`；对于需要显式启用每项功能的多用户服务，使用 `empty`。

## 默认启用了哪些工具？

在 `coding-agent` 模式下，所有内置工具都会启用（相当于 `--allow-all`），包括文件系统操作、Git 操作和 Web 请求。你可以通过分组的 `tools` 会话选项选择可用的工具。在 `empty` 模式下，需要你自行启用每项功能。

## 可以使用自定义智能体、技能或工具吗？

可以。全部 40 个 SDK 都支持自定义工具，并且你可以为每个会话配置自定义智能体和技能。

## 支持哪些模型？

Copilot CLI 中可用的所有模型，以及你通过 BYOK 配置的模型。SDK 可以在运行时列出可用模型（例如 Node.js 中的 `client.listModels()`）。

## 与官方 SDK 是什么关系？

这是 [github/copilot-sdk](https://github.com/github/copilot-sdk)（Microsoft Copilot SDK）的**社区分支**，将其从 4 种语言扩展到 40 种语言。v3.1.0 已与 Microsoft Copilot SDK 2.0.3-preview.0 同步，新功能会移植到全部 40 个 SDK。

## 如何报告问题？

请在 [GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues) 中创建 issue。
