# LLM Observability & Guardrails Layer

A FastAPI service for calling supported language-model providers and recording searchable observations of those calls. It captures provider and model details, prompt/response, latency, token usage, status, and metadata, then exposes list and summary endpoints.

> **Project scope:** This is a learning/demo observability service, not a production safety or guardrails product. Recording an observation does not evaluate model confidence, block unsafe output, or enforce policy.

- **Live demo:** [llm-observability-4ecn.onrender.com](https://llm-observability-4ecn.onrender.com)
- **Interactive API docs:** [/docs](https://llm-observability-4ecn.onrender.com/docs)

## Features

- FastAPI endpoints and interactive Swagger documentation
- Mock provider for trying the service without provider credentials
- Adapters for OpenAI-compatible APIs, Anthropic, and Ollama
- Create and ingest LLM-call observations
- Filter and paginate observations by provider, model, status, user, or session
- Summary metrics including request count, success rate, average latency, and provider/status breakdowns
- SQLAlchemy persistence: SQLite by default, optionally PostgreSQL through `DATABASE_URL`
- Docker and Render deployment configuration

## Requirements

Python 3.12 or newer.

## Run locally

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

Then visit:

- http://localhost:8000/docs — API documentation
- http://localhost:8000/health — health check

The default database is `sqlite:///./llm_observability.db`. Set `DATABASE_URL` before startup to use a SQLAlchemy-compatible PostgreSQL connection. Keep credentials in environment variables; never commit secrets.

## Provider configuration

- `mock` — no key required
- `openai` — set `OPENAI_API_KEY`; optionally set `OPENAI_BASE_URL` for an OpenAI-compatible endpoint
- `anthropic` — set `ANTHROPIC_API_KEY`; optionally set `ANTHROPIC_BASE_URL`
- `ollama` — set `OLLAMA_BASE_URL` to an Ollama server reachable from the app

Provider usage may incur charges under the provider's pricing. A local Ollama instance is not automatically reachable from a hosted deployment.

## Main endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Health check |
| `POST` | `/llm/chat` | Send a prompt to a configured provider |
| `POST` | `/api/v1/observations` | Create an observation record |
| `POST` | `/api/v1/observations/ingest` | Call a provider and persist the observation |
| `GET` | `/api/v1/observations` | List observations with filters and pagination |
| `GET` | `/api/v1/observations/{id}` | Retrieve one observation |
| `GET` | `/api/v1/observations/summary` | Get aggregate metrics |
| `GET` | `/api/v1/providers` | List supported providers and configuration status |

Refer to `/docs` for request schemas and examples.

## Try the mock provider

```bash
curl -X POST http://localhost:8000/llm/chat \
  -H "Content-Type: application/json" \
  -d '{"provider":"mock","model":"demo-model","prompt":"What is LLM observability?"}'
```

## Tests

```bash
pytest
```

## Deployment

The repository includes Docker and Render configuration. See [`DEPLOY.md`](DEPLOY.md) for deployment notes. Hosted free services may spin down after inactivity.

## License

No license has been specified. Ask the repository owner before reusing or redistributing this project.
