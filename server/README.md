# server

Minimal FastAPI server for this project. No database yet — just a health check endpoint.

## Requirements

- Python 3.11+

## Setup

From the repository root:

```bash
python3 -m venv .venv
.venv/bin/pip install -r server/requirements.txt
```

## Run

From the repository root:

```bash
.venv/bin/uvicorn server.main:app --reload --port 8000
```

The server listens on http://localhost:8000.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Returns `{"status":"ok"}` |
| `GET` | `/docs` | Swagger UI |
| `GET` | `/openapi.json` | OpenAPI schema |

CORS is enabled for the Vite dev server at `http://localhost:5173`.

## Quick check

```bash
curl http://localhost:8000/api/health
# {"status":"ok"}
```
