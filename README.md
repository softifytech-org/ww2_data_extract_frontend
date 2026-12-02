# ww2_data_extract_frontend

Static review screen for the WW2 index-card data entry tool (no build step).
It talks to the backend repo `ww2_data_extract_backend` (Render) at the URL in `config.js`.

## Deploy on Vercel
Add New > Project > import this repo. Framework preset **Other**, no build command, output directory `.` (root).
Then add the Vercel URL to `FRONTEND_ORIGIN` on the Render service (optional, `*.vercel.app` is already allowed).

## Use
1. Open the site and type your name - you get your own images and your own Excel (separate from everyone else's).
   Open the site (the free backend may take ~1 minute to wake up).
2. **Upload images** - choose the card JPEGs (front, back, front, back ... names ending in -00021 etc.).
3. Review each card, **Auto-fill (OCR)** if wanted, **Save & Next**.
4. **Download Excel** often - the free backend forgets everything when it restarts.

