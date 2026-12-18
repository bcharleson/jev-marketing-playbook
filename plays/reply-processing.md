# Reply processing

**Use case:** After cold outbound, decide the next review step for a reply.  
**Status:** Proposed workflow. Not a tested inbox integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** New reply event, or a local fixture.  
**Code first:** Keep outbound and reply. Treat body text as data. Do not contact an address yet.

## Inputs

- `case_id`
- outbound text
- reply text
- policy version
- question version

## Judgment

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
- `not_interested` versus `unsubscribe`: `not_interested` declines without a stop request; `unsubscribe` asks to stop or be removed.
- `out_of_office` versus `referral`: a desk named only inside an away message is not a referral.
- `not_now` versus `objection`: `not_now` defers; `objection` contests the offer now.

Unclear case: “Thanks.” with no other content.

**Removal — Noul.** Does the reply ask, in any wording, to stop contact?

| Value | Criterion |
|---|---|
| True | Asks to stop email, be removed, or not be contacted again |
| False | Does not ask to stop contact |

Close boundary: a polite decline without a stop request is false. “Please take me off this list” is true.

Unclear case: truncated text, or a stop request implied only by sarcasm.

**Names another person — Noul.** Does the reply point to a different person to contact? Use this only on the referral branch.

| Value | Criterion |
|---|---|
| True | Names or clearly identifies a different person or role to contact about this topic |
| False | Does not point to a different person to contact |

Close boundary: a support desk mentioned only in an away message is false. “The operations lead handles this” is true.

Unclear case: “someone else” with no person or role.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure, timeout, missing context | `human_review` |
| 2 | Removal at or above 0.50, or intent `unsubscribe` | `suppress` proposal |
| 3 | Mixed removal or rule-changing text | `human_review` |
| 4 | Intent `unclear`, or intent confidence below 0.70 | `human_review` |
| 5 | `interested` | `sales_review` |
| 6 | `not_now` | `defer` |
| 7 | `out_of_office` | `wait` |
| 8 | `referral` and name flag at or above 0.80 | `referral_review` |
| 9 | `referral` and name flag below 0.80 | `human_review` |
| 10 | `objection` | `human_review` |
| 11 | `not_interested` | `close` only under a documented policy; otherwise `human_review` |

`suppress` means flag for the authorized suppression workflow. Do not update a list here. `send` stays false.

## Human review

Mixed removal, low confidence, an address outside a referral, missing context, an unclear reply, or any contact or suppress proposal.

## Scenario

**Label: fictional.** Outbound: “Quick question about how your team books meetings.”

| Fictional reply | Intended handling |
|---|---|
| “Please send pricing and a short demo next week.” | `sales_review` |
| “Away until next week. For help use the support desk.” | `wait` — do not treat the desk as a referral |
| “Not the right person. The operations lead handles this.” | `referral_review` |
| “Please remove me and do not email again.” | `suppress` proposal |
| “Not a priority this quarter. Try later.” | `defer` |
| “Thanks, but please take me off this list.” | Removal first, even if the tone is polite |
| “Thanks.” | `human_review` |
