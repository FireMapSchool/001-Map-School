# Station 001 — City of Sydney Map School (Build v1.9.5)

Patched release ready for **GitHub Pages** hosting and testing.

## What's New in Build v1.9.5
- **Tramway / Light Rail Fix:** `processOsmData` and `OVERPASS_QUERY_TEXT` now accept both `railway=light_rail` and `railway=tram`, so dedicated light-rail ways in `sydney_roads.json` are included and stitched in Pass 2.5.
- **Numeric Street Name Filter:** Purely numeric street names (`/^\d+$/`, e.g. `1`–`5`) are excluded from the routing graph and Tier 3 (`All Streets`) drill pools.
- **Alternating / Tidal One-Way Handling:** Ways tagged `oneway=alternating` are explicitly flagged (`isAlternating: true`), kept safely bidirectional in the graph, and displayed with an amber `⇄` **Tidal / Alternating** indicator and tooltip.

## Included Files
- `index.html` — Build v1.9.5 single-file app (`AUTO_LOAD_ROADS_URL: './sydney_roads.json'`, `GOOGLE_MAPS_API_KEY` left blank)
- `sydney_roads.json` — Overpass API road & address snapshot
- `.nojekyll` — Empty marker file so GitHub Pages serves static files directly
- `README.md` — Changelog and setup instructions

## Deploy to GitHub Pages
1. Create a new **Public** repository on GitHub (free tier requires Public for GitHub Pages).
2. Upload all 4 files (`index.html`, `sydney_roads.json`, `.nojekyll`, `README.md`) to the repository root and commit to `main`.
   - If your file picker skips `.nojekyll`, create an empty file named `.nojekyll` directly on GitHub.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Open `https://<your-username>.github.io/<repo-name>/` after 1–2 minutes.

## Adding Your Google Maps API Key
- **Quick test:** Paste your key into the app's **Google Maps API Key** input and click **Load Map** (saved in browser `localStorage`).
- **Pre-configured:** Edit `APP_CONFIG.GOOGLE_MAPS_API_KEY` near line 706 in `index.html`.
- **Security:** Add HTTP referrer restrictions for `https://<your-username>.github.io/*` in Google Cloud Console before committing or sharing a key.
