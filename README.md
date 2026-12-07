# Graxia OS

A self-hosted system that runs my freelance, competition and job pipeline. It finds leads, scores them, drafts proposals and follow-ups, and waits for my approval before anything goes out. It also tracks revenue and what the AI calls cost.

I built it for my own work. A company found this repository on GitHub and invited me to a job interview because of it.

[![CI](https://img.shields.io/github/actions/workflow/status/bravforcode/graxia-os/ci.yml?label=CI)](https://github.com/bravforcode/graxia-os/actions)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

## What it does

| Step | How |
| --- | --- |
| Find | Scrapers and scheduled jobs pull opportunities from freelance boards, job sites, competitions and events. I can also add leads by hand. |
| Score | Agents rate each lead on fit, risk, effort and timing, and suggest a next action. A model router sends easy work to cheap models and hard work to stronger ones. |
| Draft | Proposal, briefing and follow-up drafts land in an approval queue. Nothing is sent until I approve it. |
| Track | Opportunities move through submissions, email threads and revenue metrics. LLM spend is capped and logged per model tier. |
| Remember | Projects, contacts, daily notes and weekly reviews sync to my Obsidian vault. |

Alerts and daily briefings reach me through a Telegram bot.

## Architecture

```mermaid
graph TD
  A[Freelance boards, job sites, inbox, calendar, n8n] --> B[Scrapers and adapters]
  B --> C[FastAPI control plane /api/v1]
  C --> D[Agents: scout, scorer, drafter, decision engine]
  D --> E[Model router: OpenClaw, Gemini fallback]
  C --> F[(PostgreSQL on Supabase)]
  C --> G[Redis cache and Celery broker]
  G --> H[Celery workers: critical, default, background, dead-letter]
  H --> I[React control panel]
  H --> J[Telegram alerts]
  H --> K[Obsidian sync]
  C --> L[Prometheus, Grafana, Loki, Sentry]
```

| Layer | Tech |
| --- | --- |
| Backend | FastAPI, async SQLAlchemy, Alembic, JWT auth with CSRF protection and rate limiting |
| Jobs | Celery and Celery Beat on Redis, with a dead-letter queue |
| Data | PostgreSQL (Supabase in production), SQLite fallback for offline development |
| Frontend | React 18, TypeScript, Vite, Bun, Zustand, TanStack Query, Storybook |
| Infra | Docker Compose, Caddy, n8n, Ollama |
| Monitoring | Prometheus, Grafana dashboards, Loki, Alertmanager rules, Sentry |

The agents live in `backend/app/agents/` (lead hunter, job hunter, competition scout, scorer, drafter, follow-up, email manager, briefer, Obsidian sync and others).

## Run it locally

```bash
git clone https://github.com/bravforcode/graxia-os.git
cd graxia-os
cp .env.example .env.development   # set DATABASE_URL, SECRET_KEY, ADMIN_DEFAULT_EMAIL and ADMIN_DEFAULT_PASSWORD
docker compose -f config/docker-compose.dev.yml up
```

| Service | Address |
| --- | --- |
| API | http://localhost:8000 (docs at `/docs`, health at `/health`) |
| Control panel | http://localhost:5173 |
| n8n | http://localhost:5678 |

Set `USE_SQLITE_FALLBACK=true` to run without Postgres.

## Tests

The backend has about 1,600 pytest tests in `backend/tests/`. They run on SQLite for speed and are checked against PostgreSQL before a production release. The frontend has Vitest unit tests, Playwright end-to-end tests and Storybook.

```bash
make verify   # backend tests, OpenAPI export, frontend lint and build
```

GitHub Actions runs CI, a security gate and the required test and scan checks.

## Production

```bash
cp .env.production.template .env.production   # every placeholder must be filled; startup validation is strict
make supabase-preflight
make supabase-prod-migrate
make supabase-prod-up
```

The full runbook is in [docs/SUPABASE_PRODUCTION.md](docs/SUPABASE_PRODUCTION.md).

## Still to do

- Verify Google Workspace, Telegram and the LLM providers against live credentials
- Run end-to-end tests against the live stack and add a Lighthouse accessibility audit
- Rewrite `backend/tests_legacy/` against the current `/api/v1`

## Author

Phirawit Jitnarong, Computer Science student at Burapha University. [LinkedIn](https://www.linkedin.com/in/phirawit-jitnarong/) · [GitHub](https://github.com/bravforcode)

MIT licensed. See [LICENSE](LICENSE).
