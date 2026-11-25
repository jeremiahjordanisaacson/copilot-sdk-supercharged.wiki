# Webhooks and Event Forwarding

## Forwarding session events

Forward SDK events to external systems for logging, monitoring, or triggering workflows. `session.on(handler)` with a single function subscribes to every event, and `session.on("event.type", handler)` subscribes to one type. Each returns an unsubscribe function.

Event handlers should return quickly. Queue slow network calls instead of making one per event, and skip the high-volume ephemeral events (such as `assistant.message_delta`) unless you need them.

### To a webhook URL

```typescript
session.on(async (event) => {
    if (event.ephemeral) return; // skip streaming deltas and other transient events

    await fetch("https://your-webhook.example.com/events", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
            sessionId: session.sessionId,
            event: {
                type: event.type,
                id: event.id,
                timestamp: event.timestamp,
                data: event.data,
            },
        }),
    });
});
```

### To Slack

```typescript
const slackWebhookUrl = process.env.SLACK_WEBHOOK_URL!;

session.on("assistant.message", async (event) => {
    await fetch(slackWebhookUrl, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ text: `Copilot: ${event.data.content}` }),
    });
});

session.on("session.error", async (event) => {
    await fetch(slackWebhookUrl, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ text: `Copilot error (${event.data.errorType}): ${event.data.message}` }),
    });
});
```

### To a database (audit log)

```typescript
session.on(async (event) => {
    if (event.ephemeral) return; // only events that are also saved in the session log

    await db.insert("audit_log", {
        session_id: session.sessionId,
        event_type: event.type,
        event_id: event.id,
        parent_id: event.parentId,
        timestamp: event.timestamp,
        agent_id: event.agentId ?? null,
        payload: JSON.stringify(event.data),
    });
});
```

Event payloads can contain prompts, file contents, and tool output. Redact them before they leave your environment if they may hold sensitive data. See [Event Envelope Schema](Event-Envelope-Schema) for the envelope fields.

## Sub-agent events

Events from sub-agents carry an `agentId`; events from the main agent don't. `events.includeSubAgentStreamingEvents` defaults to `true`, but it doesn't turn streaming on, so set `events.streaming` as well:

```typescript
const session = await client.createSession({
    model: "auto",
    events: {
        streaming: true,
        includeSubAgentStreamingEvents: true, // the default; set false to drop sub-agent deltas
    },
});

session.on("assistant.message_delta", (event) => {
    if (event.agentId) {
        console.log(`[Sub-agent ${event.agentId}] ${event.data.deltaContent}`);
    } else {
        console.log(`[Main agent] ${event.data.deltaContent}`);
    }
});
```

## Session lifecycle notifications

To hear about sessions across the whole client, subscribe to lifecycle events. The types are `session.created`, `session.deleted`, `session.updated`, `session.foreground`, and `session.background`:

```typescript
const unsubscribe = client.onLifecycle((event) => {
    console.log(`${event.type}: ${event.sessionId}`);
});
```

## Reacting before something happens

Event subscriptions only observe. To block or change behavior, for example to deny a tool call and notify someone, use [Hooks](Hooks) or a permission handler (see [Security](Security)).
