# Tutorial: Bads and technology margins

This page adds a bad, smoke, to your economy and declares it, so that its negative price is not
counted as a mistake. It then checks a plan against a technology: can each unit's planned inputs
deliver its planned output, under the library's readings and under one of your own?

**Before this page:** [Tutorial: Checking your mechanism](Tutorial-Checking-Your-Mechanism).

## What you will learn

- Declare bads with `bads=`, and say which part of the report the declaration changes.
- Work out a Leontief technology margin by hand, and read the report of `technology_margins`,
  `computed` next to `margin`.
- Pass a technology of your own, built from an input side and an output side, under a label.
- Read a unit with two outputs in fixed ratios, and dep1ex units with the Hahnel prefab's
  technology.

| Section | What you do | You save |
|---|---|---|
| [Declaring bads](#declaring-bads) | Declare which commodities are bads | `smoky.py`, `bads.py` |
| [Checking a plan against a technology](#checking-a-plan-against-a-technology) | Check a plan against a technology, including one you write yourself | `margins.py`, `smoke_margins.py`, `hahnel_margins.py` |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). The scripts import
`my_economy.py` and `quantity_iteration.py`, and `hahnel_margins.py` reads `dep1ex01.clj.gz`. All
three must be in the `my-research` folder.

As a reminder, the plan of `QuantityIteration` on `my_economy.py` has output `[111.11, 35.80]` and
input use `[11.11, 22.22, 55.56, 3.58, 28.64]`.
[A reminder: the economy and the plan](Tutorial-Checking-Your-Mechanism#a-reminder-the-economy-and-the-plan)
lays it out entry by entry; this page calls it the plan of the reminder table.

## Declaring bads

`bads=` lists the commodities you count as bads; the non-negativity report then skips their
prices. It still checks their quantities: a negative quantity of smoke is still negative.

A [bad](Glossary#bad) is a commodity with negative value, such as smoke. A mechanism may give a
bad a negative price, and that is not a mistake.

### Bads by hand

Suppose the economy has a fourth commodity, smoke, and a plan prices the four commodities at:

| Commodity | Number | Price |
|---|---|---|
| grain | 0 | 0.75 |
| steel | 1 | 0.89 |
| labour | 2 | 1.0 |
| smoke | 3 | −0.2 |

The non-negativity check on these prices, with and without smoke declared a bad:

| Declaration | Prices checked | Smallest | Negative |
|---|---|---|---|
| no bads | 0.75, 0.89, 1.0, −0.2 | −0.2 | 1 |
| smoke (3) is a bad | 0.75, 0.89, 1.0 | 0.75 | 0 |

The declaration takes smoke's price out of the check, and only its price.

The material balance of smoke works like any other commodity. If the steelworks emits 0.3 tonnes of
smoke per tonne of steel and makes 35.80 tonnes of steel, the supply of smoke is
$`0.3 \times 35.80 = 10.74`$ tonnes. Nobody uses smoke, so its use is 0, and its difference is
$`10.74 - 0 = 10.74`$.

### The economy with smoke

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

`smoky.py` prints nothing. It builds two things, `smoky` (the economy) and `plan`, for the scripts
that import it.

**The economy.** `dataclasses.replace(economy, ...)` copies the economy of `my_economy.py` and puts
in the fields you name:

| Field | Before | In `smoky` | Why |
|---|---|---|---|
| `commodity_id` | `[0, 1, 2]` | `[0, 1, 2, 3]` | A fourth commodity, smoke |
| `endowment` | `[0, 0, 1000]` | `[0, 0, 1000, 0]` | One entry per commodity; nobody is given smoke |
| `commodity_extra` | 3 names | 4 names | One name per commodity |
| `output_offsets` | `[0, 1, 2]` | `[0, 1, 3]` | The steelworks now owns two output entries |
| `output_commodity` | `[0, 1]` | `[0, 1, 3]` | Output entry 2 is smoke |
| `output_coefficient` | `[1.0, 1.0]` | `[1.0, 1.0, 0.3]` | 0.3 tonnes of smoke per unit of the steelworks' activity |

The input arrays are not named, so they are copied unchanged. The output arrays follow the layout of
[How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored):

```text
output entry         0       1       2
output_commodity     0       1       3
output_coefficient   1.0     1.0     0.3
                     └ 0 ┘   └── unit 1 ───┘
output_offsets       0       1               3
```

The farm, unit 0, owns output entry 0; the steelworks, unit 1, owns output entries 1 and 2.

**The plan.** It reuses the quantities of the smoke-free plan and adds the smoke:

| Line | Value | What happened |
|---|---|---|
| `clean = run(...).plan` | the plan of the reminder table | Run on `economy`, the economy without smoke |
| `steel = clean.output[1]` | `35.802469135771005` | Entry 1 of the output: the steelworks' steel |
| `np.array([clean.output[0], steel, 0.3 * steel])` | `[111.11, 35.80, 10.74]` | One entry per output entry of `smoky`: grain, steel and smoke; $`0.3 \times 35.80 = 10.74`$ |
| `input_use=clean.input_use` | `[11.11, 22.22, 55.56, 3.58, 28.64]` | The inputs have not changed |
| `consumption=clean.consumption` | `[[60, 5], [40, 5]]` | Nobody consumes smoke |
| `shared_use=np.zeros(4)` | `[0, 0, 0, 0]` | One entry per commodity, now four |
| `valuation={INDICATIVE_PRICE: ...}` | `[0.75, 0.89, 1.0, -0.2]` | The made-up prices of the table above |

### Checking it with and without the declaration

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

Line by line:

| Line | Value | What happened |
|---|---|---|
| `from smoky import plan, smoky` | the economy with smoke and its plan | Runs `smoky.py` and takes the two names it built |
| `without = plan_differences(smoky, plan)` | a `PlanDifferences` | No `bads=`: every price is checked |
| `without.non_negativity.minimum` | `'valuation.indicative_price': -0.2` among the entries | The smallest price is smoke's |
| `without.non_negativity.negative_count` | `'valuation.indicative_price': 1` | One negative price, smoke's; every quantity has 0 |
| `smoke_is_bad = np.array([3], dtype=np.int64)` | `array([3])` | A list of commodity numbers holding one number: smoke |
| `declared = plan_differences(smoky, plan, bads=smoke_is_bad)` | a `PlanDifferences` | Smoke's price is skipped |
| `declared.non_negativity.minimum` | `'valuation.indicative_price': 0.75` | The smallest of the three prices left: grain's |
| `declared.non_negativity.negative_count` | `'valuation.indicative_price': 0` | No negative price left |
| `declared.material_balance.difference[3]` | `10.740740740731301` | Entry 3 of the balance: smoke |
| `round(..., 2)` | `10.74` | Rounded to 2 decimals |

A price appears in the report as `valuation.` followed by its key, so that it cannot be mistaken
for a quantity field. The material balance is the same with or without the declaration: `bads=`
changes only which prices the non-negativity report reads.

`bads=`, like every [declaration](Glossary#declaration) argument, is a numpy array of commodity
numbers with `dtype=np.int64`, each number at most once.

The library never works out from the economy which commodities are bads, resources or labour.
You say it at the call.

<details>
<summary>What a wrong <code>bads=</code> does</summary>

Each of these raises `ValueError` before any number is computed:

| `bads=` | Message |
|---|---|
| `[3]`, a Python list | `bads: expected a one-dimensional int64 array of commodity indices, got a list` |
| `np.array([3, 3], dtype=np.int64)` | `bads: commodity 3 is listed more than once` |
| `np.array([4], dtype=np.int64)` | `bads: 4 is outside the commodity range [0, 4)` |

`[0, 4)` means 0 up to, but not including, 4: the four commodities of `smoky` are numbered 0 to 3.

</details>

## Checking a plan against a technology

`technology_margins(economy, plan)` computes, per output entry, what the unit's inputs can
deliver minus what the plan records. A negative [margin](Glossary#technology-margin) means the
plan asks a unit for more than its inputs can produce.

The data model names each unit's technology with a text label and says nothing more about it. A
**technology** in demplan is one reading of a label: for each unit, what the unit's planned
inputs can deliver of each of its outputs.

The library reads two labels by itself, `leontief` and `cobb_douglas`. A unit with any other
label is left out and counted under `missing`, never read under a guessed technology.

### Margins by hand

Both units of `my_economy.py` carry the label `leontief`. Under a
[Leontief technology](Glossary#leontief-technology) each input is needed in a fixed proportion, so
the scarcest input, relative to its coefficient, decides how much the unit can run:

```math
\text{activity} = \min_i \frac{\text{input use}_i}{\text{input coefficient}_i}
```

The unit then delivers its activity times its output coefficient, and the margin is what it
delivers minus what the plan records:

```math
\text{margin} = \text{activity} \times \text{output coefficient} - \text{planned output}
```

**The farm**, with the plan of
[the reminder table](Tutorial-Checking-Your-Mechanism#a-reminder-the-economy-and-the-plan):

| Input | Input use | Coefficient | Use divided by coefficient |
|---|---|---|---|
| grain | 11.1111 | 0.1 | 111.111 |
| steel | 22.2222 | 0.2 | 111.111 |
| labour | 55.5556 | 0.5 | 111.111 |

The input uses are shown with four decimals, so that the divisions come out right; the plan holds
them to about 16 digits.

The smallest ratio is 111.11, so the farm can make $`111.11 \times 1.0 = 111.11`$ tonnes of grain.
The plan records 111.11, and the margin is $`111.11 - 111.11 = 0`$.

**The steelworks:** $`3.58 / 0.1 = 35.80`$ and $`28.64 / 0.8 = 35.80`$, so it can make 35.80 tonnes
of steel, exactly what the plan records. Margin 0.

**A plan that asks too much.** Had the farm been given only 20 tonnes of steel instead of 22.22, the
steel ratio would be $`20 / 0.2 = 100`$. Steel would then be the scarcest input, the farm could make
only 100 tonnes of grain, and its margin would be $`100 - 111.11 = -11.11`$: the plan asks for 11.11
tonnes more than the inputs can produce.

### Running it, with a technology of your own

The script below computes the margins you just worked out, then changes the farm's label to one the
library does not know, and finally teaches the library that label. Save this as `margins.py`:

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

### Reading `margins.py` line by line

**The first report.** `report = technology_margins(economy, plan)` reads both units under the
library's `leontief` technology. The report has three fields:

| Field of `report` | Value | What it holds |
|---|---|---|
| `margin` | `[0.0, 0.0]` | One margin per output entry: the farm's grain, the steelworks' steel |
| `computed` | `[True, True]` | Whether each margin was computed |
| `missing` | `{}` | Each label nothing could read, with the number of units carrying it; none here |

The margins are the two zeros you worked out by hand.

**`BadHarvest`.** It is an input side of your own: its `activity` method asks the library's
Leontief reading how much the unit can run, and takes 95% of it. For the farm:
$`0.95 \times 111.111 = 105.556`$.

**`drought`.** `dataclasses.replace(economy, technology_kind=["leontief_bad_harvest", LEONTIEF])`
copies the economy with new labels: the farm now carries `'leontief_bad_harvest'`, and the
steelworks keeps `'leontief'`. Nothing else changes.

**The second report.** `unread = technology_margins(drought, plan)`:

| Field of `unread` | Value | What happened |
|---|---|---|
| `margin` | `[0.0, 0.0]` | The farm's entry is 0.0 because it was not computed, not because it balances |
| `computed` | `[False, True]` | The library reads no `leontief_bad_harvest` label, so it left the farm out |
| `missing` | `{'leontief_bad_harvest': 1}` | One unit carries the unread label |

**The third report.** `harvest = SeparableTechnology("leontief_bad_harvest", BadHarvest(), SingleOutput())`
joins your input side with the library's one-output side under the new label. Passing
`{"leontief_bad_harvest": harvest}` tells `technology_margins` to read that label with it:

| Field of `read` | Value | What happened |
|---|---|---|
| `margin` | `[-5.5555…, 0.0]` | The farm delivers $`105.556 \times 1.0`$ and the plan records 111.111: $`105.556 - 111.111 = -5.555`$, which rounds to −5.56 |
| `computed` | `[True, True]` | Both units were read |
| `missing` | `{}` | No label left unread |

### Reading the output

Under Leontief both units produce exactly what their inputs allow. A label the library does not
know gives a margin of 0.0 marked `computed: False`, so always read `computed` next to `margin`.
With the technology passed in, the farm's inputs deliver 5.56 tonnes of grain less than the plan
records.

**How the technology is assembled.** Most technologies split into two halves, and
`SeparableTechnology(label, inputs, outputs)` joins one of each:

| Half | Question it answers | Shipped by the library |
|---|---|---|
| Input side, a class with `activity(economy, plan, unit)` | How much can the unit run on its planned inputs? | `Leontief()`: the scarcest input relative to its coefficient; `CobbDouglas()`: scale times the product of inputs raised to their exponents |
| Output side, a class with `deliverable(economy, unit, activity)` | What does that much running deliver of each output? | `SingleOutput()`: one output, activity times its coefficient; `FixedRatios()`: every output, activity times its coefficient |

You write an input side's formula for one unit at a time, in plain Python, as `BadHarvest` does.

<details>
<summary>The Python in <code>BadHarvest</code>: a class, a method and <code>self</code></summary>

`BadHarvest` is a class without the dataclass line, because it has no settings; `BadHarvest()`
builds it with empty brackets.

`activity` is its method, and `self` is the `BadHarvest` object, which `activity` does not need
but has to accept.

[Writing your own procedure](Tutorial-Writing-Your-Own-Procedure#the-python-this-page-uses)
explains classes, methods and `self`. The import list runs over several lines, as in
[`compare_details.py`](Tutorial-Comparing-On-dep1ex01#step-4-look-closer).

Two more pieces of `margins.py`:

- **`{"leontief_bad_harvest": harvest}`** is a dictionary with one entry: the label is the key, the
  technology the value.
- **`report.margin.round(6)`** rounds each margin to 6 decimals before printing, so that a rounding
  error such as $`10^{-14}`$ would print as 0.0. Here the margins are exactly 0 already.

</details>

### Units with two outputs

The library reads `leontief` with `SingleOutput`, which refuses a unit with two outputs: a
technology read with one output has no reading of a second. The steelworks in `smoky.py` makes
steel and smoke.

**By hand.** As a reminder, in [`smoky.py`](#the-economy-with-smoke) the steelworks owns output
entries 1 (steel, coefficient 1.0) and 2 (smoke, coefficient 0.3), and the plan records 35.80 steel and 10.74 smoke. Its inputs
are unchanged, so its activity is still $`\min(3.58 / 0.1,\ 28.64 / 0.8) = 35.80`$. Reading both
outputs in fixed ratios:

| Output entry | Coefficient | Deliverable | Planned | Margin |
|---|---|---|---|---|
| 1 steel | 1.0 | $`35.80 \times 1.0 = 35.80`$ | 35.80 | 0 |
| 2 smoke | 0.3 | $`35.80 \times 0.3 = 10.74`$ | 10.74 | 0 |

With the farm's margin of 0, the report has three margins, all 0.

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

Line by line:

| Line | Value | What happened |
|---|---|---|
| `steel_and_smoke = SeparableTechnology(LEONTIEF, Leontief(), FixedRatios())` | a technology labelled `'leontief'` | The library's Leontief input side, joined with the fixed-ratios output side |
| `technology_margins(smoky, plan, {LEONTIEF: steel_and_smoke})` | a report with `margin` `[0.0, 0.0, 0.0]` and `computed` `[True, True, True]` | One margin per output entry: the farm's grain, the steelworks' steel and smoke |
| `technology_margins(smoky, plan)` | `ValueError` | The library's own `leontief` reading uses `SingleOutput`, and `output_offsets` `[0, 1, 3]` gives the steelworks $`3 - 1 = 2`$ output entries |

The error's traceback is long; the `...` in the output stands for the lines between its first line
and its last. The last line is the one to read.

Reading several outputs in fixed ratios is a claim about the unit's technology, so the library
never assumes it.

### dep1ex units

dep1ex units carry the label `hahnel_cobb_douglas_effort`: Cobb-Douglas with an effort factor,
which plain Cobb-Douglas does not describe. The library does not read that label by itself.

The Hahnel prefab ships the technology:

- `hahnel.TECHNOLOGY` is the label;
- `hahnel.technology()` builds the technology.

Both come with `from demplan.prefabs import hahnel`.

**By hand, for one unit.** The prefab's technology computes what a unit can deliver as

```math
Q = a \cdot e^{c} \cdot \prod_j x_j^{\,b_j}
```

where each symbol comes from the economy or the plan:

| Symbol | Meaning | Stored in | Unit 0 of dep1ex01 |
|---|---|---|---|
| $`a`$ | the unit's scale | `economy.technology_scale[unit]` | 4.8539 |
| $`e`$ | the effort the unit chose | `plan.extra["effort"][unit]` | 3.5483 |
| $`c`$ | the unit's effort exponent | `economy.unit_extra["effort_c"][unit]` | 0.074426 |
| $`x_j`$ | the planned use of input $`j`$ | `plan.input_use` | 0.6655, 0.6340, 0.7423, 0.7245, 0.6955 |
| $`b_j`$ | the exponent of input $`j`$ | `economy.input_coefficient` | 0.1571, 0.1507, 0.1503, 0.1502, 0.1519 |

Unit 0 has five inputs. Step by step:

| Step | Value |
|---|---|
| $`e^{c} = 3.5483^{0.074426}`$ | 1.09884 |
| $`\prod_j x_j^{\,b_j}`$, the five inputs raised to their exponents and multiplied | 0.75502 |
| $`Q = 4.8539 \times 1.09884 \times 0.75502`$ | 4.0270 |
| The plan's output of unit 0 | 4.0270 |
| Margin, $`Q`$ minus the planned output | $`8.9 \times 10^{-16}`$ |

The margin is rounding error: unit 0 produces what its inputs and its effort allow.

Now let the library compute the margin of every unit. Save this as `hahnel_margins.py`:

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

Line by line:

| Line | Value | What happened |
|---|---|---|
| `hahnel.TECHNOLOGY` | `'hahnel_cobb_douglas_effort'` | The label every dep1ex unit carries |
| `hahnel.technology()` | the technology of the formula above | |
| `technology_margins(economy, plan, {hahnel.TECHNOLOGY: hahnel.technology()})` | a report with 30,000 margins, one per output entry | Each dep1ex unit has one output entry |
| `report.computed.sum()` | 30000 | `True` counts as 1 in a sum, so this is the number of margins computed |
| `report.computed.size` | 30000 | The number of entries |
| `report.missing` | `{}` | No label left unread |
| `report.margin.min()` | `-5.684341886080801e-13` | The most negative margin, of unit 28795 |
| `report.margin.max()` | `3.979039320256561e-13` | The largest margin, of unit 26556 |

Without the technology, `technology_margins(economy, plan)` computes no margin at all: `computed`
sums to 0, and `missing` is `{'hahnel_cobb_douglas_effort': 30000}`.

`int(...)` turns the numpy count into a plain whole number, as in
[`compare_details.py`](Tutorial-Comparing-On-dep1ex01#the-values-behind-each-line).

## Key points

- `bads=` takes the listed commodities' prices out of the non-negativity check. Their quantities
  and the material balance are unchanged, and the library never works out by itself which
  commodities are bads.
- A technology margin is what a unit's planned inputs can deliver minus what the plan records. A
  negative margin means the plan asks a unit for more than its inputs can produce.
- The library reads the labels `leontief` and `cobb_douglas` itself. A unit with any other label is
  left out: `computed` is `False` and `missing` counts the label. Read `computed` next to `margin`.
- A technology of your own is an input side and an output side joined by `SeparableTechnology`,
  passed to `technology_margins` under its label.
- A unit with two outputs needs an output side that reads both, such as `FixedRatios`. dep1ex units
  need the Hahnel prefab's `hahnel.technology()`.

## Exercises

1. In `bads.py`, declare steel a bad as well as smoke: `np.array([1, 3], dtype=np.int64)`. Which
   prices does the non-negativity check read now, and what is the smallest? Add the line
   `print("smallest, declared:", dict(declared.non_negativity.minimum))` and run the script.

<details>
<summary>Answer</summary>

The check reads the prices of grain, 0.75, and labour, 1.0, so the smallest is 0.75 and none is
negative. The script prints:

```text
no bads declared: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 1}
smoke declared a bad: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 0}
smoke left over: 10.74
smallest, declared: {'output': 10.740740740731301, 'input_use': 3.580246913577101, 'consumption': 5.0, 'shared_use': 0.0, 'valuation.indicative_price': 0.75}
```

The quantities are still checked, steel's included. The smallest output is now the smoke,
10.74 tonnes, because `smoky` has three output entries.

</details>

2. In the plan of the reminder table, give the steelworks 3.0 tonnes of steel as input instead of
   3.58, and leave everything else as it is. Work out the steelworks' margin by hand. Then check it
   with `technology_margins`.

<details>
<summary>Answer</summary>

The steel ratio is $`3.0 / 0.1 = 30`$ and the labour ratio is still $`28.64 / 0.8 = 35.80`$, so
steel is now the scarcest input and the activity is 30. The margin is
$`30 \times 1.0 - 35.80 = -5.80`$: the plan asks the steelworks for 5.80 tonnes more than its inputs
can produce. The farm's margin stays 0.

This script builds the changed plan with `dataclasses.replace` and prints the margins:

```python
import dataclasses

from demplan import run, technology_margins
from my_economy import economy
from quantity_iteration import QuantityIteration

plan = run(QuantityIteration(((60.0, 5.0), (40.0, 5.0)), goods=(0, 1)), economy, seed=0).plan
use = plan.input_use.copy()
use[3] = 3.0
short = dataclasses.replace(plan, input_use=use)
print("margins:", technology_margins(economy, short).margin.round(2).tolist())
```

```text
margins: [0.0, -5.8]
```

`plan.input_use.copy()` makes a new array, so that changing entry 3, the steelworks' steel, leaves
the plan itself alone.

</details>

## Next

[Tutorial: Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism).
