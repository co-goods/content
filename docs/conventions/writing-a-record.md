---
template: doc
template_version: 1.1.0
collection: conventions
slug: writing-a-record
title: "Writing a record"
description: "What every record in this repository has, how its body is shaped, where relevance goes, how long each part is, and what never ships."
order: 10
status: published
stage: draft
created: 2026-11-30
updated: 2026-12-01
---

# Writing a record

A record is one markdown file in a collection: a library entry, a glossary term, a
person, an organisation, an observation, a journal piece. This page is what they all
share. Which kind of record to write comes first:
[[docs/guides/choosing-a-record|Choosing the kind of record]]. The schema
for each collection says which fields it adds, and the
[[docs/conventions/style-guide|Style guide]] says how the words go.

## Where it lives and what it is called

- The folder is the collection: `resources/library/books/`, `resources/glossary/<letter>/`,
  `people/`, `organizations/`, and so on. See [[docs/conventions/file-naming|File naming]].
- The file name is the slug, bare kebab-case, singular by default. Library
  entries also carry a serial, `l-#####`, given when the entry is accepted.
- Start from the template for the record's kind in `templates/`. It carries the
  schema notes as a comment; read them once.

## The frontmatter

Every record opens with a frontmatter block. The fields and their meaning are in
[[docs/conventions/frontmatter|Frontmatter]] and the collection's schema. Four
rules that the first batch of records showed are worth stating here:

- **Frontmatter holds what the site acts on; the body is for the reader.** A
  field belongs in the frontmatter when the site lists, filters, checks or links
  by it. Every entry there is a claim: this is a source, this term is related. So
  it has to be true, checkable and sparing.
- **`relevance` says why the record is here.** One or two neutral sentences, on
  glossary and library records. The website renders it. There is no "Relevance to
  Co-Goods" or "In Co-Goods" section in their body. A wiki article may carry
  relevance as a closing section, in the third person. Longer thinking about
  relevance is voice: a journal post or a research record that cites the record,
  and until then a working-notes file (below).
- **`discord` is the record's origin**: the URL of the message that requested it.
  A record drafted before anyone asked for it gets the field when its proposer
  posts the request, which is also when it becomes a candidate for a release.
- **Attribution is by people slug**: `added-by` or `authors` name people records,
  and the person record carries the GitHub handle. No handles or names in prose.
- **Quote a value when YAML would misread it.** Wrap the whole value in double
  quotes when it contains a colon followed by a space, or when it starts with a
  quotation mark, a bracket, `#`, `*`, `&`, `!`, `@` or `%`. If the text itself
  contains double quotes, use single quotes around it. A list item follows the
  same rule: quote the whole item, not only its first word. An unquoted value of
  this kind stops the build.

  ```yaml
  relevance: "The basis for how co-goods approaches governance: the finding that communities can govern shared resources themselves."
  key_points:
    - '"Disenshittification" means rebuilding those constraints.'
  ```

- **`stage` says how far the text has come**: `stub`, `draft`, `entry`. A finished
  text is `entry`; anything else shows a banner on the site.

## The body

A record describes; it does not argue, promote or speak for the initiative.
Third person, present tense, nothing unpublished. The shape per collection:

| Collection | Body |
|---|---|
| library entry | `## Overview` of the work, optional factual sections, `## Notes` with publisher, editions, ISBNs, DOI, where it is available |
| glossary term | definition paragraph, then optional sections such as "What it is not" or "Related positions"; all factual |
| person | `## Bio`, `## Notes` |
| organisation | `## About`, `## Notes` |
| observation, insight, hypothesis | as the [[docs/conventions/epistemic-chain|epistemic chain]] sets out |
| essay, post, note | the piece, in the author's voice; the only records where the writer speaks |

Process remarks, "verified on", "to be checked", "owner to fill", stay out of the
body; they belong in the ledger or a working-notes file.

## How long

Words per part. A range, not a target; the lower bound is what a reader needs,
the upper bound is where a record has become an article.

| Record | Part | Words |
|---|---|---|
| glossary | each definition | 20 to 60 |
| glossary | body | about 150 for a term with one meaning, more when it has several; empty for a stub |
| library entry | `summary` field | one or two sentences |
| library entry | overview | 150 to 400 |
| library entry | notes | 30 to 100 |
| any record | `relevance` field | at most 40 |
| person | bio | 60 to 200 |
| organisation | about | 40 to 150 |
| observation | body | 50 to 150 |
| insight, hypothesis | body | 100 to 300 |
| wiki article | body | 400 to 1500 |
| essay | body | 800 to 2500 |
| post | body | 300 to 1000 |
| note | body | 100 to 400 |

## Links

Link only to records that exist in the repository; an unresolved link fails the
build. Related terms, sources, tags and `sources_by_author` in the frontmatter are
references too and follow the same rule. When to link, which way links point and
what belongs in related terms:
[[docs/conventions/links-related-terms-and-tags|Links, related terms and tags]].

## Working notes beside a record

What a record does not publish can sit next to it in the working layer as
`<slug>-working-notes.md`, with a three-line frontmatter:

```yaml
---
for: <slug>
by: <people slug>
date: 2026-11-30
---
```

A working-notes file never reaches this repository or the website; the copy
routine excludes `*-working-notes.md` and the repository ignores the pattern.

## Before it ships

- Frontmatter complete for the schema; `stage` set honestly.
- The right kind of record: reference describes, voice argues.
- `relevance` short and neutral; no relevance section in a glossary or library record.
- Every link resolves; every referenced record is in the same release.
- No first person, no unpublished work, no process remarks, no names in prose.
- Case as the style guide says: Co-Goods the initiative, co-goods the model.
- Length within the ranges above.
