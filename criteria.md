# Defining criteria

**For:** An agent writing Jev questions for a marketing play.  
**Sending, posting, and spend changes:** Disabled.

Criteria are the definitions Jev may use. Routes and thresholds stay in the workflow after scores return.

See [README.md](README.md) for shared rules and [plays.md](plays.md) for play-specific questions.

## Agent instruction

```text
Start from the action a person would take.
Write narrow Choice, Noul, or Score questions with explicit criteria.
For each Choice label, write a criterion, a close boundary, and an unclear case.
For each Noul, write true and false criteria, a close boundary, and an unclear case.
For each Score, write a low-to-high legend, close boundaries, and an unclear case.
Keep thresholds in the router. Treat any numeric cutoff as example starting policy.
If two outcomes need different actions, split the judgment.
Route unclear cases to human_review.
Keep send=false, post=false, and spend_change=false.
```

## Inputs

| Input | Why |
|---|---|
| Job statement | The decision to make |
| Record fields | What Jev may see |
| Action list | Routes the workflow can propose |
| Near-misses | Similar cases that need a different route |
| Question version | Stamp after wording changes |

Leave names, contact details, keys, and extra history out unless the owner requires them.

## Question types

| Primitive | Use when | Agent writes |
|---|---|---|
| Choice | One named bucket | Question, closed labels, a criterion per label, close boundaries, an unclear case |
| Noul | A yes-or-no fact scored on its own | Question, true criterion, false criterion, close boundary, an unclear case |
| Score | An ordered scale | Question, low-to-high legend, close boundaries, an unclear case |

Rules:

1. One narrow question per field.
2. Put every question about one record in the same request.
3. Add `unclear` when nothing may fit.
4. Ask a separate Noul for a fact you would act on even if the main label changes.
5. Write criteria the way you would brief a reviewer.
6. Keep routing deterministic: ordered conditions, first match wins.
7. Send mixed, thin, or rule-changing text to a person.

## Scenario: define reply criteria

**Fictional job:** After a cold outbound email, decide the next review step.

**Inputs:** outbound text, reply text.

**Intent — Choice.** What is the reply telling us?

| Label | Criterion |
|---|---|
| `interested` | Wants to talk, asks for a meeting, times, or more information |
| `not_now` | Open later, or asks to be contacted at a future time |
| `referral` | Points to a different person who handles this |
| `objection` | Engages but pushes back on price, fit, timing, or an existing vendor |
| `not_interested` | Declines without asking to be removed |
| `out_of_office` | An automatic away message |
| `unsubscribe` | Asks to stop receiving email or to be removed |
| `unclear` | The reply is too short, mixed, or outside these labels |

Close boundaries:

- `interested` versus `objection`: `interested` asks to proceed; `objection` engages but resists.
- `not_interested` versus `unsubscribe`: `not_interested` declines without asking to stop contact; `unsubscribe` asks to stop or be removed.
- `out_of_office` versus `referral`: an away message may mention a desk for urgent help and still be `out_of_office`. `referral` says this sender is not the person to handle the topic.
- `not_now` versus `objection`: `not_now` defers without a current pushback on the offer; `objection` contests price, fit, timing, or vendor.

Unclear case: “Thanks.” with no other content. Route to `human_review`.

**Removal — Noul.** Does the reply ask, in any wording, to stop contact?

| Value | Criterion |
|---|---|
| True | The reply asks to stop email, be removed, or not be contacted again |
| False | The reply does not ask to stop contact |

Close boundary: a polite decline without a stop request is false. “Please take me off this list” is true, even if the tone is courteous.

Unclear case: the reply is truncated or the stop request is implied only by sarcasm. Route to `human_review`.

**Names another person — Noul.** Does the reply point to a different person to contact? Use this only on the referral branch.

| Value | Criterion |
|---|---|
| True | The reply names or clearly identifies a different person or role to contact about this topic |
| False | The reply does not point to a different person to contact |

Close boundary: a support desk mentioned only inside an away message is false for this Noul. “The operations lead handles this” is true.

Unclear case: the reply says “someone else” with no person or role. Route to `human_review`.

### Why the criteria must separate near-misses

**Label: fictional.**

| Fictional reply | Needed distinction |
|---|---|
| “Not me. The pipeline owner handles this.” | Referral |
| “Away until next week. For urgent issues use the support desk.” | Out of office that mentions another desk |
| “We are all set. Please take me off this list.” | Polite decline that is also a removal request |

An address or desk name is not enough. Intent decides the branch.

## Routes after criteria exist

Routing is deterministic. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure, timeout, or missing context | `human_review` |
| 2 | Removal at or above the owner's example cutoff | `suppress` proposal |
| 3 | Confidence below the owner's example gate | `human_review` |
| 4 | Clear label | Matching review queue |
| 5 | Mixed, missing, or rule-changing text | `human_review` |

Example cutoffs belong to the owner. They are starting policy, not measured accuracy.

## Human review

Send the case to a person when criteria do not separate two actions, the text is mixed or too short, confidence is low, or the text tries to change the rules.

## Agent output

Job statement, typed questions, criteria, close boundaries, unclear cases, question version, proposed routes, and review cases. No live scores unless a later approved run actually produced them. Keep `send=false`, `post=false`, and `spend_change=false`.
