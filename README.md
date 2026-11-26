# AI-IDS SOC Dashboard

Interactive web dashboard for the [AI-Based Intrusion Detection System](https://github.com/rahulbscys015/ai-ids-cyber-law-mapping).

It presents a completed demo run: network traffic, attack categories, severity, compliance/legal mapping coverage, held-out model metrics and an interactive alert feed with explanations and response playbooks.

Live site: `https://rahulbscys015.github.io/ai-ids-dashboard/`

## Local preview

```powershell
python -m http.server 8765
```

Open `http://127.0.0.1:8765/index.html`.

## Regenerate data

From the AI-IDS project root:

```powershell
python -m ai_ids demo
python scripts/build_dashboard_data.py
```

Copy the generated `dashboard/` files into this repository and push.

## Stack

Static HTML, CSS and JavaScript with Chart.js. No backend required; data is embedded in `data.js` so it works on GitHub Pages.

> Legal and compliance mappings are indicative technical triage support, not legal advice.
