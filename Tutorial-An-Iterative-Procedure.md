# Tutorial: An iterative procedure

The first procedure of [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure) left grain
and steel short. This page fixes the shortfall round by round with `demplan.iterate`, prints every
round, and shows the two ways a loop can stop before it settles.

**Before this page:** [Tutorial: Writing your own procedure](Tutorial-Writing-Your-Own-Procedure).

## What you will learn

- Write an iterative procedure with `iterate`: `init`, `step`, `converged` and `plan_of`.
- Follow one round of `step` value by value, and say how rounds are counted.
- Tell a round cap that ran out from numbers that blew up.

| Section | What you do | You save |
|---|---|---|
| [An iterative procedure](#an-iterative-procedure) | Turn the first procedure into an iterative one that the library can watch round by round | `quantity_iteration.py`, `run_quantity_iteration.py` |
| [Watching the rounds](#watching-the-rounds) | Print every round of the loop and see when and why it stops | `watch_rounds.py` |
| [When the loop does not settle](#when-the-loop-does-not-settle) | Tell a round cap that ran out from numbers that blew up | `limits.py` |

Keep `quantity_iteration.py`: the rest of the tutorial imports it.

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

In outline, `iterate` does this:

```text
state = init()
for round 1, 2, ..., max_rounds:
    state = step(state)
    if plan_of(state) holds inf or nan:  stop, diverged
    if converged(state):                 stop, converged
stop, round cap reached
```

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

This file only defines the class; it prints nothing. The next two subsections explain `solve`, and
[Running it](#running-it) runs it.

### How `solve` is laid out

The class has five settings. `requests` and `goods` are the same as in `ProduceWhatIsRequested`;
the other three have defaults. `print(procedure)`, for the procedure that
`run_quantity_iteration.py` builds below, shows all five:

```text
QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1), tolerance=1e-09, max_rounds=1000, random_start=False)
```

`solve` has three parts:

```text
solve(economy, seed)
 ├─ requests, goods, final, owner         computed once
 ├─ input_use_of, init, step,             defined here, not yet called
 │  converged, plan_of
 ├─ loop = iterate(init, step, ...)       iterate calls them, round by round
 └─ return plan_of(loop.state)            the plan of the last state
```

The first part repeats the lines of `ProduceWhatIsRequested` and gives the same values. As a
reminder:

| Name | Value | Meaning |
|---|---|---|
| `requests` | `array([[60., 5.], [40., 5.]])` | Row 0 north, row 1 south; columns grain and steel |
| `goods` | `array([0, 1])` | The commodities of the two columns |
| `final` | `array([100., 10., 0.])` | Total request per commodity |
| `owner` | `array([0, 0, 0, 1, 1])` | The unit of each input entry, from `unit_of_input(economy)` |

The second part defines five small functions. Defining a function does not run it: it only stores
the function under its name. They run later, when `iterate` calls them.

| Function | Takes | Returns | Its job |
|---|---|---|---|
| `input_use_of(output)` | one output per unit | one input use per input entry | The `input_use` line of `ProduceWhatIsRequested`, for any output |
| `init()` | nothing | the starting state: `(output, change)` | Zero output, and an infinite change |
| `step(state)` | a state | the next state | One round of the formula above |
| `converged(state)` | a state | `True` or `False` | Is the change below `self.tolerance`, 1e-9? |
| `plan_of(state)` | a state | a `Plan` | The plan of that state's output |

The third part hands four of them to `iterate`, with `self.max_rounds` (1000) as the cap.
`iterate` returns when the loop stops; `loop.state` is the last state, and `plan_of` turns it into
the plan `solve` returns.

`plan_of` builds the `Plan` exactly as `ProduceWhatIsRequested` did in
[Step 4](Tutorial-Writing-Your-Own-Procedure#step-4-the-plan-field-by-field): `output` per output entry, `input_use` per input entry,
`consumption` as the requests, `consumption_commodity` as `goods`, and zero `shared_use`. The only
difference is that `output` now comes from the state.

### One round of `step`, line by line

Here is round 2 of the loop. The state that round 1 left behind is `(array([100., 10.]), 100.0)`:
output 100 grain and 10 steel, and a change of 100. Every value below is what `step` computes from
it:

| This line | Its value | What happened |
|---|---|---|
| `output, _ = state` | `output` is `array([100., 10.])` | The pair taken apart; the old change is not needed |
| `input_use_of(output)` | `array([10., 20., 50., 1., 8.])` | What this output uses, per input entry, as in Step 3 of the first procedure |
| `used = np.bincount(...)` | `array([10., 21., 58.])` | Input use added up per commodity |
| `needed = final + used` | `array([110., 31., 58.])` | Requests plus inputs, per commodity |
| `new_output = needed[economy.output_commodity] / ...` | `array([110., 31.])` | For each unit, the need for the commodity it makes |
| `np.abs(new_output - output)` | `array([10., 21.])` | How far each output moved |
| `float(np.max(...))` | 21.0 | The largest move |
| `return new_output, ...` | `(array([110., 31.]), 21.0)` | The next state |

Then `iterate` calls `converged` on that state: `state[1] < self.tolerance` is $`21.0 \lt 10^{-9}`$,
`False`, so the loop goes on to round 3.

`np.bincount` is the step that turns input entries into totals per commodity. It adds each
input entry's use to the commodity named at the same position of `input_commodity`:

```text
input entry        0      1      2      3      4
input_commodity    0      1      2      1      2
input use          10.0   20.0   50.0   1.0    8.0

grain  (0)         10.0                               = 10.0
steel  (1)                20.0          1.0           = 21.0
labour (2)                       50.0          8.0    = 58.0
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
- `if self.random_start:` … `else:` runs the first indented line when the setting is `True`, and
  the line under `else:` otherwise.
- `np.max(x)` is the largest entry, like `x.max()`.
- `np.inf` is infinity: a number larger than every other number.

</details>

### Running it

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

The script builds the procedure with the same requests as before, runs it with seed 0, and names
`result.summary` `summary` to keep the next line short. What each output line says:

| Output | Meaning |
|---|---|
| `rounds: 14` | `iterate` called `step` 14 times |
| `converged: True` | It stopped because `converged` returned `True` |
| `diverged: False` | `plan_of` was given, and every round's plan held only finite numbers |
| `output: [111.11, 35.8]` | The farm makes 111.11 tonnes of grain, the steelworks 35.80 tonnes of steel |
| `supply minus use: [-0.0, -0.0, 915.8]` | Grain and steel balance; 915.8 hours of labour are unused |

Output rose from 100 grain and 10 steel to 111.11 and 35.80. Grain and steel now balance. Labour
has 915.8 hours left over.

The material balance, per commodity, with unrounded values:

| | grain | steel | labour |
|---|---|---|---|
| Supply | 111.11111111 | 35.80246914 | 1000 |
| Input use | 11.11111111 | 25.80246914 | 84.19753086 |
| Consumption | 100 | 10 | 0 |
| Supply minus use | $`-9.9 \times 10^{-13}`$ | $`-2.8 \times 10^{-11}`$ | 915.802469 |

<details>
<summary>Why grain and steel print as <code>-0.0</code></summary>

The `-0.0` entries are shortfalls smaller than 0.005 that rounding turned into zero with a minus
sign. The loop stops once the change per round is below `tolerance`, so a tiny shortfall remains.

</details>

<details>
<summary>Where 111.11 and 35.80 come from</summary>

The loop settles where output equals requests plus the inputs that output uses. For grain, the
farm uses 0.1 grain per tonne and 100 are requested; for steel, the farm uses 0.2 and the
steelworks 0.1 per tonne, and 10 are requested:

```math
x_\text{grain} = 100 + 0.1\,x_\text{grain}
\quad\Rightarrow\quad x_\text{grain} = \frac{100}{0.9} = 111.11
```

```math
x_\text{steel} = 10 + 0.2\,x_\text{grain} + 0.1\,x_\text{steel}
\quad\Rightarrow\quad x_\text{steel} = \frac{10 + 22.22}{0.9} = 35.80
```

</details>

### Watching the rounds

`run` reports only the round count, not what happened in each round. To see the rounds, the
script below writes the same arithmetic as an ordinary Python loop and prints the state after
every round. It does by hand what `iterate` does with `init`, `step` and `converged`. Save it as
`watch_rounds.py`:

```python
import numpy as np
from demplan.tools import unit_of_input
from my_economy import economy

# The same numbers QuantityIteration.solve works with.
final = np.array([100.0, 10.0, 0.0])  # requested: 100 grain, 10 steel, 0 labour
owner = unit_of_input(economy)        # the unit of each input entry: [0, 0, 0, 1, 1]
tolerance = 1e-9

# init: output zero everywhere, and an infinite "largest change".
output, change = np.zeros(economy.n_units), np.inf
print("start:   ", "grain", output[0], "| steel", output[1], "| change", change)

for round_number in range(1, 1001):
    # step: requests plus what the last round's output used as inputs.
    input_use = economy.input_coefficient * output[owner]
    used = np.bincount(economy.input_commodity, weights=input_use,
                       minlength=economy.n_commodities)
    needed = final + used
    new_output = needed[economy.output_commodity] / economy.output_coefficient
    change = float(np.max(np.abs(new_output - output)))
    output = new_output
    # converged: is the largest change below the tolerance?
    stop = change < tolerance
    print(f"round {round_number:2}:", "grain", round(output[0], 6), "| steel", round(output[1], 6),
          "| change", f"{change:.3g}", "| stop", stop)
    if stop:
        break
```

```sh
python watch_rounds.py
```

```text
start:    grain 0.0 | steel 0.0 | change inf
round  1: grain 100.0 | steel 10.0 | change 100 | stop False
round  2: grain 110.0 | steel 31.0 | change 21 | stop False
round  3: grain 111.0 | steel 35.1 | change 4.1 | stop False
round  4: grain 111.1 | steel 35.71 | change 0.61 | stop False
round  5: grain 111.11 | steel 35.791 | change 0.081 | stop False
round  6: grain 111.111 | steel 35.8011 | change 0.0101 | stop False
round  7: grain 111.1111 | steel 35.80231 | change 0.00121 | stop False
round  8: grain 111.11111 | steel 35.802451 | change 0.000141 | stop False
round  9: grain 111.111111 | steel 35.802467 | change 1.61e-05 | stop False
round 10: grain 111.111111 | steel 35.802469 | change 1.81e-06 | stop False
round 11: grain 111.111111 | steel 35.802469 | change 2.01e-07 | stop False
round 12: grain 111.111111 | steel 35.802469 | change 2.21e-08 | stop False
round 13: grain 111.111111 | steel 35.802469 | change 2.41e-09 | stop False
round 14: grain 111.111111 | steel 35.802469 | change 2.61e-10 | stop True
```

It stops after 14 rounds at 111.11 grain and 35.80 steel, as `run_quantity_iteration.py` did.

Each part of the script stands in for one piece of `QuantityIteration`:

| Lines in `watch_rounds.py` | Stand in for | Value at the start |
|---|---|---|
| `final = ...`, `owner = ...`, `tolerance = 1e-9` | The first lines of `solve` and the `tolerance` setting | `[100., 10., 0.]`, `[0, 0, 0, 1, 1]`, 1e-9 |
| `output, change = np.zeros(economy.n_units), np.inf` | `init` | output `[0., 0.]`, change `inf` |
| `for round_number in range(1, 1001):` | The loop inside `iterate`, with a cap of 1000 rounds | `round_number` is 1, then 2, … |
| The six lines from `input_use = ...` to `output = new_output` | `step`, with `input_use_of` | |
| `stop = change < tolerance` | `converged` | |
| `if stop: break` | `iterate` stopping when `converged` is `True` | |

The one line `step` has and this loop does not need is `output, _ = state`: here `output` and
`change` are two separate names, not a pair.

<details>
<summary>The Python in <code>watch_rounds.py</code>, one piece at a time</summary>

- **`output = new_output`** replaces the old output, so the next pass of the loop starts from
  this round's result.
- **`f"{change:.3g}"`** prints `change` with 3 significant digits: `100`, `4.1`, `1.61e-05`.
  `1.61e-05` means $`1.61 \times 10^{-5}`$.

`range(1, 1001)`, `break`, `round` and the padding `:2` work as in earlier scripts:
[`wiod_one_unit.py`](Tutorial-Loading-WIOD#one-unit-looked-at-closely) for `range(a, b)` and
padding, [`two_years.py`](Tutorial-The-Two-Year-Experiment#what-the-rest-of-the-script-does) for
`break`.

</details>

The first three rounds and the last one in full. Each round starts from the output the round
before left behind; round 1 starts from the zero output of `init`:

| Round | Output going in (grain, steel) | Used as inputs (grain, steel, labour) | Needed: requests + used | New output | Largest change | `converged`? |
|---|---|---|---|---|---|---|
| 1 | 0, 0 | 0, 0, 0 | 100, 10, 0 | 100, 10 | 100 | `False` |
| 2 | 100, 10 | 10, 21, 58 | 110, 31, 58 | 110, 31 | 21 | `False` |
| 3 | 110, 31 | 11, 25.1, 79.8 | 111, 35.1, 79.8 | 111, 35.1 | 4.1 | `False` |
| … | | | | | | |
| 14 | 111.1111111111, 35.80246913551 | 11.11111111111, 25.802469135771, 84.197530863958 | 111.11111111111, 35.802469135771, 84.197530863958 | 111.11111111111, 35.802469135771 | $`2.61 \times 10^{-10}`$ | `True` |

Read round 3 across: the output of round 2, 110 grain and 31 steel, uses 11 grain, 25.1 steel
($`0.2 \times 110 + 0.1 \times 31`$) and 79.8 labour. Adding the requests gives 111 grain and 35.1
steel, which is the new output. The largest move is steel's, $`35.1 - 31 = 4.1`$.

### When it stops, and how rounds are counted

**The stopping rule.** After every round, `converged` compares the largest change with
`tolerance`, $`10^{-9}`$ (written `1e-9` in Python):

- Round 13: $`2.41 \times 10^{-9}`$ is not below $`10^{-9}`$, so the loop goes on.
- Round 14: $`2.61 \times 10^{-10}`$ is below it, so `converged` returns `True` and the loop stops.

The change gets smaller every round: 100, 21, 4.1, 0.61, and so on.

**The round count.** The start is not a round: `init` builds it, and no `step` has run yet. Each
line from `round  1` to `round 14` is one call to `step`, so the run reports `rounds: 14`.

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

The script makes two runs. `requests = ...` stores the requests once under a name, so both runs
can use them. `QuantityIteration(requests, goods=(0, 1), ...)` passes `requests` without writing
`requests=`: a value given without a name fills the first field.

### Stopped by the round cap

The first run is the procedure of the last section with `max_rounds=5`. It stops after round 5 of
the table in [Watching the rounds](#watching-the-rounds). `limits.py` prints only the round count and
the two verdicts; the other rows are what `short.plan` and `short.differences` hold:

| After round 5 | Value | So |
|---|---|---|
| Output | 111.11 grain, 35.791 steel | Still short of 111.111… and 35.802… |
| Largest change | 0.081 | Not below `tolerance`, so `converged` is `False` |
| Every number in the plan | finite | So `diverged` is `False` |
| Supply minus use | -0.001 grain, -0.0101 steel, 915.8122 labour | A small shortfall is left |

**The [round cap](Glossary#round-cap) ran out.** `converged False, diverged False`: the loop was
still finite after 5 rounds. The cap was too low for this procedure; it says nothing about the
mechanism.

### Stopped because the numbers blew up

The second run changes one number of the economy. `dataclasses.replace` copies `economy` with a
new `input_coefficient`; everything else stays. The changed entry is input entry 3, the
steelworks' steel:

```text
input entry            0     1     2     3     4
unit                   0     0     0     1     1
input_commodity        0     1     2     1     2
input_coefficient      0.1   0.2   0.5   0.1   0.8     my_economy.py
input_coefficient      0.1   0.2   0.5   2.0   0.8     wasteful
                                         ^^^
```

Now each tonne of steel needs 2 tonnes of steel. The table shows the rounds as the loop of
`watch_rounds.py` computes them when it is given the `wasteful` economy; `limits.py` itself prints
only the summary line:

| Round | Grain output | Steel output | Largest change |
|---|---|---|---|
| 1 | 100.0 | 10.0 | 100.0 |
| 2 | 110.0 | 50.0 | 40.0 |
| 3 | 111.0 | 132.0 | 82.0 |
| 4 | 111.1 | 296.2 | 164.2 |
| … | | | |
| 1016 | 111.11 | $`1.44 \times 10^{307}`$ | $`7.21 \times 10^{306}`$ |
| 1017 | 111.11 | $`2.88 \times 10^{307}`$ | $`1.44 \times 10^{307}`$ |
| 1018 | 111.11 | $`5.77 \times 10^{307}`$ | $`2.88 \times 10^{307}`$ |
| 1019 | 111.11 | $`1.15 \times 10^{308}`$ | $`5.77 \times 10^{307}`$ |

**The numbers blew up.** A steelworks that needs more steel than it makes can never cover its own
inputs. Steel output doubles every round until the numbers exceed the largest number a computer can
store, about $`1.8 \times 10^{308}`$, and become `inf`.

In round 1019 steel output is $`1.15 \times 10^{308}`$, still a number. But `plan_of` computes the
steelworks' steel input as $`2.0 \times 1.15 \times 10^{308}`$, which is above that largest number,
so that entry of `input_use` becomes `inf`. That multiplication is line 31 of
`quantity_iteration.py`, the line the warning names.

numpy prints the `RuntimeWarning`, and `iterate` stops at round 1019 with `diverged True`. That is
a fact about the mechanism on this economy.

## Key points

- `iterate(init, step, converged, max_rounds, plan_of=...)` runs your loop: it counts the rounds,
  applies the cap and stops when a plan holds `inf` or `nan`.
- The state is whatever your procedure carries from one round to the next; the library never looks
  inside it.
- `rounds` counts the calls to `step`. `converged` is tested after each step, never on the
  starting state.
- `converged False, diverged False` means the round cap ran out; `diverged True` means the numbers
  blew up, a fact about the mechanism on this economy.
- Without `plan_of`, the library cannot see your rounds, and `diverged` is `None`.

## Exercises

1. Run `QuantityIteration` with `tolerance=1e-3` instead of the default. How many rounds do you
   expect from the output of `watch_rounds.py`?

<details>
<summary>Answer</summary>

Round 8 is the first whose change, 0.000141, is below $`10^{-3}`$, so 8 rounds. A script that runs
both tolerances prints:

```python
for tolerance in (1e-9, 1e-3):
    procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1), tolerance=tolerance)
    summary = run(procedure, economy, seed=0).summary
    print("tolerance", tolerance, "| rounds:", summary.rounds, "| converged:", summary.converged)
```

```text
tolerance 1e-09 | rounds: 14 | converged: True
tolerance 0.001 | rounds: 8 | converged: True
```

</details>

2. In `limits.py`, what do the round caps 13 and 14 give?

<details>
<summary>Answer</summary>

Round 13's change, $`2.41 \times 10^{-9}`$, is not yet below the tolerance; round 14's is. So a cap
of 13 runs out one round too early, and a cap of 14 is just enough:

```text
round cap 13 | rounds 13 | converged False | diverged False
round cap 14 | rounds 14 | converged True | diverged False
```

</details>

## Next

[Tutorial: Using the seed](Tutorial-Using-The-Seed).
