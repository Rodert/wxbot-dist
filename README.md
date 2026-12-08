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
