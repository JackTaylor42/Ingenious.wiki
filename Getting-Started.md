# Getting Started

## Backend

These steps use **Ubuntu 26.04 LTS on x86-64**. Run the commands as the Linux user who will run Ingenious. Use `sudo` for system setup.

### 1. Install the tools and Python dependencies

```bash
sudo apt update
sudo apt install -y git curl ca-certificates vim \
  postgresql-18 postgresql-client-18 postgresql-18-pgvector
sudo systemctl enable --now postgresql
```

In Vim, press `i` to edit. Press `Esc`, type `:wq`, and press Enter to save and exit. Run `vimtutor` for an interactive introduction.

Clone the repository using a GitHub account with read access. If Git prompts for credentials, use your GitHub username and an access token with read access. Run the remaining commands from the `Ingenious` directory unless noted otherwise.

```bash
git clone https://github.com/JackTaylor42/Ingenious.git
cd Ingenious

curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"

uv sync --project core --python 3.14 --locked --no-dev
```

This creates `core/.venv` and installs the versions in `core/uv.lock`, including Tantivy. Skip the installer if you already have `uv`. To install the test tools, run the sync command without `--no-dev`.

### 2. Create the PostgreSQL database

Create the `ingenious` database login. When prompted, choose a password using letters and numbers. Enable pgvector in `template1` so the new application database inherits it.

```bash
sudo -u postgres createuser --createdb --pwprompt ingenious
sudo -u postgres psql -d template1 \
  -c 'CREATE EXTENSION IF NOT EXISTS vector;'

touch ~/.pgpass
chmod 600 ~/.pgpass
vim ~/.pgpass
```

Add this line to `~/.pgpass`, replacing `YOUR_DATABASE_PASSWORD` with the password you just chose.

```text
localhost:5432:*:ingenious:YOUR_DATABASE_PASSWORD
```

Save the file and create the database once.

```bash
./core/bin/create_db.sh
```

The script should report `Database creation succeeded`.

### 3. Set up Tantivy and the embedding model

Tantivy is already installed in `core/.venv`. The backend creates its keyword index in `core/.rag/index` at startup. Download both embedding model files so the backend can also search by meaning. The model runs on the CPU.

```bash
mkdir -p core/.rag/model core/.rag/index

model_url=https://huggingface.co/BAAI/bge-small-en-v1.5/resolve/5c38ec7c405ec4b44b94cc5a9bb96e735b38267a
curl -fL "$model_url/tokenizer.json" -o core/.rag/model/tokenizer.json
curl -fL "$model_url/onnx/model.onnx" -o core/.rag/model/model.onnx
```

Set up search before adding data. Ingenious indexes new tasks and imported Zoom summaries as they are saved.

### 4. Configure the model and start locally

```bash
cp -n core/config.local.example.toml core/config.local.toml
cp -n core/secret.example.toml core/secret.toml
chmod 600 core/secret.toml
vim core/runner.toml
```

The checked-in `runner.toml` is an example. To use it as written, put your API key in `core/secret.toml` under the name already listed in `[runner.env]`.

To use another model, set `model_provider` and `model` in `[runner]`. Choose a model that supports tool calling and a provider whose LangChain integration is installed. Update or remove the example's provider-specific settings in `[runner.options]`, `[runner.chat]`, and `[runner.summary]`. Use the last two sections for settings specific to chat or meeting summaries.

If the provider requires an API key, set the **key name** in `runner.toml`.

```toml
[runner.env]
api_key = "MODEL_API_KEY"
```

Open `core/secret.toml` in Vim and put the actual key under that name. Leave the Zoom fields blank until Step 6.

```toml
MODEL_API_KEY = "YOUR_API_KEY"
```

| File | Purpose |
| --- | --- |
| `core/config.toml` | Shared database, port, search, and storage defaults. |
| `core/config.local.toml` | Server settings, including HTTPS certificate paths. |
| `core/secret.toml` | Model and Zoom credentials. Git ignores this file. |
| `core/runner.toml` | Model settings for chat and meeting summaries. |
| `core/toolbox.toml` | Per-request limits for individual agent tools. |

```bash
./core/bin/start.sh --local
```

