---
template: doc
template_version: 1.1.0
collection: conventions
slug: links-related-terms-and-tags
title: "Links, related terms and tags"
description: "When to link, which way links point, what belongs in related terms, and why records come first and links after."
order: 30
status: published
stage: draft
created: 2026-12-01
updated: 2026-12-01
---

# Links, related terms and tags

**Records first, links after.** A record ships linking only to what is already
in the repository; an unresolved link fails the build. If a linked person, work
or term is not there yet, the mention stays plain text, or the target joins the
same release. Related terms, sources, tags and `sources_by_author` in the
frontmatter are references too and follow the same rule. Links are added when
their target exists. Many links should mean a central record, not a thorough
author: how central a concept is shows in how many other records point to it.

**Links have a direction.**

- A library entry always names its people and organisations.
- An organisation is linked by its own path: `publisher: <slug>` in the
  frontmatter, `[[organizations/<slug>|Name]]` in a body. Never by a path under
  the library. The website decides where a publisher's page is shown.
- A library entry points to concepts through its tags and topics.
- A glossary entry cites a work or a person only when they are the origin of the
  term or its one standard introduction. Books point to terms; terms rarely point
  to books.
- Reference records never link to journal posts or research. Those link in.

**Related terms** are one loose list, five at most. Three kinds belong there:

| Kind | Example |
|---|---|
| Family: siblings and the parent | `antirival-goods` lists `rival-goods`, `nonrival-goods`, `rivalry`, `goods-theory` |
| Variant: a narrower or derived form | `white-hat-gamification` lists `gamification` and `black-hat-gamification` |
| Near neighbour: needed to place the term | `enshittification` lists `platform` |

An association that does not help a reader place the term stays out. Gamification
is a technique, not a moat, so `moat` is not one of its related terms.
