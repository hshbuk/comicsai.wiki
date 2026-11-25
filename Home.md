**Language:** English | [[עברית|Home-HE]]

# Welcome to the Comics AI Studio Wiki

**Comics AI Studio** is a local web application (FastAPI + HTML/JS) for generating comics using an LLM and ComfyUI:
- **LLM** plans chapters, panels, continuity assets (characters and locations), and dialogue.
- **ComfyUI** renders continuity reference assets and comic panels via API-format JSON workflows.
- **Pillow + python-bidi** composite narration and dialogue strips outside the artwork (with full Hebrew RTL support).
- **Built-in Reader Server** (`app/reader_api.py`) lets **Tachiyomi / Mihon / Aniyomi** (via LANraragi) and **OPDS 1.2** readers browse and download projects over your home Wi-Fi.

---

## Documentation Pages

| Page | Description |
|---|---|
| [[Architecture\|Architecture]] | Processing pipeline, recursive planning, asset bank, and repository layout |
| [[Installation & Configuration\|Installation-and-Configuration]] | Setup, `.env` variables, remote compute servers, and `ComicsAI.bat` |
| [[ComfyUI Workflows\|ComfyUI-Workflows]] | Workflow templates in `workflows/`, placeholders, and VRAM fallback |
| [[Reader Server (Tachiyomi & OPDS)\|Reader-Server-Tachiyomi-OPDS]] | Connecting mobile comic readers over your local network |
| [[API Reference\|API-Reference]] | Complete HTTP API endpoints and parameters |
