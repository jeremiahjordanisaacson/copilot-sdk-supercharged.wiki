# FAQ

## Do I need a GitHub Copilot subscription?

Yes, **unless you are using BYOK** (Bring Your Own Key). With BYOK, you can use the SDK without GitHub authentication. For standard usage, refer to [GitHub Copilot pricing](https://github.com/features/copilot#pricing) which includes a free tier.

## How does billing work?

Each prompt counts toward your premium request quota. See [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

## Do I need to install the Copilot CLI separately?

**No** — for Node.js, Python, and .NET SDKs, the CLI is bundled automatically. For Go SDK and the 36 additional language SDKs, the CLI needs to be available in your PATH or specified via `cliPath`.

## What tools are enabled by default?

All first-party tools are enabled (equivalent to `--allow-all`), including file system operations, Git operations, and web requests. You can customize tool availability via SDK options.

## Can I use custom agents, skills, or tools?

Yes. All 40 SDKs support defining custom tools with JSON Schema parameters. Skills and custom agents can be configured per-session.

## What models are supported?

The SDK supports all models available through your Copilot subscription, plus any models configured via BYOK. Use `client.listModels()` to see available models.

## How do I report issues?

Open an issue at [github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).

## What's the relationship to the official SDK?

This is a **community fork** of [github/copilot-sdk](https://github.com/github/copilot-sdk) that extends it from 4 languages to 40. We sync upstream changes regularly and port new features to all additional SDKs.
