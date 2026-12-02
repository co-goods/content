---
template: person
template_version: 2.0.0
collection: people
discord: ""
slug: ""
name: ""
roles: []
institution: ""
bio: ""
expertise: []
email: ""
website: ""
github: ""
orcid: ""
aliases: []
key_publications: []
tags: []
sources_by_author: []
status: published
relevance: ""
created: "{{date}}"
updated: "{{date}}"
---

# {{name}}

## Bio
Brief biography and background.

## Notes
Additional notes.

<!--
Person schema (template: person, v2.0.0).

Required:
- File location: `people/<slug>.md` (flat)
- `slug`: `firstname-lastname` (e.g. `f-xavier-olleros`, `pontus-karlsson`)
- `name`: display name
- `roles`: a list. `team-member` (works on Co-Goods: research, writing, review
  or other contributions) and `author` (has works in the library). A person can
  have both. Add a role when a real case needs it, not before
- `bio`: brief biography

Optional (add when relevant):
- `institution`: free-text employer / academic institution
- `expertise`, `aliases`, `key_publications`, `tags`, `sources_by_author[]`
- `account-status`: for the future Clerk/Supabase "claim profile" integration
- `relevance_to_project`

Person profiles aggregate the ways someone shows up across the repo. What a
person did on a given record (`authors:`, `contributors:`, `added-by:`) is
expressed on that record. `roles` on the profile says in what capacity the
person appears overall.

Changed in v2.0.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `discord` (optional): the URL of the Discord message this record came from.
- `roles` replaces `affiliation` (a breaking change, hence v2.0.0).
-->
