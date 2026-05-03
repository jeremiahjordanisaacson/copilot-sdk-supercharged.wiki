# Security

## Supply Chain Security

### Build Attestations
All packages published from this repository include [SLSA build provenance](https://slsa.dev/) attestations. These cryptographically prove that packages were built by our GitHub Actions CI pipeline and haven't been tampered with.

Verify attestations:
```bash
gh attestation verify copilot-sdk-supercharged-2.1.2.tgz \
  --repo jeremiahjordanisaacson/copilot-sdk-supercharged
```

### Dependency Scanning
- **Dependabot** monitors all dependencies for known vulnerabilities
- **CodeQL** scans the codebase for security issues across 7 languages
- **Secret scanning** prevents accidental credential exposure

## Authentication Security

### Token Handling
- Never hardcode tokens in source code
- Use environment variables: `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN`
- For BYOK, store API keys in secure vault services

### Per-Session Isolation
Each session has its own authentication context. Use per-session tokens for multi-tenant apps:

```typescript
const session = await client.createSession({
  authToken: userToken, // Scoped to this user
});
```

### Permission Model
The SDK operates with `--allow-all` by default. Restrict tools in production:

```typescript
const session = await client.createSession({
  excludedTools: ["shell", "webFetch"], // Restrict dangerous tools
});
```

## Reporting Vulnerabilities

See [SECURITY.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/SECURITY.md) for our security policy and how to report vulnerabilities responsibly.
