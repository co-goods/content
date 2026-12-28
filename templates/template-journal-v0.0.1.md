---
# --- About the entry: the same fields, in this order, on every template ---
template: journal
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
tags: []
topics: []
image:
  source: ""
  description: ""
  credit: ""
  license: ""
kind: essay

# --- About the piece ---
authors: []
series: ""
published_at: ""
---

# {{title}}

## ...the piece...

<!--
Journal template, version 0.0.1.

An entry in the `journal` collection is one piece of our own writing with a byline: an essay or a post.

File: `journal/<slug>.md`.

The fields come in two parts. The first part is about the entry. The second part is about the piece.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `journal`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the piece's title.
- `description`: one or two sentences: the summary or the hook. Lists, cards and search show it.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here. On this template `authors` is the byline, and an author is not repeated here as writer.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `tags`: glossary slugs the entry touches on. `topics`: glossary slugs it is about.
- `kind`: `essay` (makes a case or sketches a model) or `post` (a dated piece of news or narrative).
- `image`: the cover image. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE PIECE

- `authors`: slugs of the people who wrote it, in byline order. Every author must have an entry.
- `series`: the name of a series it belongs to, if any.
- `published_at`: the date it was published, `YYYY-MM-DD`.

THE BODY

The piece itself. There is no `## Summary` section: the description is shown above the body. First person is fine here; this is our own voice.
-->
