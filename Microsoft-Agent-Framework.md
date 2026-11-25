# Microsoft Agent Framework Integration

The [Microsoft Agent Framework](https://devblogs.microsoft.com/semantic-kernel/build-ai-agents-with-github-copilot-sdk-and-microsoft-agent-framework/) (MAF) composes multi-agent workflows across providers such as Azure OpenAI and Anthropic.

## Overview

The Microsoft Agent Framework is the unified successor to Semantic Kernel and AutoGen. It provides a standard interface for building, orchestrating, and deploying AI agents.

| Concept | Description |
|---------|-------------|
| **Microsoft Agent Framework** | Open-source framework for single- and multi-agent orchestration in .NET and Python |
| **Agent provider** | A backend that powers an agent (Copilot, Azure OpenAI, Anthropic, etc.) |
| **Orchestrator** | A MAF component that coordinates agents in sequential, concurrent, or handoff workflows |
| **A2A protocol** | Agent-to-Agent communication standard supported by the framework |

> [!WARNING]
> **Microsoft Copilot SDK 2.0 (v3.0.0 and later):** The .NET and Python MAF adapters are not yet compatible with Microsoft Copilot SDK 2.0. `Microsoft.Agents.AI.GitHub.Copilot` depends on `GitHub.Copilot.SDK`, and `agent-framework-github-copilot` requires `github-copilot-sdk<2.0`.
>
> Do not install these adapters alongside v3.0.0 or later of this SDK. The .NET adapter requires the old SDK types; the Python distributions share the `copilot` import and install overlapping files. MAF installation and usage examples are unavailable until compatible adapters are published. The examples below use the standalone SDK, not MAF.

## Prerequisites

Before you begin, ensure you have:

* A working [Copilot SDK setup](Getting-Started) in your language of choice
* A GitHub Copilot subscription (Individual, Business, or Enterprise)
* The Copilot runtime: the core SDKs (Node.js, Python, Go, .NET) bundle or download it for you (see [Default Setup (Bundled CLI)](Setup-Bundled-CLI)), and the additional SDKs, including Java, need Copilot CLI 1.0.113 or newer

## Installation

Install the standalone Copilot SDK using the [getting started guide](Getting-Started). For the Java examples below:

<details>
<summary><strong>Java</strong></summary>

> **Note:** The Java SDK does not have a dedicated MAF integration package. Use the standard Copilot SDK directly: it provides tool calling, streaming, and custom agents out of the box. The Java SDK starts the Copilot CLI as a child process, so install Copilot CLI 1.0.113 or newer (or set `COPILOT_CLI_PATH`). See the [Java SDK README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/tree/main/java).

```xml
<!-- Maven -->
<dependency>
    <groupId>io.github.jeremiahjordanisaacson</groupId>
    <artifactId>copilot-sdk-supercharged</artifactId>
    <version>3.1.0</version>
</dependency>
```

</details>

## Basic usage

Use the Copilot SDK client directly to create a session and send a prompt:

<details>
<summary><strong>Java</strong></summary>

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types;

var client = new CopilotClient();
client.start();

CopilotSession session = client.createSession(new SessionConfig().model("auto"));

Types.SessionEvent response = session.sendAndWait(
        new MessageOptions("Explain how dependency injection works in Spring Boot"));
if (response != null) {
    System.out.println(response.data.get("content"));
}

client.stop();
```

</details>

## Adding custom tools

Extend your Copilot agent with custom function tools using the standalone SDK:

<details open>
<summary><strong>Node.js / TypeScript (standalone SDK)</strong></summary>

```typescript
import { CopilotClient, defineTool } from "copilot-sdk-supercharged";

const getWeather = defineTool("GetWeather", {
    description: "Get the current weather for a given location.",
    parameters: {
        type: "object",
        properties: {
            location: { type: "string", description: "City name" },
        },
        required: ["location"],
    },
    handler: async ({ location }: { location: string }) =>
        `The weather in ${location} is sunny, 25°C.`,
});

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "auto",
    tools: {
        definitions: [getWeather],
    },
    permissions: {
        onRequest: async () => ({ kind: "approve-once" }),
    },
});

await session.sendAndWait({ prompt: "What's the weather like in Seattle?" });
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.DefineTool;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types;
import java.util.List;
import java.util.Map;

Types.Tool getWeather = DefineTool.create("GetWeather")
        .description("Get the current weather for a given location.")
        .parameters(Map.of(
                "type", "object",
                "properties", Map.of(
                        "location", Map.of("type", "string", "description", "City name")),
                "required", List.of("location")))
        .handler((args, invocation) -> {
            @SuppressWarnings("unchecked")
            Map<String, Object> arguments = (Map<String, Object>) args;
            return "The weather in " + arguments.get("location") + " is sunny, 25°C.";
        })
        .build();

