# CLAUDE.md — Claude Code Instructions

See [AGENTS.md](AGENTS.md) for all shared project conventions, design tokens, and git workflow.

---

## Claude-Specific Instructions

- After editing `scss/styles.scss`, always compile with `npx sass scss/styles.scss css/styles.css` and commit both files together.
- Do not use em dashes in any copy you write or edit on this site. See AGENTS.md for the rule.
- Do not push to remote unless the user explicitly asks to deploy or push.
- When adding a new service, remember to: (1) update the service card grid column count in SCSS, (2) add the service to the JSON-LD schema on both `index.html` and `services.html`, (3) update meta descriptions on both pages.
