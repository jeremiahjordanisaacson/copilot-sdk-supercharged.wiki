> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# Primeiros passos

Este guia cobre a **v3.1.0** (2026-11-24). Desde a v3.0.0, todos os SDKs usam o protocolo SDK 4 e exigem o **Copilot CLI 1.0.113 ou mais recente**.

> **Vindo da v2.x?** Siga o [guia de mudanças incompatíveis da v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md).

## Pré-requisitos

- Uma assinatura do GitHub Copilot (ou uma configuração BYOK)
- O runtime da sua linguagem preferida
- O runtime do Copilot:
  - **Node.js**: é instalado automaticamente por meio de um pacote opcional `@microsoft/copilot-sdk-<platform>`.
  - **.NET**: o pacote baixa o CLI durante o build.
  - **Python, Go e os outros 36 SDKs**: instale o [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 ou mais recente, ou defina `COPILOT_CLI_PATH`.

## A API v3 em resumo

- **Modo de cliente explícito**: todo cliente precisa de um modo. Use `coding-agent` para ferramentas e padrões semelhantes aos do CLI, ou `empty` para serviços multiusuário que habilitam cada recurso explicitamente.
- **Opções de sessão agrupadas**: as configurações ficam em grupos como `permissions`, `inference`, `tools` e `events`; `model` continua no nível raiz.
- `approveAll` (`approve_all` em Python, `ApproveAll` em Go e .NET) aprova todas as solicitações de permissão e só funciona quando as configurações gerenciadas (managed settings) estão desativadas.

## Início rápido (Node.js)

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

const response = await session.sendAndWait({ prompt: "Quanto é 2 + 2?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## Início rápido (Python)

```bash
pip install copilot-sdk-supercharged
```

Use um Copilot CLI 1.0.113 ou mais recente já instalado (ou `COPILOT_CLI_PATH`), ou baixe o runtime de versão fixa com `python -m copilot download-runtime --in-process`.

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
    response = await session.send_and_wait("Quanto é 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## Início rápido (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

O SDK para Go não procura o CLI no `PATH`. Defina `COPILOT_CLI_PATH` com o caminho de um Copilot CLI 1.0.113 ou mais recente instalado, ou incorpore o CLI ao seu aplicativo: execute `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` uma vez e depois `go tool bundler` antes de cada build.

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Quanto é 2 + 2?"})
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

## Início rápido (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

O pacote baixa o Copilot CLI durante o build.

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
    Prompt = "Quanto é 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

## Próximos passos

- [Instalação](pt-Installation): as 40 linguagens
- [Perguntas frequentes](pt-FAQ)
- [Guia completo de primeiros passos](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) (em inglês): streaming, ferramentas personalizadas e um assistente interativo
- READMEs dos SDKs: [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
