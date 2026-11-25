# התקנה והגדרות

## דרישות מוקדמות
- **Python 3.11** ומעלה (נבדק בפועל עם Python 3.14)
- **שרת LLM** תואם OpenAI Chat Completions API (`/v1/chat/completions`, עם תמיכה ב-`response_format: {"type": "json_object"}`), מקומי (כגון Ollama) או מרוחק
- **שרת ComfyUI** פעיל (מקומי או על מחשב/GPU מרוחק)

## התקנה ידנית

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

## משתני סביבה (`.env`)

האפליקציה עצמה רצה מקומית, ויכולה להתחבר אל שרת LLM ושרת ComfyUI שרצים מקומית או על מחשב/שרת אחר:

| משתנה | ברירת מחדל ב-`.env.example` | ברירת מחדל ב-`config.py` | תיאור |
|---|---|---|---|
| `LLM_BASE_URL` | `http://127.0.0.1:11434/v1` | `http://127.0.0.1:11434/v1` | כתובת ה-API הבסיסית של ה-LLM |
| `LLM_MODEL` | `local-model` | `local-model` | שם המודל לשליחה ב-API |
| `LLM_API_KEY` | `local` | `local` | מפתח אימות (Bearer token) |
| `COMFYUI_BASE_URL` | `http://127.0.0.1:8188` | `http://127.0.0.1:8188` | כתובת שרת ComfyUI |
| `COMFYUI_TIMEOUT_SECONDS` | `300` | `300` | זמן המתנה מרבי (בשניות) ליצירת תמונה ב-ComfyUI |
| `OUTPUT_DIR` | `outputs` | `outputs` | תיקיית הפלט והפרויקטים (יחסית לשורש הפרויקט) |
| `WORKFLOW_DIR` | `workflows` | `workflows` | תיקיית קובצי ה-Workflow |

> **הערה על CORS**: ב-`app/main.py` מוגדר `CORSMiddleware` לכתובות `http://127.0.0.1:8000` ו-`http://localhost:8000` עבור ממשק ה-Web.

## הרצה דרך שורת הפקודה

- **גישה מהמחשב בלבד**:
  ```powershell
  python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
  ```
- **גישה גם מהרשת הביתית (עבור קוראי Tachiyomi / OPDS בטלפון)**:
  ```powershell
  python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
  ```

## לוח הבקרה האינטראקטיבי (`ComicsAI.bat`)

הסקריפט `ComicsAI.bat` (זמין גם דרך קיצור הדרך על שולחן העבודה) מספק תפריט אינטראקטיבי ב-Windows:
- תצוגת סטטוס חיה של השרת המקומי (פורט `8000`), זמינות שרת ה-LLM (`/models`) וזמינות ComfyUI (`/system_stats`).
- זיהוי והצגה אוטומטית של כתובת ה-LAN הביתית לחיבור **Tachiyomi / LANraragi** וקטלוג **OPDS**.
- הפעלת השרת במצב רשת ביתית (`0.0.0.0:8000`) או למחשב זה בלבד (`127.0.0.1:8000`).
- עצירת השרת המקומי.
- עדכון כתובות `LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY` ו-`COMFYUI_BASE_URL` בקובץ `.env` (מקומי או מרוחק) ואפשרות לאתחל מיד את השרת.
- בדיקת חיבור ישירה לשרתי ה-LLM וה-ComfyUI.

## הרצת בדיקות

```powershell
python -m pytest -v
```
