# API Keys (all gitignored)

## Grok / xAI
- File: `.grok-api-key`
- Env: `GROK_API_KEY`
- Configured: 2026-12-18

## Gemini
- File: `.gemini-api-key`
- Env: `GEMINI_API_KEY`
- Configured: 2026-12-18

**Rules**
- Never commit keys or hardcode values.
- Load via `cat ~/vault/Vault/.<provider>-api-key` or environment.
- Rotate periodically.
- See `SOUL.md`, `PROMPT/` and `GROK-API.md` for integration in agents, MCP, skills.

Keys stored in vault root (excluded by .gitignore).
