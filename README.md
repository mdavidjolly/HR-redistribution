# Health Workforce Redistribution Studio

A privacy-first, browser-based tool for cleaning hospital staff rosters, applying transfer eligibility rules (presets or natural-language/LLM prompts), visualizing retirement and contract risks, and exporting multi-sheet Excel redistribution workbooks.

## Features
- **100% Client-Side Privacy**: Uploaded `.xlsx`, `.xls`, and `.csv` rosters are parsed and allocated locally in the browser.
- **Preset & Natural-Language Controls**: Filter by cadre (Nurses, Midwives, MOs, MOSGs, Consultants), minimum years at station, retirement policy (age 58/60), contract status, and destination hospitals.
- **Optional Gemini LLM Mode**: Paste your own Gemini API key (kept only in browser `sessionStorage`) to interpret complex free-text transfer instructions and generate an executive summary—only your text prompt and aggregate cadre counts are sent (never staff names or IDs).
- **Interactive Dashboard & Live Roster**: Reassign any staff member via dropdown to recalculate summary tables and charts instantly, then export a 3-sheet `.xlsx` workbook or printable executive brief.

## Deploy to GitHub Pages (Get a Shareable Link in 2 Minutes)
1. Create a new public repository on GitHub (e.g., `staff-redistribution-studio`).
2. Upload `index.html`, `README.md`, and `LICENSE` to the repository root (or push via `git push`).
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
4. Your live shareable URL will appear at `https://<your-github-username>.github.io/staff-redistribution-studio/`.
