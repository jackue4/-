# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single self-contained static web app: `rent_receipt.html`, a
Chinese-language rent receipt generator (房租单/收据). All HTML, CSS, and JavaScript
are inline in that one file, and records persist to the browser's `localStorage`.

- There are no dependencies, package manager, build step, automated tests, or lint
  configuration. There is nothing to install or build.
- To run it in development, serve the repo root with any static file server and open
  the page, e.g. `python3 -m http.server 8000` then visit
  `http://localhost:8000/rent_receipt.html`. Opening the file directly via `file://`
  also works, but a server is preferred for consistent browser behavior.
- Because state lives in `localStorage` under the key `rent_receipt_records_v1`, saved
  history persists per-browser. Clear it via the "清空全部记录" button or by clearing
  site storage when you need a clean slate for testing.
