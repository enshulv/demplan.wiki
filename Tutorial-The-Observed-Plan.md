# Tutorial: The observed plan

`load_wiod` returns, next to the economy, the flows the table records, laid out as a plan of that
economy. This page reads that observed plan, checks its material balance, and compares it with the
plan of a procedure: the reference solution run as a procedure.

**Before this page:** [Tutorial: Labour in WIOD](Tutorial-WIOD-Labour).

## What you will learn

- Say which flow of the table fills each field of the observed plan.
- Check the observed plan's material balance, and explain the two gaps it shows.
- Run the reference solution as a procedure on WIOD, with the two statements it needs from you.
- Compare a procedure's plan with the observed plan, and read the relative differences with care.

| Section | What you do | You save |
|---|---|---|
| [The observed plan](#the-observed-plan) | Read the economy's recorded flows as a plan | `wiod_observed.py` |
| [A first comparison](#a-first-comparison-with-the-observed-plan) | Compare a procedure's plan with that recorded plan | `wiod_compare.py` |
| [Limits of this data](#limits-of-this-data) | What the data cannot tell you | |

Open a terminal in the `my-research` folder with the environment active; the `wiod` folder must be
in it. The last script, `wiod_compare.py`, takes one to three minutes.

## The observed plan

`table.observed` is an `AllocatedPlan` ([allocated plan](Glossary#allocated-plan)): a plan whose consumption is what was handed out, not what anybody asked for. [Tutorial: Reading a plan](Tutorial-Reading-A-Plan) explains the two kinds.

Its fields are the table's flows:

| Plan field | From the table |
|---|---|
| `output` | Each unit's gross output |
| `input_use` | The intermediate purchases, entry by entry |
| `consumption` | Final demand: one row per consumer unit (final-demand column), one column per commodity. Negative entries, such as inventory draw-downs, are kept |
| `shared_use` | Zero everywhere: the table has no quantity used in common |

The next script checks that the observed plan is complete, computes supply minus use for every commodity, and counts the negative entries. Save this as `wiod_observed.py`:

```python
import warnings

import numpy as np
from demplan import WiodUnproducedInputs, load_wiod, plan_differences

warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
economy, observed = table.economy, table.observed

print("absent fields:", observed.absent_fields)
print("consumption block:", observed.consumption.shape)
print("shared use, largest entry:", observed.shared_use.max())

report = plan_differences(economy, observed)
balance = report.material_balance
produced = np.zeros(economy.n_commodities, dtype=bool)
produced[economy.output_commodity] = True
relative = np.abs(balance.difference[produced]) / balance.supply[produced]
print("largest supply-minus-use gap of a produced commodity, relative to supply:",
      f"{relative.max():.1e}")
region = economy.commodity_extra["region"]
industry = economy.commodity_extra["industry"]
for commodity in np.flatnonzero(~produced & (balance.difference != 0.0)):
    print("gap on", region[commodity], industry[commodity], "(no producing unit):",
          f"{balance.difference[commodity]:.6g}")
print("use of products no unit produces, million US$:",
      round(economy.unit_extra["unproduced_input_use"].sum(), 1))

negatives = report.non_negativity.negative_count
print("negative entries:", dict(negatives))
category = economy.consumer_extra["final_demand"]
for code in ("GFCF", "INVEN"):
    print(code, "negative entries:", int((observed.consumption[category == code] < 0).sum()))
print(report.budget.why_not_computed)
```

```sh
python wiod_observed.py
```

```text
absent fields: ()
consumption block: (220, 2464)
shared use, largest entry: 0.0
largest supply-minus-use gap of a produced commodity, relative to supply: 1.7e-14
gap on MLT A02 (no producing unit): 4.55274e-06
gap on ROW M73 (no producing unit): 6992.5
use of products no unit produces, million US$: 6992.5
negative entries: {'output': 0, 'input_use': 0, 'consumption': 2109, 'shared_use': 0}
GFCF negative entries: 54
INVEN negative entries: 2055
the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries no valuation key); no valuation['income']; no valuation['expenditure']
```

Read it as follows:

- **Supply minus use is zero for every produced commodity**, to within rounding.
- **The two products without a producing unit show a gap**: 6,992.5 million US$ for `ROW M73`, the same amount as the purchases filed in `unproduced_input_use`.
- **2,109 consumption entries are negative**: 54 in fixed capital formation and 2,055 in inventory changes. They are data, not errors.
- **No budget difference.** The table records quantities in money but no prices, incomes or expenditures of consumer units, so the report says what is missing instead of printing a number.

<details>
<summary>Why each of these holds</summary>

**Produced commodities balance.** In an input-output table each product's intermediate and final use add up to its gross output, and the loader keeps that identity for every product that has a producing unit. `produced` marks those commodities: `economy.output_commodity` lists the commodity of every output entry.

**The gap on the two products.** Their purchases by units are not input entries, so the observed plan's use of them is their final demand alone, which is negative. Their supply is 0, so supply minus use is the size of that negative final demand.

**Negative entries.** A negative inventory change means the year drew on stocks built up before.

</details>

> [!WARNING]
> Every quantity in this economy is money: millions of US dollars at the year's prices. "One unit of steel" means one million dollars' worth. A procedure written for physical quantities runs on it without complaint, and you have to decide whether its results mean anything in money terms.

### wiod_observed.py, line by line

The script has four parts: three quick checks, supply minus use, the negative entries, and the budget. The values below are what each line produces for 2014.

**The first lines.** `warnings.simplefilter("ignore", WiodUnproducedInputs)` hides the warning you met in the first script, so this output starts without it. `economy, observed = table.economy, table.observed` sets two names at once.

**Three quick checks.**

| Expression | Value | What it means |
|---|---|---|
| `observed.absent_fields` | `()` | An empty tuple: the plan declares no field absent, so every field has numbers |
| `observed.consumption.shape` | `(220, 2464)` | 220 rows, one per consumer unit; 2,464 columns, one per commodity |
| `observed.shared_use.max()` | `0.0` | The largest entry of `shared_use` is 0 |

**Supply minus use.** `plan_differences(economy, observed)` returns a report with three parts: `material_balance`, `budget` and `non_negativity`. `balance = report.material_balance` holds, for each of the 2,464 commodities, what the [material balance](Glossary#material-balance) is made of:

```math
\text{supply} = \text{total output} + \text{endowment}
```

```math
\text{use} = \text{total input use} + \text{total consumption} + \text{shared use}
```

```math
\text{difference} = \text{supply} - \text{use}
```

Commodity 0, `AUS A01`, as an example:

| Expression | Value | What it is |
|---|---|---|
| `balance.total_output[0]` | `70292.03449229615` | What unit 0 produced |
| `balance.endowment[0]` | `0.0` | No endowment of this product |
| `balance.supply[0]` | `70292.03449229615` | $`70292.03 + 0`$ |
| `balance.total_input_use[0]` | `55717.94866281294` | What all units together bought of it |
| `balance.total_consumption[0]` | `14574.085829483234` | Its final demand, all 220 consumer units together |
| `balance.shared_use[0]` | `0.0` | |
| `balance.use[0]` | `70292.03449229617` | $`55717.95 + 14574.09 + 0`$ |
| `balance.difference[0]` | `-1.4551915228366852e-11` | $`-1.46 \times 10^{-11}`$: zero except for rounding in the last digit |

**Which commodities are produced.**

| Line or expression | Value | What happened |
|---|---|---|
| `produced = np.zeros(economy.n_commodities, dtype=bool)` | 2,464 entries, all `False` | One `True`/`False` per commodity, all `False` to start |
| `produced[economy.output_commodity] = True` | 2,327 entries `True`, 137 `False` | Sets `True` at the commodity of every output entry. Commodity 22, `AUS C33`, stays `False` |
| `balance.difference[produced]` | 2,327 numbers | The differences of the produced commodities only |
| `relative = np.abs(...) / balance.supply[produced]` | 2,327 numbers | Each difference, without its sign, divided by supply |
| `relative.max()` | `1.7444906881035575e-14` | The largest, on `CYP C19`, whose supply is 3.36 million US$. `:.1e` prints it as `1.7e-14` |

**The loop over unproduced commodities with a gap.**

| Expression | Value | What happened |
|---|---|---|
| `~produced` | `True` for the 137 commodities with no producing unit | `~` turns `True` into `False` and back |
| `~produced & (balance.difference != 0.0)` | `True` for 2 commodities | Not produced, and a difference that is not 0 |
| `np.flatnonzero(...)` | `array([1681, 2455])` | Their numbers |

The loop runs twice:

| `commodity` | Region, industry | `supply` | `use` | `difference` | Printed with `:.6g` |
|---|---|---|---|---|---|
| 1681 | `MLT A02` | `0.0` | `-4.552737124189711e-06` | `4.552737124189711e-06` | `4.55274e-06` |
| 2455 | `ROW M73` | `0.0` | `-6992.498833608458` | `6992.498833608458` | `6992.5` |

In both, use is final demand alone, and it is negative. `economy.unit_extra["unproduced_input_use"].sum()` is `6992.498838161189`, the purchases of these two products by the 2,298 units that buy them; rounded, 6,992.5.

**The negative entries.**

| Line or expression | Value | What happened |
|---|---|---|
| `negatives = report.non_negativity.negative_count` | a read-only dictionary | How many entries of each plan field are negative |
| `dict(negatives)` | `{'output': 0, 'input_use': 0, 'consumption': 2109, 'shared_use': 0}` | The same, as a plain dictionary, for printing |
| `category = economy.consumer_extra["final_demand"]` | `array(['CONS_h', 'CONS_np', 'CONS_g', 'GFCF', 'INVEN', 'CONS_h', ...])`, 220 codes | The final-demand code of each consumer unit |

The loop runs with `code` equal to `"GFCF"`, then `"INVEN"`:

| Expression | Value when `code` is `"GFCF"` |
|---|---|
| `category == code` | 220 entries, 44 of them `True`: rows 3, 8, 13, … |
| `observed.consumption[category == code]` | the 44 `GFCF` rows, shape `(44, 2464)` |
| `... < 0` | `True` where an entry is negative |
| `int((...).sum())` | `54` |

With `code` equal to `"INVEN"` the count is `2055`. The other three codes have no negative entries, so $`54 + 2055 = 2109`$.

**The budget.** `report.budget.why_not_computed` is a sentence, not a number: the report says which inputs a budget difference would need and which of them the plan lacks.

<details>
<summary>The Python in <code>wiod_observed.py</code>, one piece at a time</summary>

- **`np.zeros(n, dtype=bool)`** is an array of `n` entries, all `False`. **`a[positions] = True`** then sets `True` at each of those positions.
- **`~mask`** flips every entry; **`!=`** means "is not equal to". `&` works as in [`wiod_labour_germany.py`](Tutorial-WIOD-Labour#germanys-labour-looked-at-closely).
- **`np.abs(a)`** drops the sign of every entry.
- **`f"{x:.1e}"`** prints `x` in scientific notation with one decimal: `1.7e-14` is $`1.7 \times 10^{-14}`$. **`f"{x:.6g}"`** prints six significant digits.

</details>

## A first comparison with the observed plan

A procedure's plan and the observed plan describe the same economy, so `compare_plans` can set them side by side.

This section runs the reference solution as the procedure: the plan that meets a declared final demand with the fewest hours of labour. [Tutorial: Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution) introduced it.

`ReferenceProcedure(objective)` wraps the reference solution in the shape of a coordination procedure, an object with a `solve(economy, seed)` method. `run` can then run it like any other procedure and attach its round count, time and difference report. The linear program makes no random choices, so it ignores the seed.

Two statements are yours to make before the program can run:

1. **Negative final demand.** A floor on final consumption cannot be negative. This script meets at least the positive part of final demand, and treats each inventory draw-down as a stock available this year without production: it adds the drawn-down amount to the commodity's endowment.
2. **What counts as cost.** Hours worked by employees, in the 42 economies that have them.

Without the first statement the program has no solution.

<details>
<summary>Why the program is infeasible without the first statement</summary>

Each economy's labour endowment is the hours its employees worked in 2014, and the observed plan uses all of them. With the negative final demand cut to zero and no endowment in its place, the goods the table drew from stocks have to be produced this year. That needs more hours than the endowments hold.

`reference_solution` then stops with `demplan.reference.ReferenceInfeasible: the reference program for minimize_labor has no optimum: The problem is infeasible.` followed by the solver's status in brackets.

</details>

Save this as `wiod_compare.py`:

```python
import dataclasses
import warnings

import numpy as np
from demplan import (
    MinimizeLabor,
    ReferenceProcedure,
    WiodLaborGap,
    WiodUnproducedInputs,
    compare_plans,
    input_use_on,
    load_wiod,
    run,
)

warnings.simplefilter("ignore", WiodLaborGap)
warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod(
    "wiod/WIOTS_in_EXCEL.zip",
    2014,
    labor="hours",
    sea="wiod/Socio_Economic_Accounts.xlsx",
)
economy, observed = table.economy, table.observed
labour = np.flatnonzero(economy.commodity_extra["industry"] == "labor")

# Final demand per commodity. Inventory draw-downs make some of it negative.
final_demand = observed.total_consumption(economy)
print("commodities with negative final demand:", int((final_demand < 0).sum()))

# Your statement 1: a draw-down is a stock available this year without production.
endowment = economy.endowment + np.maximum(-final_demand, 0.0)
economy_with_stocks = dataclasses.replace(economy, endowment=endowment)

# Your statement 2: meet at least the positive final demand, spending the fewest hours.
objective = MinimizeLabor(targets=np.maximum(final_demand, 0.0), counted=labour)

result = run(ReferenceProcedure(objective), economy_with_stocks, seed=0)
print("solver seconds:", round(result.summary.wall_seconds))

print("hours, observed:", round(input_use_on(economy, observed, labour), 1))
print("hours, reference:", round(input_use_on(economy, result.plan, labour), 1))

comparison = compare_plans(observed, result.plan)
for field, value in comparison.max_relative_difference.items():
    print("largest relative difference in", field, f"{value:.2e}")
gap = abs(result.plan.output - observed.output)
print("largest absolute difference in output, million US$:", round(gap.max(), 2))
for field, reason in comparison.not_compared.items():
    print(field, "not compared:", reason)
```

```sh
python wiod_compare.py
```

The solver needs one to three minutes. Your number of seconds will differ from the one below:

```text
commodities with negative final demand: 50
solver seconds: 58
hours, observed: 2025756.6
hours, reference: 2025756.3
largest relative difference in output 1.35e-02
largest relative difference in input_use 1.35e-02
largest relative difference in shared_use 0.00e+00
largest absolute difference in output, million US$: 0.22
consumption not compared: the two plans' consumption columns name different commodities
```

What the numbers say:

- **The hours agree.** With fixed coefficients and exactly one producer per product, meeting the table's final demand leaves no choice about how much to produce. The reference plan and the observed plan need the same labour, up to the solver's rounding.
- **The largest relative difference is 1.35%**, on a small industry. The largest absolute gap in the whole plan is 0.22 million US$. Look at both numbers before you read a relative difference as a finding.
- **Consumption is not compared.** The reference plan has one consumption column per commodity with a positive floor, the observed plan one per commodity, so their columns name different commodities.

<details>
<summary>Where the 1.35% comes from</summary>

`compare_plans` reports, for each field, the largest

```math
\frac{\lvert a - b\rvert}{\max(\lvert a\rvert, \lvert b\rvert)}
```

over all entries.

The linear-programming solver stops once every constraint holds to within a small absolute tolerance. On the smallest industries that tolerance is a noticeable share of output: the 1.35% sits on an industry whose output is about 1.2 million US$.

</details>

### wiod_compare.py, line by line

The values below come from one run of `wiod_compare.py` on the 2014 table. Only the number of seconds changes from run to run.

**Loading.** The script loads 2014 with hours, as `wiod_labour.py` did, and hides both warnings. `labour` is the array of the 42 labour commodities' numbers, 2464 to 2505.

**Final demand per commodity.**

| Line or expression | Value | What happened |
|---|---|---|
| `final_demand = observed.total_consumption(economy)` | 2,506 numbers | Each commodity's consumption, added up over the 220 consumer units |
| `final_demand[0]` | `14574.085829483234` | `AUS A01`: the same number as `balance.total_consumption[0]` in `wiod_observed.py` |
| `final_demand[labour]` | all `0.0` | No consumer unit consumes labour |
| `(final_demand < 0).sum()` | `50` | 50 commodities have negative final demand. The first is commodity 6, `AUS C16`, at −475.1; the most negative is `USA E37-E39`, at −9,189.2 |

**Statement 1: draw-downs become stocks.**

| Line or expression | Value | What happened |
|---|---|---|
| `np.maximum(-final_demand, 0.0)` | 2,506 numbers: 50 above zero, the rest `0.0` | The sign flipped, then everything below zero replaced by zero. Commodity 6 gets `475.145276440154`. The 50 add up to 34,531.9 |
| `endowment = economy.endowment + ...` | 2,506 numbers | Commodity 6 goes from `0.0` to 475.1. Germany's labour, commodity 2473, stays at `49721.0` |
| `economy_with_stocks = dataclasses.replace(economy, endowment=endowment)` | a new `Economy` | A copy of `economy` with the new endowment. `economy` itself is unchanged: its endowment of commodity 6 is still `0.0` |

**Statement 2: the objective.**

| Line or expression | Value | What happened |
|---|---|---|
| `np.maximum(final_demand, 0.0)` | 2,506 numbers, 2,279 of them above zero | Negative final demand replaced by zero. Commodity 0 keeps 14,574.1; commodity 6 gets `0.0` |
| `MinimizeLabor(targets=..., counted=labour)` | a `MinimizeLabor` | Meet at least these targets, and count the 42 labour commodities as the cost to minimise |

**Running the procedure.**

| Line or expression | Value | What happened |
|---|---|---|
| `result = run(ReferenceProcedure(objective), economy_with_stocks, seed=0)` | a `RunResult` with the fields `plan`, `summary` and `differences` | Solves the linear program on the economy with stocks |
| `result.summary` | `RunSummary(rounds=None, converged=None, diverged=None, wall_seconds=153.9106278999825, trajectory=None)` | This run took 154 seconds; the output above shows 58. `rounds` and `converged` are `None`: the procedure reports no rounds |
| `result.plan` | an `AllocatedPlan`: `output` with 2,327 entries, `consumption` of shape `(220, 2279)` | One consumption column per commodity with a positive target |

**Hours.** `input_use_on(economy, plan, labour)` adds up `plan.input_use` over every input entry whose commodity is in `labour`. For the observed plan it is `2025756.6189700002`, for the reference plan `2025756.298864408`. Both calls pass `economy`, not `economy_with_stocks`: the two have the same input entries and differ only in their endowment.

**The comparison.**

| Line or expression | Value | What happened |
|---|---|---|
| `comparison = compare_plans(observed, result.plan)` | a comparison with two dictionaries | Field by field |
| `comparison.max_relative_difference` | `{'output': 0.01354305116748231, 'input_use': 0.013543051167482502, 'shared_use': 0.0}` | Printed with `:.2e`: `1.35e-02`, `1.35e-02`, `0.00e+00` |
| `gap = abs(result.plan.output - observed.output)` | 2,327 numbers | The difference in each unit's output, without its sign |
| `gap.max()` | `0.22002774197608232` | On unit 2275, `ROW B`: 2,636,966.05 observed, 2,636,965.83 in the reference plan |
| `comparison.not_compared` | `{'consumption': "the two plans' consumption columns name different commodities"}` | The observed plan's consumption has 2,464 columns, the reference plan's 2,279 |

The 1.35% sits on unit 426, `CYP C26`. Its output is 1.1632 million US$ in the observed plan and 1.1474 in the reference plan:

```math
\frac{\lvert 1.1632 - 1.1474\rvert}{1.1632} \approx 0.0135
```

<details>
<summary>The Python in <code>wiod_compare.py</code>, one piece at a time</summary>

- **`np.maximum(a, 0.0)`** compares every entry of `a` with 0.0 and keeps the larger: negative entries become 0.0.
- **`-a`** flips the sign of every entry.
- **`for field, value in d.items():`** takes the pairs of a dictionary one at a time: the key in `field`, its value in `value`.
- **`abs(a)`** on an array drops the sign of every entry, like `np.abs(a)`.
- **`f"{value:.2e}"`** prints scientific notation with two decimals: `1.35e-02` is $`1.35 \times 10^{-2}`$, or 1.35%.

`dataclasses.replace` works as in [`my_rule.py`](Tutorial-Your-Own-Evolution-Rule#step-5-the-same-rule-with-the-cross-period-report).

</details>

This comparison checks the setup rather than a mechanism: a procedure that makes no choices reproduces the table. A procedure that makes choices, such as your own from [Tutorial: Writing your own procedure](Tutorial-Writing-Your-Own-Procedure), runs on the same economy in the same way. `compare_plans` then measures how far its choices move the plan from the recorded one.

## Limits of this data

- **Money, not physical quantities.** See the warning above.
- **Labour is employees only**, and missing for the rest of the world under both measures and for China under hours.
- **Some purchases are not inputs.** Purchases of products that no unit produces (`ROW M73` in every year) are kept in `unit_extra["unproduced_input_use"]`, not in any unit's technology.
- **Some units buy no product.** In 2014, industry `T` of 28 economies and `IND O84` have no input from the table; only a labour measure gives them one, and `ROW T` has none even then.
- **One year is one economy.** You can load 2000 to 2014 as fifteen economies, but consecutive tables were not produced by one evolution rule. If you run them as a trajectory, say how you read the change between years.
- **The data model is a closed economy.** The world table is closed as a whole, so this holds for the 44 economies together, not for any one of them.

## Key points

- The observed plan is an `AllocatedPlan`: output, input use and final demand as the table records
  them, and zero shared use.
- Supply minus use is zero for every produced commodity, to within rounding. The two products no
  unit produces show a gap.
- Negative consumption entries, such as inventory draw-downs, are data, not errors.
- Every quantity is money, millions of US dollars. Decide whether a procedure written for physical
  quantities means anything on it.
- `ReferenceProcedure(objective)` runs the reference solution like any procedure. On WIOD it needs
  your statements about negative final demand and about what counts as cost.

## Exercises

1. `wiod_observed.py` counts the negative entries of two final-demand codes. Count them for all
   five.

<details>
<summary>Answer</summary>

Loop over the five codes of `consumer_extra["final_demand"]`:

```python
import warnings

from demplan import WiodUnproducedInputs, load_wiod

warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
economy, observed = table.economy, table.observed
category = economy.consumer_extra["final_demand"]
for code in ("CONS_h", "CONS_np", "CONS_g", "GFCF", "INVEN"):
    print(code, "negative entries:", int((observed.consumption[category == code] < 0).sum()))
```

```text
CONS_h negative entries: 0
CONS_np negative entries: 0
CONS_g negative entries: 0
GFCF negative entries: 54
INVEN negative entries: 2055
```

Only fixed capital formation and inventory changes have negative entries, $`54 + 2055 = 2109`$ in
all.

</details>

2. In `wiod_compare.py` the reference plan needs the same hours as the observed plan, up to the
   solver's rounding. Why is there nothing to gain?

<details>
<summary>Answer</summary>

Every unit has fixed coefficients, and each product has exactly one producer. Meeting the table's
final demand then leaves no choice about how much each unit produces, so there is no cheaper plan
to find. A procedure that makes choices, such as your own, can move the plan away from the recorded
one, and `compare_plans` measures how far.

</details>

## Next

[Tutorial: Building your own economy](Tutorial-Building-Your-Own-Economy).
