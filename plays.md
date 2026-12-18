# Marketing plays

**For:** An agent adapting one use case at a time.  
**Sending, posting, and ad-spend changes:** Disabled.

Each linked file is a standalone proposed play. Expected routes are human-defined illustrations. These files contain no saved model scores and do not claim tested integrations.

Do not reuse one play's labels on another play's schema.

See [README.md](README.md) for shared rules and [criteria.md](criteria.md) for how to write a judgment.

## Index

| Use case | File |
|---|---|
| Reply processing after cold outbound | [plays/reply-processing.md](plays/reply-processing.md) |
| Paid ads review | [plays/paid-ads-review.md](plays/paid-ads-review.md) |
| Inbound form routing | [plays/inbound-form-routing.md](plays/inbound-form-routing.md) |
| Quiet deal review | [plays/quiet-deal-review.md](plays/quiet-deal-review.md) |
| Job-change interpretation | [plays/job-change-interpretation.md](plays/job-change-interpretation.md) |
| Social-signal triage | [plays/social-signal-triage.md](plays/social-signal-triage.md) |
| Personalization fact-check | [plays/personalization-fact-check.md](plays/personalization-fact-check.md) |
| Follow-up template choice | [plays/follow-up-template-choice.md](plays/follow-up-template-choice.md) |
| Connection-request intent | [plays/connection-request-intent.md](plays/connection-request-intent.md) |

## Agent instruction

```text
Pick one play file from the index.
Copy its inputs, criteria, routes, and review rules.
Adapt the owner's language and thresholds.
Label fictional examples.
Keep send=false, post=false, and spend_change=false.
Route ambiguity to a person.
Do not open, print, or hardcode a key.
```

Thresholds in the play files are example starting policy, not measured accuracy. Routing is deterministic: apply the first matching row.

## Limits

- These plays do not authorize sending, posting, contacting, suppressing, or changing ad spend.
- Thresholds are example starting policy, not measured accuracy.
- Fictional scenarios cannot establish production results.
- No key is included. Credential setup is described in [README.md](README.md).
