# 🐻 LaoWang Subscription

> **A self-hosted subscription & renewal reminder manager, built for individuals.**
>
> Stop tracking Netflix, Spotify, domains and VPS renewals in a spreadsheet. With a real backend service, you get real expiry reminders.

[![Version](https://img.shields.io/badge/version-v1.5.0-blue?style=flat-square)](https://github.com/tony-wang1990/laowang-subscription/releases)
[![GitHub Stars](https://img.shields.io/github/stars/tony-wang1990/laowang-subscription?style=flat-square)](https://github.com/tony-wang1990/laowang-subscription/stargazers)
[![Docker Support](https://img.shields.io/badge/docker-arm64%20%2F%20amd64-green?style=flat-square)](https://github.com/tony-wang1990/laowang-subscription/pkgs/container/laowang-subscription)
[![Node](https://img.shields.io/badge/node-%3E%3D20-brightgreen?style=flat-square)](package.json)
[![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)

📖 **中文版：[README.md](README.md)**

If this project saves you from a missed renewal, please consider giving it a ⭐ **Star** — it is the biggest motivation for keeping it updated.

## 📑 Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🌐 Live Demo](#-live-demo)
- [🚀 Quick Start](#-quick-start)
- [⚙️ Configuration](#️-configuration)
- [💾 Backup & Restore](#-backup--restore)
- [🔌 API Reference](#-api-reference)
- [🔄 Updating](#-updating)
- [📝 FAQ](#-faq)
- [🗂️ Project Structure](#️-project-structure)
- [🧪 Development & Testing](#-development--testing)
- [🤝 Contributing](#-contributing)

---

## ✨ Features

### 🧭 Subscription management

- **Three views**: [≡ List] for fast scanning / [⊞ Cards] for relaxed browsing / [📅 Calendar] to see every payment day of the month at a glance.
- **Search + category filter**: find a subscription by name, note or category in seconds.
- **Flexible billing cycles**: day / month / year with a custom cycle value; the expiry date can be auto-calculated from the start date + cycle.
- **Price & currency**: CNY / USD / EUR / GBP / JPY / HKD / TRY and more, plus a free tier and an auto-renew flag.
- **Lunar calendar**: expiry dates can be shown with the Chinese lunar date.
- **Import & export**: export to JSON / CSV, batch-import from JSON — your data is never locked in.

### 📊 Smart statistics

- **Live dashboard**: expiring in 7 days, expiring this month, this month's cost and estimated yearly cost, all on one screen.
- **Multi-currency conversion**: amounts are converted to CNY using built-in fixed rates (USD 7.2, EUR 7.8, GBP 9.1, JPY 0.048, HKD 0.92, TRY 0.22, etc.) for estimation only — these are not live exchange rates.
- **Clear expiry status**: active / paused subscriptions and days-left highlighted by urgency.

### 🤖 Renewal reminders (real backend push)

- **⏰ Three-stage reminders**: N days before expiry, on the expiry day itself, and daily for 1–3 days after expiry — so a renewal is never missed.
- **📢 Multiple channels**: scheduled reminders support Telegram, WeChat Work (group bot), Bark (iOS) and Webhook. Email (SMTP) can be configured and test-sent from the Settings page.
- **🕘 Scheduled checks**: runs automatically once a day at 09:00 Beijing time (01:00 UTC) by default; the Cron expression is customizable in Settings.
- **🔗 External trigger**: after setting an API Token, `POST /api/notify/{token}` (GET also works) lets an external scheduler such as Cloudflare Workers or Uptime Kuma trigger a check.
- **🧪 Per-subscription test**: send a test notification for any single subscription to verify a channel before relying on it.
- **🛡️ Health monitoring**: the frontend continuously checks backend health and warns immediately when the server is offline.

### 🎨 Visual experience

- **10 themes**: Light, Dark, Space, Neon, Candy, Sakura, Ocean, Cyber, Cartoon, and Follow System.
- **PWA support**: add it to your phone's home screen and use it like a native app, with offline caching.
- **Automatic weather**: shows local weather automatically by IP (wttr.in first, vvhan as fallback).
- **Responsive layout**: adapts to desktop, tablet and phone; narrow screens switch to a card layout automatically.

### 💾 Data safety

- **One-click backup**: download the whole SQLite database file (`subscription.db`) from the Settings page.
- **Self-hosted**: SQLite storage on your own server — no third-party cloud, your private data never leaves your machine.
- **No default password**: on first start a random admin password is generated and printed only once in the startup log; registration is disabled by default.

---

## 📸 Screenshots

| ☀️ Light | 🌙 Dark |
| :---: | :---: |
| ![Light](docs/images/dashboard_light.png) | ![Dark](docs/images/dashboard_dark.png) |

### ⚙️ Settings / notification setup

| ☀️ Light | 🌙 Dark |
| :---: | :---: |
| ![Settings Light](docs/images/settings_light.png) | ![Settings Dark](docs/images/settings_dark.png) |

---

## 🌐 Live Demo

> 🌐 **Live demo: [https://sub-mgr.199060.xyz](https://sub-mgr.199060.xyz)** (preloaded with demo data — try every feature right away; demo data is for trying only, do not enter real keys in the demo instance)
>
> You can also spin up a demo instance with sample data locally in 30 seconds:

```bash
docker run -d \
  --name laowang-subscription-demo \
  -p 3001:3001 \
  -e TZ=Asia/Shanghai \
  -e PORT=3001 \
  -e JWT_SECRET=demo-only-change-me \
  -e DEMO_DATA=1 \
  ghcr.io/tony-wang1990/laowang-subscription:main
```

Then check the startup log for the random admin password and log in to try everything (sample data is for trying out only — do not enter real secrets into a demo instance):

```bash
docker logs laowang-subscription-demo
# Open http://localhost:3001
```

---

## 🚀 Quick Start

Built with **Node.js + SQLite + Vue**, the project needs persistent storage (a database file) and a long-running process (Cron jobs), so **Docker is the recommended way to deploy it**.

### ✅ Supported platforms

- **VPS / cloud servers**: fully supported (Ubuntu, Debian, CentOS, etc.)
- **Architectures**: **AMD64 (x86)** and **ARM64** (e.g. Oracle ARM, Raspberry Pi) both work
- **Container platforms**: Docker, Zeabur and other platforms with persistent storage

### ❌ Not supported

- **Cloudflare Workers / Pages**: no persistent filesystem — data would be lost on restart
- **Vercel / Netlify**: serverless cannot run persistent Cron jobs

---

### Option 1: Docker run (easiest)

Copy and paste into your server terminal:

```bash
docker run -d \
  --name laowang-subscription \
  -p 3001:3001 \
  --restart always \
  -v $(pwd)/database:/app/database \
  -e TZ=Asia/Shanghai \
  -e PORT=3001 \
  -e JWT_SECRET=replace-with-a-long-random-string \
  ghcr.io/tony-wang1990/laowang-subscription:main
```

> **Note**: v1.5.0 listens on port **3001** by default. After the first start, get the random admin password (username `admin`) from the logs and change it right after logging in:
>
> ```bash
> docker logs laowang-subscription
> ```

### Option 2: Docker Compose one-command deploy (recommended for long-term use)

The repo ships a ready-to-use [`docker-compose.yml`](docker-compose.yml) — deploy with one command:

```bash
# 1. Clone the repo
git clone https://github.com/tony-wang1990/laowang-subscription.git
cd laowang-subscription

# 2. Generate and set the JWT secret (required in production,
#    otherwise every restart invalidates all logins)
export JWT_SECRET=$(openssl rand -hex 32)

# 3. Start with one command
docker compose up -d

# 4. Follow the logs to get the random admin password
docker compose logs -f
```

> You can also put `JWT_SECRET` in a `.env` file in the same directory — Compose reads it automatically. To try it with sample subscriptions first, add `export DEMO_DATA=1` before starting.
>
> Then open `http://<server-IP>:3001`.

### Option 3: Local development / manual deploy

Requires Node.js >= 20 (matching the `engines` field in `package.json`):

```bash
# 1. Install dependencies
npm install

# 2. Start frontend + backend together
npm run dev

# Open http://localhost:5173 (dev mode) or http://localhost:3001 (production mode)
```

Manual production deploy:

```bash
npm run build   # build the frontend
npm start       # start the backend (server/index.js); it serves the built frontend
```

---

## ⚙️ Configuration

### Environment variables

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | No | 3001 | Listening port (`WEB_PORT` overrides it on platforms like Zeabur) |
| `WEB_PORT` | No | — | Platform-injected port, takes precedence over `PORT` |
| `TZ` | No | UTC | System timezone — **set it to Asia/Shanghai** so reminders fire at the right time |
| `JWT_SECRET` | No | random | Secret used to sign login tokens. Set a long fixed string in production; otherwise a random one is generated on every start and existing logins expire |
| `DATA_DIR` | No | `./database` | SQLite database directory |
| `DEMO_DATA` | No | `0` | Set to `1` to seed sample subscriptions on first start; off by default, an empty database stays empty |

### Notification channels (Settings page)

| Channel | What to fill in | Notes |
| :--- | :--- | :--- |
| Telegram | Bot Token, Chat ID | Create a bot with @BotFather; one-click test in Settings |
| Bark (iOS) | Bark Server URL | e.g. `https://api.day.app/YourKey/`; one-click test in Settings |
| WeChat Work | Webhook Key | The `key=` part of a WeChat Work group bot webhook; one-click test in Settings |
| Webhook | Webhook URL | Receives expiry reminders as JSON — plug in your own service, Feishu or DingTalk; one-click test in Settings |
| Email (SMTP) | SMTP host, port, sender, password/app code, recipient | QQ Mail: `smtp.qq.com:465` + app code; Gmail: `smtp.gmail.com:465`; one-click test in Settings |

Two more settings worth knowing:

- **Reminder time**: the Cron expression in Settings (UTC), default `0 1 * * *` — every day at 09:00 Beijing time. For 08:00 Beijing time, use `0 0 * * *`.
- **API Token**: the "Third-party API access token" in Settings. Once set, `POST /api/notify/{token}` (GET also works) triggers a check from an external scheduler such as Cloudflare Workers or Uptime Kuma.

### 🔐 Security notes

- **First start**: when the users table is empty, an `admin` account is created automatically with a random strong password, **printed only once in the startup log**. Log in and change it immediately (Settings → Admin account; current password required, new password at least 8 characters). There is no default password.
- **Registration is closed**: `POST /api/auth/register` only works when there are zero users; otherwise it returns 403.
- **Settings are masked**: `GET /api/settings` only reports whether Token / password / secret fields are configured — never their values. To change a secret, re-enter it; leaving it blank keeps the current value. `POST /api/settings` only accepts known fields and returns 400 for unknown ones.
- **Always set `JWT_SECRET`**: use a long random string in production and never copy the example value.
- **Keep your backup safe**: `subscription.db` contains all your subscription data — do not share it publicly.

---

## 💾 Backup & Restore

| Action | How |
| :--- | :--- |
| Back up the database | One-click download in Settings, or copy `database/subscription.db` from the server |
| Export JSON / CSV | The "📤 Export" button on the dashboard (JSON has full fields; CSV opens in Excel) |
| Import subscriptions | The "📥 Import" button on the dashboard — pick a previously exported JSON file (adds new entries, never overwrites existing ones) |
| Restore the database | Stop the container → put the backed-up `subscription.db` back into the `database/` directory → start again |

---

## 🔌 API Reference

Authenticated requests need `Authorization: Bearer <token>` (except `/api/health` and `/api/notify/:token`).

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/health` | GET | Health check, returns status and version |
| `/api/auth/login` | POST | Log in, returns a JWT (valid 7 days) |
| `/api/auth/register` | POST | Only works with zero users, otherwise 403 |
| `/api/auth/change-password` | POST | Change password; current password required, new password ≥ 8 chars |
| `/api/subscriptions` | GET | List subscriptions, supports `?search=` and `?category=` |
| `/api/subscriptions` | POST | Create a subscription (`name` and `expire_date` required) |
| `/api/subscriptions/:id` | PUT | Update a subscription |
| `/api/subscriptions/:id` | DELETE | Delete a subscription |
| `/api/subscriptions/:id/test` | POST | Send a test notification for one subscription |
| `/api/subscriptions/export/json` | GET | Export all subscriptions as JSON |
| `/api/subscriptions/export/csv` | GET | Export all subscriptions as CSV (with BOM, so Chinese renders correctly in Excel) |
| `/api/subscriptions/import/json` | POST | Batch-import subscriptions from JSON |
| `/api/settings` | GET / POST | Read / save settings (secrets are masked) |
| `/api/settings/test-telegram` | POST | Test Telegram notification |
| `/api/settings/test-bark` | POST | Test Bark notification |
| `/api/settings/test-webhook` | POST | Test Webhook notification |
| `/api/settings/test-wechat` | POST | Test WeChat Work notification |
| `/api/settings/test-email` | POST | Test email notification |
| `/api/settings/trigger-renew` | POST | Manually trigger one expiry-reminder check |
| `/api/settings/backup` | GET | Download the SQLite database backup |
| `/api/notify/:token` | POST / GET | Trigger an expiry-reminder check with an API Token |

---

## 🔄 Updating

Docker users can use Watchtower for automatic updates, or update manually:

```bash
docker pull ghcr.io/tony-wang1990/laowang-subscription:main
docker stop laowang-subscription
docker rm laowang-subscription
# ...then run the docker run command above again (the database lives in the mounted volume, so it is kept)
```

> Back up the database first (one-click download in Settings). The database file is separate from the image, so a normal update does not lose data.

Full release history: [CHANGELOG.md](CHANGELOG.md).

---

## 📝 FAQ

**Q: Why can't I use Cloudflare / Vercel?**
A: The project stores your private data in a SQLite file. Serverless platforms wipe the filesystem on restart (data loss) and cannot keep Cron jobs running for notifications. Use a cheap VPS instead — your data stays safer.

**Q: What is the login account and password on first start?**
A: On first start the service prints a randomly generated admin password once in the log (username `admin`). Log in and change it immediately. There is no default password; if you missed the log, delete `database/subscription.db` and restart to generate a new one (this wipes all data).

**Q: I clicked Save and nothing happened?**
A: Check for a red "offline" warning at the top of the page. If it is there, check the container logs. Since v1.5.0 the port is 3001 — make sure your firewall allows it.

**Q: My login expired after restarting the container?**
A: Without a fixed `JWT_SECRET`, a random one is generated on every start and all old tokens expire. Set a long random string via `docker run -e JWT_SECRET=...` or in the Compose environment.

**Q: When are reminders sent?**
A: By default the check runs once a day at 09:00 Beijing time (Cron `0 1 * * *`, in UTC). Change the Cron expression in Settings to adjust it — note that the expression is evaluated in UTC.

**Q: Why haven't I received email reminders?**
A: The email channel is currently for SMTP configuration and test sending in Settings; scheduled automatic reminders go through Telegram / Bark / WeChat Work / Webhook. Use "Test email notification" to verify your SMTP settings.

**Q: Where is my data? How do I migrate?**
A: In the SQLite file `database/subscription.db`. To migrate, copy the whole `database` directory to the new server — or use JSON export / import.

**Q: Can multiple people share one instance?**
A: It is a single-admin personal self-hosted service with no multi-user system — best for personal or family use.

---

## 🗂️ Project Structure

```
laowang-subscription/
├── server/                 # Node.js + Express backend
│   ├── index.js            # Entry: route mounting, health check, external trigger API
│   ├── db.js               # SQLite init, schema migration, random admin account
│   ├── schema.sql          # users / subscriptions / settings tables
│   ├── config.js           # JWT_SECRET (env var, or randomly generated at startup)
│   ├── routes/             # auth / subscriptions / settings endpoints
│   ├── services/           # Telegram / Bark / Webhook / WeChat Work / Email
│   └── cron/checker.js     # Daily expiry check and reminder push
├── src/                    # Vue 3 + Vite frontend
│   ├── views/              # Dashboard (list/card/calendar) / Settings / Login
│   ├── components/         # Subscription edit modal, etc.
│   └── router/             # Route guard (redirect to login when unauthenticated)
├── docs/images/            # README screenshots
├── docker-compose.yml      # One-command deploy
├── Dockerfile              # Multi-stage build, amd64/arm64, runs as non-root
├── CHANGELOG.md            # Release history
└── test-security.js        # Minimal security regression tests (registration limit / password change / settings masking)
```

## 🧪 Development & Testing

```bash
npm run dev      # Start frontend + backend together (frontend :5173, backend :3001)
npm run build    # Build the frontend
npm start        # Start the backend in production mode
node test-security.js   # Security regression tests: registration limit, password-change rules, settings masking/whitelist
```

Tech stack: Vue 3 + Vite + Pinia + vue-router / Express 4 + SQLite (sqlite3) / node-cron / axios / nodemailer / lunar-javascript (lunar calendar) / vite-plugin-pwa.

## 🤝 Contributing

Issues and PRs are welcome:

- Found a bug? Use the issue template in the repo and describe the reproduction steps, expected result and actual result.
- Want a feature? Open an issue to discuss the direction first, so no work goes to waste.
- Code style: follow the existing style; keep changes small and focused on one problem.

---

Copyright © 2024-2025 LaoWang. MIT License.
