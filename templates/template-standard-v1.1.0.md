---
template: standard
template_version: 1.1.0
collection: standards
discord: ""
slug: ""
serial: ""
title: ""
steward: ""
version: ""
year: ""
url: ""
work_license: ""
summary: ""
key_points: []
relevance: ""
is-cited: false
is-featured: false
contributors: []
status: published
added-by: ""
added: "{{date}}"
tags: []
created: "{{date}}"
updated: "{{date}}"
---

# {{title}}

## Overview
Brief overview of the standard or specification - what it defines and who it's for.

## Notes
Additional notes, thoughts, or questions.

<!--
Standard schema (template: standard, v1.1.0).

A `standard` catalogues a public standard or specification (e.g. SPDX). We
**link out** to the canonical source - we never host the standard's text.

Required:
- File location: `resources/library/standards/<slug>.md`
- `slug`: bare kebab-case, the standard's common short name (e.g. `spdx`); matches filename
- `serial`: `l-#####` - every standard in the repo gets one; register in `resources/library/INDEX.md`. Example/placeholder records use `x-#####`.
- `steward`: the body that maintains the standard, as freetext (e.g. `Linux Foundation`). Not a `publishers/` slug - standards bodies aren't publishers.
- `url`: the canonical home of the standard (we link, never host)
- `is-cited`: true if any research-side content cites this
- `is-featured`: true if surfaced on the public library page
- `added-by`: bare people slug - who curated this entry

Optional (add when relevant):
- `version`: the standard's own version (e.g. `SPDX License List 3.x`) - distinct from `template_version`
- `year`: year of the catalogued version / first publication
- `work_license`: SPDX identifier of the standard's own license (the described work's license - see the library three-layer in docs/licensing/licensing.md)
- `summary`: one-or-two-sentence summary
- `key_points`, `relevance_to_project`, `tags`

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `discord` (optional): the URL of the Discord message this record came from.
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
-->
