# Reference: Checks and residuals

The names that report on a plan without judging it: [difference reports](Glossary),
indicators, the technology check and the self-tests for a procedure.

| Name | What it does |
|---|---|
| [`plan_differences`](#plan_differences) | What one plan leaves over or short: material balance, budget, non-negativity |
| [`MaterialBalance`](#materialbalance), [`BudgetDifference`](#budgetdifference), [`NonNegativity`](#nonnegativity) | The three parts of a `PlanDifferences` |
| [`period_differences`](#period_differences) | Differences over the periods of a run: cumulative resource use, consumer units, coverage |
| [`compare_plans`](#compare_plans) | Indicator: how far two plans lie apart on each physical field |
| [`input_use_on`](#input_use_on) | Indicator: a plan's input use added up over chosen commodities |
| [`technology_margins`](#technology_margins) | What each unit's inputs can deliver minus what the plan records |
| [`Technology`, `SeparableTechnology`, `Leontief`, `CobbDouglas`, `SingleOutput`, `FixedRatios`](#building-a-technology) | The pieces `technology_margins` reads units with |
| [`check_determinism`](#check_determinism) | Self-test: does the procedure repeat given its seed? |
| [`check_homogeneity`](#check_homogeneity) | Self-test: does the result change when the start or the unit of account changes? |

Before this page: [Reference: Reference solution](Reference-Reference-Solution).

## How to use this page

The examples run in order in one Python session. The first block rebuilds the six-commodity
economy from [Reference: Economy](Reference-Economy) (commodities 0 to 5: bread, cloth, a
park, steel, land, labour) and a plan for it that carries prices, incomes and expenditures.

<details>
<summary>Setup: the imports, the six-commodity economy and the plan the examples use</summary>

```python
import dataclasses

import numpy as np
from demplan import (
    INDICATIVE_PRICE, LEONTIEF, CobbDouglas, Economy, FixedRatios, Leontief, MinimizeLabor,
    Plan, ReferenceProcedure, SeparableTechnology, SingleOutput, check_determinism,
    check_homogeneity, compare_plans, input_use_on, iterate, period_differences,
    plan_differences, rng, technology_margins,
)

economy = Economy(
    period=0,
    commodity_id=np.arange(6, dtype=np.int64),
    endowment=np.array([0.0, 0.0, 0.0, 0.0, 100.0, 200.0]),
    unit_id=np.arange(4, dtype=np.int64),
    technology_kind=[LEONTIEF, LEONTIEF, LEONTIEF, LEONTIEF],
    technology_scale=np.ones(4),
    input_offsets=np.array([0, 3, 5, 7, 9], dtype=np.int64),
    input_commodity=np.array([3, 4, 5, 3, 5, 4, 5, 4, 5], dtype=np.int64),
    input_coefficient=np.array([0.2, 0.3, 0.5, 0.1, 0.6, 0.4, 0.3, 0.1, 0.4]),
    output_offsets=np.array([0, 1, 2, 3, 4], dtype=np.int64),
    output_commodity=np.array([0, 1, 2, 3], dtype=np.int64),
    output_coefficient=np.ones(4),
    consumer_id=np.arange(2, dtype=np.int64),
)

plan = Plan(
    output=np.array([50.0, 30.0, 10.0, 13.0]),
    input_use=np.array([10.0, 15.0, 25.0, 3.0, 18.0, 4.0, 3.0, 1.3, 5.2]),
    consumption=np.array([[25.0, 15.0], [25.0, 15.0]]),
    consumption_commodity=np.array([0, 1], dtype=np.int64),
    shared_use=np.array([0.0, 0.0, 10.0, 0.0, 0.0, 0.0]),
    valuation={
        INDICATIVE_PRICE: np.array([1.0, 1.2, 0.5, 0.8, 0.3, 1.0]),
        "income": np.array([50.0, 50.0]),
        "expenditure": np.array([45.0, 45.0]),
    },
)
```

</details>

## Shared rules

Every report on this page states numbers and never a verdict:

- A difference is signed and has no tolerance; nothing says whether a plan passed.
- Where an input is missing, the number is `None` and a text field next to it says what is
  missing. The library never fills the gap with another quantity, 0 or `NaN`.
- Which commodities are bads, which are resources and which `valuation` key holds the prices
  are your statements, passed as arguments. The library reads no `extra` key of the economy or
  the plan.

## `plan_differences`

**Signature:** `plan_differences(economy, plan, bads=None, price=None) -> PlanDifferences`

What the plan leaves over or short. `run` calls it on every plan by default and puts the
result in `RunResult.differences`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `economy` | `Economy` | none | The economy the plan is for. |
| `plan` | `Plan` | none | Any plan: from a run, the reference solution, a file, other code. |
| `bads` | int64 array or `None` | `None` | Commodities you count as [bads](Glossary), such as an emission. Their prices are not checked for being negative; their quantities still are. |
| `price` | text or `None` | `None` | The `valuation` key your prices are filed under. Without it the budget difference is not computed. |

**Returns** a `PlanDifferences` with three reports: `material_balance`, `budget` and
`non_negativity`.

**Raises**

- `TypeError` when `plan` is not a `Plan`;
- `SchemaError` when the plan does not fit the economy;
- `ValueError` when `bads` is not a one-dimensional int64 array of distinct commodity numbers
  in range, or when `price` names `income` or `expenditure` (registered as one entry per
  consumer unit) or an array that is not one entry per commodity.

Values that are not finite are not refused; they carry into the result.

<details>
<summary>Example: the report of the example plan at its indicative prices</summary>

```python
report = plan_differences(economy, plan, price=INDICATIVE_PRICE)
balance = report.material_balance
print(balance.supply)
print(balance.use)
print(balance.difference)
print(report.budget.difference, report.budget.priced_consumption)
print(dict(report.non_negativity.minimum))
```

```text
[ 50.  30.  10.  13. 100. 200.]
[50.  30.  10.  13.  20.3 51.2]
[  0.    0.    0.    0.   79.7 148.8]
[5. 5.] [43. 43.]
{'output': 10.0, 'input_use': 1.3, 'consumption': 15.0, 'shared_use': 0.0, 'valuation.indicative_price': 0.3}
```

In the example, each consumer unit spends 43 on bread and cloth and 45 in all, and has an
income of 50.

</details>

### `MaterialBalance`

Supply minus use per commodity. Every array has one entry per commodity.

| Field | Meaning |
|---|---|
| `total_output` | `plan.total_output(economy)`. |
| `endowment` | The economy's endowment. |
| `total_input_use` | `plan.total_input_use(economy)`. |
| `total_consumption` | `plan.total_consumption(economy)`, or `None` when the plan declares consumption absent. |
| `shared_use` | The plan's `shared_use`, or `None` when absent. |
| `supply` | $`\mathtt{total\_output} + \mathtt{endowment}`$. |
| `use` | $`\mathtt{total\_input\_use} + \mathtt{total\_consumption} + \mathtt{shared\_use}`$, or `None`. |
| `difference` | $`\mathtt{supply} - \mathtt{use}`$, signed, or `None`. Positive means left over, negative means short. |
| `why_not_computed` | `None`, or the reason `use` and `difference` are `None`: the plan declares `consumption` or `shared_use` absent. |

### `BudgetDifference`

Income minus expenditure per consumer unit, read from what the mechanism filed in
`valuation`.

| Field | Meaning |
|---|---|
| `price_key` | The key you named with `price=`, or `None`. |
| `income` | `valuation["income"]`, or `None`. |
| `expenditure` | `valuation["expenditure"]`, or `None`. |
| `difference` | $`\mathtt{income} - \mathtt{expenditure}`$, or `None` unless the price, income and expenditure are all there. |
| `priced_consumption` | Each consumer unit's row of `consumption` valued at the declared price. $`\mathtt{expenditure} - \mathtt{priced\_consumption}`$ is what the unit spent outside the consumption block, such as its share of a park. `None` without a consumption block or a price. |
| `why_not_computed` | `None`, or a sentence naming each missing piece. |

### `NonNegativity`

The smallest value and the number of negative values of each quantity and each price.

| Field | Meaning |
|---|---|
| `minimum` | Mapping from entry name to its smallest value, or `None` for an entry with nothing left to check. |
| `negative_count` | Mapping from entry name to the number of values below 0. |
| `not_checked` | Mapping from entry name to the reason it was not checked. |

Entry names are the plan fields `output`, `input_use`, `consumption`, `shared_use`, and
`valuation.<key>` for each price key (`indicative_price`, `labor_value`, `shadow_price`). A
price skips the commodities in `bads`; a quantity skips nothing. `NaN` values are ignored.

The reasons in `not_checked` are:

- `declared absent by the plan`;
- `unregistered valuation key: the library does not know what it holds`;
- `no entries to check`: the entry has no values, or a price has values only for bads;
- `every entry is NaN`.

<details>
<summary>Example: a negative steel price, exempted by declaring steel a bad</summary>

```python
with_negative_price = dataclasses.replace(
    plan, valuation={INDICATIVE_PRICE: np.array([1.0, 1.2, 0.5, -0.8, 0.3, 1.0]),
                     "carbon_tax": np.array([0.0, 0.0, 0.0, 2.0, 0.0, 0.0])},
)
print(dict(plan_differences(economy, with_negative_price).non_negativity.negative_count))
exempt = plan_differences(economy, with_negative_price, bads=np.array([3], dtype=np.int64))
print(dict(exempt.non_negativity.negative_count))
print(dict(exempt.non_negativity.not_checked))
print(exempt.budget.why_not_computed)
```

```text
{'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 1}
{'output': 0, 'input_use': 0, 'consumption': 0, 'shared_use': 0, 'valuation.indicative_price': 0}
{'valuation.carbon_tax': 'unregistered valuation key: the library does not know what it holds'}
the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries 'carbon_tax', 'indicative_price'); no valuation['income']; no valuation['expenditure']
```

- The first line counts the negative price of steel (commodity 3).
- Declaring steel a bad in the second call exempts it.
- `carbon_tax` is not a key the library knows, so it is listed as not checked.
- The last line: the changed plan carries no income or expenditure, and the call named no
  price.

</details>

## `period_differences`

**Signature:** `period_differences(economies, plans, resources=None, constraints=()) -> PeriodDifferences`

Differences over the periods of a run: `plans[t]` is the plan for `economies[t]`.
`run_periods` calls it after the last period and puts the result in
`PeriodsResult.differences`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `economies` | sequence of `Economy` | none | One per period, at least one. |
| `plans` | sequence of `Plan` | none | One per economy. |
| `resources` | int64 array or `None` | `None` | Commodities whose input use draws on the first period's endowment, checked against period 0's commodity count. |
| `constraints` | collection of text | `()` | Names of coverage rows you treat as constraints of your study. They are repeated in the coverage table, not checked. |

**Returns** a `PeriodDifferences`:

| Field | Meaning |
|---|---|
| `initial_endowment` | Period 0's endowment of each commodity in `resources`. |
| `cumulative_use` | One row per period, one column per resource: input use summed over periods 0 to $`t`$. |
| `resource_difference` | $`\mathtt{initial\_endowment} - \mathtt{cumulative\_use}`$, signed. |
| `why_resources_not_computed` | `None`, or why the three fields above are `None`: no `resources` given, or the number of commodities changed between periods. |
| `consumer_units` | The number of consumer units in each period. |
| `consumer_unit_change` | Its change from one period to the next. |
| `coverage` | Four `Coverage` rows, one per cross-period quantity. |

Each `Coverage` row has four fields:

- `name`;
- `computed`: bool;
- `why_not_computed`: text or `None`;
- `declared_constraint`: bool, whether you named it in `constraints`.

The four names:

| Name | Computed | Meaning |
|---|---|---|
| `cumulative_resource_use` | when `resources` is given and the commodity count stays the same | Initial endowment of the resources minus their running use. |
| `consumer_unit_count` | always | The number of consumer units per period and its change. |
| `capital_stock_non_negativity` | never | The data model has no capital stock. |
| `stock_flow_identity` | never | The data model has no stock carried between periods. |

**Raises**

- `ValueError` when the two sequences differ in length or are empty, when `resources` is not
  a valid declaration, or when `constraints` holds a name not in the table above;
- `TypeError` when an entry of `plans` is not a `Plan`;
- `SchemaError` when a plan does not fit its period's economy.

<details>
<summary>Example: two periods of the same plan, with land and labour as resources</summary>

```python
over_time = period_differences(
    [economy, economy], [plan, plan],
    resources=np.array([4, 5], dtype=np.int64),
    constraints=["cumulative_resource_use"],
)
print(over_time.resource_difference)
for row in over_time.coverage:
    print(row.name, row.computed, row.declared_constraint, row.why_not_computed)
```

```text
[[ 79.7 148.8]
 [ 59.4  97.6]]
cumulative_resource_use True True None
consumer_unit_count True False None
capital_stock_non_negativity False False the data model has no capital stock, so there is no stock to test
stock_flow_identity False False the data model has no stock carried from one period to the next, so there is no identity to form
```

</details>

## `compare_plans`

**Signature:** `compare_plans(plan, other) -> PlanComparison`

How far two plans lie apart on each physical field. The numbers do not depend on the argument
order.

**Returns** a `PlanComparison`:

| Field | Meaning |
|---|---|
| `max_relative_difference` | Mapping from field name to the largest $`\lvert a - b\rvert / \max(\lvert a\rvert, \lvert b\rvert)`$ over its entries. |
| `not_compared` | Mapping from field name to the reason it was left out: `absent from both plans`, `absent from one plan`, the message of `require_comparable` for a stated plan against an allocated one, or `the two plans' consumption columns name different commodities`. |

The fields are `output`, `input_use`, `consumption`, `shared_use`, in that order.

**Raises** `ValueError` when a field both plans carry has a different shape in each:
`Plan.<field> has shape <shape> in one plan and <shape> in the other, so its entries cannot be matched`.

<details>
<summary>Edge cases: equal entries, NaN, infinity, empty fields, argument order in reason texts</summary>

- An entry where the two plans are equal counts as 0: two zeros, or the same infinity on both
  sides.
- A `NaN` in either plan makes the value `NaN`, and so does an infinity against any other
  value.
- A field with no entries compares at 0.0.
- One reason text depends on the argument order: for a stated plan against an allocated one,
  the `consumption` reason names the two plan types in the order you passed them.

</details>

<details>
<summary>Example: a plan against a copy with more bread, and against the reference solution</summary>

```python
labour_minimum = MinimizeLabor(targets=np.array([50.0, 30.0, 10.0, 0.0, 0.0, 0.0]),
                               counted=np.array([5], dtype=np.int64),
                               shared=np.array([2], dtype=np.int64))
optimum = ReferenceProcedure(labour_minimum).solve(economy, seed=0)
bigger = dataclasses.replace(plan, output=np.array([55.0, 30.0, 10.0, 13.0]))
print(dict(compare_plans(plan, bigger).max_relative_difference))
print(dict(compare_plans(plan, optimum).max_relative_difference))
```

```text
{'output': 0.09090909090909091, 'input_use': 0.0, 'consumption': 0.0, 'shared_use': 0.0}
{'output': 0.0, 'input_use': 0.0, 'consumption': 0.0, 'shared_use': 0.0}
```

`optimum` is the reference solution's plan for the same targets; it equals the hand-built
plan on every field.

</details>

## `input_use_on`

**Signature:** `input_use_on(economy, plan, commodities) -> float`

The plan's input use added up over every input entry whose commodity is in `commodities`, a
one-dimensional int64 array of distinct commodity numbers. The labour total of a plan is
`input_use_on(economy, plan, labour_commodities)`.

**Raises**

- `ValueError` when `commodities` is not such an array or names a commodity out of range;
- `SchemaError` when the plan does not fit the economy.

<details>
<summary>Example: the labour total, and the error for a plain list</summary>

```python
print(input_use_on(economy, plan, np.array([5], dtype=np.int64)))
try:
    input_use_on(economy, plan, [5])
except ValueError as error:
    print(error)
```

```text
51.2
commodities: expected a one-dimensional int64 array of commodity indices, got a list
```

</details>

## `technology_margins`

**Signature:** `technology_margins(economy, plan, technologies=None) -> TechnologyReport`

Checks each producing unit against the technology its `technology_kind` label names: what the
unit's planned inputs can deliver of each output, minus what the plan records. A negative
margin means the plan asks for more output than the inputs can produce.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `economy` | `Economy` | none | The economy. |
| `plan` | `Plan` | none | The plan to check. |
| `technologies` | mapping from label to technology, or `None` | `None` | Technologies for labels the library does not read, or replacements for `"leontief"` and `"cobb_douglas"` in this call. |

The library reads two labels by itself:

- `"leontief"` as `SeparableTechnology("leontief", Leontief(), SingleOutput())`;
- `"cobb_douglas"` as `SeparableTechnology("cobb_douglas", CobbDouglas(), SingleOutput())`.

A unit whose label nothing reads is not computed and is counted in `missing`; it is never read
under a guessed technology.

**Returns** a `TechnologyReport`:

| Field | Meaning |
|---|---|
| `margin` | One float per output entry: the margin where computed, 0.0 where not. Read-only. |
| `computed` | One bool per output entry: which entries were computed. Read-only. |
| `missing` | Mapping from each label without a technology to the number of units carrying it. |

**Raises**

- `SchemaError` when the plan does not fit the economy;
- `ValueError` when a technology returns a number of entries other than the unit's output
  entries;
- whatever a technology raises itself, such as `SingleOutput` meeting a unit with two outputs.

<details>
<summary>Example: margins of the example plan, of too much bread, and of an unread label</summary>

```python
print(technology_margins(economy, plan).margin)
too_much_bread = dataclasses.replace(plan, output=np.array([60.0, 30.0, 10.0, 13.0]))
print(technology_margins(economy, too_much_bread).margin)
relabelled = dataclasses.replace(economy, technology_kind=["my_process"] * 4)
unread = technology_margins(relabelled, plan)
print(unread.computed, unread.missing)
mine = {"my_process": SeparableTechnology("my_process", Leontief(), SingleOutput())}
print(technology_margins(relabelled, plan, mine).computed)
```

```text
[0. 0. 0. 0.]
[-10.   0.   0.   0.]
[False False False False] {'my_process': 4}
[ True  True  True  True]
```

</details>

### Building a technology

A technology is any object with a `label` (text) and a method
`margin(economy, plan, unit) -> array` that returns one number per output entry of `unit`.
`Technology` is the name of this interface.

Most technologies separate into two halves, and `SeparableTechnology(label, inputs, outputs)`
joins one of each:

| Piece | Side | Method | Reading |
|---|---|---|---|
| `Leontief()` | input | `activity(economy, plan, unit) -> float` | The smallest $`\mathtt{input\_use} / \mathtt{input\_coefficient}`$ over the unit's inputs with a positive coefficient; infinity when no coefficient is positive. |
| `CobbDouglas()` | input | `activity(economy, plan, unit) -> float` | $`\mathtt{technology\_scale} \cdot \prod_i \mathtt{input\_use}_i^{\,\mathtt{input\_coefficient}_i}`$ over the unit's inputs $`i`$. |
| `SingleOutput()` | output | `deliverable(economy, unit, activity) -> array` | The unit must have exactly one output entry; delivers $`\mathtt{activity} \cdot \mathtt{output\_coefficient}`$. Raises `ValueError` naming the unit otherwise. |
| `FixedRatios()` | output | `deliverable(economy, unit, activity) -> array` | Every output entry delivers $`\mathtt{activity} \cdot \mathtt{output\_coefficient}`$: joint outputs in fixed proportions. Never attached to a label unless you pass it. |

`InputSide` and `OutputSide` are the names of the two half-interfaces. Write your own input
side (a class with `activity`) or output side (a class with `deliverable`) and join it with
one of the library's. Each method works on one unit, in plain Python.

The margin of a `SeparableTechnology` is
`outputs.deliverable(economy, unit, inputs.activity(economy, plan, unit))` minus the plan's
output entries of the unit.

The Hahnel prefab's production function has its own technology, `hahnel.technology()`
([Reference: Hahnel prefab](Reference-Hahnel#production-function)).

## `check_determinism`

**Signature:** `check_determinism(procedure, economy, seed, n=3) -> DeterminismReport`

Solves `n` times with the same seed and compares the plans byte for byte, with no tolerance:
a difference in the last digit is a difference. It is a tool, not a gate; a randomised
procedure is legitimate research, and the question is whether it repeats given its seed.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `procedure` | object with `solve` | none | The procedure to test. |
| `economy` | `Economy` | none | The economy to solve. |
| `seed` | int | none | The seed every run gets. |
| `n` | int | 3 | Number of runs, at least 1. |

**Returns** a `DeterminismReport` with two fields:

- `identical`: bool;
- `differing_fields`: list of text, the fields on which the first disagreeing run departed
  from the first run.

The list names the physical fields first, then `valuation.<key>`, then `extra.<key>`. A
physical field one run declares absent and the other carries is named
`<field> (absent from one run)`.

**Raises** `ValueError` when `n` is below 1: `n must be at least 1, got <n>`.

<details>
<summary>Example: noise drawn from the seed repeats, noise drawn from the clock does not</summary>

```python
class Jitter:
    """Adds noise to a plan's output, drawn from the seed or from the clock."""

    def __init__(self, use_seed):
        self.use_seed = use_seed

    def solve(self, economy, seed):
        generator = rng(seed) if self.use_seed else np.random.default_rng()
        return dataclasses.replace(plan, output=plan.output + generator.random(4))


print(check_determinism(Jitter(use_seed=True), economy, seed=1))
print(check_determinism(Jitter(use_seed=False), economy, seed=1))
```

```text
DeterminismReport(identical=True, differing_fields=[])
DeterminismReport(identical=False, differing_fields=['output'])
```

</details>

## `check_homogeneity`

**Signature:** `check_homogeneity(procedure, economy, seed, rescale, factor) -> HomogeneityReport`

Runs once, runs again on what `rescale` makes of the inputs, and compares the two plans with
`compare_plans`. Both runs go through `run` with the same seed and `differences=False`.

| Parameter | Type | Meaning |
|---|---|---|
| `procedure` | object with `solve` | The procedure. |
| `economy` | `Economy` | The economy. |
| `seed` | int | The seed of both runs. |
| `rescale` | function | `rescale(procedure, economy, factor) -> (procedure, economy)`: the inputs of the second run. |
| `factor` | number | Finite, above 0, not 1. |

Two uses:

- **start-independence**: `rescale` changes only where the procedure starts (its starting
  prices or quantities). A procedure whose result does not depend on its start compares at
  zero, up to its own tolerance.
- **homogeneity of degree zero**: `rescale` multiplies every nominal quantity you declare
  (prices, incomes). A procedure whose real result does not depend on the unit of account
  compares at zero.

**Returns** a `HomogeneityReport` with these fields:

- `factor`;
- `rescale`: the rescaling function's name;
- `comparison`: a `PlanComparison`;
- `rounds` and `rounds_rescaled`, `converged` and `converged_rescaled`: from each run's
  summary, `None` without `iterate`.

Which gap counts as homogeneous is your statement.

**Raises**

- `ValueError` before anything runs when `factor` is not a finite number above zero other
  than 1 (`factor must be a finite number above zero other than 1, got <factor>`);
- `TypeError` when `rescale` does not return a pair
  (`rescale must return a pair (procedure, economy), got <type>`).

The Hahnel prefab ships the two rescalings for its own procedure, `scale_starting_price` and
`scale_nominal_quantities` ([Reference: Hahnel prefab](Reference-Hahnel#homogeneity-checks)).

<details>
<summary>Example: start-independence of the gross-output iteration, starting output scaled by 10</summary>

The procedure below is the gross-output iteration from
[Reference: Running](Reference-Running#the-procedure-interface), with the starting output as
a parameter:

```python
@dataclasses.dataclass(frozen=True)
class GrossOutput:
    final_demand: np.ndarray
    start: float = 1.0
    tolerance: float = 1e-9

    def solve(self, economy, seed):
        owner = np.repeat(np.arange(economy.n_units), np.diff(economy.input_offsets))

        def input_use(output):
            return economy.input_coefficient * output[owner]

        def step(state):
            needed = np.bincount(economy.input_commodity, weights=input_use(state[0]),
                                 minlength=economy.n_commodities) + self.final_demand
            return needed[economy.output_commodity], state[0]

        def plan_of(state):
            return Plan(output=state[0], input_use=input_use(state[0]), consumption=None,
                        consumption_commodity=None, shared_use=None)

        start = (np.full(economy.n_units, self.start), np.zeros(economy.n_units))
        result = iterate(lambda: start, step,
                         lambda state: np.abs(state[0] - state[1]).max() < self.tolerance,
                         max_rounds=100, plan_of=plan_of)
        return plan_of(result.state)


def scale_start(procedure, economy, factor):
    return dataclasses.replace(procedure, start=procedure.start * factor), economy


gross = GrossOutput(final_demand=np.array([50.0, 30.0, 10.0, 0.0, 0.0, 0.0]))
check = check_homogeneity(gross, economy, 0, scale_start, 10.0)
print(check.rescale, check.rounds, check.rounds_rescaled, check.converged_rescaled)
print(dict(check.comparison.max_relative_difference))
print(dict(check.comparison.not_compared))
```

```text
scale_start 3 3 True
{'output': 0.0, 'input_use': 0.0}
{'consumption': 'absent from both plans', 'shared_use': 'absent from both plans'}
```

</details>

Next: [Reference: Loaders](Reference-Loaders).
