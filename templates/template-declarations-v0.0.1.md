---
# --- About the entry: the same fields, in this order, on every template ---
template: declarations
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

# --- About the declaration ---
authors: []
year: ""
issued_at: ""
publisher: ""
url: ""
work_license: ""
work_language: ""
identifiers: []
key_points: []
---

# {{title}}

## Overview

What the declaration says and argues. It continues from the description and does not repeat it.

## Quotes & citations

> "Important quote."
>
> - Author Name, page or section

## Notes

Anything worth recording. If an organisation is the author and the work names a lead author or team, name them here.

<!--
Declarations template, version 0.0.1.

An entry in the `declarations` collection describes one text by someone else that declares a position: a manifesto, a declaration, a charter, an open letter. Our own manifesto is a work, not a library entry. This is a starting form, revised when the first declaration by others is added.

File: `resources/library/declarations/<slug>.md`. The slug is `<author>-<2-3 headline words>-<year>`, where `<author>` is the first author's last name, or the organisation's own slug spelled out when an organisation is the author. In the Dropbox working layer the entry sits in a numbered folder, `l-#####-<slug>/`.

The fields come in two parts. The first part is about the entry. The second part is about the declaration.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `declarations`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the work's title.
- `description`: one or two sentences on what the work is. Lists, cards and search show it. It does not say why it matters to us; that is `relevance`.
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
- `image`: the work's cover or first page. `source` is where the image is (linked, never hosted, unless its licence allows hosting), `description` is for screen readers, `credit` names who made it, `license` is the image's own licence.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE DECLARATION

- `authors`: slugs of people in `people/`, or of organisations in `organizations/` when the work itself credits an organisation. The author is whoever the work credits. The order is the byline order. Every author must have an entry.
- `year`: the year of publication.
- `url`: where the work lives. We link, we never host.
- `work_license`: the SPDX identifier of the work's own licence.
- `work_language`: the language the work is written in.
- `identifiers`: one pair per identifier the work has. Leave it empty when it has none.

      identifiers:
        - type: doi
          value: "10.1234/abcd.5678"

  Types: `doi`, `isbn`, `issn`, `arxiv`, `handle`, `publisher-reference`.
- `key_points`: the main points, as a short list.
- `issued_at`: the full date it was issued, `YYYY-MM-DD`, when known. `year` is still filled in.
- `publisher`: the slug of the organisation that issued or published it, when there is one.
- Signatories and endorsers are not authors. A field for signatories is added when a declaration needs it.

Not written here: whether the entry is cited. The website shows that from the entries that cite it.

THE BODY

`## Overview`, `## Quotes & citations`, `## Notes`. The overview continues from the description and does not repeat it. A reference entry, kept short: what the work says, not what we think of it.
-->
