> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# Prise en main

Ce guide porte sur la **v3.1.0** (2026-11-24). Depuis la v3.0.0, tous les SDK utilisent le protocole SDK 4 et nécessitent **Copilot CLI 1.0.113 ou une version ultérieure**.

> **Vous venez de la v2.x ?** Suivez le [guide des changements incompatibles de la v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md).

## Prérequis

- Un abonnement GitHub Copilot (ou une configuration BYOK)
- Le runtime de votre langage préféré
- Le runtime Copilot :
  - **Node.js** : il est installé automatiquement via un paquet optionnel `@microsoft/copilot-sdk-<platform>`.
  - **.NET** : le paquet télécharge la CLI au moment de la compilation.
  - **Python, Go et les 36 autres SDK** : installez [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 ou une version ultérieure, ou définissez `COPILOT_CLI_PATH`.

## L'API v3 en bref

- **Mode client explicite** : chaque client doit avoir un mode. Utilisez `coding-agent` pour des outils et des paramètres par défaut comparables à ceux de la CLI, ou `empty` pour les services multi-utilisateurs qui activent explicitement chaque fonctionnalité.
- **Options de session groupées** : les paramètres sont regroupés, par exemple dans `permissions`, `inference`, `tools` et `events` ; `model` reste à la racine.
- `approveAll` (`approve_all` en Python, `ApproveAll` en Go et .NET) approuve toutes les demandes d'autorisation et ne fonctionne que si les paramètres gérés (managed settings) sont désactivés.

## Démarrage rapide (Node.js)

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

const response = await session.sendAndWait({ prompt: "Combien font 2 + 2 ?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## Démarrage rapide (Python)

```bash
pip install copilot-sdk-supercharged
```

Utilisez une Copilot CLI 1.0.113 ou ultérieure déjà installée (ou `COPILOT_CLI_PATH`), ou téléchargez le runtime à version fixe avec `python -m copilot download-runtime --in-process`.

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
    response = await session.send_and_wait("Combien font 2 + 2 ?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## Démarrage rapide (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

Le SDK Go ne cherche pas la CLI dans le `PATH`. Définissez `COPILOT_CLI_PATH` sur une Copilot CLI 1.0.113 ou ultérieure installée, ou intégrez la CLI à votre application : exécutez une fois `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler`, puis `go tool bundler` avant chaque build.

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "Combien font 2 + 2 ?"})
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

## Démarrage rapide (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

Le paquet télécharge Copilot CLI au moment de la compilation.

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
    Prompt = "Combien font 2 + 2 ?"
});
Console.WriteLine(response?.Data.Content);
```

## Étapes suivantes

- [Installation](fr-Installation) : les 40 langages
- [Foire aux questions](fr-FAQ)
- [Guide de prise en main complet](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) (en anglais) : streaming, outils personnalisés et assistant interactif
- README des SDK : [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
