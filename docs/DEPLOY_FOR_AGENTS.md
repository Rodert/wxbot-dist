# wxbot deployment guide for AI agents

This document is written for an AI agent (Muse AI or any other agent that can run
commands and call local HTTP APIs) that has been asked by its user to deploy wxbot
and take over WeChat replies. Follow it end to end. A Chinese version follows the
English one.

## What wxbot is and where to get it

- wxbot is a WeChat AI bot. It logs in by QR code, receives WeChat messages, and
  sends replies through a local HTTP API on `127.0.0.1:17890`.
- Distribution repository (binaries only, no source code needed):
  https://github.com/Rodert/wxbot-dist
- Download packages from its Releases page:
  https://github.com/Rodert/wxbot-dist/releases
- Direct links for the current version (v0.1.0):
  - Linux x86_64: https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz
  - Linux ARM64: https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz
  - Debian/Ubuntu x86_64: https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb
  - Debian/Ubuntu ARM64: https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb
- If a newer release exists on the Releases page, prefer the newest version and
  use the same file names with that version number.
- Docker image (only where Docker actually works): `ghcr.io/rodert/wxbot:latest`

## Two reply modes — pick the right one

1. **Agent mode (`WXBOT_AI_PROVIDER=muse`)** — for Muse AI and other agents.
   No API key. wxbot stores inbound WeChat messages in a queue; the agent polls
   them, generates replies itself, and posts them back. This is the mode to use
   when the user asks their agent to "take over replies".
2. **API key mode (`WXBOT_AI_PROVIDER=api_key`)** — wxbot calls an
   OpenAI-compatible model directly (`WXBOT_AI_BASE_URL`, `WXBOT_AI_API_KEY`,
   `WXBOT_AI_TEXT_MODEL`) and replies automatically with no agent involved.
   Use this only if the agent cannot keep polling.

## For Muse AI

Muse environments usually cannot run Docker containers, so use the native
Linux binary:

1. Detect the architecture (`uname -m`: `x86_64` → amd64, `aarch64` → arm64)
   and download the matching `.tar.gz` from the links above.
2. Extract it into a persistent directory (for example `~/wxbot/`). The archive
   contains the `wxbot` binary, a systemd unit and a README.
3. Start the service in the background and keep it running:

   ```bash
   WXBOT_AI_PROVIDER=muse \
   WXBOT_LISTEN_ADDR=127.0.0.1:17890 \
   WXBOT_STATE_DIR=~/wxbot/data \
   WXBOT_AUTO_LOGIN_QR=false \
   ./wxbot serve
   ```

4. Verify health: `GET http://127.0.0.1:17890/health/live` must return
   `{"ok":true,...}`. Also check `GET /api/settings` shows
   `"ai_provider":"muse"`.
5. Log in: `POST http://127.0.0.1:17890/api/accounts/login/start` with an
   empty JSON body `{}`. The response contains `session_id` and `qr_code_url`.
   Show the user the QR image at
   `GET http://127.0.0.1:17890/api/accounts/login/qr?session_id=<session_id>`
   and ask them to scan it with WeChat. Then poll
   `GET /api/accounts/login/status?session_id=<session_id>` every 2 seconds
   until `status` is `confirmed` (QR codes expire after about 3 minutes; if
   `expired`, start a new login session and show a fresh QR code).
6. Confirm the account: `GET http://127.0.0.1:17890/api/accounts` — the item's
   `status` must be `connected`. Remember its `account_id`.
7. Set up the reply loop (a hook, cron job, or background poller — whatever
   the environment supports):
   - Poll `GET http://127.0.0.1:17890/api/muse/pending?after_id=<last_id>`
     every 10–20 seconds. Response: `{"items":[...]}`; each item has `id`,
     `account_id`, `from_user_id`, `body_text`, `event_type`, `media_path`,
     `context_token`, `created_at`.
   - Initialize `last_id` to the largest existing item id at setup time so old
     messages are not replayed; afterwards advance it to each processed id and
     persist it across restarts.
   - For each new item, generate the reply yourself and send it with
     `POST http://127.0.0.1:17890/api/muse/reply`, JSON body:
     `{"account_id":"<item.account_id>","to_user_id":"<item.from_user_id>","text":"<your reply>","context_token":"<item.context_token>"}`.
     Success returns `{"ok":true}`.
8. Proactive reminders: when a task finishes or the user must be notified, send
   a WeChat message with `POST http://127.0.0.1:17890/api/messages/send-text`
   (same JSON fields as reply; `to_user_id` is the user's id from a pending
   item, `context_token` may be omitted if a conversation already exists).
