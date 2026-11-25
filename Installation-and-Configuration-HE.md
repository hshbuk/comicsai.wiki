<div dir="rtl">

**שפה:** [[English|Installation-and-Configuration]] | עברית

# התקנה והגדרות

## דרישות מוקדמות

- פייתון בגרסה 3.11 ומעלה.
- שרת מודל שפה תואם OpenAI Chat Completions API התומך בהחזרת פלט JSON, בהרצה מקומית או מרוחקת.
- שרת ComfyUI פעיל, במחשב המקומי או על שרת מרוחק בעל כרטיס מסך.

## התקנה ידנית

</div>

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

<div dir="rtl">

## משתני סביבה

האפליקציה עצמה רצה מקומית, ויכולה לפנות לשרת מודל השפה ולשרת ComfyUI מקומיים או מרוחקים דרך קובץ `.env`:

| משתנה | ברירת מחדל | תיאור |
|---|---|---|
| `LLM_BASE_URL` | `http://127.0.0.1:11434/v1` | כתובת ה־API הבסיסית של מודל השפה |
| `LLM_MODEL` | `local-model` | שם המודל שיישלח בבקשות |
| `LLM_API_KEY` | `local` | מפתח אימות לשרת המודל |
| `COMFYUI_BASE_URL` | `http://127.0.0.1:8188` | כתובת שרת ComfyUI |
| `COMFYUI_TIMEOUT_SECONDS` | `300` | זמן המתנה מרבי בשניות ליצירת תמונה |
| `OUTPUT_DIR` | `outputs` | תיקיית הפרויקטים והנכסים הגלובליים |
| `WORKFLOW_DIR` | `workflows` | תיקיית תבניות העבודה |

הערת אבטחה: הגדרות ה־CORS בשרת מאפשרות גישת דפדפן מקומית מכתובות `127.0.0.1:8000` ו־`localhost:8000`.

## הרצה משורת הפקודה

לגישה מהמחשב בלבד:

</div>

```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

<div dir="rtl">

לגישה גם מהטלפון ברשת הביתית עבור אפליקציות קריאה:

</div>

```powershell
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

<div dir="rtl">

## לוח הבקרה האינטראקטיבי

הפעלת הקובץ `ComicsAI.bat` פותחת תפריט ניהול הכולל:
- הצגת מצב השרת המקומי, זמינות מודל השפה וזמינות שרת ComfyUI.
- זיהוי אוטומטי של כתובת הרשת הביתית לחיבור קוראי הקומיקס.
- הפעלה במצב רשת ביתית או במצב מחשב מקומי בלבד, ועצירה מסודרת.
- עריכה נוחה של כתובות השרתים בקובץ `.env` ובדיקת חיבור ישירה.

## הרצת בדיקות

</div>

```powershell
python -m pytest -v
```
