# ארכיטקטורה וזרימת עבודה

## תרשים מערכת

```text
┌──────────────────┐      ┌──────────────────────┐      ┌──────────────────────────┐
│  Web UI (4 Tabs) │ ───► │  FastAPI Backend     │ ───► │  LLM (OpenAI-compatible) │
│ static/index.html│      │  app/main.py         │      │  תכנון היררכי ונכסים     │
└──────────────────┘      │  app/service.py      │      └──────────────────────────┘
                          │                      │      ┌──────────────────────────┐
┌──────────────────┐      │  app/reader_api.py   │ ───► │  ComfyUI Server          │
│ Tachiyomi / OPDS │ ◄─── │  (LANraragi + OPDS)  │      │  ייצור נכסים ופאנלים    │
└──────────────────┘      └──────────┬───────────┘      └──────────────────────────┘
                                     ▼
                          ┌──────────────────────┐
                          │  outputs/<project>/  │
                          │  + global_assets/    │
                          └──────────────────────┘
```

## זרימת עבודה (Pipeline)

### 1. תכנון מקדים (`POST /api/plan`)
- מקבל `PlanRequest`: בריף (`1–12,000` תווים), מספר צ׳פטרים (`pages >= 1`, ללא הגבלה מספרית קשיחה), מספר פאנלים בצ׳פטר (`panels_per_page`: `1–16`), סגנון (`style`), מצב צבע (`color` / `bw`) ושפה (`he` / `en`).
- **מנוע תכנון היררכי (`app/llm_client.py`)**:
  - שלב ראשון (`_create_outline`): הפקת כותרת, קשת עלילה ראשית ונכסי רציפות (דמויות ומקומות) עם תיאור ויזואלי באנגלית.
  - פיצול רקורסיבי (`_expand_range_recursive`): כאשר מספר הצ׳פטרים גדול מ-`MAX_LEAF_CHAPTERS` (`6`), הטווח מפוצל עד `BRANCH_FACTOR` (`6`) קשתות משנה ברקורסיה לשמירה על קצב עלילתי עד הסוף.
  - פירוט פאנלים (`_create_single_page`): כל צ׳פטר מופק עם הקשר של הצ׳פטר הקודם והצ׳פטר הבא. ה-prompt הוויזואלי נאכף באנגלית, בעוד התיאור, הדיאלוג והקריינות נשמרים בשפת הממשק שנבחרה.
  - במקרה של כשל בפנייה ל-LLM קיים מנגנון גיבוי (`_fallback_outline` ו-fallback לפאנלים) כך שהתכנון אינו קורס.

### 2. ייצור אסינכרוני (`POST /api/generate/start`)
- **נכסי רציפות**: לפני ייצור הפאנלים, כל נכס מרונדר לתמונה ונשמר ב-`outputs/<project_id>/assets/{characters|locations}/` ובמקביל מועתק לבנק הגלובלי ב-`outputs/global_assets/{characters|locations}/` ונרשם ב-`outputs/global_assets/registry.json`.
- **ייצור פאנלים**:
  - עבור כל פאנל רצים על `panel.scene_views` (עד `3` פריימים לפאנל, או `[panel.prompt]` כברירת מחדל).
  - מצב סגנון: קיימים 3 פריסטים מובנים (`japanese_manga`, `american_comics`, `realistic_comic`), ובסגנונות חופשיים מוסרות מילות layout שעלולות לגרום לייצור דף קומיקס שלם במקום פאנל בודד.
  - אם ה-Workflow תומך ב-`__REFERENCE_IMAGE__`, `_reference_bytes()` בוחר בנכס המתאים ביותר לפי שם/מילות מפתח (ובברירת מחדל בנכס הדמות הראשון), מעלה אותו ל-ComfyUI (`/upload/image`), ומבצע fallback לתבנית SDXL קומפקטית (`512x512`, `20` צעדים, `cfg=6.0`) במקרה של שגיאת Out-of-Memory ב-GPU.
- **הרכבת טקסט (`app/text_overlay.py`)**:
  - על הפריים הראשון בכל פאנל (`view_index == 1`), `compose_panel()` מדביקה פס קריינות כהה **מעל** התמונה ורצועות דיאלוג לבנות עם מסגרת **מתחת** לתמונה — כך שטקסט לא מסתיר את האיור.
  - טקסט בעברית עובר המרה עם `python-bidi` (`get_display`) ומיושר לימין (`anchor="ra"`).

### 3. עריכה וייצוא
- **ממשק הדפדפן (`static/index.html`)** כולל 4 טאבים: `1. תכנון מקדים`, `2. יצירה מדורגת`, `3. בנק נכסים גלובלי`, `4. ייצוא`.
- ניתן לשמור שינויים בתכנון (`POST /api/projects/{project_id}/save`), לייבא נכסים מהבנק הגלובלי (`POST /api/assets/import`), ולייצר מחדש פאנל/זווית ספציפית (`POST /api/generate/panel`).
- **פורמטי ייצוא (`GET /api/projects/{project_id}/export`)**:
  - `cbz`: ארכיון זיפ עם תמונות ממוספרות (`0001.png`, `0002.png`...) וקובץ `ComicInfo.xml` הכולל `Title`, `Summary`, `Year`, `PageCount`.
  - `zip`: ארכיון מלא של תיקיית הפרויקט.
  - `json`: קובץ `project.json`.
  - `markdown`: קובץ `script.md` עם פירוט הצ׳פטרים, הפאנלים וה-prompts.

## מבנה הקבצים בפרויקט

```text
├── app/
│   ├── main.py             # נקודת הכניסה של FastAPI, CORS, StaticFiles ו-routes
│   ├── config.py           # טעינת .env והגדרת OUTPUT_DIR / WORKFLOW_DIR / GLOBAL_ASSETS_DIR
│   ├── models.py           # מודלי Pydantic (PlanRequest, Panel, ReferenceAsset, BookPlan...)
│   ├── llm_client.py       # תכנון היררכי מול OpenAI-compatible Chat Completions API
│   ├── comfyui_client.py   # הזרקת placeholders, בדיקת nodes, העלאת רפרנס ו-release_comfy_memory
│   ├── service.py          # jobs אסינכרוניים, בנק נכסים, חידוש פאנל בודד וייצוא
│   ├── text_overlay.py     # הרכבת קריינות ודיאלוג עם Pillow + python-bidi
│   └── reader_api.py       # שרת קריאה תואם LANraragi API ו-OPDS 1.2
├── static/
│   └── index.html          # ממשק המשתמש (4 טאבים)
├── workflows/              # תבניות ComfyUI בפורמט API JSON
├── tests/
│   ├── conftest.py
│   ├── test_core.py
│   └── test_reader_api.py
├── ComicsAI.bat            # לוח בקרה אינטראקטיבי ל-Windows
├── .env.example            # תבנית משתני סביבה
└── requirements.txt        # תלויות Python
```
