# AI Delivery Planner — Infra

This repo holds the `docker-compose` stack, the nginx reverse-proxy config,
and the cross-repo CI/build orchestration that ties the AI Delivery Planner
app together for **local development**. It contains no application code —
just the glue that makes the backend, frontend, database, and background
workers run together on your machine.

## Prerequisites

- Docker
- Docker Compose v2 (i.e. `docker compose ...`, not the standalone `docker-compose` binary)

## Setup

1. Clone all three repos as **sibling** directories under one parent folder,
   using exactly these names:

   ```
   some-parent-folder/
   ├── ai-delivery-planner-infra/      (this repo)
   ├── ai-delivery-planner-backend/
   └── AI-Planning-Assistant/          (frontend repo — logically
                                         ai-delivery-planner-frontend, kept
                                         under its original folder name)
   ```

   The `docker-compose.yml` in this repo references the other two via
   relative build contexts (`../ai-delivery-planner-backend`,
   `../AI-Planning-Assistant`), so the directory names and nesting level must
   match exactly.

2. Copy the example env file in **each** of the three repos:

   ```bash
   # in ai-delivery-planner-infra (this repo) — shared infra services only
   cp .env.example .env

   # in ai-delivery-planner-backend — app secrets (OPENAI_API_KEY, JWT_SECRET,
   # GOOGLE_MAPS_API_KEY, DATABASE_URL, etc.)
   cp ../ai-delivery-planner-backend/.env.example ../ai-delivery-planner-backend/.env

   # in AI-Planning-Assistant (frontend) — e.g. VITE_API_BASE_URL
   cp ../AI-Planning-Assistant/.env.example ../AI-Planning-Assistant/.env
   ```

3. Build and start everything:

   ```bash
   docker compose up --build
   ```

## Service URLs

| Service    | URL                      | Notes                                  |
|------------|---------------------------|-----------------------------------------|
| nginx      | http://localhost:80       | Reverse proxy — main entrypoint         |
| backend    | http://localhost:8000     | FastAPI, direct access (bypasses nginx) |
| frontend   | http://localhost:5173     | Vite dev server, direct access          |
| postgres   | localhost:5432             | Direct DB access (psql, GUI clients)    |
| redis      | localhost:6379              | Direct access (redis-cli, GUI clients)  |

## Architecture

```
                     ┌────────────┐
   browser  ───────▶ │   nginx    │  :80
                     └─────┬──────┘
                 ┌─────────┴─────────┐
                 ▼                   ▼
        ┌─────────────────┐  ┌───────────────┐
        │ frontend (vite) │  │ backend (API) │  :8000
        │     :5173       │  │   (FastAPI)   │
        └─────────────────┘  └───────┬───────┘
                                      │
                        ┌─────────────┼─────────────┐
                        ▼             ▼             │
                 ┌────────────┐ ┌──────────┐         │
                 │ postgres   │ │  redis   │◀────────┘
                 └────────────┘ └────┬─────┘
                                     │ job queue
                                     ▼
                              ┌─────────────┐
                              │   worker    │
                              │  (celery)   │
                              │ route opt / │
                              │ AI analysis │
                              └─────────────┘
```

- The frontend never talks to postgres directly — all data access goes
  through the backend's REST API.
- The backend uses OpenAI for address/notes cleanup and Google OR-Tools for
  route optimization; long-running jobs (route optimization, AI analysis)
  are handed off to Redis/Celery and processed by the `worker` service.
- `nginx` fronts both the frontend and backend under a single origin
  (`/api/*` → backend, everything else → frontend) so the browser only ever
  needs to know about `localhost:80` in a more production-like setup, while
  the direct ports (`8000`, `5173`) stay available for local debugging.

## Why this split (three repos)

The frontend and backend live in separate repos so each can be developed,
versioned, deployed, and released independently — different release
cadences, different CI pipelines, different teams/ownership if this ever
grows beyond a pet project. This infra repo is intentionally the *only*
place that knows how the two apps fit together locally: it owns the
docker-compose wiring, the nginx routing between them, and a lightweight
cross-repo CI check that the whole stack still builds — so that neither app
repo needs to know the other exists.
