# 🐻 老王订阅管理系统 (LaoWang Subscription)

> **专为个人打造的订阅费用与到期管理神器**
>
> 告别 Excel，用最优雅的方式管理你的 Netflix、Spotify、域名、服务器 VPS 等周期性支出。只有真正的后端服务，才能提供真正的到期推送提醒！

[![Version](https://img.shields.io/badge/version-v1.5.0-blue?style=flat-square)](https://github.com/tony-wang1990/laowang-subscription/releases)
[![GitHub Stars](https://img.shields.io/github/stars/tony-wang1990/laowang-subscription?style=flat-square)](https://github.com/tony-wang1990/laowang-subscription/stargazers)
[![Docker Support](https://img.shields.io/badge/docker-arm64%20%2F%20amd64-green?style=flat-square)](https://github.com/tony-wang1990/laowang-subscription/pkgs/container/laowang-subscription)
[![Node](https://img.shields.io/badge/node-%3E%3D20-brightgreen?style=flat-square)](package.json)
[![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)

📖 **English version: [README_EN.md](README_EN.md)**

如果这个项目帮你省下了续费的冤枉钱，欢迎点右上角 ⭐ **Star** 支持一下 —— 你的 Star 是这个项目持续更新的最大动力。

## 📑 目录

- [✨ 功能亮点](#-功能亮点)
- [📸 界面预览](#-界面预览)
- [🌐 在线演示](#-在线演示)
- [🚀 快速开始](#-快速开始)
- [⚙️ 配置说明](#️-配置说明)
- [💾 数据备份与恢复](#-数据备份与恢复)
- [🔌 API 一览](#-api-一览)
- [🔄 如何更新](#-如何更新)
- [📝 常见问题 (FAQ)](#-常见问题-faq)
- [🗂️ 项目结构](#️-项目结构)
- [🧪 本地开发与测试](#-本地开发与测试)
- [🤝 贡献](#-贡献)

---

## ✨ 功能亮点

### 🧭 订阅管理

- **三种视图随意切**：[≡ 列表模式] 高效扫视 / [⊞ 卡片模式] 沉浸浏览 / [📅 日历视图] 按月直观查看每天的付款计划。
- **搜索 + 分类筛选**：按名称、备注、分类快速定位订阅。
- **周期灵活**：支持按天 / 月 / 年计费，周期数值自由填；到期日支持一键按开始日 + 周期自动计算。
- **价格与币种**：支持 CNY / USD / EUR / GBP / JPY / HKD / TRY 等多币种与免费项，自动续费标记一目了然。
- **农历显示**：到期日可同步显示农历日期，符合国人习惯。
- **导入导出**：支持 JSON / CSV 导出，JSON 批量导入，换机器、换部署都不怕数据搬不走。

### 📊 智能统计

- **实时仪表盘**：7 天内到期、本月到期、本月费用、年度预估，一屏看清。
- **多币种折算**：按内置固定汇率统一折算成人民币估算（USD 7.2、EUR 7.8、GBP 9.1、JPY 0.048、HKD 0.92、TRY 0.22 等，仅供参考，不是实时汇率）。
- **到期状态一目了然**：正常 / 已停用、剩余天数按紧急程度变色提醒。

### 🤖 到期提醒（真正的后端推送）

- **⏰ 三阶段提醒**：提前 N 天提醒、到期当天提醒、过期后 1–3 天每天再提醒一次，绝不错过续费日。
- **📢 多渠道推送**：定时自动提醒支持 Telegram、微信（企业微信群机器人）、Bark（iOS）、Webhook；邮件（SMTP）可在设置页配置并一键发送测试邮件。
- **🕘 定时任务**：默认每天北京时间 09:00（UTC 01:00）自动检查一次，Cron 表达式可在设置页自定义。
- **🔗 外部触发**：配置 API Token 后，可用 `POST /api/notify/{token}` 从 Cloudflare Workers、Uptime Kuma 等外部定时器手动触发检查。
- **🧪 单条测试**：每条订阅都能一键发送测试通知，先验证通道通不通，再放心等提醒。
- **🛡️ 状态监测**：前端实时检测后台健康状态，断网即报警，防丢失。

### 🎨 极致的视觉体验

- **10 种主题**：浅色、深色、太空、霓虹、糖果、少女、海洋、科幻、卡通、跟随系统，总有一款对味。
- **PWA 支持**：可添加至手机桌面，像原生 App 一样流畅使用，支持离线缓存。
- **自动天气**：根据 IP 自动显示当地实时天气（wttr.in 为主，vvhan 为备用源）。
- **响应式布局**：桌面、平板、手机自适应，窄屏自动切换为卡片式布局。

### 💾 数据安全

- **一键备份**：设置页一键下载 SQLite 数据库文件（`subscription.db`），数据完全掌握在自己手里。
- **自托管**：SQLite 本地存储，不依赖任何第三方云服务，隐私数据不出自己的服务器。
- **无默认口令**：首次启动自动生成随机管理员口令，仅在启动日志中打印一次，注册接口默认关闭。

---

## 📸 界面预览

| ☀️ 浅色主题 (Light) | 🌙 深色主题 (Dark) |
| :---: | :---: |
| ![Light](docs/images/dashboard_light.png) | ![Dark](docs/images/dashboard_dark.png) |

### ⚙️ 设置页 / 通知配置

| ☀️ 浅色主题 (Light) | 🌙 深色主题 (Dark) |
| :---: | :---: |
| ![Settings Light](docs/images/settings_light.png) | ![Settings Dark](docs/images/settings_dark.png) |

---

## 🌐 在线演示

> 🌐 **在线演示站：[https://sub-mgr.199060.xyz](https://sub-mgr.199060.xyz)**（内置演示数据，可直接体验全部功能；演示数据仅用于体验，请勿在演示实例中填入真实密钥）
>
> 也可以在本地 30 秒跑一个带演示数据的实例：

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

启动后查看初始管理员口令并登录体验（演示数据仅用于体验，请勿在演示实例中填入真实密钥）：

```bash
docker logs laowang-subscription-demo
# 打开 http://localhost:3001
```

---

## 🚀 快速开始

本项目基于 **Node.js + SQLite + Vue** 开发，依赖持久化存储（数据库）和常驻进程（Cron 定时任务），因此**最推荐使用 Docker 部署**。

### ✅ 支持平台

- **VPS / 云服务器**：完全支持（Ubuntu、Debian、CentOS 等）
- **架构支持**：**AMD64 (x86)** 和 **ARM64**（如 Oracle 甲骨文 ARM、树莓派）均完美运行
- **容器平台**：Docker、Zeabur 等支持持久化存储的平台

### ❌ 不支持平台

- **Cloudflare Workers / Pages**：不支持（无持久化文件系统，重启会丢数据）
- **Vercel / Netlify**：不支持（Serverless 无法运行持久化 Cron 任务）

---

### 方式一：Docker 一键运行（推荐新手）

直接复制以下命令到服务器终端即可：

```bash
docker run -d \
  --name laowang-subscription \
  -p 3001:3001 \
  --restart always \
  -v $(pwd)/database:/app/database \
  -e TZ=Asia/Shanghai \
  -e PORT=3001 \
  -e JWT_SECRET=请替换为长随机字符串 \
  ghcr.io/tony-wang1990/laowang-subscription:main
```

> **注意**：v1.5.0 版本默认端口为 **3001**。首次启动后用以下命令查看随机管理员初始口令（账号 `admin`），登录后请立即修改密码：
>
> ```bash
> docker logs laowang-subscription
> ```

### 方式二：Docker Compose 一键部署（推荐长期使用）

仓库自带开箱即用的 [`docker-compose.yml`](docker-compose.yml)，一行命令完成部署：

```bash
# 1. 拉取仓库
git clone https://github.com/tony-wang1990/laowang-subscription.git
cd laowang-subscription

# 2. 生成并设置 JWT 密钥（生产环境必填，否则每次重启后登录都会失效）
export JWT_SECRET=$(openssl rand -hex 32)

# 3. 一键启动
docker compose up -d

# 4. 查看启动日志，获取随机管理员初始口令
docker compose logs -f
```

> 也可以把 `JWT_SECRET` 写进同目录的 `.env` 文件，Compose 会自动读取。想先看演示数据再决定？启动前加一步 `export DEMO_DATA=1` 即可灌入示例订阅。

部署完成后访问 `http://<服务器IP>:3001`。

### 方式三：本地开发 / 手动部署

需 Node.js >= 20（与 `package.json` 的 `engines` 一致）：

```bash
# 1. 安装依赖
npm install

# 2. 启动服务（同时启动前端和后端）
npm run dev

# 访问 http://localhost:5173（开发模式）或 http://localhost:3001（生产模式）
```

生产模式手动部署：

```bash
npm run build   # 构建前端
npm start       # 只启动后端（server/index.js），前端由后端托管 dist
```

---

## ⚙️ 配置说明

### 环境变量

| 变量名 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `PORT` | 否 | 3001 | 服务监听端口（Zeabur 等平台可用 `WEB_PORT` 覆盖） |
| `WEB_PORT` | 否 | — | 平台注入端口，优先于 `PORT` |
| `TZ` | 否 | UTC | 系统时区，**强烈建议设置为 Asia/Shanghai** 以保证提醒时间准确 |
| `JWT_SECRET` | 否 | 随机 | 用于签发登录 Token，建议生产环境固定一个长字符串；未设置时每次启动随机生成，已签发的登录会失效 |
| `DATA_DIR` | 否 | `./database` | SQLite 数据库目录 |
| `DEMO_DATA` | 否 | `0` | 设为 `1` 时首次启动灌入演示订阅数据；默认关闭，空库不再自动灌入 |

### 通知渠道配置（设置页）

| 渠道 | 需要填写 | 说明 |
| :--- | :--- | :--- |
| Telegram | Bot Token、Chat ID | 通过 @BotFather 创建机器人后填入；设置页可一键测试 |
| Bark（iOS） | Bark Server URL | 如 `https://api.day.app/YourKey/`；设置页可一键测试 |
| 企业微信 | Webhook Key | 企业微信群机器人的 `key=` 后面那段；设置页可一键测试 |
| Webhook | Webhook URL | 收到 JSON 格式的到期提醒，可接自己的服务 / 飞书 / 钉钉；设置页可一键测试 |
| 邮件（SMTP） | SMTP 服务器、端口、发件人、密码/授权码、收件人 | QQ 邮箱用 `smtp.qq.com:465` + 授权码，Gmail 用 `smtp.gmail.com:465`；设置页可一键测试 |

另外两个常用设置：

- **提醒时间**：设置页的 Cron 表达式（UTC），默认 `0 1 * * *`，即每天北京时间 09:00 检查一次。想改成每天 08:00 检查，就填 `0 0 * * *`。
- **API Token**：设置页的「第三方 API 访问令牌」，配置后可用 `POST /api/notify/{token}`（GET 也支持）从外部定时触发检查，适合配合 Cloudflare Workers、Uptime Kuma 等使用。

### 🔐 安全说明

- **首次启动**：用户表为空时自动创建管理员账号 `admin`，口令为随机生成的强口令，**仅在启动日志中打印一次**。请立即登录并修改密码（设置页 → 管理员账户，需提供当前密码，新密码至少 8 位）。没有任何默认口令。
- **注册接口已关闭**：`POST /api/auth/register` 仅在用户数为 0 时可用；已有用户后一律返回 403。
- **设置接口脱敏**：`GET /api/settings` 对 Token / 密码 / 密钥类字段只返回是否已配置，不返回原始值；修改密钥需重新输入，留空表示不改动。`POST /api/settings` 仅接受已知字段，未知字段返回 400。
- **请务必设置 `JWT_SECRET`**：生产环境请使用长随机字符串，不要照抄示例值。
- **备份文件请妥善保管**：`subscription.db` 里有你的全部订阅数据，不要公开分享。

---

## 💾 数据备份与恢复

| 操作 | 方法 |
| :--- | :--- |
| 备份数据库 | 设置页 → 一键下载，或直接复制服务器上的 `database/subscription.db` |
| 导出 JSON / CSV | 仪表盘右上角「📤 导出」按钮（JSON 含完整字段，CSV 可用 Excel 打开） |
| 导入订阅 | 仪表盘「📥 导入」按钮，选择之前导出的 JSON 文件（只新增，不覆盖已有数据） |
| 恢复数据库 | 停掉容器 → 把备份的 `subscription.db` 放回 `database/` 目录 → 重新启动 |

---

## 🔌 API 一览

登录后请求需携带 `Authorization: Bearer <token>`（`/api/health` 与 `/api/notify/:token` 除外）。

| 接口 | 方法 | 说明 |
| :--- | :--- | :--- |
| `/api/health` | GET | 健康检查，返回运行状态与版本号 |
| `/api/auth/login` | POST | 登录，返回 JWT（7 天有效） |
| `/api/auth/register` | POST | 仅用户数为 0 时可用，否则 403 |
| `/api/auth/change-password` | POST | 改密，需当前密码，新密码 ≥ 8 位 |
| `/api/subscriptions` | GET | 订阅列表，支持 `?search=` 与 `?category=` 筛选 |
| `/api/subscriptions` | POST | 新增订阅（`name`、`expire_date` 必填） |
| `/api/subscriptions/:id` | PUT | 更新订阅 |
| `/api/subscriptions/:id` | DELETE | 删除订阅 |
| `/api/subscriptions/:id/test` | POST | 对单条订阅发送测试通知 |
| `/api/subscriptions/export/json` | GET | 导出全部订阅为 JSON |
| `/api/subscriptions/export/csv` | GET | 导出全部订阅为 CSV（含 BOM，Excel 中文不乱码） |
| `/api/subscriptions/import/json` | POST | 批量导入订阅 JSON |
| `/api/settings` | GET / POST | 读取 / 保存设置（敏感字段脱敏返回） |
| `/api/settings/test-telegram` | POST | 测试 Telegram 通知 |
| `/api/settings/test-bark` | POST | 测试 Bark 通知 |
| `/api/settings/test-webhook` | POST | 测试 Webhook 通知 |
| `/api/settings/test-wechat` | POST | 测试企业微信通知 |
| `/api/settings/test-email` | POST | 测试邮件通知 |
| `/api/settings/trigger-renew` | POST | 手动触发一次到期提醒检查 |
| `/api/settings/backup` | GET | 下载 SQLite 数据库备份 |
| `/api/notify/:token` | POST / GET | 用 API Token 从外部触发到期提醒检查 |

---

## 🔄 如何更新？

使用了 Docker 的用户，推荐使用 Watchtower 自动更新，或者手动执行：

```bash
docker pull ghcr.io/tony-wang1990/laowang-subscription:main
docker stop laowang-subscription
docker rm laowang-subscription
# ...重新运行上面的 docker run 命令（数据库在挂载卷里，不会丢）
```

> 更新前建议先备份一次数据库（设置页一键下载即可）。数据库文件与镜像分离，正常更新不会丢失数据。

查看完整更新记录：[CHANGELOG.md](CHANGELOG.md)。

---

## 📝 常见问题 (FAQ)

**Q: 为什么 Cloudflare / Vercel 不能用？**
A: 本项目使用 SQLite 数据库存储您的隐私数据，Cloudflare 等 Serverless 平台在重启后会清空文件，导致数据丢失；且无法维持定时任务（发通知）。请使用几十块钱一年的 VPS 部署，数据更安全。

**Q: 首次登录用的账号密码是什么？**
A: 首次启动时，服务会在日志里打印一次随机生成的管理员初始口令（账号 `admin`），请立即登录并修改密码。没有任何默认口令；如果错过日志，删除 `database/subscription.db` 后重新启动会重新生成（会清空全部数据）。

**Q: 点击保存没反应？**
A: 检查页面顶部是否有红色“离线”警告。如果有，请检查容器日志。v1.5.0 之后端口改为 3001，请确保您的防火墙放行了 3001 端口。

**Q: 重启容器后登录失效了？**
A: 没有固定 `JWT_SECRET` 时每次启动都会随机生成，旧 Token 全部失效。请在 `docker run -e JWT_SECRET=...` 或 Compose 的环境变量里固定一个长随机字符串。

**Q: 提醒几点发出？**
A: 默认每天北京时间 09:00 检查一次（Cron `0 1 * * *`，UTC 时间）。在设置页修改 Cron 表达式即可调整，注意表达式按 UTC 计算。

**Q: 邮件提醒怎么还没收到？**
A: 邮件通道目前用于设置页的 SMTP 配置与测试发送；定时自动提醒走 Telegram / Bark / 企业微信 / Webhook 四个通道。请先用「测试邮件通知」验证 SMTP 配置是否正确。

**Q: 数据存在哪里？怎么迁移？**
A: 数据在 SQLite 文件 `database/subscription.db` 里。迁移时把整个 `database` 目录拷到新服务器即可；也可以用 JSON 导出 / 导入。

**Q: 支持多人共用吗？**
A: 当前是单管理员的个人自托管服务，不设多用户体系，适合个人或家庭内部使用。

---

## 🗂️ 项目结构

```
laowang-subscription/
├── server/                 # Node.js + Express 后端
│   ├── index.js            # 入口：路由挂载、健康检查、外部触发 API
│   ├── db.js               # SQLite 初始化、建表迁移、随机管理员账号
│   ├── schema.sql          # users / subscriptions / settings 三张表
│   ├── config.js           # JWT_SECRET（环境变量或启动时随机生成）
│   ├── routes/             # auth / subscriptions / settings 三组接口
│   ├── services/           # Telegram / Bark / Webhook / 企业微信 / 邮件
│   └── cron/checker.js     # 每天定时检查到期并推送提醒
├── src/                    # Vue 3 + Vite 前端
│   ├── views/              # Dashboard（列表/卡片/日历）/ Settings / Login
│   ├── components/         # 订阅编辑弹窗等
│   └── router/             # 路由守卫（未登录跳登录页）
├── docs/images/            # README 截图
├── docker-compose.yml      # 一键部署
├── Dockerfile              # 多阶段构建，amd64/arm64，非 root 运行
├── CHANGELOG.md            # 版本更新记录
└── test-security.js        # 最小安全回归测试（注册限制/改密/设置脱敏）
```

## 🧪 本地开发与测试

```bash
npm run dev      # 前后端同时启动（前端 :5173，后端 :3001）
npm run build    # 构建前端
npm start        # 生产模式启动后端
node test-security.js   # 安全回归测试：注册限制、改密规则、设置脱敏/白名单
```

技术栈：Vue 3 + Vite + Pinia + vue-router / Express 4 + SQLite（sqlite3）/ node-cron / axios / nodemailer / lunar-javascript（农历）/ vite-plugin-pwa。

## 🇬🇧 Quick Start (English)

LaoWang Subscription is a self-hosted subscription & renewal reminder manager (Node.js + SQLite + Vue).

```bash
# Docker (recommended)
docker run -d \
  --name laowang-subscription \
  -p 3001:3001 \
  --restart always \
  -v $(pwd)/database:/app/database \
  -e TZ=Asia/Shanghai \
  -e PORT=3001 \
  -e JWT_SECRET=<your-secret> \
  ghcr.io/tony-wang1990/laowang-subscription:main

# Local development (Node.js >= 20)
npm install
npm run dev   # http://localhost:5173 (dev) or http://localhost:3001 (production)
```

On first start, a random admin password is printed **once** in the startup log — log in with it and change it immediately (Settings → Admin account). There is no default password. Registration (`POST /api/auth/register`) is disabled once any user exists. See [CHANGELOG.md](CHANGELOG.md) for v1.5.0 changes.

---

## 致谢

感谢开源社区的交流与反馈。本项目在 [LINUX DO](https://linux.do/) 社区分享，欢迎在社区里讨论订阅管理的使用心得。

## 🤝 贡献

欢迎提 Issue 和 PR：

- 发现 Bug：请用仓库里的 Issue 模板描述复现步骤、期望结果与实际结果；
- 想加功能：建议先开 Issue 讨论，确认方向后再动手，省得白做；
- 代码风格：保持现有风格即可，改动尽量小、只解决一个问题。

---

Copyright © 2024-2025 LaoWang. MIT License.
