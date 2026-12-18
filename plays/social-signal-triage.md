# Social-signal triage

**Use case:** Triage an approved public post for engage, monitor, or ignore review.  
**Status:** Proposed workflow. Not a tested social-platform integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** Keyword hit or scheduled scan of approved public posts.  
**Code first:** Collect post text from an allowed source.

## Inputs

- what we sell
- post source, title, body

## Judgment

**Action — Choice.** What should a person do with this post?

| Label | Criterion |
|---|---|
| `engage` | The post shows a problem we solve, or a buyer asking for help |
| `monitor` | The post is relevant enough to watch, but not a clear engage case |
| `ignore` | The post is unrelated, self-promotional, or outside the offer |
| `unclear` | The post is too thin or mixed to place |

Close boundaries:

- `engage` versus `monitor`: `engage` has a current problem or ask; `monitor` is topical without a clear opening.
- `ignore` versus `monitor`: an unrelated job post is `ignore`; an open industry debate may be `monitor` or `human_review`.

Unclear case: a one-word post with a matching keyword and no context.

**Author is buyer — Noul.** Is the author a likely buyer for what we sell?

| Value | Criterion |
|---|---|
| True | The author appears to be a buyer or evaluator for the offer |
| False | The author appears to be a vendor, job seeker, or other non-buyer |

Close boundary: a founder describing the problem we solve is true. A vendor promoting a template pack is false.

Unclear case: the author role is missing and the post does not show a buying problem.

**Self-promotion — Noul.** Is the post mainly promoting the author’s own product, service, or content?

| Value | Criterion |
|---|---|
| True | The post’s main purpose is to promote the author’s offer or content |
| False | The post is mainly a question, problem, debate, or other non-promotional note |

Close boundary: “Download our template pack” is true. “Our outbound gets no replies” is false.

Unclear case: a problem statement that ends with a soft product mention.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing post text | `human_review` |
| 2 | Action `unclear`, or action confidence below 0.60 | `human_review` |
| 3 | Self-promotion at or above 0.80 | `ignore` |
| 4 | `engage` and buyer flag at or above 0.60 | `engage` review; a person writes any reply |
| 5 | `ignore` | `ignore` |
| 6 | Otherwise | `monitor` |

`post` stays false. Do not publish a reply.

## Human review

Low confidence, debate posts, unclear posts, or any proposed public reply.

## Scenario

**Label: fictional.**

| Fictional post | Intended handling |
|---|---|
| Founder: our outbound gets no replies; considering an agency | `engage` review |
| Vendor template pack promotion | `ignore` |
| Open debate: is outbound still worth it? | `human_review` if confidence is low |
| Job post for an unrelated role | `ignore` |
| Keyword hit with no other text | `human_review` |
