# Tutorial: Checking your mechanism

This page and the next two show the checks demplan can run on a mechanism's plans. This page reads
the three reports every run carries, on your own economy, and shows how to declare the price a
budget is reckoned in. [Bads and technology margins](Tutorial-Bads-And-Technology-Margins) declares
the commodities that are bads and checks a plan against a technology, and
[Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism) runs a procedure more than once
to see whether its plan depends on where it starts or on the unit of account, and whether the same
seed gives the same plan.

Each check starts with the question it answers and a small example worked out by hand. Then a
script lets the library do the same. As on the pages before, what earlier pages explained is
recalled in a sentence and linked.

**Before this page:** [Tutorial: Using the seed](Tutorial-Using-The-Seed).

## What you will learn

- Work out a material balance, a non-negativity check and a budget difference by hand, and read
  the same numbers from `plan_differences`.
- Call `plan_differences` on any plan you hold, not only on the one `run` returns.
- Declare with `price=` which valuation key holds the prices, and read the budget report.

| Section | What you do | You save |
|---|---|---|
| [A reminder: the economy and the plan](#a-reminder-the-economy-and-the-plan) | Recall the economy and the plan the first checks read | |
| [The three reports every run carries](#the-three-reports-every-run-carries) | Work out a material balance and a non-negativity check by hand, then read the three reports every run carries | `differences_own.py` |
| [Declaring the price](#declaring-the-price) | Work out a budget by hand, then declare which valuation holds your prices | `budget_by_hand.py`, `budget_hahnel.py` |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back).

The scripts here import `my_economy.py` and `quantity_iteration.py`, and `budget_hahnel.py` reads
`dep1ex01.clj.gz`. All three must be in the `my-research` folder.

- `my_economy.py` is the file you saved in
  [Typing it in](Tutorial-Building-Your-Own-Economy#typing-it-in).
- `quantity_iteration.py` is the file you saved in
  [An iterative procedure](Tutorial-An-Iterative-Procedure#an-iterative-procedure).
- `dep1ex01.clj.gz` is the data file you downloaded in
  [Step 1 of the first run](Tutorial-First-Run#step-1-download-the-data-file).

Each script below goes into that folder; run it with `python <name>.py`.

> [!NOTE]
> Every check on this page and the next two states numbers. None of them says "pass" or "fail",
> and none carries a tolerance: which gap is small enough is your statement, made in your paper. See the
> [glossary](Glossary) entries [difference](Glossary#difference) and
> [N/A reason](Glossary#na-reason).

## A reminder: the economy and the plan

The first checks on this page read one plan: the plan `QuantityIteration` makes for the economy of
`my_economy.py`. As a reminder, that economy is:

- Commodities: 0 grain, 1 steel, 2 labour. The [endowment](Glossary#endowment) is 1,000 hours of
  labour and nothing else.
- Producing unit 0, the farm, uses 0.1 grain, 0.2 steel and 0.5 labour for each tonne of grain.
- Producing unit 1, the steelworks, uses 0.1 steel and 0.8 labour for each tonne of steel.
- Consumer unit 0, north, requests 60 grain and 5 steel; consumer unit 1, south, requests 40 grain
  and 5 steel.

`QuantityIteration` raises output round by round until it covers the requests plus what production
itself uses. After 14 rounds it returns this plan:

| Field of the plan | One entry per | Value, rounded to 2 decimals |
|---|---|---|
| `output` | output entry: the farm's grain, the steelworks' steel | `[111.11, 35.80]` |
| `input_use` | input entry | `[11.11, 22.22, 55.56, 3.58, 28.64]` |
| `consumption` | consumer unit (row) and requested commodity (column) | `[[60, 5], [40, 5]]` |
| `consumption_commodity` | column of `consumption` | `[0, 1]`: grain, steel |
| `shared_use` | commodity | `[0, 0, 0]` |

Each input entry's use is its coefficient times the output of the unit that owns it. Unit 0 is the
farm, unit 1 the steelworks:

```text
input entry      0        1        2        3        4
unit             0        0        0        1        1
commodity        grain    steel    labour   steel    labour
coefficient      0.1      0.2      0.5      0.1      0.8
unit's output    111.11   111.11   111.11   35.80    35.80
input_use        11.11    22.22    55.56    3.58     28.64
```

For example, the farm's steel is $`0.2 \times 111.11 = 22.22`$ tonnes, and the steelworks' labour
is $`0.8 \times 35.80 = 28.64`$ hours. [Tutorial: Reading a plan](Tutorial-Reading-A-Plan) explains
every field of a plan.

## The three reports every run carries

`run` hands each plan to `plan_differences` and attaches the result as `result.differences`.
[Step 5: The difference report](Tutorial-The-Difference-Report#step-5-the-difference-report) read
its three parts on dep1ex01: `material_balance` per commodity, `budget` per consumer unit and
`non_negativity` per field of the plan.

You can also call `plan_differences(economy, plan)` yourself on any plan: one from `run`, one
from the reference solution, or one read from someone else's output. The next three subsections
work out each report by hand on your own economy. Then `differences_own.py` lets the library
compute all three.

### Material balance: does the plan use more than there is?

As a reminder from
[Supply minus use, worked by hand](Tutorial-Reading-A-Plan#supply-minus-use-worked-by-hand), the
[material balance](Glossary#material-balance) is, for each commodity, supply minus use: supply is
output plus endowment, use is input use plus consumption plus shared use. A negative difference is
a shortfall: the plan uses more than it supplies. A positive difference is left over.

**A plan with a shortfall.** In [A first procedure](Tutorial-Writing-Your-Own-Procedure#a-first-procedure),
`first_procedure.py` made exactly what the consumer units requested: 100 grain and 10 steel. Here
is its balance, worked out commodity by commodity:

| Commodity | Supply | Input use | Consumption | Use | Difference |
|---|---|---|---|---|---|
| grain | output 100, endowment 0: 100 | farm $`0.1 \times 100 = 10`$ | $`60 + 40 = 100`$ | 110 | $`100 - 110 = -10`$ |
| steel | output 10, endowment 0: 10 | farm $`0.2 \times 100 = 20`$, steelworks $`0.1 \times 10 = 1`$: 21 | $`5 + 5 = 10`$ | 31 | $`10 - 31 = -21`$ |
| labour | output 0, endowment 1000: 1000 | farm $`0.5 \times 100 = 50`$, steelworks $`0.8 \times 10 = 8`$: 58 | 0 | 58 | $`1000 - 58 = 942`$ |

These are the numbers that page printed, `[-10.0, -21.0, 942.0]`: the plan is 10 grain and 21
steel short, because the farm and the steelworks use grain and steel nobody made for them.

**The plan of `QuantityIteration`.** The same sums for the plan in the reminder table:

| Commodity | Supply | Input use | Consumption | Use | Difference |
|---|---|---|---|---|---|
| grain | 111.11 | farm 11.11 | 100 | 111.11 | 0 |
| steel | 35.80 | farm 22.22, steelworks 3.58: 25.80 | 10 | 35.80 | 0 |
| labour | 1000 | farm 55.56, steelworks 28.64: 84.20 | 0 | 84.20 | 915.80 |

Grain and steel balance, and 915.80 hours of labour are left unused. `differences_own.py` below
prints these numbers.

### Non-negativity: is any quantity below zero?

The [non-negativity check](Glossary#non-negativity-check) asks whether the plan contains a
negative quantity or a negative price. For each field it reports the smallest value and how many
values are below zero. For a small example, take the four values `[3.0, -1.5, 0.0, -0.2]`:

| Value | Below zero? |
|---|---|
| 3.0 | no |
| −1.5 | yes |
| 0.0 | no: zero is not negative |
| −0.2 | yes |

The smallest value is −1.5, and 2 values are negative.

For the plan of `QuantityIteration`, the smallest value of each field is:

- `output`: 35.80, the steelworks' steel;
- `input_use`: 3.58, the steelworks' steel;
- `consumption`: 5, the steel each consumer unit requests;
- `shared_use`: 0.

So no field has a negative value.

### Budget: does each consumer unit spend what it earns?

The [budget difference](Glossary#budget-difference) answers: does each consumer unit spend exactly
its income? It is income minus expenditure, one number per consumer unit.

It needs three things the mechanism files in the plan: a price per commodity, an income per
consumer unit and an expenditure per consumer unit. `QuantityIteration` computes no prices, so for
its plan there is nothing to compute; the report says so. [Declaring the price](#declaring-the-price)
works out a budget by hand for a plan that has prices.

### Running the three reports

`differences_own.py` runs `QuantityIteration` on your economy and prints the parts of each of the
three reports. Save this as `differences_own.py`:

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

The first three lines are the material balance you worked out by hand. The next subsection goes
through the script line by line.

### Reading `differences_own.py` line by line

**The imports** bring `plan_differences`, which computes the three reports, `run`, the `economy`
of `my_economy.py` and the class `QuantityIteration`, as in the scripts of
[An iterative procedure](Tutorial-An-Iterative-Procedure#running-it).

**The plan and its report.**

```python
procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))
plan = run(procedure, economy, seed=0).plan
report = plan_differences(economy, plan)
```

| Line | Value | What happened |
|---|---|---|
| `procedure = QuantityIteration(...)` | `QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1), tolerance=1e-09, max_rounds=1000, random_start=False)` | The procedure is built with two settings: north requests 60 grain and 5 steel, south 40 grain and 5 steel; `goods=(0, 1)` says the two columns are commodities 0 and 1. The other three settings keep their defaults. |
| `run(procedure, economy, seed=0)` | a `RunResult` | The procedure ran for 14 rounds. The result holds the plan, a summary of the run and the run's own difference report. |
| `.plan` | a `Plan` | The plan in the reminder table: output `[111.11, 35.80]`. |
| `report = plan_differences(economy, plan)` | a `PlanDifferences` | The three reports, under the names `material_balance`, `budget` and `non_negativity`. |

`run` has already attached the same report as `result.differences`. This script calls
`plan_differences` itself to show that it works on any plan you hold.

**The material balance.**

```python
balance = report.material_balance
print("supply:", balance.supply.round(2).tolist())
print("use:", balance.use.round(2).tolist())
print("difference:", balance.difference.round(2).tolist())
```

`balance` holds every part of the sums you did by hand, one array entry per commodity (grain,
steel, labour). The script prints three of them; here are all of them:

| Field of `balance` | Value | What it is |
|---|---|---|
| `total_output` | `[111.11, 35.80, 0.0]` | Output per commodity: grain from the farm, steel from the steelworks, no unit makes labour |
| `endowment` | `[0.0, 0.0, 1000.0]` | The economy's endowment |
| `supply` | `[111.11, 35.80, 1000.0]` | `total_output` plus `endowment` |
| `total_input_use` | `[11.11, 25.80, 84.20]` | Input use per commodity, summed over the units |
| `total_consumption` | `[100.0, 10.0, 0.0]` | Consumption per commodity, summed over the consumer units |
| `shared_use` | `[0.0, 0.0, 0.0]` | The plan's shared use |
| `use` | `[111.11, 35.80, 84.20]` | `total_input_use` plus `total_consumption` plus `shared_use` |
| `difference` | $`[-9.9 \times 10^{-13},\ -2.8 \times 10^{-11},\ 915.80]`$ | `supply` minus `use` |
| `why_not_computed` | `None` | Nothing stopped the calculation |

`.round(2).tolist()` rounds each entry to 2 decimals and prints the array as a list, as in
[`small_reference.py`](Tutorial-Comparing-With-The-Reference-Solution#reading-small_referencepy-line-by-line).
After rounding, the two tiny differences print as `-0.0`.

**The budget.**

```python
print("budget:", report.budget.why_not_computed)
```

The plan carries no price, income or expenditure, so every number of the budget report is `None`:
`price_key` (no `price=` was passed), `income`, `expenditure`, `difference` and
`priced_consumption`. `why_not_computed` holds the sentence on the fourth line of the output.

**Non-negativity.**

```python
check = report.non_negativity
print("smallest value:", dict(check.minimum))
print("negative entries:", dict(check.negative_count))
print("not checked:", dict(check.not_checked))
```

`check` has three fields, each a lookup from a field name to a value:

| Field of `check` | Value | What it holds |
|---|---|---|
| `minimum` | `{'output': 35.80…, 'input_use': 3.58…, 'consumption': 5.0, 'shared_use': 0.0}` | The smallest value of each field, as worked out above |
| `negative_count` | `{'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0}` | How many values of each field are below zero |
| `not_checked` | `{}` | Fields that were not checked, with the reason; empty here |

The report keeps these lookups read-only. `dict(...)` copies each into an ordinary dictionary, as
in [`differences.py`](Tutorial-The-Difference-Report#step-5-the-difference-report); `{}` is an
empty one.

### Reading the output

**Material balance.** Grain and steel balance; 915.8 hours of labour are unused.

The `-0.0` for grain and steel are the two tiny differences in the table above,
$`-9.9 \times 10^{-13}`$ and $`-2.8 \times 10^{-11}`$, rounded to 2 decimals. `QuantityIteration`
stops once the change per round is below its tolerance, so a tiny shortfall remains.

**Budget.** `QuantityIteration` computes no prices, so there is no budget to form. As
[Every reason a number is not computed](Tutorial-The-Difference-Report#every-reason-a-number-is-not-computed)
lists, the number is `None`, never 0 or NaN, and `why_not_computed` names the missing inputs. Here
it names three: no declared price, no `valuation['income']`, no `valuation['expenditure']`.

A mechanism without prices has no budget difference, and your results table should say so
rather than show a zero.

**Non-negativity.** No quantity is negative. `not_checked` would list any field the plan
declares absent, and any valuation key the library does not know.

## Declaring the price

As in [Step 6: Declare the price](Tutorial-The-Difference-Report#step-6-declare-the-price), the
budget difference is computed only when you name, with `price=`, the key your prices are filed
under.

A plan can carry several price vectors in its [valuation](Glossary#valuation) bag.
`HahnelBook2021` files two:

- `indicative_price`, the price the round's proposals were made at;
- `next_indicative_price`, the price the rule returned for the round after.

Which one a budget is reckoned in is your statement. The budget also needs the keys `income` and
`expenditure`, one number per consumer unit.

The valuation bag is a dictionary of named arrays that travels with the plan. The mechanism decides
what it puts there; the library reads a key only when you name it.

### A budget by hand

Take the plan of `QuantityIteration` again, and make up three things a priced mechanism would file:

- a price per commodity: grain 2, steel 10, labour 1;
- an income per consumer unit: north 180, south 130;
- an expenditure per consumer unit: north 170, south 130.

The budget difference is income minus expenditure:

| Consumer unit | Income | Expenditure | Income minus expenditure |
|---|---|---|---|
| 0 north | 180 | 170 | $`180 - 170 = 10`$ |
| 1 south | 130 | 130 | $`130 - 130 = 0`$ |

North leaves 10 unspent; south spends its whole income.

The library takes income and expenditure as the mechanism filed them. It does not compute
expenditure from the plan, because a mechanism can let a consumer unit spend on things outside its
consumption row. It reports the consumption row valued at the price separately, as
`priced_consumption`, so you can compare the two:

| Consumer unit | Consumption | Valued at grain 2, steel 10 |
|---|---|---|
| 0 north | 60 grain, 5 steel | $`60 \times 2 + 5 \times 10 = 170`$ |
| 1 south | 40 grain, 5 steel | $`40 \times 2 + 5 \times 10 = 130`$ |

Here both match the expenditure, so neither unit spent anything outside its consumption row.

The script below files the made-up numbers in the plan and lets the library compute the same
report. Save this as `budget_by_hand.py`:

```python
import dataclasses

import numpy as np
from demplan import INDICATIVE_PRICE, plan_differences, run
from my_economy import economy
from quantity_iteration import QuantityIteration

plan = run(QuantityIteration(((60.0, 5.0), (40.0, 5.0)), goods=(0, 1)), economy, seed=0).plan

# Made-up numbers: a price per commodity, and each consumer unit's income and spending.
priced = dataclasses.replace(plan, valuation={
    INDICATIVE_PRICE: np.array([2.0, 10.0, 1.0]),
    "income": np.array([180.0, 130.0]),
    "expenditure": np.array([170.0, 130.0]),
})

budget = plan_differences(economy, priced, price=INDICATIVE_PRICE).budget
print("income:", budget.income.tolist())
print("expenditure:", budget.expenditure.tolist())
print("income minus expenditure:", budget.difference.tolist())
print("consumption at the price:", budget.priced_consumption.tolist())
```

```sh
python budget_by_hand.py
```

```text
income: [180.0, 130.0]
expenditure: [170.0, 130.0]
income minus expenditure: [10.0, 0.0]
consumption at the price: [170.0, 130.0]
```

Every number is one from the two tables above.

Line by line:

| Line | Value | What happened |
|---|---|---|
| `plan = run(QuantityIteration(((60.0, 5.0), (40.0, 5.0)), goods=(0, 1)), economy, seed=0).plan` | the plan of the reminder table | The same procedure as in `differences_own.py`. The requests are passed without writing `requests=`, because they are the procedure's first setting. |
| `priced = dataclasses.replace(plan, valuation={...})` | a copy of `plan` with a filled valuation bag | Every other field is copied from `plan`. |
| `INDICATIVE_PRICE: np.array([2.0, 10.0, 1.0])` | one price per commodity: grain, steel, labour | `INDICATIVE_PRICE` is the text `"indicative_price"` |
| `"income": np.array([180.0, 130.0])` | one income per consumer unit: north, south | |
| `"expenditure": np.array([170.0, 130.0])` | one expenditure per consumer unit | |
| `plan_differences(economy, priced, price=INDICATIVE_PRICE)` | a `PlanDifferences` | `price=` names the key the prices are under |
| `.budget` | the budget report | Its fields are in the table below |

| Field of `budget` | Value |
|---|---|
| `price_key` | `'indicative_price'` |
| `income` | `[180.0, 130.0]` |
| `expenditure` | `[170.0, 130.0]` |
| `difference` | `[10.0, 0.0]` |
| `priced_consumption` | `[170.0, 130.0]` |
| `why_not_computed` | `None`: all three inputs were there |

<details>
<summary>The Python in <code>budget_by_hand.py</code>, one piece at a time</summary>

- **`dataclasses.replace(plan, valuation={...})`** copies `plan` with a new valuation bag, as
  [`my_rule.py`](Tutorial-Your-Own-Evolution-Rule#step-5-the-same-rule-with-the-cross-period-report)
  copied an economy. A plan cannot be changed after it is built.
- **`{key: value, ...}`** written over several lines is still one dictionary. The lines end with
  commas, and the closing `}` and `)` end it.
- **`INDICATIVE_PRICE: ...`** uses the constant as a key; `"income": ...` uses text typed directly.
  Both keys are text.

</details>

### The budget of a dep1ex01 plan

The same report on the plan `HahnelBook2021` makes for dep1ex01, which has 30,000 consumer
councils. This plan carries the price, income and expenditure itself.
[Step 6](Tutorial-The-Difference-Report#step-6-declare-the-price) read its largest gap; this script
also prints the first three councils. Save this as `budget_hahnel.py`:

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

Line by line:

| Line | Value | What happened |
|---|---|---|
| `economy = load_dep1ex("dep1ex01.clj.gz")` | an `Economy` with 500 commodities, 30,000 producing units and 30,000 consumer units | `load_dep1ex` reads a [dep1ex](Glossary#dep1ex) file, as on the first-run page |
| `plan = run(HahnelBook2021(), economy, seed=0).plan` | a `Plan` | The [prefab](Glossary#prefab) `HahnelBook2021` ran with its default settings; the plan's valuation bag holds four keys: `expenditure`, `income`, `indicative_price`, `next_indicative_price` |
| `plan_differences(economy, plan, price=INDICATIVE_PRICE)` | a `PlanDifferences` | The price is declared, so the budget is computed |
| `budget = plan_differences(...).budget` | the budget report | `.budget` takes one of the three reports |
| `budget.price_key` | `'indicative_price'` | The key you declared, repeated in the report |
| `budget.income[:3]` | `[5000.0, 5000.0, 5000.0]` | `[:3]` takes entries 0, 1 and 2: the first three councils |
| `budget.expenditure[:3]` | `[5000.0, 5000.0, 5000.0]` | |
| `budget.difference[:3]` | $`[0.0,\ -9.1 \times 10^{-13},\ 0.0]`$ | Income minus expenditure of the first three councils; not printed by the script |
| `np.abs(budget.difference)` | 30,000 values, each at 0 or above | `np.abs` drops the sign of every entry |
| `.max()` | `2.7284841053187847e-12` | The largest gap over all 30,000 councils |
| `f"{...:.1e}"` | `'2.7e-12'` | The same number written with one decimal, in powers of ten |

`2.7e-12` means $`2.7 \times 10^{-12}`$: the largest gap is a rounding error in the twelfth
decimal place.

`INDICATIVE_PRICE` is the constant `"indicative_price"`. You can pass `price=` to `run` as well,
and every run's report then carries the budget.

`[:3]` is a slice, as in
[How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#step-3-the-offsets-mark-where-each-block-starts):
entries 0 up to, but not including, 3, the same as `[0:3]`. The format `:.1e` works as in
[`wiod_observed.py`](Tutorial-The-Observed-Plan#wiod_observedpy-line-by-line).

<details>
<summary>Why the key is a constant, and what a wrong <code>price=</code> does</summary>

The library exports one constant per registered key so that two researchers spell it the same
way.

A `price=` naming an array that is not one number per commodity raises `ValueError`.

A key the plan does not carry is not an error: the budget is `None`, and the reason names the
missing key.

</details>

## Key points

- `plan_differences(economy, plan)` computes the three reports for any plan you hold; `run`
  attaches the same reports as `result.differences`.
- A negative material balance is a shortfall. The plan of `QuantityIteration` balances grain and
  steel and leaves 915.80 hours of labour unused.
- A number the report cannot form is `None`, with the reason in `why_not_computed`. A mechanism
  without prices has no budget difference.
- The budget needs `price=` naming a valuation key, and `income` and `expenditure` filed by the
  mechanism.
- The library does not compute expenditure. It reports the consumption row valued at the price
  separately, as `priced_consumption`.

## Exercises

1. In `budget_by_hand.py`, price grain at 3 instead of 2. Work out each consumer unit's consumption
   at the price by hand, then run the script. Which lines of the output change?

<details>
<summary>Answer</summary>

North consumes 60 grain and 5 steel: $`60 \times 3 + 5 \times 10 = 230`$. South consumes 40 grain
and 5 steel: $`40 \times 3 + 5 \times 10 = 170`$. With `np.array([3.0, 10.0, 1.0])` as the price,
the script prints:

```text
income: [180.0, 130.0]
expenditure: [170.0, 130.0]
income minus expenditure: [10.0, 0.0]
consumption at the price: [230.0, 170.0]
```

Only the last line changes. Income and expenditure are the numbers the mechanism filed, and the
library takes them as they are, so income minus expenditure stays `[10.0, 0.0]`. The consumption
rows at the new price no longer match the filed expenditure.

</details>

2. In `differences_own.py`, let north request 70 tonnes of grain instead of 60. Before you run it:
   which of the three differences stays at zero, and which one moves?

<details>
<summary>Answer</summary>

`QuantityIteration` raises output until it covers the requests plus what production uses, so grain
and steel still balance. Making more grain and steel takes more labour, so the labour left over
shrinks. With `requests=((70.0, 5.0), (40.0, 5.0))` the script prints:

```text
supply: [122.22, 38.27, 1000.0]
use: [122.22, 38.27, 91.73]
difference: [-0.0, -0.0, 908.27]
budget: the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries no valuation key); no valuation['income']; no valuation['expenditure']
smallest value: {'output': 38.271604938237004, 'input_use': 3.8271604938237007, 'consumption': 5.0, 'shared_use': 0.0}
negative entries: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0}
not checked: {}
```

Labour use is $`0.5 \times 122.22 + 0.8 \times 38.27 = 91.73`$ hours, so 908.27 of the 1,000 are
left, 7.53 fewer than before.

</details>

## Next

[Tutorial: Bads and technology margins](Tutorial-Bads-And-Technology-Margins).
