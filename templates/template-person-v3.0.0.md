---
template: person
template_version: 3.0.0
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
Person schema (template: person, v3.0.0).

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
- `expertise`, `aliases`, `tags`
- `key_publications`: works by this person that are **not** in our library. Works that are in the library are not listed here: see below
- `account-status`: for the future Clerk/Supabase "claim profile" integration
- `relevance_to_project`

Person profiles aggregate the ways someone shows up across the repo. What a
person did on a given record (`authors:`, `contributors:`, `added-by:`) is
expressed on that record. `roles` on the profile says in what capacity the
person appears overall.

A person's works in the library are found from the library items themselves:
every book, paper, report or article that names this person in `authors:` (or
`publisher:`) is listed on the person's page. Nothing is kept on the person's
record, so adding a library item is one edit, not two.

Changed in v3.0.0:
- `sources_by_author` is removed (a breaking change, hence v3.0.0). The site
  lists a person's library works from the items that name them. Remove the field
  when a record moves to this version; a record still on v2.0.0 keeps working.

Changed in v2.0.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `discord` (optional): the URL of the Discord message this record came from.
- `roles` replaces `affiliation` (a breaking change, hence v2.0.0).
-->
