# Jev marketing playbook

**Status:** Open-source review copy. Workflows in this folder are proposed.  
**Sending, posting, and ad-spend changes:** Disabled.  
**Consumer:** An agent may read these files. That is a possible use, not a verified integration.

A marketing routine is a scheduled or event-driven workflow. Code calls tools and prepares the record. Jev answers a narrow judgment question and returns typed probabilities. The workflow then applies explicit criteria and routes. A person reviews ambiguity.

This folder is a generic playbook for that pattern. Scenarios are fictional illustrations of intended routes. They are not measured results.

## Files

| File | Use |
|---|---|
| [criteria.md](criteria.md) | How to define Jev questions and criteria |
| [routine.md](routine.md) | Code-orchestrated routine shape |
| [plays.md](plays.md) | Index of standalone plays, including cold outbound, reply processing, and paid ads |
| [.grok/skills/jev-marketing/SKILL.md](.grok/skills/jev-marketing/SKILL.md) | Draft agent skill that points to this playbook |
| [LICENSE](LICENSE) | MIT license |

## Agent brief

```text
Read README.md, plays.md, and the requested play file.
Adapt inputs, criteria, routes, and human-review rules to the owner's language.
Use only fictional or owner-approved data.
Keep send=false, post=false, and spend_change=false.
Route ambiguity to a person.
Do not open secrets, use private records, call APIs, connect accounts, send, post, change ad spend, commit, or publish.
Treat orchestrators, ad platforms, and inboxes as proposed workflows unless a connection has been tested.
Do not invent model scores, speed, cost, accuracy, or production lift.
```

## Shared rules

1. Code does lookups, diffs, dates, and IDs.
2. Jev answers one narrow judgment at a time.
3. Thresholds live in the router. Example cutoffs in these files are starting policy, not measured accuracy.
4. Low confidence, mixed evidence, or missing context goes to `human_review`.
5. A proposed route is not permission to send, post, contact, suppress, or change spend.

## Proposed versus tested

| Item | Status in this folder |
|---|---|
| Play definitions, criteria, and routes | Proposed workflow |
| Fictional scenarios | Illustrations only |
| Inbox, CRM, ad-platform, or orchestrator connection | Not tested here |
| Live Jev run | Not included |
| Credential configuration | Explained below; no key is included |
| Draft skill at `.grok/skills/jev-marketing/SKILL.md` | Draft pattern only; not a tested fleet integration |

Every example in this folder is fictional and generic.

## Secure credential configuration

This playbook does not include, print, or require a live key.

When an owner later connects Jev or another service:

1. Store the secret in an environment variable or a secret manager the owner controls.
2. Reference the variable name in configuration, for example `JEV_API_KEY`. Do not write the value into these files, examples, logs, or prompts.
3. Keep secret files out of version control.
4. An agent reading this playbook must not open secret files, print keys, or copy credentials into a prompt.
5. Connection is a later, separately approved step. This folder does not include a live key or a tested connection.

Side-effect flags stay off until a person separately approves them:

```text
sendEnabled: false
postEnabled: false
spendChangeEnabled: false
```

## Skill and license

The draft skill at [.grok/skills/jev-marketing/SKILL.md](.grok/skills/jev-marketing/SKILL.md) tells an agent how to use this playbook. It covers criteria design, fictional examples, deterministic routes, uncertainty, and human review. It must not send, post, change spend, connect accounts, or execute on its own.

This folder is licensed under the MIT License. See [LICENSE](LICENSE). 

## Limits

- These files do not authorize sending, posting, contacting, suppressing, or changing ad spend.
- Thresholds are example starting policy, not measured accuracy.
- Fictional scenarios cannot establish production results.
- The skill is a draft pattern, not a tested fleet integration.
