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
Please deploy the wxbot WeChat bot for me in Muse mode and take over replies. Steps: 1) Download the Linux package matching this machine from https://github.com/Rodert/wxbot-dist/releases (x86_64: wxbot-linux-amd64.tar.gz, ARM64: wxbot-linux-arm64.tar.gz); do not use Docker, run the native binary. 2) Extract it and start with `WXBOT_AI_PROVIDER=muse WXBOT_LISTEN_ADDR=127.0.0.1:17890 ./wxbot serve`; confirm `GET http://127.0.0.1:17890/health/live` returns ok. 3) Call `POST http://127.0.0.1:17890/api/accounts/login/start` to get the login QR code and show it to me to scan; then confirm via `GET /api/accounts` that the account is connected. 4) Poll `GET http://127.0.0.1:17890/api/muse/pending?after_id=<last processed message id>` for new WeChat messages, generate replies yourself, and send them back with `POST http://127.0.0.1:17890/api/muse/reply` (JSON: account_id, to_user_id, text). 5) Use `POST /api/messages/send-text` to send me WeChat reminders when tasks finish. 6) If I send “退出” or “退出登录” in WeChat, the account logs out automatically.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> अन्य AI एजेंटों के लिए

यदि आप कोई अन्य AI एजेंट उपयोग करते हैं, तो उसे यह भेजें:

```text
Please deploy the wxbot WeChat bot and take over replies. Packages are at https://github.com/Rodert/wxbot-dist/releases — download the Linux package for this architecture (amd64/arm64 .tar.gz or .deb), or use the Docker image ghcr.io/rodert/wxbot:latest. Start it with `WXBOT_AI_PROVIDER=muse`, listening on 127.0.0.1:17890. Call `POST /api/accounts/login/start` to get the login QR code for me to scan, and confirm via `GET /api/accounts` that the account is connected. Then poll `GET /api/muse/pending?after_id=<id>` for my WeChat messages, generate replies, and send them via `POST /api/muse/reply`; use `POST /api/messages/send-text` for proactive reminders.

यदि निरंतर पोलिंग संभव न हो, तो API कुंजी मोड उपयोग करें: `WXBOT_AI_PROVIDER=api_key` के साथ `WXBOT_AI_BASE_URL` और `WXBOT_AI_API_KEY`; wxbot स्वतः उत्तर देगा।
```
