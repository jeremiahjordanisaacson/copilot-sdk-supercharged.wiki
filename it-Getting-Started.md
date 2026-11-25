> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# Primi passi

Questa guida si riferisce alla **v3.1.1** (2026-11-24). Dalla v3.0.0 tutti gli SDK usano il protocollo SDK 4 e richiedono **Copilot CLI 1.0.113 o successiva**.

> **Arrivi dalla v2.x?** Segui la [guida alle modifiche incompatibili della v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md).

## Prerequisiti

- Un abbonamento a GitHub Copilot (o una configurazione BYOK)
- Il runtime del linguaggio che preferisci
- Il runtime di Copilot:
  - **Node.js**: viene installato automaticamente tramite un pacchetto opzionale `@microsoft/copilot-sdk-<platform>`.
  - **.NET**: il pacchetto scarica la CLI durante la build.
  - **Python, Go e gli altri 36 SDK**: installa [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 o successiva, oppure imposta `COPILOT_CLI_PATH`.

## L'API v3 in breve

- **Modalità client esplicita**: ogni client richiede una modalità. Usa `coding-agent` per strumenti e impostazioni predefinite simili a quelli della CLI, oppure `empty` per servizi multiutente che abilitano esplicitamente ogni funzionalità.
- **Opzioni di sessione raggruppate**: le impostazioni sono organizzate in gruppi come `permissions`, `inference`, `tools` ed `events`; `model` resta al livello principale.
- `approveAll` (`approve_all` in Python, `ApproveAll` in Go e .NET) approva tutte le richieste di autorizzazione e funziona solo quando le impostazioni gestite (managed settings) sono disattivate.

## Avvio rapido (Node.js)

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

const response = await session.sendAndWait({ prompt: "Quanto fa 2 + 2?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## Avvio rapido (Python)

```bash
pip install copilot-sdk-supercharged
```

Usa una Copilot CLI 1.0.113 o successiva già installata (o `COPILOT_CLI_PATH`), oppure scarica il runtime a versione fissa con `python -m copilot download-runtime --in-process`.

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
    response = await session.send_and_wait("Quanto fa 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## Avvio rapido (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

L'SDK per Go non cerca la CLI nel `PATH`. Imposta `COPILOT_CLI_PATH` su una Copilot CLI 1.0.113 o successiva installata, oppure incorpora la CLI nella tua applicazione: esegui una volta `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` e poi `go tool bundler` prima di ogni build.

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Quanto fa 2 + 2?"})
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

## Avvio rapido (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

Il pacchetto scarica Copilot CLI durante la build.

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
    Prompt = "Quanto fa 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

## Passi successivi

- [Installazione](it-Installation): tutti i 40 linguaggi
- [Domande frequenti](it-FAQ)
- [Guida completa ai primi passi](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) (in inglese): streaming, strumenti personalizzati e un assistente interattivo
- README degli SDK: [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