var client = new CopilotClient();
client.start();
try {
    CopilotSession session = client.createSession(new SessionConfig()
            .model("auto")
            .tools(List.of(getWeather))
            .onPermissionRequest((request, sessionId) -> new Types.PermissionRequestResult("approve-once")));

    session.sendAndWait(new MessageOptions("What's the weather like in Seattle?"));
} finally {
    client.stop();
}
```

</details>

## Multi-agent workflows

The standalone SDK can coordinate sessions sequentially or concurrently without MAF.

### Sequential workflow

Run agents one after another, passing output from one to the next:

<details>
<summary><strong>Java</strong></summary>

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types;

// Java uses the standard SDK directly; no MAF orchestrator needed
var client = new CopilotClient();
client.start();

// Step 1: Code review session
CopilotSession reviewer = client.createSession(new SessionConfig().model("auto"));
Types.SessionEvent review = reviewer.sendAndWait(new MessageOptions(
        "Review this PR for bugs, security issues, and best practices: added retry logic to the HTTP client"));

// Step 2: Documentation session using review output
CopilotSession documentor = client.createSession(new SessionConfig().model("auto"));
Types.SessionEvent docs = documentor.sendAndWait(new MessageOptions(
        "Write documentation for these changes: " + review.data.get("content")));
System.out.println(docs.data.get("content"));

client.stop();
```

</details>

### Concurrent workflow

Run multiple agents in parallel and aggregate their results:

<details>
<summary><strong>Java</strong></summary>

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;

public class ConcurrentReview {
    // sendAndWait blocks, so run each session's turn on its own thread
    static CompletableFuture<Types.SessionEvent> ask(CopilotSession session, String prompt) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                return session.sendAndWait(new MessageOptions(prompt));
            } catch (Exception e) {
                throw new CompletionException(e);
            }
        });
    }

    public static void main(String[] args) throws Exception {
        var client = new CopilotClient();
        client.start();

        CopilotSession securitySession = client.createSession(new SessionConfig().model("auto"));
        CopilotSession perfSession = client.createSession(new SessionConfig().model("auto"));

        // Run both reviews concurrently
        var securityFuture = ask(securitySession, "Focus on security vulnerabilities in this database query module");
        var perfFuture = ask(perfSession, "Focus on performance bottlenecks in this database query module");
        CompletableFuture.allOf(securityFuture, perfFuture).join();

        System.out.println("Security: " + securityFuture.join().data.get("content"));
        System.out.println("Performance: " + perfFuture.join().data.get("content"));

        client.stop();
    }
}
```

</details>

## Streaming responses

When building interactive applications, stream agent responses directly through the Copilot SDK to show real-time output:

<details open>
<summary><strong>Node.js / TypeScript (standalone SDK)</strong></summary>

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "auto",
    events: {
        streaming: true,
    },
    permissions: {
        onRequest: async () => ({ kind: "approve-once" }),
    },
});

session.on("assistant.message_delta", (event) => {
    process.stdout.write(event.data.deltaContent ?? "");
});

await session.sendAndWait({ prompt: "Write a quicksort implementation in TypeScript" });
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;

var client = new CopilotClient();
client.start();

CopilotSession session = client.createSession(new SessionConfig()
        .model("auto")
        .streaming(true));

session.on("assistant.message_delta", event -> {
    Object delta = event.data.get("deltaContent");
    if (delta != null) {
        System.out.print(delta);
    }
});

session.sendAndWait(new MessageOptions("Write a quicksort implementation in Java"));
System.out.println();

client.stop();
```

</details>

## Configuration reference

For standalone SDK client and session configuration, see the [getting started guide](Getting-Started).

## Best practices

### Choose the right level of integration

Until compatible MAF adapters are available, use the standalone SDK directly:

```typescript
// Standalone SDK: full control, simpler setup
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({
    model: "auto",
    permissions: {
        onRequest: async () => ({ kind: "approve-once" }),
    },
});
const response = await session.sendAndWait({ prompt: "Explain this code" });
```

### Keep agents focused

When building multi-agent workflows, give each agent a specific role with clear instructions. Avoid overlapping responsibilities:

```typescript
// ❌ Too vague: overlapping roles
const vagueAgents = [
    { instructions: "Help with code" },
    { instructions: "Assist with programming" },
];

// ✅ Focused: clear separation of concerns
const focusedAgents = [
    { instructions: "Review code for security vulnerabilities. Flag SQL injection, XSS, and auth issues." },
    { instructions: "Optimize code performance. Focus on algorithmic complexity and memory usage." },
];
```

## See also

* [Getting Started](Getting-Started): initial Copilot SDK setup
* [Custom Agents](Custom-Agents): define specialized sub-agents within the SDK
* [Custom Skills](Skills): reusable prompt modules
* [Microsoft Agent Framework documentation](https://learn.microsoft.com/en-us/agent-framework/agents/providers/github-copilot): official MAF docs for the legacy Copilot adapter
* [Blog: Build AI Agents with GitHub Copilot SDK and Microsoft Agent Framework](https://devblogs.microsoft.com/semantic-kernel/build-ai-agents-with-github-copilot-sdk-and-microsoft-agent-framework/)
