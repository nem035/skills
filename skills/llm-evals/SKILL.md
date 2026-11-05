---
name: llm-evals
description: Design, build, audit and interpret evals for LLM features and agents in any language or stack. Use when someone creates or changes an eval or test suite for model outputs, compares prompts or models, reads an eval score or a before/after difference, writes a grader or LLM judge, or asks whether a change "helped".
---

# LLM evals you can trust

An eval is a test suite for a model: cases (inputs, usually with an expected answer), the code under test, and graders that decide pass or fail. Each case can run several **trials**. This skill is about making the score mean something. It works in any language. In a JavaScript or TypeScript codebase, the `@nem035/agentevals` library implements every rule below (see `references/agentevals.md`).

A score can move without the change doing anything, for four reasons. Every rule here rules out one of them:

1. **The eval didn't measure the model.** Trials broke, or the test setup differs from production.
2. **Luck.** Models answer differently on each run, and the cases are a sample of real traffic.
3. **The grader** was wrong, or changed.
4. **Overfitting.** The change helps the cases you read and nothing else.

## How to use this skill

Work out which job you're doing, then follow that section. Explain every number you report in plain words, with the arithmetic, so a non-specialist can check it.

- **Building a new eval:** follow *Design* in order.
- **Reviewing an existing eval:** run the *Audit checklist* and report findings ranked by how badly they can mislead.
- **Interpreting a result** ("did this change help?", "is 86% good?"): use *Reading results*. Never answer from two totals alone.
- **Writing or fixing a grader or judge:** see *Graders* and `references/graders-and-judges.md`.

The math lives in `references/statistics.md`, with formulas, worked examples and code in Python and TypeScript. Read it before computing a range or a luck check.

## Design

### 1. Record why every trial failed

A runner that marks every failure the same way mixes model mistakes with setup problems. Give each trial a status:

- `pass` / `fail`: the model answered and the grader judged it.
- `broken`, with a reason: `timed out`, `error` (missing key, rate limit, network), `cut off` (hit the output-token limit) or `grader error`.

Score only `pass` and `fail`. Print broken counts by reason next to every score. If more than about 5% of trials broke, fix the cause and rerun before comparing anything: two scores over different sets of trials don't measure the same thing. A model output that is wrong in a model-ish way (invalid JSON, a refusal) is a `fail`, not `broken`.

### 2. Send the model what production sends

Build the test request with production's own code path, not a copy. Then put one logged production request next to one test request and compare them field by field (scrub personal data first; you're comparing shape, not values). Check:

| Part | Must match |
| --- | --- |
| Model | Same model and version, read from production's config, never typed into the test |
| Settings | Temperature, output limit, reasoning/thinking settings, timeout |
| Instructions | The exact system prompt, including every rule the grader checks |
| Tools | Same tools, same descriptions, tool results sent back |
| Inputs | As long and messy as real ones (quoted replies, signatures, attachments, odd formats) |
| Context | Whatever production adds: dates, user details, history, retrieved documents |

A mismatch misleads both ways: the model fails a test it would pass in production, or passes a test production would fail.

### 3. Measure the wobble before changing anything

Run the unchanged eval several times. Note the lowest and highest score and which cases flip (**flaky** cases). A change smaller than the wobble shows nothing. Flaky cases are usually genuinely ambiguous inputs: read them, and fix the case or the instructions if two experts would disagree on the answer.

