---
# --- About the entry: the same fields, in this order, on every template ---
template: observations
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

# --- About the observation ---
authors: []
sources: []
year_of_observation: ""
related_observations: []
---

# {{title}}

## What was observed

One to three paragraphs describing the external signal: a data point, a trend, a case, a field observation, an interview finding. Cite sources where the evidence comes from.

## Why it matters

Brief: what does this observation make visible that was not visible before?

## Related observations

Cross-references to observations that share context or contrast with this one.

## Notes

Open questions, caveats, things to verify.

<!--
Observations template, version 0.0.1.

An entry in the `observations` collection is one external signal we have recorded: something seen, measured or reported.

File: `research/observations/<slug>.md`.

The fields come in two parts. The first part is about the entry. The second part is about the observation.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `observations`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: a short statement of the observation.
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

ABOUT THE OBSERVATION

- `authors`: slugs of the people who recorded it, in byline order.
- `sources`: slugs of the library entries, or of our own works, the evidence comes from. A source that has no entry yet is allowed and shows as wanted.
- `year_of_observation`: the year the thing observed took place.
- `related_observations`: slugs of other observations.

THE BODY

The sections in the template, in that order.
-->
