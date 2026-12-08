<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

Bot de IA para WeChat (repositório de distribuição binária, sem código-fonte).

## Implantação

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Baixe o `.deb` ou `.tar.gz` para sua arquitetura (amd64 / arm64) em Releases.

## Dois modos de resposta
- Modo Muse AI: `WXBOT_AI_PROVIDER=muse`, sem chave de API; o agente Muse responde via `/api/muse/pending` + `/api/muse/reply`.
- Modo chave de API: `WXBOT_AI_PROVIDER=api_key`, defina `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (compatível com OpenAI).

## Login
Após iniciar, execute `wxbot login` (no Docker: `docker exec wxbot wxbot login`) e escaneie o QR code com o WeChat. Envie “退出” ou “退出登录” no WeChat para sair.

## Downloads
Pacotes mais recentes em [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Deixe sua IA implantar

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Para Muse AI

Envie isto ao seu Muse:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Para outros agentes de IA

Se você usa outro agente de IA, envie isto a ele:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Aviso legal

Esta é uma ferramenta não oficial desenvolvida pessoalmente. Não é afiliada, endossada ou ligada a WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI nem a qualquer outra plataforma ou provedor de IA de terceiros. Nomes e marcas mencionados servem apenas para descrever compatibilidade e pertencem aos seus proprietários.

Este projeto é fornecido apenas para aprendizagem e intercâmbio técnico, sem garantias de qualquer tipo, incluindo disponibilidade, estabilidade ou segurança da conta. Avalie os riscos por conta própria e cumpra os termos de serviço das plataformas e as leis aplicáveis. Quaisquer consequências do uso, mau uso ou impossibilidade de uso (restrições de conta, perda de dados ou reclamações de terceiros) são de responsabilidade exclusiva do usuário; o autor não assume nenhuma responsabilidade.

Ao baixar, implantar ou usar este projeto, você concorda com este aviso.
