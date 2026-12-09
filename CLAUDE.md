# n-c-taylor.github.io

Personal academic website for Nicholas C. Taylor (PhD candidate, Statistics, Baylor),
built with Quarto and hosted on GitHub Pages at https://n-c-taylor.github.io.

## Build and publish

- `quarto render` (full site) or `quarto render <file>.qmd`. Output goes to `docs/`
  (GitHub Pages serves `main` /docs); commit sources and re-rendered `docs/` together.
- The user commits and pushes via GitHub Desktop. Don't commit or push; when asked,
  give a commit summary + description and list new files that must be ticked.
- Python 3 with PIL (no numpy) and headless Firefox are available. No node/pip.

## Visual checks

- `cd docs && python3 -m http.server 8765`, then
  `firefox --headless --no-remote --profile <fresh dir> --window-size W,H --screenshot out.png http://localhost:8765/page.html`
  (fresh profile per run).
- Headless shots run before async JS (PDF.js CV, GitHub version fetch) and show no
  scrollbars: check those and sideways overflow in the browser pane.
- Light mode: copy `docs/` and inject `localStorage.setItem("quarto-color-scheme","alternate")` in `<head>`.

## Design

- Dark navy by default, white light theme via the toggle. Accent = logo royal blue
  `#1240A4` in light; `#7FA3F5` text / `#3A64CC` fills in dark. Subtle style: flat cards, border-color
  hover only, no glows, lifts, or gradients.
- Each theme is `[theme-base.scss, theme-<mode>.scss, styles.scss]` (dark listed first =
  default). `theme-base.scss`: fonts and shared Bootstrap vars. `theme-dark/light.scss`:
  colors and the CSS tokens (`--bg`, `--surface`,
  `--border`, `--text`, `--heading`, `--muted`, `--accent`, `--accent-rgb`,
  `--accent-fill`, `--accent-fill-text`, `--accent-tint`, `--btn-secondary[-hover]`).
- `styles.scss` (`scss:rules` only) holds all components and uses tokens only. It is
  compiled into the hashed bootstrap bundles, so browsers never serve a stale copy;
  don't move it back to a plain `css:` file (GitHub Pages caches those for 10 min). Components: `.btn-accent`, `.btn-ghost`, `.btn-sm`,
  `.pill`, `.pill-neutral`, `.pill-row`, hero, `.stat-strip`, `.news-list`, `.cv-entry`
  (+ `.entry-list`, `.timeline`), `.role-card`, publications (`.pub-filters`,
  `.citation-card`), `.software-card`, CV viewer.
- Fonts: Source Serif 4 (headings) + Source Sans 3 (body), Google Fonts.
- Navbar: all links right-aligned; CV link is the filled button via
  `.nav-link[href$="cv.html"]`. Site search is off.

## Pages and data

- `index.qmd`: hero (draws its own `<h1>`; title block hidden via `body-classes: home-page`),
  stat strip, About, Recent news (`news.yml` + `_news.ejs`, newest 5), Education timeline.
- `teaching.qmd`: Awards (`.entry-list`), Experience (`.role-card`).
- `publications-conferences.qmd` + `.yml` + `_citation.ejs`: All/Papers/Talks filter,
  thumbnails (`thumb`, `thumb-fit: contain` for logos), optional link buttons. Fields
  documented at the top of the YAML.
- `software.qmd` + `software.yml` + `_software.ejs`: `github:` makes the version pill read
  live from the repo's DESCRIPTION (`_includes/site-scripts.html`); `site:` adds the
  Documentation button (fastkcv: https://n-c-taylor.github.io/fastkcv/).
- `cv.qmd`: renders `files/cv.pdf` with PDF.js (cdnjs, pinned 3.11.174). Update the CV by
  replacing `files/cv.pdf`.

## EJS listing templates

Build one HTML string and print it with `<%= html %>` (in Quarto `<%=` is raw and `<%-`
escapes, the reverse of standard EJS) so Pandoc doesn't treat indentation as Markdown.
Escape every field with the template's `esc`.

## Logo and favicons

- Source: `images/source/nct-logo.jpeg` (not deployed). Derived with PIL: cropped,
  transparent `images/nct-logo.png` (light) and `images/nct-logo-dark.png` (white
  letters; navbar `logo: {light, dark}` in `_quarto.yml`),
  plus favicons on a white rounded tile: `images/icons/favicon-16/32.png`,
  `apple-touch-icon.png`, root `favicon.ico`. Regenerate all of them if the logo changes.

## Conventions

- Don't invent the user's content (research claims, teaching philosophy, quotes, dates):
  ask first.
- Prefer existing components and tokens over new one-off styles.

## Keep it lean

The site was debloated in Dec 2026; these rules keep it that way.

- Delete as you go: removing something from a page also removes its CSS, template
  code, YAML fields, scripts, and image files in the same change. Nothing unused stays.
- Add a section or page only when its real content exists. No commented-out stubs or
  empty pages; git history keeps old versions.
- Size features to the content that exists now (4 papers, 1 package), not to a future
  site. No machinery for hypothetical items.
- Each piece of information lives on one page; other pages link to it rather than repeat it.
- Before finishing a change, grep for classes, files, and fields it orphaned, and
  suggest `/simplify` after larger changes.
