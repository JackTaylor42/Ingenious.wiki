# Getting Started

This page says how to build and run the project and lists its **direct** dependencies. The project has two parts: a Python **back end** in [`core/`](https://github.com/JackTaylor42/Ingenious/tree/main/core) and a native SwiftUI iPhone **app** in [`frontend/`](https://github.com/JackTaylor42/Ingenious/tree/main/frontend). Both are built.

> **Status.** Checked against commit `fa74cc3` of the repository's `main` branch (November 11, 2026). Where this page and the earlier design in [Project Architecture and Features](Project-Architecture-and-Features) disagree, this page describes what is built.
>
> **What is built.** Accounts and sign-in; organizations with a leader, executives and members; manual meeting registration from Zoom; a manual "get the Zoom summary" step and a manual "create summary" step that turns it into topics, decisions and tasks; manual tasks; and a streamed chat ("Ask").
>
> **What is not built, and not needed to run it.** There is no Zoom webhook, no message queue (no RabbitMQ), no worker process, no embeddings or vector search (no pgvector), and no automatic processing of meetings. The input is Zoom's **Meeting Summary with AI Companion**, fetched by an executive, not the audio transcript. The chat cannot yet look up tasks or meetings; its only tool is a demonstration weather lookup. There is no Docker or other container anywhere.

## 1. What you need

| Need | Version | Why |
| --- | --- | --- |
| Back end host | [**Ubuntu**](https://ubuntu.com/server) with [systemd](https://systemd.io/) for the deployed server. Local development may use macOS or Linux. | `core/bin/start.sh` and `core/bin/stop.sh` call `sudo -n systemctl` on the `ingenious.service` unit, so they work only where systemd is present. |
| [Python](https://www.python.org/) | 3.12 or newer (`requires-python = ">=3.12"` in `core/pyproject.toml`) | Language of the back end. |
| [`uv`](https://docs.astral.sh/uv/) | current | Creates `core/.venv` and installs the locked dependencies from `core/uv.lock`. |
| [PostgreSQL](https://www.postgresql.org/) | **18**, with `psql` on `PATH` | The only database. `core/db/create.sql` creates no extensions, so none are needed. |
| A PostgreSQL login role | named `ingenious`, with the `CREATEDB` permission | `create_db.sh` and `delete_db.sh` connect as this role. |
| A TLS certificate and key | `core.crt` and `core.key` in the repository root (git-ignored) | `start.sh` serves HTTPS on port 443 with them. Not needed for the local foreground command in section 2.1. |
| A model provider key | at least one of Cerebras, Groq, Mistral AI, NVIDIA or OpenRouter | Chat and summary extraction. The server does not start without one. |
| A Zoom **user-managed General App** ([OAuth docs](https://developers.zoom.us/docs/integrations/oauth/)) and a Zoom host account | host has a paid license and Meeting Summary with AI Companion turned on | Only for the Zoom features (connect, register a meeting, get a summary). Everything else works without it. |
| A Mac with [Xcode](https://developer.apple.com/xcode/) | **26** (Swift 6.2) | Builds the app. The project targets iOS 26.0, Swift language mode 6. |
| An iOS 26 simulator, or an iPhone running iOS 26 | iPhone only, portrait only | Runs the app. |
| An Apple developer team | any | Only to run on a physical iPhone. The simulator needs none. |

**Not needed:** RabbitMQ, pgvector, `pg_trgm`, `citext` or `pgcrypto`, a public webhook address, an embedding endpoint, a reverse proxy (the server terminates TLS itself), Node, React Native or Expo.

## 2. Build and run

### 2.1 Back end

Run every command from the repository root (the last block in step 6 changes into `core/` itself). [`core/README.md`](https://github.com/JackTaylor42/Ingenious/blob/main/core/README.md) has more detail.

1. **Install and start PostgreSQL 18**, and check that `psql` is on your `PATH`.
2. **Create the login role** `ingenious` with the `CREATEDB` permission.
3. **Install uv and the dependencies.** Skip the first two lines if uv is already installed.
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   export PATH="$HOME/.local/bin:$PATH"
   uv --version
   uv sync --project core
   ```
   This creates `core/.venv` and installs the packages listed in section 3. `uv sync` also installs the `dev` group (the test tools).
4. **Create `core/.env`.** It is git-ignored; never commit it. Put in it the variables named in section 4: at least `DATABASE_DSN` and one provider key.
5. **Create the database once.** It fails if the database already exists.
   ```bash
   ./core/bin/create_db.sh
   ```
   This runs `core/db/create.sql`: it creates the tables and seeds one user (`admin`, display name "ingenious admin", user ID 1) and one organization (`ingenious`) with that user as leader. The repository holds only a password hash for that user, not the password, so create your own account in the app. There is no other seed script.
6. **Start the server.** Choose one:
   - **Ubuntu with systemd** (the deployed setup). Install the unit once, then start it. The unit expects the checkout at `/home/ubuntu/Ingenious`, the user `ubuntu`, and `core.crt` and `core.key` in the repository root. `start.sh` needs passwordless `sudo`, because it calls `sudo -n`.
     ```bash
     sudo install -m 644 core/ingenious.service /etc/systemd/system/ingenious.service
     sudo systemctl daemon-reload
     sudo systemctl enable ingenious.service
     ./core/bin/start.sh
     ```
     The server listens on HTTPS port 443 with HTTP/2. Check it with `sudo systemctl status ingenious.service`.
   - **Local foreground run (macOS or Linux, no systemd, plain HTTP).** `core/README.md` describes a `start_local.sh` script, but that script was removed from the repository (commit `4ec2d4e`), so there is no checked-in local launcher. The command below is the one the removed script ran. It runs in the foreground; stop it with Ctrl+C (`stop.sh` only stops the systemd service). Use one worker only: the per-user chat guard lives in the process.
     ```bash
     source ./core/bin/source.sh
     cd core
     python -m granian main:app --interface asgi --host 127.0.0.1 --port 8000 --workers 1 --http auto --workers-kill-timeout 3
     ```
7. **Check it.** FastAPI serves interactive API docs at `/docs` (for the local run: `http://127.0.0.1:8000/docs`). The 39 endpoints are listed in `core/README.md` and specified in [`core/API usage.md`](https://github.com/JackTaylor42/Ingenious/blob/main/core/API%20usage.md).

### 2.2 iPhone app

1. Open `frontend/Ingenious.xcodeproj` in Xcode 26. There are no Swift packages to resolve.
2. Choose the **Ingenious** scheme and an iPhone simulator running iOS 26 (the screenshots on [View UI/UX](View-UI-UX) use the iPhone 17 Pro simulator). Press Run.
3. On the Welcome screen, check the **Server address** field at the bottom. It starts with the team's deployed back end (`AppModel.defaultServer` in `frontend/Ingenious/App/AppModel.swift`), so you can use the app without running your own back end. To use a local back end, enter `http://127.0.0.1:8000`. `frontend/Ingenious-Info.plist` allows plain HTTP to local network addresses only. The address is saved on the device.
4. Choose **Create account** (first name, last name, username, and a password of 8 to 20 characters with no spaces) or **Sign in**. The session ticket is kept in memory only and expires after an hour without requests.
5. **Running on a physical iPhone.** The checked-in project is set to one team member's Apple developer team and the bundle identifier `com.jack.ingenious`. In Xcode, open the Ingenious target, Signing & Capabilities, and choose your own team. If Xcode reports that the identifier is taken, change it to one unique to your team. A real phone cannot reach `127.0.0.1` on your Mac, so it needs the deployed server or your Mac's network address.
6. **Zoom from the app.** Connect Zoom opens a web sign-in session, so the server address must be an HTTPS address that is registered as the redirect URL in the Zoom app (section 4). The Zoom client ID is compiled into the app as `AppModel.zoomClientID`. It is public by design. If you use your own Zoom app, change that constant to your client ID.

### 2.3 Run the back end tests

The tests are in `core/test/`. They run offline and need no provider key, running server or real model call. The tests that use PostgreSQL are skipped unless you pass `--database`.

```bash
core/.venv/bin/python -m pytest -c core/test/pyproject.toml core/test -q
core/.venv/bin/python -m pytest -c core/test/pyproject.toml core/test --information-step 12 -m "not integration" -q
```

The first command is the default suite. The second adds all unit cases. For the database tests, create a separate, dedicated test database, set `TEST_DATABASE_DSN` in `core/.env` (never reuse `DATABASE_DSN`), then run the wrapper. It builds a temporary schema from `create.sql`, runs the suite with `--database`, and drops the schema:

```bash
source ./core/bin/source.sh
python core/test/run_database.py --information-step 12 --zoom-step 17
```

Stage options and the test map are in [`core/test/README.md`](https://github.com/JackTaylor42/Ingenious/blob/main/core/test/README.md). The app has no automated tests.

### 2.4 Stop and reset

```bash
./core/bin/stop.sh
./core/bin/delete_db.sh
```

`stop.sh` stops the systemd service and waits for it to exit. `delete_db.sh` permanently removes the configured application database and its data, and fails if connections remain; PostgreSQL itself keeps running. To start fresh, run `create_db.sh` and `start.sh` again. For a normal restart that keeps data, run `stop.sh` and `start.sh` only. To keep the service stopped across reboots, run `sudo systemctl disable --now ingenious.service`.

## 3. Direct dependencies

Versions are the ones locked in `core/uv.lock` (87 packages in all, counting the packages these depend on). Everything comes from [PyPI](https://pypi.org/). Passwords are hashed with scrypt from the Python standard library, so there is no password-hashing package.

### Back end libraries (Python)

| Library | Locked version | Used for |
| --- | --- | --- |
| [`fastapi`](https://fastapi.tiangolo.com/) | 0.162.0 | The HTTP API: 39 routes in `core/main.py`, a lifespan handler, request validation, and the `/docs` page |
| [`granian`](https://github.com/emmett-framework/granian) | 2.8.7 | The ASGI server (one worker; HTTPS with HTTP/2 in the deployed setup) |
| [`httpx`](https://www.python-httpx.org/) | 0.28.1 | Async HTTP calls to Zoom and to the weather API; also the transport handed to the provider SDKs |
| [`sse-starlette`](https://github.com/sysid/sse-starlette) | 3.6.0 | Server-sent events for the `/chat` stream |
| [`pydantic`](https://docs.pydantic.dev/) (v2, `>=2,<3`) | 2.12.5 | Strict types for the summary tool's input and FastAPI's validation |
| [`langchain`](https://pypi.org/project/langchain/) | 1.4.7 | Builds the chat and summary agents (`create_agent`) and loads chat models (`init_chat_model`) |
| [`langchain-core`](https://pypi.org/project/langchain-core/) | 1.7.4 | Message and tool types; saved chat messages use them |
| [`langgraph`](https://pypi.org/project/langgraph/) | 1.2.19 | The graph runtime under LangChain's agent. Declared in `pyproject.toml`; the code does not import it directly |
| [`langchain-cerebras`](https://pypi.org/project/langchain-cerebras/) | 0.8.2 | Cerebras chat models |
| [`langchain-groq`](https://pypi.org/project/langchain-groq/) | 1.1.3 | Groq chat models |
| [`langchain-mistralai`](https://pypi.org/project/langchain-mistralai/) | 1.1.6 | Mistral AI chat models |
| [`langchain-nvidia-ai-endpoints`](https://pypi.org/project/langchain-nvidia-ai-endpoints/) | 1.5.0 | NVIDIA chat models |
| [`langchain-openrouter`](https://pypi.org/project/langchain-openrouter/) | 0.2.9 | OpenRouter chat models |
| [`openrouter`](https://pypi.org/project/openrouter/) | 0.11.46 | OpenRouter's own SDK client, used for its retry settings |
| [`psycopg[binary]`](https://www.psycopg.org/psycopg3/docs/) | 3.3.6 (`psycopg-binary` 3.3.6) | Async PostgreSQL access with plain parameterized SQL (no ORM) |
| [`psycopg-pool`](https://www.psycopg.org/psycopg3/docs/advanced/pool.html) | 3.3.3 | The async connection pool |

### Development and test tools

| Tool | Locked version | Used for |
| --- | --- | --- |
| [`pytest`](https://docs.pytest.org/) | 9.2.0 | Test runner |
| [`pytest-asyncio`](https://pytest-asyncio.readthedocs.io/) | 1.4.1.post1 | Async tests (`asyncio_mode = "auto"` in `core/test/pyproject.toml`) |
| [`pytest-cov`](https://pytest-cov.readthedocs.io/) | 7.1.0 | Coverage reports |
| [`uv`](https://docs.astral.sh/uv/) | current | Environment and lock file |
| `psql` (comes with PostgreSQL) | 18 | Run by `create_db.sh` and `delete_db.sh` |
| [Xcode](https://developer.apple.com/xcode/) | 26 | Builds and runs the app |
| [Postman](https://www.postman.com/) (optional) | any | `core/test/postman/` holds a collection for the account and session endpoints |

No linter or type checker is configured in the repository.

### Services

| Service | Role |
| --- | --- |
| [PostgreSQL](https://www.postgresql.org/) 18 | Users, sessions, Zoom credentials, organizations, memberships, meetings, tasks with history, and chat messages. No extensions. |
| [systemd](https://systemd.io/) (Ubuntu) | Runs and restarts `ingenious.service`. |

The meeting summaries are plain files, not database rows: the fetched Zoom summary is saved as `{meeting_id}.md` and the Ingenious summary as `{meeting_id}.json` in the folders named by `TRANSCRIPT_DIRECTORY` and `SUMMARY_DIRECTORY`.

### External APIs and SDKs

| API | Used for |
| --- | --- |
| **Zoom** [OAuth](https://developers.zoom.us/docs/integrations/oauth/) (`zoom.us/oauth/authorize` and `/oauth/token`) and [REST](https://developers.zoom.us/docs/api/) (`/v2/users/me`, `/v2/meetings/{id}`, `/v2/past_meetings/...`, `/v2/meetings/{uuid}/meeting_summary`) | Connecting a host, finding and verifying a meeting and its past sessions, and downloading the Meeting Summary with AI Companion. No Zoom SDK and no webhook is used. |
| **Model providers**, each through its LangChain integration (OpenRouter also through its SDK): [Cerebras](https://inference-docs.cerebras.ai/), [Groq](https://console.groq.com/docs), [Mistral AI](https://docs.mistral.ai/), [NVIDIA](https://build.nvidia.com/), [OpenRouter](https://openrouter.ai/docs) | Chat answers and summary extraction. The provider and model list is configuration (below). |
| [Open-Meteo](https://open-meteo.com/en/docs) forecast API (`api.open-meteo.com`, no key) | The chat's demonstration `getWeather` tool. |
| Apple [`AuthenticationServices`](https://developer.apple.com/documentation/authenticationservices) (`ASWebAuthenticationSession`) | The app's Zoom sign-in. |

The model runners are listed in `core/utils/harness/runners.toml`. A runner is active when the environment variable named in its `api_key_env` field is set. For each request the server puts the active runners in a weighted random order and tries them in turn. It moves to the next one only if the current one failed before producing any output. Each attempt has a 120 second limit.

| Provider | Key variable | Models in `runners.toml` |
| --- | --- | --- |
| Cerebras | `CEREBRAS_API_KEY` | `qwen-3.8-27b` |
| Groq | `GROQ_API_KEY` | `qwen/qwen3.6-27b` |
| Mistral AI | `MISTRAL_API_KEY` | `ministral-14b-latest`, `ministral-8b-latest` |
| NVIDIA | `NVIDIA_API_KEY` | `mistralai/mistral-nemotron`, `nvidia/nemotron-3.5-lightning-30b-a3b`, `deepseek-ai/deepseek-v4-pro-0813`, `deepseek-ai/deepseek-v4-flash-0731`, `meta/muse-glimmer-30b`, `moonshotai/kimi-k3` |
| OpenRouter | `OPENROUTER_API_KEY` | `openrouter/auto` |

### Front end

A native iPhone app, one Xcode target named `Ingenious` (displayed as "Ingenious Meetings"), written in SwiftUI.

| Item | Detail |
| --- | --- |
| Language and target | Swift 6 language mode, iOS 26.0 minimum, iPhone only, portrait, light appearance |
| Swift packages | **None.** The project has no package references and uses no CocoaPods or Carthage |
| Apple frameworks | `SwiftUI`, `Foundation` (`URLSession` for all networking, including the chat stream), `Observation`, `AuthenticationServices`; UIKit types are reached through SwiftUI |
| Font | [Figtree](https://github.com/erikdkennedy/figtree) 2.002, one variable font, `frontend/Ingenious/Figtree-Variable.ttf`. It is bundled and registered through `UIAppFonts` in `frontend/Ingenious-Info.plist`, so there is nothing to install. Copyright 2022 The Figtree Project Authors; licensed under the [SIL Open Font License 1.1](https://openfontlicense.org/) |
| Tests | None |

## 4. Configuration you must supply

### Back end

Settings are environment variables, read from `core/.env` by `core/bin/source.sh` (git-ignored; keep it local). Only the names are listed here. For a different file, pass its path as the argument to `create_db.sh`, `delete_db.sh` or `stop.sh`; the systemd service reads `core/.env` unless you change the `ExecStart` line in `ingenious.service`.

| Variable | Needed for | Meaning |
| --- | --- | --- |
| `DATABASE_DSN` | Always. The server does not start without it. | PostgreSQL connection settings in keyword form: `host`, `port`, `dbname`, `user` (the role `ingenious`), and an optional `password`, separated by spaces, with unquoted values that contain no spaces. `dbname` must be an application database, not `postgres` or a template. |
| `CEREBRAS_API_KEY`, `GROQ_API_KEY`, `MISTRAL_API_KEY`, `NVIDIA_API_KEY`, `OPENROUTER_API_KEY` | At least one, always. The server does not start with none. | A provider key. Setting one activates that provider's runners. |
| `ZOOM_CLIENT_ID`, `ZOOM_CLIENT_SECRET` | The Zoom features | From the Zoom app. |
| `ZOOM_REDIRECT_URL` | The Zoom features | The HTTPS back end address ending in `/oauth/zoom/callback`. |
| `TRANSCRIPT_DIRECTORY` | Getting a Zoom summary; creating a summary | Folder, relative to `core/`, where the fetched Zoom summary is saved. Created when needed. |
| `SUMMARY_DIRECTORY` | Creating a summary; reading it | Folder, relative to `core/`, where the Ingenious summary is saved. If it is unset, meeting reads return empty summary fields. |
| `ZOOM_TEST_USER_ID` | Optional, testing only | An existing Ingenious user ID. It turns on a code-only Zoom authorization test through the callback route. Leave it unset for normal use. |
| `TEST_DATABASE_DSN` | The database tests only | The dedicated test database. It is never replaced by `DATABASE_DSN`. |

A missing Zoom variable does not stop the server. A Zoom route that needs it returns HTTP 500. The chat works with no Zoom settings.

### Zoom app

Needed only for the Zoom features. Create a **user-managed General App** in the [Zoom App Marketplace](https://marketplace.zoom.us/) that uses the confidential authorization-code flow.

1. Add these user-level scopes: `user:read:user`, `meeting:read:list_meetings`, `meeting:read:meeting`, `meeting:read:list_past_instances`, `meeting:read:past_meeting` and `meeting:read:summary`. After a scope change, each user must authorize again.
2. Register `https://<your back end>/oauth/zoom/callback` as the OAuth redirect URL and in the allow list. Set the same value as `ZOOM_REDIRECT_URL`. For local testing, use Zoom's development credentials.
3. Set `ZOOM_CLIENT_ID` and `ZOOM_CLIENT_SECRET` in `core/.env`, and the client ID in `AppModel.zoomClientID` in the app (`frontend/Ingenious/Zoom/ZoomActions.swift`).
4. The meeting host needs a paid license and must have Meeting Summary with AI Companion started, manually or automatically. Participants may be on a Basic plan. End-to-end encrypted meetings are not supported. Only non-PMI scheduled meetings (one-time, or recurring with a fixed time) can be registered.

### App

The app reads no environment variables and holds no secret. The two values to know are the server address, which you type on the Welcome screen, and the public Zoom client ID in `AppModel.zoomClientID` (`frontend/Ingenious/Zoom/ZoomActions.swift`).

## 5. Where to read next

- **How the back end runs, resets and is configured:** [`core/README.md`](https://github.com/JackTaylor42/Ingenious/blob/main/core/README.md). **Every endpoint, with request and response shapes:** [`core/API usage.md`](https://github.com/JackTaylor42/Ingenious/blob/main/core/API%20usage.md).
- **What each screen does and why:** [View UI/UX](View-UI-UX).
- **The original design and the reasons behind it:** [Project Architecture and Features](Project-Architecture-and-Features). It describes the planned webhook, queue, worker and vector-search system, which was not built; the sections above describe what runs.
- **Rules for coding agents and contributors:** [AGENTS.md and Honor Code and Peer-Review Pledge](AGENTS.md-and-Honor-Code-and-Peer-Review-Pledge). The repository's own `AGENTS.md` is current and also holds the approved prototype and front end exceptions.
