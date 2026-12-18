# Personalization fact-check

**Use case:** Check a cold-outbound first line against the source facts the writer was given.  
**Status:** Proposed workflow. Not a tested sending integration.  
**Sending, posting, and spend changes:** Disabled.

See [plays.md](../plays.md), [criteria.md](../criteria.md), and [README.md](../README.md).

**Trigger:** Draft first line ready for cold outbound.  
**Code first:** Pass the source facts the writer was given.

## Inputs

- source facts
- first line

## Judgment

**Supported — Choice.** Do the source facts support the factual claim in the first line? Ignore greetings; judge the factual claim.

| Label | Criterion |
|---|---|
| `supported` | The source facts state or clearly imply the claim |
| `contradicted` | The source facts conflict with the claim |
| `unsupported` | The source facts do not mention the claim |
| `unclear` | The first line has no checkable claim, or the source is too thin to tell |

Close boundaries:

- `supported` versus `unsupported`: a related role or company fact is not enough for a specific event the source never mentions.
- `contradicted` versus `unsupported`: a different city than the source states is `contradicted`; a funding round the source never mentions is `unsupported`.

Unclear case: “Hope you are well.” with no factual claim.

**Private life — Noul.** Does the first line mention health, family, relationships, or other personal matters, even if shared publicly?

| Value | Criterion |
|---|---|
| True | The line refers to health, family, relationships, or other personal matters |
| False | The line stays on professional facts |

Close boundary: a new regional office is false. A health update is true, even if the person posted it.

Unclear case: a line about “a big personal milestone” with no further detail.

## Routes

Example starting policy, not measured accuracy. Apply the first matching row.

| Order | Condition | Proposed route |
|---|---|---|
| 1 | Failure or missing source facts | `human_review` |
| 2 | Private-life flag at or above 0.50 | Rewrite; too personal |
| 3 | Supported `unclear`, or confidence below the owner's example gate | `human_review` |
| 4 | `supported` and confidence at or above 0.80 | Candidate line; still unsent |
| 5 | `contradicted` | Rewrite; wrong fact |
| 6 | `unsupported` | `human_review` |

`send` stays false.

## Human review

Unsupported claims, moderate-confidence contradictions, unclear lines, or any personal detail.

## Scenario

**Label: fictional.** Source: sales leader; recent post says the company opened a new regional office.

| Fictional first line | Intended handling |
|---|---|
| Congrats on opening the new regional office. | Candidate only; unsent |
| Congrats on a funding round the source never mentions. | `human_review` |
| Congrats on an office in a different city from the source. | Rewrite; `human_review` if confidence is low |
| A line about a personal health update. | Rewrite; too personal |
| Hope you are well. | `human_review` |
