---
# --- About the entry: the same fields, in this order, on every template ---
template: people
template_version: 0.0.1
slug: ""
title: ""
description: ""
status: published
stage: draft
editor: ""
contributors: []
created: "{{date}}"
updated: "{{date}}"
discord: ""
aliases: []
tags: []
topics: []
relevance: ""
image:
  source: ""
  description: ""
  credit: ""
  license: ""

# --- About the person ---
roles: []
domains: []
affiliations: []
known_for: []
contact: []
---

# {{title}}

## Bio

Who the person is and what they work on. It continues from the description and does not repeat it.

## Notes

Anything worth recording that is not biography: where to find more, how the name is written.

<!--
People template, version 0.0.1.

An entry in the `people` collection describes one person: someone whose work is in the library, someone who works on Co-Goods, or both.

File: `people/<slug>.md`. The slug is `firstname-lastname` (`f-xavier-olleros`, `pontus-karlsson`) and equals the file name.

The fields come in two parts. The first part is about the entry, and is the same on every template; `templates/common-fields.yaml` lists those fields, which are required, and the values each may take. The second part is about the person.

ABOUT THE ENTRY

Required:
- `template`: `people`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the person's name as it is shown.
- `description`: one sentence saying who the person is. Lists, cards and search show it. It does not say why the person matters to us; that is `relevance`.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come, not anything about the person. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `created`, `updated`: dates of the entry, not of anything in the person's life.

Optional:
- `contributors`: everyone else who has worked on the entry, each with one or more roles, and past editors. The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [writer]
        - contributor: pontus-karlsson
          roles: [reviewer]

  Roles: `requester`, `writer`, `editor` (a past editor), `reviewer`, `translator`. A contributor is the slug of a person or an organisation that has an entry. A requester is named only with their consent.
- `discord`: the address of the Discord message that requested the entry.
- `aliases`: other names or spellings the person goes by.
- `tags`: glossary slugs the person's work touches on. `topics`: glossary slugs it is about.
- `relevance`: one or two sentences, 40 words at most, on why the person is here.
- `image`: a portrait. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE PERSON

- `roles`: the person's standing within Co-Goods, if they have one: `team-member`, `community-member`. Leave it empty for someone who is here only because their work is in the library.
- `domains`: the fields the person works in, from the list in `templates/common-fields.yaml`.

      domains:
        - policy-and-public-sector
        - communities-and-social-practice

- `affiliations`: organisations the person belongs to, where we have an entry for the organisation and the link matters. Otherwise say it in the description.

      affiliations:
        - organization: consumer-federation-of-america
          role: Director of Research
          since: 1983

  `until` gives the year an affiliation ended.
- `known_for`: what the person is known for, whether or not we hold it. An entry of ours by its slug, or plain text.

      known_for:
        - type: entry
          value: weber-success-of-open-source-2004
        - type: text
          value: Coining the term "antirival"

- `contact`: ways to reach or find the person.

      contact:
        - type: website
          value: https://example.org
        - type: orcid
          value: 0000-0000-0000-0000

  Types: `website`, `email`, `github`, `orcid`.

WHAT IS NOT WRITTEN HERE

- That the person is an author, or which of their works are in the library. The website shows that from the library entries that name them in `authors`.
- What the person contributed to which entry. That is on each entry, in `editor` and `contributors`.

THE BODY

`## Bio`, 60 to 200 words, and `## Notes`. Third person, present tense. No list of works by title: the library lists what we hold, and `known_for` what else matters.
-->
