---
type: concept
title: {{TITLE}}
anchor: {{ANCHOR_SOURCE_FILE}}       # the single most representative file; the full set goes under # Files
tags: [{{TAGS}}]
timestamp: {{ISO_DATE}}
---

<!--
  OKF concept document. Documents ONE part of the domain that ALREADY EXISTS
  (read from the code) plus what the human tells you is missing.
  Never invent behavior. If unknown, say "unknown" — do not guess.
  Concept ID = this file's path minus .md (e.g. domain/matching).

  LINK RULE: a real path containing (), [], or spaces breaks plain markdown link
  syntax — wrap the TARGET in angle brackets: [label](<../../app/(app)/x/[id]/p.tsx>).
  Next.js App Router repos hit this constantly. Targets without those chars need no wrapping.

  A concept usually spans several files. Use `anchor:` for the one most
  representative file; list the whole set under # Files below.
-->

# How it works today

{{PLAIN_DESCRIPTION_OF_CURRENT_BEHAVIOR}}

# Files

Real files this concept spans (source of truth — linked, never copied):

- [{{FILE_LABEL}}]({{RELATIVE_PATH}}) — {{WHAT_IT_OWNS}}
- [{{ROUTE_LABEL}}](<{{RELATIVE_PATH_WITH_PARENS_OR_BRACKETS}}>) — {{WHAT_IT_OWNS}}

# Schema

Tables / types / data this touches:

- {{TABLE_OR_TYPE}} — {{ROLE}} (`{{MIGRATION_OR_FILE}}`)

# Examples

{{CONCRETE_EXAMPLE_OR_FLOW}}

# Links

- Feeds / is-used-by: [{{OTHER_CONCEPT}}]({{OTHER_CONCEPT}}.md)
- Related feature: [{{FEATURE}}](../objective/features/{{FEATURE}}.md)

# Open questions

- {{WHAT_IS_STILL_UNKNOWN_OR_UNVERIFIED}}
