# Session Handoff — 2026-04-23

## Status
- **Branch**: main (up to date with origin)
- **Commits this session**: 8 (since `9404fa2`)
- **Uncommitted changes**: `content/projects/ai.md` — CHEDA workflow link updated from weavy to `/showcases/cheda-workflow/`
- **Deployed**: Live at https://lovelymammoth.com

---

## What's Done

### Sitewide footer (`b43a5b8`)
- Extracted `.about-footer` from `about.html` into new partial `themes/lmp/layouts/partials/footer.html`
- Added to `baseof.html` so it renders on every page (homepage, showcase, research, gallery)
- Removed from `about.html` to avoid duplication on homepage
- Renamed CSS class to `.site-footer`; removed `grid-column: span 12` and `border-right` (no longer inside a grid)
- Vertical padding tripled: `12px` → `36px`
- Added `border-left: var(--rule)` and `border-right: var(--rule)` to match top rule
- Right text updated to: "Powered by Hugo. Built with care, no templates."

### Image cleanup (`70434b8`)
- Deleted unused logo duplicates from `static/images/`: `lmp_logo.jpeg`, `lmp_logo_color.jpeg`, `lmp_logo_color.jpg`
- Wiped `public/` and rebuilt clean — all accumulated `.jpg`/`.png` duplicates from old builds are gone
- `public/` is gitignored; GitHub Actions regenerates it on every deploy — no manual management needed

### Cover image alignment (`2713360`)
- Changed `object-position` on `.entry-strip .entry-covers img` from `top` to `center`

### Homepage project covers (`8ca0d48`)
- Added 9 new prefixed cover images (`cover_*.jpeg`) to `static/images/`
- Updated cover frontmatter in `characters-creatures.md`, `digital-sculpting.md`, `vr-sculpture.md`
- Added wisdom tooth cover: `static/images/wisdom-tooth-2-optimized.jpeg` (copied from `low_res_images/`)
- Minor whitespace fixes in draft research posts (`avatar-identity.md`, `identity-persistence.md`, `social-presence.md`)

### Rename Research → Academics + section header arrow (`a1d3bc5`)
- "Research" renamed to "Academics" in: homepage section label, nav (both homepage and inner-page), `/research/` list page title, back-link on research single pages
- Hero subtitle ("CG Art, AI Workflows & Research") intentionally unchanged
- Research section link text changed to: "Player-Avatar relationships on social VR"
- Arrow symbol `→` added to all `.section-header-link` via CSS `::after`
  - Tried `↗` first — DM Sans doesn't support it, falls back to system font
  - Tried `›` — too small
  - Settled on `→`

---

## What's In Progress

- **`content/projects/ai.md`** — CHEDA wikilink updated to point to `/showcases/cheda-workflow/` instead of weavy URL. Not yet committed.

---

## What's Pending

- **Cover images for research posts** — `avatar-identity.md`, `phantom-touch.md`, `social-presence.md`, `identity-persistence.md` are `draft: true`, no cover images. Don't publish without adding covers.
- **Self-host Google Fonts** — Brave iOS blocks Google Fonts CDN, breaking DM Sans + DM Mono. Fix: download fonts to `static/fonts/`, add `@font-face` to `main.css`, remove `<link>` from `baseof.html`. Deferred three sessions running.
- **More showcase articles** — `comfyui-creature-textures.md`, `placeholder-03.md` through `placeholder-05.md` remain as drafts.

---

## Key Decisions Made

- **`public/` cleanup** — wipe and rebuild rather than surgically deleting files; Hugo doesn't clean destination by default so duplicates accumulate across builds.
- **Arrow symbol** — `→` chosen after `↗` (DM Sans glyph missing) and `›` (too small) were rejected. Added via `::after` pseudo-element on `.section-header-link` — no HTML changes needed.
- **Footer as partial** — extracted to `partials/footer.html` and included in `baseof.html` rather than duplicating markup per layout. Single source of truth.
- **`low_res_images/` is outside Hugo** — files in `/Website/low_res_images/` are not served by Hugo. Must be copied to `static/images/` to appear on the site. Obsidian attachments auto-save to `static/images/` correctly; `low_res_images/` is a manual export folder.

---

## Files Touched

- `themes/lmp/layouts/partials/footer.html` — new partial (sitewide footer)
- `themes/lmp/layouts/_default/baseof.html` — added `partial "footer.html"`
- `themes/lmp/layouts/partials/about.html` — removed old `.about-footer` div
- `themes/lmp/layouts/partials/nav.html` — "Research" → "Academics" (both nav variants)
- `themes/lmp/layouts/index.html` — "Research" → "Academics" label, updated section link text
- `themes/lmp/layouts/research/list.html` — page title "Research" → "Academics"
- `themes/lmp/layouts/research/single.html` — back-link "← Research" → "← Academics"
- `themes/lmp/static/css/main.css` — `.site-footer` rules, `object-position: center`, `::after` arrow
- `static/images/` — 9 new `cover_*.jpeg` files, `wisdom-tooth-2-optimized.jpeg`; 3 unused logo variants deleted
- `content/projects/characters-creatures.md`, `digital-sculpting.md`, `vr-sculpture.md` — cover frontmatter updated
- `content/projects/ai.md` — CHEDA link updated (uncommitted)

---

## Gotchas for Next Session

- **CSS Block 1 vs Block 2** — any rule for `.showcase-*`, `.research-*` in a `@media` block must go in Block 2 (~line 1707+), not Block 1 (~line 986). Block 1 rules for these selectors are silently overridden by base styles.
- **Google Fonts still CDN-loaded** — DM Sans and DM Mono will fail on Brave iOS. Self-hosting is the fix; deferred again.
- **Research posts without covers** — four entries draft specifically because no cover images exist yet.
- **`_session_handoff.md`** — lives in `lovelymammoth/` but is gitignored/untracked. Do not commit it.
- **`low_res_images/` is not served by Hugo** — always copy images to `static/images/` before referencing them in content.

---

## Resume Command

> On `main` at `lovelymammoth.com`. One uncommitted change: `content/projects/ai.md` (CHEDA link). Commit that first, then priorities are: self-host Google Fonts (Brave iOS CDN block), add cover images to four draft research posts, write next showcase article. Dev server: `hugo server --port 1314 --bind 127.0.0.1` from inside `lovelymammoth/`.
