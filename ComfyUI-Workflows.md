# Workflows של ComfyUI

כל ה-Workflows נשמרים בתיקיית `workflows/` בפורמט **ComfyUI API JSON** (ייצוא באמצעות *Save (API Format)* בממשק ComfyUI).

## קבצי ה-Workflow הקיימים בתיקייה

| קובץ | פירוט טכני לפי ה-JSON | הערות ודרישות |
|---|---|---|
| `single_panel_sdxl_api.json` | `CheckpointLoaderSimple` (`sd_xl_base_1.0.safetensors`), `EmptyLatentImage` (`768x768`), `KSampler` (`28` צעדים, `cfg=6.5`, `euler`) | **ברירת המחדל** (`GenerateRequest.workflow`). אינו דורש IPAdapter. |
| `single_panel_sdxl_ipadapter_api.json` | `sd_xl_base_1.0.safetensors` + `IPAdapterUnifiedLoader` (`PLUS (high strength)`) + `IPAdapterAdvanced` (`weight=0.25`, `end_at=0.45`), `512x512`, `20` צעדים, `cfg=6.0` | דורש תוסף IPAdapter ומודל CLIP Vision מתאים מותקנים ב-ComfyUI. משתמש ב-`__REFERENCE_IMAGE__`. |
| `h3_single_panel_api.json` | `MiniMaxH3Loader` (`minimax_h3_image.gguf`), `LoadImage` (`__REFERENCE_IMAGE__`), `MiniMaxH3ReferenceSampler` (`832x1216`, `20` צעדים, `guidance_scale=5.0`) | תבנית אופציונלית; דורשת התקנה מראש של custom nodes של MiniMax H3 והמודל המתאים ב-ComfyUI. |
| `example_flux_txt2img_api.json` | תבנית דוגמה כללית עם `CheckpointLoaderSimple` (`YOUR_CHECKPOINT.safetensors`), `768x1024`, `20` צעדים | תבנית שלד בלבד להתאמה ידנית (נדרש להחליף את שם ה-checkpoint ולחבר `model` ב-KSampler לפי המודל שלכם). |
| `comic_page_make_api.json` | משתמש ב-node המותאם `Generate Comic` | נשמר לניסוי בלבד; **חסום ביצירת פאנלים** על ידי `ensure_panel_workflow()` כי הוא מייצר דף שלם במקום פאנל יחיד. |

## Placeholders נתמכים

הפונקציה `prepare_workflow()` ב-`app/comfyui_client.py` מחליפה רקורסיבית בכל עץ ה-JSON את המחרוזות הבאות:

| Placeholder | החלפה |
|---|---|
| `__PROMPT__` | הפרומפט החיובי של הפאנל או הנכס |
| `__NEGATIVE_PROMPT__` | הפרומפט השלילי |
| `__SEED__` | ערך ה-seed המספרי (כמספר שלם אם הערך הוא `"__SEED__"` בלבד, או כמחרוזת בתוך טקסט) |
| `__REFERENCE_IMAGE__` | שם הקובץ של תמונת הרפרנס שהועלתה ל-ComfyUI דרך `/upload/image` |

## בדיקת תקינות ואבחון (`validate`)
לפני יצירה אפשר ללחוץ על **"בדוק workflow"** בממשק (או לפנות ל-`GET /api/workflows/{name}/validate`). השרת משווה את שמות ה-`class_type` שב-JSON מול `/object_info` ב-ComfyUI ומחזיר רשימת `missing_nodes` אם חסרים תוספים/מודלים.
