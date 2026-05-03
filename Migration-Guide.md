# Migration Guide

## Migrating from Official SDK to Supercharged

If you're already using the official `github/copilot-sdk`, migration is straightforward since Supercharged is a superset.

### Node.js

```diff
- npm install @github/copilot-sdk
+ npm install copilot-sdk-supercharged
```

```diff
- import { CopilotClient } from "@github/copilot-sdk";
+ import { CopilotClient } from "copilot-sdk-supercharged";
```

All APIs remain the same. No code changes needed beyond the import.

### Python

```diff
- pip install github-copilot-sdk
+ pip install copilot-sdk-supercharged
```

Import paths are identical — `from copilot import CopilotClient`.

### Go

The Go module path remains `github.com/github/copilot-sdk/go` since it's a fork. No changes needed.

### .NET

```diff
- dotnet add package GitHub.Copilot.SDK
+ dotnet add package CopilotSDK.Supercharged
```

Namespace remains `GitHub.Copilot`.

## Migrating Between Versions

### v1.x → v2.0

Breaking changes in v2.0:
- Session events now include envelope fields (`agentId`, `ephemeral`, `id`, `parentId`, `timestamp`)
- `SessionFs` replaces the old file operation API
- System message config uses `mode` field (`append`, `replace`, `customize`)
- Per-agent skills and tool visibility are new config options

### v2.0 → v2.1

Non-breaking additions:
- E2E test suites for all 36 additional SDKs
- SLSA build attestations on all publish workflows
- CLI bumped to 1.0.40

## Version Compatibility Matrix

| SDK Version | CLI Version | Protocol Version |
|-------------|-------------|-----------------|
| v2.1.x | 1.0.40 | 3 |
| v2.0.x | 1.0.39 | 3 |
| v1.0.x | 1.0.38 | 2 |
