# Event Envelope Schema

Every session event from the Copilot CLI includes envelope metadata fields alongside the typed `data` payload.

## Envelope Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string (UUID v4) | ✅ | Unique event identifier |
| `timestamp` | string (ISO 8601) | ✅ | When the event was created |
| `type` | string | ✅ | Event type discriminator |
| `data` | object | ✅ | Typed event payload |
| `parentId` | string (UUID) \| null | ✅ | ID of preceding event (null for first) |
| `agentId` | string \| null | ❌ | Sub-agent identifier (absent for root agent) |
| `ephemeral` | boolean | ❌ | When true, event is transient |

## Event Types

### Session Events
- `session.start` — Session created
- `session.resume` — Session resumed
- `session.idle` — Agent finished processing
- `session.error` — Error occurred
- `session.title_changed` — Title updated
- `session.compaction_start` / `session.compaction_complete` — Context compaction
- `session.shutdown` — Session shutting down

### Assistant Events
- `assistant.turn_start` — Agent begins processing
- `assistant.message` — Complete message
- `assistant.message_start` — Message stream begins
- `assistant.message_delta` — Streaming chunk
- `assistant.reasoning` — Reasoning content
- `assistant.reasoning_delta` — Reasoning stream chunk
- `assistant.turn_end` — Agent finished turn
- `assistant.usage` — Token usage info

### Tool Events
- `tool.execution_start` — Tool invocation begins
- `tool.execution_complete` — Tool finished
- `tool.execution_progress` — Progress update
- `tool.user_requested` — User-requested tool

### Permission Events
- `permission.requested` — Permission needed
- `permission.completed` — Permission resolved

### Other Events
- `user.message` — User sent a message
- `hook.start` / `hook.end` — Hook lifecycle
- `subagent.started` / `subagent.completed` — Sub-agent lifecycle
- `command.execute` / `command.completed` — Command lifecycle
- `elicitation.requested` / `elicitation.completed` — UI elicitation

## Example

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "timestamp": "2026-05-03T00:00:00.000Z",
  "parentId": "previous-event-uuid",
  "agentId": null,
  "ephemeral": false,
  "type": "assistant.message",
  "data": {
    "content": "The answer is 4.",
    "role": "assistant",
    "messageId": "msg-uuid"
  }
}
```
