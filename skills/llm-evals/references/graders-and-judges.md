# Graders and judges

A wrong grader produces a score that looks exactly like a wrong model. Any code that decides pass or fail is a grader: an equality check, a regex, a keyword list, a schema check, or a model acting as judge.

## Code graders

- **Name it after what the code does.** `answer != expected` checks that two strings differ. Call the result `differentText`, not `wrongDate`. The name is what people read in a failure report, and a misleading name turns "the grader is too strict" into "the model is broken".
- **Compare meaning, not text.** Parse and normalize before comparing: dates (`Nov 3` and `2026-11-03`), numbers (`1,000` and `1000`), JSON (key order, whitespace), units, case and whitespace for labels.
- **Check the grader on known answers.** Before trusting it, feed it a few outputs you know are right (written differently from the expected answer) and a few you know are wrong. It should pass the first and fail the second.
- **Make failures explain themselves.** Return a reason with every fail, like `expected 2026-11-03, got "November 3"`, so a reader can tell a model mistake from a grader mistake at a glance.
- **Partial checks for agents.** For tool-using agents, grade the tool calls (which tool, which arguments) separately from the final text. Match arguments partially, by the fields that matter.

## LLM judges

Use a judge only when no code check can decide. Then:

1. **Ask one checkable question per judge.** "Does the reply name the specific problem the customer had?" Not "Is this a good reply?" and never "Rate it 1 to 10". If the question contains "and", split it into two judges.
2. **Require evidence.** Ask for JSON like `{"evidence": ["exact quote", ...], "pass": true, "reason": "one sentence"}`. A pass needs at least one quote.
3. **Verify every quote.** Check each quote appears in the output (exact substring, or after normalizing whitespace). A quote that isn't there means the judge made it up: treat the trial as `broken (grader error)`, not as a model failure.
4. **Give the judge the reference answer when one exists,** and the original input, clearly delimited from the output being judged.
5. **Keep the judge separate from the model under test.** Its own config value, so switching the tested model never switches the grader. Pin its version and temperature.

Example judge prompt skeleton:

```
You are grading one output of an AI system. Answer the question about the output only.

Question: Does the reply name the specific problem the customer had? Quote where it does.

<input>...</input>
<reference_answer>...</reference_answer>   (if any)
<output>...</output>

Reply with JSON only:
{"evidence": ["exact quote from the output", ...], "pass": true or false, "reason": "one sentence"}
Every evidence item must be copied exactly from the output. A pass needs at least one quote.
```

## Keeping graders stable over time

- **Save every trial's output** (and judge calls). Then you can rerun only the graders on saved outputs ("regrade"). On identical outputs only the grader can change, so a regrade isolates grader changes cheaply.
- **Regrade old runs after changing judge instructions.** If the rule tightens from "any correct date" to "the date in YYYY-MM-DD form", last week's 80% and today's 70% measure different things until last week's outputs are regraded with the new rule.
- **Check consistency.** Grade the same saved outputs two or three times and list verdicts that flip. Each flip points at an instruction two readers could interpret differently; tighten that line.
- **Consistent is not correct.** A judge can be wrong the same way every time, and several judges can agree on a wrong verdict. When a verdict is disputed, have someone who knows the domain settle it and save the ruling next to the output. Those rulings become a small answer key for scoring the next judge you try.
