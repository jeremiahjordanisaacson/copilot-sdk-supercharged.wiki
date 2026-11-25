# Azure Managed Identity with BYOK

The Microsoft Copilot SDK's [BYOK mode](BYOK) supports static API keys, but Azure deployments often use **Managed Identity** (Microsoft Entra ID) instead of long-lived keys. The Microsoft Copilot SDK is designed to compose with the Azure Identity SDK for maximum flexibility. Supply a bearer token provider callback that can fetch fresh tokens on demand using an Azure Identity SDK API.

This guide shows how to use Azure Identity SDK APIs to authenticate with Microsoft Foundry models through the Microsoft Copilot SDK. Most languages use `DefaultAzureCredential`; Rust uses `DeveloperToolsCredential` locally and `ManagedIdentityCredential` in Azure.

> **Java and Rust:** these two SDKs are maintained in this repository and have their own APIs. Their named provider configurations take a static `bearerToken` (Java) or `bearer_token` (Rust) instead of a token callback, so get a fresh token from Azure Identity before you create each session. The samples below show that pattern.

## How it works

Microsoft Foundry's OpenAI-compatible endpoint (`https://<resource-name>.openai.azure.com/openai/v1/`) accepts bearer tokens from Microsoft Entra ID in place of static API keys. This guide uses a token provider callback so the Copilot runtime can request fresh tokens on demand.

Using Python as an example, the flow is:

1. Configure `DefaultAzureCredential` for your environment.
1. Pass a callback, in `bearer_token_provider` of the BYOK provider configuration, that uses `DefaultAzureCredential` to obtain a token for the `https://ai.azure.com/.default` scope.
1. Let the Microsoft Copilot SDK request fresh tokens on demand through that callback.

```mermaid
sequenceDiagram
    participant App as Your Application
    participant SDK as Microsoft Copilot SDK
    participant Foundry as Microsoft Foundry
    participant MEID as Microsoft Entra ID

    App->>SDK: create_session(inference={providers: [named connection with callback]})
    App->>SDK: send message
    SDK->>App: Request token from callback
    App->>MEID: DefaultAzureCredential.get_token()
    MEID-->>App: Access token
    App-->>SDK: token
    SDK->>Foundry: Request with Authorization: Bearer <token>
    Foundry-->>SDK: Model response
    SDK-->>App: Session events
```

## Code samples

### Prerequisites

Install the Azure Identity and Copilot SDK packages for your language:

<details open>
<summary><strong>.NET</strong></summary>

```bash
dotnet add package CopilotSDK.Supercharged
dotnet add package Azure.Identity
```

</details>
<details>
<summary><strong>Go</strong></summary>

```bash
go get github.com/microsoft/copilot-sdk/go/v2
go get github.com/Azure/azure-sdk-for-go/sdk/azidentity
```

</details>
<details>
<summary><strong>Java</strong></summary>

```xml
<dependency>
    <groupId>io.github.jeremiahjordanisaacson</groupId>
    <artifactId>copilot-sdk-supercharged</artifactId>
    <version>3.1.1</version>
</dependency>

<dependency>
    <groupId>com.azure</groupId>
    <artifactId>azure-identity</artifactId>
    <version>${azure.identity.version}</version>
</dependency>
```

</details>
<details>
<summary><strong>Python</strong></summary>

```bash
pip install copilot-sdk-supercharged azure-identity aiohttp
```

The sample uses the async credentials in `azure.identity.aio`, which need an async transport such as `aiohttp`.

</details>
<details>
<summary><strong>Rust</strong></summary>

```bash
cargo add copilot-sdk-supercharged azure_identity azure_core
cargo add tokio --features macros,rt-multi-thread
```

</details>
<details>
<summary><strong>TypeScript</strong></summary>

```bash
npm install copilot-sdk-supercharged @azure/identity
```

</details>

### Use a token provider callback

Use this approach when you want the Copilot runtime to request fresh tokens on demand through a callback that you provide. The Azure Identity SDK handles token caching and refresh timing. In Java and Rust, you pass a token you fetched yourself (see the note at the top of this page).

Here are language-specific implementations:

