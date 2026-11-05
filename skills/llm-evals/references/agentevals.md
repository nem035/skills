# Using @nem035/agentevals (JavaScript and TypeScript)

In a JS/TS codebase, `@nem035/agentevals` implements every rule in this skill, so you don't have to write the statistics yourself. It is provider-agnostic: the task is any function, and a judge is any `(prompt: string) => Promise<string>`.

```bash
npm install -D @nem035/agentevals
npx agentevals init          # agentevals.config.ts plus an example eval
npx agentevals run
```

## Mapping the practices to the API

| Practice | In agentevals |
| --- | --- |
| Statuses for every trial | Automatic: `pass`, `fail`, or `broken` with reason `timed out`, `error`, `cut off`, `grader error`. Throw `fail('reason')` from a task for a model-caused failure. The run fails if broken trials exceed `maxBroken` (default 5%). |
| Production's code path | `task: (input, { signal, trial, caseId }) => yourProductionFunction(input)`. Pass `signal` to the model call so timeouts cancel it. |
| Several trials, per-case pass rates | `trials: 3`. Reported as a per-case pass rate; flaky cases are listed by name. |
| Score with range | Every report: `Score 86% give or take 8 points over 80 cases`. |
| Luck check | `npx agentevals compare [a] [b]` (by label, variant or file; defaults to the last two runs), or `variants: { ... }` to compare prompts or models in one run. Uses per-case majorities. |
| Gate vs scored | `gate: true` fails the run on any failed trial. `minScore` optionally fails a scored eval below a threshold. |
| Holdout | `holdout: 0.3` splits by a stable hash of case IDs. Test failures are counted but not shown. `-s train` / `-s test` runs one split. |
| Graders named after what they check | `grader('sameDay', (output, c) => ...)`, plus `equals`, `includes`, `matches`, `toolCalled`, `noToolCalls`, `schema`, `not`. |
| Judges with verified quotes | `judge('One checkable question?', { name: 'namesTheProblem' })`. Quotes are required for a pass and checked against the output. |
| Judge separate from the tested model | `judgeModel` in `agentevals.config.ts`; `aiSdkJudge({ generateText, model })` adapts the AI SDK. |
| Regrade and judge consistency | `npx agentevals regrade [run]` and `npx agentevals check-judge [run] --times 3`. Runs are saved in `.agentevals/runs`. |

## Minimal eval

```ts
// evals/dates.eval.ts
import { defineEval, grader } from '@nem035/agentevals'
import { extractDate } from '../src/extract'

export default defineEval({
  name: 'date extraction',
  cases: './dates.cases.jsonl',            // { id, input, expected?, tags? } per line
  task: (input) => extractDate(input.email, input.sentOn),
  graders: [grader('sameDay', (output, c) => sameDay(output, c.expected))],
  trials: 3,
  holdout: 0.3,
})
```

Everything the CLI does is also a function (`runEval`, `summarize`, `compareRuns`, `regradeRun`, `luckCheck`, `scoreRange`), for use inside a test runner or CI script.

Repository: https://github.com/nem035/agentevals
