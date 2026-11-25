> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

欢迎来到 **copilot-sdk-supercharged** 官方 Wiki：40 种语言，一个 SDK，为每个应用提供智能体。

> **全球超过 100,000 名开发者信赖它，而且这个数字每天都在增长。**

**当前版本：[v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1)（2026-11-24）。** 所有 SDK 都使用 v3.0.0 引入的 SDK 协议 4，并且需要 Copilot CLI 1.0.113 或更高版本。

## 这是什么？

GitHub Copilot SDK 提供与 Copilot CLI 相同的引擎：一个经过生产验证、可通过编程方式调用的智能体运行时。你只需定义智能体的行为，规划、工具调用、文件编辑等工作都由 Copilot 处理。这个 **Supercharged** 版本将官方 SDK 从 4 种语言扩展到 **40 种语言**。

## v3.1.1 更新内容

- **Erlang 和 Elixir**：两个 SDK 现在都能与真实的 Copilot CLI 完成握手（此前 Elixir 的第一个请求会一直挂起）。Erlang 还改为按 SDK 协议 4 处理权限，并新增了 `on_exit_plan_mode_request` 选项。
- **安装说明**：修正了各 SDK README 中的安装说明（例如 Java 的说明现在使用 3.1.1 版本）。

## v3.1.0 新功能

- **MCP 机密存储**（实验性）：`mcp.secrets.save`、`delete` 和 `deleteServer`。
- **插件扩展审批**（实验性）：`permissions.extensionApprovals.grant`、`list` 和 `revoke`。
- **ask-user 支持图片回答**：请求中包含 `imageAttachmentConstraints`，处理程序可以在 `attachments` 中返回 base64 编码的图片。
- **更多 SDK 支持 ask-user**：另有 18 个 SDK 现在可以响应 `userInput.request`。
- **Elicitation 元数据**：处理程序会收到 `requestId` 和 `_meta`（核心 SDK，以及 Kotlin、Groovy、Erlang、R、Shell 和 Solidity）。

这两项实验性功能需要 Copilot CLI 1.0.116 或更高版本；核心 SDK 的运行时仍固定为 1.0.113。完整详情请参阅 [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md)。

## 快速开始

- [入门指南](zh-Getting-Started)：使用 Node.js、Python、Go 或 .NET 构建第一个应用
- [安装](zh-Installation)：全部 40 种语言的安装命令
- [常见问题](zh-FAQ)
- [GitHub 仓库](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

完整的英文文档请参阅 [Home](Home)。