Report how often a problem happens, not whether it can: write a dozen cases of the same kind and report `failed/total` (e.g. `10/12` means the model can't do it, `2/12` means two narrow gaps).

### 4. Decide: gate or scored eval

- **Gate:** behavior that must always hold ("never deletes without confirmation"). Every case must pass every trial; one failure blocks. Keep only cases the model passes reliably, or the gate goes red by chance (see the gate math in `references/statistics.md`).
- **Scored eval:** measures improvement. Needs **headroom**: cases the best model still fails, at least 2 to 3 times the wobble. With less headroom, no real gain can be seen.

Don't mix the two in one suite.

### 5. Choose cases for what they teach

- Write down *why* each hard case is hard, in terms of the task ("the date is relative to another date"), not "the current model failed it".
- A case every model fails is more often ambiguous or mis-graded than hard. Check it with two people who know the domain.
- A stronger model should score higher. If it doesn't, suspect the eval first.
- Prefer more cases over more trials. Ten trials of 80 cases is not 800 cases.

### 6. Hold out a test set before the first round of tuning

Split cases by a stable hash of their ID: about 30% go to a **test** set you run but never read. Debug only on **train**. After each change:

- Train up and test up: keep it.
- Train up and test flat: not shown to carry over. Measure more or revert.
- Either one down: revert.

If anyone reads a test case, move it to train and add a fresh test case.

Patching failures by pasting their wording into the prompt makes train go up and test stay flat. Fix the category the case belongs to, not the case. Quick test: would the fix break if someone rephrased the input?

## Graders

- **Name a grader after what it actually checks.** `differentText = answer != expected` is honest; `wrongDate` for the same line misleads everyone who reads the failure.
- Compare meaning, not text: normalize or parse before comparing (dates, numbers, JSON).
- **LLM judges:** ask one checkable question per judge ("Does the reply name the mistake the user made?"), never "rate 1 to 10". Require the judge to quote the output for a pass, and verify every quote appears in the output. A fabricated quote means the grader broke: mark the trial `broken (grader error)`.
- Give the judge its own model setting, separate from the model under test.
- Save every trial's output so you can **regrade** without rerunning the model. On identical outputs, only the grader can change.
- When you change judge instructions, regrade old runs before comparing old and new numbers.
- Check consistency: grade the same outputs twice and list verdicts that flip. A flip points at an instruction two readers could read differently. Consistent is not the same as correct; settle disputed verdicts with a domain expert and keep the rulings as a small answer key.

## Reading results

Never conclude anything from two totals. In order:

1. **Broken trials:** if either run has many, the totals aren't comparable.
2. **Setup parity:** both runs used production's setup.
3. **Luck check:** compare the two runs case by case. Count cases only A passed (`a`) and only B passed (`b`). If nothing changed, each disagreement is a fair coin toss. Compute the chance that fair tosses split at least as lopsided as `a` vs `b`, either way (exact two-sided sign test, also called McNemar's test). Under 5% means probably real. Fewer than 6 disagreements can never pass. Formula, table and code: `references/statistics.md`.
4. **Headroom:** could the suite show a gain at all?
5. **Grader stability:** same judge, same instructions, stable verdicts.
6. **Carry-over:** the test set moved the same way as train.

With several trials, compare each case by its majority result. Never add up counts from several separate pairs of runs: that counts each flaky case several times.

### Traps to name explicitly

- **Best of many:** trying N prompt variants once each and keeping the top scorer picks the luckiest one. Rerun the winner against the baseline on fresh runs and judge it only there.
- **Small real gains look like luck:** a gain of a few cases on an 80-case suite usually fails the luck check. More trials barely help; more cases do.
- **Ties hide differences:** two models with equal totals can be good at different things. Read the cases only one passed and look for a pattern that matters for your users.
- **Fake precision:** a range computed as if 10 trials of 80 cases were 800 cases is far too narrow.

### Report format

Always report a score with its range and, for comparisons, the luck check:

> New prompt: 69/80 (86%, give or take 8 points). Against the old prompt: 9 cases only the new one passed, 5 only the old one. Chance alone gives a gap that big 42% of the time, so it could be luck. Next: add cases.

Explain each number in one plain sentence when the reader may not be technical.

## Audit checklist

When reviewing an existing eval, check each item and report what's wrong, why it can mislead, and the fix:

- [ ] Trials have statuses; broken trials are excluded from the score and counted by reason.
- [ ] The eval calls production's code path; model, settings, prompt, tools and context match production.
- [ ] Inputs are as realistic as production traffic.
- [ ] The normal wobble is known (several unchanged runs).
- [ ] Comparisons are case by case with a luck check, not totals.
- [ ] Scores are reported with a range computed from per-case pass rates.
- [ ] Gates contain only reliably passing cases; scored evals have headroom of at least 2 to 3 times the wobble.
- [ ] Graders are named after what they check and compare meaning, not text.
- [ ] Judges answer one checkable question, quote evidence, and have quotes verified.
- [ ] Judge model and instructions are versioned; old runs are regraded after changes.
- [ ] A held-out test set exists and nobody reads it.
- [ ] Prompt changes describe categories, not individual cases.
- [ ] Results state passed/total and how each number was computed.

## Further reading

- `references/statistics.md`: luck check, score ranges, wobble, gates, best-of-N, worked examples, code.
- `references/graders-and-judges.md`: grader naming, judge prompts, quote checking, regrading, consistency checks.
- `references/agentevals.md`: doing all of the above in JS/TS with `@nem035/agentevals`.
- The article: https://nem035.com/thoughts/how-to-build-an-llm-eval-you-can-trust
