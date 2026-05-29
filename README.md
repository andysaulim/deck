# deck

Personal command dashboard shell — published at [andysaulim.github.io/deck](https://andysaulim.github.io/deck).

## What this is

A lightweight public shell that pulls live project and repo counts from a Google Apps Script backend. No board data lives in this file — all content stays in the backend, so nothing sensitive is ever committed to the repo.

## Privacy

`index.html` contains no personal data. It fetches a summary count from the backend at page load. The backend URL and secret are hardcoded in the file (not secrets — the Apps Script itself enforces the shared secret).

## Three-click GitHub Pages setup

1. Go to **Settings → Pages**
2. Source: **Deploy from a branch** → branch: `main`, folder: `/ (root)`
3. Click **Save**

Your dashboard will be live at `https://andysaulim.github.io/deck` within a minute.

## First use

Before publishing, open `deck.html` locally and connect your backend under **⚙ Settings** (Backend URL + Secret). This pushes your board up to the Apps Script backend. Once that's done, `index.html` has data to pull down.

Then hardcode the same URL and secret in the `BACKEND_URL` / `BACKEND_SECRET` constants at the top of `index.html`.

## One gotcha

Connect the full `deck.html` locally first so your board lands in the backend — otherwise the Pages site has nothing to display.

## The full stack

| Piece | Repo / location | What it does |
|---|---|---|
| `index.html` | this repo → GitHub Pages | public shell, pulls from backend |
| `deck.html` | local | full dashboard you actually work in |
| `deck_sync.py` + workflow | [andysaulim/deck-sync](https://github.com/andysaulim/deck-sync) | daily GitHub → backend auto-sync |
| `deck_backend.gs` | Google Apps Script | backend (already deployed) |
| `deck_log_mcp.py` | local | "log this to my deck" from any Claude session |
