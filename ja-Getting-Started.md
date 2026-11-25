> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# はじめに

このガイドは **v3.1.1**（2026-11-24）を対象としています。v3.0.0 以降、すべての SDK は SDK プロトコル 4 を使用し、**Copilot CLI 1.0.113 以降**が必要です。

> **v2.x からアップグレードしますか？** [v2 の破壊的変更ガイド](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)に従ってください。

## 前提条件

- GitHub Copilot のサブスクリプション（または BYOK の構成）
- お使いの言語のランタイム
- Copilot ランタイム：
  - **Node.js**：オプションの `@microsoft/copilot-sdk-<platform>` パッケージで自動的にインストールされます。
  - **.NET**：パッケージがビルド時に CLI をダウンロードします。
  - **Python、Go、その他の 36 の SDK**：[Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 以降をインストールするか、`COPILOT_CLI_PATH` を設定します。

## v3 API の概要

- **明示的なクライアントモード**：すべてのクライアントでモードの指定が必要です。CLI と同様のツールと既定値を使う場合は `coding-agent`、各機能を明示的に有効にするマルチユーザーサービスでは `empty` を指定します。
- **グループ化されたセッションオプション**：設定は `permissions`、`inference`、`tools`、`events` などのグループにまとめられています。`model` は最上位に残ります。
- `approveAll`（Python では `approve_all`、Go と .NET では `ApproveAll`）はすべてのアクセス許可要求を承認します。マネージド設定（managed settings）が無効な場合にのみ機能します。

## クイックスタート（Node.js）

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

const response = await session.sendAndWait({ prompt: "2 + 2 はいくつですか？" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## クイックスタート（Python）

```bash
pip install copilot-sdk-supercharged
```

インストール済みの Copilot CLI 1.0.113 以降（または `COPILOT_CLI_PATH`）を使うか、`python -m copilot download-runtime --in-process` でバージョンが固定されたランタイムをダウンロードします。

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
    response = await session.send_and_wait("2 + 2 はいくつですか？")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## クイックスタート（Go）

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

Go SDK は `PATH` から CLI を探しません。インストール済みの Copilot CLI 1.0.113 以降のパスを `COPILOT_CLI_PATH` に設定するか、CLI をアプリケーションに埋め込みます。埋め込むには、`go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` を一度実行し、ビルドの前に毎回 `go tool bundler` を実行します。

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "2 + 2 はいくつですか？"})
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

## クイックスタート（.NET）

```bash
dotnet add package CopilotSDK.Supercharged
```

パッケージがビルド時に Copilot CLI をダウンロードします。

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
    Prompt = "2 + 2 はいくつですか？"
});
Console.WriteLine(response?.Data.Content);
```

## 次のステップ

- [インストール](ja-Installation)：全 40 言語
- [よくある質問](ja-FAQ)
- [詳しい入門ガイド](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md)（英語）：ストリーミング、カスタムツール、対話型アシスタント
- 各 SDK の README：[Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md)、[Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md)、[Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md)、[.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
