# Marsad

**Marsad** is a defensive security-review workspace for project files. Pick a project and an evidence source, run the checks, and open the report in Arabic or English, in dark or light mode.


![Python](https://img.shields.io/badge/Python-3.13-3776ab?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-agents-8b5cf6?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-compose-2496ed?style=flat-square) ![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## Features

- **100 defensive checks** in the release catalog. The extended lab runs the rules that apply to HTML.
- **Five LangGraph agent roles.** The server analyzes HTML locally and stores reports in SQLite per browser session.
- **Project inputs:** HTML, ZIP, HAR and JSON snapshots, with check comparison, comments, finding states, and export to PDF (Arabic and English) and SARIF.
- **Optional model enrichment** from Account > Model connection. If the provider is down, the analysis continues locally.
- **Accounts:** local email and password sign-up, or OIDC for organization accounts when the provider settings are available.
- **Source analysis tools:** gitleaks and OSV-Scanner run in a separate scanner service.

## Tech stack

Python 3.13, FastAPI, LangGraph, SQLAlchemy and Alembic, PostgreSQL, Redis and Celery, Authlib (OIDC), Argon2, fpdf2 for Arabic PDF, Docker Compose. A Node.js 22 build step builds the frontend.

## Run it

Requires Docker Desktop. Set the required secrets (`MARSAD_DB_PASSWORD`, `MARSAD_MIGRATION_PASSWORD`, `MARSAD_DISPATCH_PASSWORD`), then:

```bash
docker compose -f compose.yaml up --build
```

The app listens on `http://127.0.0.1:8765` (change it with `MARSAD_PORT`).

For the lab only, in a separate dev environment:

```bash
python -m venv .venv
pip install -r requirements-dev.txt
npm --prefix frontend ci
npm run build
npm start
```

Then open `http://127.0.0.1:8765/demo`, choose or paste an HTML file, or use the sample. **Extended** mode is the default.

## Repository status

This repository currently holds the build and deploy files: `Dockerfile`, the `compose*.yaml` files, requirements, `launch.mjs` and `package.json`. The application source folders (`backend`, `frontend`, `ops`, `docs`) are not uploaded yet, so the commands above need them in place.

## License

MIT. See [LICENSE](LICENSE).
