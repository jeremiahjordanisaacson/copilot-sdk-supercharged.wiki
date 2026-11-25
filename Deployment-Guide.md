# Deployment Guide

## Choose a hosting model

| Model | How it works | Use it when |
|-------|--------------|-------------|
| In process (core SDK default) | The Node.js, Python, Go, and .NET SDKs load the native Copilot runtime into your application process | One application owns the runtime; you can ship the native runtime for each target platform |
| Child process | The SDK starts the runtime as a child process: `RuntimeConnection.forSpawnedStdio()` in the core SDKs, or by default in the 36 additional SDKs, which start the Copilot CLI | You need crash isolation or per-process settings |
| Runtime server | You run `copilot-runtime --server`, and clients attach with `RuntimeConnection.forTcp(host, port)` | Several application instances share one runtime, or the runtime runs in its own container |

In-process hosting isn't a sandbox: a native runtime crash can end your application. Whatever you choose, keep the SDK and runtime versions in step. v3.x uses SDK protocol 4 and needs Copilot CLI 1.0.113 or newer; the MCP secret store and extension approval APIs need 1.0.116 or newer.

## Docker

### Application image (in process)

The Node.js SDK installs its runtime through an optional `@microsoft/copilot-sdk-<platform>` package, so the image needs no separate CLI:

```dockerfile
FROM node:22-slim

WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .

EXPOSE 3000
CMD ["node", "server.js"]
```

- Don't omit optional dependencies (`--omit=optional`); the runtime package is one.
- The image's operating system, CPU architecture, and C library must match one of the runtime packages, for example `linux-x64`, `linux-arm64`, or `linuxmusl-x64` for Alpine.
- Use Node.js `^20.19.0` or `>=22.12.0`.
- Other core SDKs: the .NET SDK downloads the runtime for your build's RID, Python downloads it on first use (or ahead of time with `python -m copilot download-runtime --in-process`), and Go embeds it with its bundler tool. For the additional SDKs, install Copilot CLI 1.0.113 or newer in the image, or set `COPILOT_CLI_PATH`.

### Multi-stage build

```dockerfile
# Build stage
FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Runtime stage
FROM node:22-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

Installing production dependencies in the runtime stage, instead of copying `node_modules` across, makes npm pick the runtime package for the final image's platform.

### Docker Compose with a runtime server

Run the runtime as its own service and attach the API to it over TCP. Build the `copilot-runtime` image as described in [Backend Services](Setup-Backend-Services).

```yaml
services:
  copilot-runtime:
    image: copilot-runtime:latest
    command: ["--host", "0.0.0.0", "--port", "4321"] # the image entrypoint already passes --server
    environment:
      - COPILOT_GITHUB_TOKEN=${COPILOT_GITHUB_TOKEN}
      # Required for a non-loopback bind; the server refuses to start without it
      - COPILOT_CONNECTION_TOKEN=${COPILOT_CONNECTION_TOKEN}
    volumes:
      - session-data:/root/.copilot/session-state
    restart: unless-stopped

  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - COPILOT_RUNTIME_HOST=copilot-runtime
      - COPILOT_RUNTIME_PORT=4321
      # Passed to RuntimeConnection.forTcp as connectionToken
      - COPILOT_CONNECTION_TOKEN=${COPILOT_CONNECTION_TOKEN}
    depends_on:
      - copilot-runtime
    restart: unless-stopped
    healthcheck:
      # node:22-slim has no curl, so use Node's built-in fetch
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  session-data:
```

The API connects like this:

```typescript
import { CopilotClient, RuntimeConnection } from "copilot-sdk-supercharged";

