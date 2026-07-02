---
task: SO-YYYYMMDD-<slug>
stage: <stage>
verdict: pending
date: YYYY-MM-DD
---

# Human Review — <project>

Use this sheet to make decisions without reading every intermediate artifact.

## Verdict

Choose one (canonical tokens recorded in frontmatter and history):

- [ ] Approved (`approved`) — promote to next stage
- [ ] Approved with changes (`approved-with-changes`) — promote; changes carried as caveats into the next stage's notes
- [ ] Rejected (`rejected`) — stage repeats with a corrected brief (`/specops:brief --amend`)
- [ ] Needs evidence — no verdict recorded; gate stays `pending-review`

Reason in one sentence:

```md

```

## Decisions

| Item | Decision | Note |
| --- | --- | --- |
| ITEM-01 | approve / change / remove / sensitive / unclear | |
| ITEM-02 | approve / change / remove / sensitive / unclear | |
| ITEM-03 | approve / change / remove / sensitive / unclear | |

## Options

Choose one:

- [ ] Option A
- [ ] Option B
- [ ] Option C
- [ ] Other:

```md

```

## Evidence Check

- [ ] I understand what is being validated.
- [ ] The evidence is concrete enough.
- [ ] Sensitive information is not exposed.
- [ ] The next step is small enough.

## Questions / Changes

```md

```

## Next Allowed Action

- [ ] Write implementation brief
- [ ] Ask agent to revise spec
- [ ] Run validation
- [ ] Stop / park
