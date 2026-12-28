---
# --- About the entry ---
template: standards
template_version: 0.0.1
slug: spdx
title: SPDX (Software Package Data Exchange)
description: An open standard for communicating software and content licensing via short, machine-readable identifiers (e.g. `MIT`, `CC-BY-SA-4.0`).
status: published
stage: draft
is_featured: true
editor: pontus-karlsson
contributors:
- contributor: pontus-karlsson
  roles:
  - writer
created: '2026-06-03'
updated: '2026-06-03'
tags:
- license
- standard
relevance: SPDX identifiers are the vocabulary behind the per-item and library license fields across the content repo, and the source for the inline license reference.
serial: l-00001

# --- About the standard ---
steward: Linux Foundation
standard_version: 2.2.1 (ISO/IEC 5962:2021)
year: 2021
url: https://spdx.org/licenses/
work_license: Community-Spec-1.0
key_points:
- A standard for communicating software and content licensing, maintained by the Linux Foundation under the [[license:Community-Spec-1.0]] (pre-existing portions under [[license:CC-BY-3.0]]).
- Standardised as ISO/IEC 5962:2021 (based on SPDX 2.2.1) - note that ISO's own publication is copyrighted by ISO; the openly-licensed version is the one the Linux Foundation publishes.
- The SPDX License List - the identifier data we actually use - is published separately under [[license:CC0-1.0]], so the identifiers are free to reference and build on.
---

# SPDX (Software Package Data Exchange)

## Overview

SPDX is an open standard for communicating the licensing of software and content
using short, unambiguous identifiers - for example `MIT`, `Apache-2.0`, or
`CC-BY-SA-4.0`. The identifier list is maintained by the Linux Foundation and
published at <https://spdx.org/licenses/>. The specification has also been
standardised as ISO/IEC 5962:2021 (based on SPDX 2.2.1); that ISO publication is
copyrighted by ISO, whereas the openly-licensed specification is the one the
Linux Foundation publishes.

We catalogue and link to SPDX - we don't host it. The canonical identifier list
always lives upstream.

## Notes

SPDX has two licensing layers worth keeping straight. The **specification** is
provided under the [[license:Community-Spec-1.0]] (with pre-existing
portions under [[license:CC-BY-3.0]]) - that's the `work_license` recorded above. The **SPDX
License List data** (the identifiers themselves) is published separately under
[[license:CC0-1.0]], which is why we're free to map identifiers to labels and links in the
website's renderer without further permission.

## Related

- Glossary: [[spdx|SPDX]]
- Convention: [[docs/licensing/licensing|Licensing]]
