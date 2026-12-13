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
- `content/research/<slug>/index.md`: one folder per paper; folder name is
  the permanent URL slug (`permalinks: /research/:contentbasename/`).
- Fields: `title`, `date`, `weight`, `authors`, `publication_types`,
  `in_print` + `journal` (+ `volume`, `issue`, `pages`) for published work
  (`published` is a reserved Hugo date field, so it is not used),
  `publication` (venue, Markdown), `status`, `abstract`, `links`, `tags`
  (used only for See Also scoring), optional `related_*`, `see_also`.
- `data/cv.yaml`: appointments, education, talks, teaching, service, referee
  list, awards (CV and Teaching pages).
- `data/coauthors.json`: links on co-author names, keyed by exact author string.

## Pages (owner's requested structure: Home, Research, Teaching, CV)
- Home (`layouts/index.html`): after karstenmueller.com/index.html: square photo,
  name, bold title with institution, one-sentence research focus
  (`content/_index.md`), Contact and Profiles blocks (no phone, by request).
- Research (`layouts/research/list.html`): organized after
  karstenmueller.com/research.html at the owner's request. Section TOC,
  "Working Papers" then "Publications", descending numbering, co-authors as
  "with ...", status pill, Abstract/BibTeX toggles (`partials/bibtex.html`),
  SSRN and publisher links. Each title opens the paper's own page.
- Paper page (`layouts/research/single.html`): breadcrumbs, abstract, link
  buttons, automatic See Also (`partials/related_finder.html`), Scholar tags.
- CV (`layouts/cv/list.html`), Teaching, 404.
- Look: Libre Franklin (self-hosted in `static/fonts/`, OFL), near-white page
  (#fcfcfb), muted NUS navy accent, NUS orange only for thin active states.

## Rules kept
- Subpath-safe URLs: `relURL` without a leading slash; `staticrel` shortcode
  for content; `links.url` never begins with `/`.
- One look for every visitor (no dark mode); palette tokens in `custom.css`
  (`--color-*`): soft off-white page, muted NUS navy
  accent, NUS orange only as thin active-state rules.
- `params.mysite.credit` (false, per the owner's form) gates the footer
  credit; `params.mysite.discovery` (true) gates the generator meta tag and
  the homepage `Person` JSON-LD.
- Publication pages emit Google Scholar `citation_*` tags and
  `ScholarlyArticle` JSON-LD (`layouts/partials/scholar_meta.html`).
- `layouts/robots.txt` allows all crawlers and points at the sitemap and
  `static/llms.txt`.
- No process notes in visible copy; flags go in HTML comments.
