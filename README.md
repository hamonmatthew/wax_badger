# Wax Badger V0.1
Static mobile-responsive Nordic testing journal. No dependencies or build step.

## Run locally
From this folder: `python3 -m http.server 8000` then open http://localhost:8000. Direct file opening may work but offline caching requires localhost or HTTPS.

## GitHub Pages
Create a repository named wax-badger, upload the contents of this folder to its main branch, then Settings > Pages > Deploy from a branch > main > / (root). Open the URL GitHub provides. On iPhone, Safari > Share > Add to Home Screen. Load online once before testing offline.

## Field test
Create a session, add candidates and record repeated observations. For paired glide-outs, enter signed centimeters relative to skier 1 on both runs; exchange skis between runs. Adjusted A advantage = (run1 - run2)/2; positive favors A. Combined differential is twice that value. Keep course and lanes consistent and record changes. Feel tests preserve ties; solo tests summarize mean distance. Wins are descriptive, not a complete ranking.

Data is stored per browser/origin in IndexedDB (localStorage fallback). Export JSON regularly; CSV exports raw runs. Import merges by IDs, retaining existing metadata. No shared server, authentication, automatic bracket, verified product specifications or recommendation engine yet. Starter catalog is illustrative and editable. The icon is a new placeholder. Browser/device field testing is still required.

V0.2: manufacturer catalog, searchable details, source links. Existing records retained. Export backup before updating. Legacy entries may lack verified specs.

V0.2.1: catalog displays Celsius and Fahrenheit ranges and iron temperatures, calculated from stored Celsius values (including custom records). Missing values remain unspecified.

V0.2.2: expanded classic grip catalog, hard waxes, binders, klisters and formulation filter. Existing IDs retained. Toko additions reference 2022 manual; check current packaging.

## V0.2.3
Wax library quick filter buttons, application/formulation groups, cold/warm sorting, target temperature in Fahrenheit or Celsius, and air/snow reference filter. Powder remains a separate formulation because application varies by product. Unknown ranges sort last. Existing catalog and storage schema unchanged.

## V0.2.4
Ski fleet manufacturer and length selectors (90–195 cm, 1 cm increments). Alpina and Peltonen are separate brands. Existing records retain their IDs and remain readable.

## V0.2.5
Ski Name / ID and separate model; unique new ski names; select multiple fleet skis when creating a session. Session and candidate ski snapshots preserve historical identity after fleet removal. Older sessions without selected skis continue to offer the full fleet.

## V0.2.6
New and edit session temperature toggles convert entered air and snow values in place. Default Fahrenheit; last choice remembered locally. Stored air/snow and CSV values remain Celsius; session display uses saved unit. History filters remain Celsius.

## V0.2.7 — Rode
Adds 70 wax records from the supplied Rode 2024–2025 catalog (printed pp. 6–15). Regional ranges are stored separately and temperature filtering matches either range, not gaps between them. Unknown temperature basis is not assumed. Universal products without numeric ranges are excluded from numeric target matching. Package sizes are consolidated; skin care and accessories are excluded. RXL Warm has a duplicate printed code in the source. Existing IDs and database version are unchanged.

## V0.2.8 — Rex catalog
Adds Rex products from Rex USA collections and the Finnish manufacturer grip/glider indexes. Distinct spray, sponge, powder, block and solid versions are preserved, including package variants with different published temperature ranges. Unclear temperature reference and ambiguous ranges are not inferred. Iron settings for selected powders and SISU White come from Rex race waxing examples. Rub-on block and tape filters added. No changes to saved session schema. Not a complete inventory of every historic formulation or package size.

## V0.2.9 demo fixtures
Fresh empty databases automatically receive four fictional ski pairs and four sessions (20 observations). Existing nonempty databases are not seeded automatically; use Data → Load demo data. Stable IDs prevent duplicates. Data → Remove demo data removes demo sessions and demo skis not referenced by remaining sessions. Demo data is labeled and included in exports; do not use it as empirical wax evidence. All four test methods are represented. No change to catalog specifications.

## V0.3.0 Performance analysis
Analysis now plots per-session wax averages against air or snow temperature, with separate methods, real/demo sources, filters and scenario estimates. Linear fits require three distinct temperatures; extrapolation is capped at 5°C beyond observations. The illustrative sweep is separate from saved records and is not a wax recommendation. Compare equivalent courses and conditions. Existing demo sessions alone do not support temperature trends.

V0.3.2: Discipline-specific fleet, grip wax and grip scores for classic, six fictional pairs and eight sessions. Demo records replace prior demo fixtures; real records retained.

V0.3.3: Athlete profiles and ski assignments; directional grip balance (-2 to +2, zero ideal). Legacy grip ratings retained but excluded from balance analysis. Demo data refreshed.

## V0.3.4
Athlete height and weight have independent remembered cm / ft-in and kg / lb toggles, with live equivalent measurements. Canonical storage remains cm and kg.

### V0.3.5
Saved athlete profiles have explicit Edit athlete, Save changes and Cancel controls. Fleet labels resolve current athlete data; existing session snapshots are retained.

### V0.3.6
Supplied Wax Badger artwork used for header, favicon, installed PWA and Apple touch icon. Responsive athlete editor with side-by-side feet/inches, compact unit controls, rounded display values and preserved underlying precision for unchanged measurements.
