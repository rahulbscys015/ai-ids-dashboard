# AI-IDS SOC Dashboard

Interactive SOC dashboard for the [AI-Based Intrusion Detection System](https://github.com/rahulbscys015/ai-ids-cyber-law-mapping).

Intended static site: `https://rahulbscys015.github.io/ai-ids-dashboard/`. It is currently unavailable because the source repository is private on this account; use the static preview or local backend below.

## What this dashboard shows

The same interface works in two ways:

| Mode | How it runs | Available controls |
| --- | --- | --- |
| Static GitHub Pages | Intended site (currently unavailable) or serve this folder with any static HTTP server | Sample / Real / Live data switching, charts, traffic table, alert feed and detail drawers; local controls show setup guidance |
| Local backend | Start the main project with `python -m ai_ids local --open` or `START_LOCAL_DASHBOARD.bat` | All static views plus sniff start/stop, analysis, block rules, firewall command generation and one-click report bundles |

The static `data.js` contains three embedded sources:

- **Sample** — 2,900 deterministic flows and 50 reported alerts.
- **Real** — 28,000 NSL-KDD flows and 50 reported alerts.
- **Live local** — empty until a capture is made through the local backend.

Live traffic has no ground truth. When local mode is active, the dashboard labels performance figures as reference-model metrics and flags a bounded relative-triage queue as `relative_live`, so benign captures still produce a reviewable alert list.

## Static preview

```powershell
python -m http.server 8766
```

Open `http://127.0.0.1:8766/index.html`. The status chip will show **Static view**, which is expected because a browser cannot call the local APIs. The UI only probes local APIs on port 8765 or when `?backend=1` is present, so static hosting produces no failed API requests. **Start sniffing**, **Analyse** and **Generate report** stay clickable in static view and explain that `START_LOCAL_DASHBOARD.bat` (or `python -m ai_ids local --open`) is required.

## Full local mode

From the main AI-IDS project root:

```powershell
python -m ai_ids local --port 8765 --open
```

Or double-click `START_LOCAL_DASHBOARD.bat` on Windows. Open `http://127.0.0.1:8765/`.

Live capture uses Scapy. On Windows it needs Npcap and usually administrator rights; the dashboard reports capture errors instead of crashing. Interface suggestions include Windows friendly names such as `Wi-Fi`. Click **Start sniffing** from Sample, Real or Live local; the UI switches to Live local automatically. Set a capture window in **Seconds** (default 15) or a **Max packets** limit; rows refresh every two seconds while capturing and the final snapshot is analysed automatically when a bounded run ends.

Full instructions: [LOCAL_DASHBOARD.md](LOCAL_DASHBOARD.md). Blocking behaviour: [BLOCKING.md](BLOCKING.md).

## Regenerate static data

From the AI-IDS project root:

```powershell
python scripts/build_dashboard_data.py
```

Copy `dashboard/index.html`, `styles.css`, `app.js` and `data.js` into this repository and push.

## Stack

Static HTML, CSS and JavaScript with Chart.js. No backend is required for GitHub Pages. The optional local backend is Python's built-in `ThreadingHTTPServer`; FastAPI, uvicorn and Node are not needed.

> Legal and compliance mappings are indicative technical triage support, not legal advice.
