# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a single-service Python FastAPI application (GPT Team Management & Redemption Code System). It uses SQLite (embedded, no external DB server), Jinja2 templates for server-rendered UI, and `curl-cffi` for ChatGPT API integration.

### Running the dev server

```bash
cp .env.example .env  # only needed on first setup
python3 init_db.py    # creates SQLite DB + default settings (idempotent)
python3 -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8008
```

- The app auto-creates/migrates the SQLite database on startup via `app/db_migrations.py`.
- Default admin login: password `admin123` (JSON POST to `/auth/login` with `{"password":"admin123"}`).
- Health check: `GET /health` returns `{"status":"healthy"}`.

### Key caveats

- Use `python3` not `python` — the system does not have `python` symlinked.
- The login API (`POST /auth/login`) expects JSON body, not form-encoded data.
- The SQLite DB file is stored at the path configured in `DATABASE_URL` in `.env` (default: `./data/team_manage.db` relative to project root for Docker, or `./team_manage.db` when running directly).
- There are no automated test suites in this project; `test_webhook.py` is a manual integration script only.
- No linter configuration exists in the repo (no `pyproject.toml`, `setup.cfg`, or `.flake8`).
- Full ChatGPT API integration (sending invites) requires external API access with valid tokens — the app starts and is fully usable for admin/code management without them.

### Standard commands

See `README.md` for full setup and Docker deployment instructions.
