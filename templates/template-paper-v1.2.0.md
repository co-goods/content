---
template: paper
template_version: 1.2.0
collection: papers
discord: ""
slug: ""
serial: ""
title: ""
authors: []
contributors: []
year: ""
publication: ""
volume: ""
issue: ""
doi: ""
url: ""
work_license: ""
language: ""
peer_reviewed: false
open_access: false
summary: ""
key_points: []
methodology: ""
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
Brief overview of the paper and its main findings.

## Quotes & citations
> "Important quote."
>
> - Author Name, Section X

## Notes
Additional notes, thoughts, or questions.

<!--
Paper schema (template: paper, v1.2.0).

A `paper` is published in a journal or in proceedings. A document an organisation
issued itself (a report, white paper, working paper, guidelines) uses the `report`
template.

Required:
- File location: `resources/library/papers/<slug>.md`
- `slug`: bare kebab-case, `<author>-<2-3 headline words>-<year>` (e.g. `smith-network-coordination-2022`); matches filename. `<author>` is the first author's last name, or the organisation's own slug spelled out, never abbreviated, when an organisation is the author
- `serial`: `l-#####` - every paper in the repo gets one; register in `resources/library/INDEX.md`. Example/placeholder papers use `x-#####`.
- `authors`: bare slugs of people in `people/`, or of organisations in `organizations/` when the work itself credits an organisation as its author (see `docs/schemas/library-entry.md`, "Authors")
- `year`: publication year
- `is-cited`: true if any research-side content cites this
- `is-featured`: true if surfaced on the public library page
- `added-by`: bare people slug - who curated this entry

Optional (add when relevant):
- `publication`: slug of journal/channel in `resources/library/publications/`
- `volume`, `issue`, `doi`, `url`, `language`
- `peer_reviewed`, `open_access` (booleans)
- `summary`: one-or-two-sentence summary
- `key_points`, `methodology`, `relevance_to_project`, `tags`

Changed in v1.2.0:
- `authors` may name an organisation as well as a person. The author is whoever the work itself credits; partners, funders and advisory boards are not authors.
- The slug's author part is the organisation's own slug, spelled out, when an organisation is the author.

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
-->
