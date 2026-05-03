# Getting Started

## Prerequisites

- A GitHub Copilot subscription (or BYOK configuration)
- Your preferred language runtime installed

## Quick Start (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();

const session = await client.createSession({ model: "gpt-5" });

session.on("assistant.message", (event) => {
  console.log(event.data.content);
});

await session.send("What is 2+2?");
```

## Quick Start (Python)

```bash
pip install copilot-sdk-supercharged
```

```python
import asyncio
from copilot import CopilotClient

async def main():
    async with CopilotClient() as client:
        async with await client.create_session(model="gpt-5") as session:
            done = asyncio.Event()

            def on_event(event):
                if event.type == "assistant.message":
                    print(event.data.content)
                elif event.type == "session.idle":
                    done.set()

            session.on(on_event)
            await session.send("What is 2+2?")
            await done.wait()

asyncio.run(main())
```

## Quick Start (Go)

```bash
go get github.com/github/copilot-sdk/go
```

```go
client, _ := copilot.NewClient(copilot.ClientOptions{})
defer client.Stop()

session, _ := client.CreateSession(copilot.SessionConfig{Model: "gpt-5"})
defer session.Disconnect()

result, _ := session.SendAndWait("What is 2+2?")
fmt.Println(result.Data)
```

## Next Steps

- See [Installation](Installation) for all 40 languages
- See [Architecture](Architecture) for how the SDK works
- See [Authentication](Authentication) for auth options
