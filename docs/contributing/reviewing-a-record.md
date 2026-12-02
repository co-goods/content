---
template: doc
template_version: 1.0.0
collection: contributing
slug: reviewing-a-record
title: "Reviewing a record"
description: "The ten questions a reviewer asks before a record is approved for a release."
order: 28
status: active
stage: draft
created: 2026-12-01
updated: 2026-12-01
---

# Reviewing a record

Every record is read by someone other than its author before it is approved for a
release. Reviewing is part of editing, and anyone with the Editing skill can be
asked to do it; the committee that owns the collection approves.

## The questions, in order

1. **Is it the right kind of record?** Reference describes, voice argues. If a
   reference record contains an argument, split it:
   [[docs/contributing/choosing-a-record|Choosing the kind of record]].
2. **Is it basic enough?** A glossary entry is the definition and, briefly, what
   the term names and where it comes from: about 150 words for one meaning. What goes beyond that is a wiki article.
3. **Does everything it points to exist?** Links, related terms, sources, tags,
   authors. A reference that does not resolve fails the build.
4. **Do the links point the right way?** Books point to terms; a term cites a
   work only as its origin or standard introduction; reference records do not
   link to journal posts or research.
5. **Are the related terms few and real?** Five at most: family, variants, near
   neighbours.
6. **Are the tags existing ones, two or three?** A new tag is a separate
   decision for the Content committee, not part of approving a record.
7. **Is relevance one or two neutral sentences?** In the field, on glossary and
   library records. No relevance section in their body.
8. **Does it follow the style guide and the lengths?**
   [[docs/contributing/style-guide|Style guide]],
   [[docs/contributing/writing-a-record|Writing a record]].
9. **Is anything unpublished, first person or a process remark still in it?**
10. **Does the frontmatter parse?** A value with a colon in it, or one that
    starts with a quotation mark, has to be quoted:
    [[docs/contributing/writing-a-record|Writing a record]].

## What a reviewer does with what they find

- Small things: fix them and say so.
- Text that belongs in another kind of record: move it, do not delete it. In the
  working layer the removed text goes to a wiki draft, a proposal or the record's
  working notes, and the notes say where.
- A link to a record that is not in the repository: turn it into plain text and
  note it, so it can be put back when the target is released.
- A question of judgement: back to the author, with the reason.
