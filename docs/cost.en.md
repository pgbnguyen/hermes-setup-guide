# Cost Optimization — Hermes with DeepSeek Flash

## 1. Pick a cheap default model

Use DeepSeek **Flash** (fast/cheap line) instead of Pro for most tasks. Always
**check the live price per request** per model/provider — prices change.

```yaml
# ~/.hermes/config.yaml
model:
  default: deepseek/deepseek-v4-flash-0731   # cheap model, good enough as main agent
  provider: openrouter
  base_url: https://openrouter.ai/api/v1
rating:
  provider: auto
  model: ""
```

## 2. Protect per-conversation prompt caching

Hermes's core principle: **per-conversation prompt caching is sacred.** A long
conversation reuses a cached prefix every turn — this drastically cuts billed
tokens. To be cost-optimal:

- Do not mutate / rebuild the system prompt mid-session (breaks the cache → cost multiplies).
- Do not add/remove core tools mid-session. Add capability via **skills / plugins**, not core.
- Keep the toolset lean — every tool ships on every API call.

## 3. Enable context compression

For long conversations, compress context to cut input tokens instead of sending full history.

```yaml
# enable compression in your model/context config (varies by version)
context_length_cache:
  # ... cache-length / compression settings
```

## 4. Stop expensive escapes

- Use flash for routing, extraction, tooling, memory writes.
- Reserve Pro / reference models for where quality really matters (e.g. judges).
- Keep reference models on flash, or clear them, so no hidden extra tokens leak.

## 5. Route through a local router (OmniRoute) when present

If you run a local agent router (OmniRoute-style), point Hermes at its local endpoint for
auto-fallback, compression (RTK/Caveman) and rate limiting — cheaper when the primary
provider is down / hot.

```yaml
# example custom provider pointing at a local router (port varies by project)
providers:
  - name: local-omniroute
    model: openrouter/deepseek/deepseek-v4-flash
    provider: custom
    base_url: http://localhost:20128/v1
```

## 6. Daily hygiene

- Keep `~/.hermes/config.yaml` lean; no bloated extra toolsets.
- Watch token counts in logs; if full-history sends are frequent → turn on compression.
- Never commit secrets; rotate API keys if you suspect a leak.