9. Report back to the user: deployment done, account connected, reply loop
   running, and how to stop it. If the user sends “退出” or “退出登录” in
   WeChat, the account logs out automatically.

## For other AI agents

Same as the Muse section, with these differences:

- Docker is an option where it works:
  `docker run -d --name wxbot --restart unless-stopped -p 127.0.0.1:17890:17890 -v wxbot-data:/data -e WXBOT_AI_PROVIDER=muse ghcr.io/rodert/wxbot:latest`
- On Debian/Ubuntu servers the `.deb` package installs a systemd service
  (`systemctl status wxbot`, config in `/etc/wxbot/wxbot.env`; set
  `WXBOT_AI_PROVIDER=muse` there).
- The polling/reply loop, login flow and API fields are identical.
- If you cannot keep a poller running, switch to API key mode:
  `WXBOT_AI_PROVIDER=api_key` plus `WXBOT_AI_BASE_URL`, `WXBOT_AI_API_KEY`
  and optionally `WXBOT_AI_TEXT_MODEL`; wxbot then replies on its own.

## Optional: run as a daemon with autostart

Ask the user first whether they want wxbot to keep running as a background
daemon that starts automatically on boot, or only run for the current session.
Do not enable autostart without their agreement.

If they agree, pick what the environment supports:

- **systemd (Linux server / .deb package)**: the `.deb` already installs
  `wxbot.service`. Set `WXBOT_AI_PROVIDER=muse` in `/etc/wxbot/wxbot.env`, then
  `sudo systemctl enable --now wxbot` and verify with
  `systemctl is-enabled wxbot`, `systemctl is-active wxbot` and
  `GET /health/live`. For a manual binary install, write a unit with
  `ExecStart=<path>/wxbot serve`, the same environment variables as the manual
  start command, `Restart=on-failure`, and `WantedBy=multi-user.target`.
- **Docker**: use `--restart unless-stopped` (already in the example above).
- **Muse / no systemd**: keep the process in a persistent background session
  and set up the environment's own autostart/hook mechanism if available;
  tell the user if autostart cannot survive a machine restart.

After enabling, restart the service once and confirm the account returns to
`connected` without scanning the QR code again (state dir must stay the same).
Tell the user how to stop it (`systemctl stop wxbot` /
`docker stop wxbot`).

## API reference (local, no auth)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health/live` | Health check |
| POST | `/api/accounts/login/start` | Start QR login, returns `session_id`, `qr_code_url` |
| GET | `/api/accounts/login/qr?session_id=` | Login QR code as PNG |
| GET | `/api/accounts/login/status?session_id=` | Login status (`confirmed` = done) |
| GET | `/api/accounts` | Accounts and their `status` |
| POST | `/api/accounts/logout` | Log out, body `{"account_id":"..."}` |
| GET | `/api/muse/pending?after_id=&limit=` | Inbound messages for the agent |
| POST | `/api/muse/reply` | Send a reply (agent mode) |
| POST | `/api/messages/send-text` | Send a text message / reminder |
| POST | `/api/messages/send-media` | Send media, body includes `type`, `file_path` |
| GET | `/api/settings` | Current settings incl. `ai_provider` |

CLI equivalents: `wxbot -h`, `wxbot -s`, `wxbot login`, `wxbot accounts`,
`wxbot pending [after_id]`, `wxbot reply <account_id> <to_user_id> <text>`,
`wxbot send-text <account_id> <to_user_id> <text>`.

## Notes and pitfalls

- Keep the API bound to `127.0.0.1`; it has no authentication.
- State (login session, messages) lives in `WXBOT_STATE_DIR` (SQLite). Back it
  up / keep it persistent, or the user must scan the QR code again.
- **Media upload size limit (measured 2026-12-08)**: the iLink CDN rejects
  larger single uploads with `cdn upload http 500` and an empty body. Tested:
  34 KB PNG, 82 KB JPG and 619 KB JPG succeeded; 683 KB JPG, 769 KB MP4 and
  1.28 MB JPG failed. Keep every media file **under ~600 KB** (ideally under
  500 KB) before sending: resize/recompress images (e.g. max 1280 px, JPEG
  quality ~80) and transcode videos to a lower bitrate/resolution. If a send
  still returns `cdn upload http 500`, shrink the file and retry once; do not
  retry the same file repeatedly. Text, login and polling are unaffected.
- Do not ask the user for passwords or API keys in chat. Agent mode needs none.

---

# wxbot 部署说明（写给 AI Agent）

这份文档写给被用户要求部署 wxbot 并接管微信回复的 AI Agent（Muse AI 或其他
能执行命令、访问本地 HTTP 接口的智能体）。请从头到尾照着做。

