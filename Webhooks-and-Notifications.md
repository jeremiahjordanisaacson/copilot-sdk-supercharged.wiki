# Webhooks and Event Forwarding

## Forwarding Session Events

You can forward SDK events to external systems for logging, monitoring, or triggering workflows.

### To a Webhook URL

```typescript
session.on("*", async (event) => {
  await fetch("https://your-webhook.example.com/events", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      sessionId: session.getSessionId(),
      event: {
        type: event.type,
        id: event.id,
        timestamp: event.timestamp,
        data: event.data,
      }
    }),
  });
});
```

### To Slack

```typescript
session.on("assistant.message", async (event) => {
  await fetch(process.env.SLACK_WEBHOOK_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      text: `🤖 Copilot: ${event.data.content}`,
    }),
  });
});

session.on("session.error", async (event) => {
  await fetch(process.env.SLACK_WEBHOOK_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      text: `⚠️ Copilot Error: ${event.data.message}`,
    }),
  });
});
```

### To a Database (Audit Log)

```typescript
session.on("*", async (event) => {
  await db.insert("audit_log", {
    session_id: session.getSessionId(),
    event_type: event.type,
    event_id: event.id,
    timestamp: event.timestamp,
    agent_id: event.agentId,
    payload: JSON.stringify(event.data),
  });
});
```

## Sub-Agent Event Forwarding

Control whether sub-agent events bubble up to the parent session:

```typescript
const session = await client.createSession({
  includeSubAgentStreamingEvents: true, // Forward sub-agent deltas
});

session.on("assistant.message_delta", (event) => {
  if (event.agentId) {
    console.log(`[Sub-agent ${event.agentId}] ${event.data.content}`);
  } else {
    console.log(`[Main agent] ${event.data.content}`);
  }
});
```
