# Contributing

## Getting Started

1. Fork the repository
2. Clone your fork
3. Install dependencies: `just install`
4. Create a branch for your changes

## Development Workflow

### Install All Dependencies
```bash
just install
```

### Format Code
```bash
just format
```

### Lint
```bash
just lint
```

### Run Tests
```bash
just test
```

### Per-Language Commands

See the [copilot-instructions.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/.github/copilot-instructions.md) for per-language build/test commands.

## SDK Architecture Rules

When adding or modifying SDK code:

1. **Follow the JSON-RPC pattern** — All SDKs communicate via JSON-RPC 2.0 over stdio or TCP
2. **Match the core API surface** — Every SDK should expose Client, Session, and Types
3. **Include envelope fields** — All `SessionEvent` types must include `agentId`, `ephemeral`, `id`, `parentId`, `timestamp`
4. **Add E2E tests** — Every SDK must have 20+ E2E tests covering the standard test cases
5. **Use language idioms** — Adapt the API to each language's conventions

## Pull Request Guidelines

- Keep PRs focused on a single change
- Run `just lint` and `just test` before submitting
- Update documentation if behavior changes
- Add tests for new features

## Reporting Issues

Open an issue at [github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues)
