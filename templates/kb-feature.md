---
type: feature
id: {{FEATURE_ID}}             # F-<slug>
objective: {{OBJECTIVE_ID}}
status: missing                # exists | partial | missing
sustained_by: [{{DOMAIN_CONCEPTS}}]   # e.g. [domain/matching, domain/embeddings]
---

<!--
  A feature is one piece of the objective, written as a verifiable concept.
  It is NOT the how (that is the contract in plan/). It is the WHAT + how we'd
  know it's true. Features are written/refined by specops:objetivo.
-->

# What it is

{{ONE_PARAGRAPH_WHAT_THIS_FEATURE_DOES}}

# Verifiable claim

> Given {{PRECONDITION}}, then {{OBSERVABLE_RESULT}}.

This is the acceptance shape: `given → then`. It must be checkable by a test or a
human procedure, not a subjective judgment.

# State today

`{{STATUS}}` — {{EVIDENCE_FOR_STATUS}}

What is missing to reach `exists`:

- {{GAP}}

# Edges (contracts with neighbor features)

- **Consumes:** {{WHAT_IT_NEEDS_FROM_OTHERS}}
- **Emits:** {{WHAT_OTHERS_CONSUME_FROM_IT}}

# Links

- Sustained by: [{{CONCEPT}}](../../domain/{{CONCEPT}}.md)
- Contract: [{{CONTRACT}}](../../plan/contracts/{{CONTRACT}}.md)
