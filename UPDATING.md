# Updating your website

Everything on the site is plain text you can edit directly on GitHub
(open a file, click the pencil icon, edit, then "Commit changes").
Every commit to `main` rebuilds and republishes the site automatically
within a couple of minutes. You never need to run anything yourself.

## Where things live

| To change...                         | Edit this file                                  |
|--------------------------------------|-------------------------------------------------|
| Homepage research-focus sentence     | `content/_index.md`                             |
| Appointments, education, talks, service, referee list, awards, courses | `data/cv.yaml` |
| Name, title, email, address, NUS / Google Scholar / LinkedIn links | `hugo.yaml` (under `params:`) |
| Links on co-author names (Research page) | `data/coauthors.json`                       |
| The C.V. (CV tab hidden for now)     | `hidden/cv.pdf`, not published; see "CV tab" below |
| Your photo                           | replace `static/images/hansol-jang.jpg`         |

## Add a paper

1. In `content/research/`, create a new folder named with a short,
   permanent, lowercase slug, e.g. `content/research/my-new-paper/`.
   The folder name becomes the web address; never rename it later.
2. Inside, create `index.md` by copying an existing paper's `index.md`
   and editing the fields:

```yaml
---
title: "My New Paper"
date: 2027-01-15
weight: 10                      # order among working papers (lower = listed first)
authors: ["Hansol Jang", "Co Author"]
publication_types: ["report"]   # "journal_article" once it is published
publication: "*Journal of Accounting Research*"   # venue; shown only once in_print is true
status: "Revise & Resubmit"     # for your records only; not shown on the site
abstract: "One paragraph."
links:
  - name: "SSRN"
    url: "https://papers.ssrn.com/sol3/papers.cfm?abstract_id=..."
tags: ["corporate taxation"]    # matches a research area's tags
---
```

3. When a paper is published, change `publication_types` to
   `["journal_article"]`, add `in_print: true` and `journal: "Journal Name"`,
   set `date:` to the publication date, delete `status:`, and add a
   `Publisher's Version` link pointing at `https://doi.org/...`.

**Research page.** Papers are listed in two groups, Working Papers
(ordered by `weight`) and Publications (newest first), and numbered
automatically. Working papers show no status or journal; the venue appears
only for published papers (`in_print: true`).
`volume`, `issue` and `pages` (published papers) feed the Google Scholar citation tags on the paper page.

**See Also** links at the bottom of each paper are computed automatically
from shared title words, co-authors, and tags. To force a link, add
`related_papers: ["other-paper-folder-name"]`.

**PDFs.** Put a PDF in `static/files/` and link it as
`url: "files/my-paper.pdf"` (no leading slash).

## Co-author links — please review

Co-author names on the Research page link to their pages. **The links were found by web search and may be wrong
or out of date.** Please check each one in `data/coauthors.json` and fix or
remove any entry that points to the wrong person. A name with no entry in
that file is shown without a link (currently Jinrui Chu and Xiaoyu Xue). Spell each name exactly as it appears in
the papers' `authors` lists.

## Change the hidden marker

The site has no footer, so `params.mysite.credit` does nothing. In
`hugo.yaml`, `params.mysite.discovery` (invisible generator tag and
search-engine data, currently on).

## CV tab (hidden for now)

The site currently has three tabs: Home, Research, Teaching. The CV PDF is
kept at `hidden/cv.pdf`, which is not published. To bring the tab back, put
your current CV at `static/files/cv.pdf` and remove the `# ` from the three
commented CV lines under `menus` in `hugo.yaml`.

## Hide or show a paper

Four papers without an SSRN link are hidden for now: their `index.md` starts
with a commented `build:` block (`list: never`, `render: never`), so they
appear nowhere on the site (not the Research list, paper pages, See Also,
search or sitemap). Delete those four lines to show a paper again; add them
to hide one. The file and abstract stay in the repository.

## Papers marked "Draft Completed"

A paper that is not online yet can be listed with a short note in place of the
Abstract and SSRN links: put `note: "Draft Completed"` and a `build:` block
with `list: local`, `render: never` in its `index.md` (see
`content/research/from-cayman-to-main-street/index.md`). Once it is on SSRN,
delete the `note:` line and the `build:` block, and add `links:`.

## Black-and-white photo

The photo shows in colour. For black and white, add
`filter: grayscale(1) contrast(1.06);` to the `.home-photo` rule in
`assets/css/custom.css`.

## Publishing (currently manual)

The site is not live yet. The publishing workflow
(`.github/workflows/deploy.yml`) runs only when started by hand: GitHub ->
Actions -> Deploy Hugo site to Pages -> Run workflow. To launch: make the
repository public, set Settings -> Pages -> Source to "GitHub Actions", run
the workflow, and optionally restore the `push` trigger (see the comment at
the top of the workflow file).

## Preview locally (optional)

With Hugo installed (`brew install hugo`), run `hugo server` in this
folder and open http://localhost:1313/.
Site search works only on the published site.
