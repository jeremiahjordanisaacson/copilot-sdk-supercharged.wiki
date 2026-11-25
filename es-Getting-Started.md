> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# Primeros pasos

Esta guía corresponde a **v3.1.0** (2026-11-24). Desde v3.0.0, todos los SDK usan el protocolo SDK 4 y requieren **Copilot CLI 1.0.113 o posterior**.

> **¿Vienes de v2.x?** Sigue la [guía de cambios incompatibles de v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md).

## Requisitos previos

- Una suscripción a GitHub Copilot (o una configuración BYOK)
- El runtime de tu lenguaje preferido
- El runtime de Copilot:
  - **Node.js**: se instala automáticamente mediante un paquete opcional `@microsoft/copilot-sdk-<platform>`.
  - **.NET**: el paquete descarga la CLI durante la compilación.
  - **Python, Go y los otros 36 SDK**: instala [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 o posterior, o define `COPILOT_CLI_PATH`.

## La API de v3 en resumen

- **Modo de cliente explícito**: todo cliente necesita un modo. Usa `coding-agent` para obtener herramientas y valores predeterminados como los de la CLI, o `empty` para servicios multiusuario que habilitan cada capacidad de forma explícita.
- **Opciones de sesión agrupadas**: la configuración se organiza en grupos como `permissions`, `inference`, `tools` y `events`; `model` se mantiene en el nivel raíz.
- `approveAll` (`approve_all` en Python, `ApproveAll` en Go y .NET) aprueba todas las solicitudes de permiso y solo funciona cuando la configuración administrada (managed settings) está desactivada.

## Inicio rápido (Node.js)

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

const response = await session.sendAndWait({ prompt: "¿Cuánto es 2 + 2?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## Inicio rápido (Python)

```bash
pip install copilot-sdk-supercharged
```

Usa una Copilot CLI 1.0.113 o posterior ya instalada (o `COPILOT_CLI_PATH`), o descarga el runtime de versión fijada con `python -m copilot download-runtime --in-process`.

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
    response = await session.send_and_wait("¿Cuánto es 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## Inicio rápido (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

El SDK de Go no busca la CLI en `PATH`. Define `COPILOT_CLI_PATH` con la ruta de una Copilot CLI 1.0.113 o posterior instalada, o integra la CLI en tu aplicación: ejecuta una vez `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` y luego `go tool bundler` antes de cada compilación.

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "¿Cuánto es 2 + 2?"})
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

## Inicio rápido (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

El paquete descarga Copilot CLI durante la compilación.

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
    Prompt = "¿Cuánto es 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

## Siguientes pasos

- [Instalación](es-Installation): los 40 lenguajes
- [Preguntas frecuentes](es-FAQ)
- [Guía completa de primeros pasos](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) (en inglés): streaming, herramientas personalizadas y un asistente interactivo
- README de cada SDK: [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
