# Tutorial: Your own evolution rule

This page writes an evolution rule of your own, a rule that runs down natural resources as a
stock, and watches it work period by period. It then reads the cross-period report, which checks
the run as a whole rather than one period.

**Before this page:** [Tutorial: The two-year experiment](Tutorial-The-Two-Year-Experiment).

## What you will learn

- Write a function with `def`, and pass it to `run_periods` as the evolution rule.
- Build the next period's economy with `dataclasses.replace`.
- Declare a stock with `resources=`, and read cumulative use and the coverage table.
- Recognise the warnings and errors a rule can raise.

| Section | What you do | You save |
|---|---|---|
| [Your own evolution rule](#writing-your-own-evolution-rule) | Write your own rule for how the economy changes between periods, and watch it work | `my_rule_steps.py`, `my_rule.py` |
| [The cross-period report](#the-cross-period-report) | Read the report that checks the whole run rather than one period | |
| [When something goes wrong](#when-something-goes-wrong) | The warnings and errors a multi-period run can raise | |

Open a terminal in the `my-research` folder with the environment active. The scripts read
`dep1ex01.clj.gz` and take about half a minute each.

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

This section builds the rule in five steps: its outline, a run that prints what each line produces, the values of each line, what it returns, and finally the full script with the cross-period report.

### Step 1: the outline of a rule

Every evolution rule has this outline:

```text
def deplete(economy, plan, seed):       ← the rule's name, and the three arguments it receives
    """What the rule does."""           ← a description for people; optional
    ...                                 ← the body: compute the next economy
    return next_economy                 ← hand the next economy back to run_periods
```

- `def` starts the definition of a function. The name, here `deplete`, is yours to choose.
- The three names in brackets are filled in by `run_periods` each time it calls the rule. Inside the body, `economy` is the period that just ended, `plan` its plan, `seed` the reserved seed.
- The indented lines are the body. Python runs them only when the rule is called, not when it reads the file.
- `return` hands the next economy back. `run_periods` then solves it as the next period.

You pass the rule to `run_periods` as `advance=deplete`.

### Step 2: run the rule with a print after each line

The rule in this step has a `print` after each line of its body, so that you can watch it work. Otherwise it is the rule of `my_rule.py` in Step 5.

Save this as `my_rule_steps.py`:

```python
import dataclasses

import numpy as np
from demplan import load_dep1ex, run_periods
from demplan.prefabs import HahnelBook2021, hahnel


def deplete(economy, plan, seed):
    """Natural resources are a stock: what one period uses is gone in the next."""
    # The print lines show what the line above them produced.
    print("deplete called: economy.period =", economy.period, "| seed =", seed)
    nature = hahnel.natural_resources(economy)
    print("  nature:", len(nature), "commodities, from", nature[0], "to", nature[-1])
    used = plan.endowment_use(economy, nature)
    print("  used, commodities 300 to 302:", used[300:303].round(2))
    print("  used, commodity 0 (not in nature):", used[0])
    endowment = np.array(economy.endowment)
    print("  endowment before, 300 to 302:", endowment[300:303].round(2))
    endowment[nature] -= used[nature]
    print("  endowment after,  300 to 302:", endowment[300:303].round(2))
    print("  endowment of labour 400, unchanged:", endowment[400])
    following = dataclasses.replace(economy, period=economy.period + 1, endowment=endowment)
    print("  returning an economy with period", following.period)
    return following


economy = load_dep1ex("dep1ex01.clj.gz")
result = run_periods(economy, HahnelBook2021(), periods=3, seed=0, advance=deplete)
print("periods in the result:", len(result.periods))
```

`advance=deplete` hands the function itself to `run_periods`, without brackets: `run_periods` calls it after each period.

<details>
<summary>How a function definition reads: <code>def</code>, the indented body, <code>return</code></summary>

This script defines a function of its own for the first time in the tutorial. Step 1 above gave the outline; three details:

- `def` means "define", and the `def` line ends with a colon.
- The indentation (four spaces) marks where the body ends: the first line that is not indented, `economy = load_dep1ex(...)`, is outside the function again.
- The line in triple quotes, `"""Natural resources ... next."""`, is a docstring: a description for people who read the code. It changes nothing in what the function does, and you may leave it out.

</details>

```sh
python my_rule_steps.py
```

It takes about half a minute:

```text
deplete called: economy.period = 0 | seed = 7960286522194355700
  nature: 100 commodities, from 300 to 399
  used, commodities 300 to 302: [964.08 959.78 967.47]
  used, commodity 0 (not in nature): 0.0
  endowment before, 300 to 302: [1000. 1000. 1000.]
  endowment after,  300 to 302: [35.92 40.22 32.53]
  endowment of labour 400, unchanged: 1000.0
  returning an economy with period 1
deplete called: economy.period = 1 | seed = 17909611376780542444
  nature: 100 commodities, from 300 to 399
  used, commodities 300 to 302: [37.61 42.07 34.05]
  used, commodity 0 (not in nature): 0.0
  endowment before, 300 to 302: [35.92 40.22 32.53]
  endowment after,  300 to 302: [-1.69 -1.85 -1.52]
  endowment of labour 400, unchanged: 1000.0
  returning an economy with period 2
periods in the result: 3
```

The rule ran twice: once after period 0 and once after period 1. There is no third call, because no period follows period 2.

The two seeds are numbers [1] and [3] from [Where the seeds come from](Tutorial-Several-Periods#where-the-seeds-come-from). `deplete` receives them but draws nothing at random, so it does not use them.

### Step 3: what each line produced

The values below are what `my_rule_steps.py` printed. As a reminder, in `dep1ex01.clj.gz` commodities 300 to 399 are the natural resources and 400 to 499 the kinds of labour, and period 0 gives each of them an endowment of 1000.

| Line | First call, after period 0 | Second call, after period 1 | What happened |
|---|---|---|---|
| `def deplete(economy, plan, seed):` | `economy.period` is 0; `seed` is 7960286522194355700 | `economy.period` is 1; `seed` is 17909611376780542444 | `run_periods` passes the period that just ended, its plan and its reserved seed |
| `nature = hahnel.natural_resources(economy)` | 100 commodities, 300 to 399 | the same | The numbers of the commodities labelled as natural resources, as an array |
| `used = plan.endowment_use(economy, nature)` | 964.08, 959.78, 967.47 for commodities 300 to 302; 0.0 for commodity 0 | 37.61, 42.07, 34.05 for 300 to 302 | One entry per commodity, 500 in all: what the plan used as inputs for the commodities in `nature`, and 0 for every other commodity |
| `endowment = np.array(economy.endowment)` | 1000, 1000, 1000 for 300 to 302 | 35.92, 40.22, 32.53 | A copy of the endowment that you can change |
| `endowment[nature] -= used[nature]` | 35.92, 40.22, 32.53 | −1.69, −1.85, −1.52 | Subtracts the use, at the positions in `nature` only; labour 400 stays 1000.0 |
| `return dataclasses.replace(...)` | an economy with `period` 1 | an economy with `period` 2 | The next period's economy, handed back to `run_periods` |

`np.array(economy.endowment)` makes a copy you can change. The economy's own arrays are read-only.

The subtraction, for commodity 300:

```math
\begin{aligned}
\text{after period 0:}\quad & 1000 - 964.08 = 35.92
\\ \text{after period 1:}\quad & 35.92 - 37.61 = -1.69
\end{aligned}
```

`endowment[nature] -= used[nature]` changes only the positions listed in `nature`. Around the edges of that list, in the first call:

```text
commodity           298     299   │  300      301      302     …  398      399   │  400     401
                    intermediate  │  natural resources                         │  labour
in nature?          no      no    │  yes      yes      yes        yes      yes   │  no      no
endowment before    0       0     │  1000     1000     1000       1000     1000  │  1000    1000
used                0       0     │  964.08   959.78   967.47     964.66   962.39│  0       0
endowment after     0       0     │  35.92    40.22    32.53      35.34    37.61 │  1000    1000
```

Labour, commodity 400 and up, is not in `nature`, so its endowment stays 1000 in every period. Whether labour is a stock too is your decision; this rule says it is not.

<details>
<summary>The Python in <code>my_rule_steps.py</code>, one piece at a time</summary>

- **`import dataclasses`** loads Python's own `dataclasses` module, which has `replace`.
- **`a -= b`** is short for `a = a - b`. With `endowment[nature]` on the left, the result is written back into those 100 positions of `endowment`, the way `floor[public] = ...` wrote into `floor` in [`declarations.py`](Tutorial-Comparing-On-dep1ex01#step-2-declare-what-you-compare).
- **`dataclasses.replace(economy, period=..., endowment=...)`** copies `economy`, puts in the two fields you name, and checks the result. The name `following` holds it until `return` hands it back.

`len`, `nature[0]`, `nature[-1]` and the slice `used[300:303]` work as in `declarations.py`.

</details>

### Step 4: what `return` hands back

`run_periods` solves each economy the rule returns. Period by period, the three economies of the run differ in two fields only:

| Field | Period 0 | Period 1 | Period 2 |
|---|---|---|---|
| `period` | 0 | 1 | 2 |
| `endowment` of commodities 300, 301, 302 | 1000, 1000, 1000 | 35.92, 40.22, 32.53 | −1.69, −1.85, −1.52 |
| `endowment` of labour, 400 to 499 | 1000 | 1000 | 1000 |
| `endowment` of commodities 0 to 299 | 0 | 0 | 0 |
| Every other field: units, inputs, outputs, consumer units, `extra` bags | as read from the file | the same | the same |

Period 2 starts with a negative endowment for all 100 natural resources. The next step shows why, and what the library reports about it.

### Step 5: the same rule, with the cross-period report

`my_rule.py` is the rule of Step 2 without the `print` lines, and with two more arguments to `run_periods`:

- `resources=nature` declares the 100 natural resources a stock that period 0's endowment has to cover for the whole run.
- `constraints=("cumulative_resource_use",)` says your study treats that as a constraint.

After the run, it prints the cross-period report, which the next section explains.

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

`nature = hahnel.natural_resources(economy)` appears twice: inside `deplete`, where it is computed for each economy the rule receives, and once outside, so that the script can pass it as `resources=` and use it in the loop. A name set inside a function exists only inside it.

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

The first three lines come from the `for` loop, one pass per period. `nature[:3]` is `[300, 301, 302]`, so `period.economy.endowment[nature[:3]]` is the endowment of those three commodities: the same numbers Step 4 listed.

Read the first three lines first:

- Period 1 starts with about 36 units of each resource and needs 47 rounds.
- Period 1's plan then uses slightly more than it had. The procedure stops as soon as every imbalance is below 5%, so a plan can overdraw a commodity by up to that margin.
- Period 2 therefore starts with a negative endowment, and the procedure still reports `converged: True`.

In numbers, for commodity 300: period 1 had 35.92 and its plan used 37.61, the value Step 3 showed for the second call.

Each period's procedure answers the question it was given, and each answer passes its own checks. Only the run as a whole shows that the stock was overdrawn. That is the reason for the cross-period report.

## The cross-period report

`result.differences` is the cross-period report. `run_periods` computes it after the last period. It has two parts: cumulative resource use and consumer units. A coverage table says which checks were computed.

`my_rule.py` stores it as `report = result.differences` and prints parts of it. This section goes through them.

### Cumulative resource use

`resources=` declares which commodities are a stock that period 0's endowment has to cover for the whole run. With `resources=` given, the report holds:

| Field | Shape | Meaning |
|---|---|---|
| `initial_endowment` | one entry per declared resource | Period 0's endowment |
| `cumulative_use` | one row per period | Input use of each resource, summed from period 0 up to that period |
| `resource_difference` | one row per period | `initial_endowment` minus `cumulative_use`, signed; negative means the run has used more than period 0 had |

In `my_rule.py`, 100 resources are declared and the run has 3 periods. So `initial_endowment` has 100 entries, and `cumulative_use` and `resource_difference` have 3 rows of 100 columns each. The script prints only the first three columns:

- `report.initial_endowment[:3]` is entries 0 to 2: commodities 300 to 302.
- `report.cumulative_use[:, :3]` is every row (`:`) and columns 0 to 2 (`:3`).

How the printed rows follow from each period's use, for commodity 300:

| Row | Period | `cumulative_use` | How it is summed | `resource_difference` |
|---|---|---|---|---|
| 0 | 0 | 964.08 | period 0's use | $`1000 - 964.08 = 35.92`$ |
| 1 | 1 | 1001.69 | $`964.08 + 37.61`$ | $`1000 - 1001.69 = -1.69`$ |
| 2 | 2 | 1002.89 | row 1 plus period 2's use | $`1000 - 1002.89 = -2.89`$ |

964.08 and 37.61 are the uses Step 3 showed. Row 1 of `resource_difference` turns negative: by the end of period 1, the run has used more of commodity 300 than period 0 had.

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

In `my_rule.py`, `consumer_units` printed `[30000 30000 30000]`: `deplete` does not change the consumer units. `consumer_unit_change`, which the script does not print, is `[0 0]`: two changes, from period 0 to 1 and from period 1 to 2.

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

The last lines of `my_rule.py` print this table:

```python
for row in report.coverage:
    print(row.name, "| computed:", row.computed,
          "| declared constraint:", row.declared_constraint)
    if row.why_not_computed:
        print("   why not:", row.why_not_computed)
```

The loop makes one pass per row. `if row.why_not_computed:` prints the reason only when there is one, so the two rows that were computed print one line and the two that were not print two:

| Pass | `row.name` | `computed` | `declared_constraint` | Reason printed? |
|---|---|---|---|---|
| 1 | `cumulative_resource_use` | `True` | `True`: named in `constraints=` | No |
| 2 | `consumer_unit_count` | `True` | `False` | No |
| 3 | `capital_stock_non_negativity` | `False` | `False` | Yes |
| 4 | `stock_flow_identity` | `False` | `False` | Yes |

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

You can run a procedure over several periods, with or without an evolution rule, and read the cross-period report. [Multi-period runs](Tutorial-The-Run-Configuration#multi-period-runs) shows how to record a multi-period run so that someone else can repeat it.

## Key points

- An evolution rule is a function `advance(economy, plan, seed)` that returns the next economy; you
  pass the function itself, `advance=deplete`, without brackets.
- It builds the next economy with `dataclasses.replace`, and sets `period` one higher.
- Draw any random number from `seed` with `demplan.rng(seed)`, and keep nothing between calls.
- Each period can pass its own checks while the run as a whole overdraws a stock. The cross-period
  report, with `resources=`, shows it.
- The coverage table always has four rows and says which checks were computed; the library never
  guesses which commodities are a stock.

## Exercises

1. Change the rule so that labour is a stock too: use `hahnel.resources(economy)`, natural
   resources and labour together, in place of `hahnel.natural_resources(economy)`. Run two periods
   and print the endowment of commodities 300 and 400 in each.

<details>
<summary>Answer</summary>

```python
import dataclasses

import numpy as np
from demplan import load_dep1ex, run_periods
from demplan.prefabs import HahnelBook2021, hahnel


def deplete(economy, plan, seed):
    """Natural resources and labour are a stock: what one period uses is gone in the next."""
    stock = hahnel.resources(economy)
    used = plan.endowment_use(economy, stock)
    endowment = np.array(economy.endowment)
    endowment[stock] -= used[stock]
    return dataclasses.replace(economy, period=economy.period + 1, endowment=endowment)


economy = load_dep1ex("dep1ex01.clj.gz")
result = run_periods(economy, HahnelBook2021(), periods=2, seed=0, advance=deplete)
for period in result.periods:
    print("period", period.economy.period, "| endowment of 300 and 400:",
          period.economy.endowment[[300, 400]].round(2))
```

```text
period 0 | endowment of 300 and 400: [1000. 1000.]
period 1 | endowment of 300 and 400: [35.92 37.7 ]
```

Commodity 300 falls to 35.92, as before. Labour 400 now falls too, to 37.7, where the rule of this
page kept it at 1000. Whether labour renews each period is your statement about the economy.

</details>

2. Leave `period=economy.period + 1` out of the rule's `dataclasses.replace` call. What happens?

<details>
<summary>Answer</summary>

The run goes on, and `run_periods` warns you, as in
[When something goes wrong](#when-something-goes-wrong). Run as `forgot_period.py`, with two
periods and a line that prints the `period` of each economy, it prints (the path shortened to
`...`):

```text
...\forgot_period.py:18: PeriodWarning: advance returned an economy with period 0, expected 1; pass check_period=False to silence this warning
  result = run_periods(economy, HahnelBook2021(), periods=2, seed=0, advance=deplete)
periods of the two economies: [0, 0]
```

</details>

## Next

[Tutorial: Real input-output data](Tutorial-Real-Input-Output-Data).
