# Multi-Tenant Architecture

## Overview

When building SaaS applications with the Copilot SDK, you need to isolate users from each other while efficiently managing resources.

## Per-User Session Isolation

Each user gets their own session with scoped authentication:

```typescript
async function createUserSession(userId: string, userToken: string) {
  return await client.createSession({
    model: "gpt-5",
    authToken: userToken,
    workingDirectory: `/workspace/${userId}`,
    systemMessage: {
      mode: "append",
      content: `You are assisting user ${userId}.`
    },
    excludedTools: ["shell"], // Restrict dangerous tools
  });
}
```

## Architecture Patterns

### Shared Client, Per-User Sessions

Best for small-medium deployments:

```
┌─────────────────────────┐
│      Your API Server     │
│                          │
│  ┌──────────────────┐   │
│  │  CopilotClient   │   │   (one CLI process)
│  │  (shared)         │   │
│  └──────┬───────────┘   │
│         ├── Session (User A, token A)
│         ├── Session (User B, token B)
│         └── Session (User C, token C)
└─────────────────────────┘
```

### Per-User Clients

Best for strict isolation or heavy usage:

```
┌─────────────────────────┐
│      Your API Server     │
│                          │
│  ┌─────────┐ Session A  │
│  │ Client A │────────── │   (CLI process per user)
│  └─────────┘            │
│  ┌─────────┐ Session B  │
│  │ Client B │────────── │
│  └─────────┘            │
│  ┌─────────┐ Session C  │
│  │ Client C │────────── │
│  └─────────┘            │
└─────────────────────────┘
```

### Pooled Clients

Best for high-throughput:

```typescript
class ClientPool {
  private pool: CopilotClient[] = [];
  private inUse = new Set<CopilotClient>();
  private readonly maxSize: number;

  constructor(maxSize = 10) {
    this.maxSize = maxSize;
  }

  async acquire(): Promise<CopilotClient> {
    // Return idle client from pool
    const idle = this.pool.find(c => !this.inUse.has(c));
    if (idle) {
      this.inUse.add(idle);
      return idle;
    }
    // Create new client if under limit
    if (this.pool.length < this.maxSize) {
      const client = new CopilotClient();
      await client.start();
      this.pool.push(client);
      this.inUse.add(client);
      return client;
    }
    // Wait for one to become available
    return new Promise((resolve) => {
      const interval = setInterval(() => {
        const freed = this.pool.find(c => !this.inUse.has(c));
        if (freed) {
          clearInterval(interval);
          this.inUse.add(freed);
          resolve(freed);
        }
      }, 100);
    });
  }

  release(client: CopilotClient) {
    this.inUse.delete(client);
  }
}
```

## Security Considerations

- **Always use per-session auth tokens** — never share tokens across users
- **Set working directories per user** — prevent file system access across tenants
- **Restrict tool access** — use `excludedTools` to limit what agents can do
- **Set idle timeouts** — prevent abandoned sessions from consuming resources
- **Log session IDs** — for audit trails and debugging
