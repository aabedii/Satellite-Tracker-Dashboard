# Dynamic Satellite Pass Mission Dashboard

This version does not use `passes.txt`. It computes passes dynamically from `tle.txt` using satellite.js/SGP4 for the ERB / UW–Madison observer location.

Files:
- `index.html`: dashboard
- `satellites.txt`: one satellite per line, preferably `name NORADID`
- `xband.txt`: subset of satellite names or NORAD IDs to highlight as X-band
- `tle.txt`: TLE records used as the source of truth

New interaction:
- The pass table is clickable. Click any live/upcoming pass to make it the selected pass.
- The left information panel and the sky plot update to that selected satellite/pass.
- If you do not select anything, the dashboard automatically prefers a live X-band pass, then any live pass, then the next upcoming pass.
- Press **Recompute** to clear the manual selection and return to automatic selection.

Run locally:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```
