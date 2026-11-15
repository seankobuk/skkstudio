# Devin Project Rules — SKK Studio

See [AGENTS.md](../../AGENTS.md) at the project root for full shared conventions. These rules add Devin-specific notes and do not override AGENTS.md.

## Session start

- Read `AGENTS.md`, then `docs/ai-handoff.md` for the latest state and anything in progress.
- The repo lives on Sean's Mac at `~/Documents/skkstudio`. Work there through the local machine connection; Devin's VM has no clone.
- Check `git status` first and never discard uncommitted work you didn't make.

## SCSS

- Edit `scss/styles.scss` only, compile to `css/styles.css`, and commit both together.
- Compile with Dart Sass: `npx sass scss/styles.scss css/styles.css`. Don't use the Ruby `sass` on PATH (rbenv shim); its nested output format would rewrite the whole CSS file.

## Commands

- All reusable commands (compile, watch, preview, process checks, deploy) are listed in the Commands section of `AGENTS.md`. Whenever you use or introduce a command Sean may need again, add it there in the same change.

## Local preview

- Run `python3 serve.py` (port 8787). It emulates the `.htaccess` clean URLs, so `/about` and `/services` resolve. Plain `python3 -m http.server` and opening files from Finder both break the root-relative links.

## Links and URLs

- Link pages as `/`, `/about`, `/services`. `.htaccess` maps them to the `.html` files and 301-redirects `*.html` to the clean URL. A new page only needs a matching `name.html` at the repo root.
- Canonical URLs and JSON-LD use the clean form (`https://skkstudio.com/about`).

## Copy

- No em dashes, no stock AI phrasing ("driving force", "full arc", "rare combination of..."). Plain, specific sentences.

## Git and deploy

- Pushing to `main` deploys immediately over FTPS. Never commit-and-push without Sean explicitly saying to push or deploy.
- Anything not listed in the `exclude` block of `.github/workflows/deploy.yml` (and `.cpanel.yml`) is uploaded to the public site. Add internal-only files there before they ship.

## Handoff

- When Sean switches tools, update `docs/ai-handoff.md` with what changed, decisions, and what's still in progress.
