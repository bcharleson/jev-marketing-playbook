# Follow-up template choice

**Use case:** Choose a human-written follow-up template for a cold-outbound thread.  
**Status:** Proposed workflow. Not a tested sending integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), [reply-processing.md](reply-processing.md), and [README.md](../README.md).

**Trigger:** Cold outbound thread needs a next step.  
**Code first:** Run reply processing first. Supply days since last message. Keep templates human-written.

## Inputs

- thread
- template names
- days since last message, from code

## Judgment

**Next step — Choice.** Which follow-up action fits this thread?

| Label | Criterion |
|---|---|
| `bump` | No reply yet, and a short reminder is the next step |
| `case_study` | The thread is still open, and a relevant example is the next step |
| `breakup` | Several unanswered follow-ups have already gone out |
| `answer_manually` | The other party asked a specific question that a template cannot answer |
| `stop` | The other party declined, opted out, or said they handle this in-house |
| `unclear` | The thread is mixed, incomplete, or does not fit these labels |

Close boundaries:

- `bump` versus `breakup`: `bump` follows a first unanswered email; `breakup` follows several unanswered follow-ups.
- `answer_manually` versus `bump`: a specific question is `answer_manually`, even if a template exists.
- `stop` versus `breakup`: a decline or opt-out is `stop`, not another follow-up.

Unclear case: the thread contains both a question and an opt-out.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing thread | `human_review` |
| 2 | `stop` | `stop` |
| 3 | `answer_manually`, `unclear`, or confidence below 0.60 | `human_review` |
| 4 | Otherwise | Propose the named template; do not send |

## Human review

Low confidence, a specific question, an unclear thread, or any opt-out that should already have been suppressed.

## Scenario

**Label: fictional.**

| Fictional thread | Intended handling |
|---|---|
| One email, no reply, a few days later | `bump` proposal; unsent |
| “How do you usually help with that?” | `answer_manually` or `human_review` if confidence is low |
| A specific compliance question | `answer_manually` |
| Several unanswered follow-ups | `breakup` if confidence is high; otherwise `human_review` |
| “We handle this in-house.” | `stop` |
| A question plus “please remove me.” | `human_review`; removal handling comes first |
