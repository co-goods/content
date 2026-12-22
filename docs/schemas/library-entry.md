---
template: doc
template_version: 1.1.0
collection: schemas
slug: library-entry
title: "Library entry shapes"
description: "The per-entity library templates (book, paper, report, declaration, article, standard, publication), who counts as an author, identifiers, and how the library grows."
order: 20
status: published
stage: draft
created: 2026-05-21
updated: 2026-12-22
---

# Library entry shapes

The library at `/resources/library/` collects bibliographic items: books, papers, reports, declarations, articles and standards, and the publications that carry them. Publishers are organisations and live in `organizations/`. There is no single "library entry" shape: each entity has its own template, because a book, a paper and a report describe different things.

`library` is a **URL grouping**, not a collection. Underneath it are independent flat collections (`books`, `papers`, `reports`, `declarations`, `articles`, `standards`, `publications`), each with its own template. See `conventions/taxonomy` for why this is a grouping of flat collections rather than one nested collection.

## The entity templates

| Collection | Template | Folder | Authoring scaffold |
|---|---|---|---|
| `books` | `book` | `resources/library/books/` | `templates/template-book-v1.2.0.md` |
| `papers` | `paper` | `resources/library/papers/` | `templates/template-paper-v1.2.0.md` |
| `reports` | `report` | `resources/library/reports/` | `templates/template-report-v2.0.0.md` |
| `declarations` | `declaration` | `resources/library/declarations/` | `templates/template-declaration-v1.0.0.md` |
| `articles` | `article` | `resources/library/articles/` | `templates/template-article-v1.2.0.md` |
| `standards` | `standard` | `resources/library/standards/` | `templates/template-standard-v1.1.0.md` |
| `publications` | `publication` | `resources/library/publications/` | `templates/template-publication-v1.1.0.md` |

Each template documents its own schema inline, in a comment block at the foot of the file. Copy the latest template when adding an item; this doc is the map, the template is the authoritative field list.

There is no `type:` discriminator. The template *is* the type - an item declares `template: book`, `template: paper`, and so on. See `conventions/frontmatter` for the universal contract every item carries (`template` + `template_version` + `collection`).

## Which type is it?

Ask how the work reached its readers:

- **Book**: published as a book.
- **Paper**: published in a journal or in proceedings.
- **Report**: issued by an organisation itself. White papers, working papers and guidelines are reports.
- **Declaration**: a text that declares a position: a manifesto, a declaration, a charter, an open letter.
- **Article**: a magazine or web piece.
- **Standard**: a normative document kept by a steward.

The type follows the form of the source, not its subject or its quality. A study an institute publishes under its own name is a report even when it reads like a paper; the same study in a journal is a paper.

## Books and papers - the cited and featured items

Books and papers are the items you cite, recommend, or feature. They share most of their bibliographic shape and differ where the medium differs.

**Shared fields:** `slug`, `serial`, `title`, `authors`, `year`, `url`, `language`, `summary`, `our_take`, `key_points`, `methodology`, `relevance_to_project`, `is-cited`, `is-featured`, `added-by`, `tags`.

**Book-specific:** `publisher` (slug of an organisation in `organizations/`), `isbn`.

**Paper-specific:** `publication` (slug in `publications/`), `volume`, `issue`, `doi`, `peer_reviewed`, `open_access`.

**Report-specific:** `publisher` (as on a book), `identifiers`, `open_access`. A report has no `publication`, `volume`, `issue` or `peer_reviewed`: it is not carried by a journal.

**Declaration-specific:** `issued` (the full date, when known), and optionally `publisher` and `identifiers` as on a report. A declaration has no `methodology` or `open_access`, which describe studies, and no `signatories` yet: that field is added when a declaration needs it.

### Serials

Books and papers carry an `l-#####` serial. The rule is **in the repo = has a serial**: every book or paper promoted into the repo gets one, assigned from `resources/library/INDEX.md`. Items kept only on an external shelf - a reading list, a Zotero collection - have no serial until promoted. Example and placeholder items use the `x-#####` namespace so the curated `l-#####` numbering stays clean. See `conventions/file-naming` for serial rules.

### Role flags

Two universal flags describe an item's role in the project:

- `is-cited: true` - the item appears as a source on at least one observation, insight, or other research artifact.
- `is-featured: true` - the item is promoted on the public library page as recommended reading.

Both, either, or neither can be true. The role is independent of whether the item has a serial.

## Publishers and publications: the carriers

Publishers and publications are records of their own, not string fields on a book. They have their own pages and list everything that references them.

- A **publisher** is an organisation with the role `publisher`: a press, a university press, an independent imprint. It lives in `organizations/`, uses the organisation template, and books and reports reference it by slug (`publisher: cambridge-university-press`). The slug resolves against `organizations/` first, then `people/`, since a person can publish too.
- A **publication** is a channel that carries items: a journal, magazine, podcast channel, newsletter. Papers reference it by slug (`publication: nature`). A publication can itself reference a `publisher`.

