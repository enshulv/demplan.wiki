# Tutorial: Reading a plan

This page explains what a plan holds and how its arrays line up with the economy. It works a plan
out by hand for the small economy of [How an economy is stored](Tutorial-How-An-Economy-Is-Stored),
adds up its totals on paper, and lets a script check the arithmetic.

The next two pages read the plan of dep1ex01 that the first run produced:
[Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan) goes through its fields, and
[The difference report](Tutorial-The-Difference-Report) reads the report of what it leaves over or
short.

**Before this page:** [Tutorial: How an economy is stored](Tutorial-How-An-Economy-Is-Stored).

## What you will learn

- Name the two layers of a plan and the five fields of its physical layer.
- Say which array or count of the economy each plan field lines up with.
- Add up a plan's output, input use and consumption per commodity by hand.
- Compute supply minus use for each commodity, and check it with a script.
- Say what `validate` catches, and the mistake it cannot catch.

| Section | Script you create |
|---|---|
| [The two layers of a plan](#the-two-layers-of-a-plan) | none |
| [Practice: a plan for two producing units](#practice-a-plan-for-two-producing-units) | `small_economy.py`, `small_plan.py`, `small_mistakes.py` |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back).

Each script below is complete: create it, save it in the `my-research` folder and run it with
`python <name>.py`. The three scripts on this page need no data file and finish at once.

As a reminder from [First run](Tutorial-First-Run#line-7-running-the-procedure):
`run(HahnelBook2021(), economy, seed=0)` runs the Hahnel procedure on the economy and returns a
result; `result.plan` is the plan it produced.

## The two layers of a plan

A [plan](Glossary#plan) has two layers:

- The **physical layer** says who makes, uses and gets how much of what. Every planning mechanism
  produces it, whatever it believes about economics. It has five fields: `output`, `input_use`,
  `consumption`, `consumption_commodity` and `shared_use`.
- The **extension layer** holds everything that depends on the mechanism. It has two named
  collections of arrays. `valuation` holds prices, labour values and other values the mechanism
  computed. `extra` holds physical quantities that the five fields have no place for.

A mechanism that computes labour times has no prices, and one that iterates on prices has no labour
times. That is why the values live in a named collection rather than in fixed fields.

Each field of the physical layer is an [array](Glossary#array): a numbered row of numbers, or a
table of them. Each array lines up with one array or one count of the economy the plan was made
for. The next section shows what "lines up" means on an economy small enough to check by hand.

## Practice: a plan for two producing units

dep1ex01 has 30,000 producing units, too many to look at one by one. This section uses an economy
with two producing units instead. You work out a plan for it on paper, add up its totals by hand,
and then let a script check your arithmetic.

It is the economy of [How an economy is stored](Tutorial-How-An-Economy-Is-Stored), given here
ready-made. [Building your own economy](Tutorial-Building-Your-Own-Economy) shows how to type in
economies of your own.

### The small economy on paper

As a reminder, the economy of [How an economy is stored](Tutorial-How-An-Economy-Is-Stored#the-economy-on-paper) has three
commodities, 0 grain, 1 steel and 2 labour, and only labour has an endowment, 1,000 hours. Producing
unit 0, the farm, makes grain from 0.1 grain, 0.2 steel and 0.5 labour per tonne; unit 1, the
steelworks, makes steel from 0.1 steel and 0.8 labour per tonne. The consumer units are 0 north and
1 south.

### How the economy stores inputs and outputs

A plan's arrays line up with the way the economy stores what each unit uses and makes. As a
reminder from [How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored): each input
of a unit is one input entry; `input_commodity` and `input_coefficient` hold one number per input
entry; and unit $`i`$ owns the entries from `input_offsets[i]` up to, but not including,
`input_offsets[i + 1]`. Here the farm owns input entries 0, 1 and 2 and the steelworks 3 and 4.
Outputs are stored the same way, and each unit here has one output entry: output entry 0 is the
farm's grain, output entry 1 the steelworks' steel.

### `output`: one number per output entry

Say the plan has the farm make 100 tonnes of grain and the steelworks 25 tonnes of steel.
`plan.output` holds one number per output entry, in the order of the output entries:

```text
output entry        0       1
output_commodity    0       1       ← the economy: which commodity
output              100.0   25.0    ← the plan: how much
```

Read the two arrays at the same position: position 0 says "output entry 0 makes grain, and makes
100.0 of it". The plan never says which commodity a number is; the economy says it, at the same
position.

### `input_use`: one number per input entry

`plan.input_use` holds one number per input entry: how much of that input the unit uses. It lines
up with `input_commodity`, position by position.

For this example the numbers follow the rule of the table above, input used equals coefficient
times output:

| Input entry | Unit, its output | Coefficient | Input used |
|---|---|---|---|
| 0 | farm, 100 | 0.1 | $`0.1 \times 100 = 10`$ |
| 1 | farm, 100 | 0.2 | $`0.2 \times 100 = 20`$ |
| 2 | farm, 100 | 0.5 | $`0.5 \times 100 = 50`$ |
| 3 | steelworks, 25 | 0.1 | $`0.1 \times 25 = 2.5`$ |
| 4 | steelworks, 25 | 0.8 | $`0.8 \times 25 = 20`$ |

This rule is how the numbers were chosen for this example. A plan stores whatever input use the
mechanism decided; other technologies decide it differently.

Laid next to the economy's arrays:

```text
input entry         0      1      2      3      4
input_commodity     0      1      2      1      2       ← the economy: which commodity
input_use           10.0   20.0   50.0   2.5    20.0    ← the plan: how much
                    └──── unit 0 ─────┘  └ unit 1 ─┘
input_offsets       0                    3             5
```

`input_use` is in the order of the input entries, not of the commodities. Steel appears twice, at
entries 1 and 3, because two units use it. To find which unit used a number, use the offsets: entry
3 lies between offsets 3 and 5, so it belongs to the steelworks.

### `consumption` and `consumption_commodity`: a table and its column labels

Say north gets 50 tonnes of grain and south 40, and neither gets steel or labour.

`plan.consumption` is a table with one row per consumer unit and one column per commodity that the
consumer units receive one by one. `plan.consumption_commodity` labels the columns: it says which
commodity each column is.

```text
                           column 0
consumption_commodity      0          ← column 0 is grain
consumer unit 0 (north)    50.0
consumer unit 1 (south)    40.0
```

Here the table has 2 rows and 1 column, and `consumption_commodity` is `[0]`. The table has no
column for steel or labour, because no consumer unit receives them. A column exists only for the
commodities listed in `consumption_commodity`.

### `shared_use`: one number per commodity

Say the two consumer units also share a bridge that uses 2.5 tonnes of steel. Neither unit owns it,
and one using it does not stop the other. That is [shared use](Glossary#shared-use): a quantity the
consumer units use in common, attributed to none of them.

`plan.shared_use` has one number per commodity, at the position of the commodity's number:

```text
commodity           0 grain   1 steel   2 labour
shared_use          0.0       2.5       0.0
```

### The four arrays side by side

| Plan field | Lines up with | Length here | Length on dep1ex01 |
|---|---|---|---|
| `output` | the output entries: `economy.output_commodity` | 2 | 30,000 |
| `input_use` | the input entries: `economy.input_commodity` | 5 | 164,742 |
| `consumption` | rows: the consumer units; columns: `consumption_commodity` | 2 rows, 1 column | 30,000 rows, 100 columns |
| `shared_use` | the commodities: `economy.commodity_id` | 3 | 500 |

### Totals per commodity, worked by hand

A plan stores quantities per entry and per consumer unit. To compare supply with use you need one
number per commodity. Three sums give it.

**Total output of a commodity** adds the output of every output entry that makes it:

```math
\text{total output}_c = \sum_{e \,:\, \text{output\_commodity}_e = c} \text{output}_e
```

Read the sum as "over every output entry $`e`$ whose commodity is $`c`$".

| Commodity $`c`$ | Output entries that make it | Total output |
|---|---|---|
| 0 grain | entry 0 | 100 |
| 1 steel | entry 1 | 25 |
| 2 labour | none | 0 |

**Total input use of a commodity** does the same over the input entries:

```math
\text{total input use}_c = \sum_{i \,:\, \text{input\_commodity}_i = c} \text{input\_use}_i
```

| Commodity $`c`$ | Input entries that use it | Total input use |
|---|---|---|
| 0 grain | entry 0 | 10 |
| 1 steel | entries 1 and 3 | $`20 + 2.5 = 22.5`$ |
| 2 labour | entries 2 and 4 | $`50 + 20 = 70`$ |

**Total consumption of a commodity** first adds each column of the consumption table over the
consumer units, then files each column total under the commodity that `consumption_commodity` names
for it:

- column 0: $`50 + 40 = 90`$, filed under commodity 0, grain;
- steel and labour have no column, so their total consumption is 0.

The result is 90 for grain, 0 for steel and 0 for labour.

### Supply minus use, worked by hand

With the totals, the material balance of each commodity takes two more sums:

```math
\begin{aligned}
\text{supply}_c &= \text{total output}_c + \text{endowment}_c
\\ \text{use}_c &= \text{total input use}_c + \text{total consumption}_c + \text{shared use}_c
\end{aligned}
```

| Commodity | Total output | Endowment | Supply | Input use | Consumption | Shared use | Use | Supply minus use |
|---|---|---|---|---|---|---|---|---|
| 0 grain | 100 | 0 | 100 | 10 | 90 | 0 | 100 | 0 |
| 1 steel | 25 | 0 | 25 | 22.5 | 0 | 2.5 | 25 | 0 |
| 2 labour | 0 | 1000 | 1000 | 70 | 0 | 0 | 70 | 930 |

The plan uses every tonne of grain and steel it makes, and 70 of the 1,000 hours of labour.

### Checking the hand calculation with a script

Two scripts check the arithmetic. The first builds the economy, the second builds the plan and
prints the totals.

Save this as `small_economy.py`. It types in the arrays of
[How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored):

```python
import numpy as np
from demplan import LEONTIEF, Economy

economy = Economy(
    period=0,
    # Commodities: 0 grain, 1 steel, 2 labour. Only labour has an endowment.
    commodity_id=np.array([0, 1, 2], dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0]),
    # Producing units: 0 the farm, 1 the steelworks.
    unit_id=np.array([0, 1], dtype=np.int64),
    technology_kind=[LEONTIEF, LEONTIEF],
    technology_scale=np.array([1.0, 1.0]),
    # The farm's inputs are entries 0 to 2, the steelworks' are entries 3 and 4.
    input_offsets=np.array([0, 3, 5], dtype=np.int64),
    input_commodity=np.array([0, 1, 2, 1, 2], dtype=np.int64),
    input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.8]),
    # Each unit has one output entry: the farm makes grain, the steelworks steel.
    output_offsets=np.array([0, 1, 2], dtype=np.int64),
    output_commodity=np.array([0, 1], dtype=np.int64),
    output_coefficient=np.array([1.0, 1.0]),
    # Consumer units: 0 north, 1 south.
    consumer_id=np.array([0, 1], dtype=np.int64),
)
```

This file only builds the economy and prints nothing. You do not need to understand every line
yet: [Building your own economy](Tutorial-Building-Your-Own-Economy) explains each field. What
matters here:

- `np.array([0, 1, 2, 1, 2], dtype=np.int64)` makes an array of whole numbers, as in
  [Step 2](Tutorial-How-An-Economy-Is-Stored#step-2-two-columns-become-two-arrays) of *How an economy is stored*.
  `import numpy as np` is the line of [`same_seed.py`](Tutorial-Rounds-And-Settings#step-4-change-the-seed)
  that makes numpy available as `np`.
- The lines `input_offsets=...`, `input_commodity=...` and `input_coefficient=...` are the three
  rows of the input picture in [Step 3](Tutorial-How-An-Economy-Is-Stored#step-3-the-offsets-mark-where-each-block-starts) of that
  page. The `output_...` lines are its output arrays.
- Lines that start with `#` are comments. Python skips them.

Save this as `small_plan.py`:

```python
import numpy as np
from demplan import Plan, plan_differences
from small_economy import economy

# A plan written by hand. Each array lines up with an array of the economy.
plan = Plan(
    output=np.array([100.0, 25.0]),                       # one per output entry
    input_use=np.array([10.0, 20.0, 50.0, 2.5, 20.0]),    # one per input entry
    consumption=np.array([[50.0], [40.0]]),               # one row per consumer unit
    consumption_commodity=np.array([0], dtype=np.int64),  # column 0 is grain
    shared_use=np.array([0.0, 2.5, 0.0]),                 # one per commodity
)
plan.validate(economy)

print("total_output:     ", plan.total_output(economy).tolist())
print("total_input_use:  ", plan.total_input_use(economy).tolist())
print("total_consumption:", plan.total_consumption(economy).tolist())
print("shared_use:       ", plan.shared_use.tolist())

balance = plan_differences(economy, plan).material_balance
print("supply:           ", balance.supply.tolist())
print("use:              ", balance.use.tolist())
print("supply minus use: ", balance.difference.tolist())
```

Run it:

```sh
python small_plan.py
```

```text
total_output:      [100.0, 25.0, 0.0]
total_input_use:   [10.0, 22.5, 70.0]
total_consumption: [90.0, 0.0, 0.0]
shared_use:        [0.0, 2.5, 0.0]
supply:            [100.0, 25.0, 1000.0]
use:               [100.0, 25.0, 70.0]
supply minus use:  [0.0, 0.0, 930.0]
```

Each line is one row of numbers per commodity, in the order grain, steel, labour. Compare them with
the two hand-worked tables above: they are the same.

What each part of `small_plan.py` does:

| Line | Value | What happened |
|---|---|---|
| `from small_economy import economy` | the `Economy` of `small_economy.py` | Runs `small_economy.py` and takes its variable `economy`. `small_economy` is the file name without `.py`; this works because both files are in `my-research` |
| `output=np.array([100.0, 25.0])` | `array([100.,  25.])`, shape `(2,)` | The output of output entries 0 and 1 |
| `input_use=np.array([10.0, 20.0, 50.0, 2.5, 20.0])` | 5 numbers | The input use of input entries 0 to 4 |
| `consumption=np.array([[50.0], [40.0]])` | `array([[50.], [40.]])`, shape `(2, 1)` | A table of 2 rows and 1 column. Each inner pair of brackets is one row |
| `consumption_commodity=np.array([0], dtype=np.int64)` | `array([0])` | Column 0 is commodity 0, grain |
| `shared_use=np.array([0.0, 2.5, 0.0])` | 3 numbers | One per commodity |
| `plan = Plan(...)` | a `Plan` | The five fields put together into one plan |
| `plan.validate(economy)` | nothing printed | Checks the plan against the economy, among other things that each array has the length the economy asks for. It stops the script with an error if a check fails |
| `plan.total_output(economy)` | `[100.0, 25.0, 0.0]` | The first hand-worked sum |
| `plan.total_input_use(economy)` | `[10.0, 22.5, 70.0]` | The second |
| `plan.total_consumption(economy)` | `[90.0, 0.0, 0.0]` | The column total 90 filed under grain |
| `plan_differences(economy, plan).material_balance` | supply, use and supply minus use, one number per commodity each | The supply-minus-use table. [Step 5](Tutorial-The-Difference-Report#step-5-the-difference-report) reads this report on dep1ex01 |

`total_output` and the other totals need the economy as their argument because the plan alone
does not know which commodity each entry is. The economy's `output_commodity` and `input_commodity`
say it.

<details>
<summary>The Python in <code>small_plan.py</code>, one piece at a time</summary>

- **`Plan(output=..., input_use=..., ...)`** passes each field by name, as `seed=0` did in
  [`first_run.py`](Tutorial-First-Run#step-2-run-a-planning-procedure): the name before each `=` is
  the field, the value after it is the array for that field.
- **`[[50.0], [40.0]]`** is a list of two lists. numpy reads each inner list as one row of a table.
  `[[50.0, 0.0], [40.0, 0.0]]` would be a table of 2 rows and 2 columns.
- **`.shape`** is the size of an array: `(2,)` means 2 numbers in a row, `(2, 1)` means 2 rows and
  1 column.
- **`.tolist()`** turns a numpy array into an ordinary Python list, which prints with commas:
  `[100.0, 25.0, 0.0]` instead of `[100.  25.   0.]`.
- **`plan.total_output(economy)`** calls a function attached to the plan, called a
  [method](Glossary#method). The plan is what it works on; `economy` is the extra information it
  needs.

</details>

<details>
<summary>How the library adds up the totals: <code>np.bincount</code></summary>

`total_output` and `total_input_use` are each one call to numpy's `np.bincount`. For input use:

```text
np.bincount(economy.input_commodity, weights=plan.input_use, minlength=economy.n_commodities)
```

`np.bincount` walks along `input_commodity` and `input_use` together. At each position it adds the
`input_use` number to a running total kept for the commodity at that position. `minlength` makes
the result one number per commodity even when some commodity is never used, like labour in
`total_output` here.

`total_consumption` first adds each column over the consumer units, then does the same with
`consumption_commodity` in place of `input_commodity`.

</details>

### What `validate` catches, and what it cannot

`plan.validate(economy)` checks, among other things, the length of every array. It cannot check that each number sits at
the right position, because a number carries no label: its meaning comes only from its position.

The script below makes each mistake once. The first plan has one output for two output entries. The
second has the right five input-use numbers, typed in a mixed order: farm grain, farm steel,
steelworks steel, farm labour, steelworks labour. Save it as `small_mistakes.py`:

```python
import numpy as np
from demplan import Plan, SchemaError, plan_differences
from small_economy import economy

# Mistake 1: one output for two output entries.
short = Plan(
    output=np.array([100.0]),
    input_use=np.array([10.0, 20.0, 50.0, 2.5, 20.0]),
    consumption=np.array([[50.0], [40.0]]),
    consumption_commodity=np.array([0], dtype=np.int64),
    shared_use=np.array([0.0, 2.5, 0.0]),
)
try:
    short.validate(economy)
except SchemaError as error:
    print("SchemaError:", error)

# Mistake 2: the right five numbers, typed in the order farm grain, farm steel,
# steelworks steel, farm labour, steelworks labour.
mixed = Plan(
    output=np.array([100.0, 25.0]),
    input_use=np.array([10.0, 20.0, 2.5, 50.0, 20.0]),
    consumption=np.array([[50.0], [40.0]]),
    consumption_commodity=np.array([0], dtype=np.int64),
    shared_use=np.array([0.0, 2.5, 0.0]),
)
mixed.validate(economy)
print("total_input_use:  ", mixed.total_input_use(economy).tolist())
print("supply minus use: ", plan_differences(economy, mixed).material_balance.difference.tolist())
```

Run it:

```sh
python small_mistakes.py
```

```text
SchemaError: Plan.output has 1 entry but the economy has 2 output entries
total_input_use:   [10.0, 70.0, 22.5]
supply minus use:  [0.0, -47.5, 977.5]
```

The first line is mistake 1. `validate` counted one number in `output` and two output entries in
the economy, and said so. `try:` and `except SchemaError as error:` catch that error, so the script
prints the message and goes on instead of stopping.

The next two lines are mistake 2. `validate` raised nothing, because the lengths are right. But the
numbers now line up with the wrong commodities:

```text
input entry         0      1      2      3      4
input_commodity     0      1      2      1      2
input_use           10.0   20.0   2.5    50.0   20.0
                                  ↑      ↑
                    2.5 is now read as labour, 50.0 as steel
```

Steel now adds $`20 + 50 = 70`$ and labour $`2.5 + 20 = 22.5`$. Supply minus use shows a shortage
of 47.5 tonnes of steel that the plan you meant does not have.

To avoid it, build `input_use` in the order of the economy's input entries, and add up a few totals
by hand, as above, before you trust a new plan.

## Key points

- A plan has a physical layer of five fields, `output`, `input_use`, `consumption`,
  `consumption_commodity` and `shared_use`, and an extension layer, `valuation` and `extra`.
- `output` has one number per output entry and `input_use` one per input entry, in the economy's
  order. The economy says which commodity each number is; the plan says how much.
- `consumption` is a table with one row per consumer unit; `consumption_commodity` names the
  commodity of each column.
- Supply is total output plus endowment; use is total input use plus total consumption plus shared
  use. Supply minus use is the material balance.
- `validate` checks the length of every array. It cannot check that a number sits at the right
  position.

## Exercises

1. Say the farm makes 200 tonnes of grain instead of 100, and its input use follows its
   coefficients. The steelworks, the consumption and the shared use stay as in `small_plan.py`.
   Work out `input_use` and supply minus use by hand, then check with the script.

<details>
<summary>Answer</summary>

The farm's three entries become $`0.1 \times 200 = 20`$, $`0.2 \times 200 = 40`$ and
$`0.5 \times 200 = 100`$, so `input_use` is `[20.0, 40.0, 100.0, 2.5, 20.0]`. Supply minus use:

- grain: $`200 - (20 + 90 + 0) = 90`$;
- steel: $`25 - (40 + 2.5 + 0 + 2.5) = -20`$, a shortage, because the steelworks still makes 25;
- labour: $`1000 - (100 + 20) = 880`$.

In `small_plan.py`, change `output` to `np.array([200.0, 25.0])` and `input_use` to
`np.array([20.0, 40.0, 100.0, 2.5, 20.0])`. It prints:

```text
total_output:      [200.0, 25.0, 0.0]
total_input_use:   [20.0, 42.5, 120.0]
total_consumption: [90.0, 0.0, 0.0]
shared_use:        [0.0, 2.5, 0.0]
supply:            [200.0, 25.0, 1000.0]
use:               [110.0, 45.0, 120.0]
supply minus use:  [90.0, -20.0, 880.0]
```

</details>

2. You leave out the last number of `input_use` in `small_plan.py`. Which line of the script
   stops, and what does it say?

<details>
<summary>Answer</summary>

`plan.validate(economy)` stops the script: `input_use` has one number per input entry, and the
economy has five. Caught with `try:` and `except SchemaError as error:`, as in `small_mistakes.py`,
the message reads:

```text
SchemaError: Plan.input_use has 4 entries but the economy has 5 unit inputs
```

</details>

## Next

[Tutorial: Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan).
