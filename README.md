# Railway Moltbot Skill

Deploy [Moltbot](https://molt.bot) to [Railway](https://railway.com) with Telegram integration in one shot.

## Installation

```bash
npx skills add kemeny/railway-moltbot
```

Or for Claude Code:
```bash
/install kemeny/railway-moltbot
```

## What This Skill Does

This skill guides Claude through deploying a fully functional Moltbot instance:

1. **Collects credentials** - Railway token, Anthropic API key, Telegram bot token
2. **Verifies credentials** - Tests each one before proceeding
3. **Creates project files** - Dockerfile and moltbot.json with correct configuration
4. **Creates GitHub repo** - Private repo for the deployment
5. **Deploys to Railway** - Via GraphQL API (CLI has auth issues)
6. **Monitors deployment** - Polls until SUCCESS
7. **Verifies bot is running** - Checks logs for success indicators

## Requirements

- Railway account (railway.com)
- Anthropic API key (console.anthropic.com)
- Telegram bot token (@BotFather)
- GitHub CLI authenticated (`gh auth login`)

## Key Learnings Baked In

This skill encodes solutions to common deployment issues:

| Issue | Solution |
|-------|----------|
| Railway CLI token auth fails | Uses GraphQL API directly |
| npm moltbot package broken | Builds from source with pnpm |
| Node 22 too old for moltbot | Uses Node 24 |
| Wrong model name format | Uses `anthropic/claude-sonnet-4-20250514` |
| Config dir `.clawdbot` outdated | Uses `.moltbot` |
| `gateway.auth.mode: "none"` invalid | Sets `gateway.auth.token` |
| Telegram "not enabled" | Sets `enabled: true` + `dmPolicy: open` |

## License

MIT
