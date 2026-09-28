# Tutorial: Checking your mechanism

This page shows the checks demplan can run on a mechanism's plans. Each section is one check: a
script to save, the command to run it, and the output you should see.

| Section | What you do |
|---|---|
| [The three reports every run carries](#the-three-reports-every-run-carries) | Read the three reports every run carries |
| [Declaring the price](#declaring-the-price) | Declare which valuation holds your prices |
| [Declaring bads](#declaring-bads) | Declare which commodities are bads |
| [Does the plan depend on where the procedure starts?](#does-the-plan-depend-on-where-the-procedure-starts) | Test whether a procedure's plan depends on where it starts or on the unit of account |
| [Checking a plan against a technology](#checking-a-plan-against-a-technology) | Check a plan against a technology, including one you write yourself |

**Before this page:** [Tutorial: Writing your own procedure](Tutorial-Writing-Your-Own-Procedure).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing#each-time-you-come-back).

The scripts here import `my_economy.py` and `quantity_iteration.py` from the last two pages, and
some read `dep1ex01.clj.gz`. All three must be in the `my-research` folder.

Each script below goes into that folder; run it with `python <name>.py`.

> [!NOTE]
> Every check on this page states numbers. None of them says "pass" or "fail", and none carries a
> tolerance: which gap is small enough is your statement, made in your paper. See the
> [glossary](Glossary) entries [difference](Glossary#difference) and
> [N/A reason](Glossary#na-reason).

## The three reports every run carries

`run` hands each plan to `plan_differences` and attaches the result as `result.differences`.

You can also call `plan_differences(economy, plan)` yourself on any plan: one from `run`, one
from the reference solution, or one read from someone else's output. It returns three reports:

| Report | One number per | What it holds |
|---|---|---|
| `material_balance` | commodity | Supply (output plus endowment), use (input use plus consumption plus shared use), and supply minus use |
| `budget` | consumer unit | Income minus expenditure, when the plan carries a price, an income and an expenditure |
| `non_negativity` | field of the plan | The smallest value and the number of negative values in each quantity and each price |

Save this as `differences_own.py`:

```python
from demplan import plan_differences, run
from my_economy import economy
from quantity_iteration import QuantityIteration

procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))
plan = run(procedure, economy, seed=0).plan
report = plan_differences(economy, plan)

balance = report.material_balance
print("supply:", balance.supply.round(2).tolist())
print("use:", balance.use.round(2).tolist())
print("difference:", balance.difference.round(2).tolist())

print("budget:", report.budget.why_not_computed)

check = report.non_negativity
print("smallest value:", dict(check.minimum))
print("negative entries:", dict(check.negative_count))
print("not checked:", dict(check.not_checked))
```

```sh
python differences_own.py
```

```text
supply: [111.11, 35.8, 1000.0]
use: [111.11, 35.8, 84.2]
difference: [-0.0, -0.0, 915.8]
budget: the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries no valuation key); no valuation['income']; no valuation['expenditure']
smallest value: {'output': 35.802469135771005, 'input_use': 3.580246913577101, 'consumption': 5.0, 'shared_use': 0.0}
negative entries: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0}
not checked: {}
```

**Material balance.** Grain and steel balance; 915.8 hours of labour are unused. A negative
difference means the plan uses more of a commodity than it supplies.

**Budget.** `QuantityIteration` computes no prices, so there is no budget to form. The report
does not print 0 or NaN in its place. It sets the number to `None` and says in
`why_not_computed` which inputs are missing.

A mechanism without prices has no budget difference, and your results table should say so
rather than show a zero.

**Non-negativity.** No quantity is negative. `not_checked` would list any field the plan
declares absent, and any valuation key the library does not know.

## Declaring the price

The budget difference is computed only when you name, with `price=`, the key your prices are
filed under.

A plan can carry several price vectors in its [valuation](Glossary#valuation) bag.
`HahnelBook2021` files two:

- `indicative_price`, the price the round's proposals were made at;
- `next_indicative_price`, the price the rule returned for the round after.

Which one a budget is reckoned in is your statement. The budget also needs the keys `income` and
`expenditure`, one number per consumer unit.

Save this as `budget_hahnel.py`:

```python
import numpy as np
from demplan import INDICATIVE_PRICE, load_dep1ex, plan_differences, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

budget = plan_differences(economy, plan, price=INDICATIVE_PRICE).budget
print("price key:", budget.price_key)
print("first three councils, income:", budget.income[:3].round(2).tolist())
print("first three councils, expenditure:", budget.expenditure[:3].round(2).tolist())
print("largest income minus expenditure:", f"{np.abs(budget.difference).max():.1e}")
```

```sh
python budget_hahnel.py
```

```text
price key: indicative_price
first three councils, income: [5000.0, 5000.0, 5000.0]
first three councils, expenditure: [5000.0, 5000.0, 5000.0]
largest income minus expenditure: 2.7e-12
```

Every consumer council spends its whole income, to within rounding.

`INDICATIVE_PRICE` is the constant `"indicative_price"`. You can pass `price=` to `run` as well,
and every run's report then carries the budget.

<details>
<summary>Why the key is a constant, and what a wrong <code>price=</code> does</summary>

The library exports one constant per registered key so that two researchers spell it the same
way.

A `price=` naming an array that is not one number per commodity raises `ValueError`.

A key the plan does not carry is not an error: the budget is `None`, and the reason names the
missing key.

</details>

## Declaring bads

`bads=` lists the commodities you count as bads; the non-negativity report then skips their
prices. It still checks their quantities: a negative quantity of smoke is still negative.

A [bad](Glossary#bad) is a commodity with negative value, such as smoke. A mechanism may give a
bad a negative price, and that is not a mistake.

To see it, add smoke to the example economy as a second output of the steelworks, 0.3 tonnes per
tonne of steel, and give the plan a set of prices in which smoke costs −0.2. The prices are made
up for the example.

Save this as `smoky.py`; the next script and the technology section import it:

```python
import dataclasses

import numpy as np
from demplan import INDICATIVE_PRICE, Plan, run
from my_economy import economy
from quantity_iteration import QuantityIteration

# Commodity 3 is smoke, which the steelworks emits: 0.3 per tonne of steel.
smoky = dataclasses.replace(
    economy,
    commodity_id=np.array([0, 1, 2, 3], dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0, 0.0]),
    commodity_extra={"name": ["grain", "steel", "labour", "smoke"]},
    output_offsets=np.array([0, 1, 3], dtype=np.int64),
    output_commodity=np.array([0, 1, 3], dtype=np.int64),
    output_coefficient=np.array([1.0, 1.0, 0.3]),
)

# The quantities of the smoke-free plan, with the smoke added, and made-up prices.
clean = run(QuantityIteration(((60.0, 5.0), (40.0, 5.0)), goods=(0, 1)), economy, seed=0).plan
steel = clean.output[1]
plan = Plan(
    output=np.array([clean.output[0], steel, 0.3 * steel]),
    input_use=clean.input_use,
    consumption=clean.consumption,
    consumption_commodity=clean.consumption_commodity,
    shared_use=np.zeros(4),
    valuation={INDICATIVE_PRICE: np.array([0.75, 0.89, 1.0, -0.2])},
)
```

Then save this as `bads.py`:

```python
import numpy as np
from demplan import plan_differences
from smoky import plan, smoky

without = plan_differences(smoky, plan)
print("no bads declared:", dict(without.non_negativity.negative_count))

smoke_is_bad = np.array([3], dtype=np.int64)
declared = plan_differences(smoky, plan, bads=smoke_is_bad)
print("smoke declared a bad:", dict(declared.non_negativity.negative_count))
print("smoke left over:", round(declared.material_balance.difference[3], 2))
```

```sh
python bads.py
```

```text
no bads declared: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 1}
smoke declared a bad: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 0}
smoke left over: 10.74
```

With smoke declared a bad, its negative price no longer counts.

The material balance shows 10.74 tonnes of smoke supplied and not used: for a bad, "left over"
means emitted.

`bads=`, like every [declaration](Glossary#declaration) argument, is a numpy array of commodity
numbers with `dtype=np.int64`, each number at most once.

The library never works out from the economy which commodities are bads, resources or labour.
You say it at the call.

## Does the plan depend on where the procedure starts?

An iterative procedure starts from some initial guess: initial prices, initial quantities. Two
questions about it cannot be answered from one run:

- **[Start-independence](Glossary#start-independence).** Change only where the procedure starts.
  Does it end at the same plan?
- **[Homogeneity of degree zero](Glossary#homogeneity-of-degree-zero).** Multiply every nominal
  quantity by the same factor. Does the physical plan stay the same?

A nominal quantity is one measured in money: a price, a money income. A procedure that passes
the second test treats money as a unit of account, the standard unit in which values are
measured, and nothing more: doubling every money amount changes nothing real.

`check_homogeneity(procedure, economy, seed, rescale, factor)` runs your procedure twice with the
same seed: once as given, once on whatever `rescale(procedure, economy, factor)` returns. It then
compares the two plans with `compare_plans`.

You write `rescale`, because only you know what the nominal quantities of your model are. The
Hahnel prefab ships two:

| `rescale` | Multiplies by `factor` | Tests |
|---|---|---|
| `scale_starting_price` | The initial price only | Start-independence |
| `scale_nominal_quantities` | The initial price, every consumer council's entitlement and every worker council's `effort_s` | Homogeneity of degree zero |

<details>
<summary>Why <code>effort_s</code> counts as a nominal quantity</summary>

`effort_s` is the scale of a worker council's disutility of effort: the cost, to the council's
members, of working harder. The council subtracts it from the value of its output, so it is
measured in money like a price, and a test of homogeneity scales it too.

</details>

Save this as `homogeneity.py`:

```python
from demplan import check_homogeneity, load_dep1ex
from demplan.prefabs import HahnelBook2021
from demplan.prefabs.hahnel import scale_nominal_quantities, scale_starting_price

economy = load_dep1ex("dep1ex01.clj.gz")
procedure = HahnelBook2021()

for rescale in (scale_starting_price, scale_nominal_quantities):
    report = check_homogeneity(procedure, economy, seed=0, rescale=rescale, factor=2.0)
    print(report.rescale, "| factor", report.factor)
    print("  rounds:", report.rounds, "->", report.rounds_rescaled,
          "| converged:", report.converged, "->", report.converged_rescaled)
    for field, value in report.comparison.max_relative_difference.items():
        print("  largest relative difference in", field, f"{value:.1e}")
```

```sh
python homogeneity.py
```

It takes about ten seconds:

```text
scale_starting_price | factor 2.0
  rounds: 12 -> 41 | converged: True -> True
  largest relative difference in output 3.6e-02
  largest relative difference in input_use 4.7e-02
  largest relative difference in consumption 6.8e-03
  largest relative difference in shared_use 6.5e-03
scale_nominal_quantities | factor 2.0
  rounds: 12 -> 12 | converged: True -> True
  largest relative difference in output 2.4e-14
  largest relative difference in input_use 2.7e-14
  largest relative difference in consumption 1.1e-15
  largest relative difference in shared_use 1.5e-15
```

Each block gives the rounds and convergence of both runs and, per field, the largest relative
difference between the two plans, $`\lvert a - b\rvert / \max(\lvert a\rvert, \lvert b\rvert)`$
over the entries.

**Starting price.** Starting at 1,400 instead of 700 costs 41 rounds instead of 12, and the plan
the procedure stops at differs by up to 4.7% in input use.

**Nominal quantities.** Doubling the three nominal quantities together leaves the plan where it
was: both runs take 12 rounds, and the largest difference, 2.7e-14, is floating-point rounding.
At this factor and seed, on dep1ex01, `HahnelBook2021` is homogeneous of degree zero in these
three quantities.

<details>
<summary>Reading the first block: the stopping rule and the 4.7%</summary>

`HahnelBook2021` stops at the first round in which every imbalance is below 5%. Two runs that
approach the same plan from different starting points can stop at different plans within that
margin.

Whether 4.7% counts as start-independent is your judgement, and the report leaves it to you.

</details>

### Writing your own `rescale`

A `rescale` is a function of three arguments that returns a pair: the procedure and the economy
for the second run.

`factor` must be a finite number above zero other than 1, or `check_homogeneity` raises
`ValueError` before it runs anything.

This one tests a different kind of start-independence: every labour price starts at `factor`
times the others. Save it as `own_rescale.py`:

```python
import dataclasses

import numpy as np
from demplan import check_homogeneity, load_dep1ex
from demplan.prefabs import HahnelBook2021, hahnel


def raise_labour_start(procedure, economy, factor):
    """Start every labour price at factor times the others; leave the economy alone."""
    start = np.full(economy.n_commodities, float(procedure.initial_price))
    start[hahnel.labor(economy)] *= factor
    return dataclasses.replace(procedure, initial_price=start), economy


economy = load_dep1ex("dep1ex01.clj.gz")
report = check_homogeneity(HahnelBook2021(), economy, seed=0,
                           rescale=raise_labour_start, factor=1.5)
print(report.rescale, "| rounds:", report.rounds, "->", report.rounds_rescaled,
      "| converged:", report.converged_rescaled)
for field, value in report.comparison.max_relative_difference.items():
    print("  largest relative difference in", field, f"{value:.1e}")
```

```sh
python own_rescale.py
```

```text
raise_labour_start | rounds: 12 -> 20 | converged: True
  largest relative difference in output 3.3e-02
  largest relative difference in input_use 5.0e-02
  largest relative difference in consumption 3.2e-03
  largest relative difference in shared_use 3.5e-03
```

`HahnelBook2021` accepts a vector of starting prices as well as a single number, so the second
run starts from `start`.

`report.rescale` records the name of your function, so a table built from several reports shows
which test each row is.

For your own procedure, `rescale` changes whatever your procedure's starting point and nominal
quantities are. If they are dataclass fields, `dataclasses.replace(procedure, field=...)` builds
the rescaled procedure, as above.

## Checking a plan against a technology

`technology_margins(economy, plan)` computes, per output entry, what the unit's inputs can
deliver minus what the plan records. A negative [margin](Glossary#technology-margin) means the
plan asks a unit for more than its inputs can produce.

The data model names each unit's technology with a text label and says nothing more about it. A
**technology** in demplan is one reading of a label: for each unit, what the unit's planned
inputs can deliver of each of its outputs.

The library reads two labels by itself, `leontief` and `cobb_douglas`. A unit with any other
label is left out and counted under `missing`, never read under a guessed technology.

Save this as `margins.py`:

```python
import dataclasses

from demplan import (
    LEONTIEF,
    Leontief,
    SeparableTechnology,
    SingleOutput,
    run,
    technology_margins,
)
from my_economy import economy
from quantity_iteration import QuantityIteration

plan = run(QuantityIteration(((60.0, 5.0), (40.0, 5.0)), goods=(0, 1)), economy, seed=0).plan

report = technology_margins(economy, plan)
print("margins:", report.margin.round(6).tolist(), "| computed:", report.computed.tolist(),
      "| missing:", report.missing)


class BadHarvest:
    """Leontief, but the inputs deliver only 95% of the usual output."""

    def activity(self, economy, plan, unit):
        return 0.95 * Leontief().activity(economy, plan, unit)


drought = dataclasses.replace(economy, technology_kind=["leontief_bad_harvest", LEONTIEF])

unread = technology_margins(drought, plan)
print("without the new label:", unread.margin.round(2).tolist(),
      "| computed:", unread.computed.tolist(), "| missing:", unread.missing)

harvest = SeparableTechnology("leontief_bad_harvest", BadHarvest(), SingleOutput())
read = technology_margins(drought, plan, {"leontief_bad_harvest": harvest})
print("with it:", read.margin.round(2).tolist(),
      "| computed:", read.computed.tolist(), "| missing:", read.missing)
```

```sh
python margins.py
```

```text
margins: [0.0, 0.0] | computed: [True, True] | missing: {}
without the new label: [0.0, 0.0] | computed: [False, True] | missing: {'leontief_bad_harvest': 1}
with it: [-5.56, 0.0] | computed: [True, True] | missing: {}
```

Line by line:

1. Under Leontief both units produce exactly what their inputs allow: margin 0.
2. The farm now carries a label the library does not know. Its margin is reported as 0.0 but
   marked `computed: False`, and `missing` counts the label. Always read `computed` next to
   `margin`.
3. With the technology passed in, the farm's margin is −5.56: in a bad harvest its inputs deliver
   5.56 tonnes of grain less than the plan records.

**How the technology is assembled.** Most technologies split into two halves, and
`SeparableTechnology(label, inputs, outputs)` joins one of each:

| Half | Question it answers | Shipped by the library |
|---|---|---|
| Input side, a class with `activity(economy, plan, unit)` | How much can the unit run on its planned inputs? | `Leontief()`: the scarcest input relative to its coefficient; `CobbDouglas()`: scale times the product of inputs raised to their exponents |
| Output side, a class with `deliverable(economy, unit, activity)` | What does that much running deliver of each output? | `SingleOutput()`: one output, activity times its coefficient; `FixedRatios()`: every output, activity times its coefficient |

`BadHarvest` above is an input side of your own: it calls the library's Leontief reading and
takes 95% of it. You write the formula for one unit at a time, in plain Python.

<details>
<summary>The Python in <code>BadHarvest</code>: a class, a method and <code>self</code></summary>

`BadHarvest` is a class without the dataclass line, because it has no settings; `BadHarvest()`
builds it with empty brackets.

`activity` is its method, and `self` is the `BadHarvest` object, which `activity` does not need
but has to accept.

[The Python this page uses](Tutorial-Writing-Your-Own-Procedure#the-python-this-page-uses) on
the previous page explains classes, methods and `self`.

</details>

### Units with two outputs

The library reads `leontief` with `SingleOutput`, which refuses a unit with two outputs: a
technology read with one output has no reading of a second. The steelworks in `smoky.py` makes
steel and smoke.

Save this as `smoke_margins.py`:

```python
from demplan import LEONTIEF, FixedRatios, Leontief, SeparableTechnology, technology_margins
from smoky import plan, smoky

steel_and_smoke = SeparableTechnology(LEONTIEF, Leontief(), FixedRatios())
report = technology_margins(smoky, plan, {LEONTIEF: steel_and_smoke})
print("with FixedRatios:", report.margin.round(6).tolist())

technology_margins(smoky, plan)
```

```sh
python smoke_margins.py
```

```text
with FixedRatios: [0.0, 0.0, 0.0]
Traceback (most recent call last):
...
ValueError: unit 1 has 2 output entries, and its technology 'leontief' is read with one output. A unit with joint products needs a technology that reads them: build a SeparableTechnology with an output side such as FixedRatios and pass it to technology_margins under the unit's label.
```

Passing a technology under an existing label replaces the library's reading of that label for
this call. With `FixedRatios`, the steelworks' steel and smoke are both read as its activity
times their coefficients, and all three margins are 0.

The last line of the script calls `technology_margins` without that technology, and the error
says what to do.

Reading several outputs in fixed ratios is a claim about the unit's technology, so the library
never assumes it.

### dep1ex units

dep1ex units carry the label `hahnel_cobb_douglas_effort`: Cobb-Douglas with an effort factor,
which plain Cobb-Douglas does not describe. The library does not read that label by itself.

The Hahnel prefab ships the technology:

- `hahnel.TECHNOLOGY` is the label;
- `hahnel.technology()` builds the technology.

Both come with `from demplan.prefabs import hahnel`. Save this as `hahnel_margins.py`:

```python
from demplan import load_dep1ex, run, technology_margins
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

report = technology_margins(economy, plan, {hahnel.TECHNOLOGY: hahnel.technology()})
print("computed:", int(report.computed.sum()), "of", report.computed.size, "| missing:", report.missing)
print(f"margins from {report.margin.min():.1e} to {report.margin.max():.1e}")
```

```sh
python hahnel_margins.py
```

```text
computed: 30000 of 30000 | missing: {}
margins from -5.7e-13 to 4.0e-13
```

Every worker council produces what its inputs and its chosen effort allow, to within rounding
error.

## What the checks do not do

- They do not stop a run. `run` computes the reports after `solve` returns and never raises
  because of a number in them.
- They do not decide what is small. Report the numbers and your threshold together.
- `technology_margins` and `check_homogeneity` are separate calls. They are not part of
  `result.differences`, because each rests on a claim about the model: a technology, or a list
  of nominal quantities.

## Next

[Tutorial: Reproducible results](Tutorial-Reproducible-Results).
