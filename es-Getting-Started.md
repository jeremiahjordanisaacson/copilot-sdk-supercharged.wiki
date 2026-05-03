> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# Primeros Pasos

## Requisitos Previos

- Una suscripcion a GitHub Copilot (o configuracion BYOK)
- El runtime de tu lenguaje preferido instalado

## Inicio Rapido (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("Cuanto es 2+2?");
console.log(reply.data.content);
await client.stop();
```

## Inicio Rapido (Python)

```bash
pip install copilot-sdk-supercharged
```

```python
import asyncio
from copilot import CopilotClient

async def main():
    async with CopilotClient() as client:
        async with await client.create_session(model="gpt-5") as session:
            result = await session.send_and_wait("Cuanto es 2+2?")
            print(result.data["content"])

asyncio.run(main())
```

## Siguientes Pasos

- Ver [Instalacion](es-Installation) para los 40 lenguajes
- Ver [Inicio](es-Home) para la pagina principal
