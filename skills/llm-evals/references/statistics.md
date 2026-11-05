# Eval statistics, in plain words

Every formula here comes with a worked example. When you report a number to someone, show the same arithmetic.

Notation: `n` cases; each case `i` has a pass rate `p_i`, the share of its scored trials that passed (broken trials excluded). With one trial per case, `p_i` is 0 or 1.

## Score and its range

The score is the average of the per-case pass rates. Each case counts once, however many trials it ran.

```
score       = mean(p_i)
variance    = sum((p_i - score)^2) / (n - 1)
give_or_take = 1.96 * sqrt(variance / n)      # 1.96 gives the usual 95% range
range       = [score - give_or_take, score + give_or_take], clipped to [0, 1]
```

Worked example: 69 of 80 cases pass, one trial each. The score is 0.8625. The variance is about 0.120, and `1.96 × √(0.120 ÷ 80) ≈ 0.076`. Report "86%, give or take 8 points": another 80 cases like these could easily score anywhere from 78% to 94%.

**Don't treat trials as cases.** Ten trials of 80 cases is not 800 cases. Feeding all 800 results into the formula gives about ±2.5 points; the real spread is about ±6.6 points, because the luck of which 80 cases you picked doesn't shrink with more trials. More cases narrow the range; more trials mainly find flaky cases.

```python
import math

def score_with_range(pass_rate_per_case: list[float]) -> dict:
    n = len(pass_rate_per_case)
    score = sum(pass_rate_per_case) / n
    if n < 2:
        return {"score": score, "low": score, "high": score}
    variance = sum((x - score) ** 2 for x in pass_rate_per_case) / (n - 1)
    give_or_take = 1.96 * math.sqrt(variance / n)
    return {"score": score, "low": max(0.0, score - give_or_take), "high": min(1.0, score + give_or_take)}
```

```typescript
function scoreWithRange(passRatePerCase: number[]) {
  const n = passRatePerCase.length;
  const score = passRatePerCase.reduce((s, x) => s + x, 0) / n;
  if (n < 2) return { score, low: score, high: score };
  const variance = passRatePerCase.reduce((s, x) => s + (x - score) ** 2, 0) / (n - 1);
  const giveOrTake = 1.96 * Math.sqrt(variance / n);
  return { score, low: Math.max(0, score - giveOrTake), high: Math.min(1, score + giveOrTake) };
}
```

Reference: Evan Miller, "Adding Error Bars to Evals" (Anthropic, 2024), https://arxiv.org/abs/2411.00640

## The luck check (comparing two runs)

Compare runs **case by case**. Cases both runs passed, or both failed, add the same to both totals and can't explain the difference. Only disagreements can:

```
a   = cases only run A passed
b   = cases only run B passed
n   = a + b                (disagreements)
gap = |a - b|              (always equals the difference between the totals)
```

If the change did nothing, each disagreement is a fair coin toss between A and B. The **luck check** is the chance that `n` fair tosses split at least as lopsided as `a` vs `b`, in either direction:

```
chance = sum over k = 0..n where |n - 2k| >= gap of  C(n, k) / 2^n
```

`C(n, k)` counts the ways to choose which `k` tosses go to B, out of `2^n` equally likely outcomes. Under 0.05 (5%) means probably real. That cutoff is a convention from R. A. Fisher (1925), not a law: up to 1 in 20 changes that do nothing still pass it. This is the exact two-sided sign test on the discordant pairs, also called the exact McNemar test.

Worked example: `a = 7`, `b = 2`, so 9 disagreements and a gap of 5. The splits at least that lopsided are 9–0, 8–1, 7–2 and the mirror images 2–7, 1–8, 0–9. Their chances are 1, 9 and 36 ways out of 512 on each side: `2 × (1 + 9 + 36) ÷ 512 = 92 ÷ 512 ≈ 18%`. That's well over 5%, so the gap could easily be luck.

