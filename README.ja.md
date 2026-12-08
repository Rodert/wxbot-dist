<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

WeChat AI ボット（バイナリ配布リポジトリ、ソースコードは含まれません）。

## デプロイ

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Releases からアーキテクチャに合った `.deb` または `.tar.gz`（amd64 / arm64）をダウンロードしてください。

## 2つの返信モード
- Muse AI モード：`WXBOT_AI_PROVIDER=muse`、API キー不要。Muse エージェントが `/api/muse/pending` + `/api/muse/reply` で返信します。
- API キーモード：`WXBOT_AI_PROVIDER=api_key`、`WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` を設定（OpenAI 互換）。

## ログイン
起動後 `wxbot login`（Docker 内では `docker exec wxbot wxbot login`）を実行し、WeChat で QR コードをスキャンしてください。WeChat で「退出」または「退出登录」と送るとログアウトします。

## ダウンロード
最新パッケージは [Releases](https://github.com/Rodert/wxbot-dist/releases) から：

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## AI にデプロイさせる

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Muse AI 向け

これをあなたの Muse に送ってください：

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> その他の AI エージェント向け

他の AI エージェントを使う場合は、これを送ってください：

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## 免責事項

本プロジェクトは個人開発の非公式ツールです。WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI、その他の第三者プラットフォームや AI プロバイダーとは一切提携・推奨・関係がありません。記載された製品名や商標は互換性の説明のみを目的とし、各権利者に帰属します。

本プロジェクトは学習と技術交流のみを目的として提供され、可用性・安定性・アカウントの安全性を含むいかなる保証もありません。使用前にリスクを自ら評価し、各プラットフォームの利用規約と適用法令を遵守してください。使用・誤用・使用不能により生じる一切の結果（アカウント制限、データ損失、第三者からの請求を含む）は使用者の責任とし、作者は責任を負いません。

本プロジェクトをダウンロード、デプロイ、または使用することにより、本免責事項に同意したものとみなされます。
