> [English](Home) | [Espanol](es-Home) | [Francais](fr-Home) | [Deutsch](de-Home) | [Portugues](pt-Home) | [Japanese](ja-Home) | [Chinese](zh-Home) | [Korean](ko-Home) | [Italiano](it-Home) | [Hindi](hi-Home)

# शुरू करें

## पूर्वापेक्षाएं

- GitHub Copilot सदस्यता (या BYOK कॉन्फ़िगरेशन)
- आपकी पसंदीदा भाषा का रनटाइम इंस्टॉल होना चाहिए

## त्वरित शुरुआत (Node.js)

```bash
npm install copilot-sdk-supercharged
```

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("2+2 कितना है?");
console.log(reply.data.content);
await client.stop();
```
