# The "When NOT to Use AI" Worksheet

> One page. Run it on one feature at a time, before you commit to a model.

**Feature / idea being evaluated:** ________________________________________

**What would the AI actually do here, in one sentence?** ________________________________________

---

## The four questions

Mark each row **RED** or **GREEN**.

| # | Question | RED means | Your mark |
|---|----------|-----------|-----------|
| 1 | **Reversibility** - if the AI gets this wrong, can you undo it? | The action is irreversible (deletes data, moves money, sends with no human in between) | ⬜ RED / ⬜ GREEN |
| 2 | **Error cost** - when it is wrong, what does it cost, and who pays? | A high cost that lands on the user, silently | ⬜ RED / ⬜ GREEN |
| 3 | **Data availability** - do you have the data this needs, at the quality it needs? | Thin, messy, or unrepresentative data | ⬜ RED / ⬜ GREEN |
| 4 | **Human-trust need** - does a person need this consistent and explainable, and can a model give them that? | High trust need the model cannot meet | ⬜ RED / ⬜ GREEN |

---

## The rule

**Any single row in the RED = stop. A clear go only when all four are GREEN. This is not a score you average.**

## A "stop" is not a "kill"

If a row is red, redesign until it clears. Three moves:

1. **Keep a human in the loop** - the model proposes, a person commits.
2. **Put a deterministic check in front of the model** - a rule or a human guard between the model and the consequence.
3. **Fix or scope the data first** - narrow the feature to where you actually have good data.

## Reminder: the three shapes where forcing AI backfires

- The task needs the same answer every time.
- The cost of being wrong is high.
- A cheap, ordinary solution already exists.

## One worked line (from my own work)

> **Aegis irreversible hard-stop** -> Reversibility RED · Error cost RED · Data (a rule is cleaner) · Human-trust RED -> **chose a rule, not a model.**

---

*The full decision method is the cohort. © Sathyan Nandagopal. CC BY-NC-ND 4.0.*
