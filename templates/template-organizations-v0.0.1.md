---
# --- About the entry: the same fields, in this order, on every template ---
template: organizations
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
relevance: ""
image:
  source: ""
  description: ""
  credit: ""
  license: ""

# --- About the organisation ---
roles: []
domains: []
founded: ""
location: ""
contact: []
---

# {{title}}

## About

What the organisation is and does. It continues from the description and does not repeat it.

## Notes

Anything worth recording: imprints, former names, where to find more.

<!--
Organizations template, version 0.0.1.

An entry in the `organizations` collection describes one organisation: a publisher, an author of a work, a lab, a network, a brand that takes part.

File: `organizations/<slug>.md`. The slug is the organisation's own name spelled out in kebab-case (`cambridge-university-press`), never an abbreviation.

The fields come in two parts. The first part is about the entry. The second part is about the organisation.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `organizations`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the organisation's name as it is shown.
- `description`: one sentence on what it is. Lists, cards and search show it. It does not say why it matters to us; that is `relevance`.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `aliases`: other names, former names, abbreviations.
- `relevance`: one or two sentences, 40 words at most, on why it is here.
- `image`: the organisation's logo. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE ORGANISATION

- `roles`: the organisation's standing within Co-Goods, if it has one: `team-member`, `community-member`. Leave it empty for one that is here only because of its works.
- `domains`: the fields it works in, from the list in `templates/common-fields.yaml`.
- `founded`: the year it was founded.
- `location`: where it is based.
- `contact`: ways to reach or find it.

      contact:
        - type: website
          value: https://example.org

  Types: `website`, `email`, `github`.

Not written here: that the organisation is a publisher or an author, or which works it published. The website shows that from the library entries that name it in `publisher` or `authors`. Nor who belongs to it: that comes from the `affiliations` on people's entries.

THE BODY

`## About`, 40 to 150 words, and `## Notes`. No library entries named in the body: the website lists them.
-->
