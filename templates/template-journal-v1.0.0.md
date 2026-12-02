---
template: journal
template_version: 1.0.0
collection: journal
discord: ""
slug: ""
title: ""
kind: essay
series: ""
authors: []
contributors: []
summary: ""
coverImage: ""
tags: []
publishedAt: ""
status: published
stage: draft
created: "{{date}}"
updated: "{{date}}"
---

# {{title}}

## Summary
One- or two-sentence summary or hook.

## ...the piece...

<!--
Journal schema (template: journal, v1.0.0). Replaces the essay and blog-post
templates.

- File location: `journal/<slug>.md` (flat; the date is in `publishedAt`, not in
  the folder).
- Voice: the journal is where the initiative and its authors argue. A piece is
  written in the author's voice, by an identified contributor. Distinct from wiki
  articles, which are neutral.
- `kind`: `essay | post | note`. An essay makes a case or sketches a model. A
  post is a dated piece of news or narrative. A note is short.
- `series` (optional): a named run of pieces that belong together.
- `authors`: bare people slugs. `contributors` (optional): people slugs of others
  who worked on it.
- `summary`: one or two sentences, used in listings.
- `coverImage` (optional): the image on the listing card and in link previews; a
  relative path to an image beside the file, or an external URL.
- `publishedAt`: ISO date `YYYY-MM-DD`.
- `discord` (optional): the URL of the Discord message this piece came from.
- `status`: `unpublished | published | archived`.
- `stage`: `stub | draft | entry`. `draft` shows the work-in-progress banner;
  `entry` removes it.
- An essay is a living document and is updated in place; a post is time-stamped
  and is not rewritten, so that citations of it stay accurate. When an essay
  matures into a formal paper it becomes a work under `resources/works/`.
-->
