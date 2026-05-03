# Troubleshooting

## Common Issues

### CLI not found

**Error:** `Could not find copilot CLI binary`

**Fix:** Ensure the CLI is installed and in your PATH:
```bash
which copilot  # or specify cliPath in client options
```

For Node.js/Python/.NET, the CLI is bundled. For other SDKs, install it manually or set the `COPILOT_CLI_PATH` env var.

### Authentication failed

**Error:** `Not authenticated` or `401`

**Fix:**
1. Run `copilot auth login` to authenticate
2. Or set `GITHUB_TOKEN` / `GH_TOKEN` / `COPILOT_GITHUB_TOKEN`
3. Or configure BYOK with your own API keys

### Session timeout

**Error:** Session disconnects unexpectedly

**Fix:** Configure idle timeout:
```typescript
const session = await client.createSession({
  idleTimeout: 300000, // 5 minutes
});
```

### Port conflict (TCP mode)

**Error:** `EADDRINUSE` or port already in use

**Fix:** Use port 0 (auto-assign) or specify a free port:
```typescript
const client = new CopilotClient({
  port: 0, // auto-assign
});
```

### TypeScript compilation errors

If you see `TS5107: Option 'moduleResolution=node10' is deprecated`, add to your tsconfig.json:
```json
{
  "compilerOptions": {
    "ignoreDeprecations": "6.0"
  }
}
```

### Go version mismatch

If you see `go.mod requires go >= 1.25.0`, update your Go installation:
```bash
go install golang.org/dl/go1.25.0@latest
```

## Getting Help

- [Open an issue](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues)
- Check [existing issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues?q=is%3Aissue)
- See the per-SDK README for language-specific troubleshooting
