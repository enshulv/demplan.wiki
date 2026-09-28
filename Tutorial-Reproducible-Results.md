# Tutorial: Reproducible results

This page and the next two show how to record a run so that someone else can repeat it, and what
to publish and cite with a paper. This page names the four things that fix a run and looks at the
least familiar of them, the seed. [The run configuration](Tutorial-The-Run-Configuration) writes
all four to a file, and [Repeating a run](Tutorial-Repeating-A-Run) turns the file back into a run.

**Before this page:** [Tutorial: Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism).

## What you will learn

- Name the four things that fix a run.
- Say what a random-number generator and its seed are.
- Explain why two runs with the same seed end at the same plan, down to the last bit.
- Compare two arrays entry by entry with `==` and `.all()`.

| Section | What you do | You save |
|---|---|---|
| [What makes a run repeatable](#what-makes-a-run-repeatable) | See the four things that fix a run | |
| [What a seed is](#what-a-seed-is) | Draw random numbers from a seed, twice | `seed_draws.py` |
| [Same seed, same run](#same-seed-same-run) | Run a procedure that draws random numbers twice with one seed, once with another | `seed_twice.py` |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back).

The scripts of this page and the next two import `my_economy.py`, the grain, steel and labour
economy saved in [Typing it in](Tutorial-Building-Your-Own-Economy#typing-it-in), and
`quantity_iteration.py`, the procedure saved in
[An iterative procedure](Tutorial-An-Iterative-Procedure#an-iterative-procedure). One script of
[The run configuration](Tutorial-The-Run-Configuration) reads `dep1ex01.clj.gz`, the data file of
[Step 1 of the first run](Tutorial-First-Run#step-1-download-the-data-file). All three must be in
the `my-research` folder.

Each script below goes into that folder; run it with `python <name>.py`.

## What makes a run repeatable

A run of demplan is fixed by four things:

1. **The economy**: every number and label in it.
2. **The procedure**: its code and its settings.
3. **The [seed](Glossary#seed)**: the one number every random draw of the run comes from.
4. **The library version**: demplan's own code, in case a later version changes a result.

For a multi-period run, add the evolution rule, the `next_procedure` slot and the number of
periods.

The **run configuration** records these in a JSON file: a plain-text format that any programming
language can read. demplan writes the file, and the same file read back gives the same settings.

[Reference: Run configuration](Reference-Run-Configuration) describes every key.

The next two sections look at the seed on its own, because it is the least familiar of the four.
[Writing the configuration](Tutorial-The-Run-Configuration#writing-the-configuration) then writes all four to a file.

### What a seed is

Some procedures make random choices: a random starting guess, a random order, a random step. A
computer makes such numbers with a **random-number generator**: a fixed formula that, started from
one whole number, produces a long sequence of numbers that look random. The whole number it starts
from is the seed.

The formula is fixed, so the sequence depends on the seed alone. Start the generator twice from
the same seed and you get the same numbers twice.

`demplan.rng(seed)` builds such a generator. As a reminder from
[Using the seed](Tutorial-Using-The-Seed#using-the-seed): it is where
`QuantityIteration` draws its random starting guess from.

The script below starts a generator from seed 7 twice and from seed 8 once, and each time draws two
numbers between 0 and 100. Save it as `seed_draws.py`:

```python
from demplan import rng

first = rng(7).uniform(0.0, 100.0, size=2)
second = rng(7).uniform(0.0, 100.0, size=2)
other = rng(8).uniform(0.0, 100.0, size=2)

print("seed 7, first time: ", first.tolist())
print("seed 7, second time:", second.tolist())
print("seed 8:             ", other.tolist())
```

```sh
python seed_draws.py
```

```text
seed 7, first time:  [62.5095466604667, 89.72138009695755]
seed 7, second time: [62.5095466604667, 89.72138009695755]
seed 8:              [32.697227660556074, 98.72768433379255]
```

Line by line:

| Line | Its value | What happened |
|---|---|---|
| `rng(7)` | `Generator(PCG64)` | A new generator, started from seed 7. PCG64 is the name of the formula numpy uses |
| `first = rng(7).uniform(0.0, 100.0, size=2)` | an array holding 62.5095466604667 and 89.72138009695755 | The first two numbers of seed 7's sequence, each between 0 and 100 |
| `second = rng(7).uniform(0.0, 100.0, size=2)` | the same two numbers | A second, new generator from seed 7 starts the same sequence from its beginning |
| `other = rng(8).uniform(0.0, 100.0, size=2)` | an array holding 32.697227660556074 and 98.72768433379255 | Seed 8 starts a different sequence |

Reading the output:

- The first two lines are equal to the last digit: the same seed gave the same numbers.
- The third line shares nothing with them: another seed gave other numbers.

The script draws two numbers because the example economy has two producing units. With
`random_start=True`, `QuantityIteration` draws one starting output per unit with exactly this
call: `rng(seed).uniform(0.0, 100.0, size=economy.n_units)`. With seed 7, the farm starts at
62.5095466604667 tonnes of grain and the steelworks at 89.72138009695755 tonnes of steel. The next
section starts from those numbers.

`rng(7).uniform(0.0, 100.0, size=2)` builds a generator and asks it for two numbers between 0 and
100, as in [`first_guess.py`](Tutorial-Using-The-Seed#the-random-start); the generator is used once
and then thrown away. `.tolist()` prints each number in full, where a numpy array prints it rounded
to 8 decimals.

### Same seed, same run

A seed changes a run only through the random numbers drawn from it. The script below shows this
with a whole run. It runs `QuantityIteration` with `random_start=True` three times: twice with
seed 7 and once with seed 8.

As a reminder, `requests=((60.0, 5.0), (40.0, 5.0))` and `goods=(0, 1)` say what the consumer units
ask for: one row per consumer unit, one column per commodity in `goods`. North asks for 60 tonnes of
grain and 5 of steel, south for 40 of grain and 5 of steel.

Save this as `seed_twice.py`:

```python
from demplan import run
from my_economy import economy
from quantity_iteration import QuantityIteration

procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1),
                              random_start=True)

first = run(procedure, economy, seed=7)
second = run(procedure, economy, seed=7)
other = run(procedure, economy, seed=8)

print("seed 7, first run: ", first.summary.rounds, "rounds", first.plan.output.tolist())
print("seed 7, second run:", second.summary.rounds, "rounds", second.plan.output.tolist())
print("seed 8:            ", other.summary.rounds, "rounds", other.plan.output.tolist())
print("seed 7 twice, every digit equal:", (first.plan.output == second.plan.output).all())
print("seed 7 and seed 8, every digit equal:", (first.plan.output == other.plan.output).all())
```

```sh
python seed_twice.py
```

```text
seed 7, first run:  13 rounds [111.11111111110625, 35.802469135681505]
seed 7, second run: 13 rounds [111.11111111110625, 35.802469135681505]
seed 8:             14 rounds [111.11111111111033, 35.802469135781145]
seed 7 twice, every digit equal: True
seed 7 and seed 8, every digit equal: False
```

Reading the output:

- **Lines 1 and 2.** Both runs with seed 7 took 13 rounds and ended at the same output: 111.11
  tonnes of grain from the farm, 35.80 tonnes of steel from the steelworks.
- **Line 3.** The run with seed 8 took 14 rounds and ended at an output that differs from seed 7's
  in the last few digits.
- **Line 4.** `True`: the two seed-7 outputs are equal in every digit.
- **Line 5.** `False`: the seed-7 and seed-8 outputs are not.

Here is how the two seeds travel, round by round. As a reminder, round 0 is the starting guess, and
each later round sets every unit's output to the requests plus what the previous round's output
used as inputs. The values were printed by running the procedure's steps one at a time:

| Round | Seed 7: farm, steelworks | Seed 8: farm, steelworks |
|---|---|---|
| 0 (start) | 62.5095466604667, 89.72138009695755 | 32.697227660556074, 98.72768433379255 |
| 1 | 106.25095466604667, 31.474047341789095 | 103.26972276605561, 26.412213965490473 |
| 2 | 110.62509546660466, 34.397595667388245 | 110.32697227660556, 33.29516594976017 |
| … | … | … |
| 13 | 111.11111111110625, 35.802469135681505 | 111.11111111110327, 35.80246913560489 |
| 14 | stopped after round 13 | 111.11111111111033, 35.802469135781145 |

The loop stops once the largest change in one round is below `tolerance`, which is $`10^{-9}`$:

- With seed 7, round 13 changed the output by about $`9.9 \times 10^{-10}`$. That is below the
  tolerance, so the run stopped after 13 rounds.
- With seed 8, round 13 changed it by about $`1.6 \times 10^{-9}`$, still above the tolerance, so
  the run went on to a 14th round.

**Why the same seed gives the same result.** The two seed-7 runs start from the same guess, because
the guess comes from the seed. From there, every round does the same arithmetic on the same
numbers, and the computer gives the same answer each time. So every round, and the plan at the
end, is the same to the last bit.

This breaks when a procedure draws a random number that does not come from the seed.
[Using the seed](Tutorial-Using-The-Seed#using-the-seed) shows a procedure that does,
and what `check_determinism` says about it.

The runs on the next two pages use `QuantityIteration` with `random_start=False`, the default.
It never calls `rng`, so its seed changes nothing: seed 7 and seed 0 give the same plan. The
configuration file records the seed anyway, so that a reader of your file does not have to know
whether your procedure draws random numbers.

`first.plan.output == second.plan.output` compares two arrays entry by entry and gives an array of
`True` and `False`: `[True, True]` for the two seed-7 runs, `[False, False]` for seed 7 against
seed 8. `.all()` is `True` only when every entry of such an array is `True`. The script reads
`summary.rounds` and `plan.output` as [`check_seed.py`](Tutorial-Using-The-Seed#the-same-seed-the-same-plan)
did.

## Key points

- A run is fixed by the economy, the procedure with its settings, the seed and the library
  version. A multi-period run adds the evolution rule, the `next_procedure` slot and the number of
  periods.
- A random-number generator is a fixed formula, so the numbers it draws depend on the seed alone.
- Two runs with the same seed start from the same guess and do the same arithmetic, so they end at
  the same plan down to the last bit.
- A procedure that never draws a random number gives the same plan under every seed. The
  configuration records the seed anyway.

## Exercises

1. In `seed_draws.py`, draw three numbers instead of two: `size=3`. Before you run it: are the
   first two numbers of each line the same as before?

<details>
<summary>Answer</summary>

Yes. A generator started from seed 7 produces the same sequence from its beginning, and asking for
three numbers takes one more from it. The script prints:

```text
seed 7, first time:  [62.5095466604667, 89.72138009695755, 77.56856902451935]
seed 7, second time: [62.5095466604667, 89.72138009695755, 77.56856902451935]
seed 8:              [32.697227660556074, 98.72768433379255, 31.871083848551674]
```

</details>

2. Run `QuantityIteration` without `random_start=True`, once with seed 7 and once with seed 0.
   Do the two plans differ?

<details>
<summary>Answer</summary>

No. Without `random_start=True` the procedure starts from zero and never calls `rng`, so the seed
changes nothing:

```python
from demplan import run
from my_economy import economy
from quantity_iteration import QuantityIteration

procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))

seven = run(procedure, economy, seed=7)
zero = run(procedure, economy, seed=0)
print("seed 7:", seven.summary.rounds, "rounds", seven.plan.output.tolist())
print("seed 0:", zero.summary.rounds, "rounds", zero.plan.output.tolist())
print("every digit equal:", (seven.plan.output == zero.plan.output).all())
```

```text
seed 7: 14 rounds [111.11111111111, 35.802469135771005]
seed 0: 14 rounds [111.11111111111, 35.802469135771005]
every digit equal: True
```

</details>

## Next

[Tutorial: The run configuration](Tutorial-The-Run-Configuration).
