---
template: doc
template_version: 1.1.0
collection: guides
slug: writing-a-journal-post
title: "Writing a journal post"
description: "How to write for the journal: essays, posts and notes, in the author's voice."
order: 60
status: published
stage: draft
created: 2026-12-01
updated: 2026-12-02
---

# Writing a journal post

The journal is where the initiative and its authors argue. A journal piece is written in the author's voice, under the author's name. It is the one place in the repository where a record speaks for someone; reference records describe. See [[docs/guides/choosing-a-record|Choosing the kind of record]].

## Which kind

A journal piece has a `kind`:

- **essay** - you want to make a case, sketch a model, or walk through a line of reasoning.
- **post** - a dated piece of news or narrative: what happened, what was decided, what is coming.
- **note** - something short: an observation in passing, a pointer, a question.

And when it is not a journal piece:

- You want to describe a concept neutrally: a glossary entry or a wiki article.
- You want to record one finding with its sources: an observation, an insight or a hypothesis. See the [[docs/conventions/epistemic-chain|epistemic chain]].
- You want to publish a considered, versioned position of the initiative: a work, under `resources/works/`. An essay that grows long and settled can become one.

## Where it lives

`journal/<slug>.md`, flat. The date is in `publishedAt`, not in a folder. Start from `templates/template-journal-v1.0.0.md`.

## Frontmatter

```yaml
---
template: journal
template_version: 1.0.0
collection: journal
slug: <descriptive-slug>
title: <title>
kind: essay
authors:
  - <people-slug>
summary: <one or two sentences, used in listings>
tags:
  - <tag>
publishedAt: <YYYY-MM-DD>
status: published
stage: draft
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
---
```

Start with `stage: draft` while the piece is taking shape: it is on the site with a work-in-progress banner, so others can respond early. Set `stage: entry` when it is done. An essay is updated in place; a post is not rewritten after it is published, so that citations of it stay accurate.

## Links

A journal piece links into reference records; they do not link back.

- A concept is linked bare: `[[antirival-goods]]`.
- Everything else is qualified: `[[people/elinor-ostrom|Elinor Ostrom]]`, `[[resources/library/books/ostrom-governing-the-commons-1990|Governing the Commons]]`, `[[resources/wiki/network-effects|Network effects]]`.
- Link only to records that are in the repository. If the piece leans on a record that is not there yet, that record comes first.

More in [[docs/conventions/links-related-terms-and-tags|Links, related terms and tags]] and [[docs/conventions/wikilinks|Wikilinks]].

## Length and style

An essay is 800 to 2500 words, a post 300 to 1000, a note 100 to 400. The [[docs/conventions/style-guide|Style guide]] applies, with one difference: a journal piece may say "I" and "we".

## Submitting

Open a pull request against `staging`. The piece is reviewed there and checked on the staging site before it is released.
