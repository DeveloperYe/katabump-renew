# katabump-renew

**KataBump 主账号（ye haolin）续期专用仓库。public、非 fork。**
2026-12-21 从 `DeveloperYe/katabump` 迁出的独立替代仓库。

## 为什么单独建

旧仓库 `DeveloperYe/katabump` 是 public fork。2026-12-20 UTC 起 GitHub 返回
`422 Actions has been disabled for this repository`（`actions/permissions` 仍显示 enabled、workflow 仍 active），
12-20 全天 0 次运行；这与 GitHub 上公开 fork 的已知问题一致（community discussions #210951 / #209968）。
同账号的 `katabump-alt`（private、非 fork）Actions 正常，因此这里重建为 **非 fork 的 public 仓库**。

## 当前状态（2026-12-21）

- 主账号服务器 `6b09912867b6` 原到期 2026-12-21；用户已于 2026-12-20 手动 Renew，按每 4 天规则新到期日应为 **2026-12-25**，下次窗口约 **2026-12-24**。
- `USERS_JSON` 已于 2026-12-21 05:39 UTC 写入本仓库（旧仓库的 secret 无法读出，是重新写入的，不是复制）。
- 2026-12-18 起 GitHub Actions 出口被 Cloudflare Turnstile 拒绝（token=0、交互式验证 failure），**还必须配一个非 GitHub 出口的 `HTTP_PROXY`**，否则登录仍会失败。
- 因此自动续期目前仍不能成功；到期前请以手动 Renew 兜底。

## Secrets

在 Settings → Secrets and variables → Actions 添加：

| 名称 | 格式 | 说明 |
|---|---|---|
| `USERS_JSON` | `[{"username":"主账号邮箱","password":"主账号密码"}]` | **必填**；只放主账号这一个 |
| `HTTP_PROXY` | `http://host:port` 或 `http://user:pass@host:port` | 当前必填（Turnstile 挡 GitHub 出口）；需与 alt 不同出口 |
| `TG_BOT_TOKEN` / `TG_CHAT_ID` | — | 可选，Telegram 通知 |

不要把凭据写进任何文件或 commit；只放 Secrets。

当前：`USERS_JSON` 已配置；`HTTP_PROXY` 未配置。

## 运行

- Workflow：`.github/workflows/renew-daily.yml`（`Katabump Auto Renew (Scheduled)`）
- cron（UTC）：01:23 / 07:23 / 13:23 / 19:23（北京时间 09:23 / 15:23 / 21:23 / 03:23）
- 也可 Actions → Run workflow 手动触发。
- 续期窗口/结果以 KataBump 面板的到期日与脚本的 Issue 报告为准；**不要只信 workflow 的绿勾**：`action_renew.js` 在登录失败时仍退出 0（待修），且未到窗口时可能误报成功（待修）。
- `Keepalive heartbeat` 每天 push `status/last-scheduled-run.txt`，防公开仓库 60 天无活动被停用 schedule。
- Workflow permissions 设为 `Read and write`（本仓库 API 已设置；workflow 里也有 `contents: write` / `issues: write`）。

## 文件来源

以下文件与旧主仓库 `DeveloperYe/katabump@main` **逐字节一致**（2026-12-21 抓取）：

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `action_renew.js` | 31,598 B | `3018BA527E5A923DF393BABAE13DED1A29A54A97D9AA51D5E91EC35B96904B8F` |
| `.github/workflows/renew-daily.yml` | 2,551 B | `88D7BDD47D4A6E7FC70D2EFF030D6245A7B79996323ACD08FA9F7896421913D4` |
| `package.json` | 384 B | `66BD8333AC6A6BFD4AFE0831B7EB2056BA74808B9E6A588AC767E73111A0D425` |
| `login.json.template` | 134 B | `7824C49EB62A149E73CDCB0811067CADCB1AC11D3314AD9D3176412A17B77568` |
| `.gitignore` | 73 B | `2A58C1780D2D56E5D6353571F8454A2A0D1DA50C8CDA63CAB6DFF74838F1EC57` |
| `status/last-scheduled-run.txt` | 11 B | `9E032016BE8B9322AD44F40634DF0EA9D2B8D4D82F25593113F645715F921059` |

未迁移：旧仓库的 `README.md` / `README_EN.md`（上游说明）、`renew.js`、`start_chrome.bat`、`changelog.md`、已禁用的旧 workflow `renew.yml`——这些都不参与当前云端续期。
旧仓库 `DeveloperYe/katabump` 保留不删；若 GitHub Support 恢复其 Actions，仍可作为备份。

## 注意

- 不要改成 fork；非 fork 是它能正常用 Actions 的前提。
- 不要把仓库改成 private：private 会计入 Actions 分钟数；当前 public 免费。
- 新仓库与 `katabump-alt` 是两个账号、两个出口，不要合并。
