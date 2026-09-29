# Deployment and Security

This application has no authentication or tenant isolation. It is intended for trusted local or demo use. Do not expose it publicly or store confidential prompts and results on a shared instance.

## Credentials and database

Provider API keys are encrypted in the SQLite database. `LLM_EVAL_MASTER_KEY` must be a URL-safe base64 encoding of 32 random bytes and must be available at startup. Keep it separate from SQLite backups. If it is lost or changed, stored credentials cannot be recovered and must be entered again.

The default local database is `./llm_eval.db`. Set `DATABASE_URL` to use another SQLite location. Alembic manages schema changes.

## Docker Compose

Set `LLM_EVAL_MASTER_KEY` in `.env`, then start the app from the repository root:

```bash
docker compose up --build
```

Compose applies pending migrations before starting FastAPI and stores SQLite data in the named `app-data` volume, which survives container replacement. It defaults `OLLAMA_BASE_URL` to `http://host.docker.internal:11434` to reach Ollama on the host. Override that environment variable when needed.

Open <http://localhost:8000>. Stop containers without deleting data with `docker compose down`; deleting the named volume removes the stored database.
