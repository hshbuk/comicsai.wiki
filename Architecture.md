**Language:** English | [[עברית|Architecture-HE]]

# Architecture & Pipeline

## System Diagram

```text
┌──────────────────┐      ┌──────────────────────┐      ┌──────────────────────────┐
│  Web UI (4 Tabs) │ ───► │  FastAPI Backend     │ ───► │  LLM (OpenAI-compatible) │
│ static/index.html│      │  app/main.py         │      │  Hierarchical planning   │
└──────────────────┘      │  app/service.py      │      └──────────────────────────┘
                          │                      │      ┌──────────────────────────┐
┌──────────────────┐      │  app/reader_api.py   │ ───► │  ComfyUI Server          │
│ Tachiyomi / OPDS │ ◄─── │  (LANraragi + OPDS)  │      │  Assets & panel renders  │
└──────────────────┘      └──────────┬───────────┘      └──────────────────────────┘
                                     ▼
                          ┌──────────────────────┐
                          │  outputs/<project>/  │
                          │  + global_assets/    │
                          └──────────────────────┘
```

## Pipeline

### 1. Story Planning (`POST /api/plan`)
- Accepts `PlanRequest`: `brief` (`min_length=1`), `pages` (`>= 1` chapters), `panels_per_page` (`>= 1` panels per chapter), `style`, `color_mode` (`color` / `bw`), and `language` (`he` / `en`).
- **Hierarchical Planner (`app/llm_client.py`)**:
  - `_create_outline()` extracts a book title, global plot arc, and continuity `ReferenceAsset` items (characters and locations) with English visual descriptions.
  - `_expand_range_recursive()` recursively subdivides chapter ranges larger than `MAX_LEAF_CHAPTERS` (`6`) into up to `BRANCH_FACTOR` (`6`) sub-arcs so pacing stays consistent across long stories.
  - `_create_single_page()` generates panels for each chapter with context from the previous and next chapters. Image prompts are enforced in English, while descriptions, dialogue (`[:1]` line per panel), and narration use the requested language.
  - Fallback outline and panel builders ensure planning degrades gracefully if an LLM request fails.

### 2. Async Generation (`POST /api/generate/start`)
- **Continuity Assets**: Each asset is rendered first and saved to `outputs/<project_id>/assets/{characters|locations}/`, copied to `outputs/global_assets/{characters|locations}/`, and registered in `outputs/global_assets/registry.json`.
- **Panel Rendering**:
  - Iterates through `panel.scene_views` (or `[panel.prompt]` by default).
  - Applies built-in style presets (`japanese_manga`, `american_comics`, `realistic_comic`) or sanitizes custom style strings via `_safe_visual_style()` to avoid multi-panel page layouts.
  - When a workflow uses `__REFERENCE_IMAGE__`, `_reference_bytes()` selects the best matching asset, uploads it via ComfyUI `/upload/image`, and falls back to a compact `512x512` / `20`-step SDXL workflow if GPU memory runs out.
- **Text Compositing (`app/text_overlay.py`)**:
  - On the first view of each panel (`view_index == 1`), `compose_panel()` places a dark narration strip above the artwork and bordered white dialogue bands below it.
  - Hebrew text is shaped with `python-bidi` (`get_display`) and right-aligned (`anchor="ra"`).

### 3. Editing & Export
- `static/index.html` provides 4 tabs: `1. Planning`, `2. Generation`, `3. Global Asset Bank`, and `4. Export`.
- Users can save plan edits (`POST /api/projects/{project_id}/save`), import global assets (`POST /api/assets/import`), and regenerate a single panel (`POST /api/generate/panel`).
- **Export formats (`GET /api/projects/{project_id}/export`)**: `cbz` (with `0001.png`... numbering and `ComicInfo.xml`), `zip`, `json`, and `markdown`.

## Repository Layout

```text
├── app/
│   ├── main.py             # FastAPI app, CORS, StaticFiles, and API routes
│   ├── config.py           # Loads .env and defines OUTPUT_DIR / WORKFLOW_DIR / GLOBAL_ASSETS_DIR
│   ├── models.py           # Pydantic models (PlanRequest, Panel, ReferenceAsset, BookPlan...)
│   ├── llm_client.py       # Recursive story planner via OpenAI-compatible Chat Completions API
│   ├── comfyui_client.py   # Placeholder substitution, node diagnostics, image upload, VRAM release
│   ├── service.py          # Async jobs, asset bank, single-panel regeneration, and project export
│   ├── text_overlay.py     # Pillow + python-bidi narration and dialogue strip compositing
│   └── reader_api.py       # LANraragi-compatible API & OPDS 1.2 catalog server
├── static/
│   └── index.html          # Single-page 4-tab UI
├── workflows/              # ComfyUI API-format JSON workflows
├── tests/                  # pytest test suite
├── ComicsAI.bat            # Interactive Windows local control panel
├── .env.example            # Environment variable template
└── requirements.txt        # Python dependencies
```
