# Contributing

Thanks for helping. This page summarizes the workflow; [CONTRIBUTING.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CONTRIBUTING.md) is the full guide. By participating you agree to the [Code of Conduct](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CODE_OF_CONDUCT.md).

## Before you start

- **Discuss feature work first.** Features have to stay in sync across all 40 SDKs, so open an issue and agree on the change before you write code. Pull requests for features that weren't discussed are unlikely to be accepted.
- **Link every pull request to an issue** that describes the bug or the agreed feature.
- **Welcome:** bug fixes with clear reproduction steps, documentation fixes, changes that make an SDK more idiomatic for its language, and bug reports.
- **Not wanted without prior agreement:** new features or UX changes, refactors or architectural changes, and integrations with external tools or services.
- **Want another language?** Open an issue to request it.

## Set up

1. Fork the repository and clone your fork.
2. Install the shared test dependencies from the repository root:

   ```bash
   # Node SDK dependencies, including the pinned Copilot CLI 1.0.113 used by the tests
   cd nodejs && npm install --ignore-scripts && cd ..
   # The replay proxy that the E2E suites share
   cd test/harness && npm install --ignore-scripts && cd ../..
   ```

3. Install the toolchain for the SDK you're changing. CONTRIBUTING.md lists the prerequisites per language. For the core SDKs, use Node.js `^20.19.0` or `>=22.12.0`, Python 3.11 or newer with [uv](https://github.com/astral-sh/uv), the Go version in `go/go.mod` (currently 1.26), and the .NET 10 SDK.
4. Create a branch for your change: `git checkout -b my-branch-name`.

The repository has no `justfile`, so run each SDK's commands from its own directory.

## Build and test

The [Testing Guide](Testing-Guide) has the commands for all 40 SDKs, the E2E harness, and the snapshot workflow. In short:

```bash
# Core SDKs, as CI runs them (run each line from the repository root)
cd nodejs && npm run typecheck && npm run build
cd python && uv sync --all-extras --dev && uv run ruff check && uv run pytest --ignore=e2e
cd go && go vet -unsafeptr=false ./... && go test $(go list ./... | grep -v /internal/e2e)
cd dotnet && dotnet test test/Microsoft.Copilot.SDK.Test.csproj --filter "FullyQualifiedName!~.E2E."

# Additional SDKs, for example
cd ruby && bundle exec rake test
cd rust && cargo test
```

## SDK rules

1. **Feature parity.** Every feature in the core SDKs must exist in all 40 SDKs. If a language can't support a feature, explain why in that SDK's README instead of skipping it silently. Never document a feature that the code doesn't implement.
2. **Run the parity gate.** `node scripts/verify-sdk-coverage.mjs` checks each of the 36 additional SDKs for 13 required RPC methods, 87 features, and SDK protocol 4. The "CI: SDK Feature Parity" workflow runs it on every pull request and push to main, so a gap fails CI. Run it locally before you open a pull request that touches an additional SDK to catch gaps early.
3. **Speak SDK protocol 4.** Each additional SDK declares protocol version 4 (from `sdk-protocol-version.json`) and translates its options into the grouped protocol 4 payload. Keep both in place when you change an SDK.
4. **Keep versions in sync.** `bash scripts/verify-version-sync.sh` compares every manifest with the version in `python/pyproject.toml`; CI runs it when a manifest changes.
5. **Keep the event envelope.** Session events carry `id`, `timestamp`, `parentId`, `type`, and `data`, plus the optional `agentId` and `ephemeral`. See [Event Envelope Schema](Event-Envelope-Schema).
6. **Add tests.** For an additional SDK, add E2E coverage that uses the shared replay proxy and the snapshots in `test/snapshots/`.
7. **Update the SDK's README** with the new behavior, examples, and version notes in the same pull request.
8. **Use language idioms.** Adapt the API to each language's conventions.

The four core SDKs carry upstream's Microsoft Copilot SDK 2.0 code and move with upstream syncs. Java and Rust are maintained in this fork; use their READMEs for their APIs.

## Pull request guidelines

- Keep each pull request focused on one change.
- Run the build, lint, and tests for every SDK you touched, plus the parity gate for additional SDKs.
- Update documentation when behavior changes, and add tests for new behavior.
- Don't add `Co-authored-by: Copilot` trailers to commits (see [copilot-instructions.md](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/.github/copilot-instructions.md)).
- Write a clear commit message.

## Reporting issues

Open an issue at [github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues). Report security vulnerabilities privately instead; see [Security](Security).
