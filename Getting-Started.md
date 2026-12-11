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

The default database connections are defined in `core/config.toml`. If you use a different PostgreSQL connection, copy `core/config.local.example.toml` to `core/config.local.toml` and set `DATABASE_DSN` before creating the database. For database tests, set `TEST_DATABASE_DSN` in the same file if you need to override the test database connection.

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

Leave `SERVER_IP` blank in `core/config.local.toml` for local development. Fill it in during Step 5 when deploying to a public IP address.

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
| `core/config.local.toml` | Deployment settings, including the public server IP and HTTPS certificate paths. |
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

From your computer, open `https://YOUR_PUBLIC_IPV4/docs` in a browser. Use the server address and port your clients will connect to. If the FastAPI documentation page loads without a certificate warning, the backend is reachable over HTTPS and your browser trusts its certificate.

If you requested a new Certbot certificate, configure Certbot to restart Ingenious after each successful renewal. [Certbot renewal configuration](https://eff-certbot.readthedocs.io/en/stable/using.html#modifying-the-renewal-configuration-of-existing-certificates)

```bash
sudo /snap/bin/certbot reconfigure --cert-name ingenious \
  --deploy-hook 'systemctl restart ingenious.service'
```

### 6. Create and connect a Zoom app

1. In the Zoom App Marketplace, select **Develop → Build an app → General App**. Choose **User-managed** and use the **Development** settings for testing. Your Zoom account needs developer access. [Zoom app creation instructions](https://developers.zoom.us/docs/integrations/create/)
2. Set both **OAuth Redirect URL** and the **OAuth Allow Lists** entry to `https://YOUR_PUBLIC_IPV4/oauth/zoom/callback`. If clients connect by hostname, use that hostname in the URL, leave `SERVER_IP` blank, and add `Environment=ZOOM_REDIRECT_URL=https://YOUR_HOSTNAME/oauth/zoom/callback` to the service’s `[Service]` section. Run `sudo systemctl daemon-reload` after editing the service. [Zoom redirect configuration](https://developers.zoom.us/docs/build-flow/basic-info/oauth-info/)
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

The Ingenious iPhone app is a native SwiftUI app for iOS 26. It lives in `frontend/`, builds from one Xcode project, and uses no third-party Swift packages, so Xcode supplies everything it needs. These steps assume a Mac. You can build and run the app before the backend is ready, but you need the backend from the section above to sign in. [Frontend Layout](Frontend-Layout) maps the source files, and [View UI/UX](View-UI-UX) shows each screen.

### 1. Install Xcode and a simulator

The project has an iOS 26.0 deployment target (`IPHONEOS_DEPLOYMENT_TARGET`), builds in the Swift 6 language mode (`SWIFT_VERSION = 6.0`), and turns on main-actor default isolation and approachable concurrency, which are Swift 6.2 settings. It therefore needs Xcode 26 or later. We built and checked the app with Xcode 26.6 (Swift 6.3, iOS 26.5 SDK) on macOS 26.5. Apple's [Xcode system requirements](https://developer.apple.com/xcode/system-requirements) table lists the macOS version each release runs on. Xcode 26.0 through 26.3 run on macOS Sequoia 15.6 or later, and Xcode 26.4.1 through 26.6 need macOS Tahoe 26.2 or later.

Install Xcode from the [Mac App Store](https://apps.apple.com/us/app/xcode/id497799835), open it once, and accept the license and the component installs it offers. The App Store carries only Apple's newest Xcode, which was Xcode 27.2 when we wrote this page. We have not built the project with Xcode 27. If it fails there, install Xcode 26.6 from the Xcode downloads on developer.apple.com, which ask you to sign in with an Apple Account.

Xcode also needs the iOS platform and a simulator runtime. If it did not install them for you, open **Xcode → Settings → Components** and click **Get** next to iOS, as Apple's [instructions for installing additional Xcode components](https://developer.apple.com/documentation/xcode/downloading-and-installing-additional-xcode-components) describe. Any iPhone simulator on iOS 26.0 or later works. To use a physical iPhone instead, it must run iOS 26 and have Developer Mode turned on, which Apple's [Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) explain.

### 2. Get the code and open the project

Clone the repository with the same GitHub access the Backend section uses, then open the project.

```bash
git clone https://github.com/JackTaylor42/Ingenious.git
cd Ingenious
open frontend/Ingenious.xcodeproj
```

The project has one target and one scheme, both named **Ingenious**, and no packages to resolve. The app appears on the home screen as "Ingenious Meetings", and its bundle identifier is `com.jack.ingenious`.

The committed project uses automatic signing and does not name a development team. That is enough for the Simulator, which Xcode signs locally without a team. A build for a physical iPhone fails with the message `Signing for "Ingenious" requires a development team` until you choose one. To run on a phone, sign in to **Xcode → Settings → Apple Accounts** with an Apple Developer Program account or a personal Apple Account. Then select the **Ingenious** target, open **Signing & Capabilities**, choose your **Team**, and replace the bundle identifier with one that is unique to you, because `com.jack.ingenious` is tied to its original team. Apple's [steps for signing on a physical device](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices) cover the same setup. Xcode writes your team into the project file, so keep that change out of any commit.

### 3. Build and run

In Xcode, choose the **Ingenious** scheme, choose an iPhone simulator running iOS 26 or later from the run destination menu, and press **Run**. The Simulator opens on the Welcome screen.

To check the build from a terminal without Xcode's window or any signing, run this from the `Ingenious` directory.

```bash
xcodebuild -project frontend/Ingenious.xcodeproj -scheme Ingenious \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath frontend/build/DerivedData CODE_SIGNING_ALLOWED=NO build
```

It finishes with `BUILD SUCCEEDED` and leaves the app at `frontend/build/DerivedData/Build/Products/Debug-iphonesimulator/Ingenious.app`. Git ignores the `frontend/build/` folder. The only warning is Xcode's note that it found no AppIntents.framework dependency, which does not matter here. If `xcodebuild` says the active developer directory is a command line tools instance, run `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` and try again.

### 4. Point the app at your backend

The app has no server list. The Welcome screen ends with a **Server address** field, which holds the address the app sends every request to. The app remembers what you type there between launches. The field starts out filled with the address of the team's deployed server. Replace it with your own backend's address before you create an account. Enter the scheme and host, plus a port if the server uses one, with no path and no trailing slash, because the app adds paths such as `/users/login` itself. To change the starting value, edit `defaultServer` in [`AppModel.swift`](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/AppModel.swift).

For the HTTPS deployment from [step 5 of the Backend section](#5-deploy-over-https), enter `https://YOUR_PUBLIC_IPV4`, or `https://` followed by your hostname. The app uses the system's normal certificate checks and has no option to skip them. The certificate must therefore be one iOS trusts, such as the Let's Encrypt certificate that step requests, and it must cover the address you type.

For local testing, start the backend on your Mac with `./core/bin/start.sh --local` from [step 4 of the Backend section](#4-configure-the-model-and-start-locally) and enter `http://127.0.0.1:8000` in the Simulator, which shares your Mac's network. Plain HTTP works only because `frontend/Ingenious-Info.plist` sets `NSAllowsLocalNetworking` to true inside `NSAppTransportSecurity`. Apple's [description of that key](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity/nsallowslocalnetworking) says it lets an app connect to unqualified host names, `.local` names and IP addresses without HTTPS. The plist sets no broader exception, so every other host name must use HTTPS. A physical iPhone cannot use `127.0.0.1`, because that address refers to the phone itself. Use the HTTPS server there.

### 5. Connect Zoom

[Step 6 of the Backend section](#6-create-and-connect-a-zoom-app) creates the Zoom app and says to put its Development Client ID in `zoomClientID`. That is still correct. The value is a `static let` in [`ZoomActions.swift`](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift) that currently holds the team's own Client ID. Replace the string with yours and rebuild. A Client ID is public by design. The Client Secret stays on the server in `core/secret.toml` and never goes into the app. Zoom's [create an OAuth app](https://developers.zoom.us/docs/integrations/create/) and [Local Test](https://developers.zoom.us/docs/build-flow/local-test/) pages cover creating the app and authorizing your account for it.

Connect Zoom is in the **Zoom** section of the Account screen, which you reach from the Organization tab. After a successful connection the section reads "Already connected to Zoom." and the button becomes **Reconnect Zoom**. Tapping the button opens Zoom's authorization page, `https://zoom.us/oauth/authorize`, in the system web sign-in sheet (`ASWebAuthenticationSession`). The sheet uses an ephemeral browser session, so it shares no cookies with Safari and Zoom asks you to sign in each time. The authorization request names a redirect URL made of your server address plus `/oauth/zoom/callback`. Zoom only redirects to a URL registered for the app, so that address must match the **OAuth Redirect URL** and **OAuth Allow Lists** entry from the Backend section exactly. Your backend receives Zoom's answer at that URL and forwards it with a redirect to `ingenious://oauth/zoom/callback`, carrying the authorization code and the `state` value.

The app does not register `ingenious://` as a URL type in its Info.plist. The sign-in sheet is created with the custom callback scheme `ingenious`, and it intercepts that redirect and returns the URL to the app. The app checks that `state` matches the value it generated for this attempt, then sends the code to your backend, which trades it for tokens using the Client Secret. If you cancel the sheet, nothing happens. A mismatched `state` or a missing code shows an error under the button.

### 6. Permissions and calendar sync

The only permission the app asks for is calendar access. `frontend/Ingenious-Info.plist` declares `NSCalendarsFullAccessUsageDescription` with the text "Ingenious adds your meetings and your tasks with a due date to the calendar you choose." iOS shows that text the first time you turn on calendar sync. The app uses EventKit and asks for full access so that it can update and remove the events it made earlier. The app declares no camera, microphone, location or notification use, and the project has no entitlements file. Besides the calendar text, the plist registers the bundled font and the networking exception from step 4. The project settings limit the app to iPhone in portrait orientation.

To try calendar sync, sign in, open **Organization → Account**, and turn on **Add to my calendar** in the Calendar section. Allow full calendar access when iOS asks, then pick a calendar from the **Calendar** row. The Simulator offers its local calendars, and on a phone with a Google account added under **Settings → Calendar**, that account's calendars appear in the same list. Each meeting becomes a one-hour event at its start time. Each open task that is assigned to you and has a due date becomes an all-day event titled "Task: …". To see a task event without Zoom, create a task, give it a due date, and assign it to yourself, then look in the Calendar app. Turning the switch off removes the events Ingenious added. If you decline access, the app shows "Calendar access is off. Allow it for Ingenious in Settings, then try again."

### 7. First run

With the backend running and the server address set, the first run goes like this.

1. On the Welcome screen, choose **Create account**, enter a first name, last name, username and a password of 8 to 20 characters with no spaces, and tap **Create account**. The app creates the account on your server and signs you in. Next time, use **Sign in**.
2. A new account belongs to no organization, so the app shows "You're not in an organization yet." Choose **Create an organization** and enter a name. You become its President, and the organization starts with the roles President and Guest. A second account can use **Join an organization** with that name instead and receives the organization's default role, which is Guest until the President changes it.
3. The app then shows four tabs: Meetings, Tasks, Ask and Organization.

Without Zoom you can already use most of the app. As the President you can add tasks by hand from **New task** at the top of the Tasks tab, with an overview, a due date, to-dos and assignees. Each role has two switches, edit meetings and edit tasks, and the app shows the matching controls only to roles that have them. The Organization tab lists the people in your organization and a **Roles** screen. There the President changes a person's role, creates and edits roles, and chooses the default role. The Ask tab answers questions through the model you configured in Backend step 4. The Meetings tab shows "No meetings yet" because meetings come only from Zoom.

To bring in a meeting, open **Organization → Account** and tap **Connect Zoom** as described in step 5. Then go to the Meetings tab, tap **Register a meeting**, enter the meeting number from the Zoom invite, tap **Find meeting**, choose the meeting, give it a title and tap **Register**. After the meeting ends and Zoom has produced its summary, open the meeting, tap **Get Zoom summary** under **Meeting controls**, choose the ended session and tap **Get**. A role with the edit-meetings switch sees these controls. The backend fetches Zoom's summary, and **Create summary** then proposes topics, decisions and tasks from it, which can take up to two minutes. The proposed tasks appear on the meeting. Tick the ones you want, tap **Apply selected tasks**, choose who can see them and tap **Apply** to turn them into tasks. Applying needs a role with the edit-tasks switch.

### Direct third-party dependencies (iOS app)

The app has no third-party code. The Xcode project has no Swift package references, and the repository has no Podfile, Cartfile or Package.swift. It links only frameworks that ship with the iOS SDK, imported by the sources: SwiftUI, Foundation, Observation, EventKit and AuthenticationServices. The code also uses UIKit types such as `UINavigationBar`, which SwiftUI makes available. The one bundled asset is the Figtree variable font, `frontend/Ingenious/Figtree-Variable.ttf` (version 2.002, copyright 2022 The Figtree Project Authors), which the plist registers with `UIAppFonts`. It is licensed under the SIL Open Font License 1.1, and the [license text](https://github.com/erikdkennedy/figtree/blob/master/OFL.txt) is in the font's own repository. Apart from Apple's tools, the app depends on your own backend and on the Zoom OAuth app from step 5. It talks to nothing else.

| Area | Dependencies |
| --- | --- |
| Tools | macOS, Xcode 26.6 with the iOS 26 SDK and the Swift 6 language mode, an iPhone simulator on iOS 26 or a physical iPhone on iOS 26, Git |
| Apple frameworks | SwiftUI, Foundation, Observation, EventKit, AuthenticationServices |
| Bundled font | Figtree variable font 2.002, SIL Open Font License 1.1 |
| Package managers | None: no Swift packages, CocoaPods or Carthage |
| Services | The Ingenious backend, a Zoom OAuth app (Development), and for a physical iPhone an Apple Account to sign the build |
