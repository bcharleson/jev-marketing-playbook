# Code-orchestrated routine

**For:** An agent designing or dry-running a marketing play.  
**Sending, posting, and spend changes:** Disabled.

A routine starts on a schedule or an event. Code calls tools. Jev makes the probabilistic judgment. Explicit criteria and routes come after the scores. A person reviews ambiguity.

See [README.md](README.md) for credential rules and [criteria.md](criteria.md) for question shape.

## Agent instruction

```text
Name the trigger.
List code and tool steps.
Write the Jev questions with criteria, close boundaries, and an unclear case.
Apply explicit, ordered routes.
Hold ambiguity for a person.
Keep send=false, post=false, and spend_change=false.
Treat orchestrators as analogies unless a connection has been tested.
Do not open, print, or hardcode a key.
```

## Inputs

| Input | Example |
|---|---|
| Trigger | Schedule, event, or manual dry run |
| Record source | Fictional fixture, or later an owner-approved export |
| Tools | Dedupe, lookup, regex, date math, file read |
| Jev questions | Choice, Noul, or Score with criteria |
| Route policy | Example thresholds and branch rules |
| Review owner | Who handles `human_review` |
| Credential reference | Environment variable name only, such as `JEV_API_KEY` |
| Side-effect flags | `sendEnabled: false`, `postEnabled: false`, `spendChangeEnabled: false` |

## Credentials

A routine may later need a service credential. Configure it outside these files.

1. The owner stores the secret in an environment variable or secret manager.
2. The routine reads the variable name from configuration. It does not contain the secret value.
3. Examples in this folder use a placeholder name only. They do not include a key.
4. Do not write a key into Markdown, fixtures, logs, or prompts.
5. Do not open a secret file while reviewing this playbook.
6. A missing credential is a dry-run condition. It is not a reason to invent access.

This folder does not include a configured credential or a tested connection.

## Shape

```text
trigger
  → code and tools: fetch, dedupe, skip empty work, lookup
  → Jev judgment
  → validate: failure or missing fields → human_review
  → criteria and routes
  → proposal queue
  → human review
  → later, a separately approved action
```

Code owns facts the system already knows. Jev answers only the judgment.

## Orchestrator analogy — not a tested integration

```text
scheduled or event-driven job
  → tool steps
  → Jev judgment step
  → route rules
  → review queue
```

This folder does not include a configured orchestrator, inbox, CRM, or ad account.

## Routes the agent must preserve

Routing is deterministic. Apply the first matching row.

| Order | Situation | Route |
|---|---|---|
| 1 | Tool or model failure | `human_review` |
| 2 | Low confidence or mixed evidence | `human_review` |
| 3 | Clear score at or above the owner's example gate | Matching proposal queue |
| 4 | Send, contact, post, suppress, or spend change | Blocked in this playbook |

Example gates are starting policy, not measured accuracy.

## Human review

Hold the routine when the payload is incomplete, tools conflict, confidence is low, the case is unclear, or the proposed route would contact someone, publish, suppress, or change spend.

## Scenario: manual dry run

**Label: fictional.**

```text
case_id: routine-demo-1
outbound: Quick question about how your team books meetings.
reply: Not me. The pipeline owner handles this.
sendEnabled: false
postEnabled: false
spendChangeEnabled: false
credential: JEV_API_KEY
```

Path:

1. Code assigns the case ID and keeps the two text fields.
2. Jev would judge intent, removal, and whether another person was named.
3. If intent is referral and the name flag meets the owner's example gate, propose `referral_review`.
4. `send`, `post`, and `spend_change` stay false.
5. No key value is read or written in this example.

This scenario shows the path. It does not include a model score.

## Agent output

Trigger, tools, questions, routes, review owner, credential reference by name only, and a dry-run log with side effects disabled. Note remaining tests: live model run, adapter, and any account connection.
