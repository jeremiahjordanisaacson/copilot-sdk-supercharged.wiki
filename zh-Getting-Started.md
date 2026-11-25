> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# 入门指南

本指南适用于 **v3.1.1**（2026-11-24）。从 v3.0.0 起，所有 SDK 都使用 SDK 协议 4，并且需要 **Copilot CLI 1.0.113 或更高版本**。

> **从 v2.x 升级？** 请按照 [v2 重大变更指南](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)进行迁移。

## 前提条件

- GitHub Copilot 订阅（或 BYOK 配置）
- 所用语言的运行时
- Copilot 运行时：
  - **Node.js**：通过可选的 `@microsoft/copilot-sdk-<platform>` 包自动安装。
  - **.NET**：包会在构建时下载 CLI。
  - **Python、Go 和其他 36 个 SDK**：安装 [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 或更高版本，或者设置 `COPILOT_CLI_PATH`。

## v3 API 概览

- **显式客户端模式**：每个客户端都必须指定模式。需要与 CLI 类似的工具和默认设置时使用 `coding-agent`；对于需要显式启用每项功能的多用户服务，使用 `empty`。
- **分组的会话选项**：设置按组组织，例如 `permissions`、`inference`、`tools` 和 `events`；`model` 仍位于顶层。
- `approveAll`（Python 中为 `approve_all`，Go 和 .NET 中为 `ApproveAll`）会批准所有权限请求，并且仅在托管设置（managed settings）处于禁用状态时有效。

## 快速开始（Node.js）

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient, approveAll } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
await client.start();

const session = await client.createSession({
    model: "auto",
    permissions: { onRequest: approveAll },
});

const response = await session.sendAndWait({ prompt: "2 + 2 等于几？" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## 快速开始（Python）

```bash
pip install copilot-sdk-supercharged
```

使用已安装的 Copilot CLI 1.0.113 或更高版本（或 `COPILOT_CLI_PATH`），或者通过 `python -m copilot download-runtime --in-process` 下载固定版本的运行时。

```python
import asyncio
from copilot import CopilotClient
from copilot.session import PermissionHandler
from copilot.session_events import AssistantMessageData


async def main():
    client = CopilotClient(mode="coding-agent")
    await client.start()

    session = await client.create_session(
        model="auto", permissions={"on_request": PermissionHandler.approve_all}
    )
    response = await session.send_and_wait("2 + 2 等于几？")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## 快速开始（Go）

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

Go SDK 不会在 `PATH` 中查找 CLI。请将 `COPILOT_CLI_PATH` 设置为已安装的 Copilot CLI 1.0.113 或更高版本，或者将 CLI 嵌入到你的应用中：先运行一次 `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler`，之后每次构建前运行 `go tool bundler`。

```go
package main

import (
	"context"
	"fmt"
	"log"

	copilot "github.com/microsoft/copilot-sdk/go/v2"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
	if err := client.Start(ctx); err != nil {
		log.Fatal(err)
	}
	defer client.Stop()

	session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
		Model:       "auto",
		Permissions: copilot.SessionPermissionOptions{OnRequest: copilot.PermissionHandler.ApproveAll},
	})
	if err != nil {
		log.Fatal(err)
	}

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "2 + 2 等于几？"})
	if err != nil {
		log.Fatal(err)
	}
	if response != nil {
		if d, ok := response.Data.(*copilot.AssistantMessageData); ok {
			fmt.Println(d.Content)
		}
	}
}
```

## 快速开始（.NET）

```bash
dotnet add package CopilotSDK.Supercharged
```

包会在构建时下载 Copilot CLI。

```csharp
using Microsoft.Copilot;

await using var client = new CopilotClient(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent });
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "auto",
    Permissions = new SessionPermissionOptions
    {
        OnRequest = PermissionHandler.ApproveAll
    }
});
var response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "2 + 2 等于几？"
});
Console.WriteLine(response?.Data.Content);
```

## 后续步骤

- [安装](zh-Installation)：全部 40 种语言
- [常见问题](zh-FAQ)
- [完整入门指南](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md)（英文）：流式响应、自定义工具和交互式助手
- 各 SDK 的 README：[Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md)、[Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md)、[Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md)、[.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
