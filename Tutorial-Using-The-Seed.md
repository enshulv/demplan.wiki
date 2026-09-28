# Tutorial: Using the seed

A seed fixes every random choice of a run, as [Rounds and settings](Tutorial-Rounds-And-Settings#step-4-change-the-seed)
showed with a procedure that makes none. This page gives your own procedure a random starting
point drawn from the seed, checks that the same seed gives the same plan every time, and ends with
a checklist for your own procedure.

**Before this page:** [Tutorial: An iterative procedure](Tutorial-An-Iterative-Procedure).

## What you will learn

- Draw random numbers from the seed with `demplan.rng(seed)`.
- Check with `check_determinism` that a seed reproduces a plan bit for bit.
- Recognise what the check says about a procedure that ignores its seed.
- Write a procedure whose settings the run configuration can record.

| Section | What you do | You save |
|---|---|---|
| [Using the seed](#using-the-seed) | Give the procedure a random starting point drawn from the seed, and check that it gives the same plan every time it gets the same seed | `first_guess.py`, `check_seed.py`, `unseeded.py` |
| [Settings that survive into the record](#settings-that-survive-into-the-record) | Two habits that make a procedure easier to record | |
| [Checklist for your own procedure](#checklist-for-your-own-procedure) | Four checks before you report results | |

The scripts import `my_economy.py` and `quantity_iteration.py`; both must be in the `my-research`
folder.

## Using the seed

Every procedure receives a seed, even one that has no use for it. A procedure that draws random
numbers must draw them from that seed, and from nothing else. Then the same seed always gives the
same plan, and a reader of your paper can repeat your run.

### The random start

`demplan.rng(seed)` returns a numpy random-number generator built from the seed.
`QuantityIteration` uses it when `random_start=True`: the planners start from a random guess
instead of zero.

As a reminder, these are the lines of `init` in `quantity_iteration.py` that do it:

```text
if self.random_start:
    start = rng(seed).uniform(0.0, 100.0, size=economy.n_units)
```

`.uniform(0.0, 100.0, size=economy.n_units)` draws one number between 0 and 100 per producing
unit: two numbers here. To see which numbers each seed gives, save this as `first_guess.py`:

```python
from demplan import rng

for seed in (0, 1):
    start = rng(seed).uniform(0.0, 100.0, size=2)
    print("seed", seed, "| starting output:", start.round(2).tolist())
```

```sh
python first_guess.py
```

```text
seed 0 | starting output: [63.7, 26.98]
seed 1 | starting output: [51.18, 95.05]
```

With seed 0 the loop starts at 63.7 grain and 26.98 steel instead of 0 and 0; with seed 1 at 51.18
and 95.05. Run the script again and you get the same four numbers: the seed fixes them.

### The same seed, the same plan

The next script runs the procedure with a random start under two seeds, compares the two plans,
and checks that one seed always gives the same plan. Save this as `check_seed.py`:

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

What each part of the script prints:

| Lines | Output | Meaning |
|---|---|---|
| The `for` loop, `seed` 0 then 1 | the first two lines | Each seed takes 14 rounds and ends at almost the same output |
| `compare_plans(first, second).max_relative_difference["output"]` | `7.898785074290571e-14` | The largest relative difference between the two plans' `output` |
| `check_determinism(procedure, economy, seed=0)` | `DeterminismReport(identical=True, differing_fields=[])` | Seed 0 gave the same plan every time |

The loop prints the full numbers, without `.round(2)`, so that you can see where the two runs
differ: only in the last three digits.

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

### A procedure that ignores its seed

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

`NoisyGuess` has no fields, so you build it with empty brackets: `NoisyGuess()`. Its `solve`
draws two random numbers as output and computes the input use of that output the same way
`ProduceWhatIsRequested` did.

The output line says the plans differed, and names the two fields that did: `output` and
`input_use`. The other three fields are `None` in every run, so they cannot differ.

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

## Key points

- A procedure that draws random numbers draws them from its seed, through `demplan.rng(seed)`, and
  from nothing else.
- `check_determinism(procedure, economy, seed)` solves three times with the same seed and compares
  the plans bit for bit.
- `np.random.default_rng()` without an argument takes a fresh unpredictable seed, so a procedure
  that uses it fails the check.
- The check is a tool, not a gate: a randomised procedure is legitimate, as long as a given seed
  reproduces a given plan.
- Keep settings as dataclass fields, and as tuples and plain numbers rather than numpy arrays.

## Exercises

1. Add seed 2 to `first_guess.py`. Run it twice: do the numbers change between the two runs?

<details>
<summary>Answer</summary>

With `for seed in (0, 1, 2):` the script prints, every time you run it:

```text
seed 0 | starting output: [63.7, 26.98]
seed 1 | starting output: [51.18, 95.05]
seed 2 | starting output: [26.16, 29.85]
```

The numbers do not change between runs: each seed fixes its own.

</details>

2. In `unseeded.py`, replace `np.random.default_rng()` by `rng(seed)` and import `rng` from demplan.
   What does the check say now?

<details>
<summary>Answer</summary>

The line becomes `output = rng(seed).uniform(0.0, 100.0, size=economy.n_units)`, and the import
line `from demplan import Plan, check_determinism, rng`. The script prints:

```text
DeterminismReport(identical=True, differing_fields=[])
```

The three solves with seed 0 draw the same numbers, so the plans are the same bit for bit.

</details>

## Next

[Tutorial: Checking your mechanism](Tutorial-Checking-Your-Mechanism).