<details open>
<summary><strong>.NET</strong></summary>

```csharp
using Azure.Core;
using Azure.Identity;
using Microsoft.Copilot;

DefaultAzureCredential credential = new(
    DefaultAzureCredential.DefaultEnvironmentVariableName);
await using CopilotClient client = new(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent });
string foundryUrl = Environment.GetEnvironmentVariable("FOUNDRY_RESOURCE_URL")!;
#pragma warning disable MCPSDK001 // Bearer token providers are experimental.

await using CopilotSession session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "gpt-5.5",
    GitHub = new SessionGitHubOptions { Capi = new CapiSessionOptions { Enabled = false } },
    Inference = new SessionInferenceOptions
    {
        DefaultProvider = "byok", Providers = [new NamedProviderConfig { Name = "byok",
            Type = "openai",
            BaseUrl = $"{foundryUrl}/openai/v1/",
            BearerTokenProvider = async _ =>
            {
                AccessToken token = await credential.GetTokenAsync(new TokenRequestContext(["https://ai.azure.com/.default"]));
                return token.Token;
            },
            WireApi = "responses",
        }]
    }
});
AssistantMessageEvent? response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "Hello from Managed Identity!"
});
Console.WriteLine(response?.Data.Content);
```

The .NET `BearerTokenProvider` property raises the `MCPSDK001` experimental diagnostic. Suppress it with `#pragma warning disable MCPSDK001` or a project-level `<NoWarn>MCPSDK001</NoWarn>`.

</details>
<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/Azure/azure-sdk-for-go/sdk/azcore/policy"
	"github.com/Azure/azure-sdk-for-go/sdk/azidentity"
	copilot "github.com/microsoft/copilot-sdk/go/v2"
)

func main() {
	opts := azidentity.DefaultAzureCredentialOptions{
		RequireAzureTokenCredentials: true,
	}
	credential, err := azidentity.NewDefaultAzureCredential(&opts)
	if err != nil {
		log.Fatal(err)
	}

	getBearerToken := func(args copilot.ProviderTokenArgs) (string, error) {
		token, err := credential.GetToken(context.Background(), policy.TokenRequestOptions{

			Scopes: []string{"https://ai.azure.com/.default"},
		})
		if err != nil {
			return "", err
		}
		return token.Token, nil
	}

	client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
	if err := client.Start(context.Background()); err != nil {
		log.Fatal(err)
	}
	defer client.Stop()

	foundryURL := os.Getenv("FOUNDRY_RESOURCE_URL")

	defaultProvider := copilot.String("byok")
	session, err := client.CreateSession(context.Background(), &copilot.CreateSessionOptions{GitHub: copilot.SessionGitHubOptions{Capi: &copilot.CapiSessionOptions{Enabled: copilot.Bool(false)}},
		Model: "gpt-5.5",
		Inference: copilot.SessionInferenceOptions{
			DefaultProvider: &defaultProvider, Providers: []copilot.NamedProviderConfig{{Name: "byok",
				Type:                "openai",
				BaseURL:             fmt.Sprintf("%s/openai/v1/", foundryURL),
				BearerTokenProvider: getBearerToken,
				WireAPI:             "responses",
			}},
		},
	})
	if err != nil {
		log.Fatal(err)
	}
	defer session.Disconnect()

	ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
	defer cancel()

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{

		Prompt: "Hello from Managed Identity!",
	})
	if err != nil {
		log.Fatal(err)
	}

	if response != nil {
		if data, ok := response.Data.(*copilot.AssistantMessageData); ok {
			fmt.Println(data.Content)
		}
	}
}
```

</details>
<details>
<summary><strong>Java</strong></summary>

The Java SDK takes a static `bearerToken` on `Types.NamedProviderConfig`. Get a new token for each session you create.

```java
import com.azure.core.credential.TokenRequestContext;
import com.azure.identity.AzureIdentityEnvVars;
import com.azure.identity.DefaultAzureCredentialBuilder;
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types;
import java.util.List;

