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
请帮我部署 wxbot 微信机器人，用 Muse 版模式，你来接管回复。步骤：1. 从 https://github.com/Rodert/wxbot-dist/releases 下载与本机架构匹配的 Linux 产物包（x86_64 用 wxbot-linux-amd64.tar.gz，ARM64 用 wxbot-linux-arm64.tar.gz），不要用 Docker，直接用原生二进制运行。2. 解压后以 `WXBOT_AI_PROVIDER=muse WXBOT_LISTEN_ADDR=127.0.0.1:17890 ./wxbot serve` 启动服务，并确认 `GET http://127.0.0.1:17890/health/live` 返回 ok。3. 调用 `POST http://127.0.0.1:17890/api/accounts/login/start` 获取登录二维码，把二维码图片发给我扫码；扫码确认后用 `GET /api/accounts` 确认账号状态为 connected。4. 设置监听：定期轮询 `GET http://127.0.0.1:17890/api/muse/pending?after_id=<上次处理的最大消息id>`，有新微信消息时由你生成回复，再用 `POST http://127.0.0.1:17890/api/muse/reply`（JSON：account_id、to_user_id、text）发回微信。5. 任务完成或需要提醒我时，也可以通过 `POST /api/messages/send-text` 给我发微信提醒。6. 我在微信里发「退出」或「退出登录」时，账号会自动退出登录。
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> 写给其他 AI Agent 的

如果你使用的是其他 AI Agent（能执行命令、访问本地 HTTP 接口的智能体），把下面这段发给它：

```text
请帮我部署 wxbot 微信机器人并接管回复。产物在 https://github.com/Rodert/wxbot-dist/releases ，按本机架构下载 Linux 包（amd64/arm64 的 .tar.gz 或 .deb），或用 Docker 镜像 ghcr.io/rodert/wxbot:latest。启动时设置环境变量 `WXBOT_AI_PROVIDER=muse`，服务监听 127.0.0.1:17890。先调用 `POST /api/accounts/login/start` 拿到登录二维码让我扫码，确认 `GET /api/accounts` 中账号为 connected。之后轮询 `GET /api/muse/pending?after_id=<id>` 获取我发来的微信消息，由你生成回复并通过 `POST /api/muse/reply` 发回；需要主动提醒我时用 `POST /api/messages/send-text`。

如果你无法持续轮询监听，也可以改用 API Key 版：设置 `WXBOT_AI_PROVIDER=api_key`，并配置 `WXBOT_AI_BASE_URL` 与 `WXBOT_AI_API_KEY`（OpenAI 协议），wxbot 会直接调用模型自动回复，无需你接管。
```
