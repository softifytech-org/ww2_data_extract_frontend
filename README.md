# ww2_data_extract_frontend

The review screen for the WW2 index-card keying tool: one static page (`index.html`, no build step) that talks to the
backend repo `ww2_data_extract_backend`.

## Deploy (Azure Static Web Apps, same as data_extract_frontend)
`.github/workflows/azure-static-web-apps-gentle-river-0d783640f.yml` uploads the site on every push to `main`.
In this repo's Settings > Secrets and variables > Actions add:

| name | kind | value |
|---|---|---|
| `AZURE_STATIC_WEB_APPS_API_TOKEN_GENTLE_RIVER_0D783640F` | secret | deployment token of the Static Web App (Azure portal > the Static Web App > Manage deployment token) |
| `VITE_API_BASE_URL` | variable | `https://<backend-app>.azurewebsites.net` (the workflow writes it into `config.js`) |

The backend's `ALLOWED_ORIGINS` setting must contain this site's address.

## Use
Open the site, sign in with the access code, choose a folder of images, review the cards that need a look, download the Excel.
Local development: run the backend (`uvicorn app:app --port 8000`); it serves this page itself and `config.js` stays empty.
