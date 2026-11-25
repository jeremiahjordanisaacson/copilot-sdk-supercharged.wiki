> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# अक्सर पूछे जाने वाले प्रश्न

## वर्तमान संस्करण कौन-सा है?

**v3.1.1** (2026-11-24)। v3.0.0 में सभी 40 SDK को SDK प्रोटोकॉल 4 पर ले जाया गया, इसलिए हर SDK के लिए Copilot CLI 1.0.113 या उससे नया संस्करण आवश्यक है। विवरण के लिए [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md) देखें।

## v2.x से अपग्रेड कैसे करें?

[v2 के ब्रेकिंग बदलावों की गाइड](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md) का पालन करें। यह कोर SDK (Node.js, Python, Go, .NET) पर लागू होती है। 36 अतिरिक्त SDK अपना मौजूदा API बनाए रखते हैं, लेकिन इनके लिए भी Copilot CLI 1.0.113 या उससे नया संस्करण आवश्यक है।

## क्या मुझे GitHub Copilot सदस्यता चाहिए?

हाँ, जब तक कि आप BYOK (Bring Your Own Key) का उपयोग नहीं करते। BYOK के साथ आप समर्थित LLM प्रदाताओं की अपनी API कुंजियाँ कॉन्फ़िगर करके GitHub प्रमाणीकरण के बिना SDK का उपयोग कर सकते हैं। सामान्य उपयोग के लिए [GitHub Copilot की कीमतें](https://github.com/features/copilot#pricing) देखें, जिनमें एक निःशुल्क प्लान भी शामिल है।

## बिलिंग कैसे काम करती है?

Copilot CLI की तरह, हर प्रॉम्प्ट आपके प्रीमियम अनुरोध कोटा में गिना जाता है। [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests) देखें।

## क्या मुझे Copilot CLI अलग से इंस्टॉल करना होगा?

यह SDK पर निर्भर करता है:

- **Node.js**: नहीं। रनटाइम एक वैकल्पिक `@microsoft/copilot-sdk-<platform>` पैकेज से आता है।
- **.NET**: नहीं। पैकेज बिल्ड के समय CLI डाउनलोड करता है।
- **Python, Go और बाकी 36 SDK**: Copilot CLI 1.0.113 या उससे नया संस्करण इंस्टॉल करें, या `COPILOT_CLI_PATH` सेट करें।

Python पैकेज तय संस्करण वाला रनटाइम भी डाउनलोड कर सकते हैं (`python -m copilot download-runtime --in-process`)। Go SDK, `PATH` में CLI नहीं खोजता: `COPILOT_CLI_PATH` सेट करें या `go tool bundler` से CLI को एम्बेड करें। Rust SDK को हमेशा `cli_path` विकल्प चाहिए।

## क्लाइंट मोड क्या है?

v3 से हर क्लाइंट के लिए स्पष्ट मोड बताना ज़रूरी है: CLI जैसे टूल और डिफ़ॉल्ट के लिए `coding-agent`, या ऐसी मल्टी-यूज़र सेवाओं के लिए `empty` जो हर क्षमता को स्पष्ट रूप से चालू करती हैं।

## डिफ़ॉल्ट रूप से कौन-से टूल चालू होते हैं?

`coding-agent` मोड में सभी बिल्ट-इन टूल चालू होते हैं (`--allow-all` के बराबर), जिनमें फ़ाइल सिस्टम ऑपरेशन, Git ऑपरेशन और वेब अनुरोध शामिल हैं। कौन-से टूल उपलब्ध हों, यह आप समूहित `tools` सेशन विकल्पों से तय करते हैं। `empty` मोड में हर क्षमता आपको खुद चालू करनी होती है।

## क्या कस्टम एजेंट, स्किल या टूल इस्तेमाल किए जा सकते हैं?

हाँ। सभी 40 SDK कस्टम टूल का समर्थन करते हैं, और आप हर सेशन के लिए कस्टम एजेंट और स्किल कॉन्फ़िगर कर सकते हैं।

## कौन-से मॉडल समर्थित हैं?

Copilot CLI में उपलब्ध सभी मॉडल, साथ ही वे मॉडल जिन्हें आप BYOK से कॉन्फ़िगर करते हैं। SDK रनटाइम पर उपलब्ध मॉडलों की सूची दे सकता है (उदाहरण के लिए Node.js में `client.listModels()`)।

## आधिकारिक SDK से क्या संबंध है?

यह [github/copilot-sdk](https://github.com/github/copilot-sdk) (Microsoft Copilot SDK) का एक **कम्युनिटी फ़ोर्क** है, जो इसे 4 से बढ़ाकर 40 भाषाओं तक ले जाता है। v3.1.0, Microsoft Copilot SDK 2.0.3-preview.0 के साथ सिंक है, और नई सुविधाएँ सभी 40 SDK में पोर्ट की जाती हैं।

## समस्या की रिपोर्ट कैसे करें?

[GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues) पर एक issue खोलें।
