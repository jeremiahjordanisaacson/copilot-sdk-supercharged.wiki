> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# Primi Passi

## Prerequisiti

- Un abbonamento a GitHub Copilot (o configurazione BYOK)
- Il runtime del linguaggio preferito installato

## Avvio Rapido (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("Quanto fa 2+2?");
console.log(reply.data.content);
await client.stop();
```
