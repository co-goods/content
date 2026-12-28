---
# --- About the entry ---
template: docs
template_version: 0.0.1
slug: adding-a-glossary-entry
title: Adding a glossary entry
description: 'How to add a word, a term or a comparison to the glossary: start minimal, and let the rest be earned.'
status: published
stage: draft
editor: pontus-karlsson
contributors:
- contributor: pontus-karlsson
  roles:
  - writer
created: '2026-12-01'
updated: '2026-12-01'
order: 30
---

# Adding a glossary entry

The glossary is where every concept starts. An entry says what a word or a term
means, briefly, in a way that would hold in anyone's glossary. Everything else a
concept can become, a tag, a topic or a wiki article, is built on the entry later.
See [[docs/guides/how-a-concept-grows|How a concept grows]].

## Before you start

- Check that the entry does not exist, under its own name or as an alias.
- Decide the kind: a `word` (one lexical word, such as degrowth), a `term` (a
  multi-word term of art, such as planned obsolescence) or a `comparison` of two
  entries. Fields: [[docs/schemas/glossary-schema|Glossary schema]].
- Ask for it in `#glossary` on Discord. The request link becomes the entry's
  `discord` field.

## What goes in

| Part | What | How much |
|---|---|---|
| Definition | What it means, in one sentence per sense | 20 to 60 words |
| `relevance` | Why the entry is in this glossary | one or two sentences, 40 words at most |
| Body | What the term proposes or names, and where it comes from | about 150 words for one meaning; a term with several meanings needs more; empty for a stub |
| `related_terms` | Family, variants, near neighbours | five at most, and only entries that exist |
| `sources` | The origin of the term, or its one standard introduction | usually one, often none |

A **stub** is a complete first version: the definition and the relevance line,
an empty body, `stage: stub`. The site shows that help is wanted.

## What stays out

- What co-goods does with the concept, beyond the relevance line. That is a wiki
  article's closing section, or a journal post.
- The debate around the term: who disagrees and why. That is a wiki article.
- Every book that discusses the term. Books point to terms through their tags;
  a term cites a work only when the work is its origin or its standard introduction.
- `tag: true` and `topic: true`. They are granted later by the Content committee.

## An example

The first draft of `degrowth` was 527 words with 14 links, 14 related terms, six
sources and both flags. It held three things at once: the entry, most of a wiki
article, and an argument about where co-goods agrees and disagrees with degrowth.

As an entry it is about 130 words: the definition, what degrowth proposes, where
the word comes from (André Gorz, 1972) and its standard introduction. Three
related terms, one source. "What it is not" and the related positions moved to a
wiki article, and the argument to a proposal for a journal post. Nothing was
lost; each part went where a reader will look for it.
