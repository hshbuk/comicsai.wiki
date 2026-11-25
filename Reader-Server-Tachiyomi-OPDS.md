**Language:** English | [[עברית|Reader-Server-Tachiyomi-OPDS-HE]]

# Local Reader Server (Tachiyomi / Mihon / Aniyomi / OPDS)

`app/reader_api.py` exposes all generated projects in `outputs/` (that have at least one existing image in `project.json`) to comic and manga readers on your home network, with no manual file copying or public internet exposure.

## Server Setup
1. Start the server listening on your home network (`--host 0.0.0.0 --port 8000`, or option `[1]` in `ComicsAI.bat`).
2. Make sure your PC and phone are on the same home Wi-Fi network (and allow port `8000` in Windows Firewall if prompted).
3. Copy the LAN URL shown in `ComicsAI.bat` (for example, `http://192.168.1.25:8000`).

---

## Connecting Tachiyomi / Mihon / Aniyomi (via LANraragi)

The server implements the core **LANraragi API** endpoints (passwordless mode: `has_password: "0"`):

1. Install the official **LANraragi** extension in your reader app.
2. Open the extension settings and set the server URL to your LAN address:
   ```text
   http://<LAN_IP>:8000
   ```
3. Leave the API Key / password field empty.
4. Refresh the source — each project appears with its title (`plan.title`), tags (`style:...`, `language:...`, `source:comics-ai`), summary (`request.brief`), cover thumbnail (first generated image), and ordered pages.

---

## Connecting OPDS Readers

For apps supporting **OPDS 1.2** (such as KOReader, Panels, or Moon+ Reader):

1. Add a new OPDS catalog pointing to:
   ```text
   http://<LAN_IP>:8000/opds
   ```
2. Each project entry includes a cover thumbnail and a direct `acquisition` link to download the `.cbz` archive (`/api/projects/{id}/export?format=cbz`) containing `ComicInfo.xml` and sequentially numbered pages (`0001.png`, `0002.png`...).
