---
template: doc
template_version: 1.1.0
collection: guides
slug: adding-library-entry
title: "Adding a library entry"
description: "How to add a book, paper, report, declaration, article or standard to the library, with its authors, publisher and publication."
order: 40
status: published
stage: draft
created: 2026-05-21
updated: 2026-12-22
---

# Adding a library entry

You want to add a book, paper, report or other work to the library - either because you're going to cite it in research, or because you want to recommend it on the public library page. This is the how-to; for the field-by-field shapes see `schemas/library-entry`.

## Decide whether it belongs in the repo

The library has a hard rule: **in the repo = has a serial**. So every item you add commits to the `l-#####` namespace and to the `resources/library/INDEX.md` registry. Items that live only on an external shelf - your reading list, a Zotero collection, a private file share - don't need to be promoted.

Promote an item when:

- It's about to be cited in an observation, an insight, or a journal piece.
- It's an editorial pick for the public library page.
- It's a foundational reference you want to preserve in the canon, even before citation.

## Pick the right template

There's no single library template. Pick by entity:

- A **book** → `templates/template-book-v1.2.0.md`, lands in `resources/library/books/<slug>.md`.
- A **paper**, published in a journal or in proceedings → `templates/template-paper-v1.2.0.md`, lands in `resources/library/papers/<slug>.md`.
- A **report**, issued by an organisation itself (white papers, working papers and guidelines included) → `templates/template-report-v2.0.0.md`, lands in `resources/library/reports/<slug>.md`.
- A **declaration**, a text that declares a position (a manifesto, a charter, an open letter) → `templates/template-declaration-v1.0.0.md`, lands in `resources/library/declarations/<slug>.md`.
- An **article**, a magazine or web piece → `templates/template-article-v1.2.0.md`, lands in `resources/library/articles/<slug>.md`.
- A **standard**, a normative document kept by a steward → `templates/template-standard-v1.1.0.md`, lands in `resources/library/standards/<slug>.md`.

The type follows how the work reached its readers, not what it is about: see `schemas/library-entry`, "Which type is it?".

Copy the latest template for that entity - it documents its own fields inline. The item declares `template: book` (or `paper`, `report`, …), `template_version`, and `collection: books` (or `papers`, `reports`, …); there is no `type:` field. See `conventions/frontmatter` for the universal contract.

## Pick the next serial

Open `resources/library/INDEX.md`, find the highest assigned `l-#####`, and use the next number. Add a row to the index for your new entry - serial, title, slug, entity, authors - before writing the entry itself. Placeholder or example content uses the `x-#####` namespace instead, so the curated numbering stays clean.

## Add the carriers and authors

Books and papers reference other entries by slug, and those entries should exist:

- **Authors** → `people/<slug>.md`, or `organizations/<slug>.md` when the work credits an organisation as its author. If the entry references authors not yet in the repo, add their records first, or in the same PR.
- **Publisher** (books and reports) → `organizations/<slug>.md`, an organisation record with `roles: [publisher]`, using `templates/template-organization-v0.3.0.md`. Reference it as `publisher: <slug>`.
- **Publication** (papers) → `resources/library/publications/<slug>.md`, using `templates/template-publication-v1.1.0.md`. Reference it as `publication: <slug>`.

Publishers and publications are first-class entries with their own pages - adding them once lets every book or paper that cites them backlink automatically.

### Who is the author?

Credit whoever the work itself credits: read its title page, or its own "how to cite" line.

- **Named people** → their slugs in `authors:`, each with a record in `people/`.
- **An organisation** (many reports are written this way) → the organisation's slug in `authors:`, and `roles: [author]` on its record. Do not list the project team, partners, funders or advisory board as authors. If the work names a lead author, say so in the entry's notes.
- **Author and publisher are filled separately.** They can be the same organisation or different ones.

The entry's own slug starts with the first author's last name, or with the organisation's slug spelled out (`example-institute-network-coordination-2022`).

### Identifiers on a report

If the report has a DOI, an ISBN, or the issuer's own reference number, add each as a pair under `identifiers:`. The known types are listed in `schemas/library-entry`, "Identifiers". Leave the list empty when there are none.

## Keep it a reference record

A library entry describes the work. It does not argue for co-goods.

- `relevance` says in one or two sentences why the work is in this library, 40
  words at most. There is no "Relevance to Co-Goods" section in the body; longer
  thinking about the work belongs in a journal post or a research record that
  cites it.
- `tags`: two or three, and only glossary entries that are flagged as tags. The
  work points to concepts this way; the glossary entries do not have to list the
  work in return.
- An explanation of a concept the work is about belongs in that concept's
  glossary entry or wiki article, not in a section here.
- A company's own material is not added to the library. A published study in
  which a company is the subject is.

See [[docs/guides/choosing-a-record|Choosing the kind of record]] and
[[docs/conventions/writing-a-record|Writing a record]].

## Set the role flags

Set `is-cited` and `is-featured` thoughtfully:

- `is-cited: true` - set when at least one observation, insight, or journal piece references this entry in its `sources:` field.
- `is-featured: true` - set when this entry should appear on the public library page as recommended reading. Independent of citation status.

It's fine to add an entry with both flags `false` - it sits in the registry, ready to be cited or featured later.

## Submitting

Open a PR with the new entry, the updated `resources/library/INDEX.md`, and any supporting people, publisher, or publication entries. The preview deploy lets you check the rendering before merging.

## Other library entities

Books, papers, reports, declarations, articles and standards (plus publishers and publications) have templates today. Other kinds get a template and a collection when the first real item lands: podcasts, podcast episodes, videos, courses and posts are candidates. If you're adding one of those, that's a template-authoring step first; flag it rather than forcing the content into another shape. There is no catch-all type. See `schemas/library-entry`, "How the library grows".
