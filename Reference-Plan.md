# Reference: Plan

`Plan` is what every coordination procedure returns: one period's plan for one economy. This
page lists every field, the checks at construction and against an economy, the accessors that
add a plan up by commodity, the two subclasses that say what `consumption` means, and the
names of the conventional keys.

Before this page: [Reference: Economy](Reference-Economy).

| Name | What it is | Section |
|---|---|---|
| `Plan(...)` | One period's plan: physical layer plus valuations and extras. | [Constructor](#constructor) |
| `output`, `input_use`, `consumption`, `consumption_commodity`, `shared_use` | The physical fields. | [Physical layer](#physical-layer) |
| `valuation`, `extra` | Prices and other quantities only some mechanisms compute. | [Extension layer](#extension-layer) |
| `INDICATIVE_PRICE`, `LABOR_VALUE`, `SHADOW_PRICE`, `INCOME`, `EXPENDITURE`, `EFFORT`, `CONSUMER_DEMAND` | Keys with a fixed meaning. | [Extension layer](#extension-layer) |
| `validate(economy)` | Checks the plan against the economy it is for. | [Checks](#checks) |
| `total_output`, `total_input_use`, `total_consumption`, `endowment_use`, `absent_fields` | Totals by commodity, and the fields declared absent. | [Accessors](#accessors) |
| `PlanFieldAbsent` | Raised when an accessor needs an absent field. | [Absent fields](#absent-fields) |
| `StatedPlan`, `AllocatedPlan`, `require_comparable` | What `consumption` holds, and the rule that keeps the two apart. | [`StatedPlan`, `AllocatedPlan` and `require_comparable`](#statedplan-allocatedplan-and-require_comparable) |

## How to use this page

The examples run in order in one Python session. The first block rebuilds the six-commodity
economy from [Reference: Economy](Reference-Economy): bread, cloth, a park, steel, land and
labour, with four producing units and two consumer units.

<details>
<summary>Setup: the imports and the economy the examples use</summary>

```python
import numpy as np
from demplan import (
    CONSUMER_DEMAND, EFFORT, EXPENDITURE, INCOME, INDICATIVE_PRICE, LABOR_VALUE, LEONTIEF,
    SHADOW_PRICE, AllocatedPlan, Economy, Plan, PlanFieldAbsent, SchemaError, StatedPlan,
    require_comparable,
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
```

</details>

## What a `Plan` is

A plan has two layers.

- The **physical layer** says what is produced, what is used up, and who gets what. Every
  mechanism has one, whatever it believes about economics.
- The **extension layer** holds what only some mechanisms compute: prices, labour values,
  shadow prices, incomes (`valuation`), and physical quantities the fixed fields have no
  column for (`extra`).

## Constructor

**Signature:** `Plan(output, input_use, consumption, consumption_commodity, shared_use,
valuation={}, extra={})`

Builds one period's plan. The first five arguments have no default. `consumption`,
`consumption_commodity` and `shared_use` accept `None`, which declares that the mechanism has no
such quantity (see [Absent fields](#absent-fields)).

### Physical layer

| Field | Type and shape | Meaning |
|---|---|---|
| `output` | float64, one entry per output entry of the economy (`n_outputs`) | How much of each output each producing unit makes, in the order of `economy.output_commodity`. Required. |
| `input_use` | float64, one entry per input entry of the economy (`n_inputs`) | How much of each input each producing unit uses, in the order of `economy.input_commodity`. Required. |
| `consumption` | float64, `n_consumers` rows by `k` columns, or `None` | Who gets how much of what: one row per consumer unit, one column per entry of `consumption_commodity`. |
| `consumption_commodity` | int64, `k` entries, or `None` | Which commodity each column of `consumption` is. |
| `shared_use` | float64, one entry per commodity, or `None` | Per commodity, the quantity the consumer units use in common, such as a park: one party using it does not reduce what another can use. It is a use, not a supply. 0 where nothing is used in common. |

Input use is stored, not recomputed from output. Where a technology allows substitution
between inputs, the input mix is a decision the mechanism made.

### Extension layer

| Field | Type | Meaning |
|---|---|---|
| `valuation` | mapping from text to float64 array | Prices and other valuations the mechanism computed. Every array must be float64; any other type is refused at construction, not converted. |
| `extra` | mapping from text to array | Physical quantities the fixed fields have no column for. Each array has one row per producing unit, per consumer unit or per commodity. |

Keys in `valuation` with a fixed meaning, each exported as a constant:

| Constant | Key | Shape | Meaning |
|---|---|---|---|
| `INDICATIVE_PRICE` | `"indicative_price"` | one per commodity | The price vector an iterative price mechanism reached. |
| `LABOR_VALUE` | `"labor_value"` | one per commodity | Labour time embodied per unit of each commodity. |
| `SHADOW_PRICE` | `"shadow_price"` | one per commodity | Dual variables of a linear program. |
| `INCOME` | `"income"` | one per consumer unit | Income per consumer unit. |
| `EXPENDITURE` | `"expenditure"` | one per consumer unit | Total expenditure per consumer unit this period, in the unit of `income`, including its part of anything used in common. |

A price key holds `NaN` for a commodity the mechanism leaves undefined. Any other key is
yours; its first dimension must be `n_units`, `n_consumers` or `n_commodities`.

Keys in `extra` with a fixed meaning:

| Constant | Key | Shape | Meaning |
|---|---|---|---|
| `EFFORT` | `"effort"` | one per producing unit | The effort each producing unit chose, where the production function has an effort factor. |
| `CONSUMER_DEMAND` | `"consumer_demand"` | one per commodity | What the consumer units asked for per commodity, as it entered the mechanism's material balance: a commodity used in common counts once for the whole society, every other commodity at its whole stated total. 0 where nobody asked for it. |

The Hahnel prefab writes more keys of its own; they are on
[Reference: Hahnel prefab](Reference-Hahnel#what-the-plan-carries).

### Example

A plan for the economy above: 50 bread, 30 cloth, a park of size 10 and 13 steel, with the
inputs the Leontief coefficients call for. Each consumer unit gets 25 bread and 15 cloth, and
the park is used in common.

```python
plan = Plan(
    output=np.array([50.0, 30.0, 10.0, 13.0]),
    input_use=np.array([10.0, 15.0, 25.0, 3.0, 18.0, 4.0, 3.0, 1.3, 5.2]),
    consumption=np.array([[25.0, 15.0], [25.0, 15.0]]),
    consumption_commodity=np.array([0, 1], dtype=np.int64),
    shared_use=np.array([0.0, 0.0, 10.0, 0.0, 0.0, 0.0]),
    valuation={LABOR_VALUE: np.array([0.58, 0.64, 0.3, 0.4, np.nan, np.nan])},
)
plan.validate(economy)
print(plan.absent_fields)
```

```text
()
```

## Checks

A plan is checked in two steps. Every failure raises `SchemaError`.

**At construction**, without an economy:

- `output` and `input_use` are not `None`;
- `consumption` and `consumption_commodity` are both `None` or both arrays;
- every `valuation` array is float64.

**`plan.validate(economy)`**, against the economy the plan is for:

- `output`, `input_use` and `shared_use` are float64 and as long as `n_outputs`, `n_inputs`
  and `n_commodities`;
- `consumption_commodity` is a one-dimensional int64 array of commodity numbers in range;
- `consumption` is float64 with `n_consumers` rows and one column per entry of
  `consumption_commodity`;
- the physical fields hold only finite numbers;
- each registered `valuation` key has its registered length; any other key has a first
  dimension of `n_units`, `n_consumers` or `n_commodities`;
- each `extra` array is a numpy array with a first dimension of `n_units`, `n_consumers` or
  `n_commodities`, and holds only finite numbers.

`run` does not call `validate`. The accessors below and `plan_differences` check the shapes they
need themselves.

<details>
<summary>Two failures and their messages: a short <code>output</code>, an integer valuation</summary>

```python
try:
    Plan(
        output=np.array([50.0, 30.0, 10.0]),
        input_use=plan.input_use,
        consumption=None,
        consumption_commodity=None,
        shared_use=None,
    ).validate(economy)
except SchemaError as error:
    print(error)
```

```text
Plan.output has 3 entries but the economy has 4 output entries
```

```python
try:
    Plan(
        output=plan.output,
        input_use=plan.input_use,
        consumption=None,
        consumption_commodity=None,
        shared_use=None,
        valuation={INDICATIVE_PRICE: np.array([1, 2, 3, 4, 5, 6])},
    )
except SchemaError as error:
    print(error)
```

```text
Plan.valuation['indicative_price']: expected a float64 array, got int64. A valuation is refused rather than converted, because converting it would hide that the mechanism computed the quantity in another type.
```

The array above holds integers. Write `np.array([1.0, 2.0, ...])`, or add
`dtype=np.float64`.

</details>

## Accessors

Totals by commodity are computed from the plan, not stored. Each accessor takes the economy
the plan is for and checks the plan's shape against it first.

| Method | Returns | Meaning |
|---|---|---|
| `total_output(economy)` | float64, one per commodity | `output` added up by commodity. A unit with joint products counts under each commodity it lists. |
| `total_input_use(economy)` | float64, one per commodity | `input_use` added up by commodity. |
| `total_consumption(economy)` | float64, one per commodity | `consumption` added up over consumer units and filed under the commodity of each column; 0 for a commodity with no column. Raises `PlanFieldAbsent` when the plan declares `consumption` absent. |
| `endowment_use(economy, resources)` | float64, one per commodity | Input use of the commodities in `resources`, 0 for every other commodity. |
| `absent_fields` | tuple of text | Property. The fields the plan declares absent, in the order `consumption`, `consumption_commodity`, `shared_use`. |

`resources` is a [declaration argument](Glossary): a one-dimensional int64 array of commodity
numbers, each listed once, naming the commodities you count as drawn from the endowment
rather than produced this period. The economy does not say which ones those are; you do. A
wrong declaration raises `ValueError` naming `resources`.

```python
print(plan.total_output(economy))
print(plan.total_input_use(economy))
print(plan.total_consumption(economy))
print(plan.endowment_use(economy, np.array([4, 5], dtype=np.int64)))
```

```text
[50. 30. 10. 13.  0.  0.]
[ 0.   0.   0.  13.  20.3 51.2]
[50. 30.  0.  0.  0.  0.]
[ 0.   0.   0.   0.  20.3 51.2]
```

## Absent fields

Passing `None` for `consumption` and `consumption_commodity`, or for `shared_use`, declares that
the mechanism has no such quantity. One that balances totals alone, for example, has no
consumption per consumer unit. The fields have no default, so leaving one out of the call is an
error from Python; absence is always something you write.

An accessor that needs an absent field raises `PlanFieldAbsent`, a subclass of `SchemaError`. It
does not answer 0, because a zero would enter a balance as a quantity the other side never
carried.

<details>
<summary>Example: a plan with every optional field absent, and the message</summary>

```python
totals_only = Plan(
    output=plan.output,
    input_use=plan.input_use,
    consumption=None,
    consumption_commodity=None,
    shared_use=None,
)
print(totals_only.absent_fields)
try:
    totals_only.total_consumption(economy)
except PlanFieldAbsent as error:
    print(error)
```

```text
('consumption', 'consumption_commodity', 'shared_use')
Plan.consumption is absent from this plan, and total_consumption needs it because it sums the consumption block over consumer units and files each column under the commodity that column stands for. If your mechanism has no such quantity, total_consumption does not apply to it; if it has one, pass it instead of None.
```

</details>

## `StatedPlan`, `AllocatedPlan` and `require_comparable`

`StatedPlan` and `AllocatedPlan` are subclasses of `Plan` with the same fields and checks.
They say what `consumption` holds:

| Class | `consumption` is | Produced by |
|---|---|---|
| `StatedPlan` | what the consumer units asked for | the Hahnel prefab's `HahnelBook2021` |
| `AllocatedPlan` | what the mechanism handed out to the consumer units | `reference_solution`, and the observed plan of `load_wiod` |
| `Plan` | either; the widest reading | anything that does not say |

**Signature:** `require_comparable(first, other) -> None`

Raises `ValueError` when one plan is a `StatedPlan` and the other an `AllocatedPlan`: a
difference between the two would be a difference in meaning, not in the economy. Two plans of
the same kind pass, and so does a plain `Plan` on either side. `compare_plans` uses this rule
and leaves `consumption` out of a comparison it refuses.

<details>
<summary>Example: one comparison that passes, one that is refused, and the message</summary>

```python
stated = StatedPlan(plan.output, plan.input_use, plan.consumption,
                    plan.consumption_commodity, plan.shared_use)
allocated = AllocatedPlan(plan.output, plan.input_use, plan.consumption,
                          plan.consumption_commodity, plan.shared_use)
require_comparable(stated, plan)
try:
    require_comparable(stated, allocated)
except ValueError as error:
    print(error)
```

```text
StatedPlan and AllocatedPlan are not comparable: consumption on a StatedPlan is what the consumer units asked for, and on an AllocatedPlan it is what the mechanism allocated to them. Subtracting one from the other reports a difference in meaning as if it were a difference in the economy. Compare two plans of the same kind, or either against a plain Plan.
```

</details>

## Arrays are read-only, and equality is identity

As on `Economy`, the plan keeps read-only views of the arrays you pass, and `==` between two
plans is true only for the same object.

Next: [Reference: Running a procedure](Reference-Running).
