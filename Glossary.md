# Glossary

| Term | Definition |
|------|-----------|
| **Agent** | An AI assistant that can plan, reason, and invoke tools to complete tasks |
| **BYOK** | Bring Your Own Key — use your own LLM provider API keys |
| **CAPI** | Copilot API — the backend API that the CLI communicates with |
| **CLI** | Copilot CLI — the server process that SDKs communicate with via JSON-RPC |
| **Compaction** | Process of summarizing conversation history to fit within context window limits |
| **Context Window** | The maximum amount of text (tokens) a model can process in a single request |
| **Elicitation** | UI flow where the agent requests structured input from the user |
| **Envelope** | The outer JSON wrapper around session events containing metadata fields |
| **E2E** | End-to-end testing — tests that exercise the full SDK → CLI → API pipeline |
| **Hook** | Callback that intercepts and can modify agent behavior at specific points |
| **Idle Timeout** | Duration after which an inactive session is automatically destroyed |
| **JSON-RPC** | JSON Remote Procedure Call — the protocol used between SDK and CLI |
| **MCP** | Model Context Protocol — standard for connecting AI agents to external tools |
| **Replay Proxy** | Test harness component that serves recorded API responses for deterministic testing |
| **RPC** | Remote Procedure Call — a request/response communication pattern |
| **Session** | A conversational context with an agent, maintaining message history and state |
| **SessionFs** | Session-scoped virtual filesystem with read/write/stat operations |
| **Skill** | Pre-loaded content that provides domain knowledge to an agent |
| **SLSA** | Supply-chain Levels for Software Artifacts — framework for build provenance |
| **Snapshot** | YAML file capturing a complete API request/response exchange for testing |
| **Stdio** | Standard I/O — transport method where SDK communicates via CLI's stdin/stdout |
| **Sub-agent** | A secondary agent spawned by the main agent for delegated tasks |
| **Supercharged** | This fork — extends the official Copilot SDK from 4 to 40 languages |
| **TCP** | Transport method where SDK connects to CLI over a network socket |
| **Tool** | A function the agent can invoke, defined with a name, description, and JSON Schema |
| **Turn** | A single request/response cycle: user message → agent processing → response |
