> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# Erste Schritte

Diese Anleitung bezieht sich auf **v3.1.1** (2026-11-24). Seit v3.0.0 nutzen alle SDKs das SDK-Protokoll 4 und benötigen **Copilot CLI 1.0.113 oder neuer**.

> **Sie kommen von v2.x?** Folgen Sie dem [Leitfaden zu den Breaking Changes in v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md).

## Voraussetzungen

- Ein GitHub Copilot-Abonnement (oder eine BYOK-Konfiguration)
- Die Laufzeitumgebung Ihrer bevorzugten Sprache
- Die Copilot-Laufzeitumgebung:
  - **Node.js**: Sie wird automatisch über ein optionales `@microsoft/copilot-sdk-<platform>`-Paket installiert.
  - **.NET**: Das Paket lädt die CLI beim Build herunter.
  - **Python, Go und die übrigen 36 SDKs**: Installieren Sie [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 oder neuer, oder setzen Sie `COPILOT_CLI_PATH`.

## Die v3-API im Überblick

- **Expliziter Client-Modus**: Jeder Client braucht einen Modus. Verwenden Sie `coding-agent` für CLI-ähnliche Tools und Standardeinstellungen oder `empty` für Mehrbenutzerdienste, die jede Fähigkeit explizit aktivieren.
- **Gruppierte Sitzungsoptionen**: Einstellungen liegen in Gruppen wie `permissions`, `inference`, `tools` und `events`; `model` bleibt auf der obersten Ebene.
- `approveAll` (`approve_all` in Python, `ApproveAll` in Go und .NET) genehmigt jede Berechtigungsanfrage und funktioniert nur, wenn verwaltete Einstellungen (Managed Settings) deaktiviert sind.

## Schnellstart (Node.js)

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

const response = await session.sendAndWait({ prompt: "Was ist 2 + 2?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## Schnellstart (Python)

```bash
pip install copilot-sdk-supercharged
```

Verwenden Sie eine installierte Copilot CLI 1.0.113 oder neuer (oder `COPILOT_CLI_PATH`), oder laden Sie die fest vorgegebene Laufzeitumgebung mit `python -m copilot download-runtime --in-process` herunter.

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
    response = await session.send_and_wait("Was ist 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## Schnellstart (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

Das Go SDK sucht die CLI nicht im `PATH`. Setzen Sie `COPILOT_CLI_PATH` auf eine installierte Copilot CLI 1.0.113 oder neuer, oder betten Sie die CLI in Ihre Anwendung ein: Führen Sie einmalig `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` und vor jedem Build `go tool bundler` aus.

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Was ist 2 + 2?"})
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

## Schnellstart (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

Das Paket lädt die Copilot CLI beim Build herunter.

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
    Prompt = "Was ist 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

## Nächste Schritte

- [Installation](de-Installation): alle 40 Sprachen
- [Häufig gestellte Fragen](de-FAQ)
- [Ausführlicher Getting-Started-Leitfaden](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) (auf Englisch): Streaming, eigene Tools und ein interaktiver Assistent
- SDK-READMEs: [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
