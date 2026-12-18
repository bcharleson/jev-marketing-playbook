# Quiet deal review

**Use case:** Scan quiet threads and decide which sales conversations still need attention.  
**Status:** Proposed workflow. Not a tested inbox or CRM integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** Scheduled thread scan.  
**Code first:** Keep recent messages. Code already knows dates.

## Inputs

- seller description
- thread messages
- days since last message, from code

## Judgment

**Buying interest — Noul.** Does the other party show current interest in buying what we sell?

| Value | Criterion |
|---|---|
| True | The thread shows a buying problem, evaluation, pricing question, or request for help with the offer |
| False | The thread does not show current buying interest in the offer |

Close boundary: a pricing question is true. A networking note with no buying problem is false.

Unclear case: “We should talk sometime” with no topic.

**Who owes reply — Choice.** Who should send the next message?

| Label | Criterion |
|---|---|
| `me` | The other party asked something we have not answered |
| `them` | We asked something they have not answered |
| `nobody` | The thread is closed, informational, or needs no reply |
| `unclear` | The last turn is mixed, missing, or does not show who should answer |

Close boundaries:

- `me` versus `them`: look at the last unanswered ask, not at who spoke first.
- `nobody` versus `me`: a closed “thanks, we are all set” is `nobody` unless a new question remains.

Unclear case: the last message is a forwarded fragment with no ask.

**Topic — Choice.** What kind of thread is this?

| Label | Criterion |
|---|---|
| `sales_conversation` | A buying or selling discussion about the offer |
| `networking` | Relationship or community talk without a buying ask |
| `hiring_or_job` | Recruiting, a job search, or a role discussion |
| `pitch_to_me` | The other party is selling to us |
| `other` | A clear topic outside the labels above |
| `unclear` | The topic is too thin or mixed to place |

Close boundaries:

- `sales_conversation` versus `pitch_to_me`: `sales_conversation` is about them buying from us; `pitch_to_me` is about them selling to us.
- `networking` versus `sales_conversation`: networking has no buying problem or evaluation.

Unclear case: a one-line “checking in” with no prior context in the provided messages.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing thread messages | `human_review` |
| 2 | Topic `unclear`, who-owes `unclear`, or confidence below the owner's example gate | `human_review` |
| 3 | Topic is not `sales_conversation` | Leave off the sales review list |
| 4 | Topic is `sales_conversation` and buying interest meets the owner's example gate | Keep on the sales review list |
| 5 | On the sales review list and who owes reply is `me` | Put first on that list |
| 6 | Buying interest near the example gate | `human_review` |

A vendor pitch can still mean we owe a reply. Topic removes it from the sales queue. Any draft stays unsent.

## Human review

Unclear topic, buying interest near the gate, a pricing question we never answered, or mixed last turns.

## Scenario

**Label: fictional.**

| Fictional thread | Intended handling |
|---|---|
| Buyer asked for pricing, we answered vaguely, they asked for a range | We owe the next answer; any draft stays unsent |
| Buyer said they might need help; we asked a qualifying question | Waiting on them |
| Unanswered vendor pitch | Outside the sales queue |
| “We should talk sometime.” | `human_review` |
