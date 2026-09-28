# Reference: Hahnel prefab

This page describes `demplan.prefabs.hahnel`, the [prefab](Glossary) that runs the
participatory planning procedure of Hahnel (2021), *Democratic Economic Planning*, chapter 9:
the procedure `HahnelBook2021`, its price rule, the councils underneath it, the pieces of the
book's two-year experiments, the commodity-class helpers and the production function.
The model and formulas behind the procedure are stated in
[Mechanism: Hahnel (2021)](Mechanism-Hahnel-2021).

Before this page: [Reference: Loaders](Reference-Loaders).

## How to use this page

The examples run in order in one Python session, in a folder that holds `dep1ex01.clj.gz`
([Tutorial: First run](Tutorial-First-Run) shows how to download it). The whole page took
about two and a half minutes to run on the computer it was checked on.

```python
import numpy as np
from demplan import (
    check_homogeneity, input_use_on, load_dep1ex, run, run_periods, technology_margins,
)
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
```

A prefab is where a paper's theoretical commitments live: its behavioural equations, its
parameter values and its convergence rule. Using this one commits you to all of them.
`HahnelBook2021` is importable from `demplan.prefabs`; everything else on this page from
`demplan.prefabs.hahnel`.

## `HahnelBook2021`

**Signature:** `HahnelBook2021(threshold_pct=5.0, max_rounds=250, initial_price=700.0,
initial_rule_state=None, record_trajectory=False, price_rule=None)`

The procedure as a [`Procedure`](Reference-Running#the-procedure-interface). Each round every
worker council proposes output, effort and inputs at the current prices; every consumer
council states the bundle its entitlement buys at those prices; the facilitation board
measures each commodity's relative imbalance, `|2(supply − demand) / (supply + demand)|`, and
hands it to the price rule, which returns the next round's prices. The run stops at the first
round whose worst imbalance is below the threshold.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `threshold_pct` | float | 5.0 | The worst relative imbalance, in percent, at which the board declares the plan feasible. The book reports runs at 5 and at 3. |
| `max_rounds` | int | 250 | Round cap. |
| `initial_price` | float, or float64 array with one price per commodity | 700.0 | The price round one's proposals are made at. A number gives every commodity the same price (a cold start, the book's 700); an array continues from earlier prices (a warm start). Every price finite and above 0. |
| `initial_rule_state` | float64 array or `None` | `None` | The state the price rule receives in round one. `None` takes the rule's own starting state. |
| `record_trajectory` | bool | `False` | Keep one plan per round in `RunSummary.trajectory`. Divergence is checked either way. |
| `price_rule` | a price rule or `None` | `None` | Replaces the board's rule and leaves the councils as they are. `None` is `book_2021_rule`. |

