# Example — Minimal Commercial System

This is a sanitized example of using SpecOps to turn a vague website project into a small commercial system.

## Veredict

The project does not need "more website" first. It needs a clear offer, concrete proof, a lead capture path, and a human-operable follow-up loop.

The minimal commercial system is:

```md
Clear offer
+ concrete proof assets
+ guided diagnostic
+ lead capture with useful context
+ simple qualification
+ human follow-up
```

## Stage

`spec/review`

## Goal

Turn the website from a presentation page into a funnel that helps a visitor understand the service and become a qualified lead.

## Validation

The stage is done when:

- five proof assets are approved;
- each proof asset has a message and sensitivity risk;
- a visitor-to-lead flow exists;
- the diagnostic assistant has test cases;
- a human can operate the follow-up without a complex CRM;
- implementation can be requested with a closed brief.

## Proof Asset Inventory

| ID | Asset | What It Proves | Sensitivity | How To Show It | Status |
| --- | --- | --- | --- | --- | --- |
| PA-01 | Commercial funnel | Lead stages, conversion, and follow-up | Low | Synthetic chart | Ready for design |
| PA-02 | Operations map | Territory, coverage, points, filters | Medium | Public or synthetic data | Needs review |
| PA-03 | Diagnostic brief card | Chat ends in useful context | Low | Mock UI | Ready for design |
| PA-04 | Data pipeline | Sources to decision to action | Low | Diagram | Ready for design |
| PA-05 | Advisory roadmap | Prioritization and staged execution | Low | Timeline | Needs copy |

## Human Review Gate

The human should only decide:

- approve / change / remove / sensitive for each proof asset;
- choose the main offer line;
- choose the first pipeline tool;
- provide three diagnostic assistant test cases.

## First Implementation Brief

```md
Mode: scoped implementation.

Read:
- commercial system spec
- human review sheet

Implement only approved proof assets.
Do not invent customer data.
Use synthetic or public-safe visuals.
Do not deploy.

Return:
- diff summary
- screenshots or visual notes
- commands run
- risks or questions
```

## Stop Conditions

- Stop if real client data would be exposed.
- Stop if the offer requires capabilities the team cannot operate.
- Stop if implementation would require a full CRM before any lead is validated.
- Stop if the human review gate is incomplete.
