# Job-change interpretation

**Use case:** Interpret a title change and decide whether a person should review outreach.  
**Status:** Proposed workflow. Not a tested connections or CRM integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** New connections export.  
**Code first:** Diff titles. Skip unchanged rows.

## Inputs

- what we sell
- previous role and company
- current role and company

## Judgment

**Change type — Choice.** What kind of role change is this?

| Label | Criterion |
|---|---|
| `moved_up` | The current title is a higher level in a related function |
| `moved_sideways` | The current title is a similar level in a different function, team, or company |
| `same_job_reworded` | The current title is the same job with different wording or abbreviation |
| `moved_down_or_unclear` | The current title is lower, or the change cannot be placed |
| `unclear` | Title text is too thin to classify |

Close boundaries:

- `moved_up` versus `same_job_reworded`: a real level change is `moved_up`; “VP” rewritten as “Vice President” is `same_job_reworded`.
- `moved_sideways` versus `moved_up`: a function change at the same level is `moved_sideways`.
- `moved_down_or_unclear` versus `unclear`: a visible demotion or mixed title is `moved_down_or_unclear`; missing function or level text is `unclear`.

Unclear case: previous title is “Lead” and current title is “Lead” with no function or company context.

**New budget owner — Noul.** Does the new role likely own budget for what we sell?

| Value | Criterion |
|---|---|
| True | The current role is likely to approve or control spend for the offer |
| False | The current role is unlikely to own that budget |

Close boundary: a sales leader after a promotion into sales leadership is true for a sales offer. An engineering director is false for that same offer.

Unclear case: the title is senior but the function is missing.

**Current role buys — Noul.** Does the current role buy what we sell?

| Value | Criterion |
|---|---|
| True | The current role is a buyer or evaluator for the offer |
| False | The current role is not a buyer for the offer |

Close boundary: use the offer description. Seniority alone is not enough.

Unclear case: the title could sit in sales or operations, and the offer is function-specific.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing titles | `human_review` |
| 2 | `same_job_reworded` | `ignore` |
| 3 | Change type `unclear` or `moved_down_or_unclear`, or change-type confidence below 0.60 | `human_review` |
| 4 | Current role buys at or above 0.60 | `reach_out` review |
| 5 | Otherwise | `ignore` |

`reach_out` is a review proposal. Do not send. The budget-owner Noul is defined for owner policy and is not used in this example route table.

## Human review

Senior title in the wrong function, thin title text, low confidence, or an unclear buyer flag.

## Scenario

**Label: fictional.** Offer: outbound help for sales teams.

| Fictional change | Intended handling |
|---|---|
| Sales manager to VP of Sales, same company | `reach_out` review |
| Abbreviated title rewritten as the same job | `ignore` |
| Engineering manager to director of engineering | `ignore` — senior, not a buyer for this offer |
| Previous title “Lead”; current title “Lead” | `human_review` |
