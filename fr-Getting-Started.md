> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# Demarrage Rapide

## Prerequis

- Un abonnement GitHub Copilot (ou configuration BYOK)
- Le runtime de votre langage prefere installe

## Demarrage Rapide (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("Combien font 2+2 ?");
console.log(reply.data.content);
await client.stop();
```

## Etapes Suivantes

- Voir [Installation](fr-Installation) pour les 40 langages
- Voir [Accueil](fr-Home) pour la page principale
