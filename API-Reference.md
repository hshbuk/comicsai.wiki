**Language:** English | [[עברית|API-Reference-HE]]

# API Reference

## Planning & Generation

| Method | Endpoint | Input / Parameters | Description |
|---|---|---|---|
| `GET` | `/api/health` | — | Health check and list of available workflows |
| `POST` | `/api/plan` | `PlanRequest` (JSON) | Generate a structured `BookPlan` |
| `POST` | `/api/generate` | `GenerateRequest` (JSON) | Synchronous full comic generation (`GenerateResponse`) |
| `POST` | `/api/generate/start` | `GenerateRequest` (JSON) | Start an async generation job (returns job state with `job_id` and `project_id`) |
| `GET` | `/api/jobs/{job_id}` | `job_id` | Poll live progress of an active in-memory job |
| `POST` | `/api/generate/panel` | `RegeneratePanelRequest` (JSON) | Regenerate a single panel or view in an existing project |

## Workflows & Continuity Assets

| Method | Endpoint | Input / Parameters | Description |
|---|---|---|---|
| `GET` | `/api/workflows` | — | List `.json` workflow files in `workflows/` |
| `GET` | `/api/layouts` | — | List all 11 manga page layouts |
| `GET` | `/api/workflows/{name}/validate` | `name` | Validate workflow JSON structure and check `missing_nodes` against ComfyUI |
| `POST` | `/api/workflows/upload` | `file` (multipart `.json`) | Upload a new API-format workflow file |
| `GET` | `/api/assets` | — | List valid global assets from `outputs/global_assets/registry.json` |
| `POST` | `/api/assets/import` | `ImportAssetRequest` (`project_id`, `asset_id`) | Import a global asset into an existing project's `project.json` |

## Projects & Export

| Method | Endpoint | Input / Parameters | Description |
|---|---|---|---|
| `GET` | `/api/projects` | — | List saved projects from `outputs/*/project.json` |
| `GET` | `/api/projects/{project_id}` | `project_id` | Load full `project.json` |
| `POST` | `/api/projects/{project_id}/save` | `BookPlan` (JSON) | Save plan edits to `project.json` |
| `GET` | `/api/projects/{project_id}/export` | query: `format` (`zip` \| `cbz` \| `json` \| `markdown`, default `zip`), `layout` (optional manga layout id or `auto`) | Export project in the requested format |

## Reader Server (LANraragi & OPDS)

| Method | Endpoint | Input / Parameters | Description |
|---|---|---|---|
| `GET` | `/api/info` | — | LANraragi server metadata (`name`, `version`, `has_password`, `archives_per_page`) |
| `GET` | `/api/categories` | — | Returns category list (`[]`) |
| `GET` | `/api/archives` | — | List all projects that have generated pages |
| `GET` | `/api/search` | query: `filter`, `start`, `sortby`, `order` | Search, filter, and sort projects in LANraragi format |
| `GET` | `/api/search/random` | query: `count` (`1–50`, default `5`) | Return sample projects from the library |
| `GET` | `/api/archives/{arcid}/metadata` | `arcid` | Project metadata entry |
| `GET` | `/api/archives/{arcid}/thumbnail` | `arcid` | First page image of the project |
| `GET` | `/api/archives/{arcid}/files` | `arcid` | Ordered list of page image URLs |
| `GET` | `/api/archives/{arcid}/page` | `arcid`, query: `path` | Serve a specific page image |
| `GET` | `/api/archives/{arcid}/download` | `arcid` | Download the project `.cbz` archive |
| `GET` | `/opds` | — | OPDS 1.2 Atom XML catalog with thumbnails and `.cbz` acquisition links |
