# Tutorial: Reading the dep1ex01 plan

This page opens the plan that the first run produced and reads its physical quantities on
dep1ex01, unit by unit and as totals per commodity. It uses the alignment you worked out by hand on
[Reading a plan](Tutorial-Reading-A-Plan). The next page reads the plan's prices and other values,
and the report of what it leaves over or short.

**Before this page:** [Tutorial: Reading a plan](Tutorial-Reading-A-Plan).

## What you will learn

- List a plan's fields with their shapes, and match each length to a count of the economy.
- Read one producing unit's output and inputs, and one consumer unit's row.
- Add up quantities per commodity with the accessors, and check one total by hand with a boolean
  mask.

| Step | Script you create |
|---|---|
| [1. List the fields](#step-1-list-the-fields) | `plan_fields.py`, `plan_shapes.py` |
| [2. One producing unit and one consumer unit](#step-2-look-at-one-producing-unit-and-one-consumer-unit) | `one_unit.py` |
| [3. Totals per commodity](#step-3-totals-per-commodity) | `totals.py`, `one_total.py` |

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). `dep1ex01.clj.gz`
must be in that folder. Each script loads the data and runs the procedure again, which takes a few
seconds.

## Step 1: List the fields

This step prints what kind of plan the first run produced and the size of each of its arrays.

Create `plan_fields.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

print("kind of plan:", type(plan).__name__)
print("absent fields:", plan.absent_fields)
for name in ("output", "input_use", "consumption", "consumption_commodity", "shared_use"):
    array = getattr(plan, name)
    print(f"{name}: shape {array.shape}, dtype {array.dtype}")
print("valuation keys:", sorted(plan.valuation))
print("extra keys:", sorted(plan.extra))
```

`getattr(plan, name)` reads the field whose name is in `name`, so the loop prints all five fields.
`.shape` is the size of an [array](Glossary#array) and `.dtype` the kind of number it holds:
`float64` for numbers with decimals, `int64` for whole numbers.

Run it:

```sh
python plan_fields.py
```

```text
kind of plan: StatedPlan
absent fields: ()
output: shape (30000,), dtype float64
input_use: shape (164742,), dtype float64
consumption: shape (30000, 100), dtype float64
consumption_commodity: shape (100,), dtype int64
shared_use: shape (500,), dtype float64
valuation keys: ['expenditure', 'income', 'indicative_price', 'next_indicative_price']
extra keys: ['consumer_demand', 'effort', 'price_rule_state']
```

The first lines read dep1ex01 as in [`first_run.py`](Tutorial-First-Run#line-3-reading-the-file).
What each line after them does:

| Line | Value on dep1ex01 | What happened |
|---|---|---|
| `plan = run(HahnelBook2021(), economy, seed=0).plan` | the plan | Runs the procedure and keeps only the plan of the result |
| `type(plan).__name__` | `'StatedPlan'` | The name of the kind of object `plan` is |
| `plan.absent_fields` | `()` | The fields the plan does not carry: none |
| loop pass 1, `name` is `"output"` | `getattr(plan, "output")` is `plan.output` | Prints its shape `(30000,)` and dtype `float64` |
| loop passes 2 to 5 | `input_use`, `consumption`, `consumption_commodity`, `shared_use` | The same for each |
| `sorted(plan.valuation)` | `['expenditure', 'income', 'indicative_price', 'next_indicative_price']` | The names in `valuation`, in alphabetical order |
| `sorted(plan.extra)` | `['consumer_demand', 'effort', 'price_rule_state']` | The names in `extra` |

How to read the output:

**`StatedPlan`.** The plan's `consumption` is what the consumer councils asked for at the final
prices. A plan that hands out goods after the fact is an `AllocatedPlan`. A plain `Plan` makes
neither claim.

**`absent fields: ()`.** The empty brackets mean the plan carries all five physical fields.
[Step 7](Tutorial-The-Difference-Report#step-7-a-plan-with-absent-fields) shows a plan that does not.

**The shapes.** `(30000,)` is one row of 30,000 numbers. `(30000, 100)` is a table of 30,000 rows
and 100 columns. They have the same meaning as the shapes `(2,)` and `(2, 1)` in the
[practice section](Tutorial-Reading-A-Plan#checking-the-hand-calculation-with-a-script).

<details>
<summary>Why the library keeps stated and allocated plans apart</summary>

Subtracting what someone asked for from what someone received measures a difference in meaning,
not a difference in the economy.

</details>

<details>
<summary>The Python in <code>plan_fields.py</code>, one piece at a time</summary>

- **`run(...).plan`** takes the `plan` part of what `run` returns straight away. On First run the
  script kept the whole result as `result` and read `result.summary`; here only the plan is needed.
- **`type(plan).__name__`** is the name of the plan's [class](Glossary#class), the kind of object
  it is.
- **`getattr(plan, name)`** means the same as `plan.output` when `name` is `"output"`. It lets one
  loop read five fields. The `for` loop and the f-string work as in [`rounds.py`](Tutorial-Rounds-And-Settings#watch-every-round).
- **`sorted(plan.valuation)`** lists the names under which `valuation` stores its arrays, in
  alphabetical order. `valuation` works like a Python dictionary: each array is looked up by its
  name, as in `plan.valuation["income"]`.

</details>

The five physical fields on dep1ex01:

| Field | Shape | What it holds |
|---|---|---|
| `output` | (30000,) | How much each [output entry](Glossary#output-entry) produces. Each dep1ex unit has one output entry, so this is one number per producing unit |
| `input_use` | (164742,) | How much of each input each unit uses. The 30,000 units have between 3 and 8 inputs each, 164,742 in all, stored one after another |
| `consumption` | (30000, 100) | A table: one row per consumer unit, one column per commodity it consumes on its own |
| `consumption_commodity` | (100,) | Which commodity each column of `consumption` is. Here the 100 private goods, 0 to 99 |
| `shared_use` | (500,) | For each commodity, the quantity the consumer units use in common, attributed to none of them. Non-zero for the public goods, 100 to 199 |

### How the shapes match the economy

Each length above is one count of the economy, just as in the
[practice section](Tutorial-Reading-A-Plan#the-four-arrays-side-by-side). This script prints
them side by side, and shows where each unit's entries start in dep1ex01.

Create `plan_shapes.py`:

```python
import numpy as np
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

# Each plan array is as long as one count of the economy.
print("output entries:", economy.n_outputs, "| plan.output:", len(plan.output))
print("input entries: ", economy.n_inputs, "| plan.input_use:", len(plan.input_use))
print("consumer units:", economy.n_consumers, "| rows of plan.consumption:", plan.consumption.shape[0])
print("commodities:   ", economy.n_commodities, "| plan.shared_use:", len(plan.shared_use))

# Where each unit's entries start.
print("output_offsets, first five:", economy.output_offsets[:5].tolist())
print("input_offsets, first five: ", economy.input_offsets[:5].tolist())
inputs_per_unit = np.diff(economy.input_offsets)
print("inputs of units 0 to 3:", inputs_per_unit[:4].tolist())
print("fewest and most inputs:", inputs_per_unit.min(), inputs_per_unit.max())
```

Run it:

```sh
python plan_shapes.py
```

```text
output entries: 30000 | plan.output: 30000
input entries:  164742 | plan.input_use: 164742
consumer units: 30000 | rows of plan.consumption: 30000
commodities:    500 | plan.shared_use: 500
output_offsets, first five: [0, 1, 2, 3, 4]
input_offsets, first five:  [0, 5, 9, 14, 18]
inputs of units 0 to 3: [5, 4, 5, 4]
fewest and most inputs: 3 8
```

The first four lines pair a count of the economy with the length of a plan array. Each pair is
equal:

| Economy count | Value | Plan array it sets the length of |
|---|---|---|
| `economy.n_outputs`, the number of output entries | 30000 | `plan.output` |
| `economy.n_inputs`, the number of input entries | 164742 | `plan.input_use` |
| `economy.n_consumers`, the number of consumer units | 30000 | the rows of `plan.consumption`; `plan.consumption.shape[0]` is the first number of its shape |
| `economy.n_commodities` | 500 | `plan.shared_use` |

The last four lines read the offsets:

- **`output_offsets` goes 0, 1, 2, 3, 4.** Each unit owns exactly one output entry, so output entry
  $`e`$ is unit $`e`$ and `plan.output[e]` is the output of unit $`e`$.
- **`input_offsets` goes 0, 5, 9, 14, 18.** Unit 0 owns input entries 0 to 4, unit 1 owns 5 to 8,
  unit 2 owns 9 to 13, unit 3 owns 14 to 17.
- **`np.diff(economy.input_offsets)`** subtracts each offset from the next one, which gives the
  number of inputs of each unit: $`5 - 0 = 5`$, $`9 - 5 = 4`$, $`14 - 9 = 5`$, $`18 - 14 = 4`$.
- **The fewest inputs is 3 and the most 8.** That is the range in the table above.

The input picture of [How an economy is stored](Tutorial-How-An-Economy-Is-Stored#step-3-the-offsets-mark-where-each-block-starts),
for the first two units of dep1ex01:

```text
input entry         0      1      2      3      4      5      6      7      8
input_commodity     281    295    380    426    489    280    308    417    423
                    └─────────── unit 0 ───────────┘  └──────── unit 1 ────────┘
input_offsets       0                                  5                           9
```

<details>
<summary>The Python in <code>plan_shapes.py</code>, one piece at a time</summary>

- **`len(x)`** is the number of entries in `x`.
- **`plan.consumption.shape[0]`** is the first number of the shape `(30000, 100)`: the number of
  rows.
- **`economy.output_offsets[:5]`** is the first five entries, as `[:3]` was the first three in
  [First run](Tutorial-First-Run#line-3-reading-the-file).
- **`inputs_per_unit.min()`** is the smallest entry of the array, as `.max()` is the largest.

</details>

## Step 2: Look at one producing unit and one consumer unit

This step reads the numbers of producing unit 0 and consumer unit 0, using the alignment of the
[practice section](Tutorial-Reading-A-Plan#practice-a-plan-for-two-producing-units): output entry 0 in `plan.output`, unit 0's block of input entries in
`plan.input_use`, and row 0 of `plan.consumption`.

Create `one_unit.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan
kind = economy.commodity_extra["hahnel_kind"]

# Producing unit 0. It has one output entry, so its output is plan.output[0].
made = economy.output_commodity[0]
print(f"unit 0 makes commodity {made} ({kind[made]}): {plan.output[0]:.3f}")
print(f"unit 0 chose effort {plan.extra['effort'][0]:.3f}")
window = economy.inputs_of(0)
for commodity, used in zip(economy.input_commodity[window], plan.input_use[window]):
    print(f"  uses {used:.3f} of commodity {commodity} ({kind[commodity]})")

# Consumer unit 0: the first three columns of its row, and its budget.
print("consumption columns 0 to 2 are commodities", plan.consumption_commodity[:3])
print("consumer 0 gets", plan.consumption[0, :3])
print("consumer 0 income:", plan.valuation["income"][0])
print("consumer 0 expenditure:", plan.valuation["expenditure"][0])

# The prices of commodities 0 and 100.
print("indicative prices of 0 and 100:", plan.valuation["indicative_price"][[0, 100]])
```

What is new in it:

- On a table, square brackets take a row and then columns: `plan.consumption[0, :3]` means "row 0,
  the first three columns". `[[0, 100]]` picks entries 0 and 100, as
  `economy.endowment[[0, 100, 200, 300, 400]]` did in
  [`endowment.py`](Tutorial-Rounds-And-Settings#step-7-change-the-endowment).
- `economy.commodity_extra["hahnel_kind"]` is the column of class labels you met in
  [First run](Tutorial-First-Run#line-3-reading-the-file). The data model itself has no commodity
  classes; this column belongs to the Hahnel model.
- A unit's inputs are stored in one long array for all units. `economy.inputs_of(0)` gives the
  stretch of that array that belongs to unit 0, and the same stretch of `plan.input_use` holds the
  quantities. `zip` walks through the two side by side.

Run it:

```sh
python one_unit.py
```

```text
unit 0 makes commodity 100 (public_good): 4.027
unit 0 chose effort 3.548
  uses 0.665 of commodity 281 (intermediate)
  uses 0.634 of commodity 295 (intermediate)
  uses 0.742 of commodity 380 (natural_resource)
  uses 0.724 of commodity 426 (labor)
  uses 0.695 of commodity 489 (labor)
consumption columns 0 to 2 are commodities [0 1 2]
consumer 0 gets [0.03321064 0.04560059 0.04181476]
consumer 0 income: 5000.0
consumer 0 expenditure: 5000.0
indicative prices of 0 and 100: [696.82043073 706.12495518]
```

Worker council 0 makes 4.027 units of public good 100 from five inputs.

Consumer council 0 asks for 0.033 units of private good 0, and spends its whole
[entitlement](Glossary#entitlement) of 5000, what it may spend in the period.

The run started with every price at 700; after 12 rounds, private good 0 costs 696.8 and public
good 100 costs 706.1.

### The producing unit, line by line

| Line | Value | What happened |
|---|---|---|
| `kind = economy.commodity_extra["hahnel_kind"]` | 500 labels: `'private_good'` for commodities 0 to 99, `'public_good'` for 100 to 199, `'intermediate'` for 200 to 299, `'natural_resource'` for 300 to 399, `'labor'` for 400 to 499 | `kind[c]` is now the label of commodity `c` |
| `made = economy.output_commodity[0]` | `100` | Output entry 0, which is unit 0, makes commodity 100 |
| `kind[made]` | `'public_good'` | The label of commodity 100 |
| `plan.output[0]` | `4.02703759803499` | The plan's output for output entry 0. `:.3f` prints it as `4.027` |
| `plan.extra['effort'][0]` | `3.5483308887804648` | The effort unit 0 chose; [step 4](Tutorial-The-Difference-Report#step-4-valuation-and-extra) says what `effort` is |
| `window = economy.inputs_of(0)` | `slice(0, 5, None)` | `input_offsets[0]` is 0 and `input_offsets[1]` is 5, so unit 0 owns input entries 0 up to, but not including, 5 |
| `economy.input_commodity[window]` | `[281, 295, 380, 426, 489]` | The commodities of input entries 0 to 4 |
| `plan.input_use[window]` | `[0.665451, 0.6340481, 0.74229912, 0.72446785, 0.69545632]` | The plan's input use at the same five positions |

The `for` loop then runs five times, once per input entry. `zip` hands it one commodity and the
input use at the same position each time:

| Pass | `commodity` | `used` | `kind[commodity]` | Printed line |
|---|---|---|---|---|
| 1 | 281 | 0.665451 | `intermediate` | `uses 0.665 of commodity 281 (intermediate)` |
| 2 | 295 | 0.6340481 | `intermediate` | `uses 0.634 of commodity 295 (intermediate)` |
| 3 | 380 | 0.74229912 | `natural_resource` | `uses 0.742 of commodity 380 (natural_resource)` |
| 4 | 426 | 0.72446785 | `labor` | `uses 0.724 of commodity 426 (labor)` |
| 5 | 489 | 0.69545632 | `labor` | `uses 0.695 of commodity 489 (labor)` |

This is the practice section's alignment at work: position 3 of the window holds commodity 426 in
the economy and 0.724 in the plan, so unit 0 uses 0.724 of labour 426.

### The consumer unit, line by line

| Line | Value | What happened |
|---|---|---|
| `plan.consumption_commodity[:3]` | `[0 1 2]` | Columns 0, 1 and 2 of the consumption table are commodities 0, 1 and 2 |
| `plan.consumption[0, :3]` | `[0.03321064 0.04560059 0.04181476]` | Row 0, columns 0 to 2: what consumer unit 0 gets of commodities 0, 1 and 2 |
| `plan.valuation["income"][0]` | `5000.0` | Entry 0 of the income array, one entry per consumer unit |
| `plan.valuation["expenditure"][0]` | `5000.0` | Entry 0 of the expenditure array |
| `plan.valuation["indicative_price"][[0, 100]]` | `[696.82043073 706.12495518]` | Entries 0 and 100 of the price array, one entry per commodity |

The top-left corner of the consumption table, as in
[`consumption` and `consumption_commodity`](Tutorial-Reading-A-Plan#consumption-and-consumption_commodity-a-table-and-its-column-labels):

```text
                           column 0     column 1     column 2     ...  column 99
consumption_commodity      0            1            2            ...  99
consumer unit 0            0.03321064   0.04560059   0.04181476   ...
consumer unit 1            0.0305505    0.03266944   0.02678946   ...
...                        (30,000 rows in all)
```

Here column $`j`$ happens to be commodity $`j`$, because the private goods are commodities 0 to 99.
Always read the column's commodity from `consumption_commodity`, as the script does: in another
economy column 0 need not be commodity 0.

<details>
<summary>The Python in <code>one_unit.py</code>, one piece at a time</summary>

- **`slice(0, 5, None)`** is how Python writes "from 0 up to, but not including, 5".
  `economy.input_commodity[window]` means the same as `economy.input_commodity[0:5]`. The `None` is
  a step size you do not need.
- **`for commodity, used in zip(a, b):`** takes one entry of `a` and the entry of `b` at the same
  position, gives them the names `commodity` and `used`, and runs the indented line; then the next
  pair.
- **`[[0, 100]]`**: the outer brackets pick entries; the inner `[0, 100]` is the list of positions
  to pick.
- Arrays print without commas, as `[0 1 2]`; that is how numpy shows an array.

</details>

## Step 3: Totals per commodity

A plan stores quantities per unit. Four accessors, functions attached to the plan, add them up per
commodity. Each takes the economy the plan was made for, because the economy says which commodity
each entry belongs to:

| Accessor | Returns, one number per commodity |
|---|---|
| `plan.total_output(economy)` | Output, summed over the output entries that make the commodity |
| `plan.total_input_use(economy)` | Input use, summed over every unit that uses the commodity |
| `plan.total_consumption(economy)` | Consumption, summed over consumer units; 0 for commodities without a column |
| `plan.endowment_use(economy, resources)` | Input use of the commodities you list in `resources`; 0 for every other commodity |

The first three are the sums you worked by hand in
[Totals per commodity, worked by hand](Tutorial-Reading-A-Plan#totals-per-commodity-worked-by-hand). As a reminder, on the
small economy `total_input_use` added entries 1 and 3 for steel, $`20 + 2.5 = 22.5`$, because both
entries have commodity 1 in `input_commodity`.

`endowment_use` asks you which commodities are drawn from the endowment, because the economy does
not say. You answer with a [declaration](Glossary#declaration): an array of commodity numbers.

For dep1ex, the `hahnel` package turns the class labels into such arrays:

- `hahnel.private_goods`
- `hahnel.shared_goods`, the public goods
- `hahnel.intermediate_goods`
- `hahnel.natural_resources`
- `hahnel.labor`
- `hahnel.resources`, natural resources and labour together
- `hahnel.bads`

Create `totals.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

private = hahnel.private_goods(economy)
public = hahnel.shared_goods(economy)
labor = hahnel.labor(economy)

produced = plan.total_output(economy)
consumed = plan.total_consumption(economy)
drawn = plan.endowment_use(economy, hahnel.resources(economy))

print(f"private goods produced: {produced[private].sum():.1f}")
print(f"private goods consumed: {consumed[private].sum():.1f}")
print(f"public goods produced:  {produced[public].sum():.1f}")
print(f"public goods used:      {plan.shared_use[public].sum():.1f}")
print(f"labour used: {drawn[labor].sum():.1f} of {economy.endowment[labor].sum():.1f} available")
```

`produced[private]` picks the entries of `produced` for the private goods, and `.sum()` adds them.

Run it:

```sh
python totals.py
```

```text
private goods produced: 108891.6
private goods consumed: 105423.2
public goods produced:  107989.6
public goods used:      104537.3
labour used: 96539.3 of 100000.0 available
```

The plan produces a little more of each kind of good than the councils ask for, and uses 96.5% of
the labour available. That is what a run that stops at a 5% threshold looks like: close to
balance, not at it.

### `totals.py`, line by line

The first three lines after `plan = ...` make lists of commodity numbers:

| Line | Value | What happened |
|---|---|---|
| `private = hahnel.private_goods(economy)` | `array([0, 1, 2, ..., 97, 98, 99])`, 100 numbers | The commodities labelled `private_good` |
| `public = hahnel.shared_goods(economy)` | 100, 101, …, 199 | The commodities labelled `public_good` |
| `labor = hahnel.labor(economy)` | 400, 401, …, 499 | The commodities labelled `labor` |

The next three compute one number per commodity, 500 each:

| Line | Some of its values | What happened |
|---|---|---|
| `produced = plan.total_output(economy)` | `produced[0]` is 1112.53, `produced[100]` is 1095.19; commodities 300 to 499 are 0 | Output summed by commodity. Nothing makes a natural resource or labour |
| `consumed = plan.total_consumption(economy)` | `consumed[0]` is 1074.01; commodities 100 to 499 are 0 | The consumption table summed over its 30,000 rows, each column filed under its commodity. Only the private goods have a column |
| `drawn = plan.endowment_use(economy, hahnel.resources(economy))` | `drawn[426]` is 963.31; `drawn[281]` is 0 | `hahnel.resources(economy)` is commodities 300 to 499. `drawn` is the input use of those commodities and 0 for the rest, so commodity 281, an intermediate good, gets 0 even though units use 913.82 of it |

The five `print` lines add up parts of those arrays:

| Expression | Full value | Printed |
|---|---|---|
| `produced[private].sum()` | 108891.64477206804 | 108891.6 |
| `consumed[private].sum()` | 105423.2174135702 | 105423.2 |
| `produced[public].sum()` | 107989.61616662607 | 107989.6 |
| `plan.shared_use[public].sum()` | 104537.29389704952 | 104537.3 |
| `drawn[labor].sum()` | 96539.33492170252 | 96539.3 |
| `economy.endowment[labor].sum()` | 100000.0: 100 kinds of labour with 1000 each | 100000.0 |

The last line divides the two: $`96539.3 / 100000 = 0.965`$, that is 96.5%.

`produced[private]` uses an array of commodity numbers inside the square brackets. That picks
several entries at once: `produced[private]` is the 100 entries of `produced` at positions 0 to 99.

### Checking one total by hand

`total_output` hides the sum inside the library. This script does one of its sums in the open, the
way you did on the small economy, and compares.

It needs one new tool, a comparison applied to a whole array. On the small economy,
`economy.output_commodity == 0` compares each entry of `[0, 1]` with 0 and gives
`array([ True, False])`: one yes-or-no per output entry. Put such an array in square brackets and
it keeps the entries marked `True`: `plan.output[economy.output_commodity == 0]` is `array([100.])`,
the output of the entries that make grain. An array of `True` and `False` used this way is called a
boolean mask.

Create `one_total.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

# Output of commodity 100, summed by hand and by the accessor.
makes_100 = economy.output_commodity == 100
print("output entries that make commodity 100:", makes_100.sum())
print("the first three of them produce:", plan.output[makes_100][:3])
print(f"summed by hand:    {plan.output[makes_100].sum():.3f}")
print(f"total_output[100]: {plan.total_output(economy)[100]:.3f}")

# Input use of commodity 426, a kind of labour, the same two ways.
uses_426 = economy.input_commodity == 426
print("input entries that use commodity 426:", uses_426.sum())
print(f"summed by hand:       {plan.input_use[uses_426].sum():.3f}")
print(f"total_input_use[426]: {plan.total_input_use(economy)[426]:.3f}")
```

Run it:

```sh
python one_total.py
```

```text
output entries that make commodity 100: 100
the first three of them produce: [4.0270376  7.22616993 3.55053468]
summed by hand:    1095.187
total_output[100]: 1095.187
input entries that use commodity 426: 491
summed by hand:       963.310
total_input_use[426]: 963.310
```

| Line | Value | What happened |
|---|---|---|
| `makes_100 = economy.output_commodity == 100` | 30,000 values, starting `True, True, True` | `True` where an output entry makes commodity 100. The entries that do are 0 to 99 |
| `makes_100.sum()` | 100 | Adding up `True` and `False` counts the `True`s: 100 output entries make commodity 100 |
| `plan.output[makes_100][:3]` | `[4.0270376  7.22616993 3.55053468]` | The output of those entries, the first three. The first is unit 0's 4.027 from step 2 |
| `plan.output[makes_100].sum()` | 1095.187 | The sum over all 100 |
| `plan.total_output(economy)[100]` | 1095.187 | The accessor's total for commodity 100: the same |
| `uses_426 = economy.input_commodity == 426` | 164,742 values | `True` where an input entry uses commodity 426. The first three are entries 3, 402 and 1052; entry 3 is unit 0's input from step 2 |
| `uses_426.sum()` | 491 | 491 input entries use labour 426 |
| `plan.input_use[uses_426].sum()` | 963.310 | Their input use, summed |
| `plan.total_input_use(economy)[426]` | 963.310 | The accessor's total: the same |

<details>
<summary>Why the script prints three decimals</summary>

At full precision the two sums of commodity 100 are 1095.1868037725415 and 1095.1868037725417,
and the two sums of commodity 426 are 963.3095630966085 and 963.3095630966081. They differ in the
last digit because the library adds the same numbers in a different order, and a computer rounds
after each addition. [Step 6](Tutorial-The-Difference-Report#step-6-declare-the-price) says more about this rounding error. Three
decimals hide it.

</details>

## Key points

- The plan of dep1ex01 is a `StatedPlan` with all five physical fields: 30,000 outputs, 164,742
  input uses, and a consumption table of 30,000 rows and 100 columns.
- Each unit of dep1ex01 has one output entry, so `plan.output[i]` is unit $`i`$'s output.
  `economy.inputs_of(i)` is the stretch of input entries unit $`i`$ owns.
- `total_output`, `total_input_use` and `total_consumption` add the plan up per commodity;
  `endowment_use` needs your declaration of which commodities are drawn from the endowment.
- A comparison on a whole array gives a boolean mask, which picks the entries marked `True`.

## Exercises

1. Change `one_unit.py` so that it reads producing unit 1 instead of unit 0. Which commodity does
   unit 1 make, and how many inputs does it have?

<details>
<summary>Answer</summary>

Replace `0` by `1` in `output_commodity[0]`, `plan.output[0]` and `inputs_of(0)`. The producing-unit
lines then print:

```text
unit 1 makes commodity 100 (public_good): 7.226
  uses 1.570 of commodity 280 (intermediate)
  uses 1.621 of commodity 308 (natural_resource)
  uses 2.042 of commodity 417 (labor)
  uses 1.857 of commodity 423 (labor)
```

Unit 1 also makes commodity 100, and it has four inputs: the four input entries 5 to 8 of the
picture in [Step 1](#how-the-shapes-match-the-economy).

</details>

2. Without running anything: how many input entries does unit 3 own?

<details>
<summary>Answer</summary>

`plan_shapes.py` printed `input_offsets, first five:  [0, 5, 9, 14, 18]`. Unit 3 owns the entries
from `input_offsets[3]`, 14, up to, but not including, `input_offsets[4]`, 18: four entries. The
line `inputs of units 0 to 3: [5, 4, 5, 4]` says the same.

</details>

3. Change `one_total.py` to check the total output of commodity 0, a private good, with a mask.

<details>
<summary>Answer</summary>

```python
makes_0 = economy.output_commodity == 0
print("output entries that make commodity 0:", makes_0.sum())
print(f"summed by hand:  {plan.output[makes_0].sum():.3f}")
print(f"total_output[0]: {plan.total_output(economy)[0]:.3f}")
```

```text
output entries that make commodity 0: 100
summed by hand:  1112.530
total_output[0]: 1112.530
```

1112.53 is `produced[0]` in the table of [`totals.py`, line by line](#totalspy-line-by-line).

</details>

## Next

[Tutorial: The difference report](Tutorial-The-Difference-Report).
