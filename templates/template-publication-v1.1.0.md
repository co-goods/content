---
template: publication
template_version: 1.1.0
collection: publications
discord: ""
slug: ""
name: ""
publication_type: ""
publisher: ""
url: ""
founded: ""
description: ""
contributors: []
status: published
created: "{{date}}"
updated: "{{date}}"
---

# {{name}}

## About
Brief description of the publication - what it covers, editorial focus, audience.

## Notes
Additional notes.

<!--
Publication schema (template: publication, v1.1.0).

Required:
- File location: `resources/library/publications/<slug>.md`
- `slug`: bare kebab-case (e.g. `nature`, `the-atlantic`, `the-knowledge-project`); matches filename
- `name`: display form
- `publication_type`: free-text - `journal | magazine | newspaper | podcast-channel | newsletter | blog | …`

Optional (add when relevant):
- `publisher`: slug of an organisation in `organizations/` (or of a person in `people/`)
- `url`, `founded` (year), `description`
- `status`: `unpublished | published | archived`

Publications are the channels that carry individual papers, articles,
episodes, and so on. Items reference their publication by slug
(`publication: nature`). The publication's own page aggregates everything
published under it.

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `discord` (optional): the URL of the Discord message this record came from.
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
-->
