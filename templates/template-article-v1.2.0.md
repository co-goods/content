---
template: article
template_version: 1.2.0
collection: articles
discord: ""
slug: ""
serial: ""
title: ""
authors: []
contributors: []
year: ""
publication: ""
issue: ""
url: ""
work_license: ""
language: ""
open_access: false
summary: ""
key_points: []
relevance: ""
is-cited: false
is-featured: false
status: published
added-by: ""
added: "{{date}}"
tags: []
created: "{{date}}"
updated: "{{date}}"
---

# {{title}}

## Overview
Brief overview of the article and its main argument.

## Quotes & citations
> "Important quote."
>
> - Author Name

## Notes
Additional notes, thoughts, or questions.

<!--
Article schema (template: article, v1.2.0).

An `article` catalogues a non-academic article - a magazine piece, an online or
blog article, an essay published elsewhere. Academic papers use the `paper`
type; books use `book`. We **link out** to the source - we never host it.

Required:
- File location: `resources/library/articles/<slug>.md`
- `slug`: bare kebab-case, `<author>-<2-3 headline words>-<year>` (e.g. `kelly-new-rules-new-economy-1997`); matches filename. `<author>` is the first author's last name, or the organisation's own slug spelled out, never abbreviated, when an organisation is the author
- `serial`: `l-#####` - every article in the repo gets one; register in `resources/library/INDEX.md`. Example/placeholder articles use `x-#####`.
- `authors`: bare slugs of people in `people/`, or of organisations in `organizations/` when the work itself credits an organisation as its author (see `docs/schemas/library-entry.md`, "Authors")
- `year`: publication year
- `url`: where the article lives (we link, never host)
- `is-cited`: true if any research-side content cites this
- `is-featured`: true if surfaced on the public library page
- `added-by`: bare people slug - who curated this entry

Optional (add when relevant):
- `publication`: the magazine / site / outlet it appeared in (freetext, e.g. `Permaculture Magazine`)
- `issue`: issue or edition (e.g. `68`)
- `work_license`: SPDX identifier of the article's own license (the described work's license)
- `language`, `open_access`
- `summary`, `key_points`, `relevance_to_project`, `tags`
- `discord`: optional discussion-thread URL for this entry

Changed in v1.2.0:
- `authors` may name an organisation as well as a person. The author is whoever the work itself credits; partners, funders and advisory boards are not authors.
- The slug's author part is the organisation's own slug, spelled out, when an organisation is the author.

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
-->
