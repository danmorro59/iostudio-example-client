# Stonerise Healthcare (example client site)

This repo is a fixture for the [iostudio Client Portal](../iostudio-client-portal). It's a small static brochure site that the portal's Claude routine clones, modifies, and pushes PRs against when a client submits a ticket.

## Files

- `index.html` — single-page site (hero, services, locations, about, contact)
- `style.css` — hand-rolled styles (no build step)
- `script.js` — small smooth-scroll helper

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Note

This is **fictional** — Stonerise Healthcare is a real organization, but this site, copy, and metadata exist only for the purposes of demoing the iostudio portal automation flow.