A publication is lighter than a book or a paper: `slug`, `name`, `publication_type` (free text), `url`, `founded`, `description`, `status`. Neither carrier has a serial or role flags; those belong to the cited items.

## Authors

`authors:` on library items is a list of bare slugs. A slug names a person in `people/` or, when the work credits an organisation as its author, an organisation in `organizations/`. It resolves against `people/` first, then `organizations/`, so **a slug must not exist in both folders**.

**The author is whoever the work itself credits.** Look at the title page, or at the work's own "how to cite" line. A report that says it was produced by an institute, and asks to be cited under the institute's name, has the institute as its author:

```yaml
authors:
  - example-institute
```

- Partners, funders, advisory boards and participating organisations are not authors, and get no record on that account.
- A lead author or project team named inside an organisation-authored work is mentioned in the entry's notes, not in `authors:`.
- `contributors:` is something else: the people who worked on our record, not on the work.

**Author and publisher are separate questions.** One organisation can write a work that another publishes, and named people can write a work an organisation publishes. So `authors:` and `publisher:` are filled independently, and the same organisation may appear in both.

An organisation credited as author carries the role `author` (`roles: [author]`, or `[author, publisher]`). People and organisations are first-class entries: each one's page lists every library item that credits it. The same holds for publishers and publications: the relationship lives on the item, and the carrier's page aggregates the backlinks.

**Slugs.** The author part of an item's slug is the first author's last name, or the organisation's own slug, spelled out and never abbreviated: `example-institute-network-coordination-2022`. See `conventions/file-naming`.

## Identifiers

A report can carry several identifiers, each a pair of type and value:

```yaml
identifiers:
  - type: doi
    value: "10.1234/abcd.5678"
  - type: publisher-reference
    value: "EI 2022/14"
```

| Type | What it is |
|---|---|
| `doi` | Digital Object Identifier |
| `isbn` | International Standard Book Number |
| `issn` | International Standard Serial Number, for a report series |
| `arxiv` | arXiv identifier |
| `handle` | Handle System identifier |
| `publisher-reference` | The issuing organisation's own number or designation, written as it is printed |

- Leave the list empty when the report has none. Many reports do not.
- A type is added to this table when a real item needs it. Until then, use the closest type or leave the identifier out and put it in the notes.
- Our own identity for an item is its serial (`l-#####`); identifiers are how others refer to the work.
- Books keep `isbn:` and papers keep `doi:` as fields of their own for now.

## Our own works

Co-Goods' own works (the manifesto, and reports such as a lightpaper, whitepaper, position paper, model paper or pilot report) are **not library records**. They live in `resources/works/`, use the `works` template, and their `kind` says what each one is.

- **In the repository:** `resources/works/<slug>.md` (a report: `resources/works/<slug>/<version>/<slug>.md`).
- **On the website:** each work has one home, `/resources/works/<slug>`.
- **In the library:** our works are listed side by side with other people's, each labelled with its kind and linking to its home under Works. Our reports also appear in the library's Reports listing. No second record is written for them.
- **Citing:** `sources:` on a research record can name one of our works as well as a library item.
- **Pages about our own output** (`/resources/works`, `/research/reports`) list only our own works.

"Report" therefore has two widths. In the library it is any document an organisation issued itself. Under Research it is one of our own reports. The manifesto is a work but not a report: in the library it is listed as a declaration, beside declarations by others.

## How the library grows

- **A type is defined by its shape, not by its genre.** A type exists because its items need fields the other types do not have: a paper needs a journal, a report needs a publisher and identifiers.
- **A type is added when a real item first needs it**, not before. The shape is easiest to get right against real content. `declaration` was added for our own manifesto, the first item to need it, and declarations by others are expected to follow. Its template is a starting form, revised when the first of those is catalogued.
- **There is no catch-all type.** An "other" would have no shape of its own, and would collect exactly the items that deserved a decision. If nothing fits, that is a template-authoring step: flag it.
- **Our own works are listed in the library, not filed there.** Each is shown under the type it would have as a library item.

Candidates for the next type, each waiting for its first real item: `podcast`, `podcast-episode`, `video`, `course`, `post`.

## Related conventions

- How to add an item, step by step: [[docs/guides/adding-library-entry|Adding a library entry]].
- **Taxonomy** (why library is a grouping of flat collections): see `conventions/taxonomy`.
- **Frontmatter contract** (the universal fields): see `conventions/frontmatter`.
- **File naming and serials**: see `conventions/file-naming`.
- **Adding a library entry** (the how-to): see `guides/adding-library-entry`.
