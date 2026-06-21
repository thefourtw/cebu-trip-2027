# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

A small, **personal static website** that holds the planning materials for one
family trip: **Cebu × Bohol (宿霧 × 薄荷島), 6 days / 5 nights, 2027/01/23–01/28**,
for 7 adults + 3 children. There is no application code, no backend, no
database — just a handful of self-contained HTML pages meant to be opened in a
browser (or served as static files, e.g. GitHub Pages).

The primary audience/author writes in **Traditional Chinese (zh-Hant)**. Two
pages are **English** versions produced for local Filipino vendors/guides.

## Tech stack & conventions

- **Plain HTML5 + inline CSS only.** Each `.html` file is fully self-contained:
  its CSS lives in a single `<style>` block in the `<head>`. There is **no
  shared stylesheet, no JavaScript, no framework, no build step, and no
  dependencies.**
- **No tooling.** There is nothing to install, compile, lint, or run. To preview
  a change, just open the file in a browser (or `python3 -m http.server` and
  visit the page). Do not add a `package.json`, bundler, or framework unless the
  user explicitly asks.
- **Mobile-first.** Layouts target phone screens (`max-width` ~760px wrappers,
  `meta viewport` set). Use the existing responsive `@media` breakpoints
  (~480px) as the pattern when adding layout.
- **Design system per page.** Each page defines CSS custom properties in
  `:root` (e.g. `--bg`, `--card`, `--ink`, `--sea`, `--sand`, `--line`). A
  teal/ocean + sand palette is used throughout (Cebu beach theme). Reuse the
  existing variables and class names (`.card`, `.day`, `.pill`, `.tag`,
  `.warn`, `.hotel`, `.maps`, `.kv`, `.route`) rather than inventing new ones,
  and keep the rounded-card + soft-shadow look consistent.
- **Emoji** are used liberally as section/inline icons (✈️ 🦈 🛏️ 🚐 ⛴️ ✅ 🔲).
  Match the surrounding style.
- **Google Maps links** use the `https://www.google.com/maps/search/?api=1&query=...`
  format with `target="_blank"`. Reuse this pattern for new place links.
- **Encoding:** UTF-8, with `lang="zh-Hant"` (Chinese pages) or `lang="en"`
  (English pages) on `<html>`.

## Files

| File             | Lang    | Purpose |
|------------------|---------|---------|
| `index.html`     | zh-Hant | **Main page.** Single-page complete itinerary: flights, route overview, per-segment transport times, map links, day-by-day plan, hotel bookings, local tour package, budget, and a to-do checklist. |
| `guide-en.html`  | en      | English **guide-confirmation** version of the itinerary, written for the local guide/driver to confirm the plan. Linked from `index.html`. |
| `hotels.html`    | zh-Hant | Bohol/Panglao **hotel comparison** (pick-one) with Booking.com links. Standalone. |
| `transport.html` | zh-Hant | **Private charter / guide recommendations** page. Standalone. |
| `quote.html`     | zh-Hant | **Charter quote-request** page to send to operators for pricing. Deliberately **omits the budget** so vendors quote freely. Standalone. |
| `quote-en.html`  | en      | English version of `quote.html`, for local operators/guides. Standalone. |

Notes:
- `index.html` currently links out only to `guide-en.html`. The `hotels`,
  `transport`, and `quote*` pages are standalone (not linked from the main page
  in the current state) — if the user wants them reachable, add entry links from
  `index.html`.
- The English pages are **derived from** their Chinese counterparts. When the
  trip details change (dates, hotels, route, package contents), update **both
  language versions** so they stay in sync.

## Sensitive-data convention (important)

These pages are committed to a public-ish repo, so **real booking secrets are
intentionally masked** in the committed files:

- Booking **confirmation codes** show as `（已訂）` ("booked"), **PINs** and
  **card digits** show as `••••`.
- `index.html` carries the note: *"訂房 PIN／確認碼／卡號已隱藏（完整版在本機）"*
  — the unredacted version is kept only on the author's local machine.
- The Chinese quote/itinerary pages contain budget figures; the **`quote*.html`
  pages purposely exclude the budget**.

**When editing, never introduce real PINs, full card numbers, or confirmation
codes into committed files.** Keep the masking. If the user pastes real values,
mask them (`••••`, `（已訂）`) before committing, or confirm with the user first.

## Editing guidance

- Make changes by editing the inline HTML/CSS directly in the relevant file(s).
- Keep the **"最後更新 / last updated"** date in the footer current when you make
  meaningful content changes (e.g. `index.html` footer `.note`).
- Trip facts to keep consistent across pages: party size **7 adults + 3 kids
  (ages 9, 9, 2)**, **STARLUX direct flights** (TPE 06:55→CEB 09:50 out,
  CEB 10:50→TPE 13:40 back), route **Airport → Oslob (whale sharks) → Bohol/
  Panglao (island hopping) → Sheraton Mactan**, and the local-package coverage
  (Day 1–4 included; Sheraton Day 5–6 not included).
- Prices use `₱` (PHP) and `NT$` (TWD); preserve both when present.

## Git workflow

- Active development branch for this work: **`claude/claude-md-docs-k14oym`**.
- Commit messages in history are written in **Traditional Chinese** and are
  short and descriptive (e.g. "新增薄荷島飯店比較頁"). Match that style.
- Commit and push only when the user asks; do **not** open a pull request unless
  explicitly requested.
