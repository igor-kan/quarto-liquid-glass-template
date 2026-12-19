# Quarto Glass — Liquid Glass Quarto Website Template

A **Liquid Glass** Quarto website template featuring frosted translucent glass panes, specular inner rim highlights, serene ambient mesh depth in light and dark modes, and zero-touch GitHub Pages CI/CD.

- **Live Demo:** [https://igor-kan.github.io/quarto-liquid-glass-template](https://igor-kan.github.io/quarto-liquid-glass-template)
- **Repository:** [https://github.com/igor-kan/quarto-liquid-glass-template](https://github.com/igor-kan/quarto-liquid-glass-template)
- **Companion Minimalist Notion Edition:** [https://github.com/igor-kan/quarto-website-template](https://github.com/igor-kan/quarto-website-template)

---

## Highlights

### Liquid Glass Visual System & Settings
- **28 Curated Backgrounds** (switchable live via the navbar **Appearance Settings** button or `,`, or set as site default via `assets/head.html` / `--bg`):
  - **Minimalist & Vector (4)**: **Aurora**, **Silk Dunes**, **Contours**, and **Studio**.
  - **Sky & Horizons (8)**: **Pastel Horizon**, **Cloud Sea**, **Ember Horizon**, **Cirrus Blue**, **Rose Dusk**, **Cumulus Glow**, **Mint Clouds**, and **Crescent Sky** (Unsplash photography).
  - **Mountains & Mist (8)**: **Monochrome Mist**, **Alpine Clouds**, **Cobalt Ridge**, **Azure Ridges**, **Cloud Summit**, **Obsidian Peak**, **Mist Island**, and **Veiled Summit** (Unsplash photography).
  - **Coast, City & Fine Art (8)**: **Sunrise Coast**, **Misty Lake** (CC BY 2.0), **Starry Peaks**, **Glass Towers**, plus **Water Lilies** (Monet), **The Great Wave** (Hokusai), **Almond Blossom** (Van Gogh), and **The Starry Night** (Van Gogh).
- **3 Glass Intensity Levels**: Switch between **Subtle**, **Balanced**, and **Crystal** blur/translucency live in Appearance Settings.
- **Liquid Glass Dropdowns & Overlays**: Frosted translucent `.dropdown-menu` (navbar & `</> Code` menus), progressive Liquid Glass `Order By` listbox dropdown, frosted search overlay modal, Tippy hover citation popovers, and floating back-to-top glass pill.
- **Accessible by Default**: High-contrast ink tokens, `@supports not (backdrop-filter: blur(1px))` fallback, `@media (prefers-reduced-transparency: reduce)` solid surface mode, `@media (prefers-reduced-motion: reduce)` safety, and a clean print stylesheet (`@media print`).

### Reading, Navigation & Developer Workflow
- **Smooth Page Transitions**: Cross-document `@view-transition { navigation: auto; }` with `<link rel="expect" href="#quarto-header" blocking="render">`.
- **Keyboard Shortcuts**: `/` or `Ctrl/Cmd + K` (search), `t` (light/dark toggle), `,` (Appearance & background settings), `g h` / `g p` / `g g` / `g a` (quick jump), `?` (shortcuts `<dialog>`).
- **Academic & Technical Publishing**: BibTeX bibliography (`references.bib`) with hover citations, MathJax overflow safety, `lightbox: true` zoom, Mermaid diagrams, and RSS feed (`posts/index.xml`).
- **Multi-Preset Scaffolding & QA**: `scripts/init_site.py --preset {blog,course,docs}`, `scripts/new_post.py`, `scripts/audit_site.py`, `tests/test_scripts.py`, `Makefile`, and zero-touch GitHub Actions (`publish.yml` auto-initializes `gh-pages` on fresh clones).

---

## Quick Start

### 1. Clone This Repository

```bash
git clone https://github.com/igor-kan/quarto-liquid-glass-template.git my-site
cd my-site
rm -rf .git && git init -b main
```

### 2. Customize Site Metadata & Preset

```bash
python3 scripts/init_site.py \
  --title "My Site" \
  --subtitle "Essays, notes, and computational writing." \
  --author "Your Name" \
  --github-user "your-username" \
  --repo "my-site" \
  --preset blog \
  --clean-demo
```

> Use `--preset course` for university course hubs or `--preset docs` for technical documentation sites.

### 3. Preview, Verify & Deploy

```bash
python3 scripts/new_post.py "First Article" --categories "Notes,Design" --draft
make preview   # Live Quarto preview
make check     # Run unit tests + full render + link/HTML/RSS audit
```

Push to `main` and enable GitHub Pages on branch `gh-pages` (`/ root`) — `.github/workflows/publish.yml` renders and deploys automatically.

---

## License

MIT © 2026 Igor Kan. Public-domain museum artworks sourced via Wikimedia Commons (Art Institute of Chicago / Google Art Project / Library of Congress); landscape and architectural photography sourced under Unsplash License and Creative Commons CC BY 2.0.
