# Kocodex API Guides

[Kocodex](https://kocodexapis.com) is a multi-model API gateway with OpenAI-, Anthropic- and Gemini-compatible endpoints. These short, copy-pasteable setup notes cover the clients we get asked about most.

- Website: https://kocodexapis.com
- Pricing: https://kocodexapis.com/en/pricing
- Model catalog: https://kocodexapis.com/en/models
- Service status: https://kocodexapis.com/en/status

## Claude Code

Use the host only — Claude Code appends `/v1/messages`:

```bash
export ANTHROPIC_BASE_URL="https://kocodexapis.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."
claude
```

- `ANTHROPIC_AUTH_TOKEN` sends `Authorization: Bearer <token>`.
- `ANTHROPIC_API_KEY` sends `x-api-key: <key>` instead. Check which header your gateway expects.
- Get a key: https://kocodexapis.com/en/console/keys

Full guide: https://kocodexapis.com/en/docs/claude-code

## Codex

Merge this into `~/.codex/config.toml`:

```toml
model = "gpt-5.5"
model_provider = "kocodex"

[model_providers.kocodex]
name = "kocodex"
base_url = "https://kocodexapis.com/v1"
env_key = "KOCODEX_API_KEY"
wire_api = "responses"
```

```bash
export KOCODEX_API_KEY="sk-..."
codex
```

Full guide: https://kocodexapis.com/en/docs/codex

## Other guides

- [Cursor, Cline and Cherry Studio](https://kocodexapis.com/en/docs/cursor-cline-cherry-studio)
- [Troubleshooting 401 / 403 / 429 / 503](https://kocodexapis.com/en/docs/troubleshooting)
- [Claude API pricing and cache billing](https://kocodexapis.com/en/docs/claude-pricing)
- [Client setup](https://kocodexapis.com/en/docs/integrations)

## 中文文档

- [Claude Code 接入](https://kocodexapis.com/zh/docs/claude-code)
- [Codex 配置](https://kocodexapis.com/zh/docs/codex)
- [Cursor、Cline、Cherry Studio](https://kocodexapis.com/zh/docs/cursor-cline-cherry-studio)
- [API 排错指南](https://kocodexapis.com/zh/docs/troubleshooting)
- [Claude API 价格与缓存计费](https://kocodexapis.com/zh/docs/claude-pricing)

## Notes

- The examples use the public host `kocodexapis.com`. Use the host and model ID shown in your own account / group.
- Keep the complete API key when you copy it.
- The endpoints described here implement Anthropic Messages and OpenAI Responses; check the model page for which protocol a model supports.

*Maintained by Kocodex. Last reviewed 2026-12-19.*
