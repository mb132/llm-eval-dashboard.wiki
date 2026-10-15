# Getting Started

## Requirements

- Python 3.13 or newer, Node.js, `uv`, and [just](https://just.systems/).
- An Ollama installation and the default `gemma4:e4b` model for the local Ollama route. Alternatively, configure a hosted provider in the app.

## Local development

From the repository root, create `.env` and generate a URL-safe base64 key containing 32 random bytes:

```bash
cp .env.example .env
python -c "import base64,secrets; print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())"
```

Set the generated value as `LLM_EVAL_MASTER_KEY` in `.env`, then run:

```bash
just setup
just dev
```

`just setup` installs backend and frontend dependencies and applies database migrations. `just dev` applies pending migrations, builds the frontend fallback, then starts FastAPI and Vite.

Open the development UI at <http://localhost:5173>. Vite sends `/api` requests to FastAPI at port 8000. The built application is served at <http://localhost:8000>. The API schema is at <http://localhost:8000/docs>.

By default, the app uses SQLite at `./llm_eval.db`. Set `DATABASE_URL` in `.env` to override it. Ollama and other providers are configured in the web interface under **Models**; a new Ollama connection defaults to `http://localhost:11434`.

For container setup and persistent storage, see [Deployment and Security](Deployment-and-Security). To configure providers, see [Configure Models](Configure-Models).
