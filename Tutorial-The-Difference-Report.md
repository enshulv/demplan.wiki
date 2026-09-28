# Tutorial: The difference report

Every run carries a report of what its plan leaves over or short. This page first reads the
plan's extension layer, `valuation` and `extra`, which hold the prices and incomes the report
uses. It then reads the report on the dep1ex01 plan, rebuilds its material balance by hand,
declares the price a budget is reckoned in, and shows what the report does with a plan that leaves
fields out.

**Before this page:** [Tutorial: Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan).

## What you will learn

- Say what the `valuation` and `extra` collections hold, and what each of their arrays lines up
  with.
- Read the three parts of the difference report: material balance, budget difference and
  non-negativity.
- Rebuild supply minus use from the plan's totals, and check it against the report.
- Declare which `valuation` key holds the prices, so that the budget difference is computed.
- Read the reason the report gives for a number it did not compute.

| Step | Script you create |
|---|---|
| [4. `valuation` and `extra`](#step-4-valuation-and-extra) | `bag_lengths.py` |
| [5. The difference report](#step-5-the-difference-report) | `differences.py`, `balance_by_hand.py` |
| [6. Declare the price](#step-6-declare-the-price) | `differences_declared.py` |
| [7. A plan with absent fields](#step-7-a-plan-with-absent-fields) | `absent.py` |

[Every reason a number is not computed](#every-reason-a-number-is-not-computed) is a reference
table for the report. The steps are numbered on from the page before.

Open a terminal in the `my-research` folder with the environment active. `dep1ex01.clj.gz` must be
in that folder; each script loads it and runs the procedure again.

## Step 4: `valuation` and `extra`

The two named collections hold, on this plan:

| Key | In | Length | What it holds |
|---|---|---|---|
| `indicative_price` | `valuation` | one per commodity | The prices at which the last round's proposals were made |
| `next_indicative_price` | `valuation` | one per commodity | The prices the price rule returned after the last round: where a further round, or next year's run, would start |
| `income` | `valuation` | one per consumer unit | Each consumer council's entitlement |
| `expenditure` | `valuation` | one per consumer unit | What each council's stated bundle costs at the prices it paid |
| `effort` | `extra` | one per producing unit | The effort each worker council chose. The Hahnel production function has an effort factor, so output cannot be recomputed from inputs without it |
| `consumer_demand` | `extra` | one per commodity | What the consumer councils asked for, per commodity, as the board counted it against supply |
| `price_rule_state` | `extra` | one per commodity | The price rule's memory: each commodity's last imbalance, capped at 0.25. Next year's run starts from it |

The library registers five `valuation` keys with a fixed meaning. It checks their lengths and
reads them in its reports.

- One per commodity: `indicative_price`, `labor_value` and `shadow_price`.
- One per consumer unit: `income` and `expenditure`.

Any other key, such as `next_indicative_price`, belongs to the mechanism that wrote it.

A plan carries only the keys its mechanism computed: this one has no `labor_value`, and a
labour-time mechanism's plan would have no `indicative_price`.

### What each array lines up with

Like the physical fields, each array in `valuation` and `extra` lines up with one table of the
economy: the commodities, the producing units or the consumer units. This script prints each
array's length next to the three counts.

Create `bag_lengths.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

print("commodities:", economy.n_commodities)
print("producing units:", economy.n_units)
print("consumer units:", economy.n_consumers)
for key in sorted(plan.valuation):
    print(f"valuation['{key}']: {len(plan.valuation[key])} entries")
for key in sorted(plan.extra):
    print(f"extra['{key}']: {len(plan.extra[key])} entries")
```

Run it:

```sh
python bag_lengths.py
```

```text
commodities: 500
producing units: 30000
consumer units: 30000
valuation['expenditure']: 30000 entries
valuation['income']: 30000 entries
valuation['indicative_price']: 500 entries
valuation['next_indicative_price']: 500 entries
extra['consumer_demand']: 500 entries
extra['effort']: 30000 entries
extra['price_rule_state']: 500 entries
```

The two loops run once per key, in alphabetical order. In each pass `key` is one name, and
`plan.valuation[key]` is the array stored under it. `len(...)` counts its entries.

The arrays of 500 entries line up with the commodities: entry $`c`$ belongs to commodity $`c`$, so
`plan.valuation["indicative_price"][100]` is the price of commodity 100.

The arrays of 30,000 entries are harder. dep1ex01 has 30,000 producing units and 30,000 consumer
units, so the length alone does not say which. The table above does: `income` and `expenditure` are
one per consumer unit, and `effort` is one per producing unit. `plan.valuation["income"][0]` is
consumer unit 0's income; `plan.extra["effort"][0]` is producing unit 0's effort.

## Step 5: The difference report

`run` reads the plan it returns and attaches a report of what the plan leaves over or short:
`result.differences`. It has three parts:

- **Material balance**, per commodity: supply minus use. Supply is output plus endowment. Use is
  input use plus consumption plus shared use.
- **Budget difference**, per consumer unit: income minus expenditure.
- **Non-negativity**: the smallest value and the number of negative values in each quantity and
  each price.

The material balance is the calculation of
[Supply minus use, worked by hand](Tutorial-Reading-A-Plan#supply-minus-use-worked-by-hand), done for all 500 commodities.

Every number is a signed [difference](Glossary#difference): the report never says "passed" or
"failed", and what size of gap matters is your decision.

When the report cannot compute a number, it gives `None` and a sentence saying why.

Create `differences.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run(HahnelBook2021(), economy, seed=0)
report = result.differences

balance = report.material_balance
print("supply minus use, smallest:", balance.difference.min())
print("supply minus use, largest:", balance.difference.max())
print("material balance not computed because:", balance.why_not_computed)
print("budget difference:", report.budget.difference)
print("budget not computed because:", report.budget.why_not_computed)
print("smallest values:", dict(report.non_negativity.minimum))
print("negative values:", dict(report.non_negativity.negative_count))
print("not checked:", dict(report.non_negativity.not_checked))
```

Run it:

```sh
python differences.py
```

```text
supply minus use, smallest: 14.876966570607351
supply minus use, largest: 45.89212516408452
material balance not computed because: None
budget difference: None
budget not computed because: the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries 'expenditure', 'income', 'indicative_price', 'next_indicative_price')
smallest values: {'output': 0.10697366336633318, 'input_use': 0.008650214444838454, 'consumption': 0.020627792731376538, 'shared_use': 0.0, 'valuation.indicative_price': 479.517535880639}
negative values: {'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 0}
not checked: {'valuation.next_indicative_price': 'unregistered valuation key: the library does not know what it holds'}
```

What each line of the script reads:

| Line | Value | What happened |
|---|---|---|
| `result = run(HahnelBook2021(), economy, seed=0)` | the whole result: `result.plan`, `result.summary`, `result.differences` | This time the script keeps the whole result, not only the plan |
| `report = result.differences` | the difference report | Its three parts are `material_balance`, `budget` and `non_negativity` |
| `balance = report.material_balance` | the material balance | `balance.supply`, `balance.use` and `balance.difference` each hold 500 numbers, one per commodity |
| `balance.difference.min()` | 14.876966570607351 | The smallest supply minus use, at commodity 483 |
| `balance.difference.max()` | 45.89212516408452 | The largest, at commodity 206 |
| `balance.why_not_computed` | `None` | No reason, because nothing was missing |
| `report.budget.difference` | `None` | Not computed; the next line says why |
| `dict(report.non_negativity.minimum)` | a dictionary: field name → smallest value | `dict(...)` turns the report's collection into an ordinary dictionary so that `print` shows it in full |

Read it line by line:

- **Material balance.** Supply minus use lies between 14.9 and 45.9 for every commodity. Every
  difference is positive: the plan leaves some of every commodity unused and asks for no more of
  any commodity than exists. `None` in the next line means nothing stopped the calculation.
- **Budget difference.** Not computed. The plan carries two price vectors, and the library does not
  guess which one a budget should be reckoned in. The reason lists the keys the plan carries, so
  you can pick one.
- **Non-negativity.** No quantity and no price is negative. The smallest indicative price is 479.5.
  `shared_use` has a smallest value of 0.0 because commodities that are not public goods have no
  shared use.
- **Not checked.** `next_indicative_price` is the prefab's own key, so the library does not know
  whether it is a price and leaves it out.

### Supply minus use, rebuilt by hand

The material balance is the same arithmetic you did on the small economy:

```math
\text{supply}_c - \text{use}_c = \left(\text{total output}_c + \text{endowment}_c\right) - \left(\text{total input use}_c + \text{total consumption}_c + \text{shared use}_c\right)
```

This script computes it from the plan with the accessors of
[Step 3](Tutorial-Reading-The-dep1ex01-Plan#step-3-totals-per-commodity), prints four commodities, one of
each class the page has met, and compares all 500 with the report.

Create `balance_by_hand.py`:

```python
import numpy as np
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run(HahnelBook2021(), economy, seed=0)
plan = result.plan

supply = plan.total_output(economy) + economy.endowment
use = plan.total_input_use(economy) + plan.total_consumption(economy) + plan.shared_use
difference = supply - use

for commodity in (0, 100, 281, 426):
    print(f"commodity {commodity}: supply {supply[commodity]:.1f}, use {use[commodity]:.1f},"
          f" supply minus use {difference[commodity]:.1f}")
print("same as the report:", np.array_equal(difference, result.differences.material_balance.difference))
```

Run it:

```sh
python balance_by_hand.py
```

```text
commodity 0: supply 1112.5, use 1074.0, supply minus use 38.5
commodity 100: supply 1095.2, use 1063.8, supply minus use 31.3
commodity 281: supply 937.3, use 913.8, supply minus use 23.5
commodity 426: supply 1000.0, use 963.3, supply minus use 36.7
same as the report: True
```

Adding two arrays with `+` adds them position by position, so `supply` and `use` are 500 numbers
each. The parts behind each printed line:

| Commodity | Total output | Endowment | Input use | Consumption | Shared use | Supply minus use |
|---|---|---|---|---|---|---|
| 0, private good | 1112.53 | 0 | 0 | 1074.01 | 0 | 38.52 |
| 100, public good | 1095.19 | 0 | 0 | 0 | 1063.84 | 31.34 |
| 281, intermediate | 937.34 | 0 | 913.82 | 0 | 0 | 23.51 |
| 426, labour | 0 | 1000 | 963.31 | 0 | 0 | 36.69 |

Each commodity takes its use from one field: a private good from consumption, a public good from
shared use, an intermediate good and labour from input use. `same as the report: True` says the
500 differences computed here are exactly those in `result.differences`.

## Step 6: Declare the price

`plan_differences(economy, plan, bads=..., price=...)` computes the same report for any plan, with
your declarations:

- `price=` names the `valuation` key that holds the prices.
- `bads=` lists the commodities you count as bads, goods with negative value such as an emission.
  The non-negativity check skips their prices, because a bad may carry a negative price.

The Hahnel model has no bads, so `hahnel.bads(economy)` returns an empty array.

Create `differences_declared.py`:

```python
from demplan import INDICATIVE_PRICE, load_dep1ex, plan_differences, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

report = plan_differences(economy, plan, bads=hahnel.bads(economy), price=INDICATIVE_PRICE)
budget = report.budget
print("price key:", budget.price_key)
print("largest budget difference:", abs(budget.difference).max())
print("consumer 0 spends on private goods:", budget.priced_consumption[0])
print("consumer 0 spends in total:", budget.expenditure[0])
```

`INDICATIVE_PRICE` is a name the library exports for the text `"indicative_price"`. Using the name
instead of typing the text protects you from a spelling mistake.

Run it:

```sh
python differences_declared.py
```

```text
price key: indicative_price
largest budget difference: 2.7284841053187847e-12
consumer 0 spends on private goods: 2474.6665303371424
consumer 0 spends in total: 5000.0
```

`2.7284841053187847e-12` means $`2.7 \times 10^{-12}`$: every council spends its entitlement down
to rounding error.

`priced_consumption` values each council's consumption row at the declared price. Consumer 0
spends 2474.7 on private goods. The rest of its 5000 goes to public goods, which the Hahnel model
charges each council at the listed price divided by the number of consumer councils.

You can pass the same declarations to `run` itself, as
`run(procedure, economy, seed=0, bads=..., price=...)`, and `run(..., differences=False)` skips the
report.

### `differences_declared.py`, line by line

| Line | Value | What happened |
|---|---|---|
| `hahnel.bads(economy)` | `array([], dtype=int64)` | An empty list of commodity numbers: no bads |
| `report = plan_differences(economy, plan, bads=..., price=INDICATIVE_PRICE)` | a difference report | The same three parts as `result.differences`, now with a declared price |
| `budget = report.budget` | the budget part | Its arrays are one entry per consumer unit, 30,000 each |
| `budget.price_key` | `'indicative_price'` | The key you declared |
| `budget.difference` | 30,000 numbers, starting `0.0`, `-9.09e-13`, `0.0` | Income minus expenditure of each consumer unit |
| `abs(budget.difference).max()` | 2.7284841053187847e-12 | `abs` drops the minus signs; `.max()` takes the largest gap |
| `budget.priced_consumption[0]` | 2474.6665303371424 | Consumer 0's row of the consumption table, valued at the declared price |
| `budget.expenditure[0]` | 5000.0 | Consumer 0's expenditure, as the mechanism filed it in `valuation` |

`priced_consumption` lines up the consumption table with the price array through
`consumption_commodity`, the column labels of the
[practice section](Tutorial-Reading-A-Plan#consumption-and-consumption_commodity-a-table-and-its-column-labels). For consumer unit $`k`$:

```math
\text{priced consumption}_k = \sum_{j} \text{consumption}_{k,j} \times \text{price}_{\text{consumption\_commodity}_j}
```

The sum runs over the 100 columns $`j`$. For consumer 0 the first two terms are:

- column 0 is commodity 0: $`0.03321064 \times 696.82 = 23.14`$;
- column 1 is commodity 1: $`0.04560059 \times 712.54 = 32.49`$.

All 100 terms add up to 2474.67. The rest of the 5000, $`5000 - 2474.67 = 2525.33`$, is what
consumer 0 spends outside the consumption table.

<details>
<summary>What rounding error is</summary>

A computer stores a number with decimals to about 16 significant digits, so a long sum can be off
in its last digits. That tiny error is called rounding error, or floating-point error, and it is
not a gap in the plan.

</details>

## Step 7: A plan with absent fields

Not every mechanism has every physical quantity. A mechanism that balances totals only has no
consumption per consumer unit. Such a mechanism declares the field absent by passing `None`.

The library then refuses to treat the missing quantity as zero, because a zero would enter one side
of a balance as a quantity that side never had.

On the small economy, a zero consumption would make grain's use $`10 + 0 + 0 = 10`$ and its supply
minus use $`100 - 10 = 90`$: a surplus of 90 tonnes that only exists because the plan did not say
who eats the grain.

Create `absent.py`. It builds a plan by hand with production only:

```python
from demplan import Plan, PlanFieldAbsent, load_dep1ex, plan_differences, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
full = run(HahnelBook2021(), economy, seed=0).plan

# A plan that states production only: no consumption per consumer unit, no shared use.
totals_only = Plan(
    output=full.output,
    input_use=full.input_use,
    consumption=None,
    consumption_commodity=None,
    shared_use=None,
)
print("absent fields:", totals_only.absent_fields)

try:
    totals_only.total_consumption(economy)
except PlanFieldAbsent as error:
    print("PlanFieldAbsent:", error)

report = plan_differences(economy, totals_only)
print("material balance:", report.material_balance.why_not_computed)
print("budget:", report.budget.why_not_computed)
print("not checked:", dict(report.non_negativity.not_checked))
```

`try:` and `except PlanFieldAbsent as error:` catch the error, as in
[`small_mistakes.py`](Tutorial-Reading-A-Plan#what-validate-catches-and-what-it-cannot), so the script prints the
message and goes on.

Run it:

```sh
python absent.py
```

```text
absent fields: ('consumption', 'consumption_commodity', 'shared_use')
PlanFieldAbsent: Plan.consumption is absent from this plan, and total_consumption needs it because it sums the consumption block over consumer units and files each column under the commodity that column stands for. If your mechanism has no such quantity, total_consumption does not apply to it; if it has one, pass it instead of None.
material balance: Plan.consumption and Plan.shared_use are declared absent, so use by consumer units is not known and supply minus use cannot be formed; output, input use and endowment are still reported
budget: the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries no valuation key); no valuation['income']; no valuation['expenditure']
not checked: {'consumption': 'declared absent by the plan', 'shared_use': 'declared absent by the plan'}
```

The material balance still reports supply and the parts of use it knows: `balance.total_output`,
`balance.endowment` and `balance.total_input_use`. Only `use` and `difference` are `None`.

`output` and `input_use` cannot be absent: every mechanism that plans production has both, and
`Plan` refuses `None` in either.

### `absent.py`, line by line

| Line | Value | What happened |
|---|---|---|
| `full = run(HahnelBook2021(), economy, seed=0).plan` | the plan of steps 1 to 6 | The source of the two arrays the new plan keeps |
| `totals_only = Plan(output=full.output, input_use=full.input_use, consumption=None, ...)` | a `Plan` with no `valuation` and no `extra` | Built the way [`small_plan.py`](Tutorial-Reading-A-Plan#checking-the-hand-calculation-with-a-script) built its plan, with `None` for three fields |
| `totals_only.absent_fields` | `('consumption', 'consumption_commodity', 'shared_use')` | The three fields given as `None` |
| `totals_only.total_consumption(economy)` | raises `PlanFieldAbsent` | There is no table to sum; the message names the field and says why the accessor needs it |
| `report.material_balance.why_not_computed` | the reason in the output | `use` and `difference` are `None`; `total_output`, `endowment` and `total_input_use` are still there. For labour 426, supply is still 1000.0 and input use 963.3095630966081 |
| `report.budget.why_not_computed` | the reason in the output | This plan has no `valuation` at all, so price, income and expenditure are all missing, listed in that order |
| `dict(report.non_negativity.not_checked)` | two entries | The two absent fields among those the check covers. The check never covers `consumption_commodity`, which holds commodity numbers rather than quantities |

## Every reason a number is not computed

A number the report cannot form is `None`, never 0 and never NaN, and the library never borrows
another quantity to fill it in. The reason tells you what is missing.

NaN ("not a number") is the value a computer gives a calculation that has no defined result, such
as 0 divided by 0.

| Where | Reason (how the text starts) | What it means | What you can do |
|---|---|---|---|
| `material_balance.why_not_computed` | `Plan.consumption ... declared absent` or `Plan.shared_use ... declared absent` | The plan has no use by consumer units, so supply minus use cannot be formed | Nothing, if your mechanism has no such quantity; otherwise fill the field |
| `budget.why_not_computed` | `... this plan has no declared price (pass price= ...` | You did not name the price key | Pass `price=` with one of the keys the reason lists that holds prices; `income` and `expenditure` are refused |
| `budget.why_not_computed` | `... no valuation['<key>'] (the declared price)` | The key you named with `price=` is not in the plan | Check the spelling, or use a key the plan carries |
| `budget.why_not_computed` | `... no valuation['income']` or `... no valuation['expenditure']` | The mechanism did not file income or expenditure per consumer unit | Nothing, if the mechanism has no budgets |
| `non_negativity.not_checked` | `declared absent by the plan` | The field is absent | Nothing |
| `non_negativity.not_checked` | `unregistered valuation key: the library does not know what it holds` | A `valuation` key outside the five registered ones | Check it yourself if it matters to you |
| `non_negativity.not_checked` | `no entries to check` | The field or price has no entries, or a price has entries only for commodities you declared bads | Nothing |
| `non_negativity.not_checked` | `every entry is NaN` | Every entry of the field or price is NaN (undefined) | Find out why your mechanism left the whole field undefined |

In the budget reason, the missing items are listed in a fixed order, separated by semicolons: the
price first, then income, then expenditure.

## Key points

- `valuation` holds prices and other values, `extra` physical quantities the fixed fields have no
  place for. Each array lines up with the commodities, the producing units or the consumer units.
- `result.differences` has three parts: the material balance per commodity, the budget difference
  per consumer unit, and non-negativity per field.
- Every number is signed and none says "passed" or "failed". Which gap matters is your decision.
- On dep1ex01, supply minus use lies between 14.9 and 45.9 for every commodity.
- The budget difference needs a declared price: `price=INDICATIVE_PRICE` names the `valuation` key.
- A number the report cannot form is `None`, never 0 or NaN, and the reason says what is missing.

## Exercises

1. Which commodities have the smallest and the largest supply minus use? Add one line to
   `differences.py` to find out.

<details>
<summary>Answer</summary>

`.argmin()` and `.argmax()` give the position of the smallest and the largest entry:

```python
print("smallest at commodity", balance.difference.argmin(), "| largest at commodity", balance.difference.argmax())
```

```text
smallest at commodity 483 | largest at commodity 206
```

These are the commodities named in the table under `differences.py`.

</details>

2. Add commodity 380, a natural resource, to the loop of `balance_by_hand.py`. Where does its use
   come from?

<details>
<summary>Answer</summary>

With `for commodity in (0, 100, 281, 380, 426):` the script prints:

```text
commodity 0: supply 1112.5, use 1074.0, supply minus use 38.5
commodity 100: supply 1095.2, use 1063.8, supply minus use 31.3
commodity 281: supply 937.3, use 913.8, supply minus use 23.5
commodity 380: supply 1000.0, use 962.6, supply minus use 37.4
commodity 426: supply 1000.0, use 963.3, supply minus use 36.7
same as the report: True
```

Like labour 426, commodity 380 has an endowment of 1000 and no output, and all its use is input
use: producing units use it, consumer units do not.

</details>

3. A plan carries `consumption` but declares only `shared_use` absent. Is the material balance
   computed?

<details>
<summary>Answer</summary>

No. Use by consumer units includes shared use, so supply minus use cannot be formed. Built like
`totals_only` in `absent.py`, but with `consumption=full.consumption`,
`consumption_commodity=full.consumption_commodity` and `shared_use=None`, the plan gives:

```text
absent fields: ('shared_use',)
material balance: Plan.shared_use is declared absent, so use by consumer units is not known and supply minus use cannot be formed; output, input use and endowment are still reported
```

</details>

## Next

[Tutorial: Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution).
