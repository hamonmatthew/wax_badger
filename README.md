# Wax Badger V0.1
Static mobile-responsive Nordic testing journal. No dependencies or build step.

## Run locally
From this folder: `python3 -m http.server 8000` then open http://localhost:8000. Direct file opening may work but offline caching requires localhost or HTTPS.

## GitHub Pages
Create a repository named wax-badger, upload the contents of this folder to its main branch, then Settings > Pages > Deploy from a branch > main > / (root). Open the URL GitHub provides. On iPhone, Safari > Share > Add to Home Screen. Load online once before testing offline.

## Field test
Create a session, add candidates and record repeated observations. For paired glide-outs, enter signed centimeters relative to skier 1 on both runs; exchange skis between runs. Adjusted A advantage = (run1 - run2)/2; positive favors A. Combined differential is twice that value. Keep course and lanes consistent and record changes. Feel tests preserve ties; solo tests summarize mean distance. Wins are descriptive, not a complete ranking.

Data is stored per browser/origin in IndexedDB (localStorage fallback). Export JSON regularly; CSV exports raw runs. Import merges by IDs, retaining existing metadata. No shared server, authentication, automatic bracket, verified product specifications or recommendation engine yet. Starter catalog is illustrative and editable. The icon is a new placeholder. Browser/device field testing is still required.
