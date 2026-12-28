---
# --- About the entry: the same fields, in this order, on every template ---
template: standards
template_version: 0.0.1
slug: ""
title: ""
description: ""
status: published
stage: draft
is_featured: false
editor: ""
contributors: []
created: "{{date}}"
updated: "{{date}}"
discord: ""
tags: []
topics: []
relevance: ""
image:
  source: ""
  description: ""
  credit: ""
  license: ""
serial: ""

# --- About the standard ---
steward: ""
standard_version: ""
year: ""
url: ""
work_license: ""
key_points: []
---

# {{title}}

## Overview

What the standard defines and who it is for. It continues from the description and does not repeat it.

## Notes

Anything worth recording.

<!--
Standards template, version 0.0.1.

An entry in the `standards` collection describes one normative document kept by a steward: a standard or a specification.

File: `resources/library/standards/<slug>.md`. The slug is the standard's common short name (`spdx`).

The fields come in two parts. The first part is about the entry. The second part is about the standard.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `standards`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the standard's name.
- `description`: one or two sentences on what the standard is. Lists, cards and search show it. It does not say why it matters to us; that is `relevance`.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `serial`: `l-#####`, given when the entry is accepted, from `resources/library/INDEX.md`.
- `is_featured`: true when we choose to feature it on the library page.
- `tags`: glossary slugs the entry touches on. `topics`: glossary slugs it is about.
- `relevance`: one or two sentences, 40 words at most, on why it is here.
- `image`: the standard's mark. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE STANDARD

- `steward`: the organisation that keeps the standard, as a slug in `organizations/` when it has an entry.
- `standard_version`: the version of the standard the entry describes. (`version` alone is a reserved name.)
- `year`: the year of that version.
- `url`: where the standard lives.
- `work_license`: the SPDX identifier of the standard's own licence.
- `key_points`: the main points, as a short list.

Not written here: whether the entry is cited. The website shows that from the entries that cite it.

THE BODY

`## Overview`, `## Notes`.
-->