More examples: 10 vs 2 gives 3.9% (probably real). 9 vs 5 gives 42% (can't tell). 5 vs 0 gives 6.25%: with fewer than 6 disagreements nothing can pass, because even a clean sweep happens 2 times in 32.

Smallest gap that passes the 5% cutoff:

| Disagreements | Gap needed |
| --- | --- |
| 6 | 6 |
| 8 | 8 |
| 10 | 8 |
| 15 | 9 |
| 20 | 10 |
| 30 | 12 |
| 50 | 16 |
| 100 | 22 |

```python
def chance_of_luck(only_a: int, only_b: int) -> float:
    n = only_a + only_b
    gap = abs(only_a - only_b)
    chance_of_split = 0.5**n          # k = 0 tosses favor B
    total = 0.0
    for k in range(n + 1):
        if abs(n - 2 * k) >= gap:
            total += chance_of_split
        chance_of_split = chance_of_split * (n - k) / (k + 1)
    return min(1.0, total)

def compare_runs(a: dict[str, bool], b: dict[str, bool]) -> dict:
    only_a = sum(1 for c, p in a.items() if c in b and p and not b[c])
    only_b = sum(1 for c, p in a.items() if c in b and b[c] and not p)
    luck = chance_of_luck(only_a, only_b)
    return {"only_a": only_a, "only_b": only_b, "gap": only_b - only_a, "luck": luck, "probably_real": luck < 0.05}
```

```typescript
function chanceOfLuck(onlyA: number, onlyB: number): number {
  const n = onlyA + onlyB;
  const gap = Math.abs(onlyA - onlyB);
  let chanceOfSplit = 0.5 ** n;
  let total = 0;
  for (let k = 0; k <= n; k++) {
    if (Math.abs(n - 2 * k) >= gap) total += chanceOfSplit;
    chanceOfSplit = (chanceOfSplit * (n - k)) / (k + 1);
  }
  return Math.min(1, total);
}
```

The step-by-step multiplication avoids huge factorials and stays accurate for hundreds of disagreements.

**With several trials per case,** give each case its majority result in each version (pass if it passed more than half its trials; leave out exact ties), then run the luck check on those. Never sum counts from several separate pairs of runs: that counts each flaky case several times and makes luck look like a real difference.

## How much a score wobbles

Rerun the unchanged eval and the score moves, because flaky cases pass on some runs and fail on others. Two ways to see how much:

- **Measure it:** rerun several times and note the lowest and highest score. A handful of runs underestimates the spread; use the luck check for decisions.
- **Estimate it:** two runs of a case with pass rate `p` disagree with chance `2p(1 - p)`. Summing over cases gives the expected number of disagreements between two identical runs. In an illustrative 80-case suite with 16 flaky cases, that's about 8, and about three quarters of them come from the flaky cases; the rest come from reliable cases that slip occasionally.

**Headroom:** a scored eval can only show a gain on cases the best model still fails. Keep at least 2 to 3 times the wobble in still-failing cases (a suite that wobbles by 5 cases needs 10 to 15).

## Gates and rare failures

A gate that requires all `k` trials of a case to pass goes red by chance with probability `1 - p^k`. For a case that passes 90% of the time: 3 trials pass together only `0.9^3 = 73%` of the time, 5 trials 59%, 10 trials 35%. More trials make a flaky gate worse. Make the case reliable or move it to a scored eval.

A failure that happens with rate `f` stays hidden in `k` trials with probability `(1 - f)^k`. An 8% failure hides in 3 trials `0.92^3 = 78%` of the time. To catch rare failures, run many trials of the cases where they matter.

## Picking the best of many (winner's curse)

Trying `N` variants once each and keeping the top scorer selects for luck. In an illustrative simulation (80 cases, 16 flaky, 20 variants that change nothing, each run once against one run of the baseline), the best variant beats the baseline by 4 or more cases about half the time. Averaging 3 trials per variant shrinks the winner's fake lead to about 2 cases, and 10 trials to about 1, but never to zero.

Fix: after picking a winner, run the winner and the baseline again and judge the winner only on those fresh runs, with the luck check.

## Detecting small real gains

In the same illustrative simulation, a prompt that truly gains about 3 cases out of 80 passes the luck check in only about 7% of single comparisons. The two runs disagree on about 8 cases, and a real gain of 3 shows up as splits like 6–2 or 5–3, which fair coins produce all the time. Majority-of-3 trials raises that only to about 9%. With the same mix of cases, 400 cases catch it about half the time and 800 cases about 85% of the time.

So: to detect small gains, add cases. If you can't, say plainly that the eval can't resolve a change that small.

These simulation figures depend on the suite. To estimate them for a specific suite, simulate it: give each case its measured pass rate, draw runs, and count how often the luck check passes.
