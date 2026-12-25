# CLAUDE.md

## What this is

A self-hosted image CDN backing store plus a single static gallery page. The home
server serves a copy of this repo at `https://img.iambeep.com`, so every
committed file is immediately public at `https://img.iambeep.com/<repo-relative-path>` — the
repo root *is* the web root. `index.html` is a standalone vanilla HTML/CSS/JS gallery of the
GMod UI assets.

## Layout

- `images/gmod/` — 43 PNGs, GMod addon UI assets. These are what `script.js` lists. They were
  added one-per-commit (`Copy <file>.png into images/gmod/`) rather than through the upload API.
- `images/portfolio/` — 11 UUID-named files the PortFolio app uploaded before it kept uploads on its own disk. Nothing
  writes here any more, and that database is gone, so they are only an archive.
- `index.html`, `style.css`, `script.js` — the gallery page. No framework, no bundler.

## Commands

No build tooling — no `package.json`, `Makefile`, or any other manifest. Opening `index.html`
directly in a browser is the full "run" story; its only non-relative reference is the Google
Fonts stylesheet for Rubik (`style.css` names that family), which just falls back offline.

Deploy is push-to-`main` on GitHub: the server pulls it within about 2 minutes. Settings are in the VPS-Auto-Loader repo
(`server/apps/images.*`).

## Architecture notes

- The file server is `server/lib/static-server.mjs` in VPS-Auto-Loader. It serves common web file types only and never
  dotfiles; a new file type has to be added to its list.

## Conventions & gotchas

- The image list in `script.js` is a hardcoded array; there is no directory listing. Adding a GMod
  asset means committing the PNG **and** appending its id (filename minus `.png`) to that array.
- No `.gitattributes` and no Git LFS: images are committed as plain blobs and history grows
  permanently. Deletes shrink the working tree, never the history.
- License is EPL-2.0. The `index.html` footer credits game-icons.net under CC BY 3.0 — it covers the
  handful of icon-named assets (`check-mark`, `price-tag`, `sell-card`, `skeleton-inside`,
  `pencil-ruler`, `door_cancel`, `uzi`), not the random-id screenshots. Keep it when editing.
