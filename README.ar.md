<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

بوت ذكاء اصطناعي لـ WeChat (مستودع توزيع ثنائي، بدون كود مصدري).

## النشر

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
نزّل حزمة `.deb` أو `.tar.gz` المناسبة لمعماريتك (amd64 / arm64) من Releases.

## وضعا الرد
- وضع Muse AI: ‏`WXBOT_AI_PROVIDER=muse`، بدون مفتاح API؛ يرد وكيل Muse عبر `/api/muse/pending` + `/api/muse/reply`.
- وضع مفتاح API: ‏`WXBOT_AI_PROVIDER=api_key`، عيّن `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (متوافق مع OpenAI).

## تسجيل الدخول
بعد التشغيل نفّذ `wxbot login` (في Docker: ‏`docker exec wxbot wxbot login`) وامسح رمز QR بـ WeChat. أرسل «退出» أو «退出登录» في WeChat لتسجيل الخروج.

## التنزيلات
أحدث الحزم في [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## دع الذكاء الاصطناعي ينشره عنك

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> لـ Muse AI

أرسل هذا إلى Muse الخاص بك:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> لوكلاء ذكاء اصطناعي آخرين

إذا كنت تستخدم وكيلًا آخر، أرسل له هذا:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## إخلاء المسؤولية

هذه أداة غير رسمية طُوّرت بشكل شخصي. ليست تابعة أو معتمدة أو مرتبطة بـ WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI أو أي منصات أو مزودي ذكاء اصطناعي آخرين. أسماء المنتجات والعلامات المذكورة تُستخدم فقط لوصف التوافق وتعود لأصحابها.

يُقدَّم هذا المشروع للتعلم والتبادل التقني فقط، دون أي ضمانات من أي نوع، بما في ذلك التوفر والاستقرار وسلامة الحساب. قيّم المخاطر بنفسك والتزم بشروط خدمة المنصات والقوانين المعمول بها. أي عواقب ناتجة عن الاستخدام أو سوء الاستخدام أو تعذر الاستخدام (بما في ذلك قيود الحساب أو فقدان البيانات أو مطالبات الغير) تقع على عاتق المستخدم وحده؛ ولا يتحمل المؤلف أي مسؤولية.

بتنزيل هذا المشروع أو نشره أو استخدامه، فأنت توافق على إخلاء المسؤولية هذا.
