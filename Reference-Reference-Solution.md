# Reference: Reference solution

The names that compute the [reference solution](Glossary): the best plan a linear program finds
for an economy under an objective you declare.

| Name | What it does |
|---|---|
| [`reference_solution`](#reference_solution) | Solves the linear program and returns a `ReferenceResult` |
| [`ReferenceInfeasible`](#referenceinfeasible) | Raised when the program has no optimum |
| [`MinimizeLabor`](#minimizelabor) | Objective: meet a floor on final consumption with the least labour |
| [`MaximizeWeightedConsumption`](#maximizeweightedconsumption) | Objective: maximise a weighted sum of final consumption |
| [`Objective`](#writing-your-own-objective) | The interface for writing your own objective |
| [`ReferenceProcedure`](#referenceprocedure) | `reference_solution` as a procedure you can pass to `run` |
| [`linearize`](#linearize) | Turns a Cobb-Douglas economy into a Leontief one at a plan's input ratios |
| [`leontief`, `cobb_douglas`, `unit_of_input`, `segment_sum`](#helpers-in-demplantools) | Closed-form technology helpers in `demplan.tools` |

Before this page: [Reference: Running a procedure](Reference-Running).

## How to use this page

The examples run in order in one Python session. The first block rebuilds the six-commodity
economy from [Reference: Economy](Reference-Economy): commodities 0 to 5 are bread, cloth, a
park, steel, land and labour; land (100) and labour (200) are the only endowments.

<details>
<summary>Setup: the imports and the six-commodity economy the examples use</summary>

```python
import dataclasses

import numpy as np
from demplan import (
    COBB_DOUGLAS, LEONTIEF, Economy, MaximizeWeightedConsumption, MinimizeLabor, Objective,
    Plan, ReferenceInfeasible, ReferenceProcedure, reference_solution, run,
)
from demplan.tools import cobb_douglas, leontief, segment_sum, unit_of_input
from demplan.tools.linearize import linearize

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

## What the reference solution computes

The reference solution is a benchmark: the best plan that exists under the economy's
technology and the objective you state, so that the distance between a mechanism's plan and
this one can be measured. It is not a market outcome and not a claim about what a planning
board could compute.

It is a linear program with these variables:

- one per producing unit: how many times the unit runs. One run uses `input_coefficient` of
  each input and yields `output_coefficient` of the unit's output;
- one per commodity the objective declares final consumption of.

It has one constraint per commodity:

```math
\text{output} + \text{endowment} - \text{input use} - \text{final consumption} \;\ge\; 0
```

Every variable is 0 or more; a floor on final consumption raises that bound. The constraint is
"at least", so a commodity may be left over at the end of the period (free disposal). There are
no prices, budgets or behavioural equations. The solver is HiGHS, called through SciPy.

> [!NOTE]
> Built into this program, and not reported with its result: Leontief technology, constant
> returns to scale, a closed economy, non-negative quantities and free disposal.

## `reference_solution`

**Signature:** `reference_solution(economy, objective) -> ReferenceResult`

Solves the linear program above for `economy` under `objective`.

| Parameter | Type | Meaning |
|---|---|---|
| `economy` | `Economy` | Every unit labelled `LEONTIEF` and with exactly one output entry. |
| `objective` | an objective | What to optimise and how to share final consumption among consumer units. The library has no default. |

**Returns** a `ReferenceResult`, a named tuple with three fields:

| Field | Type | Meaning |
|---|---|---|
| `plan` | `AllocatedPlan` | The optimal plan. `output` is $`\text{runs} \times \text{output coefficient}`$, `input_use` is $`\text{input coefficient} \times \text{runs}`$, `consumption` and `shared_use` come from the objective's `allocate`, and `valuation["shadow_price"]` holds the shadow prices. |
| `objective_value` | float | The value the objective reached, with the sign you declared: total labour for a minimisation, the weighted sum for a maximisation. |
| `status` | text | Always `"optimal"`. Any other outcome raises. |

**Shadow prices.** One per commodity: how much one more unit of that commodity's endowment
would improve the objective. Under `MinimizeLabor` that is the labour saved; under
`MaximizeWeightedConsumption` the weighted consumption gained.

<details>
<summary>Edge cases: small negative quantities, shadow prices near zero or missing</summary>

**Small negative quantities.** The plan's quantities can be slightly below zero, of the order
of 1e-14, within the solver's tolerance. If you pass them on to a declaration that refuses
negative entries, such as the `targets` of `MinimizeLabor`, clip them at zero first, for
example with `np.maximum(quantities, 0.0)`.

**Shadow prices.** Values within 1e-12 of zero are written as 0. The entries are `NaN` when
the solver reports no dual values.

</details>

**Raises**

- `ValueError` when a unit is not labelled `LEONTIEF`:
  `reference_solution needs Leontief technology, every unit labelled 'leontief', but unit <unit> carries technology_kind '<label>'; convert the economy with demplan.tools.linearize.linearize first`
- `ValueError` when a unit has more than one output entry:
  `the reference solution needs exactly one output entry per producing unit, but unit <unit> has <entries>; joint products are not supported by the reference solution yet`
- `ValueError` when the objective does not fit the economy (messages on
  [Reference: Errors](Reference-Errors#using-the-reference-solution));
- `ReferenceInfeasible` when the program has no optimum:
  `the reference program for <objective name> has no optimum: <solver message>`.

<details>
<summary>Example: the least labour that delivers 50 bread, 30 cloth and a park of 10</summary>

```python
labour_minimum = MinimizeLabor(
    targets=np.array([50.0, 30.0, 10.0, 0.0, 0.0, 0.0]),
    counted=np.array([5], dtype=np.int64),
    shared=np.array([2], dtype=np.int64),
)
optimum = reference_solution(economy, labour_minimum)
print(optimum.status, optimum.objective_value, type(optimum.plan).__name__)
print(optimum.plan.output)
print(optimum.plan.consumption, optimum.plan.consumption_commodity)
print(optimum.plan.shared_use)
print(optimum.plan.valuation["shadow_price"])
```

```text
optimal 51.2 AllocatedPlan
[50. 30. 10. 13.]
[[25. 15.]
 [25. 15.]] [0 1]
[ 0.  0. 10.  0.  0.  0.]
[0.58 0.64 0.3  0.4  0.   0.  ]
```

Delivering 50 bread, 30 cloth and a park of 10 at least labour takes 51.2 units of labour.
Each consumer unit gets half the bread and cloth; the park goes to `shared_use` whole. The
shadow prices of the four produced goods are the labour saved if one more unit of each were
available without producing it. Land and labour are not scarce at this floor, so their shadow
prices are 0.

</details>

### `ReferenceInfeasible`

A subclass of `RuntimeError`. The program is infeasible, unbounded, or the solver stopped
without an optimum.

Unbounded is the usual one on a first attempt: some commodity can be produced without inputs
while the objective rewards it. See the `linearize` example [below](#linearize) for one way to
get there.

## Objectives

An objective answers two questions: what the program optimises, and who gets the final
consumption it chooses. Both are theoretical commitments, which is why the library has no
default.

### `MinimizeLabor`

**Signature:** `MinimizeLabor(targets, counted, shared=None)`

Meet a floor on final consumption while using the least labour.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `targets` | float array, one per commodity | none | The floor on final consumption of each commodity. Every entry finite and 0 or more. Consumption above the floor is neither rewarded nor penalised. |
| `counted` | int64 array | none | The commodities whose input use the objective adds up, at least one: which commodities are labour is your statement. A [declaration argument](Glossary). |
| `shared` | int64 array or `None` | `None` | Commodities consumer units use in common. They go to `shared_use` whole. `None` means none. |

Its `name` is `"minimize_labor"`. The final consumption goes to consumer units by an equal
split: each commodity with a positive target that is not in `shared` becomes a column of
`consumption`, and each consumer unit gets the total divided by the number of consumer units.

Commodities outside `counted` cost nothing in this objective; the material balance limits
them. Adopting it takes the side of counting labour as the only cost.

**Raises** `ValueError`:

- at construction, when a target is not finite or is negative, when `counted` or `shared` is
  not a one-dimensional int64 array of distinct commodity numbers, or when `counted` is empty;
- from `reference_solution`, when `targets` is not one entry per commodity or an index is out
  of range.

### `MaximizeWeightedConsumption`

**Signature:** `MaximizeWeightedConsumption(weights, split="equal", shared=None)`

Maximise a weighted sum of final consumption, then split it equally.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `weights` | float array (one per commodity) or mapping from commodity number to weight | none | How much one more unit of each commodity is worth relative to another. Every weight finite. A negative weight is accepted as a penalty. |
| `split` | text | `"equal"` | How the result is shared out. Only `"equal"` exists. |
| `shared` | int64 array or `None` | `None` | As on `MinimizeLabor`. |

Its `name` is `"maximize_weighted_consumption"`. The consumption columns are the commodities
with a non-zero weight that are not in `shared`.

**Raises** `ValueError` for:

- a `split` other than `"equal"`: `split: <split> is not implemented, only 'equal' is`;
- a weight that is not finite;
- the same index errors as `MinimizeLabor`.

<details>
<summary>Example: weights 1, 2 and 0.5 on bread, cloth and the park</summary>

```python
welfare = MaximizeWeightedConsumption(weights={0: 1.0, 1: 2.0, 2: 0.5},
                                      shared=np.array([2], dtype=np.int64))
best = reference_solution(economy, welfare)
print(best.objective_value, best.plan.output)
print(best.plan.valuation["shadow_price"])
```

```text
625.0 [  0.   312.5    0.    31.25]
[1.    2.    0.5   1.25  0.    3.125]
```

With these weights and 200 units of labour, the optimum puts everything into cloth. The shadow
price of labour, the last entry, is the weighted consumption one more unit of labour would
add.

</details>

### Writing your own objective

An objective is any object with:

| Member | Meaning |
|---|---|
| `name` | Text that names the objective in a run's records. Keep it stable. |
| `weights(economy)` | Returns one float per commodity: the coefficient on final consumption. The reference solution calls it first; raise `ValueError` here if the objective cannot apply to the economy. |
| `allocate(economy, aggregate)` | Takes the total final consumption per commodity and returns `(consumption, consumption_commodity, shared_use)`, shaped for a `Plan`. |

To make it a minimisation instead, give it two attributes:

- `final_demand_lower_bound`: the floor, one float per commodity;
- `counted_commodities`: an int64 array of the commodities whose input use is minimised.

`weights` then returns zeros. The reference solution recognises a minimisation by these two
attributes, not by the class, and refuses an object that has one without the other.

`Objective` is the name of this interface; `isinstance(obj, Objective)` is true for any
object with those members.

<details>
<summary>What the reference solution checks on your objective, and how declarations are copied</summary>

The reference solution checks the floor (finite, not negative), the weights (finite) and the
counted commodities (at least one, each in range and listed once) of your objective as it
checks its own.

An objective keeps its own read-only copy of every declaration you give it (weights, targets,
`counted`, `shared`), so changing your array or mapping afterwards changes nothing the
objective reports.

</details>

## `ReferenceProcedure`

**Signature:** `ReferenceProcedure(objective)`

`reference_solution` as a [procedure](Reference-Running#the-procedure-interface), so you can
pass it to `run`, `run_periods` and `check_determinism`. Its `solve(economy, seed)` returns
`reference_solution(economy, objective).plan`. The linear program uses no randomness, so the
seed is accepted and ignored.

<details>
<summary>Example: the labour minimum through <code>run</code></summary>

```python
result = run(ReferenceProcedure(labour_minimum), economy, seed=0)
print(result.plan.output, result.summary.rounds)
print(result.differences.material_balance.difference)
```

```text
[50. 30. 10. 13.] None
[  0.    0.    0.    0.   79.7 148.8]
```

`rounds` is `None` because the linear program does not run through `iterate`. The material
balance shows the land and labour left unused.

</details>

## `linearize`

**Signature:** `demplan.tools.linearize.linearize(economy, plan) -> Economy`

Returns the same economy with every unit's technology replaced by the input ratios the plan
chose:

- each `input_coefficient` becomes that input's `input_use` divided by the unit's `output`;
- every `technology_kind` becomes `LEONTIEF`;
- every `technology_scale` and `output_coefficient` becomes 1.

Everything else, including the three `extra` bags, is carried over.

> [!NOTE]
> This carries a heavy theoretical commitment: it declares that the input mix one mechanism
> chose at its prices *is* the technology. Under Cobb-Douglas a different price vector gives a
> different mix and so a different linearised economy. Report the linearisation with any
> comparison built on it.

A unit that produced nothing gets zero coefficients, which reads as "this unit needs no
inputs". In the returned economy such a unit produces its output from nothing, and a
reference solution that rewards that output is unbounded. Drop idle units, or give them
coefficients of your own, before optimising.

**Raises**

- `ValueError` when a unit has more than one output entry, when a unit's output is negative
  (`linearize: unit <unit> has negative output <value>, which has no reading as a technology`),
  or when a ratio is too large for a float64;
- `SchemaError` when the plan does not fit the economy.

<details>
<summary>Example: an idle park unit makes the linearised program unbounded</summary>

The example linearises a Cobb-Douglas version of the economy on a plan in which the park
unit (unit 2) produced nothing, then asks for as much park as possible:

```python
cobb_douglas_economy = dataclasses.replace(economy, technology_kind=[COBB_DOUGLAS] * 4)
anchor = Plan(
    output=np.array([50.0, 30.0, 0.0, 13.0]),
    input_use=np.array([10.0, 15.0, 25.0, 3.0, 18.0, 0.0, 0.0, 1.3, 5.2]),
    consumption=None, consumption_commodity=None, shared_use=None,
)
linear = linearize(cobb_douglas_economy, anchor)
print(linear.technology_kind, linear.input_coefficient)
try:
    reference_solution(linear, MaximizeWeightedConsumption(weights={2: 1.0}))
except ReferenceInfeasible as error:
    print(error)
```

```text
['leontief' 'leontief' 'leontief' 'leontief'] [0.2 0.3 0.5 0.1 0.6 0.  0.  0.1 0.4]
the reference program for maximize_weighted_consumption has no optimum: The problem is unbounded. (HiGHS Status 10: model_status is Unbounded; primal_status is Feasible)
```

</details>

## Helpers in `demplan.tools`

The `leontief` and `cobb_douglas` functions carry a commitment to one production function
each, which is why they are tools. `unit_of_input` and `segment_sum` only deal with the flat
input layout. The `_flat` functions refuse a unit with more than one output entry with
`ValueError`.

| Function | Returns |
|---|---|
| `leontief.input_requirements(coefficients, output)` | The inputs one unit needs for a given output: $`\text{coefficients} \times \text{output}`$. |
| `leontief.input_requirements_flat(economy, output)` | The inputs every unit needs for its given output (one number per unit), aligned with `economy.input_commodity`. |
| `cobb_douglas.cost_minimizing_inputs(exponents, scale, output, input_prices)` | The cheapest input bundle of one Cobb-Douglas unit for a given output at given input prices. |
| `cobb_douglas.cost_minimizing_inputs_flat(economy, output, input_prices)` | The same for every unit at once; `input_prices` is one price per commodity. The result is aligned with `economy.input_commodity`. |
| `unit_of_input(economy)` | For every entry of the flat input arrays, the unit that owns it. |
| `segment_sum(economy, values, owner=None)` | Adds one value per input entry into one value per unit. Pass `owner` to reuse the result of `unit_of_input`. |

The dep1ex production function has an effort factor, so `cost_minimizing_inputs` does not
give the bundle the Hahnel councils choose. It gives the bundle for the same output without
an effort factor.

<details>
<summary>Example: input requirements, input owners, coefficient sums and a Cobb-Douglas bundle</summary>

```python
print(leontief.input_requirements_flat(economy, np.array([50.0, 30.0, 10.0, 13.0])))
print(unit_of_input(economy))
print(segment_sum(economy, economy.input_coefficient))
print(cobb_douglas.cost_minimizing_inputs(np.array([0.3, 0.5]), 1.0, 10.0, np.array([1.0, 2.0])))
```

```text
[10.  15.  25.   3.  18.   4.   3.   1.3  5.2]
[0 0 0 1 1 2 2 3 3]
[1.  0.7 0.7 0.5]
[19.92912719 16.60760599]
```

The third line is the sum of each unit's input coefficients.

</details>

Next: [Reference: Checks and residuals](Reference-Checks-And-Residuals).
