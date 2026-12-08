# wxbot

微信 AI 机器人（产物分发仓库，不含源码）。

## 部署方式

### Docker（推荐）
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux 安装包
到 Releases 下载对应架构的 `.deb` 或 `.tar.gz`（amd64 / arm64）。

## 两种回复模式
- Muse AI 版：`WXBOT_AI_PROVIDER=muse`，无需 API Key，Muse 智能体通过 `/api/muse/pending` + `/api/muse/reply` 回复。
- API Key 版：`WXBOT_AI_PROVIDER=api_key`，填 `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY`。

## 登录
启动后执行 `wxbot login`（容器内 `docker exec wxbot wxbot login`），微信扫码。
微信内发「退出」或「退出登录」可退出账号。

## 下载产物

最新产物包在 [Releases](https://github.com/Rodert/wxbot-dist/releases) 页面下载：

- Linux x86_64：[wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64：[wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

在 Muse 里部署：下载对应架构的 `.tar.gz`，解压后以 `WXBOT_AI_PROVIDER=muse ./wxbot serve` 运行，再执行 `./wxbot login` 扫码登录。
