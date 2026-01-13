# Which MRT Door?

Small, static web app that helps you pick the best MRT carriage door for a given station and travel direction (e.g. closest to escalators, lifts, or transfers).

## Run

- Open `index.html` in a browser.
- If your browser blocks `fetch()` from local files, run a tiny local server instead:
  - `python -m http.server` (then open `http://localhost:8000`)

## Data

- The app reads guidance from the embedded JSON in `index.html` (the `<script id="dataset" type="application/json">` block).
- If that embedded dataset is empty, it falls back to fetching `mrt_door_guidance_schema_v0_2.json` from the same folder.

