---
# --- About the entry: the same fields, in this order, on every template ---
template: insights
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

# --- About the insight ---
authors: []
sources: []
observations: []
related_insights: []
key_findings: []
implications: []
research_questions: []
---

# {{title}}

## Context

Background and context that led to this insight.

## Analysis

The reasoning behind the findings.

## Supporting evidence

Evidence, quotes or data that support it.

## Notes

Further considerations.

<!--
Insights template, version 0.0.1.

An entry in the `insights` collection is one conclusion we draw from observations and sources.

File: `research/insights/<slug>.md`.

The fields come in two parts. The first part is about the entry. The second part is about the insight.

ABOUT THE ENTRY

These fields are the same on every template. `templates/common-fields.yaml` lists them, says which are required, and gives the values each may take.

- `template`: `insights`. The collection's name; it equals the folder.
- `template_version`: the version of this template the entry follows.
- `slug`: equals the file name.
- `title`: a short statement of the insight.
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

ABOUT THE INSIGHT

- `authors`: slugs of the people who wrote it, in byline order.
- `sources`: slugs of the library entries, or of our own works, it draws on.
- `observations`: slugs of the observations it is built from.
- `related_insights`: slugs of other insights.
- `key_findings`, `implications`, `research_questions`: short lists.

THE BODY

The sections in the template, in that order.
-->
