# Updating your website

Everything on the site is plain text you can edit directly on GitHub
(open a file, click the pencil icon, edit, then "Commit changes").
Every commit to `main` rebuilds and republishes the site automatically
within a couple of minutes. You never need to run anything yourself.

## Where things live

| To change...                         | Edit this file                                  |
|--------------------------------------|-------------------------------------------------|
| Homepage intro paragraph             | `content/_index.md`                             |
| Biography (Bio & C.V. page)          | `content/bio/_index.md`                         |
| Appointments, education, talks, service, referee list, awards, courses | `data/cv.yaml` |
| Name, title, email, phone, address   | `hugo.yaml` (under `params:`)                   |
| Research areas on the homepage       | `data/research_areas.json`                      |
| Co-author links on the People page   | `data/coauthors.json`                           |
| The downloadable C.V.                | replace `static/files/cv.pdf` (keep the name)   |
| Your photo                           | replace `static/images/hansol-jang.jpg`         |

## Add a paper

1. In `content/publication/`, create a new folder named with a short,
   permanent, lowercase slug, e.g. `content/publication/my-new-paper/`.
   The folder name becomes the web address; never rename it later.
2. Inside, create `index.md` by copying an existing paper's `index.md`
   and editing the fields:

```yaml
---
title: "My New Paper"
date: 2027-01-15
weight: 10                      # order among working papers (lower = higher)
authors: ["Hansol Jang", "Co Author"]
publication_types: ["report"]   # "journal_article" once it is published
publication: "*Journal of Accounting Research*"   # optional venue line
status: "Revise & Resubmit"     # optional; delete when published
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

**Research areas.** A paper appears under a homepage research area when
one of its `tags` matches that area's `tags` in `data/research_areas.json`
(currently `corporate taxation`, `individual taxation`,
`financial intermediaries`).

**See Also** links at the bottom of each paper are computed automatically
from shared title words, co-authors, and tags. To force a link, add
`related_papers: ["other-paper-folder-name"]`.

**PDFs.** Put a PDF in `static/files/` and link it as
`url: "files/my-paper.pdf"` (no leading slash).

## People page — please review

The People page lists every co-author found in your papers' `authors`
lists automatically. **The links were found by web search and may be wrong
or out of date.** Please check each one in `data/coauthors.json` and fix or
remove any entry that points to the wrong person. A name with no entry in
that file is shown without a link. Spell each name exactly as it appears in
the papers' `authors` lists.

## Change the footer credit or hidden marker

In `hugo.yaml`, `params.mysite.credit` (footer "Created using" line,
currently off) and `params.mysite.discovery` (invisible generator tag and
search-engine data, currently on).

## Preview locally (optional)

With Hugo installed (`brew install hugo`), run `hugo server` in this
folder and open http://localhost:1313/Academic-Website/.
Site search works only on the published site.
