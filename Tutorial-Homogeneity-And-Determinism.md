# Tutorial: Homogeneity and determinism

This page ends the checks. Each check here runs a procedure more than once and compares the plans.
It first tests whether the plan depends on where the procedure starts, or on the unit money is
counted in: by hand, with `check_homogeneity` on the Hahnel prefab, and with a test you write
yourself. It then shows what "the same plan" means to `check_determinism`, and runs that check on
the Hahnel prefab.

**Before this page:** [Tutorial: Bads and technology margins](Tutorial-Bads-And-Technology-Margins).

## What you will learn

- Say what start-independence and homogeneity of degree zero ask, and work both out on a small
  example.
- Compare two plans entry by entry with the relative difference.
- Run `check_homogeneity` with the two `rescale` functions of the Hahnel prefab, read its report,
  and write a `rescale` function of your own.
- Say why `check_determinism` compares bytes rather than rounded numbers.

| Section | What you do | You save |
|---|---|---|
| [Does the plan depend on where the procedure starts?](#does-the-plan-depend-on-where-the-procedure-starts) | Test whether a procedure's plan depends on where it starts or on the unit of account | `homogeneity.py`, `own_rescale.py` |
| [Does the same seed give the same plan?](#does-the-same-seed-give-the-same-plan) | Test whether a procedure repeats itself exactly | `bit_for_bit.py`, `determinism_hahnel.py` |
| [What the checks do not do](#what-the-checks-do-not-do) | Note what the checks leave to you | |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). Every script except
`bit_for_bit.py` reads `dep1ex01.clj.gz`, the data file of
[Step 1 of the first run](Tutorial-First-Run#step-1-download-the-data-file), so it must be in that
folder.

## Does the plan depend on where the procedure starts?

An iterative procedure starts from some initial guess: initial prices, initial quantities. Two
questions about it cannot be answered from one run:

- **[Start-independence](Glossary#start-independence).** Change only where the procedure starts.
  Does it end at the same plan?
- **[Homogeneity of degree zero](Glossary#homogeneity-of-degree-zero).** Multiply every nominal
  quantity by the same factor. Does the physical plan stay the same?

A nominal quantity is one measured in money: a price, a money income. A procedure that passes
the second test treats money as a unit of account, the standard unit in which values are
measured, and nothing more: doubling every money amount changes nothing real.

### Both questions by hand

**Homogeneity.** A consumer council has an income of 100 and buys grain at a price of 4. It can buy
$`100 / 4 = 25`$ tonnes. Double every money amount: the income becomes 200 and the price 8, and it
can buy $`200 / 8 = 25`$ tonnes. The money numbers doubled; the tonnes did not move. A procedure that
is homogeneous of degree zero behaves like this for its whole plan.

If you doubled only the price and not the income, the council could buy $`100 / 8 = 12.5`$ tonnes.
That is why the test must scale every nominal quantity together.

**Start-independence.** Take a made-up procedure that looks for the number 100: each round it moves
halfway towards 100, and it stops as soon as it is less than 5 away. Start it at 0 and at 200:

| Round | Started at 0 | Started at 200 |
|---|---|---|
| 0 | 0 | 200 |
| 1 | 50 | 150 |
| 2 | 75 | 125 |
| 3 | 87.5 | 112.5 |
| 4 | 93.75 | 106.25 |
| 5 | 96.875: less than 5 away, stop | 103.125: less than 5 away, stop |

Both runs stop within the margin, but at different numbers: the answer depends on where the
procedure started. A procedure with a stopping margin can behave like this, and the test shows by
how much.

**How two plans are compared.** Both tests run the procedure twice and compare the two plans entry
by entry. For two numbers $`a`$ and $`b`$, the relative difference is

```math
\frac{\lvert a - b \rvert}{\max(\lvert a \rvert, \lvert b \rvert)}
```

For example, if one plan has output `[100, 10]` and the other `[104, 10]`:

| Entry | $`a`$ | $`b`$ | Relative difference |
|---|---|---|---|
| 0 | 100 | 104 | $`4 / 104 = 0.038`$ |
| 1 | 10 | 10 | $`0 / 10 = 0`$ |

The comparison reports the largest over the entries of each field: 0.038, or 3.8%, for `output`. A
relative difference is independent of the unit: 3.8% of a price means the same as 3.8% of a tonnage.

### Running the two tests

`check_homogeneity(procedure, economy, seed, rescale, factor)` runs your procedure twice with the
same seed: once as given, once on whatever `rescale(procedure, economy, factor)` returns. It then
compares the two plans with `compare_plans`.

You write `rescale`, because only you know what the nominal quantities of your model are. The
Hahnel prefab ships two:

| `rescale` | Multiplies by `factor` | Tests |
|---|---|---|
| `scale_starting_price` | The initial price only | Start-independence |
| `scale_nominal_quantities` | The initial price, every consumer council's entitlement and every worker council's `effort_s` | Homogeneity of degree zero |

<details>
<summary>Why <code>effort_s</code> counts as a nominal quantity</summary>

`effort_s` is the scale of a worker council's disutility of effort: the cost, to the council's
members, of working harder. The council subtracts it from the value of its output, so it is
measured in money like a price, and a test of homogeneity scales it too.

</details>

Save this as `homogeneity.py`:

```python
from demplan import check_homogeneity, load_dep1ex
from demplan.prefabs import HahnelBook2021
from demplan.prefabs.hahnel import scale_nominal_quantities, scale_starting_price

economy = load_dep1ex("dep1ex01.clj.gz")
procedure = HahnelBook2021()

for rescale in (scale_starting_price, scale_nominal_quantities):
    report = check_homogeneity(procedure, economy, seed=0, rescale=rescale, factor=2.0)
    print(report.rescale, "| factor", report.factor)
    print("  rounds:", report.rounds, "->", report.rounds_rescaled,
          "| converged:", report.converged, "->", report.converged_rescaled)
    for field, value in report.comparison.max_relative_difference.items():
        print("  largest relative difference in", field, f"{value:.1e}")
```

```sh
python homogeneity.py
```

It takes about ten seconds:

```text
scale_starting_price | factor 2.0
  rounds: 12 -> 41 | converged: True -> True
  largest relative difference in output 3.6e-02
  largest relative difference in input_use 4.7e-02
  largest relative difference in consumption 6.8e-03
  largest relative difference in shared_use 6.5e-03
scale_nominal_quantities | factor 2.0
  rounds: 12 -> 12 | converged: True -> True
  largest relative difference in output 2.4e-14
  largest relative difference in input_use 2.7e-14
  largest relative difference in consumption 1.1e-15
  largest relative difference in shared_use 1.5e-15
```

Each block gives the rounds and convergence of both runs and, per field, the largest relative
difference between the two plans, $`\lvert a - b\rvert / \max(\lvert a\rvert, \lvert b\rvert)`$
over the entries.

### Reading `homogeneity.py` line by line

**The procedure.** `procedure = HahnelBook2021()` builds the prefab with its default settings. The
script does not print it; if you add the line `print(procedure)`, you see:

```text
HahnelBook2021(threshold_pct=5.0, max_rounds=250, initial_price=700.0, initial_rule_state=None, record_trajectory=False, price_rule=None)
```

The setting that matters here is `initial_price=700.0`: every price starts at 700.

**The loop.** `for rescale in (scale_starting_price, scale_nominal_quantities):` runs the indented
lines twice. In the first pass the name `rescale` stands for the function `scale_starting_price`, in
the second for `scale_nominal_quantities`. A function can be handed around by its name like any
other value; `check_homogeneity` calls it.

**What `check_homogeneity` does in each pass:**

1. It runs `procedure` on `economy` with seed 0: the original run.
2. It calls `rescale(procedure, economy, 2.0)` and gets back a new procedure and an economy.
3. It runs the new procedure on that economy with seed 0: the rescaled run.
4. It compares the two plans and returns a report.

What step 2 changed, for the first three consumer councils and producing units:

| Value in the rescaled run | Original | Pass 1: `scale_starting_price` | Pass 2: `scale_nominal_quantities` |
|---|---|---|---|
| `initial_price` | 700.0 | 1400.0 | 1400.0 |
| entitlement, first three councils | 5000.0 each | 5000.0 each (unchanged) | 10000.0 each |
| `effort_s`, first three units | 1.0 each | 1.0 each (unchanged) | 2.0 each |

**The report.** Its fields, in each pass:

| Field of `report` | Pass 1 | Pass 2 | What it is |
|---|---|---|---|
| `rescale` | `'scale_starting_price'` | `'scale_nominal_quantities'` | The name of your `rescale` function |
| `factor` | `2.0` | `2.0` | The factor you passed |
| `rounds`, `rounds_rescaled` | 12, 41 | 12, 12 | Rounds of the original and of the rescaled run |
| `converged`, `converged_rescaled` | `True`, `True` | `True`, `True` | Whether each run met its threshold |
| `comparison.max_relative_difference['output']` | `0.036219938517394794` | `2.443191838966953e-14` | Largest relative difference in output |
| `comparison.max_relative_difference['input_use']` | `0.047296051058664294` | `2.7049941498762113e-14` | … in input use |
| `comparison.max_relative_difference['consumption']` | `0.006784401395028314` | `1.0691673970777473e-15` | … in consumption |
| `comparison.max_relative_difference['shared_use']` | `0.006490833364032675` | `1.490328671605642e-15` | … in shared use |
| `comparison.not_compared` | `{}` | `{}` | Fields left out of the comparison, with the reason; none here |

**The inner loop.** `report.comparison.max_relative_difference.items()` gives the pairs
`('output', 0.0362…)`, `('input_use', 0.0472…)` and so on. `for field, value in ...` takes one pair
at a time and prints a line. `f"{value:.1e}"` writes `0.036219938517394794` as `3.6e-02`, that is
$`3.6 \times 10^{-2} = 0.036`$, or 3.6%.

<details>
<summary>The Python in <code>homogeneity.py</code>, one piece at a time</summary>

- **`from demplan.prefabs.hahnel import ...`** reaches one level deeper into the library:
  `demplan.prefabs.hahnel` is the part of the library that holds the Hahnel prefab's tools.
- **`(scale_starting_price, scale_nominal_quantities)`** is a tuple of two functions. The functions
  are named without brackets, so they are not called here; the loop hands them to
  `check_homogeneity`, which calls them.
- **The second `print`** spans two lines, as the call in
  [`two_years.py`](Tutorial-The-Two-Year-Experiment#what-the-rest-of-the-script-does) does;
  `"->"` is plain text printed between the two round counts.

</details>

### Reading the output

**Starting price.** Starting at 1,400 instead of 700 costs 41 rounds instead of 12, and the plan
the procedure stops at differs by up to 4.7% in input use.

**Nominal quantities.** Doubling the three nominal quantities together leaves the plan where it
was: both runs take 12 rounds, and the largest difference, 2.7e-14, is floating-point rounding.
At this factor and seed, on dep1ex01, `HahnelBook2021` is homogeneous of degree zero in these
three quantities.

<details>
<summary>Reading the first block: the stopping rule and the 4.7%</summary>

`HahnelBook2021` stops at the first round in which every imbalance is below 5%. Two runs that
approach the same plan from different starting points can stop at different plans within that
margin.

Whether 4.7% counts as start-independent is your judgement, and the report leaves it to you.

</details>

### Writing your own `rescale`

A `rescale` is a function of three arguments that returns a pair: the procedure and the economy
for the second run.

`factor` must be a finite number above zero other than 1, or `check_homogeneity` raises
`ValueError` before it runs anything.

This one tests a different kind of start-independence: every labour price starts at `factor`
times the others. Save it as `own_rescale.py`:

```python
import dataclasses

import numpy as np
from demplan import check_homogeneity, load_dep1ex
from demplan.prefabs import HahnelBook2021, hahnel


def raise_labour_start(procedure, economy, factor):
    """Start every labour price at factor times the others; leave the economy alone."""
    start = np.full(economy.n_commodities, float(procedure.initial_price))
    start[hahnel.labor(economy)] *= factor
    return dataclasses.replace(procedure, initial_price=start), economy


economy = load_dep1ex("dep1ex01.clj.gz")
report = check_homogeneity(HahnelBook2021(), economy, seed=0,
                           rescale=raise_labour_start, factor=1.5)
print(report.rescale, "| rounds:", report.rounds, "->", report.rounds_rescaled,
      "| converged:", report.converged_rescaled)
for field, value in report.comparison.max_relative_difference.items():
    print("  largest relative difference in", field, f"{value:.1e}")
```

```sh
python own_rescale.py
```

```text
raise_labour_start | rounds: 12 -> 20 | converged: True
  largest relative difference in output 3.3e-02
  largest relative difference in input_use 5.0e-02
  largest relative difference in consumption 3.2e-03
  largest relative difference in shared_use 3.5e-03
```

**What `raise_labour_start` computes.** `check_homogeneity` calls it once, with
`HahnelBook2021()`, the dep1ex01 economy and 1.5. Line by line:

| Line | Value | What happened |
|---|---|---|
| `np.full(economy.n_commodities, float(procedure.initial_price))` | 500 entries, each 700.0 | One starting price per commodity, all at the procedure's `initial_price` |
| `hahnel.labor(economy)` | 100 commodity numbers: 400, 401, …, 499 | The commodities the Hahnel prefab labels as labour |
| `start[hahnel.labor(economy)] *= factor` | entries 400 to 499 become 1050.0; the other 400 stay 700.0 | $`700 \times 1.5 = 1050`$ |
| `dataclasses.replace(procedure, initial_price=start)` | a `HahnelBook2021` whose `initial_price` is the 500-entry array | A copy of the procedure with a new starting point |
| `return ..., economy` | the pair (new procedure, economy) | The economy is handed back unchanged |

**Reading the output.** The rescaled run takes 20 rounds instead of 12 and converges. Its plan
differs from the original by up to 5.0% in input use.

`HahnelBook2021` accepts a vector of starting prices as well as a single number, so the second
run starts from `start`.

`report.rescale` records the name of your function, so a table built from several reports shows
which test each row is.

For your own procedure, `rescale` changes whatever your procedure's starting point and nominal
quantities are. If they are dataclass fields, `dataclasses.replace(procedure, field=...)` builds
the rescaled procedure, as above.

<details>
<summary>The Python in <code>own_rescale.py</code>, one piece at a time</summary>

- **`def raise_labour_start(procedure, economy, factor):`** defines a [function](Glossary#function)
  with three arguments, and the line in triple quotes is its docstring, as in
  [Your own evolution rule](Tutorial-Your-Own-Evolution-Rule#writing-your-own-evolution-rule).
- **`np.full(n, x)`** makes an array of `n` entries, each `x`.
- **`start[numbers] *= factor`** multiplies, in place, the entries of `start` at the positions
  listed in `numbers`. `a *= b` is short for `a = a * b`.
- **`return a, b`** hands back a pair, as `check_homogeneity` requires.

</details>

## Does the same seed give the same plan?

`check_determinism(procedure, economy, seed)` answers: run the procedure again with the same seed,
do you get exactly the same plan? [Using the seed](Tutorial-Using-The-Seed#using-the-seed)
introduced it on your own procedure. This section shows what "exactly" means
and runs the check on the Hahnel prefab.

### Exactly means bit for bit

The check compares plans byte for byte, with no tolerance. A difference in the last digit is a
difference. A small example shows how small that can be. Save this as `bit_for_bit.py`:

```python
import numpy as np

a = np.array([0.1 + 0.2])
b = np.array([0.3])
print("a:", a[0], "| b:", b[0])
print("equal to 15 decimals:", round(a[0], 15) == round(b[0], 15))
print("same bytes:", a.tobytes() == b.tobytes())
```

```sh
python bit_for_bit.py
```

```text
a: 0.30000000000000004 | b: 0.3
equal to 15 decimals: True
same bytes: False
```

Line by line:

| Line | Value | What happened |
|---|---|---|
| `a = np.array([0.1 + 0.2])` | `0.30000000000000004` | A computer stores 0.1 and 0.2 slightly off, so their sum is off in the 17th digit |
| `b = np.array([0.3])` | `0.3` | |
| `round(a[0], 15) == round(b[0], 15)` | `True` | Rounded to 15 decimals, the two are equal |
| `a.tobytes() == b.tobytes()` | `False` | The bytes that store them differ |

`check_determinism` compares the bytes, so it would count `a` and `b` as different. A run that
differs in the last digit is not an exact repeat, and over many periods such a difference can grow.

### The check on the Hahnel prefab

`check_determinism` solves the procedure `n` times, 3 by default, with the same seed, and compares
each plan with the first:

- every physical field: `output`, `input_use`, `consumption`, `consumption_commodity`,
  `shared_use`;
- every key of the valuation bag;
- every key of the `extra` bag.

Save this as `determinism_hahnel.py`:

```python
from demplan import check_determinism, load_dep1ex
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
report = check_determinism(HahnelBook2021(), economy, seed=0)
print("identical:", report.identical)
print("differing fields:", report.differing_fields)
```

```sh
python determinism_hahnel.py
```

It takes a few seconds:

```text
identical: True
differing fields: []
```

Line by line:

| Line | Value | What happened |
|---|---|---|
| `check_determinism(HahnelBook2021(), economy, seed=0)` | a `DeterminismReport` | Three solves with seed 0, each compared with the first |
| `report.identical` | `True` | All three plans are the same, byte for byte |
| `report.differing_fields` | `[]` | The fields on which a run departed from the first; an empty list, since none did |

The plans compared here carry four valuation keys (`expenditure`, `income`, `indicative_price`,
`next_indicative_price`) and three `extra` keys (`consumer_demand`, `effort`, `price_rule_state`).
All of them matched. When a run does depart, `differing_fields` names the field, as
`valuation.<key>` or `extra.<key>` for a key of a bag;
[A procedure that ignores its seed](Tutorial-Using-The-Seed#a-procedure-that-ignores-its-seed)
shows it.

## What the checks do not do

- They do not stop a run. `run` computes the reports after `solve` returns and never raises
  because of a number in them.
- They do not decide what is small. Report the numbers and your threshold together.
- `technology_margins` and `check_homogeneity` are separate calls. They are not part of
  `result.differences`, because each rests on a claim about the model: a technology, or a list
  of nominal quantities.

## Key points

- Start-independence asks whether the plan stays the same when only the starting point changes.
  Homogeneity of degree zero asks whether it stays the same when every nominal quantity is scaled
  by one factor.
- Two plans are compared entry by entry with the relative difference
  $`\lvert a - b\rvert / \max(\lvert a\rvert, \lvert b\rvert)`$, and the largest per field is
  reported.
- `check_homogeneity` runs the procedure twice with the same seed, the second time on what your
  `rescale` returns. You write `rescale`, because only you know your model's starting point and
  nominal quantities.
- On dep1ex01 with seed 0, doubling the three nominal quantities of `HahnelBook2021` leaves the
  plan where it was. Starting at 1,400 instead of 700 ends at a plan up to 4.7% away.
- `check_determinism` compares plans byte for byte: a difference in the 17th digit counts.
- The checks state numbers. They do not stop a run and do not decide what is small.

## Exercises

1. Start the made-up procedure of [Both questions by hand](#both-questions-by-hand) at 50: each
   round it moves halfway towards 100, and it stops as soon as it is less than 5 away. Where does
   it stop, and after how many rounds? Compare with the start at 0.

<details>
<summary>Answer</summary>

| Round | Started at 50 |
|---|---|
| 0 | 50 |
| 1 | 75 |
| 2 | 87.5 |
| 3 | 93.75 |
| 4 | 96.875: less than 5 away, stop |

It stops at 96.875 after 4 rounds, the number the start at 0 stopped at after 5. The start at 0
passes through 50 after one round, so from there the two runs are the same. Two starts that end at
the same number do not prove start-independence; the starts at 0 and 200 show the dependence.

</details>

2. Run the homogeneity test with a factor of 3 instead of 2, for `scale_nominal_quantities` only.
   Does the plan move?

<details>
<summary>Answer</summary>

Pass `rescale=scale_nominal_quantities, factor=3.0` to `check_homogeneity` and print the report as
`homogeneity.py` does. The script prints:

```text
scale_nominal_quantities | factor 3.0
  rounds: 12 -> 12 | converged: True -> True
  largest relative difference in output 2.6e-14
  largest relative difference in input_use 2.8e-14
  largest relative difference in consumption 1.6e-15
  largest relative difference in shared_use 1.2e-15
```

Both runs take 12 rounds, and the largest difference, 2.8e-14, is floating-point rounding: at a
factor of 3 too, the plan does not move.

</details>

3. Before you run them, say what these two lines print: `print(0.1 + 0.2 == 0.3)` and
   `print(0.5 + 0.25 == 0.75)`.

<details>
<summary>Answer</summary>

```text
False
True
```

As `bit_for_bit.py` showed, 0.1 and 0.2 are stored slightly off, so their sum differs from 0.3 in
the last bit. 0.5, 0.25 and 0.75 are halves and quarters, which a computer stores exactly, so the
sum is exact.

</details>

## Next

[Tutorial: Reproducible results](Tutorial-Reproducible-Results).