public class ManagedIdentityExample {
    public static void main(String[] args) throws Exception {
        var credential = new DefaultAzureCredentialBuilder()
                .requireEnvVars(AzureIdentityEnvVars.AZURE_TOKEN_CREDENTIALS)
                .build();
        String token = credential
                .getToken(new TokenRequestContext().addScopes("https://ai.azure.com/.default"))
                .block()
                .getToken();
        String foundryUrl = System.getenv("FOUNDRY_RESOURCE_URL");

        CopilotClient client = new CopilotClient();
        client.start();
        try {
            CopilotSession session = client.createSession(new SessionConfig()
                    .model("gpt-5.5")
                    .providers(List.of(new Types.NamedProviderConfig("byok", foundryUrl + "/openai/v1/")
                            .type("openai")
                            .bearerToken(token)
                            .wireApi("responses")))
                    .defaultProvider("byok")
                    .capi(new Types.CapiConfig(false)));

            Types.SessionEvent response = session.sendAndWait(new MessageOptions("Hello from Managed Identity!"));
            if (response != null) {
                System.out.println(response.data.get("content"));
            }
        } finally {
            client.stop();
        }
    }
}
```

</details>
<details>
<summary><strong>Python</strong></summary>

```python
import asyncio
import os

from azure.identity.aio import DefaultAzureCredential
from copilot import CopilotClient
from copilot.session import PermissionHandler, NamedProviderConfig
from copilot.session_events import AssistantMessageData


async def main():
    credential = DefaultAzureCredential(require_envvar=True)

    async def get_bearer_token(_args) -> str:
        token = await credential.get_token("https://ai.azure.com/.default")
        return token.token

    foundry_url = os.environ["FOUNDRY_RESOURCE_URL"]

    client = CopilotClient(mode="coding-agent")
    await client.start()

    session = await client.create_session(
        model="gpt-5.5",
        permissions={"on_request": PermissionHandler.approve_all},
        github={"capi": {"enabled": False}},
        inference={
            "default_provider": "byok",
            "providers": [
                NamedProviderConfig(
                    name="byok",
                    type="openai",
                    base_url=f"{foundry_url.rstrip('/')}/openai/v1/",
                    bearer_token_provider=get_bearer_token,
                    wire_api="responses",
                )
            ],
        },
    )

    response = await session.send_and_wait("Hello from Managed Identity!")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()
    await credential.close()


asyncio.run(main())
```

</details>
<details>
<summary><strong>Rust</strong></summary>

The Rust SDK takes a static `bearer_token` on `NamedProviderConfig`. Get a new token for each session you create.

```rust
use std::sync::Arc;

use azure_core::credentials::TokenCredential;
use azure_identity::{DeveloperToolsCredential, ManagedIdentityCredential};
use copilot_sdk::*;

