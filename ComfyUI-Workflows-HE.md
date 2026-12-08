<div dir="rtl">

**שפה:** [[English|ComfyUI-Workflows]] | עברית

# תבניות עבודה של ComfyUI

כל התבניות נשמרות בתיקיית `workflows/` בפורמט **API JSON** כפי שמיוצא מתוך ComfyUI.

## קובצי התבניות במאגר

| קובץ | פירוט טכני | הערות ודרישות |
|---|---|---|
| `single_panel_sdxl_api.json` | מודל `sd_xl_base_1.0.safetensors`, רזולוציה `768x768`, 28 צעדים | תבנית ברירת המחדל. אינה דורשת IPAdapter. |
| `single_panel_sdxl_ipadapter_api.json` | מודל SDXL עם IPAdapter במצב `PLUS`, משקל `0.25`, רזולוציה `512x512`, 20 צעדים | דורשת התקנה של תוסף IPAdapter ושל מודל CLIP Vision מתאים. |
| `h3_single_panel_api.json` | מודל `minimax_h3_image.gguf` עם רפרנס תמונתי, רזולוציה `832x1216`, 20 צעדים | תבנית אופציונלית הדורשת התקנת צמתים ייעודיים של MiniMax H3. |
| `moss5b_manga_page_api.json` | מודל `moss_image_base_int8_convrot.safetensors` עם מקודד `qwen3.5_9b_int8_convrot.safetensors` ודגימת 36 צעדים | תבנית אופציונלית ליצירת דף מנגה שלם במעבר אחד באמצעות תיאום תיבות מובנה מתוך `app/manga_layouts.py`. |
| `example_flux_txt2img_api.json` | תבנית שלד בסיסית עם שם מודל לדוגמה `YOUR_CHECKPOINT.safetensors` | דוגמה להתאמה ידנית בלבד לפי המודלים המותקנים אצלכם. |
| `comic_page_make_api.json` | תבנית המשתמשת בצומת `Generate Comic` | נשמרה כניסיונית בלבד ונחסמת ביצירת פאנלים בודדים. |

## משתנים מוחלפים אוטומטית

הפונקציה `prepare_workflow()` מחליפה באופן רקורסיבי את המשתנים הבאים בתוך קובץ ה־JSON:

| משתנה | משמעות |
|---|---|
| `__PROMPT__` | ההנחיה החיובית ליצירת הפאנל או הנכס |
| `__NEGATIVE_PROMPT__` | ההנחיה השלילית |
| `__SEED__` | ערך ה־seed המספרי |
| `__REFERENCE_IMAGE__` | שם קובץ תמונת הייחוס שהועלתה לשרת ComfyUI |

## בדיקת תקינות לפני הרצה

לפני תחילת היצירה ניתן ללחוץ בממשק על כפתור בדיקת התבנית או לפנות אל `GET /api/workflows/{name}/validate` כדי לוודא שכל הצמתים הדרושים מותקנים בשרת ComfyUI.

</div>
