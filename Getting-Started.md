# Getting Started

This page says how to build and run the project and lists its **direct** dependencies. The project is a **back end only**: there is no front end in this delivery (the mobile client is a later, separate piece).

> **Status.** The design is complete and the code is being written in sprints (see the Story Map). Until the first code drop lands, the repository contains documentation only. The commands below are the ones the architecture fixes; each is marked with the card that delivers it. For the reasons behind every choice see [Project Architecture and Features](Project-Architecture-and-Features) §4.1 and §4.12.

## 1. What you need

| Need | Version | Why |
| --- | --- | --- |
| Operating system | [**Ubuntu 24.04 LTS**](https://ubuntu.com/server) for deployment. Local development may use macOS or Linux. | The back end deploys to bare metal with `systemd`. **No Docker or other containers anywhere.** |
| [Python](https://www.python.org/) | 3.12 or newer | Language for the API and the workers. |
| [`uv`](https://docs.astral.sh/uv/) (or `python -m venv`) | current | Creates the virtual environment and installs dependencies. |
| [PostgreSQL](https://www.postgresql.org/) | 16 or newer, with the extensions [`vector` (pgvector)](https://github.com/pgvector/pgvector), [`pg_trgm`](https://www.postgresql.org/docs/current/pgtrgm.html), [`citext`](https://www.postgresql.org/docs/current/citext.html), [`pgcrypto`](https://www.postgresql.org/docs/current/pgcrypto.html) | The only database. Ubuntu packages: `postgresql-16`, `postgresql-16-pgvector`. |
| [RabbitMQ](https://www.rabbitmq.com/) | 3.12 or newer | The job queues. Ubuntu package: `rabbitmq-server`. |
| A public HTTPS address for the webhook | any (for example [Caddy](https://caddyserver.com/) in production, an HTTPS tunnel in development) | Zoom must reach `POST /v1/zoom/webhook` and requires an answer within 3 seconds. |
| A Zoom **host** account | cloud recording and **audio transcript** enabled | The data source. Without them Zoom sends no transcript. |
| A Zoom Marketplace **user-managed OAuth app** ([OAuth docs](https://developers.zoom.us/docs/integrations/oauth/)) | — | Provides the client ID, secret, webhook secret token and the `recording.transcript_completed` event subscription. |
| An LLM endpoint and an embedding endpoint | an OpenAI-style HTTPS JSON API ([chat](https://platform.openai.com/docs/api-reference/chat) and [embeddings](https://platform.openai.com/docs/api-reference/embeddings) shapes, used as a reference for the format, not as a choice of provider) that supports a JSON-schema response format | Summaries, task extraction, matching and answers. The provider and model are configuration, not code. |

## 2. Build and run (local development)

Commands apply once the card that delivers them has shipped.

1. **Install services** (Ubuntu shown; on macOS use `brew install postgresql@16 pgvector rabbitmq`):
   ```bash
   sudo apt install postgresql-16 postgresql-16-pgvector rabbitmq-server
   ```
2. **Create the database and role**, then enable the extensions: `CREATE EXTENSION vector, pg_trgm, citext, pgcrypto;`
3. **Create a RabbitMQ user and virtual host.** In `/etc/rabbitmq/rabbitmq.conf` set `consumer_timeout = 7200000` (milliseconds); it must exceed every attempt timeout the app uses.
4. **Create the Python environment and install the project** with the dependencies declared in `pyproject.toml` (including the development and test tools listed in section 3):
   ```bash
   uv venv && uv pip install -e .
   ```
5. **Configure.** Copy `.env.example` to an environment file and fill in the values (secrets only ever live in the environment, never in code). The values you must supply are listed in section 4 below.
6. **Apply the schema:**
   ```bash
   python -m app.migrate
   ```
7. **Start the four processes**, each in its own terminal:
   ```bash
   uvicorn app.main:app --host 127.0.0.1 --port 8000     # HTTP API and Zoom webhook
   python -m app.workers.publisher                        # outbox publisher and stuck-job sweep
   python -m app.workers.transcript                       # download, summarize, match, embed
   python -m app.workers.agent                            # answers questions
   ```
8. **Reach the webhook from Zoom** (development): expose port 8000 through an HTTPS tunnel and register that URL, plus the redirect URL, in the Zoom app.
9. **Seed test data** (once the seed script exists): it creates one organization with one executive and one ordinary member and writes their credentials to a git-ignored local file.
10. **Run the tests:**
    ```bash
    pytest
    ```
    The tests need a native PostgreSQL (with pgvector) and RabbitMQ, started the same way as above. They use a fake Zoom server and fake LLM functions, so no network or paid key is needed.

**Production** runs the same four commands as `systemd` services (`meeting-api`, `meeting-publisher`, `meeting-transcript-worker`, `meeting-agent-worker`) behind a TLS reverse proxy, with PostgreSQL and RabbitMQ as their own services. Details: architecture page §4.12.2.

## 3. Direct dependencies

### Back end libraries (Python)

| Library | Used for |
| --- | --- |
| [`fastapi`](https://fastapi.tiangolo.com/), [`uvicorn`](https://uvicorn.dev/) | The HTTP API (`async def` endpoints) and its server |
| [`psycopg` 3](https://www.psycopg.org/psycopg3/docs/) (async), [`psycopg_pool`](https://www.psycopg.org/psycopg3/docs/advanced/pool.html) | PostgreSQL access with plain parameterized SQL (no ORM) |
| [`pgvector`](https://github.com/pgvector/pgvector-python) (Python package) | Reading and writing vector columns |
| [`aio-pika`](https://aio-pika.readthedocs.io/) | RabbitMQ consumers and the outbox publisher (plain asyncio, no task framework) |
| [`httpx`](https://www.python-httpx.org/) | Calls to Zoom and to the LLM and embedding endpoints |
| [`pydantic-settings`](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) | Reading configuration from the environment |
| [`email-validator`](https://github.com/JoshData/python-email-validator) | Validating sign-up emails |
| [`jsonschema`](https://python-jsonschema.readthedocs.io/) | Validating LLM output against its full schema |
| [`cryptography`](https://cryptography.io/) (Fernet) | Encrypting Zoom tokens at rest |
| [`argon2-cffi`](https://argon2-cffi.readthedocs.io/) | Password hashing |
| [`PyJWT`](https://pyjwt.readthedocs.io/) | Access tokens |

### Development and test tools

[`pytest`](https://docs.pytest.org/), [`pytest-asyncio`](https://pytest-asyncio.readthedocs.io/), [`respx`](https://lundberg.github.io/respx/) (HTTP fakes), [`hypothesis`](https://hypothesis.readthedocs.io/) (property tests), [`ruff`](https://docs.astral.sh/ruff/) (lint and format), [`mypy --strict`](https://mypy.readthedocs.io/).

### Services

| Service | Role |
| --- | --- |
| [PostgreSQL](https://www.postgresql.org/) 16 with [`vector`](https://github.com/pgvector/pgvector), [`pg_trgm`](https://www.postgresql.org/docs/current/pgtrgm.html), [`citext`](https://www.postgresql.org/docs/current/citext.html), [`pgcrypto`](https://www.postgresql.org/docs/current/pgcrypto.html) | Records, job state, embeddings, exact vector search |
| [RabbitMQ](https://www.rabbitmq.com/) 3.12+ | Durable job queues and delay queues for retries |
| A TLS reverse proxy (for example [Caddy](https://caddyserver.com/)) | HTTPS in production |

### External APIs and SDKs

| API | Used for |
| --- | --- |
| **Zoom** [OAuth](https://developers.zoom.us/docs/integrations/oauth/), [REST](https://developers.zoom.us/docs/api/) and [webhook](https://developers.zoom.us/docs/api/meetings/events/) APIs (`recording.transcript_completed`, `app_deauthorized`) | Authorizing a host, verifying a meeting, receiving the transcript-ready notice, downloading the transcript. No Zoom SDK is used. |
| An **LLM chat API** ([OpenAI-style shape](https://platform.openai.com/docs/api-reference/chat); provider not yet chosen) | Summaries, task facts, task matching, task updates, grounded answers |
| An **embedding API** ([same shape](https://platform.openai.com/docs/api-reference/embeddings); provider not yet chosen) | Vectors for task chunks and questions |

### Front end

**None in this delivery**: the project has no user interface, so there are no front-end libraries to install. A mobile client built with [React Native](https://reactnative.dev/) and [Expo](https://expo.dev/) is a draft recommendation for a later assignment and is not built or depended on yet.

## 4. Configuration you must supply

Every setting is an environment variable read through one `Settings` object. The ones with no default:

| Variable | Meaning |
| --- | --- |
| `DATABASE_URL`, `RABBITMQ_URL` | PostgreSQL DSN and AMQP URL |
| `JWT_SECRET` | At least 32 random bytes; signs access tokens |
| `TOKEN_ENCRYPTION_KEY` | A Fernet key for Zoom tokens at rest |
| `ZOOM_CLIENT_ID`, `ZOOM_CLIENT_SECRET`, `ZOOM_REDIRECT_URI`, `ZOOM_WEBHOOK_SECRET_TOKEN` | From the Zoom app |
| `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`, `LLM_MAX_INPUT_TOKENS`, `LLM_MAX_OUTPUT_TOKENS` | The chat endpoint and the model's limits |
| `EMBEDDING_BASE_URL`, `EMBEDDING_API_KEY`, `EMBEDDING_MODEL`, `EMBEDDING_DIM` | The embedding endpoint and its vector length |
| `BROKER_CONSUMER_TIMEOUT_SECONDS` | Must match RabbitMQ's `consumer_timeout` (7200) |

The full table, with defaults, is in the architecture page §4.2. Each process refuses to start if a variable it needs is missing.

## 5. Where to read next

- **What to build for a card:** [Project Architecture and Features](Project-Architecture-and-Features) §4, matched to the card by its `SM-nn` number.
- **Rules for coding agents and contributors:** [AGENTS.md and Honor Code and Peer-Review Pledge](AGENTS.md-and-Honor-Code-and-Peer-Review-Pledge).
