# Personal AI Assistant

A FastAPI and React personal assistant with persistent conversation history and a
long-term memory bank. The backend stores messages and memories in PostgreSQL,
uses Google's Gemini API for replies, and exposes a small REST API consumed by
the Vite frontend.

## Prerequisites

- Python 3.10 or newer
- Node.js and npm
- A PostgreSQL database
- A Gemini API key

## Backend setup

1. Create and activate a virtual environment.
2. Install the Python dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and replace the placeholder values. Never
   commit `.env`; it is ignored by Git.
4. Apply the database migrations:

   ```powershell
   alembic upgrade head
   ```

5. Start the API:

   ```powershell
   uvicorn main:app --reload
   ```

The API is available at `http://127.0.0.1:8000`. FastAPI's interactive API
documentation is at `http://127.0.0.1:8000/docs`.

## Frontend setup

From the `frontend` directory:

```powershell
npm install
npm run dev
```

The development server proxies `/chat`, `/remember`, and `/memories` to the
local backend. For a separately deployed frontend, set `VITE_API_BASE_URL` to
the backend's public URL before building:

```powershell
$env:VITE_API_BASE_URL = "https://api.example.com"
npm run build
```

The backend's `ALLOWED_ORIGINS` value must include the deployed frontend URL.

## Configuration

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | SQLAlchemy connection URL for PostgreSQL. |
| `GEMINI_API_KEY` | Yes | Authenticates requests to the Gemini API. |
| `GEMINI_MODEL` | No | Overrides the default Gemini model. |
| `ALLOWED_ORIGINS` | No | Comma-separated CORS origins; defaults to the local Vite server. |
| `VITE_API_BASE_URL` | Deployment only | Public backend URL embedded in the frontend build. |

## Available checks

```powershell
python -m py_compile main.py database.py models.py
cd frontend
npm run lint
npm run build
```

