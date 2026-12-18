---
name: jev-marketing
description: Drafts Jev marketing judgments, criteria, deterministic routes, and human-review rules from the open-source playbook. Use when designing or reviewing a Jev marketing play, cold outbound, reply processing, paid ads review, or a related marketing routine. This is a draft pattern, not a tested fleet integration. Never send, post, change spend, connect accounts, or execute on its own.
disable-model-invocation: true
---

# Jev marketing

Draft pattern only. This skill is not a tested fleet integration, live Jev run, or account connection.

Read the reviewed playbook before drafting:

- [README.md](../../../README.md) — shared rules, proposed versus tested, credentials
- [criteria.md](../../../criteria.md) — how to write Jev questions and criteria
- [routine.md](../../../routine.md) — code-orchestrated routine shape
- [plays.md](../../../plays.md) — index of standalone plays, including cold outbound, reply processing, and paid ads
- [LICENSE](../../../LICENSE) — MIT license

## Instructions

1. Read `README.md`, `plays.md`, and the requested play file.
2. Design criteria from [criteria.md](../../../criteria.md). For each judgment, write the question, each Choice label or Noul true/false criterion, close boundaries, and an unclear case.
3. Keep routing deterministic. Put example thresholds in the router. Apply the first matching row. Treat cutoffs as starting policy, not measured accuracy.
4. Use only fictional examples, labeled as fictional. Do not invent model scores, speed, cost, accuracy, or production lift.
5. Route low confidence, mixed evidence, missing context, or an unclear case to `human_review`.
6. Keep `send=false`, `post=false`, and `spend_change=false`.
7. Do not send, post, change spend, connect accounts, open secrets, call APIs, or execute on its own.
8. Treat orchestrators, inboxes, CRMs, and ad platforms as proposed workflows unless a connection has been tested.

## Criteria design

Start from the action a person would take. Split judgments when two outcomes need different actions. Keep thresholds out of the Jev question.

## Fictional example

**Label: fictional.** Cold outbound reply: “Not me. The pipeline owner handles this.”

Intended draft path: judge intent, removal, and whether another person was named; if the play routes to `referral_review`, hold it for a person. Do not contact anyone.

Full scenarios live in the play files linked from [plays.md](../../../plays.md). Reply processing is [plays/reply-processing.md](../../../plays/reply-processing.md).

## Output

Return inputs, criteria, close boundaries, unclear cases, ordered routes, review cases, fictional labels, and side effects disabled. Note that this skill is a draft pattern, not a tested fleet integration.
