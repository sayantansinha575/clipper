# AI Shorts Studio

Self-hosted full-stack video clipping studio that converts long-form horizontal videos into vertical **9:16** Shorts (`1080×1920`) with local word-level speech transcription (`faster-whisper`), AI clip selection (**Ollama** and/or **Google Gemini**), animated burned-in ASS captions, and **FFmpeg** rendering.

---

## Features

- **AI Auto Shorts**: Transcribes audio locally with `faster-whisper`, detects scene transitions, and selects viral standalone clips using Ollama (`qwen3.5:4b` or any model) or Gemini.
- **Select Portion & Clip**: Interactive filmstrip range scrubber to mark an exact `[Start → End]` segment and either:
  - **Convert as Single Clip** directly (no AI wait required), or
  - **Create Multiple Clips (AI)** strictly inside that selected portion.
- **Raw Videos Library**: Uploaded source videos remain stored on the server (`storage/uploads/`) so you can preview and reuse them across multiple jobs without re-uploading.
- **Full-Frame & Split-Screen Framing**: Standard centered 9:16 crop or dual-panel **Split-Screen** layout (interactive top-panel region selector + full-frame bottom panel).
- **Caption Presets & Re-rendering**: Viral Yellow, MrBeast, Hormozi, Karaoke, Podcast, Minimal White, and Custom styles with pause-aware phrase splitting and instant single-clip re-rendering.
- **SQLite Persistence & Real-Time Queue**: Built-in `node:sqlite` database, SSE live job progress, disk-space safety checks, and ZIP export.

---

## Prerequisites & Runtime Requirements

| Dependency | Minimum Version | Notes |
| :--- | :--- | :--- |
| **Node.js** | **22.18+ LTS** (or **24 LTS**) | Required for built-in `node:sqlite` and native `.ts` execution (`node server.ts`) |
| **FFmpeg & FFprobe** | **4.4+** (6.x/7.x recommended) | Must be available on system `PATH` |
| **Python** | **3.10 – 3.12** | Required only if using local CPU `faster-whisper` transcription (recommended) |
| **Ollama** *(Optional)* | Latest | Recommended for **$0 local/private AI** (`qwen3.5:4b`) |
| **Gemini API Key** *(Optional)* | — | Cloud AI fallback or primary (`AI_PROVIDER=gemini_with_ollama_fallback` or `gemini_only`) |

---

# Part 1: Ubuntu VPS Setup (Production — Start to End)

Tested on **Ubuntu 22.04 / 24.04 LTS** (e.g., GCP `e2-standard-4`, Hetzner, DigitalOcean, AWS EC2).

### 1. Update System & Install FFmpeg, Python, Build Tools & Fonts

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y \
  git curl unzip build-essential \
  ffmpeg python3 python3-venv python3-pip \
  fonts-dejavu-core fonts-liberation fonts-noto-core
```

Verify FFmpeg and Python:

```bash
ffmpeg -version | head -n 1
ffprobe -version | head -n 1
python3 --version
```

> **Tip:** Installing `fonts-dejavu-core`, `fonts-liberation`, and `fonts-noto-core` ensures burned-in ASS subtitle fonts render cleanly on headless Linux servers.

---

### 2. Install Node.js 22 LTS

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
node -v   # Should be v22.18+ (or v22.x+)
npm -v
```

*(If `node -v` is below `22.18`, upgrade to the latest 22.x or 24.x LTS from NodeSource so `node server.ts` runs without TypeScript flags.)*

---

### 3. Clone the Repository

```bash
sudo mkdir -p /opt/ai-shorts-studio
sudo chown "$USER":"$USER" /opt/ai-shorts-studio
git clone https://github.com/<YOUR_GITHUB_USER>/<YOUR_REPO>.git /opt/ai-shorts-studio
cd /opt/ai-shorts-studio
```

---

### 4. Configure Environment Variables (`.env`)

Copy `.env.example` to `.env` and edit it:

```bash
cp .env.example .env
nano .env
```

Recommended `.env` for a **zero-cost Ollama setup**:

