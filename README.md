# ww2_data_extract_frontend

The review screen for the WW2 index-card keying tool: one static page (`index.html`, no build step) that talks to the
backend repo `ww2_data_extract_backend`.

## Deploy (Azure Static Web Apps, via GitHub Actions)
Created by `infra/setup-azure.ps1` in the backend repo, which also stores the two settings this repo needs
(Settings > Environments > `production`):

| name | kind | value |
|---|---|---|
| `AZURE_STATIC_WEB_APPS_API_TOKEN` | secret | deployment token of the Static Web App |
| `API_BASE` | variable | `https://<backend-name>.azurewebsites.net` |

`.github/workflows/frontend.yml`: every pull request checks the page's script and gets a private preview site; a push to
`main` writes `config.js` from `API_BASE`, fills the Content-Security-Policy in `staticwebapp.config.json` and deploys.
The backend must list this site's address in its `ALLOWED_ORIGINS` (the setup script does it).

## Use
1. Open the site and sign in with the access code you were given.
2. Choose a folder (or drop it): up to 1,000 images, kept in their original order. Reading happens in the background; you
   can close the tab and come back.
3. Review the cards that need a look, fix fields, mark checked (Enter).
4. Download the Excel, then Clear batch.

Local development: run the backend (`uvicorn app:app --port 8000`) - it serves this page itself, so `config.js` stays empty.
