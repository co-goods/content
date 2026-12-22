---
template: book
template_version: 1.1.0
collection: books
discord: ""
slug: ""
serial: ""
title: ""
authors: []
contributors: []
year: ""
publisher: ""
isbn: ""
language: ""
url: ""
work_license: ""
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
Brief overview of the book and its main arguments or findings.

## Quotes & citations
> "Important quote."
>
> - Author Name, Page X

## Notes
Additional notes, thoughts, or questions.

<!--
Book schema (template: book, v1.1.0).

Required:
- File location: `resources/library/books/<slug>.md`
- `slug`: bare kebab-case, `<lastname>-<2-3 headline words>` (e.g. `olleros-antirival-goods`); matches filename
- `serial`: `l-#####` - every book in the repo gets one; register in `resources/library/INDEX.md`. Example/placeholder books use `x-#####`.
- `authors`: bare people slugs, e.g. `[f-xavier-olleros]`
- `year`: publication year
- `is-cited`: true if any research-side content cites this
- `is-featured`: true if surfaced on the public library page
- `added-by`: bare people slug - who curated this entry

Optional (add when relevant):
- `publisher`: slug of an organisation in `organizations/` (or of a person in `people/`)
- `isbn`, `language`, `url`
- `summary`: one-or-two-sentence summary
- `key_points`, `methodology`, `relevance_to_project`, `tags`

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
-->
