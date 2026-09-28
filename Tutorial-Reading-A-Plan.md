# Tutorial: Reading a plan

This page opens the plan that the first run produced and reads every part of it on dep1ex01: the
physical quantities, the prices and other values, and the totals per commodity.

It then reads the report of what the plan leaves over or short, which every run carries, and
explains each reason the report can give for a number it did not compute.

**Before this page:** [Tutorial: First run](Tutorial-First-Run).

| Step | Script you create |
|---|---|
| [1. List the fields](#step-1-list-the-fields) | `plan_fields.py` |
| [2. One producing unit and one consumer unit](#step-2-look-at-one-producing-unit-and-one-consumer-unit) | `one_unit.py` |
| [3. Totals per commodity](#step-3-totals-per-commodity) | `totals.py` |
| [4. `valuation` and `extra`](#step-4-valuation-and-extra) | none |
| [5. The difference report](#step-5-the-difference-report) | `differences.py` |
| [6. Declare the price](#step-6-declare-the-price) | `differences_declared.py` |
| [7. A plan with absent fields](#step-7-a-plan-with-absent-fields) | `absent.py` |

[Every reason a number is not computed](#every-reason-a-number-is-not-computed) is a reference
table for the difference report.

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing#each-time-you-come-back). `dep1ex01.clj.gz` must be
in that folder.

Each script below is complete: create it, save it in the `my-research` folder and run it with
`python <name>.py`. Each one loads the data and runs the procedure again, which takes a few
seconds.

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

## Step 1: List the fields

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

**`StatedPlan`.** The plan's `consumption` is what the consumer councils asked for at the final
prices. A plan that hands out goods after the fact is an `AllocatedPlan`. A plain `Plan` makes
neither claim.

**`absent fields: ()`.** The empty brackets mean the plan carries all five physical fields. The last
step of this page shows a plan that does not.

<details>
<summary>Why the library keeps stated and allocated plans apart</summary>

Subtracting what someone asked for from what someone received measures a difference in meaning,
not a difference in the economy.

</details>

The five physical fields on dep1ex01:

| Field | Shape | What it holds |
|---|---|---|
| `output` | (30000,) | How much each [output entry](Glossary#output-entry) produces. Each dep1ex unit has one output entry, so this is one number per producing unit |
| `input_use` | (164742,) | How much of each input each unit uses. The 30,000 units have between 3 and 8 inputs each, 164,742 in all, stored one after another |
| `consumption` | (30000, 100) | A table: one row per consumer unit, one column per commodity it consumes on its own |
| `consumption_commodity` | (100,) | Which commodity each column of `consumption` is. Here the 100 private goods, 0 to 99 |
| `shared_use` | (500,) | For each commodity, the quantity the consumer units use in common, attributed to none of them. Non-zero for the public goods, 100 to 199 |

## Step 2: Look at one producing unit and one consumer unit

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

Some notation used here:

- Lines that start with `#` are comments. Python skips them.
- Square brackets pick entries out of an array. Positions count from 0: `plan.output[0]` is the
  first entry. `[:3]` means "the first three". On a table, `plan.consumption[0, :3]` means "row 0,
  the first three columns". `[[0, 100]]` picks entries 0 and 100.
- `economy.commodity_extra["hahnel_kind"]` is the column of class labels the dep1ex loader wrote,
  one text label per commodity. The data model itself has no commodity classes; this column belongs
  to the Hahnel model.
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

## Step 5: The difference report

`run` reads the plan it returns and attaches a report of what the plan leaves over or short:
`result.differences`. It has three parts:

- **Material balance**, per commodity: supply minus use. Supply is output plus endowment. Use is
  input use plus consumption plus shared use.
- **Budget difference**, per consumer unit: income minus expenditure.
- **Non-negativity**: the smallest value and the number of negative values in each quantity and
  each price.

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

`try:` and `except PlanFieldAbsent as error:` catch the error that the indented line raises, so the
script prints the message and goes on instead of stopping.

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

## Next

[Tutorial: Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution).
