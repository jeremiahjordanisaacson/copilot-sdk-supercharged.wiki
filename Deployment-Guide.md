# Deployment Guide

## Docker

### Basic Dockerfile

```dockerfile
FROM node:22-slim

WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .

# The CLI is bundled with the npm package
EXPOSE 3000
CMD ["node", "server.js"]
```

### Multi-stage Build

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
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY package*.json ./
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Docker Compose

```yaml
version: '3.8'
services:
  copilot-api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - GITHUB_TOKEN=${GITHUB_TOKEN}
      - NODE_ENV=production
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## Kubernetes

### Deployment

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
            - name: GITHUB_TOKEN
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

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_TOKEN` | GitHub personal access token | Yes (unless BYOK) |
| `COPILOT_CLI_PATH` | Custom path to CLI binary | No |
| `COPILOT_GITHUB_TOKEN` | Alternative token variable | No |
| `NODE_ENV` | Runtime environment | No |

## Health Checks

Implement a health endpoint that verifies the CLI is responsive:

```typescript
app.get("/health", async (req, res) => {
  try {
    const ping = await client.ping();
    res.json({ status: "ok", cli_version: ping.message });
  } catch {
    res.status(503).json({ status: "unhealthy" });
  }
});
```

## Monitoring

See [OpenTelemetry](OpenTelemetry) for instrumentation. Key metrics to track:

- Session creation rate
- Response latency (p50, p95, p99)
- Token usage per session
- Error rate by type
- Active session count
- CLI process health
