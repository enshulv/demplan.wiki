# Tutorial: Writing your own procedure

This page shows how to write a coordination procedure of your own and run it with demplan. Each
step saves one or two scripts in the `my-research` folder:

| Section | What you do | You save |
|---|---|---|
| [The Python this page uses](#the-python-this-page-uses) | Learn classes and methods, the part of Python a procedure needs | `python_classes.py` |
| [The interface](#the-interface) | See the one method demplan asks of a procedure | |
| [A first procedure](#a-first-procedure) | Write a first procedure in twenty lines | `first_procedure.py` |
| [An iterative procedure](#an-iterative-procedure) | Turn it into an iterative one that the library can watch round by round | `quantity_iteration.py`, `run_quantity_iteration.py` |
| [When the loop does not settle](#when-the-loop-does-not-settle) | Tell a round cap that ran out from numbers that blew up | `limits.py` |
| [Using the seed](#using-the-seed) | Give it a random starting point drawn from the seed, and check that it gives the same plan every time it gets the same seed | `check_seed.py`, `unseeded.py` |
| [Settings that survive into the record](#settings-that-survive-into-the-record) | Two habits that make a procedure easier to record | |
| [Checklist for your own procedure](#checklist-for-your-own-procedure) | Four checks before you report results | |

**Before this page:** [Tutorial: Building your own economy](Tutorial-Building-Your-Own-Economy).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing#each-time-you-come-back).

- The scripts here import `my_economy.py` from the last page, so it has to be in the `my-research`
  folder.
- Save each script below in that folder and run it with `python <name>.py`.

## The Python this page uses

In Python a procedure is a class. This section teaches the four things you need to write one: a
class, a method, `self`, and the line `@dataclasses.dataclass(frozen=True)` that stands above each
class on this page.

It uses a small example from outside planning, a flat income tax, so that the Python is the only
new thing. Save this as `python_classes.py`:

```python
import dataclasses


@dataclasses.dataclass(frozen=True)
class FlatTax:
    """A tax on the part of an income above an allowance."""

    rate: float
    allowance: float = 0.0

    def due(self, income):
        taxable = max(income - self.allowance, 0.0)
        return self.rate * taxable


plain = FlatTax(rate=0.2)
generous = FlatTax(rate=0.2, allowance=10000.0)
print(plain)
print(generous)
print("tax on 30000:", plain.due(30000.0), "and", generous.due(30000.0))

try:
    plain.rate = 0.3
except dataclasses.FrozenInstanceError as error:
    print("FrozenInstanceError:", error)
```

```sh
python python_classes.py
```

```text
FlatTax(rate=0.2, allowance=0.0)
FlatTax(rate=0.2, allowance=10000.0)
tax on 30000: 6000.0 and 4000.0
FrozenInstanceError: cannot assign to field 'rate'
```

What each part does:

**A [class](Glossary#class)** is a template for objects of one kind. `class FlatTax:` starts the
template, and the indented lines below it are its contents.

`FlatTax(rate=0.2)` builds one object from the template, and
`FlatTax(rate=0.2, allowance=10000.0)` builds a second one with other settings. The script names
them `plain` and `generous`.

**Fields.** `rate: float` and `allowance: float = 0.0` are the settings every `FlatTax` object
carries. Each line gives a name, a colon and the kind of value the field is meant to hold:

- `float` is a number with decimals;
- `int` a whole number;
- `tuple` a fixed list such as `(60.0, 5.0)`;
- `bool` `True` or `False`.

Python does not check that kind. The line's job is to declare the field.

`= 0.0` is a default: `FlatTax(rate=0.2)` leaves `allowance` out, so it is 0.0. A field without a
default has to be given each time.

**A [method](Glossary#method)** is a [function](Glossary#function) defined inside a class:
`def due(self, income):`. You call it on an object, with a dot: `plain.due(30000.0)`.
[Tutorial: Several periods](Tutorial-Several-Periods#writing-your-own-evolution-rule) explains
`def`, the indented body and `return`.

**`self`** is the object the method was called on. When you write `generous.due(30000.0)`, Python
passes `generous` as `self` and 30000.0 as `income`. So `self.allowance` is 10000.0 and the tax is
$`0.2 \times 20000 = 4000.0`$.

You write `self` as the first name in every method's brackets, and you leave it out when you call
the method. demplan calls your procedure's method the same way: `run` writes
`procedure.solve(economy, seed)`, and `self` is your procedure with its settings.

**The line `@dataclasses.dataclass(frozen=True)`** is a decorator: a line that starts with `@`,
stands directly above a class, and hands the class to a function that adds to it.

`dataclasses.dataclass` reads the field lines and writes the rest of the class for you: building
an object from the fields you name, and printing it as `FlatTax(rate=0.2, allowance=0.0)`. A class
built this way is a [dataclass](Glossary#dataclass).

`frozen=True` forbids changing a field after the object is built, which is why
`plain.rate = 0.3` fails. To get a changed copy, use `dataclasses.replace(plain, rate=0.3)`, as for
an `Economy`.

<details>
<summary>A class without the decorator line</summary>

A class can also be written without the decorator line. The tutorial does that once, for a class
with no settings: `BadHarvest` on [Tutorial: Checking your mechanism](Tutorial-Checking-Your-Mechanism),
which you build with empty brackets, `BadHarvest()`.

</details>

## The interface

A [coordination procedure](Glossary#coordination-procedure) is the part of a planning mechanism
that turns an economy into a plan: the part you study.

demplan asks one thing of it. It is an object with a method `solve` that takes an economy and a
seed and returns a `Plan`:

```text
solve(economy, seed) -> Plan
```

Nothing else is required. You do not register the procedure with the library or add it to the
library's code. Any object with such a method gets:

- the data model;
- `run`;
- the round count;
- the seed tools;
- the difference reports;
- the determinism check.

This page writes procedures as **dataclasses**, like `FlatTax` above: the procedure's settings are
its fields, and its `solve` is a method. Two things make this the right shape here: the settings
show up when you print the object, and [Tutorial: Reproducible results](Tutorial-Reproducible-Results)
records them in the run's configuration file without any work from you.

## A first procedure

The simplest plan anybody could propose: every unit makes exactly what the consumer units request
of its output, and nothing more.

This plan ignores that production itself uses inputs. That is the point: the library will show the
shortfall.

The consumer units' requests are a setting of the procedure. North asks for 60 grain and 5 steel,
south for 40 grain and 5 steel. Save this as `first_procedure.py`:

```python
import dataclasses

import numpy as np
from demplan import Plan, run
from demplan.tools import unit_of_input
from my_economy import economy


@dataclasses.dataclass(frozen=True)
class ProduceWhatIsRequested:
    """Every unit makes exactly what the consumer units request of its output."""

    requests: tuple  # one row per consumer unit, one column per commodity in goods
    goods: tuple     # the commodities the consumer units request

    def solve(self, economy, seed):
        requests = np.array(self.requests)
        goods = np.array(self.goods, dtype=np.int64)
        final = np.zeros(economy.n_commodities)
        final[goods] = requests.sum(axis=0)

        output = final[economy.output_commodity] / economy.output_coefficient
        input_use = economy.input_coefficient * output[unit_of_input(economy)]
        return Plan(
            output=output,
            input_use=input_use,
            consumption=requests,
            consumption_commodity=goods,
            shared_use=np.zeros(economy.n_commodities),
        )


procedure = ProduceWhatIsRequested(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))
result = run(procedure, economy, seed=0)

print("output:", result.plan.output.round(2).tolist())
print("rounds:", result.summary.rounds, "| converged:", result.summary.converged)
print("supply minus use:", result.differences.material_balance.difference.round(2).tolist())
```

```sh
python first_procedure.py
```

```text
output: [100.0, 10.0]
rounds: None | converged: None
supply minus use: [-10.0, -21.0, 942.0]
```

`requests: tuple` and `goods: tuple` are the procedure's two settings.
`ProduceWhatIsRequested(requests=..., goods=(0, 1))` builds the procedure with them, and inside
`solve` they are `self.requests` and `self.goods`. The `#` after each field starts a comment.

What the output says:

- `rounds: None`: the procedure computed its plan in one step, and the library saw no loop, so it
  has no round count to report. `None` means "not known", which is different from zero.
- `supply minus use` is the material balance from [Tutorial: Reading a plan](Tutorial-Reading-A-Plan),
  per commodity. Grain is 10 short and steel 21 short, because the farm and the steelworks use
  grain and steel that nobody produced. 942 hours of labour are left over.

<details>
<summary>How <code>solve</code> builds the plan, field by field</summary>

- `final` is the total request per commodity: 100 grain, 10 steel, 0 labour.
- `output` has one entry per output entry of the economy. `final[economy.output_commodity]` picks,
  for each unit, the request for the commodity it makes. Dividing by `output_coefficient` turns a
  quantity of the commodity into a level of activity. Both coefficients are 1 here.
- `input_use` has one entry per input entry. `unit_of_input(economy)` says which unit owns each
  input entry, so `output[unit_of_input(economy)]` repeats each unit's output once per input.
  Multiplying by the coefficient gives the quantity used.
- `consumption` is who gets what: one row per consumer unit, one column per commodity listed in
  `consumption_commodity`.
- `shared_use` is what the consumer units use in common, zero here.

</details>

## An iterative procedure

The shortfall has a fix that planners could compute by hand: make what is requested, see what that
production needs as inputs, add it, and repeat until the numbers stop changing. In round $`k`$:

```math
\text{output}_k = \text{requests} + \text{inputs used by output}_{k-1}
```

Each repetition is a [round](Glossary#round). In this economy the numbers settle, because each
unit needs less than one unit of inputs per unit it produces.

You could write the repetition as a Python loop. Writing it with `demplan.iterate` instead lets the
library count the rounds, stop at a cap and notice when the numbers blow up.

`iterate` takes four functions and a cap:

| Argument | Your function | Here |
|---|---|---|
| `init` | Returns the starting state | Output zero everywhere |
| `step` | Takes a state, returns the next state | $`\text{output}_k`$ from the formula above: requests plus what the last round's output used |
| `converged` | Takes a state, returns `True` when you want to stop | The largest change in output is below a tolerance |
| `max_rounds` | The most rounds to run | 1000 |
| `plan_of` (optional) | Takes a state, returns it as a `Plan` | The plan of that output |

The **state** is whatever your procedure needs to carry from one round to the next. The library
never looks inside it. Here it is a pair: the output and the largest change in the last round.

`plan_of` is optional, but it is how the library sees your rounds. With it, `iterate` turns every
round's state into a plan. It stops the moment a plan holds a value that is not a finite number,
`inf` or `nan`, and reports `diverged=True` ([diverged](Glossary#diverged)). Without `plan_of`, the
library cannot tell, and `diverged` is `None`.

Save the procedure in a file of its own, `quantity_iteration.py`, so the next pages can import it:

```python
import dataclasses

import numpy as np
from demplan import Plan, iterate, rng
from demplan.tools import unit_of_input


@dataclasses.dataclass(frozen=True)
class QuantityIteration:
    """Raise output round by round until it covers the requests and its own inputs.

    Each round, every unit produces what the consumer units request of its output plus
    what all units used of it as an input in the round before. Assumes one output entry
    per unit.
    """

    requests: tuple  # one row per consumer unit, one column per commodity in goods
    goods: tuple     # the commodities the consumer units request
    tolerance: float = 1e-9
    max_rounds: int = 1000
    random_start: bool = False

    def solve(self, economy, seed):
        requests = np.array(self.requests)
        goods = np.array(self.goods, dtype=np.int64)
        final = np.zeros(economy.n_commodities)
        final[goods] = requests.sum(axis=0)
        owner = unit_of_input(economy)

        def input_use_of(output):
            return economy.input_coefficient * output[owner]

        def init():
            if self.random_start:
                start = rng(seed).uniform(0.0, 100.0, size=economy.n_units)
            else:
                start = np.zeros(economy.n_units)
            return start, np.inf

        def step(state):
            output, _ = state
            used = np.bincount(economy.input_commodity, weights=input_use_of(output),
                               minlength=economy.n_commodities)
            needed = final + used
            new_output = needed[economy.output_commodity] / economy.output_coefficient
            return new_output, float(np.max(np.abs(new_output - output)))

        def converged(state):
            return state[1] < self.tolerance

        def plan_of(state):
            output, _ = state
            return Plan(
                output=output,
                input_use=input_use_of(output),
                consumption=requests,
                consumption_commodity=goods,
                shared_use=np.zeros(economy.n_commodities),
            )

        loop = iterate(init, step, converged, self.max_rounds, plan_of=plan_of,
                       keep_trajectory=False)
        return plan_of(loop.state)
```

<details>
<summary>The new pieces of Python in <code>QuantityIteration</code></summary>

- `tolerance`, `max_rounds` and `random_start` have defaults, so the scripts below can leave them
  out.
- `input_use_of`, `init`, `step`, `converged` and `plan_of` are functions defined inside `solve`.
  A function defined inside another one can use the names of the outer one: `step` reads `economy`
  and `final`, and `init` reads `self` and `seed`. `solve` hands four of them to `iterate`, which
  calls them round by round.
- The state is a pair of two values. `return start, np.inf` returns such a pair, a
  [tuple](Glossary#tuple): the starting output and an infinite "largest change", so the loop cannot
  stop before its first step.
- `output, _ = state` does the reverse: it takes the pair apart and names its first value `output`.
  `_` is the usual name for a value you do not use.
- `state[1]` in `converged` reads the second value directly; positions count from 0.
- `np.bincount(economy.input_commodity, weights=..., minlength=...)` adds up input use per
  commodity: how much of each commodity all units used.
- `keep_trajectory=False` tells `iterate` to check every round's plan without keeping them all.
  Pass `True` (the default) to keep one plan per round; the run's `summary.trajectory` then holds
  them.
- `iterate` returns the last state in `loop.state`, and `solve` turns it into the plan.
- `random_start` and `rng` are for the next section.

</details>

Now save this script, which runs it, as `run_quantity_iteration.py`:

```python
from demplan import run
from my_economy import economy
from quantity_iteration import QuantityIteration

procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))
result = run(procedure, economy, seed=0)

summary = result.summary
print("rounds:", summary.rounds, "| converged:", summary.converged,
      "| diverged:", summary.diverged)
print("output:", result.plan.output.round(2).tolist())
print("supply minus use:", result.differences.material_balance.difference.round(2).tolist())
```

```sh
python run_quantity_iteration.py
```

```text
rounds: 14 | converged: True | diverged: False
output: [111.11, 35.8]
supply minus use: [-0.0, -0.0, 915.8]
```

Output rose from 100 grain and 10 steel to 111.11 and 35.80. Grain and steel now balance. Labour
has 915.8 hours left over.

<details>
<summary>Why grain and steel print as <code>-0.0</code></summary>

The `-0.0` entries are shortfalls smaller than 0.005 that rounding turned into zero with a minus
sign. The loop stops once the change per round is below `tolerance`, so a tiny shortfall remains.

</details>

> [!NOTE]
> `rounds` counts the calls to `step`. The library tests `converged` after each `step`, never on
> the starting state, so a procedure that starts at the answer still costs one round. Published
> round counts depend on this definition.

## When the loop does not settle

Two things can stop a loop before it converges, and the summary tells them apart. Save this as
`limits.py`:

```python
import dataclasses

import numpy as np
from demplan import run
from my_economy import economy
from quantity_iteration import QuantityIteration

requests = ((60.0, 5.0), (40.0, 5.0))

short = run(QuantityIteration(requests, goods=(0, 1), max_rounds=5), economy, seed=0)
print("round cap 5:", "rounds", short.summary.rounds,
      "| converged", short.summary.converged, "| diverged", short.summary.diverged)

# A steelworks that needs 2 tonnes of steel for every tonne it makes.
wasteful = dataclasses.replace(
    economy, input_coefficient=np.array([0.1, 0.2, 0.5, 2.0, 0.8])
)
blown = run(QuantityIteration(requests, goods=(0, 1), max_rounds=2000), wasteful, seed=0)
print("wasteful steelworks:", "rounds", blown.summary.rounds,
      "| converged", blown.summary.converged, "| diverged", blown.summary.diverged)
```

```sh
python limits.py
```

```text
round cap 5: rounds 5 | converged False | diverged False
...\quantity_iteration.py:31: RuntimeWarning: overflow encountered in multiply
  return economy.input_coefficient * output[owner]
wasteful steelworks: rounds 1019 | converged False | diverged True
```

**The [round cap](Glossary#round-cap) ran out.** `converged False, diverged False`: the loop was
still finite after 5 rounds. The cap was too low for this procedure; it says nothing about the
mechanism.

**The numbers blew up.** A steelworks that needs more steel than it makes can never cover its own
inputs. Output doubles every round until it exceeds the largest number a computer can store, about
$`1.8 \times 10^{308}`$, and becomes `inf`.

numpy prints the `RuntimeWarning`, and `iterate` stops at round 1019 with `diverged True`. That is
a fact about the mechanism on this economy.

## Using the seed

Every procedure receives a seed, even one that has no use for it. A procedure that draws random
numbers must draw them from that seed, and from nothing else. Then the same seed always gives the
same plan, and a reader of your paper can repeat your run.

`demplan.rng(seed)` returns a numpy random-number generator built from the seed.
`QuantityIteration` uses it when `random_start=True`: the planners start from a random guess
instead of zero. Save this as `check_seed.py`:

```python
from demplan import check_determinism, compare_plans, run
from my_economy import economy
from quantity_iteration import QuantityIteration

procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1),
                              random_start=True)

for seed in (0, 1):
    result = run(procedure, economy, seed=seed)
    print("seed", seed, "| rounds:", result.summary.rounds,
          "| output:", result.plan.output.tolist())

first = run(procedure, economy, seed=0).plan
second = run(procedure, economy, seed=1).plan
print(compare_plans(first, second).max_relative_difference["output"])

print(check_determinism(procedure, economy, seed=0))
```

```sh
python check_seed.py
```

```text
seed 0 | rounds: 14 | output: [111.11111111111063, 35.80246913578911]
seed 1 | rounds: 14 | output: [111.11111111111052, 35.80246913578628]
7.898785074290571e-14
DeterminismReport(identical=True, differing_fields=[])
```

The two seeds end at the same plan up to the last few digits, a relative difference of about
$`8 \times 10^{-14}`$.

That is a property of this procedure: it forgets its starting point. A procedure whose result
depends on where it starts would show a larger number.

`check_determinism(procedure, economy, seed)` solves three times with the same seed and compares
the plans bit for bit:

- every physical field;
- every `valuation` key;
- every `extra` key.

`identical=True` means the three plans are the same down to the last bit.

Here is what the check says about a procedure that ignores its seed. Save this as `unseeded.py`:

```python
import dataclasses

import numpy as np
from demplan import Plan, check_determinism
from demplan.tools import unit_of_input
from my_economy import economy


@dataclasses.dataclass(frozen=True)
class NoisyGuess:
    """Guesses output at random, without using the seed it is given."""

    def solve(self, economy, seed):
        output = np.random.default_rng().uniform(0.0, 100.0, size=economy.n_units)
        return Plan(
            output=output,
            input_use=economy.input_coefficient * output[unit_of_input(economy)],
            consumption=None,
            consumption_commodity=None,
            shared_use=None,
        )


print(check_determinism(NoisyGuess(), economy, seed=0))
```

```sh
python unseeded.py
```

```text
DeterminismReport(identical=False, differing_fields=['output', 'input_use'])
```

`np.random.default_rng()` without an argument takes a fresh unpredictable seed from the operating
system, so every call differs. Replace it with `demplan.rng(seed)` and the check passes.

`NoisyGuess` also shows a plan that declares fields [absent](Glossary#absent-field). Passing `None`
for `consumption`, `consumption_commodity` and `shared_use` says "this procedure has no such
quantity". `output` and `input_use` cannot be absent.
[Tutorial: Reading a plan](Tutorial-Reading-A-Plan) explains what the library does with absent
fields.

The check is a tool, not a gate. A randomised procedure is legitimate research; what matters is
that a given seed reproduces a given plan.

## Settings that survive into the record

Two habits make your procedure easier to record and repeat:

- **Settings as dataclass fields.** Everything that changes the result (requests, tolerance, round
  cap) is a field, not a number buried inside `solve`.
- **Tuples and plain numbers as settings, not numpy arrays.** The run configuration records
  numbers, text, lists and tuples by value. It does not record a numpy array's contents, because an
  array can be of any size. That is why `requests` is a tuple of tuples here and becomes an array
  only inside `solve`.

## Checklist for your own procedure

- A `solve(self, economy, seed)` method that returns a `Plan`.
- Every random number drawn from `seed`, through `demplan.rng(seed)` or `demplan.split_seed(seed, n)`.
- A loop, if your procedure has one, run through `iterate` with `plan_of`, so that rounds and
  divergence are recorded.
- `check_determinism` passing before you report results.

## Next

[Tutorial: Checking your mechanism](Tutorial-Checking-Your-Mechanism).
