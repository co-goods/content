---
template: wiki-article
template_version: 1.1.0
collection: wiki
discord: ""
slug: ""
title: ""
summary: ""
relevance: ""
tags: []
related: []
contributors: []
status: published
stage: draft
created: "{{date}}"
updated: "{{date}}"
---

# {{title}}

## Summary
One- or two-sentence summary of the topic.

## Overview
Background and scope.

## ...content sections as the article matures...

<!--
Wiki article schema (template: wiki-article, v1.1.0).

- File location: `resources/wiki/<slug>.md`
- Voice: **neutral, encyclopedic**. Open contribution via PR.
- Distinct from journal pieces (which are POV / authored).
- Living document - updates in place; git history is the version log.
- Stage ladder `stub → draft → entry`: `stub` = outline/placeholder,
  `draft` shows a WIP banner, `entry` shows none. URL stays stable across
  the transitions.
- `discord:` an optional thread URL for this article's discussion; omit to fall
  back to the resources-area channel.

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `stage`: `stub | draft | entry`. `entry` is a finished text and shows no banner. (Was `stub | draft | published`.)
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
- `relevance` is optional: the site falls back to the glossary entry on the same slug. An article may also end with a short section on how the concept is used in co-goods.
-->
