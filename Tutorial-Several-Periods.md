# Tutorial: Several periods

This page runs a planning procedure for more than one period.

| Section | What you do |
|---|---|
| [Static](#static-the-same-economy-three-times) | Run the same economy three times |
| [Where the seeds come from](#where-the-seeds-come-from) | See how one seed becomes a seed per period |
| [The two-year experiment](#the-two-year-experiment-of-hahnel-2021) | Rerun the two-year experiment of Hahnel (2021) |
| [Your own evolution rule](#writing-your-own-evolution-rule) | Write your own rule for how the economy changes between periods |
| [The cross-period report](#the-cross-period-report) | Read the report that checks the whole run rather than one period |
| [When something goes wrong](#when-something-goes-wrong) | The warnings and errors a multi-period run can raise |

**Before this page:** [Tutorial: Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in [Each time you come back](Tutorial-Installing#each-time-you-come-back). `dep1ex01.clj.gz` must be in that folder.

Each script below is complete. Create it the way [Tutorial: First run](Tutorial-First-Run) showed, save it in the `my-research` folder under the name given above it, and run it with `python <name>.py`.

## Periods and evolution rules

A [period](Glossary#period) is one planning year, or whatever time step your model uses. One `Economy` describes one period. Its field `period` says which one, counting from 0.

Between two periods the economy can change: resources run down, technology improves, the population grows. The rule that says what the economy becomes after a period's plan is the [evolution rule](Glossary#evolution-rule). demplan calls it `advance`.

The library ships no default rule, because every such rule is a claim about how an economy works. You write it, or you take one from a [prefab](Glossary#prefab).

demplan uses the word [round](Glossary#round) for the steps inside one period's planning, and period for the steps from one plan to the next.

`run_periods` runs a procedure once per period and keeps every period's economy and result together. It has two modes:

- **Static.** You pass no evolution rule. Every period solves the same economy.
- **Rolling.** You pass an evolution rule. Each period solves the economy the rule made from the previous period's economy and plan.

## Static: the same economy three times

Save this as `periods_static.py`:

```python
from demplan import load_dep1ex, run_periods
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run_periods(economy, HahnelBook2021(), periods=3, seed=0)

for period in result.periods:
    summary = period.result.summary
    print("period", period.index,
          "| economy.period:", period.economy.period,
          "| rounds:", summary.rounds,
          "| converged:", summary.converged)
    print("  solve seed:", period.solve_seed, "| advance seed:", period.advance_seed)

print("same economy every period:",
      result.periods[0].economy is result.periods[2].economy)
```

Run it:

```sh
python periods_static.py
```

It takes a few seconds and prints:

```text
period 0 | economy.period: 0 | rounds: 12 | converged: True
  solve seed: 16294208416658607535 | advance seed: None
period 1 | economy.period: 0 | rounds: 12 | converged: True
  solve seed: 487617019471545679 | advance seed: None
period 2 | economy.period: 0 | rounds: 12 | converged: True
  solve seed: 1961750202426094747 | advance seed: None
same economy every period: True
```

The three periods agree because the economy did not change and `HahnelBook2021` does not use its seed: the price rule of the book has no random step.

`result.periods` holds one entry per period. Each entry carries:

| Field | What it holds |
|---|---|
| `index` | The position in the run, from 0 |
| `economy` | The economy this period solved |
| `result` | What `run` returned for this period: `plan`, `summary`, `differences` (see [Tutorial: First run](Tutorial-First-Run)) |
| `solve_seed` | The seed passed to the procedure's `solve` |
| `advance_seed` | The seed passed to the evolution rule that made this period's economy; `None` in the first period and in a static run |

## Where the seeds come from

You give `run_periods` one [seed](Glossary#seed). It turns that seed into two numbers per period with `split_seed`: the first for the procedure, the second for the evolution rule that builds the next period.

Save this as `seeds.py`:

```python
from demplan import split_seed

for word in split_seed(0, 6):
    print(word)
```

```sh
python seeds.py
```

```text
16294208416658607535
7960286522194355700
487617019471545679
17909611376780542444
1961750202426094747
6038094601263162090
```

Compare with the static run:

- Period 0 solved with the first number, period 1 with the third, period 2 with the fifth.
- The second and fourth are reserved for the evolution rule.
- The sixth goes unused because no period follows period 2.

The layout is fixed, so a run of five periods repeats the first three periods of this run exactly, seed for seed.

> [!NOTE]
> A seed is a whole number from 0 to $`2^{64} - 1`$. Use the one seed you report in your paper; do not seed parts of the run by hand.

## The two-year experiment of Hahnel (2021)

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

What the script does:

- Both years run to a 3% threshold, the setting of demplan's own reproduction of the book's tables. `WarmStart()` uses 3% unless you pass another `threshold_pct`.
- `year_one, year_two = result.periods` gives the two entries of `result.periods` a name each: the first becomes `year_one`, the second `year_two`.
- `record_trajectory=True` makes year two keep the plan of every round in `summary.trajectory`, a list with one plan per round.
- The `for` block finds the first round whose worst imbalance is below 5%. That is the number Table 9.4 reports. To use another threshold, change the `5` in the `if` line.
- `year_two.advance_seed` is the seed `perturb_exponents` drew its random steps from: 7960286522194355700, the second number `seeds.py` printed.

<details>
<summary>How the <code>for</code> block works, and why the advance seed is the second number</summary>

**The `for` block.**

- `enumerate(..., start=1)` hands out the plans one at a time together with a round number that starts at 1, so `number` is the round and `plan` its plan.
- `relative_imbalance` rebuilds that round's imbalance per commodity, `.max()` takes the worst one and `* 100` turns the fraction into a percentage.
- `if worst < 5:` runs the two indented lines below it only when the worst imbalance is below 5: they keep the round number, and `break` leaves the loop.
- If no round gets below the threshold, `first_below_5` stays `None`.

**The advance seed.** A run of two periods needs two seeds per period, four in all, and `run_periods` takes them from `split_seed(0, 4)`. These are the first four numbers that `seeds.py` printed: `split_seed` gives the same first numbers however many you ask for. The advance seed of year two is the second of them, 7960286522194355700.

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

## Writing your own evolution rule

An evolution rule is a [function](Glossary#function) with three arguments that returns the next economy:

```text
advance(economy, plan, seed) -> Economy
```

- `economy` and `plan` are the period that just ended.
- `seed` is the number `run_periods` reserved for this step. Draw every random number from it (with `demplan.rng(seed)`), and keep nothing between calls, so that the same seed gives the same economy.

An `Economy` cannot be edited in place. You build the next one with `dataclasses.replace`, which copies the economy, swaps the fields you name and checks the result again. [Tutorial: Building your own economy](Tutorial-Building-Your-Own-Economy) explains this in detail.

The rule below treats natural resources as a stock, an amount that carries over from one period to the next: what a period uses is gone in the next period. It uses two helpers:

- `plan.endowment_use(economy, commodities)` returns how much of the listed commodities the plan's producing units used as inputs.
- `hahnel.natural_resources(economy)` lists the natural resources of a dep1ex economy.

Save this as `my_rule.py`:

```python
import dataclasses

import numpy as np
from demplan import load_dep1ex, run_periods
from demplan.prefabs import HahnelBook2021, hahnel


def deplete(economy, plan, seed):
    """Natural resources are a stock: what one period uses is gone in the next."""
    nature = hahnel.natural_resources(economy)
    used = plan.endowment_use(economy, nature)
    endowment = np.array(economy.endowment)
    endowment[nature] -= used[nature]
    return dataclasses.replace(economy, period=economy.period + 1, endowment=endowment)


economy = load_dep1ex("dep1ex01.clj.gz")
nature = hahnel.natural_resources(economy)
result = run_periods(
    economy,
    HahnelBook2021(),
    periods=3,
    seed=0,
    advance=deplete,
    resources=nature,
    constraints=("cumulative_resource_use",),
)

for period in result.periods:
    summary = period.result.summary
    print("period", period.economy.period,
          "| rounds:", summary.rounds,
          "| converged:", summary.converged,
          "| endowment of the first 3 resources:",
          period.economy.endowment[nature[:3]].round(2))

report = result.differences
print()
print("initial endowment of the first 3 resources:", report.initial_endowment[:3])
print("cumulative use, one row per period:")
print(report.cumulative_use[:, :3].round(2))
print("initial endowment minus cumulative use:")
print(report.resource_difference[:, :3].round(2))
print()
print("consumer units per period:", report.consumer_units)
for row in report.coverage:
    print(row.name, "| computed:", row.computed,
          "| declared constraint:", row.declared_constraint)
    if row.why_not_computed:
        print("   why not:", row.why_not_computed)
```

`advance=deplete` hands the function itself to `run_periods`, without brackets: `run_periods` calls it after each period.

`np.array(economy.endowment)` makes a copy you can change. The economy's own arrays are read-only.

<details>
<summary>How a function definition reads: <code>def</code>, the indented body, <code>return</code></summary>

This script defines a function of its own for the first time in the tutorial. How the definition reads:

- `def deplete(economy, plan, seed):` starts the definition. `def` means "define"; `deplete` is the function's name; the names in brackets are its arguments, the values it receives each time it is called. The line ends with a colon.
- The indented lines below it are the function's body. Python runs them only when something calls the function, here `run_periods` after each period. The indentation (four spaces) marks where the body ends: the first line that is not indented, `economy = load_dep1ex(...)`, is outside the function again.
- The line in triple quotes, `"""Natural resources ... next."""`, is a docstring: a description for people who read the code. It changes nothing in what the function does, and you may leave it out.
- `return` ends the function and hands its value back to the caller. Here that value is the next period's economy.

</details>

```sh
python my_rule.py
```

It takes about half a minute:

```text
period 0 | rounds: 12 | converged: True | endowment of the first 3 resources: [1000. 1000. 1000.]
period 1 | rounds: 47 | converged: True | endowment of the first 3 resources: [35.92 40.22 32.53]
period 2 | rounds: 65 | converged: True | endowment of the first 3 resources: [-1.69 -1.85 -1.52]

initial endowment of the first 3 resources: [1000. 1000. 1000.]
cumulative use, one row per period:
[[ 964.08  959.78  967.47]
 [1001.69 1001.85 1001.52]
 [1002.89 1003.66 1002.58]]
initial endowment minus cumulative use:
[[35.92 40.22 32.53]
 [-1.69 -1.85 -1.52]
 [-2.89 -3.66 -2.58]]

consumer units per period: [30000 30000 30000]
cumulative_resource_use | computed: True | declared constraint: True
consumer_unit_count | computed: True | declared constraint: False
capital_stock_non_negativity | computed: False | declared constraint: False
   why not: the data model has no capital stock, so there is no stock to test
stock_flow_identity | computed: False | declared constraint: False
   why not: the data model has no stock carried from one period to the next, so there is no identity to form
```

Read the first three lines first:

- Period 1 starts with about 36 units of each resource and needs 47 rounds.
- Period 1's plan then uses slightly more than it had. The procedure stops as soon as every imbalance is below 5%, so a plan can overdraw a commodity by up to that margin.
- Period 2 therefore starts with a negative endowment, and the procedure still reports `converged: True`.

Each period's procedure answers the question it was given, and each answer passes its own checks. Only the run as a whole shows that the stock was overdrawn. That is the reason for the cross-period report.

## The cross-period report

`result.differences` is the cross-period report. `run_periods` computes it after the last period. It has two parts: cumulative resource use and consumer units. A coverage table says which checks were computed.

### Cumulative resource use

`resources=` declares which commodities are a stock that period 0's endowment has to cover for the whole run. With `resources=` given, the report holds:

| Field | Shape | Meaning |
|---|---|---|
| `initial_endowment` | one entry per declared resource | Period 0's endowment |
| `cumulative_use` | one row per period | Input use of each resource, summed from period 0 up to that period |
| `resource_difference` | one row per period | `initial_endowment` minus `cumulative_use`, signed; negative means the run has used more than period 0 had |

The library does not guess which commodities are a stock. In dep1ex both natural resources and labour are endowments, and whether labour renews each year is your statement, not the data's.

<details>
<summary>When the resource part is not computed</summary>

Without `resources=`, the three fields are `None` and `why_resources_not_computed` says why:

```text
no resources were declared: pass resources= with the commodities whose input use draws on the initial endowment
```

The same happens when the number of commodities changes between periods, because index 5 would then name a different commodity in different periods.

</details>

### Consumer units

`consumer_units` counts the consumer units in each period and `consumer_unit_change` the change from one period to the next. This part is always computed.

### The coverage table

The [coverage table](Glossary#coverage-table) `report.coverage` has four rows, always in this order:

| Row | Computed? |
|---|---|
| `cumulative_resource_use` | When `resources=` is given |
| `consumer_unit_count` | Always |
| `capital_stock_non_negativity` | Never: the data model has no capital stock (the machines, buildings and other produced means of production an economy has built up) |
| `stock_flow_identity` | Never: the data model carries no stock from one period to the next. The identity would say that a stock at the end of a period equals the stock at its start, plus what was added, minus what was used up |

The last two rows are there so that a reader of your results sees what the library could not check.

`constraints=` names the rows your study treats as constraints. The library copies that declaration into `declared_constraint` and does not judge the numbers against it. A name that is not one of the four rows raises `ValueError` listing the four.

`differences=False` in `run_periods` switches off both the per-period reports and the cross-period report.

## When something goes wrong

An error inside your rule, your procedure or `next_procedure` stops the whole run. `run_periods` returns nothing for the periods that did finish, so rerun after the fix.

<details>
<summary>Warning: the period number did not move (<code>PeriodWarning</code>)</summary>

If your rule forgets `period=economy.period + 1`, `run_periods` continues with the economy as returned and warns you. The line ends in:

```text
PeriodWarning: advance returned an economy with period 0, expected 1; pass check_period=False to silence this warning
```

Add `period=economy.period + 1` to the `dataclasses.replace` call. Pass `check_period=False` only when your model numbers its periods another way.

</details>

<details>
<summary>The rule returned nothing (<code>TypeError</code>)</summary>

A rule that builds the next economy but has no `return` line stops the run with:

```text
TypeError: advance returned NoneType after period 0, expected an Economy
```

</details>

<details>
<summary>Zero periods (<code>ValueError</code>)</summary>

`periods=0` stops the run with:

```text
ValueError: periods must be an integer of at least 1, got 0
```

</details>

## What you have now

You can run a procedure over several periods, with or without an evolution rule, and read the cross-period report. [Tutorial: Reproducible results](Tutorial-Reproducible-Results) shows how to record a multi-period run so that someone else can repeat it.

## Next

[Tutorial: Real input-output data](Tutorial-Real-Input-Output-Data).
