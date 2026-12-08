<p align="center"><img src="assets/banner.png" alt="wxbot — WeChat AI Bot" width="100%"></p>

[English](README.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [Italiano](README.it.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

Bot AI WeChat (kho phân phối nhị phân, không có mã nguồn).

## Triển khai

### Docker
```bash
docker run -d --name wxbot --restart unless-stopped \
  -p 127.0.0.1:17890:17890 \
  -v wxbot-data:/data \
  -e WXBOT_AI_PROVIDER=muse \
  ghcr.io/rodert/wxbot:latest
```

### Linux
Tải `.deb` hoặc `.tar.gz` cho kiến trúc của bạn (amd64 / arm64) từ Releases.

## Hai chế độ trả lời
- Chế độ Muse AI: `WXBOT_AI_PROVIDER=muse`, không cần khóa API; agent Muse trả lời qua `/api/muse/pending` + `/api/muse/reply`.
- Chế độ khóa API: `WXBOT_AI_PROVIDER=api_key`, đặt `WXBOT_AI_BASE_URL` + `WXBOT_AI_API_KEY` (tương thích OpenAI).

## Đăng nhập
Sau khi khởi động, chạy `wxbot login` (trong Docker: `docker exec wxbot wxbot login`) và quét mã QR bằng WeChat. Gửi “退出” hoặc “退出登录” trong WeChat để đăng xuất.

## Tải xuống
Gói mới nhất tại [Releases](https://github.com/Rodert/wxbot-dist/releases):

- Linux x86_64: [wxbot-linux-amd64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz) / [wxbot_0.1.0_amd64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb)
- Linux ARM64: [wxbot-linux-arm64.tar.gz](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz) / [wxbot_0.1.0_arm64.deb](https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb)

## Để AI triển khai giúp bạn

### <img src="assets/logo-muse.png" width="56" alt="WeChat + Muse AI"> Cho Muse AI

Gửi nội dung này cho Muse của bạn:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For Muse AI" section exactly: download the package for this machine's architecture, run it in agent mode (WXBOT_AI_PROVIDER=muse, no Docker, no API key), show me the login QR code to scan, confirm the account is connected, then set up polling of /api/muse/pending and reply via /api/muse/reply. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

### <img src="assets/logo-agent.png" width="56" alt="AI agent + WeChat"> Cho các AI agent khác

Nếu bạn dùng AI agent khác, hãy gửi nội dung này:

```text
Please deploy the wxbot WeChat bot for me and take over my WeChat replies. First read the deployment guide at https://raw.githubusercontent.com/Rodert/wxbot-dist/main/docs/DEPLOY_FOR_AGENTS.md (distribution repo: https://github.com/Rodert/wxbot-dist, binaries in its Releases) and follow the "For other AI agents" section exactly: download the package for this machine's architecture (or use the Docker image), run it in agent mode (WXBOT_AI_PROVIDER=muse), show me the login QR code to scan, confirm the account is connected, then poll /api/muse/pending and reply via /api/muse/reply. If you cannot keep polling, use the API key mode described in the guide. Before deploying, ask me whether I want it as a background daemon with autostart on boot, and configure it according to my choice. Report back when it is running.
```

## Tuyên bố miễn trừ

Đây là công cụ không chính thức do cá nhân phát triển. Nó không liên kết, được chứng thực hay liên quan đến WeChat, Tencent, Muse AI, Meta, ChatGPT, OpenAI, Claude, Claude Code, Anthropic, Grok, xAI, Gemini, Google, DeepSeek, Qwen, Doubao, Zhipu AI, Kimi, Moonshot AI hay bất kỳ nền tảng hoặc nhà cung cấp AI bên thứ ba nào khác. Tên sản phẩm và nhãn hiệu được nhắc tới chỉ để mô tả tính tương thích và thuộc về chủ sở hữu của chúng.

Dự án này chỉ phục vụ học tập và trao đổi kỹ thuật, không kèm bất kỳ bảo đảm nào, bao gồm tính khả dụng, ổn định hay an toàn tài khoản. Hãy tự đánh giá rủi ro và tuân thủ điều khoản dịch vụ của các nền tảng cùng luật áp dụng. Mọi hậu quả từ việc sử dụng, lạm dụng hoặc không thể sử dụng (bao gồm hạn chế tài khoản, mất dữ liệu hoặc khiếu nại của bên thứ ba) thuộc trách nhiệm duy nhất của người dùng; tác giả không chịu trách nhiệm.

Bằng cách tải xuống, triển khai hoặc sử dụng dự án này, bạn đồng ý với tuyên bố miễn trừ này.
