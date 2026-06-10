---
name: local-dev
version: 1.0.0
description: Local development setup for yashalluri/aura
triggers:
  - local dev
  - dev setup
  - development environment
---

# Local Dev — yashalluri/aura

> Installed: 2026-06-10

## Prerequisites

- **Node.js:** ≥ 20 (verified: v20.20.2)
- **npm:** ≥ 10 (verified: 10.8.2)
- **PostgreSQL:** 17 with pgvector extension
- **bun:** optional (1.3.14 available, npm is primary)

## Install

```bash
# 1. Install dependencies (from repo root)
npm install

# 2. Copy environment file
cp .env.example .env
# Fill in required values (see Environment Setup below)

# 3. Set up PostgreSQL
sudo apt-get install -y postgresql postgresql-client postgresql-17-pgvector
sudo pg_ctlcluster 17 main start
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'postgres';"
sudo -u postgres createdb aura
psql "postgresql://postgres:postgres@localhost:5432/aura" -c "CREATE EXTENSION IF NOT EXISTS vector;"

# 4. Push Prisma schema
cd apps/api
export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/aura?connection_limit=1"
export DIRECT_URL="postgresql://postgres:postgres@localhost:5432/aura"
npx prisma db push --accept-data-loss
cd ../..
```

## Environment Setup

Required env vars in root `.env`:

| Variable | Required | Notes |
|---|---|---|
| `DATABASE_URL` | yes | Postgres connection string (pooled). Local: `postgresql://postgres:postgres@localhost:5432/aura?connection_limit=1` |
| `DIRECT_URL` | no | Postgres direct connection (for Prisma migrations). Local: `postgresql://postgres:postgres@localhost:5432/aura` |
| `INTERNAL_API_SECRET` | yes | Min 16 chars. Local: any secure string |
| `OPENAI_API_KEY` | yes | Required for api + conversation. Stub: `sk-stub-for-local-dev` (API calls will fail) |
| `KMS_ROOT_KEY` | no | 64 hex chars for envelope encryption. Generate: `openssl rand -hex 32` |
| `INNGEST_DEV` | yes | Set `1` for local dev (skips cloud signing key) |
| `PHOTON_PROJECT_ID` | yes (conversation) | Photon Spectrum iMessage credentials |
| `PHOTON_PROJECT_SECRET` | yes (conversation) | Photon Spectrum iMessage credentials |
| `PHOTON_LINE_NUMBER` | yes (conversation) | Photon Spectrum line number |
| `COMPOSIO_API_KEY` | no | Optional for integration connections |

## Start Commands

```bash
# API server (Fastify, port 3001)
npm run api:dev

# Conversation service (Fastify, port 3002)
npm run conversation:dev

# Web marketing site (Next.js, port 3000)
npm run web:dev
```

**Ports observed:**
- `apps/api` → 3001
- `apps/conversation` → 3002
- `apps/web` → 3000

## Verification

```bash
# Typecheck (per workspace)
cd apps/api && npx tsc --noEmit
cd apps/conversation && npx tsc --noEmit
cd apps/web && npx tsc --noEmit
cd packages/shared && npx tsc --noEmit

# Tests
npm run api:test        # 39 tests, Node built-in runner
npm run conversation:test  # 82 tests, Node built-in runner

# Health checks
curl http://localhost:3000   # Web: HTTP 200
curl http://localhost:3001/health  # API: {"ok":true}
```

## Sandbox Snapshot

- **ID:** `2wt5j8i6w5kmpgvypym4:default`
- **Captured:** 2026-06-10T16:41:57.367Z

## Known Blockers

- **No lint configured:** No ESLint or other linter found in the repo.
- **Conversation app requires real Photon credentials:** Stub values let the app start but iMessage integration won't function.
- **OpenAI API calls require real key:** Memory extraction and LLM persona won't function with stub key.
- **No Docker Compose:** Infrastructure (Postgres) must be installed manually or via apt.
