# Tutorial: Rounds and settings

This page continues [First run](Tutorial-First-Run). It first prints the state of the run after
every round, so you can watch the prices move and the worst imbalance fall. It then changes the
seed, the threshold, the round cap and the endowment, one at a time, so you see what each one does.
The steps are numbered on from the first-run page.

Each script runs in a few seconds and reads `dep1ex01.clj.gz`, the file you downloaded in
[Step 1 of the first run](Tutorial-First-Run#step-1-download-the-data-file). Save each one in the
`my-research` folder and run it with `python <name>.py`, as you ran `first_run.py`. If a script
stops with an error, see [If something goes wrong](Tutorial-First-Run#if-something-goes-wrong).

**Before this page:** [Tutorial: First run](Tutorial-First-Run).

## What you will learn

- Keep the plan of every round, and print how the prices and the worst imbalance change.
- Read a `for` loop and an f-string, the two pieces of Python that most later scripts use.
- Change one setting of a run at a time: the seed, the threshold, the round cap, the endowment.
- Tell a run that spent its round cap apart from a run that diverged.

The steps of this page:

| Step | Script you create |
|---|---|
| [Watch every round](#watch-every-round) | `rounds.py` |
| [4. Change the seed](#step-4-change-the-seed) | `same_seed.py` |
| [5. Change the threshold](#step-5-change-the-threshold) | `threshold.py` |
| [6. When the round cap runs out](#step-6-when-the-round-cap-runs-out) | `round_cap.py` |
| [7. Change the endowment](#step-7-change-the-endowment) | `endowment.py` |

## Watch every round

[`first_run.py`](Tutorial-First-Run#step-2-run-a-planning-procedure) printed only the result. This script runs the same procedure but keeps the plan of
every round, and prints two things per round: the worst imbalance over all 500 commodities, and the
price and imbalance of commodity 0. You see the prices move and the worst imbalance fall until it
drops below 5%.

Create `rounds.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
result = run(HahnelBook2021(record_trajectory=True), economy, seed=0)

for number, plan in enumerate(result.summary.trajectory, start=1):
    imbalance = hahnel.relative_imbalance(economy, plan)
    price = plan.valuation["indicative_price"]
    print(f"round {number:2d}: worst {100 * imbalance.max():6.2f}%, "
          f"commodity 0 at price {price[0]:6.2f} is {100 * imbalance[0]:5.2f}% out")
```

Run it:

```sh
python rounds.py
```

```text
round  1: worst 109.78%, commodity 0 at price 700.00 is 47.63% out
round  2: worst  48.52%, commodity 0 at price 757.95 is 32.04% out
round  3: worst  45.11%, commodity 0 at price 710.74 is 11.36% out
round  4: worst  26.56%, commodity 0 at price 733.08 is 17.15% out
round  5: worst  23.68%, commodity 0 at price 719.58 is  7.26% out
round  6: worst  16.92%, commodity 0 at price 707.36 is  2.07% out
round  7: worst  12.55%, commodity 0 at price 704.06 is  1.45% out
round  8: worst   8.22%, commodity 0 at price 703.18 is  2.94% out
round  9: worst   7.32%, commodity 0 at price 702.47 is  3.80% out
round 10: worst   5.86%, commodity 0 at price 700.90 is  3.87% out
round 11: worst   5.08%, commodity 0 at price 698.86 is  3.69% out
round 12: worst   4.54%, commodity 0 at price 696.82 is  3.52% out
```

How to read it:

- There are 12 lines, one per round: the `rounds: 12` of `first_run.py`.
- The worst imbalance falls from 109.78% to 4.54%. Round 11 is still at 5.08%, above the 5%
  threshold, so the run goes on. Round 12 is the first below 5%, so the run stops there:
  `converged: True`.
- Round 1 shows the example of
  [How the imbalance is measured](Tutorial-First-Run#how-the-imbalance-is-measured): commodity 0 at price 700 is 47.63% out, with demand larger than
  supply, and in round 2 its price is higher, 757.95.
- In round 2 commodity 0 is still 32.04% out, but now supply is larger (1364.11 against 987.38), so
  in round 3 the price comes down to 710.74. The price swings up and down and settles near 700.
- One commodity's imbalance does not fall every round: commodity 0 is at 1.45% in round 7 and at
  3.87% in round 10. The stopping rule only looks at the worst commodity.

### Line by line

```python
result = run(HahnelBook2021(record_trajectory=True), economy, seed=0)
```

This is [line 7 of `first_run.py`](Tutorial-First-Run#line-7-running-the-procedure) with one setting
changed: `record_trajectory=True` tells the
procedure to keep the plan of every round. They land in `result.summary.trajectory`, a list of 12
plans, one per round. In `first_run.py` that part was `None`.

```python
for number, plan in enumerate(result.summary.trajectory, start=1):
```

The loop takes the 12 plans one at a time. On each pass, `plan` is one round's plan and `number` is
the round's number, counted from 1. The three indented lines below run once per pass.

Here are the values of three passes: the first, the second and the last.

| Line | Round 1 | Round 2 | Round 12 |
|---|---|---|---|
| `number` | `1` | `2` | `12` |
| `plan` | The plan of round 1 | The plan of round 2 | The plan of round 12, the same as `result.plan` |
| `imbalance = hahnel.relative_imbalance(economy, plan)` | 500 numbers, starting `[0.47625451 0.54518874 0.65140868 ...` | 500 numbers, starting `[0.32041589 0.31850321 0.26985457 ...` | 500 numbers, starting `[0.03523723 0.03226916 0.03398422 ...` |
| `imbalance.max()` | `1.0977606504925117`, from commodity 150 | `0.4851501041266451`, from commodity 65 | `0.04540233668879637`, from commodity 268 |
| `imbalance[0]` | `0.4762545141794894` | `0.3204158899424412` | `0.03523722611606356` |
| `price = plan.valuation["indicative_price"]` | 500 prices, starting `[700. 700. 700. ...` | 500 prices, starting `[757.95274795 763.82219501 772.33478641 ...` | 500 prices, starting `[696.82043073 712.53730299 731.28882295 ...` |
| `price[0]` | `700.0` | `757.95274795` | `696.82043073` |

What each line does:

- **`hahnel.relative_imbalance(economy, plan)`** computes the imbalance $`v`$ of every commodity from
  one plan, with the formula of
  [How the imbalance is measured](Tutorial-First-Run#how-the-imbalance-is-measured): supply and demand from the plan and the economy, then
  $`\lvert 2(s - d)/(s + d) \rvert`$. It returns 500 numbers, one per commodity, as fractions.
  `hahnel` is the part of the library that holds the Hahnel procedure's tools; the second line of
  the script imports it.
- **`imbalance.max()`** is the largest of the 500: the worst imbalance. **`imbalance[0]`** is the
  imbalance of commodity 0.
- **`plan.valuation["indicative_price"]`** is the list of 500 prices the councils planned against
  in that round. `valuation` holds a plan's prices and other values;
  [Reading a plan](Tutorial-The-Difference-Report#step-4-valuation-and-extra) reads it in full.
- **`print(f"...")`** writes one line. `100 * imbalance.max()` turns the fraction into a percent:
  $`100 \times 1.0977606504925117 = 109.78`$ after rounding.

The round-12 values also answer why commodity 268 matters: at 4.54% it is the worst commodity of
the final plan. Its supply in round 12 is 976.83 and its demand 933.46:
$`2(976.83 - 933.46)/(976.83 + 933.46) = 86.74 / 1910.29 = 0.0454`$.

<details>
<summary>The Python in <code>rounds.py</code>, one piece at a time</summary>

- **`for a, b in ...:`** repeats the indented lines below it, once per item. Each item here is a
  pair, and `a, b` gives the two halves their own names.
- **`enumerate(things, start=1)`** walks through `things` and pairs each with a counter: `(1, first
  plan)`, `(2, second plan)`, and so on. Without `start=1` the counter would start at 0.
- **`plan.valuation["indicative_price"]`**: `valuation` is a dictionary, a collection where each
  value is looked up by a name in square brackets. Here the name is `"indicative_price"`.
- **`f"round {number:2d}: ..."`** is an f-string, a text template: Python replaces each `{...}`
  with the value inside it. After the colon comes the format: `2d` is a whole number at least 2
  characters wide, so `1` prints as ` 1` and the columns line up; `6.2f` is a number with 2
  decimals, at least 6 characters wide.
- **Two strings side by side**, as on the last two lines, are joined into one. That lets a long line
  be split in two. The brackets of `print(...)` keep Python reading until they close.

</details>

## Step 4: Change the seed

This script runs the procedure twice on the same economy, once with seed 0 and once with seed 7,
and checks whether the two plans are the same.

Create `same_seed.py`:

```python
import numpy as np
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
with_seed_0 = run(HahnelBook2021(), economy, seed=0)
with_seed_7 = run(HahnelBook2021(), economy, seed=7)
print("rounds:", with_seed_0.summary.rounds, with_seed_7.summary.rounds)
print("same output:", np.array_equal(with_seed_0.plan.output, with_seed_7.plan.output))
```

`import numpy as np` loads numpy, the library for arrays of numbers, under the short name `np`.
`np.array_equal` answers whether two [arrays](Glossary#array) hold the same numbers.

Run it:

```sh
python same_seed.py
```

```text
rounds: 12 12
same output: True
```

The two runs agree. `HahnelBook2021` makes no random choices, so it accepts a seed and ignores it.

### Line by line

The first and third lines are the same as in
[`first_run.py`](Tutorial-First-Run#what-each-line-of-the-script-does). What is new:

| Line | Value | What happened |
|---|---|---|
| `import numpy as np` | | numpy is available under the name `np` |
| `with_seed_0 = run(HahnelBook2021(), economy, seed=0)` | A run result, like `result` in `first_run.py` | The run of [step 2](Tutorial-First-Run#step-2-run-a-planning-procedure) again |
| `with_seed_7 = run(HahnelBook2021(), economy, seed=7)` | A second run result | The same run with seed 7 |
| `with_seed_0.summary.rounds`, `with_seed_7.summary.rounds` | `12`, `12` | Both runs took 12 rounds: the first output line |
| `with_seed_0.plan.output` | 30,000 numbers, starting `[4.0270376  7.22616993 3.55053468 ...` | How much each producing unit makes in the plan of seed 0 |
| `with_seed_7.plan.output` | 30,000 numbers, starting `[4.0270376  7.22616993 3.55053468 ...` | The same for seed 7 |
| `np.array_equal(..., ...)` | `True` | All 30,000 numbers are equal, pair by pair: the second output line |

`plan.output` is one of the parts of a plan: one number per producing unit, the quantity it makes.
Producing unit 0 makes about 4.03 units of its commodity, unit 1 about 7.23.
[Reading a plan](Tutorial-Reading-A-Plan) goes through every part.

### Why the seed is still there

The seed still belongs in every call, because other procedures do make random choices. The
two-year experiments of the book change the economy at random between the years, and the seed fixes
those draws. With the same seed, anyone who reruns your script gets your numbers. The page
[Several periods](Tutorial-Several-Periods) uses a seed that matters.

A seed is a whole number from 0 up to $`2^{64} - 1`$. Any such number is as good as any other;
what matters is that you report the one you used.

## Step 5: Change the threshold

The threshold decides when the run stops: as a reminder, the run stops at the first round whose
worst imbalance is below it. A lower threshold asks for supply and demand to be closer, so it
should take more rounds. This script measures how many.

Create `threshold.py`. It runs the procedure twice, once at the default 5% threshold and once at 3%:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
for threshold in (5.0, 3.0):
    result = run(HahnelBook2021(threshold_pct=threshold), economy, seed=0)
    worst = hahnel.relative_imbalance(economy, result.plan).max()
    print(f"threshold {threshold}%: {result.summary.rounds} rounds, worst imbalance {100 * worst:.2f}%")
```

Three new things appear here:

- `for threshold in (5.0, 3.0):` repeats the indented lines below it, once with `threshold` equal
  to 5.0 and once with 3.0, the way the loop of `rounds.py` repeated once per round. The
  indentation (four spaces) marks which lines repeat. Keep it exactly as shown.
- `HahnelBook2021(threshold_pct=threshold)` changes one setting of the procedure. `threshold_pct`
  is the threshold in percent.
- `hahnel.relative_imbalance(economy, result.plan).max()` is the worst imbalance of the final
  plan, as in `rounds.py`. In the f-string, `:.2f` means "two decimals"; the fold under `rounds.py`
  explains the other formats.

Run it:

```sh
python threshold.py
```

```text
threshold 5.0%: 12 rounds, worst imbalance 4.54%
threshold 3.0%: 19 rounds, worst imbalance 2.91%
```

A stricter threshold costs rounds: 7 more on this economy.

In each run the worst imbalance of the final plan is slightly below the threshold, which is the
stopping rule at work. Hahnel (2021) reports runs at both thresholds, in Tables 9.1 (5%) and 9.2
(3%).

### The two passes of the loop

| Line | First pass | Second pass |
|---|---|---|
| `threshold` | `5.0` | `3.0` |
| `HahnelBook2021(threshold_pct=threshold)` | The procedure with `threshold_pct=5.0`, other settings at their defaults | The same with `threshold_pct=3.0` |
| `result.summary.rounds` | `12` | `19` |
| `hahnel.relative_imbalance(economy, result.plan)` | 500 numbers, starting `[0.03523723 0.03226916 0.03398422 ...` | 500 numbers, starting `[0.02618329 0.02617462 0.02611745 ...` |
| `worst = ... .max()` | `0.04540233668879637`, from commodity 268 | `0.029119331456397213`, from commodity 497 |
| `100 * worst` | `4.540233668879637` | `2.9119331456397215` |
| `{100 * worst:.2f}` | `4.54` | `2.91` |
| The printed line | `threshold 5.0%: 12 rounds, worst imbalance 4.54%` | `threshold 3.0%: 19 rounds, worst imbalance 2.91%` |

The first pass is the run of `first_run.py`: its worst imbalance, 4.54%, is the last line of the
output of `rounds.py`.

### Where the extra 7 rounds go

The procedure makes no random choices, and the threshold only decides when to stop. So the 3% run
goes through exactly the same 12 rounds as the 5% run, and then continues. Its worst imbalance,
round by round, from round 12 on:

| Round | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
|---|---|---|---|---|---|---|---|---|
| Worst imbalance | 4.54% | 4.08% | 3.74% | 3.72% | 3.49% | 3.29% | 3.06% | 2.91% |

Round 12 is below 5% but not below 3%. Round 19 is the first below 3%, so the 3% run stops there.

These values come from running `rounds.py` with `HahnelBook2021(threshold_pct=3.0,
record_trajectory=True)` in the line that starts `result = run(`. Try it: the first 12 lines are
the same as before, and 7 more follow.

## Step 6: When the round cap runs out

A procedure that does not converge would run for ever, so `HahnelBook2021` stops after at most 250
rounds (its setting `max_rounds`). Set the cap far too low to see what that looks like.

The script sets the cap to 5 rounds. As a reminder, `rounds.py` showed that the worst imbalance is
still 23.68% after round 5, far above 5%, so the run cannot converge within 5 rounds.

Create `round_cap.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run(HahnelBook2021(max_rounds=5), economy, seed=0)
print("rounds:", result.summary.rounds)
print("converged:", result.summary.converged)
print("diverged:", result.summary.diverged)
```

Run it:

```sh
python round_cap.py
```

```text
rounds: 5
converged: False
diverged: False
```

`converged: False` together with `diverged: False` says the run stopped because it spent its
rounds while every quantity stayed finite. That is a statement about the cap you set, not about the
mechanism.

A run that stops with `diverged: True` is a statement about the mechanism. Keep the two apart when
you report a run that did not converge.

### Line by line

The only new part is `HahnelBook2021(max_rounds=5)`: the procedure with `max_rounds` set to 5 and
every other setting at its default, including the 5% threshold.

| Expression | Value | What it means |
|---|---|---|
| `result.summary.rounds` | `5` | The run stopped after 5 rounds, the cap |
| `result.summary.converged` | `False` | In none of the 5 rounds was the worst imbalance below 5% |
| `result.summary.diverged` | `False` | Every quantity stayed finite |
| `hahnel.relative_imbalance(economy, result.plan).max()` | `0.23682966830799806` | Not printed by the script. The worst imbalance of the plan it returned, 23.68%, the same as round 5 of `rounds.py` |

`result.plan` is the plan of round 5. In it, 282 of the 500 commodities are 5% or more out of
balance. A plan from a run that did not converge is not a plan the procedure accepted.

<details>
<summary>The three combinations of <code>converged</code> and <code>diverged</code> you can see</summary>

| `converged` | `diverged` | What happened |
|---|---|---|
| `True` | `False` | The stopping rule held in some round, and the run stopped there ([step 2](Tutorial-First-Run#step-2-run-a-planning-procedure)) |
| `False` | `False` | The run spent its round cap, and every quantity stayed finite (this step) |
| `False` | `True` | A quantity in the plan became infinite or undefined, and the run stopped in that round |

</details>

## Step 7: Change the endowment

The data files do not contain the [endowment](Glossary#endowment), the quantity of each natural
resource and each kind of labour available in the period. `load_dep1ex` sets it to 1000, the value
the published experiments state, and you can pass another value.

As a reminder, in the economy of [step 2](Tutorial-First-Run#line-3-reading-the-file) commodities 300 to 499, the natural resources and the kinds
of labour, have an endowment of 1000, and commodities 0 to 299 have none. This script reads the file
twice, once with 1000 and once with 500, and runs the procedure on each at the 3% threshold.

Create `endowment.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

for endowment in (1000.0, 500.0):
    economy = load_dep1ex("dep1ex01.clj.gz", endowment=endowment)
    result = run(HahnelBook2021(threshold_pct=3.0), economy, seed=0)
    print(f"endowment {endowment}: {result.summary.rounds} rounds at the 3% threshold")
```

Run it:

```sh
python endowment.py
```

```text
endowment 1000.0: 19 rounds at the 3% threshold
endowment 500.0: 43 rounds at the 3% threshold
```

Halving the resources and labour more than doubles the rounds on this economy.

A round count is a property of the economy and the procedure together, so report the endowment
with any count you publish.

### The two passes of the loop

`load_dep1ex("dep1ex01.clj.gz", endowment=endowment)` passes the loop's number to the loader's
setting called `endowment`. The name on the left of `=` is the setting; the name on the right is
the loop variable. They happen to be spelled the same.

| Line | First pass | Second pass |
|---|---|---|
| `endowment` | `1000.0` | `500.0` |
| `economy.endowment[[0, 100, 200, 300, 400]]` | `[   0.    0.    0. 1000. 1000.]` | `[  0.   0.   0. 500. 500.]` |
| Commodities with an endowment | 200, each 1000 | 200, each 500 |
| `result.summary.rounds` | `19` | `43` |
| Worst imbalance of the final plan (not printed) | 2.91% | 2.94% |
| The printed line | `endowment 1000.0: 19 rounds at the 3% threshold` | `endowment 500.0: 43 rounds at the 3% threshold` |

`economy.endowment[[0, 100, 200, 300, 400]]` picks the first commodity of each of the five blocks.
Only the natural resources and the labour change; produced goods keep an endowment of 0.

The first pass is the 3% run of step 5, with the same 19 rounds. Both runs converge, and both end
just below 3%; they differ in how many rounds it took to get there.

## Key points

- `HahnelBook2021(record_trajectory=True)` keeps the plan of every round in
  `result.summary.trajectory`.
- `HahnelBook2021` makes no random choices, so seed 0 and seed 7 give the same plan. Pass and report
  a seed anyway: other procedures do draw at random.
- A stricter threshold costs rounds: 12 rounds at 5% and 19 at 3% on dep1ex01.
- `converged: False` with `diverged: False` means the round cap ran out. `diverged: True` is a
  statement about the mechanism.
- A round count belongs to the economy and the procedure together: with half the endowment the 3%
  run takes 43 rounds instead of 19. Report the endowment with any count.

## Exercises

1. Change `threshold.py` so that it runs at 5% and at 4%. How many rounds does the 4% run take, and
   where could you have read the answer before running it?

<details>
<summary>Answer</summary>

Change the loop line to `for threshold in (5.0, 4.0):`. The output:

```text
threshold 5.0%: 12 rounds, worst imbalance 4.54%
threshold 4.0%: 14 rounds, worst imbalance 3.74%
```

The table in [Where the extra 7 rounds go](#where-the-extra-7-rounds-go) already shows it: round 13
is at 4.08%, still above 4%, and round 14, at 3.74%, is the first below it.

</details>

2. In `round_cap.py`, set `max_rounds=12` instead of 5. What do you expect the three lines to say?

<details>
<summary>Answer</summary>

Round 12 is the first round below 5% (see the output of `rounds.py`), so a cap of 12 is just
enough. With `HahnelBook2021(max_rounds=12)` the script prints:

```text
rounds: 12
converged: True
diverged: False
```

</details>

3. Halving the endowment made the 3% run slower. Change `endowment.py` to compare 1000 with 2000.
   Does doubling it make the run faster?

<details>
<summary>Answer</summary>

With `for endowment in (1000.0, 2000.0):` the script prints:

```text
endowment 1000.0: 19 rounds at the 3% threshold
endowment 2000.0: 51 rounds at the 3% threshold
```

No: doubling the endowment also costs rounds on this economy, 51 instead of 19. More resources do
not by themselves mean a faster run, which is why a round count is reported together with the
endowment.

</details>

## Next

[Tutorial: How an economy is stored](Tutorial-How-An-Economy-Is-Stored).
