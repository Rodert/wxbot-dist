<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

ИИ-бот для WeChat (репозиторий готовых сборок, без исходного кода).

## Развёртывание

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Скачайте `.deb` или `.tar.gz` для вашей архитектуры (amd64 / arm64) из Releases.

## Два режима ответов
- Режим Muse AI: `WXBOT_AI_PROVIDER=muse`, API-ключ не нужен; агент Muse отвечает через `/api/muse/pending` + `/api/muse/reply`.
- Режим API-ключа: `WXBOT_AI_PROVIDER=api_key`, задайте `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (совместимо с OpenAI).

## Вход
После запуска выполните `wxbot login` (в Docker: `docker exec wxbot wxbot login`) и отсканируйте QR-код в WeChat. Отправьте «退出» или «退出登录» в WeChat, чтобы выйти.

## Загрузки
Последние пакеты — на странице [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Пусть ваш ИИ развернёт это за вас

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Для Muse AI

Отправьте это вашему Muse:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Для других ИИ-агентов

Если вы используете другого ИИ-агента, отправьте ему это:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Отказ от ответственности

Это неофициальный инструмент, разработанный частным лицом. Он не аффилирован, не одобрен и не связан с WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI или любыми другими сторонними платформами и поставщиками ИИ. Названия продуктов и товарные знаки упомянуты только для описания совместимости и принадлежат их владельцам.

Проект предоставляется только для обучения и технического обмена, без каких-либо гарантий, включая доступность, стабильность и безопасность аккаунта. Оценивайте риски самостоятельно и соблюдайте условия использования платформ и применимые законы. Любые последствия использования, неправильного использования или невозможности использования проекта (включая ограничения аккаунта, потерю данных или претензии третьих лиц) несёт только пользователь; автор ответственности не несёт.

Загружая, развёртывая или используя этот проект, вы соглашаетесь с этим отказом от ответственности.
