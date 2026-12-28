---
# --- About the entry: the same fields, in this order, on every template ---
template: wiki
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
relevance: ""
image:
  source: ""
  description: ""
  credit: ""
  license: ""

# --- About the article ---
related: []
---

# {{title}}

## Overview

Background and scope. It continues from the description and does not repeat it.

## ...content sections as the article matures...

<!--
Wiki template, version 0.0.1.

An entry in the `wiki` collection is one article that explains a concept at length, in a neutral, encyclopaedic voice. A term's short definition is its glossary entry, on the same slug.

File: `resources/wiki/<slug>.md`.

The fields come in two parts. The first part is about the entry. The second part is about the article.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `wiki`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the article's title, in sentence case.
- `description`: one or two sentences saying what the article is about. Lists, cards and search show it. It does not say why it matters to us; that is `relevance`.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `tags`: glossary slugs the entry touches on. `topics`: glossary slugs it is about.
- `relevance`: one or two sentences, 40 words at most, on why it is here.
- `image`: one image that represents the subject. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE ARTICLE

- `related`: slugs of other wiki entries.

THE BODY

Starts at `## Overview`. There is no `## Summary` section: the description is shown above the body. Third person, present tense. Our own argument about the concept belongs in the journal.
-->
