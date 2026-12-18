# Paid ads review

**Use case:** Review an ad draft, creative check, or proposed budget change.  
**Status:** Proposed workflow. No ad platform is connected in this folder.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** New ad draft, scheduled creative check, or a proposed budget change.  
**Code first:** Load the draft, landing-page claims, audience policy, and current budget. Do not change spend.

## Inputs

- `ad.headline`, `ad.body`, `ad.cta`
- `landing_page_claims`
- `audience_policy`
- `campaign_goal`
- current budget and any proposed budget change, from code
- spend policy, from the owner

## Judgment

**Claim support — Choice.** Do the facts in `landing_page_claims` support the ad?

| Label | Criterion |
|---|---|
| `supported` | The landing page states or clearly implies the ad claim |
| `contradicted` | The landing page conflicts with the ad claim |
| `unsupported` | The landing page does not mention the claim |
| `unclear` | The ad or landing-page text is too thin or mixed to tell |

Close boundaries:

- `supported` versus `unsupported`: implication must be clear from the landing-page text. A related product mention is not enough for a specific numeric or outcome claim.
- `contradicted` versus `unsupported`: `contradicted` conflicts; `unsupported` is silent.

Unclear case: the ad claim is a slogan with no checkable fact.

**Audience fit — Choice.** Given `audience_policy`, does this ad target the intended buyer?

| Label | Criterion |
|---|---|
| `fit` | The audience matches the stated buyer |
| `too_broad` | The audience includes many people outside the buyer |
| `wrong_audience` | The audience is a different group from the buyer |
| `unclear` | The targeting text is too thin to tell |

Close boundaries:

- `fit` versus `too_broad`: `fit` stays inside the stated buyer; `too_broad` adds large groups the policy excludes.
- `too_broad` versus `wrong_audience`: `too_broad` still includes the buyer; `wrong_audience` targets a different group.

Unclear case: audience text is only “everyone interested in growth.”

**Policy risk — Noul.** Does the ad make a guarantee, use a restricted claim, or pressure a sensitive topic?

| Value | Criterion |
|---|---|
| True | The ad guarantees an outcome, uses a restricted claim, or pressures a sensitive topic |
| False | The ad makes none of those moves |

Close boundary: a specific outcome promise such as “guaranteed double revenue” is true. A product description without a guarantee is false.

Unclear case: the ad uses urgent language that may or may not be a guarantee.

**Spend change requested — Noul.** Does this record ask to raise, lower, pause, or reallocate budget? Code can also set this from the payload. Jev is useful when the request is written in prose.

| Value | Criterion |
|---|---|
| True | The record asks to raise, lower, pause, or reallocate budget, or to launch or stop spend |
| False | The record does not ask to change spend |

Close boundary: “Raise the daily budget” is true. A creative-only review with no budget language is false.

Unclear case: “Let’s be more aggressive” with no budget figure or pause language.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing landing-page claims | `human_review` |
| 2 | Any judgment `unclear`, or confidence below the owner's example gate | `human_review` |
| 3 | `contradicted` or `unsupported` | `rewrite` |
| 4 | Policy-risk at or above the owner's example cutoff | `human_review` |
| 5 | `wrong_audience` or `too_broad` | `human_review` |
| 6 | Any spend change | `spend_review` — a person decides; no automatic change |
| 7 | Supported claim, audience `fit`, low policy risk, no spend change | `ready_for_owner_review` |

`ready_for_owner_review` is not permission to publish the ad. `spend_change` stays false.

## Human review

Budget changes, policy-risk near the cutoff, claim mismatch, thin targeting, unclear judgments, or any proposal to launch or pause a campaign.

## Scenario

**Label: fictional.** Audience policy: B2B operations leaders at mid-size companies. Landing page: “Meeting-booking software for operations teams.”

| Fictional ad or request | Intended handling |
|---|---|
| Headline: “Book more meetings with operations teams.” Audience: operations leaders. | `ready_for_owner_review` if other gates pass |
| Headline: “Guaranteed double revenue this month.” Landing page has no such claim. | `rewrite` or `human_review` for policy risk |
| Same product ad, audience: students and job seekers. | `human_review` for wrong audience |
| Note: “Raise the daily budget and launch tonight.” | `spend_review`; `spend_change` stays false |
| Audience: “everyone interested in growth.” | `human_review` |
