# AI Handoff — Session Summary (2026-11-13 to 2026-11-15)

This document summarizes work done in the most recent Claude Code session. Read [AGENTS.md](../AGENTS.md) for ongoing conventions.

---

## What Was Changed

### Services

- **Renamed "WordPress Development" to "Website Development"** — scope broadened to cover WordPress, Squarespace, and AI-assisted builds. Updated title, body copy, "What's included" list, homepage service card, and JSON-LD schema on both pages.
- **Temporarily hid the AI Automations & Integrations service** — commented out in both `index.html` and `services.html`. Service is coming back once it's ready to officially launch. See AGENTS.md for restore instructions.
- **Services page color order changed** to dark → light → dark (was light → dark → light).
- **Removed "Get in Touch" buttons from each service section** — the contact CTA at the bottom of the page handles this.

### Copy

- **Removed all em dashes from visible copy** — project-wide convention going forward. Replaced with periods or commas.
- Updated services page hero heading and description copy.

### Header

- Phone button (`Call: 413.248.7164`) now hidden below 600px.
- Hamburger toggle changed from `position: fixed` to `position: relative` so it scrolls with the page. The close icon (`is-active`) reverts to `position: fixed` so it stays visible when the overlay is open.
- Close button alignment: uses `calc()` to stay in the same column as the hamburger even on very wide screens where the 1540px header container is centered.
- Added `line-height: 1` to `.site-logo` — necessary so the flex container height matches the toggle height, keeping the close button vertically aligned.
- Increased header padding from `1.375rem` to `1.75rem`.

### Footer

- Redesigned from a flat single row to a two-column layout: brand + copyright on left, nav links + LinkedIn on right.
- Breaks to centered single-column at 768px.
- Applied to all three pages (`index.html`, `services.html`, `about.html`).

### Back-to-Top Button

- Desktop: positioned to sit vertically centered in the footer (`bottom: 2.3rem`).
- Mobile: positioned above the stacked footer (`bottom: 11rem`). `contact-cta` gets `padding-bottom: 10rem` on mobile to prevent overlap.

### Page Background

- Removed `background-attachment: fixed` from the body gradient — it now scrolls with the page instead of staying fixed to the viewport.

### Homepage Service Grid

- Changed from 4 columns to 3 columns (after the AI card was hidden, the 4th column was an empty slot).

### Bug Fixes

- Fixed broken "Get in Touch" link in the services.html mobile nav — `href="info@skkstudio.com"` was missing `mailto:`.
- Fixed homepage logo `href="#"` → `href="/"`.
- Updated profile photo (`img/Sean-Kobuk-Kennedy-web-designer-developer.webp`).
- Capped about page photo at `max-width: 400px`.

---

## Decisions Made and Why

| Decision | Reason |
|----------|--------|
| No em dashes in copy | Style preference, decided 2026-11-13 |
| AI Automations hidden, not deleted | Service coming back; needs more development time before launch |
| Website Development (not WordPress) | Broader framing covers all platforms offered |
| Hamburger not fixed by default | Prevents it floating over page content while scrolling |
| Footer two-column layout | Previous single-row was imbalanced |
| Gradient scroll not fixed | Fixed gradient looked odd after logo section background was darkened |

---

## Still In Progress / To Come Back To

- **AI Automations service** — commented out, ready to restore when the service offering is finalized. See AGENTS.md for the restore checklist.
- **Page background texture** (`img/page-bg.webp`) — asset exists, the SCSS rule is commented out. Revisit when ready.
- **Work examples / case studies** — the homepage has a placeholder "coming soon" section (`section.coming-soon`).

---

## Gotchas

- **Always compile SCSS after editing it.** The CSS file is the compiled output — edits to it are overwritten on the next compile. Command: `npx sass scss/styles.scss css/styles.css`
- The site-header container has `max-width: 1540px`, which overrides the global `$container-max: 1120px`. Other sections use the global value. Keep this in mind when working on header alignment.
- The close button's `right` value uses a `calc()` that references the 1540px header width. If that value changes, update the calc in `.menu-toggle.is-active` too.
- The service card grid is currently 3 columns. When re-enabling the AI Automations card, change it back to 4.
- JSON-LD schema on both `index.html` and `services.html` must be kept in sync with the visible services.
