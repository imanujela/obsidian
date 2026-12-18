# API Keys (all gitignored)

## Grok / xAI
- File: `.grok-api-key` (never in .env)
- Configured: 2026-12-18

## Gemini
- File: `.gemini-api-key` (never in .env)
- Configured: 2026-12-18

**Rules**
- No keys in .env or any env files.
- Never commit keys or hardcode values.
- Load exclusively via `cat ~/vault/Vault/.<provider>-api-key`.
- Rotate periodically.
- See `SOUL.md`, `PROMPT/` and `GROK-API.md` for integration in agents, MCP, skills.

Keys stored in vault root (excluded by .gitignore).
