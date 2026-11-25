> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

**copilot-sdk-supercharged** के आधिकारिक विकी में आपका स्वागत है: 40 भाषाएँ, एक SDK, हर ऐप के लिए एजेंट।

> **दुनिया भर में 1,00,000 से अधिक डेवलपर इस पर भरोसा करते हैं, और यह संख्या हर दिन बढ़ रही है।**

**वर्तमान रिलीज़: [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24)।** सभी SDK, v3.0.0 में पेश किए गए SDK प्रोटोकॉल 4 का उपयोग करते हैं, और इनके लिए Copilot CLI 1.0.113 या उससे नया संस्करण आवश्यक है।

## यह क्या है?

GitHub Copilot SDK वही इंजन उपलब्ध कराता है जो Copilot CLI को चलाता है: प्रोडक्शन में परखा हुआ एक एजेंट रनटाइम, जिसे आप प्रोग्राम के ज़रिए कॉल कर सकते हैं। आप एजेंट का व्यवहार तय करते हैं, और योजना बनाने, टूल कॉल करने और फ़ाइलें संपादित करने जैसे काम Copilot संभालता है। यह **Supercharged** संस्करण आधिकारिक SDK को 4 से बढ़ाकर **40 भाषाओं** तक ले जाता है।

## v3.1.1 में क्या बदला

- **Erlang और Elixir**: दोनों SDK अब असली Copilot CLI के साथ हैंडशेक पूरा करते हैं (पहले Elixir में पहला अनुरोध अटक जाता था)। Erlang अब SDK प्रोटोकॉल 4 के अनुसार अनुमतियाँ संभालता है, और इसमें नया `on_exit_plan_mode_request` विकल्प जोड़ा गया है।
- **इंस्टॉल निर्देश**: SDK README में इंस्टॉल निर्देश ठीक किए गए हैं (उदाहरण के लिए, Java के निर्देश अब संस्करण 3.1.1 का उपयोग करते हैं)।

## v3.1.0 में नया क्या है

- **MCP सीक्रेट स्टोर** (प्रायोगिक): `mcp.secrets.save`, `delete` और `deleteServer`।
- **प्लगइन एक्सटेंशन स्वीकृतियाँ** (प्रायोगिक): `permissions.extensionApprovals.grant`, `list` और `revoke`।
- **ask-user के लिए इमेज वाले उत्तर**: अनुरोधों में `imageAttachmentConstraints` शामिल होता है, और हैंडलर `attachments` में base64 इमेज भेजकर उत्तर दे सकते हैं।
- **और अधिक SDK में ask-user**: 18 अतिरिक्त SDK अब `userInput.request` का उत्तर देते हैं।
- **Elicitation मेटाडेटा**: हैंडलर को `requestId` और `_meta` मिलते हैं (कोर SDK, साथ ही Kotlin, Groovy, Erlang, R, Shell और Solidity)।

दोनों प्रायोगिक सुविधाओं के लिए Copilot CLI 1.0.116 या उससे नया संस्करण चाहिए; कोर SDK में रनटाइम का संस्करण अभी भी 1.0.113 पर तय है। पूरा विवरण [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md) में है।

## त्वरित शुरुआत

- [शुरू करें](hi-Getting-Started): Node.js, Python, Go या .NET के साथ अपना पहला ऐप
- [इंस्टॉलेशन](hi-Installation): सभी 40 भाषाओं के इंस्टॉल कमांड
- [अक्सर पूछे जाने वाले प्रश्न](hi-FAQ)
- [GitHub रिपॉज़िटरी](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

अंग्रेज़ी में पूरे दस्तावेज़ के लिए [Home](Home) देखें।
