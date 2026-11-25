# ברוכים הבאים ל-Wiki של Comics AI Studio

**Comics AI Studio** היא אפליקציית Web מקומית (FastAPI + HTML/JS) ליצירת קומיקס בשילוב LLM ו-ComfyUI:
- **מודל שפה (LLM)** מתכנן צ׳פטרים, פאנלים, נכסי דמויות/מקומות ודיאלוג.
- **ComfyUI** מייצר את נכסי הרציפות ואת איורי הפאנלים דרך תבניות API JSON.
- **Pillow + python-bidi** מרכיבים פסי קריינות ודיאלוג מחוץ לאיור (כולל תמיכה ב-RTL בעברית).
- **שרת הקריאה המובנה** (`app/reader_api.py`) מאפשר לצפות ולהוריד פרויקטים ישירות מ-**Tachiyomi / Mihon / Aniyomi** (דרך הרחבת LANraragi) או דרך קטלוג **OPDS 1.2** ברשת הביתית.

---

## ניווט בתיעוד

| דף | תוכן |
|---|---|
| [[ארכיטקטורה וזרימת עבודה\|Architecture]] | צינור העיבוד, לוגיקת התכנון, בנק הנכסים ומבנה הקבצים |
| [[התקנה והגדרות\|Installation-and-Configuration]] | התקנה, משתני `.env`, שרתים מרוחקים ולוח הבקרה `ComicsAI.bat` |
| [[Workflows של ComfyUI\|ComfyUI-Workflows]] | פירוט התבניות ב-`workflows/`, ה-placeholders ומגבלות VRAM |
| [[שרת קריאה (Tachiyomi & OPDS)\|Reader-Server-Tachiyomi-OPDS]] | חיבור האפליקציה לקוראי קומיקס ברשת הביתית |
| [[תיעוד API מלא\|API-Reference]] | פירוט מדויק של כל ה-Endpoints והפרמטרים |
