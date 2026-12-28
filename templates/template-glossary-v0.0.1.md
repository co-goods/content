---
# --- About the entry: the same fields, in this order, on every template ---
template: glossary
template_version: 0.0.1
slug: ""
title: ""
description: ""          # leave empty unless the first definition reads badly as one line
status: published
stage: draft
editor: ""
contributors: []
created: "{{date}}"
updated: "{{date}}"
discord: ""
aliases: []
relevance: ""

# --- About the term ---
# The fields below keep their present shape. They will follow the glossary
# schema when it is settled.
type: ""
is_tag: false
is_topic: false
classes: []
relationships:
  related_terms: []
not_to_be_confused_with: []
links: []
sources: []
---

# {{title}}

<!--
Glossary template, version 0.0.1.

An entry in the `glossary` collection defines one term. The glossary is the anchor for every concept: tags and topics on other entries are glossary slugs.

File: `resources/glossary/<letter>/<slug>.md`, where `<letter>` is the slug's first letter. The slug is the term in its base form, singular by default (`wicked-problem`).

The fields come in two parts. The first part is about the entry. The second part is about the term.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `glossary`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: the term, in sentence case.
- `description`: **optional on a glossary entry, and normally left empty.** A term's one-line description is its definition, which is already in `classes`, so the website uses the first definition when this field is empty. Fill it in only when the definition reads badly as one line on a card (a dictionary-style definition of an adjective, for example: write "Goods that become more valuable as more people use them"), or when the entry has no definition at all (a comparison). This is the one collection where a required common field may be empty. It does not say why the term matters to us; that is `relevance`.
- `status`: `unpublished`, `published` or `archived`.
- `stage`: `stub`, `draft` or `reviewed`. It says how far our entry has come. `reviewed` means someone other than the writer has read and accepted it.
- `editor`: the slug of the person responsible for this entry now.
- `contributors`: everyone else who has worked on the entry, each with one or more roles (`requester`, `writer`, `editor` for a past editor, `reviewer`, `translator`). The current editor is not repeated here.

      contributors:
        - contributor: johan-sigurdson
          roles: [reviewer]

- `created`, `updated`: dates of the entry itself.
- `discord`: the address of the Discord message that requested the entry.
- `aliases`: other forms and spellings of the term.
- `relevance`: one or two sentences, 40 words at most, on why it is here.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE TERM

The fields in this part keep the shape they had before version 0.0.1 and are described in `docs/schemas/glossary-schema.md`. They will follow the glossary schema when it is settled, and `type` is to be renamed then, since it is a reserved name.

- `type`: `term`, and the other kinds the schema page lists.
- `is_tag`: true when the term may be used in `tags` on other entries. Granted by the Content committee when several entries use it, not set by the writer.
- `is_topic`: true when the term may be used in `topics`.
- `classes`: the definitions, by word class.
- `relationships`: `related_terms`, at most five.
- `not_to_be_confused_with`, `links`, `sources`.

THE BODY

A glossary entry is short: the definition carries it. The longer explanation is a wiki entry on the same slug.
-->
