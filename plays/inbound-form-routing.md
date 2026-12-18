# Inbound form routing

**Use case:** Route a submitted form to a review queue.  
**Status:** Proposed workflow. Not a tested form or CRM integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** Form submit.  
**Code first:** Read role, company size, message, and the written routing policy.

## Inputs

- `routing_policy`
- role, company size, message

## Judgment

**Route — Choice.** Which review queue fits this form?

| Label | Criterion |
|---|---|
| `account_executive` | A likely buyer who matches the policy and is ready for a sales conversation |
| `sdr_qualify` | A possible buyer who still needs qualification |
| `nurture` | Interested later, browsing, or not ready for a sales conversation |
| `partner_or_vendor` | Offering a service, partnership, or product to us |
| `junk` | Spam, empty pitch with no request, or unrelated noise |
| `unclear` | Role, size, or message is too thin or mixed to place |

Close boundaries:

- `account_executive` versus `sdr_qualify`: `account_executive` matches the buyer policy and asks for a next sales step; `sdr_qualify` may be a buyer but leaves fit or timing open.
- `sdr_qualify` versus `nurture`: `sdr_qualify` has a current problem to qualify; `nurture` is looking later.
- `partner_or_vendor` versus buyer routes: a form that sells to us is `partner_or_vendor`, even if the writer is polite.

Unclear case: role and company size are blank, and the message is “Hello.”

**Urgency — Score.** How soon does the writer need a response?

| Level | Criterion |
|---|---|
| 1 browsing | Looking around with no current need |
| 2 exploring | Comparing options without a near-term decision |
| 3 acting this period | Working toward a decision in the current period |
| 4 needs something now | Asks for a meeting, quote, or help immediately |

Close boundaries:

- browsing versus exploring: browsing has no stated evaluation; exploring is comparing options.
- acting this period versus needs something now: acting this period has a current project; needs something now asks for an immediate next step.

Unclear case: the message has no timing language and no request.

**Vendor pitch — Noul.** Is the writer trying to sell to us rather than buy?

| Value | Criterion |
|---|---|
| True | The form offers a service, product, partnership, or agency work to us |
| False | The form is from a possible buyer, partner inquiry that is not a sales pitch, or other non-selling request |

Close boundary: “We help teams like yours with content” is true. “We need help with outbound” is false.

Unclear case: the writer asks to “explore a collaboration” with no buy or sell signal.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure, missing policy, or blank required fields | `human_review` |
| 2 | Route `unclear`, or route confidence below 0.70 | `human_review` |
| 3 | Vendor pitch at or above 0.85 | `partner_inbox` review |
| 4 | Vendor pitch disagrees with a buyer route | `human_review` |
| 5 | `junk` and confidence at or above 0.90 | `discard` proposal |
| 6 | `account_executive` and urgency at the top example level | `ae_now` review |
| 7 | Otherwise | Chosen route as a proposal |

No route sends a reply. `send` stays false.

## Human review

Low confidence, blank role or size, an unclear form, or a vendor flag that disagrees with the route.

## Scenario

**Label: fictional.** Policy: sell outbound help to mid-size B2B teams.

| Fictional form | Intended handling |
|---|---|
| Sales lead: missed pipeline, needs a partner soon | `ae_now` review |
| Agency offering white-label content | Person reviews as a vendor pitch |
| “Just looking at options for later.” | `nurture` if confidence is high; otherwise `human_review` |
| Role and size blank; message: “Hello.” | `human_review` |
