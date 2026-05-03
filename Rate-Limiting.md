# Rate Limiting

## Understanding Limits

### GitHub Copilot Limits
- Rate limits are tied to your Copilot subscription tier
- Each prompt counts as a premium request
- See [GitHub Copilot Requests](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)

### BYOK Limits
- Limits depend on your LLM provider plan
- OpenAI: TPM (tokens per minute) and RPM (requests per minute)
- Azure: Regional quotas
- Anthropic: Rate limits per API key

## Client-Side Rate Limiting

### Token Bucket

```typescript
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
      await new Promise(r => setTimeout(r, waitMs));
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

const limiter = new TokenBucket(10, 2); // 10 burst, 2/sec sustained

async function rateLimitedSend(session, message) {
  await limiter.consume();
  return session.sendAndWait(message);
}
```

## Handling 429 Errors

```typescript
session.on("session.error", async (event) => {
  if (event.data.code === "rate_limited") {
    const retryAfter = event.data.retryAfter || 60;
    console.log(`Rate limited. Retrying in ${retryAfter}s`);
    await new Promise(r => setTimeout(r, retryAfter * 1000));
  }
});
```
