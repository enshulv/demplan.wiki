# Tutorial: Several periods

This page runs a planning procedure for more than one period. It explains on paper what a period
and an evolution rule are, runs the same economy three times, and shows where each period's seed
comes from. The next two pages run an economy that changes from one period to the next: with a rule
that ships with the library, then with a rule of your own.

**Before this page:** [Tutorial: Comparing on dep1ex01](Tutorial-Comparing-On-dep1ex01).

## What you will learn

- Tell a period from a round, and say what an evolution rule does between two periods.
- Run a procedure for several periods with `run_periods`, and read what it returns.
- Say which arguments of `run_periods` you always pass and which have defaults.
- Work out which of the numbers `split_seed` derives goes to which period.

| Section | What you do | You save |
|---|---|---|
| [Periods and evolution rules](#periods-and-evolution-rules) | See, on paper, what a period is and what changes between two periods | |
| [Static](#static-the-same-economy-three-times) | Run the same economy three times | `periods_static.py` |
| [Reading the static run](#reading-the-static-run-line-by-line) | Follow `periods_static.py` line by line, and see what `run_periods` returns | |
| [The arguments of `run_periods`](#the-arguments-of-run_periods) | Every argument `run_periods` takes, and where the tutorial uses it | |
| [Where the seeds come from](#where-the-seeds-come-from) | See how one seed becomes a seed per period | `seeds.py` |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in [Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). `dep1ex01.clj.gz` must be in that folder.

Each script below is complete. Create it the way [Tutorial: First run](Tutorial-First-Run) showed, save it in the `my-research` folder under the name given above it, and run it with `python <name>.py`.

Every script on this page reads `dep1ex01.clj.gz`, the economy of [Tutorial: First run](Tutorial-First-Run): 500 commodities, 30000 producing units and 30000 consumer units. Each period solves that whole economy once, so the scripts take from a few seconds to half a minute.

## Periods and evolution rules

This section explains the idea on paper, in three steps. No script yet.

### Step 1: one period is one economy and one plan

A [period](Glossary#period) is one planning year, or whatever time step your model uses. One `Economy` describes one period. Its field `period` says which one, counting from 0.

In one period, a procedure takes the economy and returns a plan. You have done this already: on [Tutorial: First run](Tutorial-First-Run), `run(HahnelBook2021(), economy, seed=0)` took the economy in `dep1ex01.clj.gz`, whose `period` is 0, and returned a plan for it.

demplan uses the word [round](Glossary#round) for the steps inside one period's planning, and period for the steps from one plan to the next:

```text
period 0:   economy 0 ── round 1, round 2, …, last round ──▶ plan 0
period 1:   economy 1 ── round 1, round 2, …, last round ──▶ plan 1
```

### Step 2: the evolution rule makes the next economy

Between two periods the economy can change: resources run down, technology improves, the population grows. The rule that says what the economy becomes after a period's plan is the [evolution rule](Glossary#evolution-rule). demplan calls it `advance`.

A small example first. The economy of [How an economy is stored](Tutorial-How-An-Economy-Is-Stored#the-economy-on-paper) has three commodities, grain, steel and labour, and only labour has an endowment: 1,000 hours. Take the rule "labour grows by 2% from one period to the next". Applied after period 0, it gives this period 1:

| Field | Period 0 | Period 1 | What changed |
|---|---|---|---|
| `period` | 0 | 1 | The rule counts it up by one |
| `endowment` of grain, steel, labour | 0, 0, 1000 | 0, 0, 1020 | Labour only: $`1000 \times 1.02 = 1020`$ |
| Producing units, their inputs and outputs | farm, steelworks | the same | Nothing |
| Consumer units | north, south | the same | Nothing |

These are the numbers `next_year.py` prints on a later page, [Next year's economy](Tutorial-Changing-An-Economy#next-years-economy), where the same change is made by hand.

Every evolution rule works like this one:

- It receives the economy of the period that just ended, the plan that period produced, and a seed.
- It returns a new `Economy` for the next period. The old economy is not changed, so after the run you can still compare period 0 with period 1.
- It sets `period` one higher.

The labour rule reads neither the plan nor the seed. A rule that runs down a stock reads the plan, to see how much was used. A rule with random steps draws them from the seed. The next two pages show one of each.

The library ships no default rule, because every such rule is a claim about how an economy works. You write it, or you take one from a [prefab](Glossary#prefab).

### Step 3: `run_periods` repeats the two

`run_periods` runs a procedure once per period and keeps every period's economy and result together. With an evolution rule and three periods, it does this:

```text
period 0:   economy 0 ──solve──▶ plan 0
                │                  │
                └───── advance ────┘
                          │
                          ▼
period 1:             economy 1 ──solve──▶ plan 1
                          │                  │
                          └───── advance ────┘
                                    │
                                    ▼
period 2:                       economy 2 ──solve──▶ plan 2

(no advance after the last period)
```

"solve" is what `run` did on [Tutorial: First run](Tutorial-First-Run): the procedure turns one economy into one plan. `run_periods` calls `run` once per period.

It has two modes:

- **Static.** You pass no evolution rule. Every period solves the same economy.
- **Rolling.** You pass an evolution rule. Each period solves the economy the rule made from the previous period's economy and plan.

In static mode the picture has no `advance` arrows: economy 0 is solved three times.

## Static: the same economy three times

The first script runs `dep1ex01.clj.gz` for three periods without an evolution rule. Nothing changes between the periods, so it shows what `run_periods` returns before anything else is added.

Save this as `periods_static.py`:

```python
from demplan import load_dep1ex, run_periods
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run_periods(economy, HahnelBook2021(), periods=3, seed=0)

for period in result.periods:
    summary = period.result.summary
    print("period", period.index,
          "| economy.period:", period.economy.period,
          "| rounds:", summary.rounds,
          "| converged:", summary.converged)
    print("  solve seed:", period.solve_seed, "| advance seed:", period.advance_seed)

print("same economy every period:",
      result.periods[0].economy is result.periods[2].economy)
```

Run it:

```sh
python periods_static.py
```

It takes a few seconds and prints:

```text
period 0 | economy.period: 0 | rounds: 12 | converged: True
  solve seed: 16294208416658607535 | advance seed: None
period 1 | economy.period: 0 | rounds: 12 | converged: True
  solve seed: 487617019471545679 | advance seed: None
period 2 | economy.period: 0 | rounds: 12 | converged: True
  solve seed: 1961750202426094747 | advance seed: None
same economy every period: True
```

Each period prints two lines. The last line compares the economies of period 0 and period 2.

The three periods agree because the economy did not change and `HahnelBook2021` does not use its seed: the price rule of the book has no random step.

From period 0 to period 1, only the seed changed:

| | Period 0 | Period 1 | Changed? |
|---|---|---|---|
| Economy | the one `load_dep1ex` read | the same object | No |
| `economy.period` | 0 | 0 | No: no rule counted it up |
| Solve seed | 16294208416658607535 | 487617019471545679 | Yes, but `HahnelBook2021` ignores it |
| Rounds | 12 | 12 | No |

### Reading the static run, line by line

#### Lines 1 to 4: the procedure and the economy

```python
from demplan import load_dep1ex, run_periods
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
```

These are the lines of [`first_run.py`](Tutorial-First-Run#lines-1-and-2-making-the-librarys-names-available), with `run_periods` imported in place of `run`. The economy they read has `period` 0.

#### Line 5: the call to `run_periods`

```python
result = run_periods(economy, HahnelBook2021(), periods=3, seed=0)
```

It passes four arguments:

| Argument | Value here | What it means |
|---|---|---|
| `economy` | The economy of `dep1ex01.clj.gz`, `period` 0 | The first period's economy |
| `HahnelBook2021()` | The procedure with its default settings | The procedure every period runs |
| `periods=3` | 3 | How many periods to run |
| `seed=0` | 0 | The one seed for the whole run; [Where the seeds come from](#where-the-seeds-come-from) shows how it is split |

There is no `advance=`, so the run is static. [The arguments of `run_periods`](#the-arguments-of-run_periods) lists the arguments you can add.

`run_periods` runs the three periods and returns one object, which `result =` stores under the name `result`.

#### What `result` holds

`result` is a `PeriodsResult`. For this run it holds:

```text
result                        a PeriodsResult
├── result.periods            a tuple with 3 entries, one per period
│   ├── result.periods[0]     period 0, a PeriodResult
│   │   ├── .index            0
│   │   ├── .economy          the economy this period solved
│   │   ├── .result           what run returned: .plan, .summary, .differences
│   │   ├── .solve_seed       16294208416658607535
│   │   └── .advance_seed     None
│   ├── result.periods[1]     period 1, the same five fields
│   └── result.periods[2]     period 2, the same five fields
└── result.differences        the cross-period report
```

A [tuple](Glossary#tuple) is a list that cannot be changed. `result.periods[0]` is its first entry, because Python counts positions from 0. The cross-period report, `result.differences`, is explained in [The cross-period report](Tutorial-Your-Own-Evolution-Rule#the-cross-period-report).

`result.periods` holds one entry per period. Each entry carries:

| Field | What it holds |
|---|---|
| `index` | The position in the run, from 0 |
| `economy` | The economy this period solved |
| `result` | What `run` returned for this period: `plan`, `summary`, `differences` (see [Tutorial: First run](Tutorial-First-Run)) |
| `solve_seed` | The seed passed to the procedure's `solve` |
| `advance_seed` | The seed passed to the evolution rule that made this period's economy; `None` in the first period and in a static run |

#### The loop: one pass per period

```python
for period in result.periods:
    summary = period.result.summary
    print("period", period.index,
          "| economy.period:", period.economy.period,
          "| rounds:", summary.rounds,
          "| converged:", summary.converged)
    print("  solve seed:", period.solve_seed, "| advance seed:", period.advance_seed)
```

The loop works like the one in [`rounds.py`](Tutorial-Rounds-And-Settings#watch-every-round): in the first pass the name `period` means `result.periods[0]`, in the second `result.periods[1]`, in the third `result.periods[2]`.

Here `period` is just a name for one entry. It is not the economy's field `period`; the script reads that field as `period.economy.period`.

`summary = period.result.summary` gives the period's summary a shorter name. `summary.rounds` and `summary.converged` are the round count and the stopping flag you met on [Tutorial: First run](Tutorial-First-Run#step-3-what-the-numbers-mean).

The values in each pass:

| Pass | `period.index` | `period.economy.period` | `summary.rounds` | `summary.converged` | `period.solve_seed` | `period.advance_seed` |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 12 | `True` | 16294208416658607535 | `None` |
| 2 | 1 | 0 | 12 | `True` | 487617019471545679 | `None` |
| 3 | 2 | 0 | 12 | `True` | 1961750202426094747 | `None` |

Two things to read from it:

- `period.index` counts 0, 1, 2, but `period.economy.period` stays 0. `index` is the position in the run. `economy.period` is what the economy says about itself, and without a rule nothing changes it.
- `advance_seed` is `None` in every period. `None` is Python's word for "no value": there is no rule, so no rule received a seed.

#### The last line: the same object

```python
print("same economy every period:",
      result.periods[0].economy is result.periods[2].economy)
```

`a is b` asks whether two names point to the very same object, not only to equal contents. It prints `True`: in static mode `run_periods` hands the one economy you passed to every period and makes no copy.

`is` compares identity, whether both sides are one object; `==` would compare contents.

## The arguments of `run_periods`

`periods_static.py` passed four arguments. `run_periods` takes twelve:

```text
run_periods(economy, procedure, periods, seed, advance=None, next_procedure=None,
            check_period=True, bads=None, price=None, resources=None, constraints=(),
            differences=True)
```

The first four have no default, so you always pass them. Each of the other eight has a default after its `=`, and you pass it only when you want something else. In a call, `name=value` sets the argument called `name`, whatever its position.

| Argument | Default | What it is | Where this page uses it |
|---|---|---|---|
| `economy` | none | The first period's `Economy` | Every script |
| `procedure` | none | The procedure for the first period, and for every later period unless `next_procedure` is given | `HahnelBook2021(...)` in every script |
| `periods` | none | How many periods to run, at least 1 | 3 in `periods_static.py` and `my_rule.py`; 2 in the two-year scripts |
| `seed` | none | One whole number from 0 to $`2^{64} - 1`$; every period's seeds come from it | [Where the seeds come from](#where-the-seeds-come-from) |
| `advance` | `None` | The evolution rule. `None` means static mode | `perturb_exponents` in `two_years.py`; `deplete` in `my_rule.py` |
| `next_procedure` | `None` | A function that builds the next period's procedure from the previous period's plan. `None` means every period reuses `procedure` | `WarmStart` in `two_years.py` |
| `check_period` | `True` | With `advance`, warn when the new economy's `period` is not one more than the last | [When something goes wrong](Tutorial-Your-Own-Evolution-Rule#when-something-goes-wrong) |
| `bads` | `None` | Passed on to every period's `run`: the commodities you count as bads, for the per-period report | Not used; see [Tutorial: Reading a plan](Tutorial-The-Difference-Report#step-6-declare-the-price) |
| `price` | `None` | Passed on to every period's `run`: the `valuation` key that holds the prices, for the per-period report | Not used; see the same page |
| `resources` | `None` | The commodities that are a stock the first period's endowment has to cover, for the cross-period report | `my_rule.py` |
| `constraints` | `()`, nothing | The cross-period quantities your study treats as constraints | `my_rule.py` |
| `differences` | `True` | `False` skips both the per-period reports and the cross-period report | Not used |

`run_periods` returns a `PeriodsResult`, drawn in [What `result` holds](#what-result-holds).

## Where the seeds come from

You give `run_periods` one [seed](Glossary#seed). It turns that seed into two numbers per period with `split_seed`: the first for the procedure, the second for the evolution rule that builds the next period.

As a reminder, a seed is the number that fixes every random draw of a run: the same seed gives the same draws. A run with several periods has several places that may draw at random, and each needs its own seed. `split_seed` derives them all from the one you give.

`periods_static.py` ran three periods, so `run_periods` asked for $`3 \times 2 = 6`$ numbers. This script prints the same six. Save this as `seeds.py`:

```python
from demplan import split_seed

for word in split_seed(0, 6):
    print(word)
```

`split_seed(0, 6)` returns a list of six whole numbers derived from seed 0, and the loop prints them one per line.

```sh
python seeds.py
```

```text
16294208416658607535
7960286522194355700
487617019471545679
17909611376780542444
1961750202426094747
6038094601263162090
```

Where each number goes, counting positions in the list from 0:

```text
seed 0
  │
  └─ split_seed(0, 6)
       ├─ [0]  16294208416658607535  →  solve, period 0
       ├─ [1]   7960286522194355700  →  evolution rule, period 0 → period 1
       ├─ [2]    487617019471545679  →  solve, period 1
       ├─ [3]  17909611376780542444  →  evolution rule, period 1 → period 2
       ├─ [4]   1961750202426094747  →  solve, period 2
       └─ [5]   6038094601263162090  →  unused: no period follows period 2
```

The general rule, for period $`i`$:

| Period $`i`$ | Solves with number | Its next period is built with number |
|---|---|---|
| 0 | [0] | [1] |
| 1 | [2] | [3] |
| 2 | [4] | [5], unused in a three-period run |
| $`i`$ | $`[2i]`$ | $`[2i + 1]`$ |

Compare with the static run:

- Period 0 solved with the first number, period 1 with the third, period 2 with the fifth.
- The second and fourth are reserved for the evolution rule.
- The sixth goes unused because no period follows period 2.

The static run had no rule, so nobody received the second and fourth numbers, and `advance_seed` printed `None`. With a rule, a period's `advance_seed` is the number of the rule call that made it: period 1 shows [1], period 2 shows [3].

The layout is fixed, so a run of five periods repeats the first three periods of this run exactly, seed for seed.

That works because `split_seed` gives the same first numbers however many you ask for: `split_seed(0, 4)` is the first four lines above, and `split_seed(0, 10)` starts with all six.

> [!NOTE]
> A seed is a whole number from 0 to $`2^{64} - 1`$. Use the one seed you report in your paper; do not seed parts of the run by hand.

## Key points

- A period is one economy and one plan; rounds are the steps inside one period's planning.
- An evolution rule, `advance(economy, plan, seed)`, returns the next period's economy. The library
  ships no default rule.
- Without `advance=`, `run_periods` is static: every period solves the one economy you passed.
- `result.periods` has one entry per period, each with its `economy`, its `result` and its two
  seeds.
- `split_seed` turns your one seed into two numbers per period: number $`2i`$ solves period $`i`$,
  number $`2i + 1`$ builds the period after it.

## Exercises

1. A run has two periods and seed 0. Which four numbers does `run_periods` take from `split_seed`,
   and which of them does period 1 solve with?

<details>
<summary>Answer</summary>

`split_seed(0, 4)`, the first four numbers of `seeds.py`:

```text
[16294208416658607535, 7960286522194355700, 487617019471545679, 17909611376780542444]
```

Period 1 solves with number [2], 487617019471545679, as in the table in
[Where the seeds come from](#where-the-seeds-come-from).

</details>

2. In a run of five periods with seed 0, which number does period 3 solve with? Find it with
   `split_seed`.

<details>
<summary>Answer</summary>

Period 3 solves with number $`[2 \times 3] = [6]`$, and the rule that builds period 4 gets number
[7]. Five periods take ten numbers:

```python
from demplan import split_seed
print(split_seed(0, 10)[6], split_seed(0, 10)[7])
```

```text
3207296026000306913 14232521865600346940
```

</details>

3. In the static run, why is `period.economy.period` 0 in all three periods?

<details>
<summary>Answer</summary>

Only an evolution rule counts `period` up, and a static run has none: all three periods solve the
very economy you passed, whose `period` is 0. `period.index`, the position in the run, is what
counts 0, 1, 2.

</details>

## Next

[Tutorial: The two-year experiment](Tutorial-The-Two-Year-Experiment).
