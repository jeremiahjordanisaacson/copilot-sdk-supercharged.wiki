# Default Setup (Bundled CLI)

The core SDKs (Node.js, Python, Go, and .NET) load the native Copilot runtime into your application process by default, so you don't install the GitHub Copilot CLI or run a separate runtime process. The Node.js SDK installs platform runtime assets through optional `@microsoft/copilot-sdk-<platform>` packages, the .NET SDK downloads the pinned runtime at build time, and Go applications use the bundler.

The Python SDK recommends a one-time download step after installation:

```bash
python -m copilot download-runtime --in-process
```

This downloads the matching runtime and caches it locally. If you skip this step, the SDK will attempt to download it automatically on first use as a fallback.

> [!NOTE]
> The 36 additional SDKs, including Java and Rust, don't bundle the runtime. They start the GitHub Copilot CLI as a child process (or connect to a running server), so install Copilot CLI 1.0.113 or newer and make it available to the SDK: on `PATH`, through `COPILOT_CLI_PATH`, or with the SDK's CLI path option, depending on the SDK. For example, the Java SDK runs `copilot` from `PATH` unless `COPILOT_CLI_PATH` or `cliPath` is set, and the Rust SDK needs `cli_path` (or `cli_url`). See [Local CLI Setup](Setup-Local-CLI) and the SDK's README.

**Best for:** Most applications: desktop apps, standalone tools, CLI utilities, prototypes, and more.

## How it works

After the matching native artifacts are installed, the SDK loads the native runtime (written in Rust) through its C ABI and communicates using framed JSON-RPC in memory. No separate runtime process or Node.js interpreter is needed. See [In-process runtime](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/setup/in-process-runtime.md) for platform requirements, shared-process limitations, and explicit subprocess alternatives.

```mermaid
flowchart TB
    subgraph Bundle["Your Application"]
        App["Application Code"]
        SDK["SDK Client"]
        Runtime["Native Copilot runtime<br/>(loaded in process)"]
    end

    App --> SDK
    SDK -- "JSON-RPC / C ABI" --> Runtime
    Runtime -- "API calls" --> Copilot["☁️ GitHub Copilot"]

    style Bundle fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

**Key characteristics:**
* Platform-specific runtime assets are bundled or provisioned for the application
* The SDK pins the runtime version to ensure compatibility
* Users authenticate through your app (or use env vars / BYOK)
* Sessions are managed per-user on their machine

In-process hosting is not a sandbox and provides no crash isolation. To host the runtime outside your application process instead:

* **Child process**: select a spawned connection, such as `RuntimeConnection.forSpawnedStdio()` or `RuntimeConnection.forSpawnedTcp()` (TypeScript names; each core SDK has an equivalent), and the SDK starts the runtime as a child process. See [Choose the connection (core SDKs)](#choose-the-connection-core-sdks) and [Use your own runtime binary](Setup-Local-CLI).
* **Standalone runtime server**: start `copilot-runtime --server` yourself and attach to it over TCP with `RuntimeConnection.forTcp(host, port)`. One runtime server can serve many SDK clients and concurrent sessions. See [Backend services](Setup-Backend-Services).

### Choose the connection (core SDKs)

Clients that omit a connection host the runtime in process. Select a connection explicitly to pin the transport, or to keep an owned child process:

| SDK        | In-process (default)                | Child process                         |
| ---------- | ----------------------------------- | ------------------------------------- |
| TypeScript | `RuntimeConnection.forInProcess()`  | `RuntimeConnection.forSpawnedStdio()` |
| Python     | `RuntimeConnection.for_inprocess()` | `RuntimeConnection.for_spawned_stdio()` |
| Go         | `copilot.InProcessConnection{}`     | `copilot.SpawnedStdioConnection{}`    |
| .NET       | `RuntimeConnection.ForInProcess()`  | `RuntimeConnection.ForSpawnedStdio()` |

You can also set `COPILOT_SDK_DEFAULT_CONNECTION` to `inprocess` or `stdio` (case-insensitive) to choose the transport from deployment configuration. Unset or empty selects in-process, and an explicit connection in code always wins. A missing native library or an unsupported option never triggers an automatic subprocess fallback.

The native runtime must match the host operating system, CPU architecture, and, on Linux, C library. Only one runtime library path and version can be loaded in a process. Environment maps and client working directories belong only to spawned connections; set working directories per session instead. See [In-process runtime](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/setup/in-process-runtime.md) for the full list of requirements and limitations.

## Quick start

> [!NOTE]
> Each SDK has a minimum language runtime requirement. See the Prerequisites section of the [Node.js](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/nodejs#prerequisites), [Python](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/python#prerequisites), [Go](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/go#prerequisites), or [.NET](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/dotnet#prerequisites) README, the [Java](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/java#requirements) README's Requirements section, or the [Rust](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/rust#installation) README's Installation section. An unsupported runtime (for example, Python below the stated floor) can cause `pip` or other package managers to silently resolve an outdated SDK release instead of reporting a version conflict.

<details open>
<summary><strong>Node.js / TypeScript</strong></summary>

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });

const session = await client.createSession({ model: "auto" });
const response = await session.sendAndWait({ prompt: "Hello!" });
console.log(response?.data.content);

await client.stop();
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from copilot import CopilotClient
from copilot.session import PermissionHandler
from copilot.session_events import AssistantMessageData

client = CopilotClient(mode="coding-agent")
await client.start()

session = await client.create_session(
    model="auto", permissions={"on_request": PermissionHandler.approve_all}
)
response = await session.send_and_wait("Hello!")
if response and isinstance(response.data, AssistantMessageData):
    print(response.data.content)

await client.stop()
```

