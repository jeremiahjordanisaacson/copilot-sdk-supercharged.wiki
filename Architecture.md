# Architecture

## Overview

All 40 SDKs drive the Copilot agent runtime over **JSON-RPC 2.0** using **SDK protocol 4**. Protocol 4 needs Copilot CLI 1.0.113 or newer. How the runtime is hosted depends on the SDK family.

### Core SDKs (Node.js, Python, Go, .NET)

The core SDKs follow Microsoft Copilot SDK 2.0. By default they load the native Copilot runtime into your application's process and carry the same JSON-RPC messages over an in-memory connection through a C ABI, so no CLI process is started:

```
Your Application
       ↓
  SDK Client
       ↓ JSON-RPC (in memory, C ABI)
  Native Copilot runtime
       ↓
  Model provider (GitHub Copilot or BYOK)
```

The native library stays loaded for the life of your process. In-process hosting provides neither crash isolation nor a sandbox: a runtime crash can end your application. You can run the runtime outside your process instead:

- **Spawned child process:** select a spawned stdio or TCP connection (`RuntimeConnection.forSpawnedStdio()` or `RuntimeConnection.forSpawnedTcp()` in TypeScript; each core SDK has an equivalent). The SDK starts the runtime and manages its lifecycle. Use this when you need crash isolation or per-client process settings.
- **Standalone runtime server:** run `copilot-runtime --server` yourself and attach with `RuntimeConnection.forTcp(host, port)`. One runtime server can serve many SDK clients and sessions.
- **Environment override:** set `COPILOT_SDK_DEFAULT_CONNECTION=stdio` (or `inprocess`) to choose the default hosting mode when no connection is configured. An explicit connection wins.

See [Run the Copilot runtime in process](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/setup/in-process-runtime.md) for native packaging requirements.

### Additional SDKs (36 languages)

The additional SDKs start the Copilot CLI as a child process in server mode, or attach to an external CLI server over TCP:

```
Your Application
       ↓
  SDK Client (language-specific)
       ↓ JSON-RPC 2.0 over stdio or TCP
  Copilot CLI (server mode)
       ↓
  Model provider (GitHub Copilot or BYOK)
```

Messages use LSP-style `Content-Length` framing. These SDKs keep their flat options and convert them into the grouped protocol 4 `session.create` and `session.resume` payloads right before sending. In-process hosting is not the default in these SDKs.

## Core components

Every SDK implements these pieces, adapted to its language:

### 1. Client
- Hosts or connects to the runtime (in process, spawned, or attached over TCP)
- Checks the protocol version when it connects
- Creates, resumes, lists, and deletes sessions
- Routes tool calls, permission requests, user input, elicitation, and hooks to your callbacks
- Exposes ping, status, auth status, and model listing

### 2. Session
- Sends messages (`send`, or `sendAndWait` to block until the turn finishes)
- Delivers typed session events to subscribers
- Dispatches tool, permission, user input, and hook callbacks
- Disconnects (keeping data for resume) or aborts the current turn

### 3. Types
- Session events with a shared envelope (`id`, `timestamp`, `parentId`, `agentId`, `ephemeral`, `type`, `data`)
- RPC request and response types
- Tool definitions and results

### 4. Tools
- Register custom tools with JSON Schema parameters
- Handle invocations and return results
- Filter built-in tools with available and excluded tool lists

## Client modes

A client runs in one of two modes:

- **`coding-agent`:** CLI-like tools and defaults, including tools that can access the host filesystem. Best for single-user coding assistants. The core SDKs require you to choose a mode; the additional SDKs default to this one.
- **`empty`:** ambient tools and optional CLI behavior are off, and each session enables what it needs. Best for multi-user services and shared runtimes.

## Event envelope

Every session event has this shape:

```json
{
  "id": "uuid-v4",
  "timestamp": "2026-11-24T00:00:00.000Z",
  "parentId": "previous-persisted-event-uuid-or-null",
  "agentId": "present-only-for-sub-agent-events",
  "ephemeral": false,
  "type": "assistant.message",
  "data": { "content": "..." }
}
```

See [Event Envelope Schema](Event-Envelope-Schema).

## Session lifecycle

```
client.start()
  → client.createSession(options)
    → session.send(...) / session.sendAndWait(...)
    ← assistant.turn_start, assistant.message, tool.* events, ...
    ← assistant.turn_end, session.idle
  → session.disconnect()      (data stays on disk; resume with client.resumeSession)
client.stop()
```

See [Session Lifecycle](Session-Lifecycle).

## More detail

- [Architecture section of the README](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/README.md#architecture)
- [MULTI_LANGUAGE_SDKS.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/MULTI_LANGUAGE_SDKS.md): how the 36 additional SDKs were built
- [Getting Started Guide: connecting to a standalone runtime server](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md#connecting-to-a-standalone-runtime-server)
