<div dir="rtl">

**שפה:** [[English|API-Reference]] | עברית

# תיעוד API מלא

## ניהול ותכנון

| שיטה | כתובת | קלט ופרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/health` | — | בדיקת תקינות השרת ורשימת התבניות הזמינות |
| `POST` | `/api/plan` | `PlanRequest` | יצירת תכנון קומיקס מובנה |
| `POST` | `/api/generate` | `GenerateRequest` | יצירה סינכרונית של קומיקס שלם |
| `POST` | `/api/generate/start` | `GenerateRequest` | הפעלת משימת ייצור אסינכרונית ברקע |
| `GET` | `/api/jobs/{job_id}` | `job_id` | בדיקת התקדמות של משימה פעילה בזיכרון |
| `POST` | `/api/generate/panel` | `RegeneratePanelRequest` | ייצור מחדש של פאנל בודד בפרויקט קיים |

## תבניות ונכסי רציפות

| שיטה | כתובת | קלט ופרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/workflows` | — | רשימת קובצי התבניות בתיקיית `workflows` |
| `GET` | `/api/layouts` | — | רשימת 11 תבניות עימוד המנגה הזמינות |
| `GET` | `/api/workflows/{name}/validate` | `name` | בדיקת תקינות ובדיקת צמתים חסרים מול ComfyUI |
| `POST` | `/api/workflows/upload` | קובץ JSON | העלאת תבנית חדשה לשרת |
| `GET` | `/api/assets` | — | רשימת הנכסים הגלובליים התקפים |
| `POST` | `/api/assets/import` | `ImportAssetRequest` | ייבוא נכס קיים מהמאגר הגלובלי לפרויקט |

## פרויקטים וייצוא

| שיטה | כתובת | קלט ופרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/projects` | — | רשימת הפרויקטים השמורים |
| `GET` | `/api/projects/{project_id}` | `project_id` | טעינת קובץ הנתונים של פרויקט |
| `POST` | `/api/projects/{project_id}/save` | `BookPlan` | שמירת שינויים בתכנון הפרויקט |
| `GET` | `/api/projects/{project_id}/export` | פרמטרים: `format`, ו־`layout` אופציונלי לעימוד מנגה בייצוא CBZ | ייצוא הפרויקט בפורמט המבוקש |

## שרת קריאה לטאצ'יומי ו־OPDS

| שיטה | כתובת | קלט ופרמטרים | תיאור |
|---|---|---|---|
| `GET` | `/api/info` | — | פרטי השרת במבנה LANraragi |
| `GET` | `/api/categories` | — | מחזיר רשימת קטגוריות ריקה |
| `GET` | `/api/archives` | — | רשימת כל הפרויקטים הכוללים דפים |
| `GET` | `/api/search` | `filter`, `start`, `sortby`, `order` | חיפוש, סינון ומיון פרויקטים |
| `GET` | `/api/search/random` | `count` | שליפת פרויקטים מתוך הספרייה |
| `GET` | `/api/archives/{arcid}/metadata` | `arcid` | נתוני הפרויקט |
| `GET` | `/api/archives/{arcid}/thumbnail` | `arcid` | תמונת השער של הפרויקט |
| `GET` | `/api/archives/{arcid}/files` | `arcid` | רשימת כתובות העמודים |
| `GET` | `/api/archives/{arcid}/page` | `arcid`, `path` | קבלת קובץ התמונה של עמוד מסוים |
| `GET` | `/api/archives/{arcid}/download` | `arcid` | הורדת ארכיון CBZ של הפרויקט |
| `GET` | `/opds` | — | קטלוג OPDS 1.2 בפורמט Atom XML |

</div>
