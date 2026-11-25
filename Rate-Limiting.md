# Rate Limiting

## Where limits come from

### GitHub Copilot

- SDK usage is billed like the Copilot CLI: each prompt counts toward your premium request quota. See [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).
- Rate limits depend on your Copilot plan. The runtime reports them as session errors (see below).
- To check the remaining quota, call `account.getQuota`. The result's `quotaSnapshots` map is keyed by quota type, commonly `premium_interactions`, `chat`, and `completions`:

```typescript
await client.start();
const { quotaSnapshots } = await client.rpc.account.getQuota({});
const premium = quotaSnapshots["premium_interactions"];
if (premium) {
    // entitlementRequests is -1 for an unlimited entitlement
    console.log(`${premium.usedRequests}/${premium.entitlementRequests} used, resets ${premium.resetDate ?? "n/a"}`);
}
```

For per-call token counts (`assistant.usage` events) and session totals, see [Usage and billing metrics](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/usage-and-billing.md).

### BYOK

With [BYOK](BYOK), your provider's limits apply instead: requests and tokens per minute, deployment or regional quotas, and per-key limits, depending on the provider and plan. The provider's own error code arrives in `providerErrorCode` on the session error.

## Detecting rate limits

A rate limit arrives as a `session.error` event with `errorType: "rate_limit"`. The optional `errorCode` narrows it down; recognized values include `rate_limited`, `user_model_rate_limited`, `user_global_rate_limited`, `user_weekly_rate_limited`, and `integration_rate_limited`. Error codes are open strings, so handle unknown values too.

```typescript
session.on("session.error", (event) => {
    const { errorType, errorCode, statusCode, message } = event.data;
    if (errorType === "rate_limit") {
        console.warn(`Rate limited (${errorCode ?? "no code"}, HTTP ${statusCode ?? "n/a"}): ${message}`);
    }
});
```

When the error belongs to a `sendAndWait` call, the call rejects with an `Error` whose `data` property holds the same fields.

## Letting Copilot switch models

When a rate-limit error has `eligibleForAutoSwitch: true`, the runtime follows it with an `auto_mode_switch.requested` event. Register `interaction.onAutoModeSwitchRequest` to answer it. The request carries the `errorCode` and, when known, `retryAfterSeconds` until the limit resets:

```typescript
const session = await client.createSession({
    model: "gpt-5",
    interaction: {
        onAutoModeSwitchRequest: async ({ errorCode, retryAfterSeconds }) => {
            // Show the reason and let the user decide. askUser is your own UI.
            const choice = await askUser(
                `Rate limited (${errorCode}). The limit resets in ${retryAfterSeconds ?? "an unknown number of"} seconds. Switch models?`,
            );
            return choice ? "yes" : "no";
        },
    },
});
```

Return `"yes"` to switch models for this request, `"yes_always"` to switch now and keep using the replacement automatically, or `"no"` to stay on the current model. To retry the failed request itself with Auto, enroll the session with `interaction.autoModeRecovery: true`; see [Recover an active request with Auto](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/auto-mode-recovery.md).

## Per-session budgets

Cap a session's spending with an AI Credits soft limit. The value must be at least 30. Usage is checked after each model call returns, so one response can go over the cap before the runtime blocks the next call.

```typescript
const session = await client.createSession({
    model: "auto",
    execution: { limits: { maxAiCredits: 30 } },
});
```

The session emits `session.session_limits_changed` when the limit changes. To let users raise an exhausted limit, see [Session limits](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/features/session-limits.md).

## Client-side rate limiting

### Token bucket

Throttle your own traffic before it reaches the service:

```typescript
import type { CopilotSession } from "copilot-sdk-supercharged";

class TokenBucket {
    private tokens: number;
    private lastRefill: number;

    constructor(
        private maxTokens: number,
        private refillRate: number, // tokens per second
    ) {
        this.tokens = maxTokens;
        this.lastRefill = Date.now();
    }

    async consume(count = 1): Promise<void> {
        this.refill();
        if (this.tokens < count) {
            const waitMs = ((count - this.tokens) / this.refillRate) * 1000;
            await new Promise((r) => setTimeout(r, waitMs));
            this.refill();
        }
        this.tokens -= count;
    }

    private refill() {
        const now = Date.now();
        const elapsed = (now - this.lastRefill) / 1000;
        this.tokens = Math.min(this.maxTokens, this.tokens + elapsed * this.refillRate);
        this.lastRefill = now;
    }
}

const limiter = new TokenBucket(10, 2); // bursts of 10, 2 per second sustained

async function rateLimitedSend(session: CopilotSession, prompt: string) {
    await limiter.consume();
    return session.sendAndWait({ prompt });
}
```

### Retrying with backoff

Retry only rate-limit failures, and wait longer each time:

```typescript
async function sendWithBackoff(session: CopilotSession, prompt: string, maxRetries = 3) {
    for (let attempt = 0; ; attempt++) {
        try {
            return await session.sendAndWait({ prompt });
        } catch (error) {
            const data = (error as { data?: { errorType?: string } }).data;
            if (data?.errorType !== "rate_limit" || attempt >= maxRetries) throw error;
            await new Promise((r) => setTimeout(r, 2 ** attempt * 30_000));
        }
    }
}
```

A retry sends the prompt as a new message; the failed attempt stays in the session history. See [Error Handling](Error-Handling) for timeouts and other failures.
