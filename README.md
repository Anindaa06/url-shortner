# URL Shortener API

A minimal FastAPI project backed by PostgreSQL and SQLAlchemy. The `urls` table is created automatically when the API starts.

## Requirements

- Python 3.10+
- Docker Compose

## Run locally

1. Start PostgreSQL:

   ```bash
   docker compose up -d postgres
   ```

2. Create and activate a virtual environment, then install dependencies:

   ```bash
   python -m venv .venv
   # macOS/Linux
   source .venv/bin/activate
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Start the API from this directory:

   ```bash
   uvicorn app.main:app --reload
   ```

The API uses `DATABASE_URL` if set; otherwise it connects to the local Compose database at `postgresql+psycopg2://urlshortener:urlshortener@localhost:5432/urlshortener`.

Check the health endpoint at <http://127.0.0.1:8000/health>; it returns:

```json
{"status":"ok"}
```

The table schema is `urls(id BIGSERIAL PRIMARY KEY, short_code VARCHAR(32) UNIQUE, long_url TEXT, created_at TIMESTAMPTZ, expires_at TIMESTAMPTZ NULL)`. `short_code` has a unique index, and `created_at` defaults to the database's current timestamp.
