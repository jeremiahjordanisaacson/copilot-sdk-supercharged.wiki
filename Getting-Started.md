# Getting Started

This page gets one of the four core SDKs (Node.js, Python, Go, .NET) answering its first prompt. For the other 36 languages, see [Quick Start: All 40 Languages](Quick-Start-All-Languages). For a longer tutorial with streaming, custom tools, and an interactive assistant, read the [Getting Started Guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) in the repo.

## Prerequisites

- A GitHub Copilot subscription, or a [BYOK](BYOK) provider.
- Your language runtime: Node.js ^20.19.0 or >=22.12.0, Python 3.11+, Go 1.26.0+, or any .NET Standard 2.0 implementation.
- A Copilot runtime that speaks SDK protocol 4 (Copilot CLI 1.0.113 or newer). Node.js and .NET get it with the package; Python and Go steps are below. See [Installation](Installation) for details.
- Credentials: sign in once with `copilot login`, set `COPILOT_GITHUB_TOKEN` (or `GH_TOKEN` or `GITHUB_TOKEN`), or configure BYOK. See [Authentication](Authentication).

## Pick a client mode

The core SDKs require an explicit client mode:

- **`coding-agent`**: CLI-like coding tools and defaults, including tools that can access the host filesystem. Use it for single-user coding assistants.
- **`empty`**: no ambient tools or optional CLI behavior. Your application enables each capability per session. Use it for multi-user services and shared runtimes.

The examples below use `coding-agent`.

## Node.js / TypeScript

```bash
mkdir copilot-demo && cd copilot-demo
npm init -y --init-type module
npm install copilot-sdk-supercharged tsx
```

Create `index.ts`:

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({ model: "auto" });

const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
console.log(response?.data.content);

await client.stop();
process.exit(0);
```

Run it with `npx tsx index.ts`.

## Python

```bash
pip install copilot-sdk-supercharged
python -m copilot download-runtime --in-process
```

Create `main.py`:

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
    response = await session.send_and_wait("What is 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

Run it with `python main.py`.

## Go

```bash
mkdir copilot-demo && cd copilot-demo
go mod init copilot-demo
go get github.com/microsoft/copilot-sdk/go/v2
go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler
go tool bundler
```

The Go SDK does not look for the Copilot CLI on `PATH`. Run `go tool bundler` before each build to embed the runtime, or set `COPILOT_CLI_PATH` to an installed Copilot CLI.

Create `main.go`:

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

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
		Model: "auto",
	})
	if err != nil {
		log.Fatal(err)
	}

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{
		Prompt: "What is 2 + 2?",
	})
	if err != nil {
		log.Fatal(err)
	}

	if d, ok := response.Data.(*copilot.AssistantMessageData); ok {
		fmt.Println(d.Content)
	}
	os.Exit(0)
}
```

Run it with `go run main.go`.

## .NET

```bash
dotnet new console -n CopilotDemo && cd CopilotDemo
dotnet add package CopilotSDK.Supercharged
```

Replace `Program.cs`:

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
    Prompt = "What is 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

Run it with `dotnet run`.

Each program prints `4`.

## Stream the response

Set `events.streaming` and listen for `assistant.message_delta` to print the answer as it is generated (Node.js shown):

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "auto",
    events: {
        streaming: true,
    },
});

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent);
});
session.on("session.idle", () => {
    console.log();
});

await session.sendAndWait({ prompt: "Tell me a short joke" });

await client.stop();
process.exit(0);
```

## How options are organized

The core SDKs group session options by area: `inference`, `tools`, `permissions`, `interaction`, `events`, `agents`, `skills`, `mcp`, `github`, `filesystem`, `execution`, `instructions`, `hooks`, `git`, `state`, `plugins`, `canvases`, `extensions`, `experiments`, and `policy`. `model`, `workingDirectory`, `systemMessage`, `configDirectory`, and `enableConfigDiscovery` stay at the top level. See [SDK Reference](SDK-Reference).

The 36 additional SDKs keep flat options (for example `model`, `streaming`, `tools`, `mcpServers`) and translate them to protocol 4 for you.

## Next steps

- [Quick Start: All 40 Languages](Quick-Start-All-Languages)
- [Architecture](Architecture)
- [Session Lifecycle](Session-Lifecycle)
- [Tools and Skills](Tools-and-Skills)
- [MCP Server Integration](MCP-Server-Integration)
- [Authentication](Authentication) and [BYOK](BYOK)
- [Migration Guide](Migration-Guide) if you are upgrading from v2.x
