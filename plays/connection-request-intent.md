# Connection-request intent

**Use case:** Judge an incoming invitation message and decide whether it belongs on a buyer review list.  
**Status:** Proposed workflow. Not a tested network integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** Invitations export.  
**Code first:** Only incoming rows with a message go to Jev.

## Inputs

- what we sell
- invitation message

## Judgment

**Intent — Choice.** What is this invitation trying to do?

| Label | Criterion |
|---|---|
| `pitching_us` | Offering a service, product, or partnership to us |
| `potential_buyer` | Describing a problem we solve, or asking about the offer |
| `peer_or_community` | Networking, a shared event, or a peer note without a buy or sell ask |
| `recruiting_or_job` | Hiring, a job search, or a role discussion |
| `unclear` | The message is too short, generic, or mixed to place |

Close boundaries:

- `potential_buyer` versus `pitching_us`: a buyer describes their problem; a pitch offers help to us.
- `peer_or_community` versus `unclear`: a meetup mention is `peer_or_community`; “I would like to join your network” is `unclear`.
- `potential_buyer` versus `peer_or_community`: community talk without a buying problem is not a buyer.

Unclear case: “I would like to join your network.”

**Worth a reply — Noul.** Would a person reasonably reply to this invitation?

| Value | Criterion |
|---|---|
| True | The message has a specific ask, problem, or context that a person could answer |
| False | The message is generic, empty, or does not invite a useful reply |

Close boundary: a described buying problem is true. A blank or stock network request is false.

Unclear case: a short note that might be a buyer or a peer, with no problem and no pitch.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing message | `human_review` |
| 2 | Intent `unclear`, or confidence below 0.70 | `human_review` |
| 3 | `pitching_us` | Keep off the buyer review list |
| 4 | `potential_buyer` with confidence at or above 0.70 | Buyer review list, ordered by worth-a-reply |
| 5 | `peer_or_community` or `recruiting_or_job` | `human_review` if a reply is proposed; otherwise leave off the buyer list |

Do not auto-reply. `send` stays false.

## Human review

Short generic invites, peer notes, pitches written to sound like buyers, and unclear worth-a-reply cases.

## Scenario

**Label: fictional.**

| Fictional invitation | Intended handling |
|---|---|
| Describes a buying problem we solve | Buyer review list |
| Offers a service to us | Not a buyer |
| Mentions a recent industry meetup | `human_review` if confidence is low |
| “I would like to join your network.” | `unclear` → `human_review` |
