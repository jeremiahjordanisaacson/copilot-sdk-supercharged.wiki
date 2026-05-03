> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# Erste Schritte

## Voraussetzungen

- Ein GitHub Copilot Abonnement (oder BYOK-Konfiguration)
- Die Laufzeitumgebung Ihrer bevorzugten Sprache

## Schnellstart (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("Was ist 2+2?");
console.log(reply.data.content);
await client.stop();
```

## Naechste Schritte

- Siehe [Installation](de-Installation) fuer alle 40 Sprachen
