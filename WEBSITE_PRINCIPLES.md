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
- **GitHub Pages project site** served at the custom domain `https://hansol-jang.com/` (set in the repo's Pages settings; DNS at Squarespace: apex A records to GitHub Pages IPs, www CNAME to hnsl-jang.github.io). baseURL matches it.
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
  list, awards. Only the Teaching page reads it now (courses); the rest is
  kept as structured CV data.
- `data/coauthors.json`: links on co-author names, keyed by exact author string.

## Pages (owner's requested structure: Home, Research, Teaching)
- No footer anywhere, by request. Tabs: Home, Research, Teaching. The CV tab
  (a direct link to the PDF) is hidden for now: its menu entry is commented
  out in `hugo.yaml` and the PDF sits unpublished in `hidden/cv.pdf`.
- Home (`layouts/index.html`): after karstenmueller.com/index.html: square photo,
  colour photo, name with a short NUS
  Orange rule, title / school / university on three lines, one-sentence
  research focus (`content/_index.md`), then a hairline, email, office
  address and pill links to NUS profile, Google Scholar, LinkedIn (no phone,
  no CV link, by request).
- Research (`layouts/research/list.html`): organized after
  karstenmueller.com/research.html at the owner's request. Section TOC,
  "Working Papers" then "Publications", descending numbering, co-authors as
  "with ...", no status labels (removed at the owner's request; `status`
  and the venue of a working paper stay in front matter but are not shown), Abstract toggle (BibTeX removed at the owner's request),
  SSRN and publisher links. A title links to the paper's own page only when the paper has an SSRN link
  (owner request); other titles are plain text.
- Paper page (`layouts/research/single.html`): breadcrumbs, abstract, link
  buttons, automatic See Also (`partials/related_finder.html`), Scholar tags.
- Teaching, 404.
- Look: Libre Franklin (self-hosted in `static/fonts/`, OFL), near-white page
  (#fcfcfb), NUS Blue #003D7C accent (links, title, 3px strip atop the nav),
  NUS Orange #EF7C00 only for thin rules (name underline, active nav tab).

- Hidden papers: front matter `build: {list: never, render: never}` keeps a
  paper out of every output (currently four without SSRN links).
- `note: "Draft Completed"` (owner request) replaces the Abstract and SSRN
  links for listed papers not yet online; these use `list: local`,
  `render: never`, so they have no page of their own.

## Rules kept
- Subpath-safe URLs: `relURL` without a leading slash; `staticrel` shortcode
  for content; `links.url` never begins with `/`.
- One look for every visitor (no dark mode); palette tokens in `custom.css`
  (`--color-*`): near-white page, NUS Blue accent, NUS Orange only as thin
  rules (orange text would fail contrast on white).
- `params.mysite.credit` (false, per the owner's form) is kept but has no
  effect, since the site has no footer; `params.mysite.discovery` (true) gates the generator meta tag and
  the homepage `Person` JSON-LD.
- Publication pages emit Google Scholar `citation_*` tags and
  `ScholarlyArticle` JSON-LD (`layouts/partials/scholar_meta.html`).
- `layouts/robots.txt` allows all crawlers and points at the sitemap and
  `static/llms.txt`.
- No process notes in visible copy; flags go in HTML comments.
