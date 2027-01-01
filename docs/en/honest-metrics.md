**English** · [中文](../honest-metrics.md)

# Four honest metrics

"80% of our staff have used AI" looks good on a dashboard and tells you nothing. People can be using it while the company gains nothing.

The first two now count: to claim L3 in workflow, the [test](https://wilingna.github.io/ai-native-maturity/) asks for a log of five real outputs and works them out for you. Bring out all four before every new test. It's easy to overrate yourself, and much harder to fake these.

## 1. HITL rate

*Human in the loop: how much of the agent's output people must check, change or reject.*

| | Adoption | HITL rate | What's really going on |
|---|---|---|---|
| Team A | 40% | 8% | The agent is doing the work |
| Team B | 12% | 61% | People are cleaning up after it |

It should fall over time, which makes it a natural progress curve. Lower isn't always better, though. Pay, hiring and promises to customers should always go through a person.

## 2. Rework tax

*How much of the time AI saves goes back into checking and fixing its work.*

You don't need precision. Take one team for one week and note how long each fix takes. A high number usually means people haven't learned to delegate and check, or the AI is missing context.

## 3. Where saved time goes

*Into skills and better work, or straight into more of the same?*

One question is enough: "What did you mostly do with the time AI saved you last month?" If most people say "more of the same work", your incentives are weaker than you think.

## 4. How value is counted

*Is AI's value in the P&L or a business KPI, or does it stop at "X% more efficient"?*

If you scored leadership at L4 but can't point to the line where AI shows up, go back and make it L3.

## A log you can start today

All four numbers come from one table. A shared spreadsheet is enough.

| Field | What goes in it |
|---|---|
| Case ID | One thread per matter: a role, a candidate, a contract |
| Step | Which part of the workflow |
| Time | |
| Input | The key information given to the AI |
| AI output | Suggestion, score, reason |
| Human action | Accepted, changed or rejected |
| What changed | The most valuable column in the table |
| Minutes spent fixing | Optional |

One rule: **add rows, never edit them.**

It gives you real HITL and rework numbers, an audit trail, a way to resume after a failure, and a list of what to improve. It's data, not code, so it moves with you when the platform changes.

---

[Back to the playbook](methodology.md)
