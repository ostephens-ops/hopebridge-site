# HopeBridge — Adopt a Child (website prototype)

A donor-facing prototype for HopeBridge Education Foundation's child-sponsorship platform.

## Contents
```
hopebridge_site/
├── index.html               # Homepage (hero + avatar cluster + ticker, how-it-works,
│                            #   children grid, sponsorship, engagement, footer)
├── profile.html             # Data-driven child profile — reads ?child=<id>
├── tokens.css               # Design tokens (colour, type, shape) as one source of truth
├── design-system-spec.json  # Machine-readable spec for design-system import
├── STYLE_GUIDE.md           # One-page brand & style reference
└── reference/               # Full-page screenshots to attach as visual reference
```

## Run it locally
Open `index.html` in a browser. Keep both HTML files **in the same folder** — they link to
each other (`profile.html?child=emeka`, etc.). Opening `profile.html` alone defaults to Emeka.

Child profiles are driven by a query param and an embedded dataset of 8 children:
`profile.html?child=amina | emeka | chidi | halima | tunde | ngozi | ibrahim | blessing`

## Moving this into Claude Design
Two supported routes (see `design-system-spec.json` / `STYLE_GUIDE.md`):

1. **Repo import (recommended for continued iteration + Claude Code handoff).**
   Put this folder in a Git repo and import/point Claude Design at it. It will extract the
   palette, typography, and component patterns as your starting design system.
   `tokens.css` and `design-system-spec.json` make that extraction clean even without a
   framework token file.

2. **Reference attach (quickest).**
   Start a Claude Design project and attach the screenshots in `reference/` plus this repo
   as "continue / make it look like this" context.

Notes:
- Design-system import is a **snapshot**, not a live sync (re-import or use `/design-sync`
  from Claude Code after changes).
- Interactive logic (the `?child=` routing, the marquee/float JS) is best carried in
  **Claude Code**; Claude Design is strongest for the visual/layout layer.

## Placeholder data
All children, figures, stats, and portraits are dignified **placeholders**. Replace with
verified program data and consent-cleared photos before any donor use.
