# EV Incentive Tracker

React + Vite dashboard tracking Canadian EV incentive program data from the
open.canada.ca CKAN datastore (iZEV program), with filtering, charts and
summary stats.

## Run locally

```bash
npm install
npm run dev        # Vite dev server
```

`server.js` provides a small proxy/static server used in production; the built
app is a static `dist/` bundle (`npm run build`).

## Data source notes

- CKAN resource is queried with `distinct` handling and paging — the datastore
  caps responses at 32,000 records, so paging must be exhaustive or a new
  month can silently fail to appear.

## change-detector/

`ev_change_detector.py` runs daily via macOS launchd
(`com.statcan.ev-change-detector.plist`) and emails when the CKAN resource's
last-modified date changes. SMTP credentials are read from a local `.env`
(`SMTP_PASS=...`) next to the script — background launchd jobs cannot read the
Desktop on macOS (TCC), so the `.env` path is the one that works unattended.

---

Split out of the `jmkyyz/statcan-explorer` monorepo (July 2026); this repo is
the canonical home.
