# Event Envelope Schema

Every session event from the Copilot runtime shares a common envelope around a typed `data` payload. The core SDKs and most additional SDKs expose the envelope as typed fields; SDKs that deliver events as JSON objects, maps, or dicts (for example Dart, Elixir, Clojure, and Tcl) pass the same fields through.

## Envelope fields

| Field | Type | Always present | Description |
|-------|------|----------------|-------------|
| `id` | string (UUID v4) | Yes | Unique event identifier, generated when the event is emitted |
| `timestamp` | string (ISO 8601) | Yes | When the event was created |
| `type` | string | Yes | Event type discriminator, such as `assistant.message` |
| `data` | object | Yes | Event-specific payload |
| `parentId` | string or null | Yes | ID of the most recent persisted event when this event was emitted; `null` if there was none yet |
| `agentId` | string | No | Sub-agent instance ID for events that come from a sub-agent; absent for the root agent and for session-level events |
| `ephemeral` | boolean | No | `true` for transient events that are streamed but not saved to the session log; absent or `false` for persisted events |

The core SDKs' generated types also include an optional `checkpoint` flag, which marks journal records that belong to a replay checkpoint rather than the original session history.

### Persisted and ephemeral events

- **Persisted** events are saved to the session event log on disk and replayed when you resume a session.
- **Ephemeral** events (deltas, progress updates, `session.idle`) are streamed in real time but not saved, so they are not replayed on resume.
- A persisted event's `parentId` points to the persisted event before it. An ephemeral event's `parentId` points to the most recent persisted event, and no event points to an ephemeral one, so walking the `parentId` chain visits only persisted events.

### Sub-agent attribution

Use the envelope's `agentId` to tell which sub-agent produced an event. Since v3.0.0, `assistant.message`, `assistant.message_delta`, `assistant.usage`, `tool.execution_start`, and `tool.execution_complete` no longer duplicate this in `data.parentToolCallId`. To find the task call that owns a sub-agent, match `subagent.started` events by their `data.toolCallId`.

## Common event types

The core SDKs generate a typed union of every event type the runtime can emit (for example the `SessionEvent` union in Node.js). These are the ones applications handle most often.

### Session
- `session.start`: session created
- `session.resume`: session resumed
- `session.idle`: the agent finished processing and is ready for the next message (ephemeral)
- `session.error`: an error occurred
- `session.title_changed`: the title was updated
- `session.compaction_start` / `session.compaction_complete`: context compaction
- `session.usage_info`: context window usage (ephemeral)
- `session.shutdown`: the session is shutting down

### Assistant
- `assistant.turn_start` / `assistant.turn_end`: a turn began or finished
- `assistant.intent`: what the agent plans to do (ephemeral)
- `assistant.message`: a complete response, which may include tool requests
- `assistant.message_delta`: a streaming response chunk (ephemeral; needs `events.streaming`)
- `assistant.reasoning` / `assistant.reasoning_delta`: reasoning content and its streaming chunks
- `assistant.usage`: token usage for a model call (ephemeral)

### Tools
- `tool.execution_start`: a tool call was announced (permission is checked afterward)
- `tool.shell_output`: append-only live shell output, identified by `toolCallId`, `stream`, and `sequence` (ephemeral; replaced `tool.execution_partial_result` in v3.0.0)
- `tool.execution_progress`: a progress update (ephemeral)
- `tool.execution_complete`: the tool finished, with `success` and an optional `result` or `error`
- `tool.user_requested`: the user requested a tool
- `external_tool.requested` / `external_tool.completed`: a tool call routed to your client

### Permissions and user input
- `permission.requested` / `permission.completed`: an approval was requested and resolved
- `user_input.requested` / `user_input.completed`: the agent asked the user a question (ask-user)
- `elicitation.requested` / `elicitation.completed`: a form-based UI request

### Other
- `user.message`: a user message was added
- `hook.start` / `hook.end`: hook lifecycle
- `subagent.started` / `subagent.completed` / `subagent.failed`: sub-agent lifecycle
- `command.execute` / `command.completed`: command lifecycle
- `mcp.oauth_required` / `mcp.oauth_completed`: MCP OAuth flow
- `session.mcp_servers_loaded` / `session.mcp_server_status_changed`: MCP server status

See [Streaming Events](Streaming-Events) and the [streaming events guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/streaming-events.md) for field-level details of each payload.

## Example

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "timestamp": "2026-11-24T00:00:00.000Z",
  "parentId": "0f9e8d7c-6b5a-4321-8765-43210fedcba9",
  "ephemeral": false,
  "type": "assistant.message",
  "data": {
    "messageId": "msg-uuid",
    "content": "The answer is 4."
  }
}
```

This event comes from the root agent, so it has no `agentId`.
