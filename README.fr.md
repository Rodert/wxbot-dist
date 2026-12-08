<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

Bot IA pour WeChat (dépôt de distribution binaire, sans code source).

## Déploiement

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Téléchargez le `.deb` ou `.tar.gz` pour votre architecture (amd64 / arm64) depuis Releases.

## Deux modes de réponse
- Mode Muse AI : `WXBOT_AI_PROVIDER=muse`, aucune clé API requise ; l'agent Muse répond via `/api/muse/pending` + `/api/muse/reply`.
- Mode clé API : `WXBOT_AI_PROVIDER=api_key`, définissez `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (compatible OpenAI).

## Connexion
Après le démarrage, exécutez `wxbot login` (dans Docker : `docker exec wxbot wxbot login`) et scannez le QR code avec WeChat. Envoyez « 退出 » ou « 退出登录 » dans WeChat pour vous déconnecter.

## Téléchargements
Derniers paquets sur [Releases](https://github.com/Rodert/wxbot-dist/releases) :

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Laissez votre IA le déployer

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Pour Muse AI

Envoyez ceci à votre Muse :

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Pour les autres agents IA

Si vous utilisez un autre agent IA, envoyez-lui ceci :

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Avertissement

Il s'agit d'un outil non officiel développé à titre personnel. Il n'est ni affilié, ni approuvé, ni lié à WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI, ni à aucune autre plateforme ou fournisseur d'IA tiers. Les noms et marques mentionnés servent uniquement à décrire la compatibilité et appartiennent à leurs propriétaires.

Ce projet est fourni uniquement à des fins d'apprentissage et d'échange technique, sans aucune garantie, notamment de disponibilité, de stabilité ou de sécurité du compte. Évaluez les risques vous-même et respectez les conditions d'utilisation des plateformes et les lois applicables. Toute conséquence de l'utilisation, de la mauvaise utilisation ou de l'impossibilité d'utiliser ce projet (restrictions de compte, perte de données, réclamations de tiers) relève de la seule responsabilité de l'utilisateur ; l'auteur décline toute responsabilité.

En téléchargeant, déployant ou utilisant ce projet, vous acceptez cet avertissement.