```env
AI_PROVIDER="ollama_only"
OLLAMA_BASE_URL="http://127.0.0.1:11434"
OLLAMA_MODEL="qwen3.5:4b"

# Optional: set if using Gemini cloud or gemini_with_ollama_fallback
GEMINI_API_KEY="MY_GEMINI_API_KEY"

APP_URL="http://YOUR_SERVER_IP_OR_DOMAIN"
STORAGE_ROOT="./storage"
MAX_UPLOAD_MB="2048"
MIN_FREE_DISK_MB="1024"

# Optional: set a strong secret if exposing publicly
ADMIN_API_KEY=""
ALLOWED_ORIGINS=""
```

---

### 5. Set Up Ollama (Local on Same VPS or Second VPC VM)

#### Option A: Install Ollama on the Same VPS
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen3.5:4b
```
Keep `OLLAMA_BASE_URL="http://127.0.0.1:11434"` in `.env`.

#### Option B: Connect to a Second Ollama VM on the Same Private VPC
1. On the **Ollama VM**, bind Ollama to all interfaces:
   ```bash
   sudo systemctl edit ollama
   ```
   Add:
   ```ini
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0:11434"
   ```
   Restart Ollama:
   ```bash
   sudo systemctl restart ollama
   ```
2. Allow TCP port `11434` in your cloud firewall **only** from your app VM's private IP (never `0.0.0.0/0`).
3. Set `OLLAMA_BASE_URL="http://<OLLAMA_VM_PRIVATE_IP>:11434"` in `/opt/ai-shorts-studio/.env`.

#### Option C: Remote Ollama over SSH Tunnel
```bash
ssh -f -N -L 11434:127.0.0.1:11434 user@YOUR_OLLAMA_HOST
```
Keep `OLLAMA_BASE_URL="http://127.0.0.1:11434"`.

---

### 6. Install Dependencies, Build App & Install `faster-whisper`

Run the included installer script:

```bash
cd /opt/ai-shorts-studio
chmod +x deploy/scripts/*.sh
./deploy/scripts/install.sh
```

What `install.sh` does automatically:
1. Checks `ffmpeg`, `ffprobe`, `python3`, and `node` (22+).
2. Runs `npm ci || npm install` and `npm run build` (builds frontend into `dist/`).
3. Creates `.venv-whisper/` and installs `faster-whisper==1.1.1` + `requests`.
4. Creates `storage/{uploads,output,temp,clips,subtitles,thumbnails,logs}`.

> To skip installing `faster-whisper` (e.g., if using `gemini_only`), run `SKIP_WHISPER_INSTALL=1 ./deploy/scripts/install.sh`.

---

### 7. Test Run Manually (Quick Sanity Check)

```bash
cd /opt/ai-shorts-studio
NODE_ENV=production node server.ts
```

Visit `http://<YOUR_VPS_IP>:3000` (or `curl http://127.0.0.1:3000/api/health`).  
Press `Ctrl + C` once verified.

---

### 8. Run Permanently in Background with `systemd`

Check that `User=` in `deploy/systemd/ai-shorts-studio.service` matches your Linux username (default is `ubuntu`):

```bash
nano deploy/systemd/ai-shorts-studio.service
```

Install and start the service:

```bash
sudo cp deploy/systemd/ai-shorts-studio.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now ai-shorts-studio
sudo systemctl status ai-shorts-studio
```

View live logs anytime:

```bash
sudo journalctl -u ai-shorts-studio -f
```

*(Alternatively, without systemd, you can use `./deploy/scripts/start.sh` and `./deploy/scripts/stop.sh`.)*

---

### 9. Configure Nginx Reverse Proxy & Free HTTPS (Optional)

1. Install Nginx & Certbot:
   ```bash
   sudo apt install -y nginx certbot python3-certbot-nginx
   ```
2. Update `server_name` in `deploy/nginx/ai-shorts-studio.conf` to your domain or server IP:
   ```bash
   sudo cp deploy/nginx/ai-shorts-studio.conf /etc/nginx/sites-available/ai-shorts-studio
   sudo nano /etc/nginx/sites-available/ai-shorts-studio
   ```
   *(The config already includes `client_max_body_size 2048M;`, `proxy_buffering off;` for real-time SSE progress, and `proxy_read_timeout 3600s;`.)*
3. Enable the site & reload Nginx:
   ```bash
   sudo ln -s /etc/nginx/sites-available/ai-shorts-studio /etc/nginx/sites-enabled/
   sudo rm -f /etc/nginx/sites-enabled/default
   sudo nginx -t && sudo systemctl reload nginx
   ```
4. Enable free Let's Encrypt SSL (when using a domain):
   ```bash
   sudo certbot --nginx -d shorts.yourdomain.com
   ```
5. Open ports `80` and `443` in your VPS/cloud firewall (`ufw allow 'Nginx Full'`). If not using Nginx, open port `3000` instead.

---

### 10. Updating & Redeploying Later on VPS

```bash
cd /opt/ai-shorts-studio
git pull
npm ci || npm install
npm run build
sudo systemctl restart ai-shorts-studio
```

---

# Part 2: Windows Localhost Setup (Windows 10 / 11 — Start to End)

You can run **AI Shorts Studio** natively on Windows in PowerShell without Docker or WSL.

### 1. Install Required Tools

Open **PowerShell** (Run as Administrator recommended for `winget` PATH updates) and install:

1. **Git**:
   ```powershell
   winget install --id Git.Git -e
   ```
2. **Node.js 22 LTS** (v22.18+ recommended):
   ```powershell
   winget install --id OpenJS.NodeJS.LTS -e
   ```
3. **FFmpeg & FFprobe**:
   ```powershell
   winget install --id Gyan.FFmpeg -e
   ```
4. **Python 3.12** (for local `faster-whisper` transcription):
   ```powershell
   winget install --id Python.Python.3.12 -e
   ```

**Important:** Close and reopen **PowerShell** after installing so `PATH` refreshes, then verify every tool:

```powershell
git --version
node -v
npm -v
ffmpeg -version
ffprobe -version
python --version
```

> If `ffmpeg` is not recognized, restart Windows or add the `Gyan.FFmpeg` `bin` folder to your System `PATH` environment variable.

---

### 2. Clone the Project & Install Node Dependencies

```powershell
cd C:\Projects
git clone https://github.com/<YOUR_GITHUB_USER>/<YOUR_REPO>.git ai-shorts-studio
cd ai-shorts-studio
npm install
```

---

### 3. Install Local `faster-whisper` (Python Virtual Environment on Windows)

Create `.venv-whisper` inside the project folder and install `faster-whisper`:

```powershell
python -m venv .venv-whisper
.\.venv-whisper\Scripts\python.exe -m pip install --upgrade pip
.\.venv-whisper\Scripts\pip.exe install --no-cache-dir faster-whisper==1.1.1 requests
```

Verify it imports cleanly:

```powershell
.\.venv-whisper\Scripts\python.exe -c "import faster_whisper; print('faster-whisper ready:', faster_whisper.__version__)"
```

> **Important for Windows:** On Linux the server auto-detects `.venv-whisper/bin/python`, whereas on Windows Python lives at `.venv-whisper\Scripts\python.exe`. You **must** set `WHISPER_PYTHON` in `.env` (step 5 below) so the server uses your Windows venv!

---

### 4. Set Up AI Provider (Ollama Local or Gemini API)

#### Option A: Free Local AI with Ollama for Windows (Recommended)
1. Download and install **Ollama for Windows** from [ollama.com/download/windows](https://ollama.com/download/windows) (or `winget install Ollama.Ollama`).
2. Pull the default model in PowerShell:
   ```powershell
   ollama pull qwen3.5:4b
   ```
3. Confirm Ollama is running at `http://127.0.0.1:11434`.

#### Option B: Google Gemini API
- Get an API key from Google AI Studio and add it as `GEMINI_API_KEY` in `.env`.

---

### 5. Create & Configure `.env`

In PowerShell inside `ai-shorts-studio`:

```powershell
Copy-Item .env.example .env
notepad .env
```

Example `.env` for **Windows Localhost** (with local Ollama + Windows Whisper venv):

```env
AI_PROVIDER="ollama_only"
OLLAMA_BASE_URL="http://127.0.0.1:11434"
OLLAMA_MODEL="qwen3.5:4b"

# Optional if using Gemini
GEMINI_API_KEY="MY_GEMINI_API_KEY"

# Required on Windows so the server finds your .venv-whisper Python environment
WHISPER_PYTHON=".venv-whisper\Scripts\python.exe"

APP_URL="http://localhost:3000"
STORAGE_ROOT="./storage"
MAX_UPLOAD_MB="2048"
MIN_FREE_DISK_MB="1024"
ADMIN_API_KEY=""
ALLOWED_ORIGINS=""
```

---

### 6. Start the App on Windows Localhost

#### Option A: Development Mode (Recommended for Local Use)
```powershell
npm run dev
```

#### Option B: Production Build Mode on Windows
Note that `"npm start"` in `package.json` uses Linux `NODE_ENV=production` syntax, so in **PowerShell** run:

```powershell
npm run build
$env:NODE_ENV="production"
node server.ts
```

Or in **Command Prompt (`cmd.exe`)**:
```cmd
npm run build
set NODE_ENV=production && node server.ts
```

Open your browser and go to:

```text
http://localhost:3000
```

---

# Environment Variables Reference

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `3000` | HTTP server port |
| `AI_PROVIDER` | `gemini_with_ollama_fallback` | `ollama_only`, `gemini_only`, or `gemini_with_ollama_fallback` |
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | Ollama server URL (local or remote VM) |
| `OLLAMA_MODEL` | `qwen3.5:4b` | Ollama model tag used for clip selection |
| `GEMINI_API_KEY` | — | Optional Gemini API key |
| `GEMINI_MODEL` | `gemini-4-hydrogen` | Optional Gemini model override |
| `WHISPER_PYTHON` | Auto-detected | Full or relative path to Python executable with `faster_whisper` (set `.venv-whisper\Scripts\python.exe` on Windows) |
| `STORAGE_ROOT` | `./storage` | Directory for SQLite DB (`studio.db`), uploads, clips, subtitles, thumbnails, and logs |
| `MAX_UPLOAD_MB` | `2048` | Max source video upload size in MB |
| `MIN_FREE_DISK_MB` | `1024` | Minimum free disk space required before starting a job |
| `ADMIN_API_KEY` | `""` | Optional bearer/`x-admin-key` secret protecting settings and delete endpoints |
| `ALLOWED_ORIGINS` | `""` | Comma-separated CORS origins (leave empty for same-origin) |
| `APP_URL` | — | Public or local URL of the app |

---

# Verification & Pipeline Tests

Run TypeScript check, production build, and automated FFmpeg pipeline tests:

```bash
npm run lint
npm run build
node --test tests/pipeline.test.mjs
```

Check server health:

```bash
curl http://127.0.0.1:3000/api/health
```

---

# Troubleshooting

- **`ERR_UNKNOWN_BUILTIN_MODULE: node:sqlite` or TypeScript syntax error on `node server.ts`**:
  Upgrade Node.js to **22.18+ LTS** (or **24 LTS**). Alternatively in dev, use `npm run dev` (`tsx server.ts`).
- **Local Whisper not detected / falls back or errors on Windows**:
  Make sure `WHISPER_PYTHON=".venv-whisper\Scripts\python.exe"` is set in `.env` and `ffmpeg` is on your Windows `PATH`.
- **Ollama connection test fails**:
  - Verify Ollama is running (`ollama list`).
  - If on a second VM, ensure `OLLAMA_HOST=0.0.0.0:11434` is set in Ollama's systemd unit and port `11434` is allowed in the private VPC firewall.
  - Test directly from **Settings → Test Ollama Connection** in the web UI.
- **Large video upload fails with `413 Request Entity Too Large` behind Nginx**:
  Ensure `client_max_body_size 2048M;` is present in `/etc/nginx/sites-available/ai-shorts-studio` and reload Nginx.
- **Subtitles render with missing/fallback boxes on Linux**:
  Install `fonts-dejavu-core fonts-liberation fonts-noto-core` and restart the service.