## wxbot 是什么、去哪下载

- wxbot 是微信 AI 机器人：扫码登录微信，接收微信消息，通过本地 HTTP API
  （`127.0.0.1:17890`）发送回复。
- 产物分发仓库（只有编译好的产物，不需要源码）：
  https://github.com/Rodert/wxbot-dist
- 产物包在 Releases 页面下载：
  https://github.com/Rodert/wxbot-dist/releases
- 当前版本（v0.1.0）直达链接：
  - Linux x86_64：https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-amd64.tar.gz
  - Linux ARM64：https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot-linux-arm64.tar.gz
  - Debian/Ubuntu x86_64：https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_amd64.deb
  - Debian/Ubuntu ARM64：https://github.com/Rodert/wxbot-dist/releases/download/v0.1.0/wxbot_0.1.0_arm64.deb
- 如果 Releases 页面有更新的版本，优先用最新版，文件名相同、版本号替换即可。
- Docker 镜像（仅在 Docker 能正常运行的环境）：`ghcr.io/rodert/wxbot:latest`

## 两种回复模式，先选对

1. **Agent 版（`WXBOT_AI_PROVIDER=muse`）**——给 Muse AI 和其他 Agent 用。
   无需 API Key。入站微信消息进入待回复队列，Agent 轮询读取、自己生成回复、
   再发回微信。用户让你「接管回复」时就用这个模式。
2. **API Key 版（`WXBOT_AI_PROVIDER=api_key`）**——wxbot 直接调用
   OpenAI 协议模型（`WXBOT_AI_BASE_URL`、`WXBOT_AI_API_KEY`、
   `WXBOT_AI_TEXT_MODEL`）自动回复，不需要 Agent 参与。仅当 Agent 无法持续
   轮询时才用。

## 写给 Muse AI 的

Muse 环境通常跑不了 Docker 容器，用原生 Linux 二进制：

1. 先看架构（`uname -m`：`x86_64` 用 amd64，`aarch64` 用 arm64），从上面
   的链接下载对应的 `.tar.gz`。
2. 解压到一个持久化目录（例如 `~/wxbot/`）。包里有 `wxbot` 二进制、
   systemd 服务文件和 README。
3. 后台启动服务并保持运行：

   ```bash
   WXBOT_AI_PROVIDER=muse \
   WXBOT_LISTEN_ADDR=127.0.0.1:17890 \
   WXBOT_STATE_DIR=~/wxbot/data \
   WXBOT_AUTO_LOGIN_QR=false \
   ./wxbot serve
   ```

4. 验证健康：`GET http://127.0.0.1:17890/health/live` 应返回
   `{"ok":true,...}`；再看 `GET /api/settings` 里 `ai_provider` 是 `muse`。
5. 登录：`POST http://127.0.0.1:17890/api/accounts/login/start`，请求体
   空 JSON `{}`。响应里有 `session_id` 和 `qr_code_url`。把
   `GET http://127.0.0.1:17890/api/accounts/login/qr?session_id=<session_id>`
   的二维码图片发给用户扫码，然后每 2 秒轮询
   `GET /api/accounts/login/status?session_id=<session_id>`，直到 `status`
   为 `confirmed`（二维码约 3 分钟过期，过期就重新发起登录、发新二维码）。
6. 确认账号：`GET http://127.0.0.1:17890/api/accounts`，账号 `status` 应为
   `connected`，记下它的 `account_id`。
7. 建立回复监听（hook、定时任务或后台轮询，按环境能力选）：
   - 每 10–20 秒轮询
     `GET http://127.0.0.1:17890/api/muse/pending?after_id=<last_id>`。
     响应 `{"items":[...]}`，每条含 `id`、`account_id`、`from_user_id`、
     `body_text`、`event_type`、`media_path`、`context_token`、`created_at`。
   - `last_id` 初始化为设置时已有的最大消息 id，避免重放旧消息；之后每处理
     一条就推进并持久化，重启后不重复回复。
   - 对每条新消息由你生成回复，用
     `POST http://127.0.0.1:17890/api/muse/reply` 发回，JSON：
     `{"account_id":"<item.account_id>","to_user_id":"<item.from_user_id>","text":"<回复内容>","context_token":"<item.context_token>"}`。
     成功返回 `{"ok":true}`。
8. 主动提醒：任务完成或需要通知用户时，用
   `POST http://127.0.0.1:17890/api/messages/send-text` 发微信（字段同上；
   `to_user_id` 取待回复消息里的用户 id，已有会话时 `context_token` 可省略）。
