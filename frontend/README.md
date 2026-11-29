# Personal AI frontend

The React client provides the chat interface and long-term memory editor for
the Personal AI Assistant. See the repository's root `README.md` for full
backend, database, and environment setup.

## Development

```powershell
npm install
npm run dev
```

Vite proxies the API routes to `http://127.0.0.1:8000` during local
development, so start the FastAPI backend before using the client.

## Checks and production build

```powershell
npm run lint
npm run build
```

For a separately deployed frontend, set `VITE_API_BASE_URL` to the backend's
public URL before running the build. Do not include a trailing slash.
