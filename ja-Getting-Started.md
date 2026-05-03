> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# はじめに

## 前提条件

- GitHub Copilotサブスクリプション（またはBYOK設定）
- お好みの言語のランタイム

## クイックスタート（Node.js）

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("2+2は？");
console.log(reply.data.content);
await client.stop();
```

## 次のステップ

- 全40言語の[インストール](ja-Installation)を参照
- [ホーム](ja-Home)に戻る