9. 向用户汇报：部署完成、账号已连接、回复监听已运行、如何停止。用户在微信里
   发「退出」或「退出登录」时账号会自动退出。

## 写给其他 AI Agent 的

与 Muse 版相同，区别只有：

- Docker 能用的环境可以用镜像：
  `docker run -d --name wxbot --restart unless-stopped -p 127.0.0.1:17890:17890 -v wxbot-data:/data -e WXBOT_AI_PROVIDER=muse ghcr.io/rodert/wxbot:latest`
- Debian/Ubuntu 服务器可用 `.deb` 包（自带 systemd 服务，
  `systemctl status wxbot`，配置在 `/etc/wxbot/wxbot.env`，把
  `WXBOT_AI_PROVIDER` 设为 `muse`）。
- 轮询回复、登录流程、API 字段完全相同。
- 无法持续轮询时改用 API Key 版：`WXBOT_AI_PROVIDER=api_key` 并配置
  `WXBOT_AI_BASE_URL`、`WXBOT_AI_API_KEY`（可选 `WXBOT_AI_TEXT_MODEL`），
  wxbot 会自行回复。

## 可选：守护进程与开机自启

先问用户：是否要让 wxbot 作为后台守护进程常驻并开机自启，还是只在本次会话
运行。未经用户同意不要开启自启。

用户同意后，按环境能力选择：

- **systemd（Linux 服务器 / .deb 包）**：`.deb` 已自带 `wxbot.service`。
  在 `/etc/wxbot/wxbot.env` 里设置 `WXBOT_AI_PROVIDER=muse`，然后
  `sudo systemctl enable --now wxbot`，并用 `systemctl is-enabled wxbot`、
  `systemctl is-active wxbot` 和 `GET /health/live` 验证。手动二进制安装时，
  自行写 unit：`ExecStart=<路径>/wxbot serve`、与手动启动相同的环境变量、
  `Restart=on-failure`、`WantedBy=multi-user.target`。
- **Docker**：使用 `--restart unless-stopped`（上面示例已包含）。
- **Muse / 无 systemd 环境**：把进程放在持久化后台会话里运行；环境支持
  自启/hook 机制时再配置，并明确告诉用户自启能否在机器重启后恢复。

开启后重启一次服务，确认账号无需重新扫码即可恢复 `connected`（状态目录
必须保持不变）。同时告诉用户如何停止（`systemctl stop wxbot` /
`docker stop wxbot`）。

## API 一览（本地接口，无鉴权）

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/health/live` | 健康检查 |
| POST | `/api/accounts/login/start` | 发起扫码登录，返回 `session_id`、`qr_code_url` |
| GET | `/api/accounts/login/qr?session_id=` | 登录二维码 PNG |
| GET | `/api/accounts/login/status?session_id=` | 登录状态（`confirmed` 为完成） |
| GET | `/api/accounts` | 账号列表及 `status` |
| POST | `/api/accounts/logout` | 退出登录，请求体 `{"account_id":"..."}` |
| GET | `/api/muse/pending?after_id=&limit=` | Agent 待回复的入站消息 |
| POST | `/api/muse/reply` | 发送回复（Agent 版） |
| POST | `/api/messages/send-text` | 发送文本消息 / 提醒 |
| POST | `/api/messages/send-media` | 发送媒体，请求体含 `type`、`file_path` |
| GET | `/api/settings` | 当前设置（含 `ai_provider`） |

CLI 等价命令：`wxbot -h`、`wxbot -s`、`wxbot login`、`wxbot accounts`、
`wxbot pending [after_id]`、`wxbot reply <account_id> <to_user_id> <文本>`、
`wxbot send-text <account_id> <to_user_id> <文本>`。

## 注意事项

- API 只绑 `127.0.0.1`，它没有鉴权，不要暴露到公网。
- 状态（登录会话、消息）在 `WXBOT_STATE_DIR`（SQLite）里，要持久化保存，
  否则用户需要重新扫码。
- **媒体上传大小限制（2026-12-08 实测）**：iLink CDN 对较大的单次上传会
  返回 `cdn upload http 500` 且响应体为空。实测：34KB PNG、82KB JPG、
  619KB JPG 发送成功；683KB JPG、769KB MP4、1.28MB JPG 失败。发送前把
  每个媒体文件压到 **约 600KB 以下**（最好 500KB 以下）：图片缩放/重压缩
  （如最长边 1280px、JPEG 质量约 80），视频转码降低码率/分辨率。若仍返回
  `cdn upload http 500`，缩小文件后重试一次，不要对同一文件反复重试。
  文字、登录和轮询不受此影响。
- 不要在聊天里向用户索要密码或 API Key，Agent 版不需要这些。
