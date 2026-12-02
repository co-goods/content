---
template: works
template_version: 1.0.0
collection: works
discord: ""
slug: ""
title: ""
kind: manifesto
authors: []
contributors: []
summary: ""
hypotheses: []
tags: []
publishedAt: ""
status: published
stage: draft
created: "{{date}}"
updated: "{{date}}"
---

# {{title}}

## Summary
One- or two-sentence summary.

## ...the work...

<!--
Works schema (template: works, v1.0.0).

A work is a considered position of the initiative: the manifesto, or a report.

- File location: `resources/works/<slug>.md` for a single-file work such as the
  manifesto. A report keeps a folder per version:
  `resources/works/<slug>/<version>/<slug>.md`.
- `kind`: `manifesto | lightpaper | whitepaper | position-paper | model-paper |
  pilot-report`.
- `authors`: bare people slugs. `contributors` (optional): people slugs of others
  who worked on it.
- `hypotheses` (optional): slugs of the hypotheses a report tests. The site shows
  a "Tested in" line on each of those hypotheses and lists reports under Research.
- `summary`: one or two sentences, used in listings.
- `publishedAt`: ISO date `YYYY-MM-DD`.
- `discord` (optional): the URL of the Discord post this work is discussed in.
- `status`: `unpublished | published | archived`.
- `stage`: `stub | draft | entry`.
-->
