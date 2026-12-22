---
template: doc
template_version: 1.1.0
collection: conventions
slug: frontmatter
title: "Frontmatter contract"
description: "The universal frontmatter contract every authored file carries."
order: 60
status: published
stage: draft
---

# Frontmatter contract

Every authored file in the Co-Goods content repo (and the website's `pages/` and `overlays/` folders) carries a YAML frontmatter block. This doc defines the **universal contract** - the fields every item must have - and points to where per-template schemas are defined.

## Universal fields

Every content item (file in a collection) declares at minimum:

```yaml
---
template: <entity name>           # the schema this item follows
template_version: 1.0.0           # semver matching the template
collection: <collection name>     # which collection this item belongs to
title: "..."                      # human-readable title
---
```

That's the universal contract. Every item, in every collection, carries these four fields.

### `template:`

The name of the schema/template this item follows. Singular entity name:

- `journal`, `works`, `wiki-article`, `glossary-item`, `book`, `paper`, `report`, `declaration`, `article`, `standard`, `publication`, `organization`, `observation`, `insight`, `hypothesis`, `person`, `doc`, …

Matches the template filename `templates/template-<entity>-v<version>.md`.

### `template_version:`

The semver version of the template the item was authored against. Matches the version in the template's filename and frontmatter (e.g., `1.0.0`).

This is a back-reference - the renderer uses it to dispatch on version; migration scans grep for it; humans use it to know what schema applies.

### `collection:`

The collection this item belongs to. Matches a registered collection in the website's registry.

For flat collections, just the leaf: `journal`, `books`, `papers`, `wiki`, `people`, `glossary`, …

For sub-collections of a nested collection, the full path: `conventions/naming`, `conventions/frontmatter`, …

URL navigation prefixes (`resources/`, `docs/`, etc.) don't appear here - they're presentation, not identity.

See `taxonomy.md` for the model.

### `title:`

Human-readable title. Required by all item templates. (Glossary items moved from `name:` to `title:` in glossary-item v1.1.0; people and organisations may still use `name:` per their own schema notes.)

## Per-template fields

Each template defines additional required and optional fields specific to its content type. The authoritative reference for those is each template's own schema-notes block at `templates/template-<entity>-v<version>.md`.

Examples of per-template fields:

- **Journal**: `kind`, `authors`, `summary`, `tags`, `publishedAt`, `status`, `stage`, …
- **Book**: `authors`, `year`, `publisher`, `isbn`, `language`, …
- **Report**: `authors`, `year`, `publisher`, `identifiers`, `open_access`, …
- **Declaration**: `authors`, `year`, `issued`, `publisher`, `identifiers`, …
- **Person**: `name`, `roles`, `bio`, `github`, `email`, `expertise`, …
- **Insight**: `authors`, `observations`, `sources`, `tags`, `key_findings`, `implications`, …
- **Doc**: `description`, `order`, …

When starting a new item, copy the latest template - it documents its own schema inline.

## Common patterns across templates

Several optional patterns appear in multiple templates:

### `tags:` and `topics:`

Both reference **glossary slugs** (concepts are anchored in the glossary - there is no `tags` collection). They do different jobs:

- **`tags:`** - many, granular: the concepts a record *touches on / relates to*. Each must resolve to a glossary entry flagged `tag: true`.
- **`topics:`** - few: the record's *primary subject(s)* - what it *is about*. Each must resolve to an entry flagged `topic: true`, and puts the record on those `/topics/<slug>` hubs.

```yaml
tags:
  - antirival-goods
  - network-effects
  - sharing-economy
topics:
  - network-effects        # this record is primarily about network effects
```

Unresolved or wrong-flagged references fail the build (hard enforcement). See [[docs/schemas/glossary-schema|the glossary schema]].

### `summary:`

A one- or two-sentence summary used in listings, search results, and as a meta description. Common on journal pieces, insights, observations, hypotheses, wiki articles, library entries.

### `relevance:` and `related:` - data in the frontmatter, not the body

Both live in the **YAML frontmatter** and are **rendered by the website** - there is **no hand-written `## Relevance to Co-Goods` or `## Related` section in the body**. The frontmatter is the single source of truth (and the graph/card data); a body section would just duplicate it.

- **`relevance:`** - a short statement of *why this node matters to us* (its relevance to Co-Goods). Use it on nodes we **reference or describe** (library entries, people, organisations) and on concept nodes (wiki) - not on our own first-party content (journal, research, works), where the relevance is implicit. The site renders it through the markdown pipeline under a "Relevance to Co-Goods" heading, so it may use light emphasis. Keep it to one or two sentences, 40 words at most:

  ```yaml
  relevance: How to harness network effects as a force *for* a commons, not a moat for extraction.
  ```

- **`related:`** - a list of bare qualified paths to related nodes; the site renders the Related list at the foot of the page. (Some types carry richer *typed* relations instead - glossary `relationships.related_terms`, people `sources_by_author`, the research epistemic chain - left as-is for now.)

  ```yaml
  related:
    - resources/wiki/network-coordination
    - resources/library/papers/smith-network-coordination-2022
  ```

### `status:` and `stage:`

Two independent fields: `status:` controls **visibility**, `stage:` controls **maturity**.

```yaml
status: published   # unpublished | published | archived
stage: draft        # stub | draft | entry
```

`status`:

- **`published`** - the record is on the site.
- **`unpublished`** - the record is in the repository but not on the site.
- **`archived`** - the record was withdrawn. It keeps a short page saying so, so links to it do not break.

The maturity ladder is **`stub → draft → entry`**:

- **`stub`** - a placeholder: the *intention* or outline of a page, before it has real content. The site shows that help is wanted.
- **`draft`** - real work-in-progress. The website renders a visible "Draft - work in progress" banner.
- **`entry`** - complete; no banner.

The two are separate: `status: unpublished` keeps a record off the site whatever its stage.

### `listed: false`

A record that is published but should stay out of navigation, listings and search carries `listed: false`. It is still reachable by its URL. Leave the field out everywhere else; it is in no template.

### `roles:`

On people and organisations: a list saying in what capacity the record appears.

- A person: `team-member` (works on Co-Goods: research, writing, review or other contributions) and `author` (has works in the library). A person can have both.
- An organisation: `publisher` when it publishes, and `author` when a library item credits it as its author. An organisation can have both.

Add a role when a real case needs it, not before.

### `authors:` on library items

A list of bare slugs: people in `people/`, or organisations in `organizations/` when the work itself credits an organisation as its author. See `schemas/library-entry`, "Authors".

### `identifiers:`

On reports: a list of `type` and `value` pairs, one per identifier the work has (`doi`, `isbn`, `issn`, `arxiv`, `handle`, `publisher-reference`). See `schemas/library-entry`, "Identifiers".

### `contributors:`

A list of people slugs for a record several people worked on, beside `authors` or `added-by`. Optional.

```yaml
contributors:
  - johan-sigurdson
```

### `redirect_from:`

When a record is renamed, list its old slugs here and the site redirects them. Optional, and in no template: add it only on a rename.

```yaml
redirect_from:
  - old-slug
```

### `audiences:`

Reserved. The name is kept for a later field saying who a record is written for. Do not use it yet.

### `example: true`

For placeholder content used to exercise the website's templates without claiming research-domain status:

```yaml
example: true
```

The website may filter `example: true` content from production renders.

### `created:` and `updated:`

ISO date strings for the item's creation and last update. Optional but recommended:

```yaml
created: 2026-05-21
updated: 2026-05-27
```

### `discord:`

An optional reference to where this page is discussed on Discord. It accepts **either a full URL or a channel key**:

```yaml
# A full URL - a specific channel or thread:
discord: https://discord.com/channels/<server>/<channel-or-thread>

# Or a key - resolves to a configured channel invite:
discord: research        # a channel key
```

The page's "Discuss on Discord" link (next to "Edit this page on GitHub") always resolves, in this order:

1. the item's own `discord:` (the URL or key above), else
2. the channel for the page's **section**: research → `#research`, journal → `#journal`, works → `#works`, glossary → `#glossary`, library → `#library`, wiki → `#wiki`, docs → `#docs`, community → `#general`, community/events → `#events`, else
3. the server invite.

So you only set `discord:` when a page has a *specific* discussion that differs from its section's channel. The keys and their invites are configured site-side (env-backed); a contributor just uses the key or a URL.

### `license:` and `license_url:`

Original content defaults to **CC BY-SA 4.0** - you don't declare it per item. Set `license:` (and optionally `license_url:`) only to **override** the default for a specific item:

```yaml
license: CC-BY-4.0
license_url: https://creativecommons.org/licenses/by/4.0/
```

Write the value as an **SPDX identifier** - the standard short code for a license (`CC-BY-4.0`, `CC-BY-SA-4.0`, `CC0-1.0`, `MIT`, …). It's unambiguous and machine-readable, and the site renders a friendly, linked label from it, so `license_url:` is optional.

Absent = the item inherits the site default. This is for the occasional item under a different (compatible) license. Note that **media carries its own license independently** - set that on the image/video section, not here (see `media.md`); and **library entries don't relicense the works they describe** - the record is first-party, the described work's rights are untouched. The full licensing model is in [[docs/licensing/licensing|licensing]].

### `work_license:`

Used **only on library entries**. It records the SPDX license of the **work being catalogued** - the book, paper, or standard itself - which is independent of the license on our own content:

```yaml
work_license: CC-BY-SA-4.0   # the described work's own license
```

Keep the two straight: `license:` is the license of *this page's* content (our prose) - library records use the site default, so they rarely set it - while `work_license:` is the *third-party work's* own license, which we record but neither grant nor change. See the library three-layer in [[docs/licensing/licensing|licensing]].

## Cross-cutting templates

Composed pages, overlays, and plain pages declare `template:` + `template_version:` but no `collection:` (they're not items in a content collection):

A composed page (home, about, custom collection page):

````markdown
---
template: composed-page
template_version: 1.0.0
title: "About Co-Goods"
---

```hero
variant: gradient
title: About Co-Goods
subtitle: …
```

```prose
```
## Project overview

…body…
````

An overlay (splice fragment):

````markdown
---
template: overlay
template_version: 1.0.0
title: "Overlay - On Collaboration"   # optional; for human reference
---

```callout
name: editor-note
region: top
position: top
type: info
title: Editor's note
```
This essay is an early placeholder - shared so the community can engage as the thinking develops.
````

A plain-markdown standalone (manifesto, contributing):

```yaml
---
template: plain-page
template_version: 1.0.0
title: "Co-Goods Manifesto"
---

# {{title}}

Body content as plain markdown.
```

## Examples - full items

A wiki article:

```yaml
---
template: wiki-article
template_version: 1.0.0
collection: wiki
title: "Network Coordination"
summary: "Patterns and mechanisms by which distributed participants align their actions across a network without central direction."
tags:
  - coordination
  - network-effects
status: published
stage: draft
---

# Network Coordination

Body content as plain markdown.
```

An insight:

```yaml
---
template: insight
template_version: 1.0.0
collection: insights
title: "Engagement Density Predicts Coordination Quality in Asynchronous Networks"
summary: "When participation is asynchronous, engagement DENSITY (concentration per unit time) matters more than total engagement volume for coordination quality."
authors:
  - jane-doe
observations:
  - expert-interview-pattern
  - weekend-readership-spike
sources:
  - smith-network-coordination-2022
tags:
  - coordination
  - network-effects
status: published
stage: draft
---

# {{title}}

…body…
```

A doc article in a sub-collection:

```yaml
---
template: doc
template_version: 1.0.0
collection: conventions/naming
title: "Slug rules"
description: "How content slugs are formed and validated."
order: 20
---

# Slug rules

…body…
```

A book (in the `books` flat collection, presented under `/resources/library/books/`):

```yaml
---
template: book
template_version: 1.0.0
collection: books
title: "Systems Thinking for the Curious"
authors:
  - jane-doe
year: 2019
publisher: example-press
isbn: "978-0-12345-678-9"
language: en
tags:
  - coordination
  - sharing-economy
---

# Notes / annotations on the book

…body…
```

## Related conventions

- **Taxonomy** (collections, items, templates): see `taxonomy.md`.
- **Templates and versioning** (semver, archive workflow): see `templates-and-versioning.md`.
- **Slug rules and file naming**: see `file-naming.md`.
