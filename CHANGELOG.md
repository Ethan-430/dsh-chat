# 更新日志

本文件记录用户可见的变更与重要修复。完整里程碑记录见 `DSH-CHAT-DESIGN.md §10`。

## 2026-11-30 — Tailscale 长期私网通道升级为内网 HTTPS

- **Tailscale tailnet 内网 HTTPS 升级**：启用 MagicDNS HTTPS 证书并通过 `tailscale serve --bg 8000` 将服务反代至仅 tailnet 可达的 HTTPS 443 端口（保持关闭 Funnel、Tailscale SSH，不向公网暴露），支持手机浏览器麦克风录音与 PWA「添加到主屏幕」。
- **开机自启与网络隔离**：Tailscale 节点启用 `unattended` 无人值守模式，Windows 防火墙新增仅放行 Tailscale 网段的 `TCP 8000` 专用规则；与本机 Redis / 后端 / IndexTTS / TTS worker 自启联动。

## 2026-11-27 — AI 语音链路端到端验证与修复

- **修复 `/api/voice/status` 路由遮蔽**：`GET /status` 原先注册在 `GET /{message_id}` 之后，`"status"` 被当作消息 ID 做 int 解析导致永远 422；已把 `/status` 提前注册并加注释防回退。
- **AI 语音全链路验证通过（14/14）**：`[SPEAK:VOICE]` 语音轮零 delta → `dsh:done pending` → worker 推给本机 IndexTTS（CUDA，theresa_raw 音色）合成 → 回传 `ready` → 完整下载（audio/wav）与 Range 206（iOS Safari 兼容）→ 未登录 401 → 连续第二轮被 `voice_gap_turns` 护栏降级为文字不进合成。
- **护栏语义单元验证 5/5**：`recent_ai_voice_count` 的窗口口径（3 条内含 pending/ready 即拦截、滑出窗口放行）与 `voice_max_chars` 超长拦截均符合设计。
- 顺带验证 worker 断线自动重连：测试实例重启后 worker 3 秒内自动恢复连接并继续领活。

## 2026-11-27 — 特蕾西娅人设上线与主源码回合

- **DSH 人设升级为「特蕾西娅」**：默认人设与硬规则从「毒舌群友」切换为温柔坚定的巴别塔魔王人设（候选文案见 `persona征集/`），触发提示同步调整语气。
- **@ 必叫硬约束**：mention 场景的决策协议不再提供 `[SILENT]` 选项，从根上杜绝必回场景的概率性沉默。
- **旧人设静默升级**：`ai_params` 表里仍是旧版默认人设字面值的群自动升级到新人设，群主自定的文本原样保留（`LEGACY_PERSONAS`）。
- **一次性维护开关**：新增 `DSH_PURGE_ON_START`（`""` / `messages` / `all`），用于清空测试期数据；清理完必须从 `.env` 删除。
- **主源码回合**：以上改动此前只存在于发布副本 `deploy-v3/`，现已回合 `backend/` 并按 `PERSONA.md` 同步清单更新文档；四套回归（37 + 18 + 109 + 60 项）全过。

## 2026-11-18 — 真实联调与发布加固

- **真实 DeepSeek 联调打通**：Key 配置后工厂自动从 Mock 切换为 DeepSeek；流式输出与 `[SPEAK]/[SILENT]` 协议验证通过。
- **修复「DSH 每句都回」的语感退化**：加入「潜水是常态、发言是例外」的强先验，可沉默场景沉默率从 0/6 恢复到约 50%，必回场景零回退。
- **修复鉴权头被网关改写**：新增 `X-DSH-Token`（优先）兼容标准 `Authorization: Bearer`；解决分享网关下注册后立即掉登录的问题。
- **修复 Socket join 竞态**：消息早于 join 完成时给 1.5 秒宽限，只提示重试而不踢用户下线。
- **修复 Service Worker 缓存中毒**：SW 改为自毁型，只清理历史缓存并注销自身，不再拦截请求；入口 HTML / `sw.js` 设置 `no-store`。
- **静态托管加 SPA 兜底**：未知路径返回入口页而非纯文本 `Not Found`；未知 `/api/*` 仍返回 JSON 404。
- **测试隔离加固**：端到端测试强制 `DSH_ADAPTER=mock`，避免 `.env` 有真实 Key 时误调 API。
- 回归：32 + 109 + 60 项全过；真实浏览器端到端测试（群主 / 成员）通过。

## 2026-11-17 — D8–D9 真实 harness 接入

- 新增 `DeepSeekAdapter`（OpenAI 兼容流式）与可插拔工厂 `get_adapter()`。
- Mock / DeepSeek 契约一致；假 HTTP 专项 32 项与既有回归全过。

## 2026-11-12 — D5–D7 发言调度器

- 基于 Redis 实现触发 / 冷却 / 连续发言上限状态机。
- DSH 自己通过控制符裁决是否发言；`[SILENT]` 不落库、不广播。
- 前端实现「DSH 正在输入…」与逐字草稿气泡。
- 调度器专项 60 项通过。

## 2026-11-08 — 账号体系与安全加固

- 引入注册 / 登录 / 三级权限（群主 / 管理员 / 成员）、禁言 / 踢出 / 恢复、群公告、改密与登录限流。
- 密码用 `scrypt` 加盐哈希；令牌只存哈希；所有受保护接口回查数据库。
- AI 参数改为群主专属；搜索、导出、撤回加权限校验。
- 新增成员面板、搜索面板、导出菜单与 AI 参数面板。
- Tailscale 加固清单落地：不开 Funnel，Redis 仅内网，密钥不进镜像。

## 2026-11-07 — D1–D4 聊天内核

- SQLite 消息持久化、Socket.IO 实时消息与在线状态。
- 关键词搜索（参数化 + 通配符转义）与 JSON / Markdown 导出。

## 2026-11-01 — 规格收敛

- 锁定产品决策：DSH 为第五个平等参与者、无主题闲聊、4~N 人、SQLite + Tailscale、两周最小原型。
- 产出 `DSH-CHAT-SPEC.md` 与量化验收标准。
