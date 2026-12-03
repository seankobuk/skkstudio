# AGENTS.md — SKK Studio Shared Conventions

Shared context for all AI agents working on this project. Read this before making any changes.

---

## Project Overview

Static HTML/SCSS site for SKK Studio, a freelance web design and SEO consultancy run by Sean K Kennedy based in Norfolk, CT. Three pages: `index.html`, `services.html`, `about.html`. No build system beyond SCSS compilation.

**Live site:** skkstudio.com  
**Repo:** github.com/seankobuk/skkstudio  
**Deploy:** GitHub Actions on push to `main` (see `.github/workflows/deploy.yml`)

---

## File Structure

```
index.html          Homepage
services.html       Services detail page
about.html          About page
scss/styles.scss    Single SCSS source file — edit this, not css/styles.css
css/styles.css      Compiled output — never edit directly
js/main.js          Vanilla JS (animations, mobile nav, back-to-top)
img/                Images
docs/               Project documentation
.htaccess           Clean-URL rewrites + cache headers — deployed to server, edit carefully
.github/workflows/  CI/CD (auto-deploy on push to main)
```

**Always edit `scss/styles.scss` and compile to `css/styles.css`.** Never edit the CSS directly.

---

## Commands

Run from the project root. **Any command that will be needed again (build, preview, deploy, maintenance) must be added to this section.**

```bash
# Compile SCSS once (Dart Sass)
npx sass scss/styles.scss css/styles.css

# Recompile automatically on every save (leave running while editing)
npx sass --watch scss/styles.scss:css/styles.css

# Preview locally with clean URLs at http://localhost:8787
python3 serve.py

# List running Sass watchers (there should be at most one, and it should be node/npx, not ruby)
ps -axo pid,command | grep "sass --watch" | grep -v grep

# Stop all Sass watchers
pkill -f "sass --watch"
```

Notes:
- Always use Dart Sass through `npx sass`. The plain `sass` on PATH is the old Ruby Sass (rbenv). Its output format is different and would rewrite the whole CSS file. If a `ruby ... sass --watch` process shows up, stop it before starting the Dart watcher.
- The watcher stops when the Mac restarts. Start it again with the watch command above.
- `serve.py` is for local preview only and is excluded from deploy. `python3 -m http.server` and opening files from Finder both break the root-relative links (`/about`, `/services`).
- Deploy: pushing to `main` deploys the site via GitHub Actions. Only push when Sean asks.

---

## Design Tokens (scss/styles.scss)

```scss
// Colors
$color-bg:           #F8F7F4   // off-white page background
$color-accent:       #2C2F35   // dark navy — used for dark sections and buttons
$color-accent-hover: #1E2C38
$color-accent-tint:  #EEF0F2
$color-text:         #1A1818
$color-text-muted:   #716b66

// Typography
$font-display: 'Outfit'   // headings
$font-body:    'Inter'    // body text

// Layout
$container-max: 1120px
$container-pad: clamp(1.5rem, 5vw, 3rem)
// Note: site-header overrides container max-width to 1540px

// Breakpoints
$bp-sm:  480px
$bp-md:  768px
$bp-lg:  1024px
```

---

## Copy Conventions

- **No em dashes** in any visible copy. Use a period to split into two sentences, or a comma where the clause runs on naturally.
- Write in second person, direct, plainspoken tone. No jargon.

---

## Button System

Two variants:
- `btn--primary`: filled dark button (accent color background, white text)
- `btn--outline`: outlined button

**Context rule:** Dark sections (`service-detail--dark`) override both button styles — `btn--outline` renders white on dark backgrounds, `btn--primary` inverts to white fill with dark text. These overrides live in `.service-detail--dark { .btn--outline { ... } .btn--primary { ... } }`.

---

## Services (Current State)

Three active services, one temporarily hidden:

| # | Service | Section ID | Status |
|---|---------|-----------|--------|
| 01 | Web Design | `#web-design` | Active |
| 02 | Website Development | `#wordpress` | Active |
| 03 | SEO & Online Marketing | `#seo` | Active |
| 04 | AI Automations & Integrations | `#ai-automations` | **Hidden** |

The AI Automations service is commented out in both `index.html` and `services.html` with the comment `<!-- AI Automations card temporarily hidden` / `<!-- AI Automations service temporarily hidden`. Search for those strings to restore it. The service card grid in the homepage SCSS is currently set to 3 columns (`repeat(3, 1fr)`) — update to 4 when re-enabling.

**Services page color pattern:** dark → light → dark (sections 01, 02, 03).

---

## Header

- `site-header` container: `max-width: 1540px` (wider than the default 1120px container)
- Header padding: `1.75rem 0`
- Phone button (`btn--primary`) is hidden below 600px
- Hamburger toggle: `position: relative` by default; switches to `position: fixed` when `.is-active` (menu open)
- Close button position when active: `top: 1.75rem; right: calc(#{$container-pad} + max(0px, (100vw - 1540px) / 2))` — the calc keeps it aligned with the header container at any viewport width
- Site logo uses `line-height: 1` to prevent the tall font from stretching the flex container

---

## Footer

Two-column layout:
- Left: brand name (`site-footer__name`) + copyright/location (`site-footer__copy`)
- Right: nav links + LinkedIn (`site-footer__nav`)

Breaks to centered single-column at `$bp-md` (768px).

---

## Back-to-Top Button

- Desktop: `bottom: 2.3rem` — vertically centered in the footer
- Mobile (`max-width: $bp-md`): `bottom: 11rem` — sits above the stacked mobile footer
- `contact-cta` section has `padding-bottom: 10rem` on mobile to prevent overlap

---

## Page Background Gradient

A radial gradient is applied to `body` via `background-image`. It is:
- `background-attachment: scroll` (page-relative, scrolls away as user scrolls down)
- Disabled on mobile (`max-width: $bp-md`)
- The `img/page-bg.webp` texture is currently commented out in SCSS — do not remove it

---

## Git Workflow

- **Commit directly to `main`** — no PRs, this is a solo project
- **Push only when Sean asks** — pushing to `main` triggers the GitHub Actions deploy, so a push goes live in production within seconds. Preview locally with `python3 serve.py` before pushing.
- Always compile SCSS before committing CSS changes
- Commit `scss/styles.scss` and `css/styles.css` together

**Commit message format:**
```
Short imperative summary (50 chars or less)

Optional body explaining what and why, not how.
Wrap at 72 chars.
```

Examples from this project:
- `Rename WordPress Development to Website Development`
- `Fix service card grid to 3 columns`
- `Make buttons visible on dark service sections`
