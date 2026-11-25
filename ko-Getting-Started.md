> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# 시작하기

이 가이드는 **v3.1.1**(2026-11-24) 기준입니다. v3.0.0부터 모든 SDK는 SDK 프로토콜 4를 사용하며, **Copilot CLI 1.0.113 이상**이 필요합니다.

> **v2.x에서 업그레이드하시나요?** [v2 호환성이 깨지는 변경 사항 가이드](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)를 따르세요.

## 사전 요구 사항

- GitHub Copilot 구독(또는 BYOK 구성)
- 사용하려는 언어의 런타임
- Copilot 런타임:
  - **Node.js**: 선택적 `@microsoft/copilot-sdk-<platform>` 패키지를 통해 자동으로 설치됩니다.
  - **.NET**: 패키지가 빌드 시점에 CLI를 다운로드합니다.
  - **Python, Go 및 나머지 36개 SDK**: [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 이상을 설치하거나 `COPILOT_CLI_PATH`를 설정하세요.

## v3 API 요약

- **명시적 클라이언트 모드**: 모든 클라이언트에 모드가 필요합니다. CLI와 같은 도구와 기본값을 사용하려면 `coding-agent`를, 각 기능을 명시적으로 활성화하는 다중 사용자 서비스에는 `empty`를 사용하세요.
- **그룹화된 세션 옵션**: 설정은 `permissions`, `inference`, `tools`, `events` 같은 그룹으로 구성되며, `model`은 최상위에 그대로 있습니다.
- `approveAll`(Python에서는 `approve_all`, Go와 .NET에서는 `ApproveAll`)은 모든 권한 요청을 승인하며, 관리형 설정(managed settings)이 비활성화된 경우에만 작동합니다.

## 빠른 시작 (Node.js)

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

const response = await session.sendAndWait({ prompt: "2 + 2는 얼마인가요?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## 빠른 시작 (Python)

```bash
pip install copilot-sdk-supercharged
```

설치된 Copilot CLI 1.0.113 이상(또는 `COPILOT_CLI_PATH`)을 사용하거나, `python -m copilot download-runtime --in-process`로 버전이 고정된 런타임을 다운로드하세요.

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
    response = await session.send_and_wait("2 + 2는 얼마인가요?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## 빠른 시작 (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

Go SDK는 `PATH`에서 CLI를 찾지 않습니다. 설치된 Copilot CLI 1.0.113 이상의 경로를 `COPILOT_CLI_PATH`에 설정하거나, CLI를 애플리케이션에 포함하세요. 포함하려면 `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler`를 한 번 실행한 뒤, 빌드할 때마다 그 전에 `go tool bundler`를 실행합니다.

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "2 + 2는 얼마인가요?"})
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

## 빠른 시작 (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

패키지가 빌드 시점에 Copilot CLI를 다운로드합니다.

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
    Prompt = "2 + 2는 얼마인가요?"
});
Console.WriteLine(response?.Data.Content);
```

## 다음 단계

- [설치](ko-Installation): 40개 언어 전체
- [자주 묻는 질문](ko-FAQ)
- [전체 시작 가이드](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md)(영어): 스트리밍, 사용자 지정 도구, 대화형 도우미
- SDK별 README: [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
