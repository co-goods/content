---
template: organization
template_version: 0.2.0
collection: organizations
slug: ""
name: ""
aliases: []
roles: []
website: ""
founded: ""
location: ""
people: []
description: ""
relevance: ""
discord: ""
status: published
added-by: ""
added: "{{date}}"
created: "{{date}}"
updated: "{{date}}"
---

# {{name}}

## About
What the organisation is and does.

## Notes
Anything worth recording: imprints, former names, where to find more.

<!--
Organisation schema (template: organization, v0.2.0).

An organisation is an actor that is not a person: a lab, a network, a company,
a university, a publisher. Same shape as a person record.

Required:
- File location: `organizations/<slug>.md` (flat)
- `slug`: bare kebab-case (e.g. `cambridge-university-press`); matches filename
- `name`: display form
- `description`: one sentence on what it is

Optional (add when relevant):
- `aliases`: other names and abbreviations
- `roles`: what the organisation does in this library. Today the only value in
  use is `publisher`; add a role when a record needs it, not before
- `website`, `founded` (year), `location`
- `people`: slugs in `people/` of persons tied to it
- `relevance`: one or two sentences on why it is here, 40 words at most
- `discord`: the URL of the request this record came from
- `added-by` (a people slug), `added`
- `status`: `unpublished | published | archived`

A library item names its publisher by slug (`publisher: cambridge-university-press`).
The slug resolves against `organizations/` first, then `people/`, since a person
can publish too. The relationship lives on the item; the organisation's page
lists what points at it.

Changed in v0.2.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
-->
