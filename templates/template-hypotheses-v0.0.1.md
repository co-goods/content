---
# --- About the entry: the same fields, in this order, on every template ---
template: hypotheses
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
is_example: false

# --- About the hypothesis ---
authors: []
insights: []
validation_status: pending
test_design: ""
related_hypotheses: []
---

# {{title}}

## Hypothesis

If [decision, condition or system property X], then [outcome Y].

## Underlying insights

The insights this hypothesis is based on, linked as `[[research/insights/<slug>]]`.

## Why this matters

Brief: what does validating or invalidating this tell us?

## Test design

How would we test this? What evidence would count as validation, as invalidation, as a reason to revise?

## Validation history

Updates as evidence accumulates: date, source, what happened.

## Notes

Open questions, caveats.

<!--
Hypotheses template, version 0.0.1.

An entry in the `hypotheses` collection is one testable claim that follows from our insights.

File: `research/hypotheses/<slug>.md`.

The fields come in two parts. The first part is about the entry. The second part is about the hypothesis.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `hypotheses`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: a short statement of the hypothesis.
- `description`: one or two sentences saying what it is. Lists, cards and search show it.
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
- `is_example`: true on a test entry that exists to exercise the templates.
- `is_listed: false` keeps a published entry out of listings and search. Leave it out otherwise.

ABOUT THE HYPOTHESIS

- `authors`: slugs of the people who wrote it, in byline order.
- `insights`: slugs of the insights it is based on.
- `validation_status`: `pending`, and the other states the research docs list. The body's validation history says how it got there.
- `test_design`: one line on how it would be tested.
- `related_hypotheses`: slugs of other hypotheses.

THE BODY

The sections in the template, in that order.
-->
