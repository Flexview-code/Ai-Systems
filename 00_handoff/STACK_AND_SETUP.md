# Stack and Setup

## Stack (decided unless a Plan phase changes it)
- **Language and framework:** TypeScript, Next.js
- **Hosting:** Vercel, one Vercel project per system (Root Directory = that system's `app/`)
- **Database:** Supabase (Postgres with the pgvector extension, plus Storage for files)
- **AI:** Claude API (see MODEL_GUIDE.md)
- **Embeddings:** chosen in stage 01 Plan phase
- **Voice (stage 05):** Twilio for the phone number plus a speech provider, chosen in stage 05 Plan
- **Search (stage 04):** a web search API, chosen in stage 04 Plan

## Account checklist (do before stage 01 Phase 3)
- [ ] GitHub repo created and this workspace pushed
- [ ] Anthropic Console account, API key, monthly spend limit set
- [ ] Supabase project created (free tier is enough to start)
- [ ] Vercel account linked to GitHub
- [ ] Embedding provider account (after the stage 01 decision)

## Secrets
Never commit keys, never paste them into chat. Store them in:
- `.env.local` for local work (gitignored), and
- the Claude Code cloud environment's environment variables, and
- Vercel project settings for deployed apps.

Expected names (add to `.env.example` without values):
```
ANTHROPIC_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
EMBEDDINGS_API_KEY=
```
Later stages add search and Twilio keys.

## Supabase access from Claude Code (connector not connected)
Pick one; option B is recommended for learning:
- **A. Connect the Supabase connector** in claude.ai settings. Whether it reaches a
  cloud session depends on how the session starts; not guaranteed.
- **B. Environment variables plus SQL migrations (recommended).** Put the Supabase keys
  in the cloud environment. Write schema changes as SQL files in the repo
  (`app/supabase/migrations/`). You see and understand every change.
- **C. Declare a Supabase MCP server in `.mcp.json`** in the repo. Cloud sessions
  load repo-level MCP config, but test it before relying on it.

## Cloud session network access
The cloud environment's network level must allow the hosts the apps call, for example
`*.supabase.co`, `api.anthropic.com`, the embedding provider, `*.vercel.com`,
and later Twilio and the search API. If a call is refused, add the host there.

## Cost guardrails
- Spend limit on the Anthropic Console.
- Cache embeddings; do not re-embed unchanged documents.
- Keep test sets small during building; run the full set before marking a stage done.
