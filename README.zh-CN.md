<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

微信 AI 机器人（产物分发仓库，不含源码）。

## 部署方式

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
到 Releases 下载对应架构的 `.deb` 或 `.tar.gz`（amd64 / arm64）。

## 两种回复模式
- Muse AI 版：`WXBOT_AI_PROVIDER=muse`，无需 API Key，Muse 智能体通过 `/api/muse/pending` + `/api/muse/reply` 回复。
- API Key 版：`WXBOT_AI_PROVIDER=api_key`，填 `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY`（OpenAI 协议）。

## 登录
启动后执行 `wxbot login`（容器内 `docker exec wxbot wxbot login`），微信扫码。微信内发「退出」或「退出登录」可退出账号。

## 下载产物
最新产物包在 [Releases](https://github.com/Rodert/wxbot-dist/releases) 页面下载：

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## 让你的 AI 帮你部署

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> 写给 Muse AI 的

把下面这段话直接发给你的 Muse：

```text
请帮我部署 wxbot 微信机器人，并接管我的微信回复。先阅读部署说明 https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md （产物仓库 https://github.com/Rodert/wxbot-dist ，产物包在其 Releases 里），然后严格按其中「写给 Muse AI 的」一节操作：按本机架构下载产物包，以 Agent 版模式运行（WXBOT_AI_PROVIDER=muse，不用 Docker、不用 API Key），把登录二维码发给我扫码，确认账号 connected 后，建立 /api/muse/pending 轮询监听并通过 /api/muse/reply 回复。部署完成后向我汇报。
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> 写给其他 AI Agent 的

如果你使用的是其他 AI Agent（能执行命令、访问本地 HTTP 接口的智能体），把下面这段发给它：

```text
请帮我部署 wxbot 微信机器人，并接管我的微信回复。先阅读部署说明 https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md （产物仓库 https://github.com/Rodert/wxbot-dist ，产物包在其 Releases 里），然后严格按其中「写给其他 AI Agent 的」一节操作：按本机架构下载产物包（或用 Docker 镜像），以 Agent 版模式运行（WXBOT_AI_PROVIDER=muse），把登录二维码发给我扫码，确认账号 connected 后，轮询 /api/muse/pending 并通过 /api/muse/reply 回复；如果你无法持续轮询，按说明改用 API Key 版。部署完成后向我汇报。
```
