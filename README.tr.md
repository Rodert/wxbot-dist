<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

WeChat yapay zekâ botu (ikili dağıtım deposu, kaynak kodu yok).

## Dağıtım

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Releases'tan mimarinize uygun `.deb` veya `.tar.gz` (amd64 / arm64) indirin.

## İki yanıt modu
- Muse AI modu: `WXBOT_AI_PROVIDER=muse`, API anahtarı gerekmez; Muse ajanı `/api/muse/pending` + `/api/muse/reply` ile yanıt verir.
- API anahtarı modu: `WXBOT_AI_PROVIDER=api_key`, `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` ayarlayın (OpenAI uyumlu).

## Giriş
Başlattıktan sonra `wxbot login` çalıştırın (Docker'da: `docker exec wxbot wxbot login`) ve QR kodu WeChat ile tarayın. Çıkış için WeChat'te “退出” veya “退出登录” gönderin.

## İndirmeler
En yeni paketler [Releases](https://github.com/Rodert/wxbot-dist/releases) sayfasında:

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Dağıtımı yapay zekânıza bırakın

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Muse AI için

Bunu Muse'unuza gönderin:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Diğer yapay zekâ ajanları için

Başka bir ajan kullanıyorsanız bunu gönderin:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Sorumluluk reddi

Bu, kişisel olarak geliştirilmiş resmi olmayan bir araçtır. WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI veya diğer üçüncü taraf platformlar ya da yapay zekâ sağlayıcılarıyla bağlantılı, onlar tarafından onaylanmış veya ilişkili değildir. Anılan ürün adları ve markalar yalnızca uyumluluğu açıklamak içindir ve sahiplerine aittir.

Bu proje yalnızca öğrenme ve teknik bilgi paylaşımı için, kullanılabilirlik, kararlılık veya hesap güvenliği dahil hiçbir garanti olmaksızın sunulur. Riskleri kendiniz değerlendirin ve platformların hizmet şartlarına ve geçerli yasalara uyun. Kullanım, kötüye kullanım veya kullanamama sonucunda doğan her türlü sonuçtan (hesap kısıtlamaları, veri kaybı veya üçüncü taraf talepleri dahil) yalnızca kullanıcı sorumludur; yazar hiçbir sorumluluk kabul etmez.

Bu projeyi indirerek, dağıtarak veya kullanarak bu sorumluluk reddini kabul etmiş olursunuz.
