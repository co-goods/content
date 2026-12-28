---
# --- About the entry: the same fields, in this order, on every template ---
template: publications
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
image:
  source: ""
  description: ""
  credit: ""
  license: ""
kind: ""

# --- About the publication ---
publisher: ""
url: ""
founded: ""
---

# {{title}}

## About

What it covers, its editorial focus and its audience. It continues from the description and does not repeat it.

## Notes

Anything worth recording.

<!--
Publications template, version 0.0.1.

An entry in the `publications` collection describes one journal, magazine, proceedings series or site that carries works in the library.

File: `resources/library/publications/<slug>.md`. The slug is the publication's name in kebab-case (`first-monday`, `the-atlantic`).

The fields come in two parts. The first part is about the entry. The second part is about the publication.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `publications`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the publication's name.
- `description`: one sentence on what it is. Lists, cards and search show it.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `aliases`: other names it goes by.
- `kind`: what sort of publication it is: `journal`, `magazine`, `proceedings`, `website`, `podcast`.
- `image`: the publication's mark. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE PUBLICATION

- `publisher`: the slug of the organisation that publishes it, when it has an entry.
- `url`: its address.
- `founded`: the year it started.

Not written here: the works it carries. The website lists them from the library entries that name it in `publication`.

THE BODY

`## About`, `## Notes`. No library entries named in the body: the website lists them.
-->
