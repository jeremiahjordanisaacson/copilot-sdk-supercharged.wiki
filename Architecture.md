# Architecture

## Overview

All 40 SDKs communicate with the Copilot CLI server via JSON-RPC 2.0:

```
Your Application
       ↓
  SDK Client (language-specific)
       ↓ JSON-RPC 2.0 over stdio or TCP
  Copilot CLI Server
       ↓
  LLM Provider (GitHub / BYOK)
```

## Core Components

Every SDK implements these components, adapted to each language's idioms:

### 1. Client
- Spawns and manages the Copilot CLI process
- Handles JSON-RPC transport (stdio or TCP)
- Manages client lifecycle (start/stop)

### 2. Session
- Creates and manages conversational sessions
- Sends messages and receives streaming events
- Handles session lifecycle (create/resume/destroy)

### 3. Types
- Session events with typed envelope fields (`agentId`, `ephemeral`, `id`, `parentId`, `timestamp`)
- RPC request/response types
- Tool definitions and results

### 4. Tools
- Register custom tools the agent can invoke
- Define tool schemas (JSON Schema parameters)
- Handle tool invocations and return results

## Event Envelope

Every session event has this structure:

```json
{
  "agentId": "optional-sub-agent-id",
  "ephemeral": false,
  "id": "uuid-v4",
  "parentId": "previous-event-uuid-or-null",
  "timestamp": "2024-01-01T00:00:00Z",
  "type": "assistant.message",
  "data": { ... payload ... }
}
```

See [Event Envelope Schema](Event-Envelope-Schema) for details.

## Session Lifecycle

```
Client.start()
  → Client.createSession(config)
    → Session.send(message)
    ← Session events (streaming)
    ← Session.idle
  → Session.destroy()
Client.stop()
```

See [Session Lifecycle](Session-Lifecycle) for details.
