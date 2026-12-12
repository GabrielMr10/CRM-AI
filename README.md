# CRM-AI

Multi-tenant CRM backend built with FastAPI. Each company (tenant) has its own users, leads, sales pipelines, WhatsApp conversations and AI agent settings, isolated by `tenant_id`. It is designed to work alongside n8n: n8n runs the automations and the LLM calls, and the CRM stores the data and serves the agent's prompt.

Frontend: **[crm_frontend](https://github.com/GabrielMr10/crm_frontend)** (Vue 3 + TypeScript).

> **Status: work in progress.** The `main` branch holds the core modules described below. Newer work lives on the [`develop`](https://github.com/GabrielMr10/CRM-AI/tree/develop) branch and is not merged yet (see [In progress on `develop`](#in-progress-on-develop)). Code comments and API messages are in Portuguese.

## Stack

- **Python 3.11**, **FastAPI** and Uvicorn
- **SQLAlchemy 2.0** with **PostgreSQL 15**
- **Alembic** for migrations
- JWT authentication (python-jose) with bcrypt password hashing (passlib)
- Pydantic v2 and pydantic-settings for validation and configuration
- **Docker** and docker-compose for local development

## Modules

All routes are mounted under `/api/v1` in [`app/main.py`](app/main.py). Each module in [`app/modules/`](app/modules) follows the same layout: `router`, `service`, `repository`, `models` and `schemas`.

| Module | What it does | Base path |
|---|---|---|
| `auth` | Sign-up creates a tenant and its owner user. Login (JSON or OAuth2 form), token refresh, token check and logout. | `/auth` |
| `tenants` | Read and update the current tenant. Superuser routes to list, view, activate, deactivate and delete tenants. | `/tenants` |
| `users` | Profile and password change. User management inside the tenant, with four roles: owner, admin, manager and member. | `/users` |
| `leads` | Lead CRUD with pagination and filters (search, status, source, assignee, temperature, tag, city, state), stats, lookup by phone, status change and assignment. | `/leads` |
| `pipeline` | Pipelines with ordered stages and deals, a Kanban view, moving deals between stages and marking them won or lost. | `/pipelines` |
| `conversations` | WhatsApp conversation history: list, stats, lookup by phone, messages, mark as read, bot on/off per conversation, agent assignment and link to a lead. | `/conversations` |
| `webhooks` | Incoming Z-API (WhatsApp) messages create or update the conversation and create the lead if it is new. n8n callbacks (`message_sent`, `lead_update`, `create_deal`) identify the tenant by header and are checked against the tenant's webhook token when one is set. | `/webhooks` |
| `ai_agent` | Per-tenant AI agent settings (provider, model, prompt), on/off switch, status, and an endpoint that returns the assembled system prompt and model settings for n8n. | `/ai-agent` |

What `main` does **not** do yet: sending a message records it in the database but does not deliver it to WhatsApp, and the CRM does not call an LLM itself (n8n does).

## Getting started

Requirements: Docker and Docker Compose.

```bash
git clone https://github.com/GabrielMr10/CRM-AI.git
cd CRM-AI
docker compose up --build
```

[`docker-compose.yml`](docker-compose.yml) starts PostgreSQL and the API with development settings. The API runs on `http://localhost:8000` with auto-reload.

There is no migration file on `main` yet (`alembic/versions/` is empty), so create the schema from the models:

```bash
docker compose exec backend alembic revision --autogenerate -m "initial schema"
docker compose exec backend alembic upgrade head
```

Settings come from environment variables or a `.env` file; [`.env.example`](.env.example) lists them. Before any deployment, set a real `SECRET_KEY` and restrict `BACKEND_CORS_ORIGINS`: the defaults are a placeholder key and `*`.

## API documentation

With the API running:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
- OpenAPI schema: `http://localhost:8000/api/v1/openapi.json`
- Health check: `GET /health`

## In progress on `develop`

The [`develop`](https://github.com/GabrielMr10/CRM-AI/tree/develop) branch is 31 commits ahead of `main` and adds:

- **Database migrations**: [`alembic/versions/`](https://github.com/GabrielMr10/CRM-AI/tree/develop/alembic/versions)
- **Appointments**: agenda in FullCalendar format, available time slots, confirm, cancel, complete and no-show, and an endpoint for n8n to book appointments made by the AI agent. [`app/modules/appointments/`](https://github.com/GabrielMr10/CRM-AI/tree/develop/app/modules/appointments)
- **WhatsApp through Evolution API**: connect a number by QR code, check the connection, send text messages and configure the instance webhook. [`app/modules/integrations/evolution_client.py`](https://github.com/GabrielMr10/CRM-AI/blob/develop/app/modules/integrations/evolution_client.py), [`app/modules/webhooks/handlers/evolution.py`](https://github.com/GabrielMr10/CRM-AI/blob/develop/app/modules/webhooks/handlers/evolution.py)
- **Real-time updates over WebSocket**: new messages, message status, lead and deal updates sent by n8n, and WhatsApp connection and QR code changes. [`app/modules/websockets/`](https://github.com/GabrielMr10/CRM-AI/tree/develop/app/modules/websockets), [`app/core/websocket_manager.py`](https://github.com/GabrielMr10/CRM-AI/blob/develop/app/core/websocket_manager.py)

The frontend's calendar and WhatsApp connection screens use these `develop` endpoints.

## Roadmap

- **Automated tests**: there are none yet (0 test files). This is the first gap to close.
- Merge `develop` into `main`.
- Validate the Z-API webhook token. [`app/modules/webhooks/security.py`](app/modules/webhooks/security.py) accepts every request for now.
- Revoke tokens on logout. Logout is client-side today, since JWTs are stateless.