</details>

<details>
<summary><strong>Go</strong></summary>

> **Note:** The Go SDK needs a native runtime package. Run the [bundler tool](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/go#distributing-your-application-with-an-embedded-github-copilot-cli) before building, or set `COPILOT_CLI_PATH` to a compatible runtime package. No build tag is needed. The default does not search `PATH` or fall back to a subprocess.

```go
client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
if err := client.Start(ctx); err != nil {
	log.Fatal(err)
}
defer client.Stop()

session, _ := client.CreateSession(ctx, &copilot.CreateSessionOptions{
	Model: "auto",
})
response, _ := session.SendAndWait(ctx, copilot.MessageOptions{
	Prompt: "Hello!",
})
if d, ok := response.Data.(*copilot.AssistantMessageData); ok {
	fmt.Println(d.Content)
}

```

</details>

<details>
<summary><strong>.NET</strong></summary>

```csharp
await using var client = new CopilotClient(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent });
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "auto"
});
var response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "Hello!"
});
Console.WriteLine(response?.Data.Content);
```

</details>

<details>
<summary><strong>Java</strong></summary>

> **Note:** The Java SDK doesn't bundle the runtime. It starts `copilot --headless` from the Copilot CLI you installed (version 1.0.113 or newer); set `COPILOT_CLI_PATH` or `cliPath` if `copilot` isn't on `PATH`. See the [Java SDK README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/java).

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types;

var client = new CopilotClient();
client.start();

CopilotSession session = client.createSession(new SessionConfig().model("auto"));

Types.SessionEvent response = session.sendAndWait(new MessageOptions("Hello!"));
if (response != null) {
    System.out.println(response.data.get("content"));
}

client.stop();
```

</details>

## Authentication strategies

You need to decide how your users will authenticate. Here are the common patterns:

```mermaid
flowchart TB
    App["Bundled App"]

    App --> A["User signs in<br/>(keychain credentials)"]
    App --> B["App provides token<br/>(OAuth / env var)"]
    App --> C["BYOK<br/>(your own API keys)"]

    A --> Note1["User runs 'copilot' once<br/>to authenticate"]
    B --> Note2["Your app handles login<br/>and passes token"]
    C --> Note3["No GitHub auth needed<br/>Uses your model provider"]

    style App fill:#0d1117,stroke:#58a6ff,color:#c9d1d9
```

### Option A: user's signed-in credentials (simplest)

The user signs in once (for example, by running `copilot login` with the GitHub Copilot CLI), and your app uses the stored credentials. No extra code is needed. This is the default behavior.

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
// Default: uses signed-in user credentials
```

### Option B: token via environment variable

Ship your app with instructions to set a token, or set it programmatically:

```typescript
import { RuntimeConnection, CopilotClient } from "copilot-sdk-supercharged";

// Your application's own way of getting the user's token
declare function getUserToken(): string;

const client = new CopilotClient({
    mode: "coding-agent",
    github: { token: getUserToken() },  // Your app provides the token
});
```

### Option C: BYOK (no GitHub auth needed)

If you manage your own model provider keys, users don't need GitHub accounts at all:

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });

const session = await client.createSession({
    model: "gpt-5.4",
    github: { capi: { enabled: false } },
    inference: {
        defaultProvider: "byok", providers: [{ name: "byok",
            type: "openai",
            baseUrl: "https://api.openai.com/v1",
            apiKey: process.env.OPENAI_API_KEY,
        }],
    },
});
```

See the **[BYOK guide](BYOK)** for full details.

## Session management

Apps typically want named sessions so users can resume conversations:

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

// The project the user has open in your app
declare const projectName: string;

const client = new CopilotClient({ mode: "coding-agent" });

// Create a session tied to the user's project
const sessionId = `project-${projectName}`;
const session = await client.createSession({
    sessionId,
    model: "auto",
});

// User closes app...
// Later, resume where they left off
const resumed = await client.resumeSession(sessionId, {});
```

Session state persists at `~/.copilot/session-state/{sessionId}/`.

## When to move on

| Need | Next Guide |
|------|-----------|
| Users signing in with GitHub accounts | [GitHub OAuth](Setup-GitHub-OAuth) |
| Run on a server instead of user machines | [Backend Services](Setup-Backend-Services) |
| Use your own model keys | [BYOK](BYOK) |

## Next steps

* **[BYOK guide](BYOK)**: Use your own model provider keys
* **[Session Persistence](Session-Persistence)**: Advanced session management
* **[Getting Started tutorial](Getting-Started)**: Build a complete app