Open [the local API documentation](http://127.0.0.1:8000/docs). The server runs in the foreground. Press **Ctrl+C** to stop it.

### 5. Deploy over HTTPS

Stop the local server and allow incoming TCP port **443** in your cloud firewall.

#### Use an existing certificate

The certificate must cover the public IP address or hostname clients use. In `core/config.local.toml`, enter the paths to the full certificate chain and its matching private key.

```toml
TLS_CERTIFICATE = "/absolute/path/to/fullchain.pem"
TLS_PRIVATE_KEY = "/absolute/path/to/privkey.pem"
```

If clients connect by IP, also set `SERVER_IP` to that address. The service user needs read access to both files. For root-owned certificate files, follow the `LoadCredential` instructions under **Install the service**. Restart `ingenious.service` after the certificate is renewed so it loads the updated files.

#### Request a new certificate

Use a stable public IPv4 address. Also allow incoming TCP port **80** for Certbot to issue and renew the certificate. Replace `YOUR_PUBLIC_IPV4` with your address. [Let's Encrypt IP certificate instructions](https://letsencrypt.org/2026/03/11/shorter-certs-certbot)

```bash
sudo apt install -y snapd
sudo snap install --classic certbot
sudo /snap/bin/certbot certonly --standalone \
  --preferred-profile shortlived --cert-name ingenious \
  --ip-address YOUR_PUBLIC_IPV4
```

In `core/config.local.toml`, enter your IP and these certificate paths. The service will make the Certbot files available at these paths when it starts.

```toml
SERVER_IP = "YOUR_PUBLIC_IPV4"
TLS_CERTIFICATE = "/run/credentials/ingenious.service/fullchain.pem"
TLS_PRIVATE_KEY = "/run/credentials/ingenious.service/privkey.pem"
```

#### Install the service

```bash
sudo install -m 644 core/ingenious.service.example \
  /etc/systemd/system/ingenious.service
sudo vim /etc/systemd/system/ingenious.service
```

In `[Service]`, set `User` to your Linux username and `WorkingDirectory` to the absolute path to this checkout’s `core/` directory. Run `id -un` and `realpath core` to find those values.

For the Certbot certificate above, or any root-owned certificate, add these two lines to `[Service]`. For an existing certificate, use its actual source paths here and set `TLS_CERTIFICATE` and `TLS_PRIVATE_KEY` in `config.local.toml` to the corresponding `/run/credentials/ingenious.service/` paths shown above. [systemd file access for services](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#LoadCredential=ID:PATH)

```ini
LoadCredential=fullchain.pem:/etc/letsencrypt/live/ingenious/fullchain.pem
LoadCredential=privkey.pem:/etc/letsencrypt/live/ingenious/privkey.pem
```

Save the file and start the service.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ingenious.service
```

Open `/docs` at your HTTPS address. If you requested a new Certbot certificate, configure Certbot to restart Ingenious after each successful renewal. [Certbot renewal configuration](https://eff-certbot.readthedocs.io/en/stable/using.html#modifying-the-renewal-configuration-of-existing-certificates)

```bash
sudo /snap/bin/certbot reconfigure --cert-name ingenious \
  --deploy-hook 'systemctl restart ingenious.service'
```

### 6. Create and connect a Zoom app

1. In the Zoom App Marketplace, select **Develop → Build an app → General App**. Choose **User-managed** and use the **Development** settings for testing. Your Zoom account needs developer access. [Zoom app creation instructions](https://developers.zoom.us/docs/integrations/create/)
2. Set both **OAuth Redirect URL** and the **OAuth Allow Lists** entry to `https://YOUR_PUBLIC_IPV4/oauth/zoom/callback`. If clients connect by hostname, use that hostname in the URL, leave `SERVER_IP` unset, and add `Environment=ZOOM_REDIRECT_URL=https://YOUR_HOSTNAME/oauth/zoom/callback` to the service’s `[Service]` section. Run `sudo systemctl daemon-reload` after editing the service. [Zoom redirect configuration](https://developers.zoom.us/docs/build-flow/basic-info/oauth-info/)
3. Under **Scopes**, add these user-level permissions:

   ```text
   user:read:user
   meeting:read:list_meetings
   meeting:read:meeting
   meeting:read:list_past_instances
   meeting:read:past_meeting
   meeting:read:summary
   ```

4. Open `core/secret.toml` in Vim. Set `ZOOM_CLIENT_ID` and `ZOOM_CLIENT_SECRET` to the app’s Development credentials, then run `sudo systemctl restart ingenious.service`.
5. In the iOS checkout, set `zoomClientID` in `frontend/Ingenious/Zoom/ZoomActions.swift` to the same Development Client ID. Rebuild the app, point it at your HTTPS server, and choose **Connect Zoom** with the account that will host meetings. [Zoom Local Test instructions](https://developers.zoom.us/docs/build-flow/local-test/)
6. On a licensed Zoom host account, enable **Meeting summary with AI**. Start it during a test meeting and wait for the summary to appear in Zoom afterward. Ingenious can then import the Zoom summary and generate proposed tasks. [Enable Zoom Meeting Summary](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0057960)

### Direct third-party dependencies

| Area | Dependencies |
| --- | --- |
| Runtime and deployment | Python, Bash, systemd, PostgreSQL 18, `psql`, pgvector |
| Setup tools | Git, curl, Vim, `uv`, APT. The new certificate option also uses Snap, Certbot, and Let's Encrypt. |
| Web API and streaming | `fastapi`, `starlette`, `granian`, `httpx`, `sse-starlette`, `pydantic` |
| Database access | `psycopg[binary]`, `psycopg-pool` |
| Agent and model access | `langchain`, `langchain-core`, `langgraph`, `langchain-openai`, and the API of the configured model provider |
| Additional model integrations declared in the project | `langchain-cerebras`, `langchain-groq`, `langchain-mistralai`, `langchain-nvidia-ai-endpoints`, `langchain-openrouter`, `openrouter` |
| Search | `tantivy`, `onnxruntime`, `tokenizers`, `numpy`, `markdown-it-py`, `semantic-text-splitter`, BAAI `bge-small-en-v1.5` |
| Zoom integration | Zoom OAuth and Zoom REST API |
| Test tools | `pytest`, `pytest-asyncio`, `pytest-cov` |

## Frontend

<!-- Frontend build and setup instructions go here. -->
