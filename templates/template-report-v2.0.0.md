---
template: report
template_version: 2.0.0
collection: reports
discord: ""
slug: ""
serial: ""
title: ""
authors: []
contributors: []
year: ""
publisher: ""
identifiers: []
url: ""
work_license: ""
language: ""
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
Brief overview of the report and its main findings.

## Quotes & citations
> "Important quote."
>
> - Author Name, Page X

## Notes
Additional notes, thoughts, or questions. If an organisation is the author and the
report names a lead author or project team, name them here.

<!--
Report schema (template: report, v2.0.0).

A `report` catalogues a document an organisation issued itself: a report, a white
paper, a working paper, guidelines. A work published in a journal or in
proceedings uses the `paper` template; a magazine or web piece uses `article`; a
normative document kept by a steward uses `standard`. We **link out** to the
source - we never host it.

This template is for reports by others. Our own reports are works, in
`resources/works/` (template `works`).

Required:
- File location: `resources/library/reports/<slug>.md`
- `slug`: bare kebab-case, `<author>-<2-3 headline words>-<year>`; matches filename. `<author>` is the first author's last name, or the organisation's own slug spelled out, never abbreviated, when an organisation is the author (e.g. `example-institute-network-coordination-2022`)
- `serial`: `l-#####` - every report in the repo gets one; register in `resources/library/INDEX.md`. Example/placeholder reports use `x-#####`.
- `authors`: bare slugs of people in `people/`, or of organisations in `organizations/` when the report itself credits an organisation as its author. The author is whoever the report credits (its title page, or its own "how to cite" line); partners, funders and advisory boards are not authors
- `year`: publication year
- `publisher`: slug of the organisation in `organizations/` that issued the report (role `publisher`). It can be the same organisation as the author, or a different one
- `url`: where the report lives (we link, never host)
- `is-cited`: true if any research-side content cites this
- `is-featured`: true if surfaced on the public library page
- `added-by`: bare people slug - who curated this entry

Optional (add when relevant):
- `identifiers`: a list of pairs, one per identifier the report has. Leave it empty when it has none.

    identifiers:
      - type: doi
        value: "10.1234/abcd.5678"
      - type: publisher-reference
        value: "EI 2022/14"

  Known types: `doi`, `isbn`, `issn`, `arxiv`, `handle`, and `publisher-reference`
  (the issuing organisation's own number or designation, written as printed). See
  `docs/schemas/library-entry.md`, "Identifiers".
- `work_license`: SPDX identifier of the report's own license (the described work's license)
- `language`, `open_access`
- `summary`: one-or-two-sentence summary
- `key_points`, `methodology`, `relevance`, `tags`
- `contributors`: people slugs of others who worked on this record (not on the report)
- `discord`: optional discussion-thread URL for this entry
- `status`: `unpublished | published | archived`

About the version number: an earlier `report` template (v1, in `templates/_archive/`)
described our own reports, which are now works. The name returns here with a new
meaning, hence v2.0.0.
-->
