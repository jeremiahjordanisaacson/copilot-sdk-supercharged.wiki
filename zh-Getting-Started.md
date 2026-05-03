> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# 入门指南

## 前提条件

- GitHub Copilot订阅（或BYOK配置）
- 已安装您首选语言的运行时

## 快速开始（Node.js）

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("2+2等于几？");
console.log(reply.data.content);
await client.stop();
```

## 下一步

- 查看全部40种语言的[安装](zh-Installation)页面
- 返回[首页](zh-Home)
