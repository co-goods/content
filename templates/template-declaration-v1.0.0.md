---
template: declaration
template_version: 1.0.0
collection: declarations
discord: ""
slug: ""
serial: ""
title: ""
authors: []
contributors: []
year: ""
issued: ""
publisher: ""
identifiers: []
url: ""
work_license: ""
language: ""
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
Brief overview of the declaration: who issued it, when, and what position it takes.

## Quotes & citations
> "Important quote."
>
> - Author Name, section or paragraph

## Notes
Additional notes, thoughts, or questions. If an organisation or a group is the
author and the text names its drafters, name them here.

<!--
Declaration schema (template: declaration, v1.0.0).

A `declaration` catalogues a text that declares a position: a manifesto, a
declaration, a charter, an open letter. A document an organisation issued to report
findings uses the `report` template; a work published in a journal or in proceedings
uses `paper`; a magazine or web piece uses `article`; a normative document kept by a
steward uses `standard`. We **link out** to the source - we never host it.

This template is for declarations by others. Our own manifesto is a work, in
`resources/works/` (template `works`); it is listed in the library as a declaration,
and no library record is written for it.

This is a starting form. It was written before the first declaration by others was
added, and is revised when one shows what the shape needs.

Required:
- File location: `resources/library/declarations/<slug>.md`
- `slug`: bare kebab-case, `<author>-<2-3 headline words>-<year>`; matches filename. `<author>` is the first author's last name, or the organisation's own slug spelled out, never abbreviated, when an organisation is the author (e.g. `example-network-repair-charter-2021`)
- `serial`: `l-#####` - every declaration in the repo gets one; register in `resources/library/INDEX.md`. Example/placeholder declarations use `x-#####`.
- `authors`: bare slugs of people in `people/`, or of organisations in `organizations/` when the text itself credits an organisation as its author. The author is whoever the text credits as having issued it; signatories and endorsers are not authors
- `year`: the year the declaration was issued
- `url`: where the declaration lives (we link, never host)
- `is-cited`: true if any research-side content cites this
- `is-featured`: true if surfaced on the public library page
- `added-by`: bare people slug - who curated this entry

Optional (add when relevant):
- `issued`: the full date the declaration was issued, `YYYY-MM-DD`, when it is known. Declarations are often cited by their day. `year` is still filled in
- `publisher`: slug of the organisation in `organizations/` that issued or published the text (role `publisher`), when there is one
- `identifiers`: a list of pairs, one per identifier the text has. Leave it empty when it has none. See `docs/schemas/library-entry.md`, "Identifiers"
- `work_license`: SPDX identifier of the declaration's own license (the described work's license)
- `language`
- `summary`: one-or-two-sentence summary
- `key_points`, `relevance`, `tags`
- `contributors`: people slugs of others who worked on this record (not on the declaration)
- `discord`: optional discussion-thread URL for this entry
- `status`: `unpublished | published | archived`

Not in this version: `signatories`. It is added when a declaration is catalogued whose
signatories matter to how it is read.
-->
