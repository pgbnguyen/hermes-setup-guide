# Hermes Setup — DeepSeek Flash + Obsidian Workflow

> Hướng dẫn thiết lập **Hermes Agent** tối ưu chi phí với model **DeepSeek Flash** (qua OpenRouter),
> và cách dùng **Obsidian** để quản lý agent. — Bilingual: [Tiếng Việt](#tiếng-việt) · [English](#english)

---

## Tiếng Việt

Hermes là một personal AI agent chạy trên CLI, messaging gateway (Telegram, Discord, Slack…), TUI và desktop app.
Nó học giữa các phiên (memory + skills), giao việc cho subagent, chạy tác vụ theo lịch và điều khiển terminal + browser thật.

### Bộ tài liệu

| Tài liệu | Nội dung |
| --- | --- |
| [`docs/cost.vi.md`](docs/cost.vi.md) | Thiết lập Hermes với DeepSeek Flash, tối ưu chi phí từng token |
| [`docs/obsidian.vi.md`](docs/obsidian.vi.md) | Dùng Obsidian quản lý Hermes: checkpoint, bộ nhớ, kanban, cron |

### Cài đặt nhanh

```bash
# 1. Cài Hermes (xem docs chính thức tại https://hermes-agent.nousresearch.com/docs)
# 2. Đặt model mặc định rẻ trong ~/.hermes/config.yaml:
model:
  default: deepseek/deepseek-v4-flash-0731
  provider: openrouter
  base_url: https://openrouter.ai/api/v1
# 3. Đặt API key trong .env: OPENROUTER_API_KEY=sk-...
```

> ⚠️ Không commit `api_key` / `.env` / token. Dùng placeholder `OPENROUTER_API_KEY`.

---

## English

Hermes is a personal AI agent that runs the same core across a CLI, a messaging gateway
(Telegram, Discord, Slack…), a TUI, and a desktop app. It learns across sessions (memory + skills),
delegates to subagents, runs scheduled jobs, and drives a real terminal and browser.

### Docs

| Doc | What it covers |
| --- | --- |
| [`docs/cost.en.md`](docs/cost.en.md) | Hermes setup with DeepSeek Flash, per-token cost optimization |
| [`docs/obsidian.en.md`](docs/obsidian.en.md) | Managing Hermes with Obsidian: checkpoints, memory, kanban, cron |

### Quick start

```bash
# 1. Install Hermes (official docs: https://hermes-agent.nousresearch.com/docs)
# 2. Set a cheap default model in ~/.hermes/config.yaml:
model:
  default: deepseek/deepseek-v4-flash-0731
  provider: openrouter
  base_url: https://openrouter.ai/api/v1
# 3. Put your key in .env: OPENROUTER_API_KEY=sk-...
```

> ⚠️ Never commit `api_key` / `.env` / tokens. Use the `OPENROUTER_API_KEY` placeholder.