# Reference: Running a procedure

The names that run a [coordination procedure](Glossary) and report how the run went.

| Name | What it does |
|---|---|
| [`Procedure`](#the-procedure-interface) | The interface a coordination procedure implements: one method, `solve(economy, seed) -> Plan` |
| [`run`](#run) | Runs a procedure on one period and returns a `RunResult` |
| [`RunResult`](#runresult), [`RunSummary`](#runsummary) | The plan, the round count and flags, the timing and the difference report of one run |
| [`iterate`](#iterate) | The loop tool: runs a procedure's loop so the library can count the rounds |
| [`split_seed`, `rng`](#seeds-split_seed-and-rng) | Derive sub-seeds and random generators from a run's one seed |
| [`run_periods`](#run_periods) | Runs a procedure over several periods, one `run` per period |
| [`PeriodsResult`, `PeriodResult`](#periodsresult-and-periodresult) | What `run_periods` returns |
| [`PeriodWarning`](#periodwarning) | Warns when an evolution rule does not advance `period` by one |
| [`Advance`, `NextProcedure`](#advance-and-nextprocedure) | Type-hint names for the evolution rule and the procedure builder |

Before this page: [Reference: Plan](Reference-Plan).

## How to use this page

The examples run in order in one Python session. The first block rebuilds the six-commodity
economy from [Reference: Economy](Reference-Economy): bread, cloth, a park, steel, land and
labour; four producing units; two consumer units.

<details>
<summary>Setup: the imports and the six-commodity economy the examples use</summary>

```python
import dataclasses
import warnings

import numpy as np
from demplan import (
    LEONTIEF, Economy, Plan, PeriodWarning, Procedure, iterate, rng, run, run_periods,
    split_seed,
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

## The `Procedure` interface

A coordination procedure is any Python object with one method:

**Signature:** `solve(economy, seed) -> Plan`

| Parameter | Type | Meaning |
|---|---|---|
| `economy` | `Economy` | The period to plan. Its arrays are read-only. |
| `seed` | int | A whole number from $`0`$ to $`2^{64} - 1`$. A procedure that uses randomness draws all of it from this number, so the same seed gives the same plan. A procedure that uses no randomness ignores it. |

It returns a `Plan` (or a `StatedPlan` or `AllocatedPlan`).

`Procedure` is the name of this interface. `isinstance(obj, Procedure)` is true for any object
with a `solve` method; you do not inherit from anything.

<details>
<summary>Example: a procedure that iterates to the gross output for a final demand</summary>

The procedure below finds the gross output that delivers a given final demand, by repeating
"output = inputs the current output needs + final demand" until the output stops changing. It
runs its loop through `iterate`, described [below](#iterate), so the library can count the
rounds.

```python
class GrossOutput:
    """Iterate output = input requirements + final demand until it stops changing."""

    def __init__(self, final_demand, tolerance=1e-9):
        self.final_demand = final_demand
        self.tolerance = tolerance

    def solve(self, economy, seed):
        owner = np.repeat(np.arange(economy.n_units), np.diff(economy.input_offsets))

        def input_use(output):
            return economy.input_coefficient * output[owner]

        def step(state):
            output, _ = state
            needed = np.bincount(economy.input_commodity, weights=input_use(output),
                                 minlength=economy.n_commodities) + self.final_demand
            return needed[economy.output_commodity], output

        def converged(state):
            output, previous = state
            return np.abs(output - previous).max() < self.tolerance

        def plan_of(state):
            output, _ = state
            return Plan(output=output, input_use=input_use(output), consumption=None,
                        consumption_commodity=None, shared_use=None)

        start = (np.zeros(economy.n_units), np.zeros(economy.n_units))
        result = iterate(lambda: start, step, converged, max_rounds=100, plan_of=plan_of)
        return plan_of(result.state)


procedure = GrossOutput(final_demand=np.array([50.0, 30.0, 10.0, 0.0, 0.0, 0.0]))
print(isinstance(procedure, Procedure))
```

```text
True
```

</details>

## `run`

**Signature:** `run(procedure, economy, seed, bads=None, price=None, differences=True) -> RunResult`

Calls `procedure.solve(economy, seed)`, times it, records the last loop the procedure drove
through `iterate`, and by default computes the [difference report](Reference-Checks-And-Residuals#plan_differences)
of the plan it returns.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `procedure` | object with `solve` | none | The coordination procedure. |
| `economy` | `Economy` | none | The period to plan. |
| `seed` | int | none | Passed to `solve` unchanged. |
| `bads` | int64 array or `None` | `None` | Commodities you count as [bads](Glossary); their prices are not checked for being negative. Passed to `plan_differences`. |
| `price` | text or `None` | `None` | The `valuation` key your prices are filed under. Without it the budget difference is not computed. Passed to `plan_differences`. |
| `differences` | bool | `True` | `False` skips the difference report; `RunResult.differences` is then `None` and the plan is not read. |

**Returns** a `RunResult`. The report is computed after the timing stops, so `wall_seconds` is
the time `solve` took.

**Raises** whatever `solve` raises, and the errors of `plan_differences`, among them
`SchemaError` when the plan does not fit the economy.

<details>
<summary>Example: one run of the gross-output procedure, and why its material balance is not computed</summary>

```python
result = run(procedure, economy, seed=0)
print(result.plan.output)
print(result.summary.rounds, result.summary.converged, result.summary.diverged)
print(result.summary.wall_seconds > 0, result.summary.trajectory is None)
print(result.differences.material_balance.why_not_computed)
```

```text
[50. 30. 10. 13.]
3 True False
True False
Plan.consumption and Plan.shared_use are declared absent, so use by consumer units is not known and supply minus use cannot be formed; output, input use and endowment are still reported
```

The last line says why supply minus use is not computed: this procedure plans output and
input use but declares consumption absent.

</details>

### `RunResult`

| Field | Type | Meaning |
|---|---|---|
| `plan` | `Plan` | What `solve` returned. |
| `summary` | `RunSummary` | How the run went. |
| `differences` | `PlanDifferences` or `None` | The difference report of the plan, or `None` when `differences=False`. |

### `RunSummary`

| Field | Type | Meaning |
|---|---|---|
| `rounds` | int or `None` | How many times the loop called `step`. `None` when the procedure did not use `iterate`. |
| `converged` | bool or `None` | Whether the loop's convergence test held before the round cap. `None` without `iterate`. |
| `diverged` | bool or `None` | Whether a plan in the loop held a value that is not a finite number (infinity or NaN). `None` without `iterate`, and `None` when the loop ran without `plan_of`, because the library saw no plan to check. |
| `wall_seconds` | float | Seconds `solve` took. |
| `trajectory` | list of `Plan` or `None` | One plan per round when the loop kept them; `None` otherwise. |

How to read the three flags together:

| `converged` | `diverged` | Meaning |
|---|---|---|
| `True` | `False` | The loop met its test with every plan finite. |
| `False` | `True` | A plan went non-finite; the loop stopped at that round. |
| `False` | `False` | The loop spent its round cap. The cap may be too low. |
| `True` or `False` | `None` | The loop ran without `plan_of`, so nobody checked for divergence. |
| `None` | `None` | The procedure did not use `iterate`. |

<details>
<summary>Several loops in one procedure, and runs nested inside another procedure</summary>

A procedure that calls `iterate` more than once is reported by its last loop. A `run` inside
another procedure's `solve` keeps its own loops out of the outer summary.

</details>

## `iterate`

**Signature:** `iterate(init, step, converged, max_rounds, plan_of=None, keep_trajectory=True) -> IterateResult`

Runs `state = init()`, then `state = step(state)` until `converged(state)` is true or
`max_rounds` rounds have run. The state is any Python object; the library never looks inside
it except through `plan_of`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `init` | function with no arguments | none | Returns the starting state. |
| `step` | function of the state | none | Returns the next state. One call is one round. |
| `converged` | function of the state | none | Returns true when the loop should stop. Tested after every `step`, never after `init`. |
| `max_rounds` | int | none | The round cap, at least 1. |
| `plan_of` | function of the state, or `None` | `None` | Turns a state into a `Plan`. With it, the loop checks every round's plan for values that are not finite and stops with `diverged=True` at the first one. |
| `keep_trajectory` | bool | `True` | With `plan_of`, whether to keep every round's plan. `False` still checks for divergence but keeps no plans. |

**Returns** an `IterateResult` with these fields:

- `state`: the last state;
- `rounds`: the number of `step` calls;
- `converged`: bool;
- `diverged`: bool, or `None` without `plan_of`;
- `trajectory`: list of plans, or `None` without `plan_of` or with `keep_trajectory=False`.

**Raises** `ValueError` when `max_rounds` is below 1:
`max_rounds must be at least 1, got <max_rounds>`.

Rounds count calls to `step`.

<details>
<summary>How rounds and divergence are counted</summary>

A starting state that already satisfies `converged` still costs one round. A published
"converged in 12 rounds" is reproduced as 12 calls to `step`.

The divergence check reads the physical fields the plan carries (`output`, `input_use`,
`consumption`, `shared_use`) and no others. A plan that declares `consumption` and
`shared_use` absent is checked on `output` and `input_use` alone.

</details>

<details>
<summary>Example: a loop that converges, and one that spends its round cap</summary>

```python
halving = iterate(
    init=lambda: 10.0,
    step=lambda x: x / 2 + 1,
    converged=lambda x: abs(x - 2) < 1e-6,
    max_rounds=100,
)
print(halving.rounds, halving.converged, halving.diverged, round(halving.state, 6))

capped = iterate(lambda: 10.0, lambda x: x / 2 + 1, lambda x: abs(x - 2) < 1e-6, max_rounds=5)
print(capped.rounds, capped.converged, capped.diverged)
```

```text
23 True None 2.000001
5 False None
```

The second loop spent its cap of 5 rounds. `diverged` is `None` in both because neither loop
had a `plan_of`.

</details>

## Seeds: `split_seed` and `rng`

A run has one seed. Everything inside it that needs randomness derives its own number from
that seed, so the whole run repeats from one number.

**Signature:** `split_seed(seed, n) -> list[int]`

Derives `n` sub-seeds from `seed` with the SplitMix64 generator. The first `k` numbers of
`split_seed(seed, n)` equal `split_seed(seed, k)`, so adding a component that needs one more
sub-seed does not change the ones already handed out.

| Parameter | Type | Meaning |
|---|---|---|
| `seed` | int | From $`0`$ to $`2^{64} - 1`$. A Python or numpy integer; `True` and `False` are refused. |
| `n` | int | How many sub-seeds, 0 or more. |

**Raises** `ValueError`:

- `seed must be an integer, got <type>`;
- `seed must be in [0, 2**64), got <seed>`;
- `n must not be negative, got <n>`.

**Signature:** `rng(seed) -> numpy.random.Generator`

The library's random generator for one seed: `numpy.random.default_rng(seed)`.

<details>
<summary>Example: sub-seeds of seed 7, and three draws from seed 0</summary>

```python
print(split_seed(7, 3))
print(split_seed(7, 2))
print(rng(0).random(3))
```

```text
[7191089600892374487, 309689372594955804, 16616101746815609346]
[7191089600892374487, 309689372594955804]
[0.63696169 0.26978671 0.04097352]
```

</details>

## `run_periods`

**Signature:** `run_periods(economy, procedure, periods, seed, advance=None,
next_procedure=None, check_period=True, bads=None, price=None, resources=None,
constraints=(), differences=True) -> PeriodsResult`

Runs `procedure` for several periods, one `run` per period, starting from `economy`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `economy` | `Economy` | none | The first period. |
| `procedure` | object with `solve` | none | The procedure for the first period, and for every period when `next_procedure` is not given. |
| `periods` | int | none | Number of periods, at least 1. |
| `seed` | int | none | From $`0`$ to $`2^{64} - 1`$. Every period's seeds come from it (see below). |
| `advance` | function or `None` | `None` | The [evolution rule](Glossary): `advance(economy, plan, seed) -> Economy`, called between two periods with the period's economy and plan. Without it every period solves the same economy (static mode). |
| `next_procedure` | function or `None` | `None` | `next_procedure(previous_plan) -> procedure`, called between two periods to build the next period's procedure, for example to start from the previous period's prices. Without it every period uses the same procedure object. |
| `check_period` | bool | `True` | With `advance`, warn with `PeriodWarning` when the new economy's `period` is not one more than the last. |
| `bads` | int64 array or `None` | `None` | Passed to every period's `run`. |
| `price` | text or `None` | `None` | Passed to every period's `run`. |
| `resources` | int64 array or `None` | `None` | Commodities whose input use draws on the first period's endowment; for the cross-period report. |
| `constraints` | collection of text | `()` | Names of cross-period quantities you treat as constraints of your study; repeated in the coverage table. |
| `differences` | bool | `True` | `False` skips both the per-period and the cross-period report. |

**Seeds.** `run_periods` calls `split_seed(seed, 2 * periods)`. Period $`i`$, counting from 0,
solves with sub-seed $`2i`$, and the evolution rule that makes period $`i + 1`$ gets sub-seed
$`2i + 1`$. A longer run repeats a shorter run's periods exactly.

`advance` and `next_procedure` are called only between two periods, $`\mathtt{periods} - 1`$
times each. An evolution rule must draw all its randomness from the seed it receives and keep
no random state between calls.

**Returns** a `PeriodsResult`.

**Raises**

- `ValueError` when `periods` is not an integer of at least 1
  (`periods must be an integer of at least 1, got <periods>`) or `seed` is out of range;
- `TypeError` when `advance` returns something other than an `Economy` or `next_procedure`
  returns an object without a `solve` method;
- whatever `solve`, `advance`, `next_procedure`, `run` and `period_differences` raise.

No partial result is returned.

<details>
<summary>When <code>resources</code> and <code>constraints</code> are checked</summary>

`resources` and `constraints` are checked against the first economy before the first period
runs, with `differences` on or off, so a wrong declaration fails before any solve.

</details>

### `PeriodsResult` and `PeriodResult`

`PeriodsResult` has two fields:

- `periods`: a tuple with one `PeriodResult` per period;
- `differences`: the cross-period report (`PeriodDifferences`, see
  [Reference: Checks and residuals](Reference-Checks-And-Residuals#period_differences)) or
  `None`.

| `PeriodResult` field | Type | Meaning |
|---|---|---|
| `index` | int | Position of the period, from 0. |
| `economy` | `Economy` | The economy this period solved, the same object the run used. |
| `result` | `RunResult` | What `run` returned for this period. |
| `solve_seed` | int | The seed passed to `solve`. |
| `advance_seed` | int or `None` | The seed passed to the evolution rule that made this period's economy; `None` for the first period and in static mode. |

### Example

<details>
<summary>Three periods with an evolution rule that adds 5% to the labour endowment</summary>

The evolution rule below adds 5% to the labour endowment each period and moves `period` on
by one:

```python
def more_labour(economy, plan, seed):
    endowment = np.array(economy.endowment)
    endowment[5] *= 1.05
    return dataclasses.replace(economy, period=economy.period + 1, endowment=endowment)


trajectory = run_periods(economy, procedure, periods=3, seed=7, advance=more_labour,
                         resources=np.array([4, 5], dtype=np.int64))
for period in trajectory.periods:
    print(period.index, period.economy.period, period.economy.endowment[5],
          period.result.summary.rounds, period.solve_seed == split_seed(7, 6)[2 * period.index])
print(trajectory.differences.cumulative_use)
print([row.name for row in trajectory.differences.coverage if row.computed])
```

```text
0 0 200.0 3 True
1 1 210.0 3 True
2 2 220.5 3 True
[[ 20.3  51.2]
 [ 40.6 102.4]
 [ 60.9 153.6]]
['cumulative_resource_use', 'consumer_unit_count']
```

`cumulative_use` has one row per period and one column per commodity in `resources`: land and
labour used up to and including that period.

</details>

### `PeriodWarning`

`PeriodWarning` is a `UserWarning`. It is issued, not raised, when an evolution rule returns
an economy whose `period` is not one more than the last one's; the run continues with the
economy as returned. `check_period=False` turns it off.

<details>
<summary>Example: an evolution rule that forgets to advance <code>period</code></summary>

```python
def forgets_period(economy, plan, seed):
    return dataclasses.replace(economy, endowment=np.array(economy.endowment))


with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    run_periods(economy, procedure, periods=2, seed=7, advance=forgets_period)
print(caught[0].category.__name__)
print(caught[0].message)
```

```text
PeriodWarning
advance returned an economy with period 0, expected 1; pass check_period=False to silence this warning
```

</details>

### `Advance` and `NextProcedure`

`Advance` and `NextProcedure` are the names of the two function shapes above, for type hints:

- `Advance` is `(economy, plan, seed) -> Economy`;
- `NextProcedure` is `(previous_plan) -> Procedure`.

Any function or object you can call that way fits; `isinstance` works as it does for
`Procedure`. The Hahnel prefab ships one of each: `perturb_exponents` and `WarmStart`
([Reference: Hahnel prefab](Reference-Hahnel)).

Next: [Reference: Reference solution](Reference-Reference-Solution).