const client = new CopilotClient({
    mode: "empty",
    runtime: RuntimeConnection.forTcp(
        process.env.COPILOT_RUNTIME_HOST ?? "localhost",
        Number(process.env.COPILOT_RUNTIME_PORT ?? "4321"),
        { connectionToken: process.env.COPILOT_CONNECTION_TOKEN },
    ),
});
```

An attached client doesn't own the runtime. The SDK rejects default authentication (`github.token`) and the telemetry exporter (`observability.telemetry`) on it, and `baseDirectory` and `sessionIdleTimeoutSeconds` exist only on SDK-owned connections. Configure those on the server instead (`COPILOT_GITHUB_TOKEN`, `COPILOT_HOME`, `--session-idle-timeout`, `--log-level`). Per-session options, including per-session GitHub tokens, still work.

## Kubernetes

An application that hosts the runtime in process:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: copilot-sdk-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: copilot-sdk-api
  template:
    metadata:
      labels:
        app: copilot-sdk-api
    spec:
      containers:
        - name: api
          image: your-registry/copilot-sdk-api:latest
          ports:
            - containerPort: 3000
          env:
            - name: COPILOT_GITHUB_TOKEN
              valueFrom:
                secretKeyRef:
                  name: copilot-secrets
                  key: github-token
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 30
```

The runtime shares the container's memory and CPU, so size the limits under a realistic load. Session state lives under `~/.copilot/session-state/`; mount a persistent volume there if sessions must survive restarts. To run runtime servers as their own Deployment behind a Service, see [Scaling](Setup-Scaling).

## Environment variables

| Variable | Purpose |
|----------|---------|
| `COPILOT_GITHUB_TOKEN` | GitHub token for Copilot. Checked first, then `GH_TOKEN`, then `GITHUB_TOKEN`. Not needed with BYOK, per-session tokens, or a signed-in user. |
| `GH_TOKEN`, `GITHUB_TOKEN` | Fallback token variables |
| `COPILOT_SDK_DEFAULT_CONNECTION` | Core SDKs: `inprocess` (default when unset) or `stdio`. An explicit `runtime` option wins. |
| `COPILOT_CLI_PATH` | Use a specific Copilot CLI or runtime instead of the bundled or downloaded one. The additional SDKs use it to find the CLI. |
| `COPILOT_HOME` | Runtime data directory, `~/.copilot` by default |
| `COPILOT_CONNECTION_TOKEN` | Shared secret that a runtime server requires when it binds to a non-loopback address |
| `COPILOT_SKIP_CLI_DOWNLOAD` | Python: set to `1` to turn off the automatic runtime download |
| `NODE_ENV` | Your application's runtime environment |

## Health checks

Report the runtime's version and protocol from a health endpoint:

```typescript
app.get("/health", async (_req, res) => {
    try {
        const status = await client.getStatus();
        res.json({ status: "ok", runtimeVersion: status.version, protocolVersion: status.protocolVersion });
    } catch {
        res.status(503).json({ status: "unhealthy" });
    }
});
```

`client.ping()` also works as a plain liveness check.

## Graceful shutdown

Stop the client before the process exits so the runtime can clean up and flush telemetry:

```typescript
process.on("SIGTERM", async () => {
    await client.stop(); // returns any cleanup errors
    process.exit(0);
});
```

`client.forceStop()` skips the graceful cleanup when `stop()` takes too long.

## Production checklist

- **Versions:** pin the SDK and the runtime together, and smoke test one session with a full model turn on every platform you ship.
- **Secrets:** keep tokens and keys in your platform's secret manager.
- **Session cleanup:** set an idle timeout, or periodically delete sessions older than your TTL.
- **Storage:** mount persistent storage for `~/.copilot/session-state/` when sessions must survive restarts.
- **Isolation:** for multi-user services, use `mode: "empty"` and per-session tokens. See [Multi-Tenant Architecture](Multi-Tenant-Architecture) and [Security](Security).

## Monitoring

See [OpenTelemetry](OpenTelemetry) for tracing. Key signals:

- Session creation rate and active session count
- Response latency (p50, p95, p99)
- Token usage per call (`assistant.usage` events) and AI Credits per session
- Error rate by `errorType` from `session.error` events
- Runtime health (`client.getStatus()`)
