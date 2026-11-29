# The CASE Method

CASE prepares an outbound request for help, approval, or a decision when a concrete blocker exists. It gives the recipient the goal, prior work, exact barrier, and facts needed to respond.

## Use CASE when

Use CASE when all of these conditions apply:

- You will send the request to a named person or public support destination through a chosen channel.
- You need help, approval, or a decision.
- A specific error, barrier, or unresolved choice blocks or impedes the work.

Do not use CASE for a status update, general discussion, or an idea that has no concrete blocker.

Immediate safety or containment action takes precedence. Take that action first. Prepare the CASE request once the situation is safe or contained.

## The CASE framework

CASE stands for Context, Action, Symptom, and Evidence.

Write the four fields in this order:

| Field | Include |
| --- | --- |
| **C**ontext | The goal, environment, and why the work matters. |
| **A**ction | Research, attempts, preparation, and the observed result of each action. |
| **S**ymptom | The exact error, barrier, or unresolved choice. For wrong behavior, state the expected and the actual result. For a choice, list the options and name the one you recommend. Label an unconfirmed diagnosis as a hypothesis. |
| **E**vidence | Quoted logs or data, relevant version facts, or reachable artifacts that substantiate the symptom. For wrong behavior, state the observed frequency and give the minimal steps that reproduce it, or state that it could not be reproduced. |

Assign severity from the current impact:

- **S1:** Active production is unavailable, data is at risk, or the issue is safety-critical.
- **S2:** The blocker stops the work.
- **S3:** Work continues despite the blocker.

Use S1 when any S1 condition applies. Otherwise, use S2 when the blocker stops the work and S3 when work continues. Severity does not set a response time.

## Required record

Every CASE request contains:

- a one-line **Summary** that states the requested help, approval, or decision;
- the **Recipient**;
- the **Channel**;
- the **Severity**; and
- all four CASE fields.

Use this template. Keep Context, Action, Symptom, and Evidence in C/A/S/E order.

```text
Summary: [one-line request]
Recipient: [person or public support destination]
Channel: [email, message, ticket, or other outbound channel]
Severity: [S1, S2, or S3]

Context
[goal, environment, and why]

Action
[research, attempts, preparation, and observed results]

Symptom
[exact error, barrier, or unresolved choice; expected and actual result, or options and recommended option]

Evidence
[quoted logs or data, version facts, or reachable artifacts; for wrong behavior, frequency and reproduction steps or a statement that it could not be reproduced]
```

## Apply CASE

1. State the concrete blocker and the help, approval, or decision that can resolve it.
2. Select the recipient and channel.
3. Assign severity from the current impact. Do not use urgency as a substitute for impact.
4. Write a one-line summary that tells the recipient what you need.
5. Complete Context, Action, Symptom, and Evidence in order.
6. When it is safe and practical, re-run any reproduction steps. Check that each evidence item substantiates a statement in the request, then send it.

## Refuse when

Do not send the request until you correct any of these conditions:

- **Missing why:** Context does not explain why the goal matters.
- **No action:** Action contains no research, attempt, preparation, or observed result.
- **Vague symptom:** Symptom does not name the exact error, barrier, or unresolved choice, omits the expected or actual result for wrong behavior, or names no recommended option for a choice.
- **Unsubstantiated evidence:** Evidence repeats a claim without quoted facts or a reachable artifact, or, for wrong behavior, gives neither the observed frequency with minimal reproduction steps nor a statement that it could not be reproduced.
- **Inflated severity:** The selected severity is higher than the current impact supports.

## Worked example

This example uses USD for illustration. USD is not the default. CASE accepts any clearly stated currency.

```text
Summary: Approve PostgreSQL 16 for the reporting service so implementation can continue
Recipient: Priya Nair
Channel: Email
Severity: S2

Context
I am preparing a reporting service on Ubuntu 24.04. The service must accept concurrent writes and restore from a daily backup. I need the database choice before I can finish the schema and migration code.

Action
I tested SQLite 3.45 and PostgreSQL 16.4 with 1,000 writes from 20 concurrent workers. I then restored each database from its backup. SQLite returned lock errors during the write test. PostgreSQL completed both the write test and restore. I also checked the hosting plan and confirmed that PostgreSQL 16 costs 25 USD/month.

Symptom
Implementation is blocked until you approve either PostgreSQL 16 at 25 USD/month or SQLite with a reduced concurrent-write requirement. I recommend PostgreSQL 16, because it meets the concurrent-write requirement.

Evidence
The SQLite result was: `37 of 1,000 writes failed: database is locked`. The PostgreSQL result was: `0 of 1,000 writes failed`. The PostgreSQL restore contained all 1,000 records. The SQLite restore contained the 963 committed records. The current hosting plan lists managed PostgreSQL 16 at 25 USD/month.
```

The example is S2 because the unresolved choice stops implementation. Its evidence is present in the request and supports the decision.

## Related methods

- [CORE](https://github.com/oktoeight-com/oktoeight-core-method) scopes, scores, and prioritizes a proposed project before work starts.
- [FAST](https://github.com/oktoeight-com/oktoeight-fast-method) tests whether a meeting is needed and prepares a decision meeting and its pre-read.

## Agent skill

This repository is also a portable [Agent Skill](https://agentskills.io). To install it, copy or clone this repository into the skills directory used by an Agent Skills-compatible client. Keep the directory name `oktoeight-case-method` so it matches the skill name in `SKILL.md`.

This skill works alone. To combine methods, install the [CORE Method](https://github.com/oktoeight-com/oktoeight-core-method) and [FAST Method](https://github.com/oktoeight-com/oktoeight-fast-method) as sibling skill directories. Each skill routes work to another installed Oktoeight skill only when that method fits better.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a change.

## License

The CASE Method is available under the [MIT License](LICENSE).
