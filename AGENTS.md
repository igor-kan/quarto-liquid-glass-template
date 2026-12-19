# Repository Conventions for AI Agents

- **Design System**: Preserve the Liquid Glass light & dark aesthetic defined in `assets/theme-light.scss`, `assets/theme-dark.scss`, and `assets/styles.css` (always maintain high-contrast ink tokens, `@supports` backdrop fallbacks, and `prefers-reduced-transparency` overrides).
- **Homepage Rule**: Keep `index.qmd` clean and minimal — a hero banner and glass navigation cards with at most a single short sentence per card.
- **New Articles**: Scaffold posts via `python3 scripts/new_post.py "<Title>" --categories "..."` (add `--draft` for work-in-progress posts).
- **Drafts & Security**: Never commit unredacted credentials, passwords, or private keys to a public repository, even in `draft: true` files.
- **Verification**: Always run `make check` before pushing changes to run unit tests, full Quarto render, and the `scripts/audit_site.py` HTML/link/RSS auditor.
