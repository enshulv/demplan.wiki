# Tutorial: The two-year experiment

This page runs an economy that changes between two periods, with a rule that ships with the
library: the two-year experiment of Hahnel (2021), chapter 9. It opens the two economies to show
what changed, and runs the experiment under several seeds.

**Before this page:** [Tutorial: Several periods](Tutorial-Several-Periods).

## What you will learn

- Run a rolling run with an evolution rule and a `next_procedure`, and say what each does.
- Find the first round of year two whose worst imbalance is below a threshold.
- Compare year one's economy and procedure with year two's.
- Say why a seed cannot reproduce a given row of Table 9.4, and how to compare with the table
  instead.

| Section | What you do | You save |
|---|---|---|
| [The two-year experiment](#the-two-year-experiment-of-hahnel-2021) | Rerun the two-year experiment of Hahnel (2021) | `two_years.py` |
| [What changed between the two years](#what-changed-between-the-two-years) | Put year one's economy and procedure next to year two's | `what_changed.py` |
| [Comparing with Table 9.4](#comparing-with-table-94) | See how year two moves with the seed | `seeds_vary.py` |

Open a terminal in the `my-research` folder with the environment active. Every script reads
`dep1ex01.clj.gz` and solves the whole economy once per period, so each takes from a few seconds to
half a minute.

## The two-year experiment of Hahnel (2021)

This section runs a rolling run with a rule that ships with the library, before you write your own.

Chapter 9 of Hahnel (2021) runs each experiment for two years:

1. Year one starts every price at 700 (a [cold start](Glossary#cold-start)).
2. Between the years every exponent of the production and utility functions moves by a small random step.
3. Year two starts from the prices where year one ended (a [warm start](Glossary#warm-start)).

Table 9.4 of the book reports year two's first round with every imbalance below 5% and the growth of real GDP between the years.

<details>
<summary>The terms, and the range of Table 9.4 over the 40 experiments</summary>

In the utility function of a consumer council, a good's exponent is the weight the council puts on that good.

Real GDP values output at fixed prices, so it moves only when quantities move.

Over the 40 experiments, the table's round counts average 6.525 and range from 5 to 8. Its GDP growth averages 2.446% and ranges from 2.178% to 2.659%.

</details>

The prefab `demplan.prefabs.hahnel` ships the three pieces:

| Piece | Role in `run_periods` | What it does |
|---|---|---|
| `perturb_exponents` | `advance=` | Adds one of 0.000, 0.001, 0.002, 0.003, 0.004 to every input exponent and one of −0.002, −0.001, 0, 0.001, 0.002 to every utility exponent, each drawn at random from the seed it receives, and raises `period` by one |
| `WarmStart` | `next_procedure=` | Builds year two's `HahnelBook2021` from year one's plan: its starting prices are the prices year one's last round returned |
| `real_gdp_growth` | after the run | Growth of real GDP between the two years, in percent, computed as the book computes it |

`next_procedure` is the second slot of `run_periods`. It receives the previous period's plan and returns the procedure for the next period. Without it, every period reuses the procedure object you passed.

A warm start needs `next_procedure`. The procedure object itself has to carry the starting prices, and the interface `solve(economy, seed)` has no room for them.

Save this as `two_years.py`:

```python
from demplan import load_dep1ex, run_periods
from demplan.prefabs.hahnel import (
    HahnelBook2021,
    WarmStart,
    perturb_exponents,
    real_gdp_growth,
    relative_imbalance,
)

economy = load_dep1ex("dep1ex01.clj.gz")
result = run_periods(
    economy,
    HahnelBook2021(threshold_pct=3.0),
    periods=2,
    seed=0,
    advance=perturb_exponents,
    next_procedure=WarmStart(record_trajectory=True),
)
year_one, year_two = result.periods

print("year one: period", year_one.economy.period,
      "| rounds to 3%:", year_one.result.summary.rounds)
print("year two: period", year_two.economy.period,
      "| rounds to 3%:", year_two.result.summary.rounds)
print("year two was built with advance seed", year_two.advance_seed)

first_below_5 = None
for number, plan in enumerate(year_two.result.summary.trajectory, start=1):
    worst = relative_imbalance(year_two.economy, plan).max() * 100
    if worst < 5:
        first_below_5 = number
        break
print("year two, first round below 5%:", first_below_5)

growth = real_gdp_growth(year_one.economy, year_one.result.plan,
                         year_two.economy, year_two.result.plan)
print("real GDP growth, %:", round(growth, 3))
```

```sh
python two_years.py
```

```text
year one: period 0 | rounds to 3%: 19
year two: period 1 | rounds to 3%: 10
year two was built with advance seed 7960286522194355700
year two, first round below 5%: 7
real GDP growth, %: 2.59
```

What each line of the output says:

| Output line | Where the number comes from | What it means |
|---|---|---|
| `year one: period 0 \| rounds to 3%: 19` | `year_one.economy.period`, `year_one.result.summary.rounds` | Year one's economy is period 0, and the cold start needed 19 rounds to get every imbalance below 3% |
| `year two: period 1 \| rounds to 3%: 10` | the same fields of `year_two` | `perturb_exponents` raised `period` to 1, and the warm start needed 10 rounds |
| `year two was built with advance seed 7960286522194355700` | `year_two.advance_seed` | The seed `perturb_exponents` drew its steps from: number [1] of `seeds.py` |
| `year two, first round below 5%: 7` | the `for` block | The first round of year two with every imbalance below 5% |
| `real GDP growth, %: 2.59` | `real_gdp_growth` | Growth of real GDP from year one's plan to year two's plan |

### What the call to `run_periods` sets up

Compared with `periods_static.py`, the call has two more arguments and a different threshold:

| Argument | Value | What it does here |
|---|---|---|
| `economy` | the economy of `dep1ex01.clj.gz` | Year one's economy, `period` 0 |
| `procedure` | `HahnelBook2021(threshold_pct=3.0)` | Year one's procedure: every price starts at 700, and it stops when every imbalance is below 3% |
| `periods` | 2 | Year one and year two |
| `seed` | 0 | The four seeds come from `split_seed(0, 4)` |
| `advance` | `perturb_exponents` | Builds year two's economy from year one's |
| `next_procedure` | `WarmStart(record_trajectory=True)` | Builds year two's procedure from year one's plan |

In order, `run_periods` then does four things:

```text
1. solve year one    HahnelBook2021(threshold_pct=3.0) on the period 0 economy, seed [0]
                     → year one's plan, after 19 rounds
2. advance           perturb_exponents(period 0 economy, year one's plan, seed [1])
                     → the period 1 economy, with every exponent moved a little
3. next_procedure    WarmStart(record_trajectory=True)(year one's plan)
                     → year two's HahnelBook2021, starting at the prices year one ended with
4. solve year two    that procedure on the period 1 economy, seed [2]
                     → year two's plan, after 10 rounds
```

After year two nothing more runs, because year two is the last period. [What changed between the two years](#what-changed-between-the-two-years) below opens the two economies and shows the changes steps 2 and 3 made.

### What the rest of the script does

- Both years run to a 3% threshold, the setting of demplan's own reproduction of the book's tables. `WarmStart()` uses 3% unless you pass another `threshold_pct`.
- `year_one, year_two = result.periods` gives the two entries of `result.periods` a name each: the first becomes `year_one`, the second `year_two`.
- `record_trajectory=True` makes year two keep the plan of every round in `summary.trajectory`, a list with one plan per round.
- The `for` block finds the first round whose worst imbalance is below 5%. That is the number Table 9.4 reports. To use another threshold, change the `5` in the `if` line.
- `year_two.advance_seed` is the seed `perturb_exponents` drew its random steps from: 7960286522194355700, the second number `seeds.py` printed.
- `real_gdp_growth` takes year one's economy and plan and year two's economy and plan, four arguments, and returns one number. `round(growth, 3)` rounds it to three decimals for printing.

Year two ran 10 rounds, so `year_two.result.summary.trajectory` holds 10 plans. The `for` block looks at them in order. The worst imbalance of each round, rounded here to two decimals:

| Round (`number`) | Worst imbalance, % (`worst`) | `worst < 5`? | What the loop does |
|---|---|---|---|
| 1 | 24.52 | No | Goes on to the next round |
| 2 | 19.43 | No | Goes on |
| 3 | 15.8 | No | Goes on |
| 4 | 8.28 | No | Goes on |
| 5 | 6.75 | No | Goes on |
| 6 | 8.58 | No | Goes on |
| 7 | 4.52 | Yes | Stores 7 in `first_below_5`, then `break` leaves the loop |

The loop never looks at rounds 8 to 10. Their worst imbalances are 3.83, 3.08 and 2.99. Round 10 is the first below 3%, which is why year two stopped there.

<details>
<summary>How the <code>for</code> block works, and why the advance seed is the second number</summary>

**The `for` block.** It walks through the plans of the rounds as [`rounds.py`](Tutorial-Rounds-And-Settings#watch-every-round) did, with `enumerate` and `relative_imbalance`. What is new:

- `if worst < 5:` runs the two indented lines below it only when the worst imbalance is below 5: they keep the round number, and `break` leaves the loop.
- If no round gets below the threshold, `first_below_5` stays `None`.

**The advance seed.** A run of two periods needs two seeds per period, four in all, and `run_periods` takes them from `split_seed(0, 4)`. These are the first four numbers that `seeds.py` printed: `split_seed` gives the same first numbers however many you ask for. The advance seed of year two is the second of them, 7960286522194355700.

</details>

<details>
<summary>The rest of the Python in <code>two_years.py</code>, one piece at a time</summary>

- **`result = run_periods(` … `)`** is one call written over several lines, one argument per line, as the import list of [`compare_details.py`](Tutorial-Comparing-On-dep1ex01#step-4-look-closer) ran over several lines.
- **`year_one, year_two = result.periods`** works because `result.periods` has exactly two entries. With three entries it would stop with an error.
- **`first_below_5 = None`** sets the name before the loop, so that it exists even when no round is below 5%.

</details>

### What changed between the two years

`two_years.py` printed round counts. This script opens the two economies and puts them side by side, so you can see what `perturb_exponents` and `WarmStart` changed. It runs the same two years without `record_trajectory`.

Save this as `what_changed.py`:

```python
import numpy as np
from demplan import load_dep1ex, run_periods
from demplan.prefabs.hahnel import HahnelBook2021, WarmStart, perturb_exponents

economy = load_dep1ex("dep1ex01.clj.gz")
result = run_periods(
    economy,
    HahnelBook2021(threshold_pct=3.0),
    periods=2,
    seed=0,
    advance=perturb_exponents,
    next_procedure=WarmStart(),
)
before = result.periods[0].economy
after = result.periods[1].economy

print("period:", before.period, "->", after.period)

print("input_coefficient, first 3 entries:")
print("  before:", before.input_coefficient[:3].round(4))
print("  after: ", after.input_coefficient[:3].round(4))
print("  step:  ", (after.input_coefficient[:3] - before.input_coefficient[:3]).round(3))

old = before.consumer_extra["utility_exponent"]
new = after.consumer_extra["utility_exponent"]
print("utility_exponent of consumer unit 0, first 3 entries:")
print("  before:", old[0, :3].round(5))
print("  after: ", new[0, :3].round(5))
print("  step:  ", (new[0, :3] - old[0, :3]).round(3))

print("endowment the same:", np.array_equal(before.endowment, after.endowment))
print("units and consumer units:", before.n_units, before.n_consumers,
      "->", after.n_units, after.n_consumers)

year_two_procedure = WarmStart()(result.periods[0].result.plan)
print("starting prices, first 3 commodities:")
print("  year one:", HahnelBook2021().initial_price)
print("  year two:", np.round(year_two_procedure.initial_price[:3], 2))
```

```sh
python what_changed.py
```

It takes about ten seconds:

```text
period: 0 -> 1
input_coefficient, first 3 entries:
  before: [0.1571 0.1507 0.1503]
  after:  [0.1611 0.1547 0.1533]
  step:   [0.004 0.004 0.003]
utility_exponent of consumer unit 0, first 3 entries:
  before: [0.00705 0.0099  0.00931]
  after:  [0.00605 0.0099  0.01131]
  step:   [-0.001  0.     0.002]
endowment the same: True
units and consumer units: 30000 30000 -> 30000 30000
starting prices, first 3 commodities:
  year one: 700.0
  year two: [685.03 700.9  719.22]
```

The same output as a before-and-after table:

| | Year one (period 0) | Year two (period 1) | Changed by |
|---|---|---|---|
| `period` | 0 | 1 | `perturb_exponents` |
| `input_coefficient`, entries 0 to 2 | 0.1571, 0.1507, 0.1503 | 0.1611, 0.1547, 0.1533 | `perturb_exponents`: steps of 0.004, 0.004, 0.003 |
| `utility_exponent` of consumer unit 0, entries 0 to 2 | 0.00705, 0.0099, 0.00931 | 0.00605, 0.0099, 0.01131 | `perturb_exponents`: steps of −0.001, 0, 0.002 |
| `endowment` | as read from the file | the same | Nothing |
| Producing units, consumer units | 30000, 30000 | 30000, 30000 | Nothing |
| Starting prices, commodities 0 to 2 | 700 for every commodity | 685.03, 700.9, 719.22 | `WarmStart` |

What to read from it:

- In a dep1ex economy, `input_coefficient` holds the input exponents of the producing units' production functions. Entries 0 to 2 are the first three inputs of producing unit 0.
- `consumer_extra["utility_exponent"]` holds the utility exponents, one row per consumer unit.
- Every step is one of the five values in the table of [the three pieces](#the-two-year-experiment-of-hahnel-2021): 0.004 and 0.003 among the input steps, −0.001, 0 and 0.002 among the utility steps.
- The endowment and the number of units did not change. `perturb_exponents` changes the exponents and `period`, nothing else.
- The procedure changed too, though it is not part of the economy: year two starts from the prices year one ended with, not from 700.

The script, line by line:

| Line | Value | What happened |
|---|---|---|
| `before = result.periods[0].economy` | the period 0 economy | Entry 0 of `result.periods` is year one |
| `after = result.periods[1].economy` | the period 1 economy | The economy `perturb_exponents` returned |
| `before.input_coefficient[:3]` | `[0.1571 0.1507 0.1503]` after `.round(4)` | `[:3]` cuts out entries 0, 1 and 2; `.round(4)` rounds to four decimals for printing |
| `after.input_coefficient[:3] - before.input_coefficient[:3]` | `[0.004 0.004 0.003]` after `.round(3)` | numpy subtracts entry by entry: the step each exponent took |
| `old[0, :3]` | `[0.00705 0.0099 0.00931]` after `.round(5)` | `utility_exponent` has two dimensions: row 0 is consumer unit 0, `:3` its entries 0 to 2 |
| `np.array_equal(before.endowment, after.endowment)` | `True` | The two endowment arrays hold the same numbers |
| `WarmStart()(result.periods[0].result.plan)` | a `HahnelBook2021` | Builds year two's procedure from year one's plan, as `run_periods` did in step 3 |
| `HahnelBook2021().initial_price` | `700.0` | The default: one starting price for every commodity |
| `year_two_procedure.initial_price[:3]` | `[685.03 700.9 719.22]` after rounding | One starting price per commodity, taken from year one's plan |

<details>
<summary>The Python in <code>what_changed.py</code>, one piece at a time</summary>

- **`np.round(array, 2)`** rounds every entry, like `array.round(2)`.
- **`array_a - array_b`** subtracts entry by entry, as `+` adds entry by entry in [`balance_by_hand.py`](Tutorial-The-Difference-Report#supply-minus-use-rebuilt-by-hand).
- **`WarmStart()(plan)`** has two pairs of brackets. `WarmStart()` creates the object with its default settings; the second pair calls that object with the plan, the way `run_periods` calls it between the periods.

</details>

### Comparing with Table 9.4

No seed reproduces a given row of Table 9.4, because the random steps of the book's own runs cannot be recovered. Compare your runs with the table as a distribution.

Save this as `seeds_vary.py` to see how year two moves with the seed:

```python
from demplan import load_dep1ex, run_periods
from demplan.prefabs.hahnel import HahnelBook2021, WarmStart, perturb_exponents

economy = load_dep1ex("dep1ex01.clj.gz")
for seed in range(5):
    result = run_periods(
        economy,
        HahnelBook2021(threshold_pct=3.0),
        periods=2,
        seed=seed,
        advance=perturb_exponents,
        next_procedure=WarmStart(),
    )
    year_one, year_two = result.periods
    print("seed", seed, "| year one:", year_one.result.summary.rounds,
          "| year two:", year_two.result.summary.rounds)
```

`range(5)` is the numbers 0 to 4. The loop runs the whole two-year run of `two_years.py` five times, with `seed` equal to 0, then 1, then 2, 3 and 4, and prints both round counts each time. The file is read once, before the loop.

```sh
python seeds_vary.py
```

It takes about twenty seconds:

```text
seed 0 | year one: 19 | year two: 10
seed 1 | year one: 19 | year two: 10
seed 2 | year one: 19 | year two: 10
seed 3 | year one: 19 | year two: 9
seed 4 | year one: 19 | year two: 9
```

Year one never changes: it runs before any random step. Year two depends on the steps `perturb_exponents` drew.

In more detail: each seed gives a different list from `split_seed`. Year one solves with number [0] of its list, but `HahnelBook2021` ignores its seed, so year one is the same every time. `perturb_exponents` draws its steps from number [1], so each seed moves the exponents differently, and year two's round count moves with them.

## Key points

- `advance=perturb_exponents` builds year two's economy; `next_procedure=WarmStart()` builds year
  two's procedure from year one's plan.
- A warm start needs `next_procedure`, because `solve(economy, seed)` has no room for starting
  prices.
- `perturb_exponents` changes the exponents and `period`, nothing else; `WarmStart` starts year two
  at the prices year one ended with.
- Year one is the same under every seed; year two moves with the random steps drawn from its
  advance seed.
- No seed reproduces a given row of Table 9.4. Compare your runs with the table as a distribution.

## Exercises

1. Change the `if` line of `two_years.py` to find the first round of year two below 3%. Which
   round do you expect, from the table under the script?

<details>
<summary>Answer</summary>

Round 10: its worst imbalance, 2.99%, is the first below 3%, which is also why year two stopped
there. With `if worst < 3:` and the name `first_below_3` in place of `first_below_5`, the loop
prints:

```text
year two, first round below 3%: 10
```

</details>

2. Run `seeds_vary.py` with `range(5, 8)`, the seeds 5, 6 and 7. Does year one change?

<details>
<summary>Answer</summary>

```text
seed 5 | year one: 19 | year two: 9
seed 6 | year one: 19 | year two: 10
seed 7 | year one: 19 | year two: 10
```

Year one does not change: it runs before any random step, and `HahnelBook2021` ignores its seed.
Year two takes 9 or 10 rounds, depending on the steps `perturb_exponents` drew.

</details>

## Next

[Tutorial: Your own evolution rule](Tutorial-Your-Own-Evolution-Rule).
