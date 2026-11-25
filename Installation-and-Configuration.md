**Language:** English | [[עברית|Installation-and-Configuration-HE]]

# Installation & Configuration

## Prerequisites
- **Python 3.11+** (tested on Python 3.14)
- An **OpenAI-compatible LLM endpoint** (`/v1/chat/completions` supporting `response_format: {"type": "json_object"}`), running locally (e.g., Ollama) or remotely
- A running **ComfyUI** server (local or remote GPU machine)

## Manual Setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

## Environment Variables (`.env`)

The web app runs locally while connecting to local or remote LLM and ComfyUI servers:

| Variable | `.env.example` Default | `config.py` Default | Description |
|---|---|---|---|
| `LLM_BASE_URL` | `http://127.0.0.1:11434/v1` | `http://127.0.0.1:11434/v1` | Base URL for the LLM API |
| `LLM_MODEL` | `local-model` | `local-model` | Model identifier sent to the LLM API |
| `LLM_API_KEY` | `local` | `local` | Bearer token / API key |
| `COMFYUI_BASE_URL` | `http://127.0.0.1:8188` | `http://127.0.0.1:8188` | ComfyUI server URL |
| `COMFYUI_TIMEOUT_SECONDS` | `300` | `300` | Max wait time (seconds) per image generation |
| `OUTPUT_DIR` | `outputs` | `outputs` | Generated projects and global assets directory |
| `WORKFLOW_DIR` | `workflows` | `workflows` | ComfyUI API workflow JSON directory |

> **CORS Note**: `app/main.py` enables CORS for `http://127.0.0.1:8000` and `http://localhost:8000` for the web UI.

## Running from CLI

- **Local PC only**:
  ```powershell
  python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
  ```
- **Local PC + Home Wi-Fi (for Tachiyomi / OPDS on mobile)**:
  ```powershell
  python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
  ```

## Interactive Control Panel (`ComicsAI.bat`)

Running `ComicsAI.bat` (or the Desktop shortcut) opens a Windows control menu that lets you:
- View live status for the local server (port `8000`), LLM endpoint (`/models`), and ComfyUI (`/system_stats`).
- Automatically display your LAN IP for **Tachiyomi / LANraragi** and **OPDS**.
- Start the server in Home Wi-Fi mode (`0.0.0.0:8000`) or Local-only mode (`127.0.0.1:8000`), and stop it cleanly.
- Edit `LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY`, and `COMFYUI_BASE_URL` in `.env` (local or remote) and test connectivity.

## Running Tests

```powershell
python -m pytest -v
```
