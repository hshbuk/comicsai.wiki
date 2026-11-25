# תיעוד API מלא

## ניהול ותכנון

| Method | Endpoint | קלט / פרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/health` | — | בדיקת תקינות השרת ורשימת ה-workflows הזמינים |
| `POST` | `/api/plan` | `PlanRequest` (JSON) | יצירת תכנון קומיקס מובנה (`BookPlan`) |
| `POST` | `/api/generate` | `GenerateRequest` (JSON) | יצירה סינכרונית של קומיקס שלם (מחזיר `GenerateResponse`) |
| `POST` | `/api/generate/start` | `GenerateRequest` (JSON) | התחלת job אסינכרוני לייצור נכסים ופאנלים (מחזיר מידע על ה-job כולל `job_id` ו-`project_id`) |
| `GET` | `/api/jobs/{job_id}` | `job_id` | בדיקת סטטוס והתקדמות של job פעיל בזיכרון |
| `POST` | `/api/generate/panel` | `RegeneratePanelRequest` (JSON) | ייצור מחדש של פאנל/זווית ספציפית בפרויקט קיים |

## Workflows ונכסי רציפות

| Method | Endpoint | קלט / פרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/workflows` | — | רשימת קובצי `.json` בתיקיית `workflows/` |
| `GET` | `/api/workflows/{name}/validate` | `name` | אבחון מבנה ה-JSON ובדיקת `missing_nodes` מול ComfyUI |
| `POST` | `/api/workflows/upload` | `file` (multipart `.json`) | העלאת קובץ workflow חדש לתיקיית `workflows/` |
| `GET` | `/api/assets` | — | רשימת הנכסים הגלובליים התקפים מתוך `outputs/global_assets/registry.json` |
| `POST` | `/api/assets/import` | `ImportAssetRequest` (`project_id`, `asset_id`) | ייבוא נכס קיים מהבנק הגלובלי לתוך `project.json` של פרויקט |

## פרויקטים וייצוא

| Method | Endpoint | קלט / פרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/projects` | — | רשימת פרויקטים מתוך `outputs/*/project.json` |
| `GET` | `/api/projects/{project_id}` | `project_id` | טעינת `project.json` המלא של הפרויקט |
| `POST` | `/api/projects/{project_id}/save` | `BookPlan` (JSON) | שמירת עדכוני תכנון ל-`project.json` |
| `GET` | `/api/projects/{project_id}/export` | query: `format` (`zip` \| `cbz` \| `json` \| `markdown`, ברירת מחדל: `zip`) | ייצוא הפרויקט בפורמט המבוקש |

## שרת קריאה (LANraragi & OPDS)

| Method | Endpoint | קלט / פרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/info` | — | פרטי השרת במבנה LANraragi (`name`, `version`, `has_password`, `archives_per_page`) |
| `GET` | `/api/categories` | — | מחזיר רשימת קטגוריות (`[]`) |
| `GET` | `/api/archives` | — | רשימת כל הפרויקטים הכוללים דפים |
| `GET` | `/api/search` | query: `filter`, `start`, `sortby`, `order` | חיפוש, סינון ומיון פרויקטים בפורמט LANraragi |
| `GET` | `/api/search/random` | query: `count` (`1–50`, ברירת מחדל `5`) | שליפת פרויקטים מתוך הספרייה |
| `GET` | `/api/archives/{arcid}/metadata` | `arcid` | מטא-דאטה של פרויקט |
| `GET` | `/api/archives/{arcid}/thumbnail` | `arcid` | התמונה הראשונה של הפרויקט |
| `GET` | `/api/archives/{arcid}/files` | `arcid` | רשימת כתובות הדפים של הפרויקט |
| `GET` | `/api/archives/{arcid}/page` | `arcid`, query: `path` | קבלת קובץ התמונה של דף ספציפי |
| `GET` | `/api/archives/{arcid}/download` | `arcid` | הורדת ארכיון `.cbz` של הפרויקט |
| `GET` | `/opds` | — | פיד OPDS 1.2 (Atom XML) עם קישורי תמונה והורדת `.cbz` |
