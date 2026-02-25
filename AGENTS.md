# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

WebScout is a self-improving browser automation agent built with Next.js 16, React 19, and TypeScript. The main application lives in `/workspace/webscout/`. There is also a `/workspace/demo-video/` sub-project (Remotion-based demo video generator) which is not part of the core product.

### Services

| Service | How to start | Port |
|---------|-------------|------|
| Redis Stack | `sudo docker compose up -d` (in `webscout/`) | 6379 (Redis), 8001 (RedisInsight) |
| Next.js dev server | `npm run dev` (in `webscout/`) | 3000 |

### Starting the development environment

1. Redis Stack must be running before the Next.js dev server. Start it with `sudo docker compose up -d` from `webscout/`.
2. Start the Next.js dev server with `npm run dev` from `webscout/`.
3. Verify health: `curl http://localhost:3000/api/health`

Docker requires `sudo` in this environment. The Docker daemon must be started manually if it's not running:
```
sudo dockerd &>/tmp/dockerd.log &
```
Then wait a few seconds before running `docker compose`.

### Seeding demo data

For an empty database, seed demo tasks via: `curl -X POST http://localhost:3000/api/demo/seed`. To reset: `curl -X POST http://localhost:3000/api/demo/reset` then re-seed.

### Lint / Test / Build

- **Lint**: `npm run lint` (in `webscout/`) — pre-existing lint errors exist in the codebase (9 errors, 15 warnings); these are not blockers.
- **Build**: `npm run build` (in `webscout/`)
- **No automated test suite** is configured; testing is done via Python scripts in `webscout/scripts/` and manual API verification.

### Environment variables

Copy `.env.example` to `.env.local` in `webscout/`. The following external API keys are needed for full task execution functionality (the dashboard and API work without them):
- `BROWSERBASE_API_KEY` / `BROWSERBASE_PROJECT_ID` — cloud browser sessions
- `OPENAI_API_KEY` — embeddings and extraction
- `WANDB_API_KEY` — tracing (optional, app degrades gracefully)
- `GOOGLE_AI_API_KEY` — Gemini recovery (optional, checked at runtime)

### Gotchas

- The Docker storage driver must be `fuse-overlayfs` and iptables must be set to legacy mode for Docker-in-Docker to work in this environment.
- Redis Stack image is `redis/redis-stack:latest` which includes the RediSearch module needed for vector search.
- Next.js 16 with React 19 — uses the App Router exclusively. The `weave` package is listed under `serverExternalPackages` in `next.config.ts`.
