# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page, Hebrew (RTL) FAQ / info site for the residents of the "אדר 27" building in Modiin. Everything — HTML, CSS, JS, data, and images (base64 data URIs) — lives in one file: `public/index.html`. There is no framework, no dependencies, no build step, and no tests.

## Commands

- Local preview: `firebase emulators:start --only hosting` (or `firebase serve`), or simply open `public/index.html` in a browser.
- Deploy manually: `firebase deploy --only hosting` (project `adar27-residents-c3249`, set in `.firebaserc`).
- CI (`.github/workflows/`): pushes to `main` deploy to the live channel; same-repo PRs get a preview channel.
  **Note:** both workflows run `npm ci && npm run build`, but the repo has no `package.json`, so that step will fail. Either remove that step or add a `package.json` with a no-op `build` script.

## Architecture of `public/index.html`

The file is organized top to bottom as:

1. **`<style>`** — CSS custom properties in `:root`; mobile-first layout.
2. **Static shell** — header (with an inline base64 building photo), search box `#q`, `#results`, then `#main` containing `#emergency`, `#quick`, `#cats` (sticky category nav), `#sections`, and `#footer`. These containers are filled by JS.
3. **`CONFIG`** — building name, optional vaad WhatsApp number (`vaadWhatsApp`, international format without `+`), emergency phone buttons, ordered `categories` (name/icon/color), `quick` tiles (each points to a FAQ `question` by exact text), and `matchThreshold` / `suggestThreshold` for search.
4. **`FAQ`** — the content database. Each record: `category`, `question`, `aliases[]`, `answer` (`\n` for line breaks), `updated` (date), optional `image`, `validUntil`, `active`. The Hebrew comment block above it documents the format. Filtering rules applied in `buildEntries()`:
   - answers containing `"[השלימו"` (placeholder) are hidden,
   - `active: false` hides a record,
   - records past `validUntil` are hidden.
   Dates accept `YYYY-MM-DD` or Israeli `DD/MM/YYYY`.
5. **CORE (between `/* CORE */` and `/* END CORE */`)** — Hebrew-aware fuzzy search: `normalize()` (final letters → regular forms, strips niqqud/punctuation), prefix stripping (`ו/ה/ב/ל/מ/ש/כ` combos), stopwords, Levenshtein-based token similarity, and `scoreEntry()` against the question + aliases. `SENSITIVE` keywords (codes, passwords, debts, alarm) short-circuit to a "contact the committee" notice instead of results — the site is deliberately public-info only.
6. **UI** — `richText()` safely renders answers (textContent, auto-linking URLs, emails, Israeli phones, `*` short-codes, time ranges); `card()`, `renderEmergency/Quick/Sections()`, `runSearch()`, and an `init()` IIFE.
7. **Trailing `<script>`s + `<dialog>`** — roof-banner button wiring and the zoomable solar-heater roof-map dialog (`openRoofMap`). These were appended after the main script and rely on the global `$` helper.

## Editing conventions

- Most content changes are edits to `FAQ` / `CONFIG` only. When adding a FAQ entry, give it many `aliases` (search quality depends on them), a valid `category` from `CONFIG.categories`, and an `updated` date. If a `quick` tile references a question, its `question` text must match the FAQ entry exactly.
- All user-facing text is Hebrew; keep `dir="rtl"` behavior in mind for layout changes.
- Keep it a single self-contained static file (no external scripts/CDNs). Firebase rewrites all routes to `/index.html`.
- The page is `noindex` and must not contain private resident data (door codes, debts, personal phone numbers beyond what's already published).
- `.claude/skills` and `.agents/skills` are vendored Firebase agent skills (tracked in `skills-lock.json`), not app code.