The rule uses no randomness, so `seed` is accepted and ignored. `solve` raises `ValueError`
when `initial_price` or `initial_rule_state` is refused, naming the problem; the messages are
on [Reference: Errors](Reference-Errors#using-the-hahnel-prefab).

```python
result = run(HahnelBook2021(), economy, seed=0)
plan = result.plan
print(result.summary.rounds, result.summary.converged, result.summary.diverged)
print(type(plan).__name__)
print(hahnel.relative_imbalance(economy, plan).max())
print(input_use_on(economy, plan, hahnel.labor(economy)))
```

```text
12 True False
StatedPlan
0.04540233668879637
96539.33492170252
```

The run converged in 12 rounds, with every commodity's imbalance below 5%. The last line is
the plan's total labour input.

### What the plan carries

`HahnelBook2021` returns a `StatedPlan`: its `consumption` is what the consumer councils asked
for, not an allocation.

| Field or key | Meaning |
|---|---|
| `output`, `input_use` | The worker councils' proposals in the last round. |
| `consumption`, `consumption_commodity` | Each consumer council's stated demand for every commodity in its utility function that is not a public good. |
| `shared_use` | For each public good, the councils' stated level: the sum of their stated demands divided by the number of consumer councils. 0 for other commodities. |
| `valuation["indicative_price"]` | The price the last round's proposals were made at. |
| `valuation["next_indicative_price"]` | The price the rule returned in the last round: where the next round would start. Constant `hahnel.NEXT_INDICATIVE_PRICE`. |
| `valuation["income"]` | Each consumer council's entitlement. |
| `valuation["expenditure"]` | What each council's stated bundle costs at the prices it paid. |
| `extra["effort"]` | The effort each worker council chose. |
| `extra["consumer_demand"]` | The consumer councils' demand per commodity as it entered the round's balance. |
| `extra["price_rule_state"]` | The state the rule returned in the last round. Constant `hahnel.PRICE_RULE_STATE`. |

**Public goods.** A council facing a public good pays the listed price divided by the number
of consumer councils, and its stated demand counts once for the whole society. The two halves
cancel: under Cobb-Douglas utility with the whole entitlement spent, this rule changes none of
the numbers the plan reports.

### `relative_imbalance`

**Signature:** `hahnel.relative_imbalance(economy, plan) -> array`

Rebuilds each commodity's relative imbalance from a plan the councils made: supply is
`total_output` plus the endowment, demand is `total_input_use` plus
`extra["consumer_demand"]`. It is 0 where supply and demand are both 0, and infinity where
either is not finite. On a plan from `HahnelBook2021` it equals the imbalance the board
measured in the last round. Raises `ValueError` when the plan has no
`extra["consumer_demand"]`.

## The price rule

### `Book2021Rule` and `book_2021_rule`

`book_2021_rule` is an instance of `Book2021Rule`, the rule `HahnelBook2021` runs when given
none. It is the rule of the program that produced the book's tables, `csvgen.clj` in
`msszczep/pequod-cljs` at commit `71e44d3`. Per commodity, in round `k`, with `v_k` the
round's relative imbalance:

```text
base_k = 1.05 - 0.5 ** v_k
w_k    = max(0.001, min(base_k, |base_k * m_(k-1)|))
m_k    = min(v_k, 0.25),   m_(-1) = 0.25
```

The price falls by the share `w_k` where supply exceeds demand, rises by `w_k` where it falls
short, and stays where they are equal. The book's text (p. 181) states the step without the
one-round lag in `m` and without the floor of 0.001; the rule follows the program, because
the published round counts come from the program.

### Writing your own rule

A price rule is an object with two methods:

| Method | Meaning |
|---|---|
| `initial_state(n_commodities)` | Returns the state for round one: a float64 array whose first dimension is `n_commodities`. |
| `__call__(price, surplus, imbalance, state)` | Called once a round. The first three are one float per commodity: the price the proposals were made at, supply minus demand, and the relative imbalance. `state` is what the previous round returned. Returns `(next_price, next_state)`. |

The board carries the state from round to round, so a rule keeps nothing on itself and one
rule object can serve many runs. The four arguments are read-only copies; the board also
copies what the rule returns. `PriceRule` is the name of this interface.

**Signature:** `hahnel.stateless(price_function) -> StatelessPriceRule`

Wraps a function `(price, surplus, imbalance) -> next_price` into a rule whose state is all
zeros. `StatelessPriceRule` is a dataclass with one field, `price_function`, so a run
configuration records the function it wraps.

```python
def proportional_rule(price, surplus, imbalance):
    """Move every price by a fifth of its relative imbalance."""
    return price * (1 - 0.2 * np.sign(surplus) * imbalance)


mine = run(HahnelBook2021(price_rule=hahnel.stateless(proportional_rule)), economy, seed=0)
print(mine.summary.rounds, mine.summary.converged)
```

```text
30 True
```

## `CouncilModel`

**Signature:** `hahnel.CouncilModel(economy, threshold_pct, price_rule)`

The councils and the board without the loop: the part of the procedure that is the same
whatever price rule runs. Its methods `initial_state(initial_price, rule_state=None)`, `step`,
`converged` and `plan_of` are the four arguments [`iterate`](Reference-Running#iterate)
takes, so a procedure that wants a different loop can drive the councils itself.
`HahnelBook2021.solve` does exactly this.

The economy must label every unit `hahnel.TECHNOLOGY`, give every unit one output entry with
an `output_coefficient` of 1, and
carry `commodity_extra["hahnel_kind"]`, `unit_extra` keys `effort_c`, `effort_s`, `effort_k`
and `consumer_extra` keys `entitlement`, `utility_exponent`, `utility_exponent_commodity`, as
`load_dep1ex` writes them. The constructor raises `ValueError` naming what is missing.

## Two-year experiments

The book's two-year experiments run a year to the threshold, change the economy at random,
and plan year two starting from year one's last prices. Three functions give the pieces for
[`run_periods`](Reference-Running#run_periods).

### `perturb_exponents`

**Signature:** `hahnel.perturb_exponents(economy, plan, seed) -> Economy`

An evolution rule. Every entry of `input_coefficient` gains one of 0.000, 0.001, 0.002, 0.003,
0.004, and every entry of `consumer_extra["utility_exponent"]` gains one of −0.002, −0.001,
0.000, +0.001, +0.002, each drawn uniformly and independently from `rng(seed)`. These are the
sets the book gives (pp. 182–183). `unit_extra["effort_c"]` is not changed; `plan` is not
read. Returns a new economy with `period` one higher.

Raises `ValueError` when `consumer_extra` has no `"utility_exponent"`, or when an exponent
ends at 0 or below (none is clipped).

### `WarmStart`

**Signature:** `hahnel.WarmStart(threshold_pct=3.0, max_rounds=250, record_trajectory=False,
price_rule=None)`

A `next_procedure` for `run_periods`. Called with year one's plan, it returns a
`HahnelBook2021` whose `initial_price` is that plan's `valuation["next_indicative_price"]` and
whose `initial_rule_state` is its `extra["price_rule_state"]`, with the four fields passed on.
Raises `ValueError` when the plan lacks either key.

### `increasing_returns`

**Signature:** `hahnel.increasing_returns(economy, seed, share=0.2, increment=0.1) -> Economy`

Picks `ceil(share * n_units)` producing units at random (the first entries of
`rng(seed).permutation(n_units)`) and adds `increment` to every input coefficient of those
units. `period` and the effort exponent are not changed. Table 9.6 of the book reports runs in
which a fifth of the worker councils have increasing returns (p. 185). Raises `ValueError`
when `share` is not between 0 and 1 or `increment` is not finite.

### `real_gdp_growth`

**Signature:** `hahnel.real_gdp_growth(economy_1, plan_1, economy_2, plan_2) -> float`

Real GDP growth from year one to year two, in percent, as the book reports it. Only private
and public goods count. A good's quantity is `plan.total_output(economy)`, and its price is
`plan.valuation["next_indicative_price"]`. At a price vector `p`, growth is
`100 * (p·q2 − p·q1) / (p·q1)`; the result is the mean of the growth at year one's prices and
at year two's, the average the book's note 15 describes (p. 193).

Raises `ValueError` when the two economies differ in commodity count or in
`commodity_extra["hahnel_kind"]`, when either has no such labels, when either plan has no
`"next_indicative_price"`, or when year one's goods are worth 0 at either price vector.

### Example

```python
two_years = run_periods(
    economy,
    HahnelBook2021(threshold_pct=3.0),
    periods=2,
    seed=1,
    advance=hahnel.perturb_exponents,
    next_procedure=hahnel.WarmStart(),
    differences=False,
)
first, second = two_years.periods
print(first.result.summary.rounds, second.result.summary.rounds)
print(hahnel.real_gdp_growth(first.economy, first.result.plan,
                             second.economy, second.result.plan))
```

```text
19 10
2.581285093393911
```

The book's year-two figure is the first round below 5% in year two;
[Tutorial: Several periods](Tutorial-Several-Periods) shows how to read it from a trajectory.

```python
changed = hahnel.increasing_returns(economy, seed=1)
raised = changed.input_coefficient != economy.input_coefficient
print(len(np.unique(np.repeat(np.arange(economy.n_units), np.diff(economy.input_offsets))[raised])))
```

```text
6000
```

## Homogeneity checks

Two rescalings for [`check_homogeneity`](Reference-Checks-And-Residuals#check_homogeneity).
Both raise `TypeError` when the procedure is not a `HahnelBook2021`.

| Function | What it rescales | Tests |
|---|---|---|
| `hahnel.scale_starting_price(procedure, economy, factor)` | the initial price only | start-independence |
| `hahnel.scale_nominal_quantities(procedure, economy, factor)` | the initial price, every consumer council's `consumer_extra["entitlement"]` and every worker council's `unit_extra["effort_s"]` | homogeneity of degree zero |

`effort_s` is the scale of a worker council's disutility of effort. The council subtracts it
from the value of its output, so it is in the unit of account and counts as a nominal
quantity. The economy `scale_nominal_quantities` returns differs from the one passed in only in
those two arrays.

```python
check = check_homogeneity(HahnelBook2021(), economy, 0, hahnel.scale_nominal_quantities, 2.0)
print(check.rounds, check.rounds_rescaled)
print(dict(check.comparison.max_relative_difference))
```

```text
12 12
{'output': 2.443191838966953e-14, 'input_use': 2.7049941498762113e-14, 'consumption': 1.0691673970777473e-15, 'shared_use': 1.490328671605642e-15}
```

Doubling the three nominal quantities left the plan where it was: every field lies within
3e-14 relative of the original run, which is floating-point rounding, and both runs took 12
rounds. The report gives the numbers; whether a gap matters for your question is yours to
judge.

## Commodity classes

`load_dep1ex` writes each commodity's class into `commodity_extra["hahnel_kind"]`. The library
never reads that key; these helpers turn it into the int64 index arrays the library's
[declaration arguments](Glossary) take.

| Constant | Value | Meaning |
|---|---|---|
| `hahnel.PRIVATE_GOOD` | `"private_good"` | a good each consumer unit consumes on its own |
| `hahnel.PUBLIC_GOOD` | `"public_good"` | a good the consumer units use in common |
| `hahnel.INTERMEDIATE` | `"intermediate"` | a good produced and used as an input |
| `hahnel.NATURAL_RESOURCE` | `"natural_resource"` | a resource drawn from the endowment |
| `hahnel.LABOR` | `"labor"` | a kind of labour drawn from the endowment |

| Helper | Returns (commodity numbers, ascending) |
|---|---|
| `hahnel.private_goods(economy)` | the private goods |
| `hahnel.shared_goods(economy)` | the public goods: the ones for `shared=` and `shared_use` |
| `hahnel.intermediate_goods(economy)` | the intermediate goods |
| `hahnel.natural_resources(economy)` | the natural resources |
| `hahnel.labor(economy)` | the kinds of labour: the ones for `counted=` in `MinimizeLabor` |
| `hahnel.resources(economy)` | natural resources and labour together: the ones for `resources=` |
| `hahnel.bads(economy)` | an empty array: the model has no commodity with negative value |

Each helper except `bads` raises `ValueError` when the economy has no `hahnel_kind` column,
when the column is not text, or when it holds a label other than the five above.

```python
print(len(hahnel.private_goods(economy)), len(hahnel.shared_goods(economy)),
      len(hahnel.resources(economy)), hahnel.bads(economy))
```

```text
100 100 200 []
```

## Production function

`hahnel.TECHNOLOGY` is the label `"hahnel_cobb_douglas_effort"`: the production function
`Q = a * e**c * prod(x_j ** b_j)`, where `a` is `technology_scale`, `b_j` the unit's
`input_coefficient`, `x_j` its input use, `e` the effort in `plan.extra["effort"]` and `c` the
unit's `unit_extra["effort_c"]`. The effort factor is why plain Cobb-Douglas does not describe
these units.

`hahnel.technology()` returns the [technology](Reference-Checks-And-Residuals#building-a-technology)
for this label. The library does not read the label by itself; pass the technology in:

```python
margins = technology_margins(economy, plan, {hahnel.TECHNOLOGY: hahnel.technology()})
print(margins.computed.all(), abs(margins.margin).max())
print(technology_margins(economy, plan).missing)
```

```text
True 5.684341886080801e-13
{'hahnel_cobb_douglas_effort': 30000}
```

Without it, every unit is reported under `missing`. Its `margin` raises `ValueError` when the
plan has no `extra["effort"]`, when the economy has no `unit_extra["effort_c"]`, or when a
unit has more than one output entry.

Next: [Reference: Run configuration](Reference-Run-Configuration).
