> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# 시작하기

## 사전 요구사항

- GitHub Copilot 구독 (또는 BYOK 설정)
- 선호하는 언어의 런타임 설치

## 빠른 시작 (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("2+2는?");
console.log(reply.data.content);
await client.stop();
```
