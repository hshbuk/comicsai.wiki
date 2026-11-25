<div dir="rtl">

**שפה:** [[English|Architecture]] | עברית

# ארכיטקטורה וזרימת עבודה

## תרשים המערכת

</div>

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

<div dir="rtl">

## שלבי העבודה במערכת

### 1. תכנון מקדים
- הבקשה נשלחת אל נקודת הקצה `POST /api/plan` עם רעיון העלילה, מספר הפרקים, מספר הפאנלים לפרק, הסגנון, מצב הצבע והשפה.
- **תכנון היררכי (`app/llm_client.py`)**:
  - השלב הראשון מפיק כותרת, קשת עלילה כללית ונכסי רציפות לדמויות ולמקומות עם תיאור ויזואלי באנגלית.
  - כאשר מספר הפרקים גדול משישה פרקים, המנוע מחלק את העלילה ברקורסיה לתתי־קשתות כדי לשמור על קצב עלילתי אחיד לכל אורך הסיפור.
  - כל פרק מתוכנן תוך התחשבות בפרק הקודם ובפרק הבא, עם פרומפט ציור באנגלית ועם תיאור, קריינות ושורת דיאלוג אחת לפאנל בשפת הממשק.
  - במקרה של כשל בפנייה למודל השפה קיים מנגנון גיבוי מובנה המונע קריסה של תהליך התכנון.

### 2. ייצור אסינכרוני
- הפעלת הייצור מתבצעת דרך `POST /api/generate/start`.
- **יצירת נכסי רציפות**: לפני יצירת הדפים, המערכת מייצרת תמונת ייחוס לכל דמות ולכל מקום ושומרת אותן הן בתיקיית הפרויקט והן בבנק הנכסים הגלובלי תחת `outputs/global_assets`.
- **רינדור פאנלים**:
  - המערכת עוברת על כל זוויות הסצנה של כל פאנל ומיישמת אחד משלושת סגנונות הבסיס המובנים או סגנון מותאם אישית.
  - כאשר התבנית תומכת בתמונת ייחוס, המערכת מאתרת את הנכס המתאים ביותר ומעלה אותו אל שרת ComfyUI. במקרה של מחסור בזיכרון כרטיס המסך, מתבצע מעבר אוטומטי לתבנית קומפקטית.
- **הרכבת טקסט (`app/text_overlay.py`)**:
  - על הפריים הראשון של כל פאנל מודבקת רצועת קריינות כהה מעל האיור ורצועת דיאלוג לבנה עם מסגרת מתחת לאיור, כדי לא להסתיר את הציור.
  - טקסט בעברית מעובד באמצעות `python-bidi` ומיושר לימין.

### 3. עריכה וייצוא
- ממשק המשתמש מחולק לארבע לשוניות: תכנון מקדים, יצירה מדורגת, בנק נכסים גלובלי וייצוא.
- ניתן לשמור שינויים בתכנון, לייבא נכסים קיימים מבנק הנכסים הגלובלי ולחדש פאנל בודד לפי דרישה.
- אפשרויות הייצוא כוללות קובץ CBZ מותאם לקוראי קומיקס עם קובץ מטא־דאטה ComicInfo.xml, וכן ארכיון ZIP מלא, קובץ JSON ותסריט Markdown.

## מבנה הקבצים

</div>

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
