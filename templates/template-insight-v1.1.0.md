---
template: insight
template_version: 1.1.0
collection: insights
discord: ""
slug: ""
title: ""
summary: ""
tags: []
sources: []
observations: []
authors: []
contributors: []
related_insights: []
status: published
stage: draft
example: false
key_findings: []
implications: []
research_questions: []
created: "{{date}}"
updated: "{{date}}"
---

# {{title}}

## Context
Background and context that led to this insight.

## Analysis
Detailed analysis and reasoning behind the findings.

## Supporting Evidence
Additional evidence, quotes, or data that support this insight.

## Notes
Additional notes, observations, or considerations.

<!--
Insight schema (template: insight, v1.1.0).

- File location: `research/insights/<slug>.md`
- Atomic research finding. Living document - updates in place.
- `authors`: bare people slugs - who wrote this insight (Co-Goods contributor[s])
- `sources`: bare library slugs - library entries this insight cites
- `observations`: bare observation slugs - observations this insight synthesises
- `tags`: bare tag slugs
- `stage: draft` shows a WIP banner on the website; `stage: entry` removes it
- `example: true` marks dummy/test content (default `false`; opt-in only)

Chain rule: every insight must have at least one upstream link - either
`observations:` (preferred when synthesising across multiple signals) OR
`sources:` (when the insight is a direct theoretical extension of a published
source). Both can be populated; neither can be empty.

Wikilinks: concepts (glossary anchors) bare; everything else qualified.

- `[[resources/library/papers/olleros-antirival-goods|Olleros (2018)]]` → /resources/library/papers/olleros-antirival-goods
- `[[people/f-xavier-olleros|F. Xavier Olleros]]` → /people/f-xavier-olleros
- `[[research/observations/<slug>]]`, `[[research/hypotheses/<slug>]]`, `[[resources/wiki/<slug>]]`,
  `[[journal/<slug>]]`, etc.
- Bare `[[antirival-goods]]` names a glossary concept - resolves to its topic hub if
  `topic: true`, else its glossary entry. Unknown concept → build error.

Changed in v1.1.0:
- `status`: `unpublished | published | archived`. `published` is on the site; `unpublished` is not; `archived` keeps a short page saying the record was withdrawn. (Was `active | inactive`.)
- `stage`: `stub | draft | entry`. `entry` is a finished text and shows no banner. (Was `stub | draft | published`.)
- `discord` (optional): the URL of the Discord message this record came from.
- `contributors` (optional): people slugs of others who worked on the record. `authors` and `added-by` stay as they are.
-->
