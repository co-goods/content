---
template: doc
template_version: 1.1.0
collection: conventions
slug: style-guide
title: "Style guide"
description: "How Co-Goods writes: language, case, voice, terms, links, lists, emphasis and punctuation, for every record and page."
order: 20
status: published
stage: draft
created: 2026-11-30
updated: 2026-11-30
---

# Style guide

How Co-Goods writes, for every record and page in this repository. The companion
[[docs/conventions/writing-a-record|Writing a record]] says what a record contains
and how long each part is; this page says how the words go. Where a rule here
and a template disagree, say so in #docs and the newer one wins.

## Language

- British English: organise, licence (noun), colour, programme. The exception is
  a proper name or a quotation, which keeps its own spelling.
- Plain words over long ones. Write for a reader who knows the field but not us.
- Active voice, present tense. "The committee decides", not "a decision is made".
- Third person throughout. No "we", "our", "us" in records; the record describes,
  it does not speak for the initiative. Pages that are explicitly ours, such as
  this guide, may say "we".
- Nothing unpublished. A record does not refer to work that is not yet public:
  no manifesto drafts, pilots, internal models or working names.

## Case

- Sentence case for every title, heading, label and button: "Adding a library
  entry", not "Adding A Library Entry".
- The only capitalised brand form is **Co-Goods**, the initiative. Written in
  lowercase, **co-goods** is the model and the goods: a co-good, co-goods
  products, co-goodsing. Both forms appear, and the case says which is meant.
- Proper names keep their own case: Doughnut Economics, Governing the Commons,
  Random House Business.
- Glossary headwords are lowercase unless they are proper names: degrowth,
  planned obsolescence, Jevons paradox.

## Terms

- Record: one markdown file in a collection. Not "note", which is a working file
  beside a record, and not "article", which is a kind of record.
- Collection: a kind of record and its folder. Library, glossary, people,
  organisations, research, journal, wiki, docs.
- Schema: the contract for a collection, the fields and what the build checks.
  Template: the file you copy to start a record; it implements one version of a
  schema. "Copy the template"; "the schema says".
- Release: a tagged state of this repository. Published: visible on the site.
- Committee, steward, moderator, contributor, member: as defined in the glossary.
  Use them as written there.
- Which word to use for a concept, and how the glossary settles it:
  [[docs/conventions/terminology|Terminology]].
- Discord channel names in prose are written as `#library`, in code format.

## Links

- Wikilinks between records: `[[slug]]` for a glossary term,
  `[[people/<slug>|Name]]` and `[[resources/library/books/<slug>|Title]]` for
  the others, with display text where the slug would read badly.
- Link a term once per record, at its first useful appearance, and only when the
  target adds something the reader needs. Not every mention of a glossary word is
  a link.
- Link only to records that exist in the repository. An unresolved link fails the
  build. If the target is still a draft, write the name in plain text until it
  ships.
- A licence named in a record's text is written `[[license:<SPDX-id>]]`, which the
  site shows as a chip. Where it applies and where it does not:
  [[docs/licensing/licensing|Licensing]].
- External links: the publisher's page, the author's page, a DOI. Prefer the
  stable one. Write the URL in a markdown link with the site's name as text.

## Lists, prose and tables

- Lists for discrete items that do not depend on each other. Prose when points
  build on each other. A list item is one or two sentences.
- Tables only for comparison across the same fields. Never a table for a
  single-column list.
- Headings only where the content changes subject. One section with three
  sentences does not need a heading.
- A blank line between every block: heading, paragraph, list, code.

## Emphasis and punctuation

- Bold for a defined term at its first appearance in a definition, and for
  interface text a reader has to find. Not for emphasis in running prose.
- Italics for titles of books, papers and films, and for a foreign word on first
  use.
- No em dashes or en dashes in running text. A comma, a colon, a full stop or a
  new sentence does the work. Hyphens stay in compound words and ranges written
  in prose use "to": 60 to 200 words.
- Straight quotation marks, double for quoted speech and titles of parts,
  single inside double.
- Numbers: words up to nine, figures from 10, figures always with units and
  years. ISBNs with their hyphens as the publisher prints them.
- Dates as 2026-11-30 in frontmatter and tables; "30 November 2026" in prose.
- One space after a full stop. No trailing spaces.

## Code and fields

- Field names, values, slugs, file names and commands in code format: `relevance`,
  `stage: entry`, `l-00016`, `discord-post`.
- A field value quoted in prose keeps its exact form.
- Code blocks for anything a reader copies: a frontmatter block, a command, a
  message.

## Images

- An image earns its place by making the text clearer; otherwise none.
- Alt text that says what the image shows, in one sentence.
- Formats and sizes as in [[docs/conventions/media|Media]].

## What this guide does not decide

Which fields a record has, their order, and the length of each part: see
[[docs/conventions/writing-a-record|Writing a record]] and the schema for the
collection. File names and slugs: see [[docs/conventions/file-naming|File naming]].
Frontmatter rules: see [[docs/conventions/frontmatter|Frontmatter]].
