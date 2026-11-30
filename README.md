# When NOT to Use AI: A Product Leader's Filter

This is the free take-home from the live lesson of the same name. It is one thing, and I kept it to one thing on purpose: a simple filter you run on any feature before you commit to a model, so you can tell, before you build, whether this is really a job for AI.

The idea behind it is plain. A model is a tool, and like any tool it has jobs it is wrong for. Most of the disappointment people feel with AI products comes down to someone using a model on the wrong job. This filter is how you catch that before it ships, instead of after an incident. Think of it as four honest questions you ask yourself, out loud, before anyone falls in love with the demo.

## The three shapes where forcing AI backfires

Before the filter, it helps to recognise the kinds of problem where a model works against you. There are three.

1. **The task needs the same answer every time.** Same input, same output, no exceptions. A model is probabilistic by design, so it is built to vary a little each run. That is the wrong property when the job is to compute something correctly and identically, every time.
2. **The cost of being wrong is high.** Every model has a non-zero error rate. The question is not whether it will be wrong, it is what happens on the turn it is wrong, and who pays for that.
3. **A cheap, ordinary solution already exists.** A regular expression, a lookup table, or a few lines of plain code often solves the job faster, cheaper, and more reliably than a model, and it is easier to trust because it does not drift.

## The filter: four questions

Run these on any feature before you commit to a model. They are tripwires, not a score.

1. **Reversibility.** If the AI gets this wrong, can you undo it?
2. **Error cost.** When it is wrong, what does that cost, and who pays it?
3. **Data availability.** Do you actually have the data this needs, at the quality it needs?
4. **Human-trust need.** Does a person need this output to be consistent and explainable, and can a probabilistic system give them that?

**Any single question in the red is enough to stop.** You only get a clear go when all four come back fine. And "stop" rarely means "kill the feature." It usually means redesign until that axis clears: keep a human in the loop, put a deterministic check in front of the model, or fix the data first.

## How to use the worksheet

Open `when-not-to-use-ai-worksheet.md`. Write the feature you are weighing at the top. Answer the four questions, marking each RED or GREEN. If any row is red, stop and use one of the three redesign moves. Run it on the fuzziest AI idea on your backlog first, that is where it saves you the most.

## A worked example

The clearest one from my own work is Aegis, my governance tooling for AI coding agents. Its job is to stop dangerous commands, like deleting a credentials file, before they run. Deciding "is this command dangerous" looks like a judgment call you would hand to a model. Run the filter and all four come back red: the action is irreversible, a single miss is the exact disaster the tool exists to prevent, the dangerous commands are known and can be listed (so there is no messy-data problem only a model could solve), and the guard has to behave identically every time and explain exactly why it fired. So the guard is a rule, not a model. The product is still AI-native, the point is narrower: for that one job, a rule is the better tool.

## Want the full method?

This filter is the first decision in a much larger discipline, building an AI product that holds up in production. The full method is the cohort. Details and the rest of the free lesson series are on my Maven page.

---

*Author: Sathyan Nandagopal, AI Product Leader & Advisor. Licensed CC BY-NC-ND 4.0, see LICENSE. Free to share with attribution; no commercial use and no derivatives.*
