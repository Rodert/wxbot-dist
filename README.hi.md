<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

WeChat AI बॉट (बाइनरी वितरण रिपॉज़िटरी, स्रोत कोड नहीं)।

## परिनियोजन

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Releases से अपने आर्किटेक्चर (amd64 / arm64) के लिए `.deb` या `.tar.gz` डाउनलोड करें।

## उत्तर के दो मोड
- Muse AI मोड: `WXBOT_AI_PROVIDER=muse`, API कुंजी आवश्यक नहीं; Muse एजेंट `/api/muse/pending` + `/api/muse/reply` से उत्तर देता है।
- API कुंजी मोड: `WXBOT_AI_PROVIDER=api_key`, `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` सेट करें (OpenAI-संगत)।

## लॉगिन
शुरू करने के बाद `wxbot login` चलाएँ (Docker में: `docker exec wxbot wxbot login`) और WeChat से QR कोड स्कैन करें। लॉगआउट के लिए WeChat में “退出” या “退出登录” भेजें।

## डाउनलोड
नवीनतम पैकेज [Releases](https://github.com/Rodert/wxbot-dist/releases) पर:

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## अपने AI से परिनियोजन कराएँ

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Muse AI के लिए

यह अपने Muse को भेजें:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> अन्य AI एजेंटों के लिए

यदि आप कोई अन्य AI एजेंट उपयोग करते हैं, तो उसे यह भेजें:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## अस्वीकरण

यह व्यक्तिगत रूप से विकसित एक अनौपचारिक उपकरण है। यह WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI या किसी अन्य तृतीय-पक्ष प्लेटफ़ॉर्म या AI प्रदाता से संबद्ध, समर्थित या जुड़ा नहीं है। उल्लिखित उत्पाद नाम और चिह्न केवल संगतता बताने के लिए हैं और उनके स्वामियों के हैं।

यह परियोजना केवल सीखने और तकनीकी आदान-प्रदान के लिए है, उपलब्धता, स्थिरता या खाता सुरक्षा सहित किसी भी प्रकार की गारंटी के बिना। उपयोग से पहले जोखिम स्वयं आँकें और प्लेटफ़ॉर्म की सेवा शर्तों व लागू कानूनों का पालन करें। उपयोग, दुरुपयोग या उपयोग न कर पाने के सभी परिणाम (खाता प्रतिबंध, डेटा हानि या तृतीय-पक्ष दावे सहित) केवल उपयोगकर्ता की ज़िम्मेदारी हैं; लेखक कोई दायित्व नहीं लेता।

इस परियोजना को डाउनलोड, परिनियोजित या उपयोग करके आप इस अस्वीकरण से सहमत होते हैं।
