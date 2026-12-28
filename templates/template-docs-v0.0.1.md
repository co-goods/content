---
# --- About the entry: the same fields, in this order, on every template ---
template: docs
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
order: 10
---

# {{title}}

## ...sections...

<!--
Docs template, version 0.0.1.

An entry in the `docs` collection is one page of documentation: how Co-Goods works, how to contribute, the conventions and the schemas.

File: `docs/<folder>/<slug>.md`. The folders inside `docs/` are free to change; they decide how the docs are presented, and they are not part of the entry's identity.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `docs`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the page's title.
- `description`: one or two sentences on what the page covers. Lists, cards and search show it.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `order`: the page's position among the pages in its folder; lower comes first.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

A docs entry has no fields of its own beyond these.

THE BODY

The description is shown above the body and is not repeated as its first paragraph.
-->