fn credential_for_environment() -> azure_core::Result<Arc<dyn TokenCredential>> {
    match std::env::var("AZURE_TOKEN_CREDENTIALS").as_deref() {
        Ok("ManagedIdentityCredential") => Ok(ManagedIdentityCredential::new(None)?),
        _ => Ok(DeveloperToolsCredential::new(None)?),
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let credential = credential_for_environment()?;
    let token = credential
        .get_token(&["https://ai.azure.com/.default"], None)
        .await?;
    let foundry_url = std::env::var("FOUNDRY_RESOURCE_URL")?;

    let client = CopilotClient::new(CopilotClientOptions::default());
    client.start().await?;

    let session = client
        .create_session(SessionConfig {
            model: Some("gpt-5.5".into()),
            providers: Some(vec![NamedProviderConfig {
                name: "foundry".into(),
                provider_type: Some("openai".into()),
                base_url: format!("{}/openai/v1/", foundry_url.trim_end_matches('/')),
                bearer_token: Some(token.token.secret().to_string()),
                wire_api: Some("responses".into()),
                ..Default::default()
            }]),
            default_provider: Some("foundry".into()),
            capi: Some(CapiConfig { enabled: Some(false) }),
            ..Default::default()
        })
        .await?;

    let response = session
        .send_and_wait(
            MessageOptions {
                prompt: "Hello from Managed Identity!".into(),
                ..Default::default()
            },
            None,
        )
        .await?;
    if let Some(content) = response.as_ref().and_then(|event| event.assistant_message_content()) {
        println!("{content}");
    }

    session.destroy().await?;
    client.stop().await?;
    Ok(())
}
```

</details>
<details>
<summary><strong>TypeScript</strong></summary>

```typescript
import { DefaultAzureCredential } from "@azure/identity";
import { CopilotClient } from "copilot-sdk-supercharged";

const credential = new DefaultAzureCredential({
    requiredEnvVars: ["AZURE_TOKEN_CREDENTIALS"],
});
const getBearerToken = async () => {
    const tokenResponse = await credential.getToken("https://ai.azure.com/.default");
    return tokenResponse.token;
};

const client = new CopilotClient({ mode: "coding-agent" });

const session = await client.createSession({
    model: "gpt-5.5",
    github: { capi: { enabled: false } },
    inference: {
        defaultProvider: "byok",
        providers: [
            {
                name: "byok",
                type: "openai",
                baseUrl: `${process.env.FOUNDRY_RESOURCE_URL}/openai/v1/`,
                bearerTokenProvider: getBearerToken,
                wireApi: "responses",
            },
        ],
    },
});

const response = await session.sendAndWait({ prompt: "Hello from Managed Identity!" });
console.log(response?.data.content);

await client.stop();
```

</details>

## Environment configuration

| Variable | Description | Example |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `AZURE_TOKEN_CREDENTIALS` | When running in **Azure**, set it to `ManagedIdentityCredential`. When running **locally**, set it to either `dev` or a developer tool credential name, such as `AzureCliCredential`. | `ManagedIdentityCredential` |
| `AZURE_CLIENT_ID`         | _Optional._ When running in **Azure**, set this to the client ID of a User-assigned Managed Identity when using `ManagedIdentityCredential`. If not set, Azure uses the System-assigned Managed Identity. | `11111111-2222-3333-4444-555555555555`   |
| `FOUNDRY_RESOURCE_URL` | Your Microsoft Foundry resource URL | `https://<my-resource>.openai.azure.com` |

No API key environment variable is needed. Azure Identity credentials handle authentication. In .NET, Go, Java, Python, and TypeScript, `DefaultAzureCredential` automatically supports:

* **Managed Identity** (System-assigned or User-assigned): for Azure-hosted apps
* **Azure CLI** (`az login`): for local development
* **Environment variables** (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`): for service principals
* **Workload Identity**: for Kubernetes

In .NET, Go, Java, Python, and TypeScript, `ManagedIdentityCredential` reads `AZURE_CLIENT_ID` to select a User-assigned Managed Identity. Rust is an exception in this guide.

In Rust, use `DeveloperToolsCredential` for local development and `ManagedIdentityCredential` when running in Azure. For other languages, see the `DefaultAzureCredential` documentation for the full credential chain:

* [.NET](https://aka.ms/azsdk/net/identity/credential-chains#defaultazurecredential-overview)
* [Go](https://aka.ms/azsdk/go/identity/credential-chains#defaultazurecredential-overview)
* [Java](https://aka.ms/azsdk/java/identity/credential-chains#defaultazurecredential-overview)
* [Python](https://aka.ms/azsdk/python/identity/credential-chains#defaultazurecredential-overview)
* [TypeScript](https://aka.ms/azsdk/js/identity/credential-chains#defaultazurecredential-overview)

## When to use this pattern

| Scenario | Recommendation |
| --------------------------------------------------- | ------------------------------------- |
| Azure-hosted app with Managed Identity | ✅ Use this pattern |
| App with existing Microsoft Entra service principal | ✅ Use this pattern |
| Local development with `az login` | ✅ Use this pattern |
| Non-Azure environment with static API key | Use [standard BYOK](BYOK) |
| GitHub Copilot subscription available | Use [GitHub OAuth](Setup-GitHub-OAuth) |

## See also

* [BYOK Setup Guide](BYOK): Static API key configuration
* [Backend Services](Setup-Backend-Services): Server-side deployment
* [Java SDK README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/java) and [Rust SDK README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/rust): BYOK options for the fork-maintained SDKs
