> [English](Getting-Started) | [Español](es-Getting-Started) | [Français](fr-Getting-Started) | [Deutsch](de-Getting-Started) | [Português](pt-Getting-Started) | [日本語](ja-Getting-Started) | [中文](zh-Getting-Started) | [한국어](ko-Getting-Started) | [Italiano](it-Getting-Started) | [हिन्दी](hi-Getting-Started)

# शुरू करें

यह गाइड **v3.1.0** (2026-11-24) के लिए है। v3.0.0 से सभी SDK, SDK प्रोटोकॉल 4 का उपयोग करते हैं, और इनके लिए **Copilot CLI 1.0.113 या उससे नया संस्करण** आवश्यक है।

> **v2.x से अपग्रेड कर रहे हैं?** [v2 के ब्रेकिंग बदलावों की गाइड](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md) का पालन करें।

## पूर्वापेक्षाएँ

- GitHub Copilot सदस्यता (या BYOK कॉन्फ़िगरेशन)
- आपकी पसंदीदा भाषा का रनटाइम
- Copilot रनटाइम:
  - **Node.js**: यह वैकल्पिक `@microsoft/copilot-sdk-<platform>` पैकेज के ज़रिए अपने-आप इंस्टॉल होता है।
  - **.NET**: पैकेज बिल्ड के समय CLI डाउनलोड करता है।
  - **Python, Go और बाकी 36 SDK**: [Copilot CLI](https://github.com/features/copilot/cli) 1.0.113 या उससे नया संस्करण इंस्टॉल करें, या `COPILOT_CLI_PATH` सेट करें।

## v3 API संक्षेप में

- **स्पष्ट क्लाइंट मोड**: हर क्लाइंट के लिए मोड बताना ज़रूरी है। CLI जैसे टूल और डिफ़ॉल्ट के लिए `coding-agent` चुनें, या ऐसी मल्टी-यूज़र सेवाओं के लिए `empty` चुनें जो हर क्षमता को स्पष्ट रूप से चालू करती हैं।
- **समूहित सेशन विकल्प**: सेटिंग्स `permissions`, `inference`, `tools` और `events` जैसे समूहों में रहती हैं; `model` शीर्ष स्तर पर ही रहता है।
- `approveAll` (Python में `approve_all`, Go और .NET में `ApproveAll`) हर अनुमति अनुरोध को स्वीकृत करता है, और यह केवल तभी काम करता है जब प्रबंधित सेटिंग्स (managed settings) बंद हों।

## त्वरित शुरुआत (Node.js)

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

const response = await session.sendAndWait({ prompt: "2 + 2 कितना होता है?" });
console.log(response?.data.content);

await session.disconnect();
await client.stop();
```

## त्वरित शुरुआत (Python)

```bash
pip install copilot-sdk-supercharged
```

पहले से इंस्टॉल Copilot CLI 1.0.113 या नया संस्करण (या `COPILOT_CLI_PATH`) इस्तेमाल करें, या `python -m copilot download-runtime --in-process` से तय संस्करण वाला रनटाइम डाउनलोड करें।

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
    response = await session.send_and_wait("2 + 2 कितना होता है?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

## त्वरित शुरुआत (Go)

```bash
go get github.com/microsoft/copilot-sdk/go/v2
```

Go SDK, `PATH` में CLI नहीं खोजता। `COPILOT_CLI_PATH` को इंस्टॉल किए गए Copilot CLI 1.0.113 या नए संस्करण पर सेट करें, या CLI को अपने ऐप्लिकेशन में एम्बेड करें: एक बार `go get -tool github.com/microsoft/copilot-sdk/go/v2/cmd/bundler` चलाएँ, फिर हर बिल्ड से पहले `go tool bundler` चलाएँ।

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

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{Prompt: "2 + 2 कितना होता है?"})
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

## त्वरित शुरुआत (.NET)

```bash
dotnet add package CopilotSDK.Supercharged
```

पैकेज बिल्ड के समय Copilot CLI डाउनलोड करता है।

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
    Prompt = "2 + 2 कितना होता है?"
});
Console.WriteLine(response?.Data.Content);
```

## अगले कदम

- [इंस्टॉलेशन](hi-Installation): सभी 40 भाषाएँ
- [अक्सर पूछे जाने वाले प्रश्न](hi-FAQ)
- [पूरी Getting Started गाइड](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md) (अंग्रेज़ी में): स्ट्रीमिंग, कस्टम टूल और इंटरैक्टिव असिस्टेंट
- SDK README: [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/nodejs/README.md), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/python/README.md), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/go/README.md), [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/dotnet/README.md)
