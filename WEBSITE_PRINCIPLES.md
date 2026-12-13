# Website principles (for future maintenance, human or AI)

## Stack
- **Hugo (extended) with project-local layouts. No theme module.** The owner
  supplied a reference design (katalinatoth.github.io/katalinatoth), itself a
  plain Hugo site, so this site follows that approach instead of Hugo Blox:
  every template lives in `layouts/`, every style in `assets/css/custom.css`.
  No Go or Node toolchain is needed to build; Node is used only in CI for
  Pagefind.
- **Pagefind** builds the search index in CI after Hugo
  (`.github/workflows/deploy.yml`). The search modal
  (`layouts/partials/search-modal.html`) lazy-loads
  `pagefind/pagefind.js` via `relURL` on first open and falls back to a
  Google `site:` search if the index is missing (e.g., local preview).
- **GitHub Pages project site** at `https://hnsl-jang.github.io/Academic-Website/`.
  `baseURL` in `hugo.yaml` is the single source of the public URL; CI never
  overrides it.

## Content model
- `content/publication/<slug>/index.md`: one folder per paper; folder name
  is the permanent URL slug (`permalinks: /publication/:contentbasename/`).
- Fields: `title`, `date`, `weight`, `authors`, `publication_types`
  (`journal_article` | `report` | ...), `in_print` + `journal` for published
  work (note: `published` is a reserved Hugo date field, so it is not used),
  `publication` (venue line, Markdown allowed), `status`, `abstract`,
  `links` (`name`, `url`), `tags`, optional `related_*`, `see_also`.
- `data/cv.yaml`: appointments, education, talks, teaching, service,
  referee list, awards. Rendered by `layouts/bio/list.html` and
  `layouts/teaching/list.html`.
- `data/research_areas.json`: homepage accordions; a paper belongs to an area
  when one of its `tags` is in the area's `tags`.
- `data/coauthors.json`: People page links, keyed by exact author string.
  People are discovered automatically from `authors` fields (owner excluded).
  Presentation B (names-only list) because the owner listed no lab.

## Pages
- Home (`layouts/index.html`): hero (round photo left, name/title/affiliation,
  buttons), About (intro, distinct from the bio), research-area accordions
  (`#research-areas` with `scroll-margin-top`), contact line.
- Writings (`layouts/publication/list.html`): server-rendered dense citation
  rows; vanilla-JS tabs (`data-tab`), text search, research-area select, year
  checkboxes, sort, live count, BibTeX export of visible rows, hash sync
  (`#tab=...&q=...&area=...&years=...`; a bare `#working-papers` also works).
- Publication (`layouts/publication/single.html`): breadcrumbs, authors
  (linked via coauthors.json), venue/status, link buttons, abstract,
  automatic See Also (`layouts/partials/related_finder.html`).
- Bio & C.V., People, Teaching, Contact, 404.

## Rules kept
- Subpath-safe URLs: `relURL` without a leading slash; `staticrel` shortcode
  for content; `links.url` never begins with `/`.
- One look for every visitor (no dark mode); palette tokens in `custom.css`
  (`--color-*`): warm paper background from the reference, muted NUS navy
  accent, NUS orange only as thin active-state rules.
- `params.mysite.credit` (false, per the owner's form) gates the footer
  credit; `params.mysite.discovery` (true) gates the generator meta tag and
  the homepage `Person` JSON-LD.
- Publication pages emit Google Scholar `citation_*` tags and
  `ScholarlyArticle` JSON-LD (`layouts/partials/scholar_meta.html`).
- `layouts/robots.txt` allows all crawlers and points at the sitemap and
  `static/llms.txt`.
- No process notes in visible copy; flags go in HTML comments.
