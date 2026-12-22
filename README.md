# Co-Goods - content

Research content for the Co-Goods protocol - a system for co-created and networked physical products. This repository is the **content store**; the website (`co-goods/website`) renders it via a submodule.

The taxonomy and conventions live alongside the content under `docs/conventions/`. The canonical references:

- [**Taxonomy**](./docs/conventions/taxonomy.md) - collections, items, templates, the flat-vs-nested rule.
- [**Templates and versioning**](./docs/conventions/templates-and-versioning.md) - semver, naming, archive workflow.
- [**Frontmatter contract**](./docs/conventions/frontmatter.md) - universal + per-template fields.
- [**File naming and slugs**](./docs/conventions/file-naming.md) - flat .md files, per-collection slug patterns, serials.
- [**Wikilinks**](./docs/conventions/wikilinks.md) - qualified-path syntax and frontmatter array convention.
- [**The epistemic chain**](./docs/conventions/epistemic-chain.md) - observation → insight → hypothesis.

## Collections

| Collection | URL | Folder |
|---|---|---|
| `journal` | `/journal/<slug>` | `journal/` |
| `wiki` | `/resources/wiki/<slug>` | `resources/wiki/` |
| `glossary` | `/resources/glossary/<slug>` | `resources/glossary/<letter>/` |
| `books` | `/resources/library/books/<slug>` | `resources/library/books/` |
| `papers` | `/resources/library/papers/<slug>` | `resources/library/papers/` |
| `reports` | `/resources/library/reports/<slug>` | `resources/library/reports/` |
| `declarations` | `/resources/library/declarations/<slug>` | `resources/library/declarations/` |
| `articles` | `/resources/library/articles/<slug>` | `resources/library/articles/` |
| `standards` | `/resources/library/standards/<slug>` | `resources/library/standards/` |
| `publications` | `/resources/library/publications/<slug>` | `resources/library/publications/` |
| `observations` | `/research/observations/<slug>` | `research/observations/` |
| `insights` | `/research/insights/<slug>` | `research/insights/` |
| `hypotheses` | `/research/hypotheses/<slug>` | `research/hypotheses/` |
| `works` | `/resources/works/<slug>` | `resources/works/` |
| `people` | `/people/<slug>` | `people/` |
| `organizations` | `/organizations/<slug>` | `organizations/` |
| `conventions` (docs) | `/docs/conventions/<slug>` | `docs/conventions/` |
| `schemas` (docs) | `/docs/schemas/<slug>` | `docs/schemas/` |
| `contributing` (docs) | `/docs/contributing/<slug>` | `docs/contributing/` |
| `guides` (docs) | `/docs/guides/<slug>` | `docs/guides/` |
| `licensing` (docs) | `/docs/licensing/<slug>` | `docs/licensing/` |

Future library entities (`podcasts`, `podcast-episodes`, `videos`, `courses`, `posts`) get their own templates and folders when first content lands. Our own reports (lightpaper, whitepaper, position paper, model paper, pilot report) are kinds of `works`; reports by others are library items in `reports`. Our own manifesto is a work too; manifestos, charters and open letters by others are library items in `declarations`.

## Singletons

- `resources/works/manifesto.md` → `/resources/works/manifesto` (the short link `/manifesto` redirects to it)
- `CONTRIBUTING.md` → `/contributing`

Both use the `plain-page` template.

## Templates

The active set lives at `templates/`; superseded versions sit in `templates/_archive/`. See [`docs/conventions/templates-and-versioning.md`](./docs/conventions/templates-and-versioning.md) for the convention.

## Content workflow

1. Pick the template that matches what you're writing - see [`docs/conventions/taxonomy.md`](./docs/conventions/taxonomy.md).
2. Copy the latest `templates/template-<entity>-v<X.Y.Z>.md` to the right folder under its real slug.
3. Fill in the frontmatter (`template`, `template_version`, `collection`, plus per-template fields) and the body.
4. For drafts, set `status: published, stage: draft` - the website renders a WIP banner.
5. Open a PR.

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the full PR-based contribution flow.

## Wikilinks

Link concepts (glossary anchors) **bare**; link everything else with **qualified paths**:

```markdown
The [[coordination]] concept by [[people/jane-doe|Jane Doe]],
introduced in [[resources/library/papers/smith-network-coordination-2022|Smith (2022)]], shows
how [[network-effects|network effects]] can drive open systems.
```

In frontmatter arrays, use bare slugs - the collection is implicit from the field name:

```yaml
sources: [smith-network-coordination-2022]
authors: [jane-doe]
tags: [antirival-goods, network-effects, sharing-economy]
```

See [`docs/conventions/wikilinks.md`](./docs/conventions/wikilinks.md) for the full convention.

## License

© 2025-2026 DePalma Workwear Limited. This work is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). See [`LICENSE`](./LICENSE).

Contributions are accepted under the same license (inbound = outbound). See [`CONTRIBUTING.md`](./CONTRIBUTING.md).
