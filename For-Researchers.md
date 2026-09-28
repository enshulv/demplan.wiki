# For researchers

This page is a one-page overview for economists and social scientists who want to run a planning mechanism, write their own, or compare two of them. Each section says what the library does and what it leaves to you, and points to the tutorial page that covers the task step by step. If you have not used Python or a terminal before, start with the tutorial instead: [Tutorial: Before you start](Tutorial-Before-You-Start).

**Before this page:** [Home](Home).

| You want to | Go to |
|---|---|
| Know what the library decides and what it leaves to you | [What the library does for you](#what-the-library-does-for-you-and-what-it-leaves-to-you) |
| Find the tutorial page for a task | [The tutorial](#the-tutorial) |
| Install demplan and run the published procedure | [Install](#install), [Your first run](#your-first-run) |
| Know what an economy, a plan and a run report hold | [The two data structures](#the-two-data-structures), [What every run reports](#what-every-run-reports) |
| Run your own procedure | [Writing your own coordination procedure](#writing-your-own-coordination-procedure) |
| Run several periods, or real data | [Several periods](#several-periods), [Real input-output data](#real-input-output-data) |
| Make a run reproducible | [Randomness and reproducibility](#randomness-and-reproducibility) |
| Compare a plan with the optimum, or check a mechanism | [Comparing with the reference solution](#comparing-with-the-reference-solution), [Checking a mechanism](#checking-a-mechanism) |
| Know the limits before you publish | [What the library does not promise](#what-the-library-does-not-promise) |
| Report a problem or cite demplan | [Getting help](#getting-help-and-reporting-a-problem), [Citing](#citing) |

## What the library does for you, and what it leaves to you

demplan takes responsibility for the process; the decisions about results are yours.

The library does these for you:

- loading data into a common data model;
- running the loop and counting rounds;
- distributing seeds and checking that a run can be repeated;
- reporting what a plan leaves over or short;
- recording what a run was made of.

It does not judge your mechanism. These are your decisions:

- whether your procedure is correct;
- which quantity a comparison should rest on;
- what the results mean.

The library gives you raw outputs so that you, or a reader of your paper, can recompute any measure you argue about.

The library also avoids building an economic theory into its base layer. Prices, labour values, behavioural rules, cost measures and even the classes of commodity (private good, public good, labour) belong to a mechanism, not to the data model. Where a tool does carry a theoretical commitment, its documentation says so. An example is an objective that counts only labour as a cost.

## The tutorial

| Page | What it covers |
|---|---|
| [Before you start](Tutorial-Before-You-Start) | What demplan is and is not, and the ten words used throughout |
| [Installing](Tutorial-Installing), [Installing demplan](Tutorial-Installing-Demplan) | Python, a virtual environment and demplan, on Windows, macOS and Linux |
| [Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting) | Updating demplan, the common installation errors, building from source |
| [First run](Tutorial-First-Run), [Rounds and settings](Tutorial-Rounds-And-Settings) | Loading dep1ex01, running `HahnelBook2021`, the run summary, seed, threshold, round cap, endowment |
| [How an economy is stored](Tutorial-How-An-Economy-Is-Stored) | The flat arrays and offsets that hold each unit's inputs and outputs |
| [Reading a plan](Tutorial-Reading-A-Plan), [Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan), [The difference report](Tutorial-The-Difference-Report) | Every field of a plan, the accessors, `valuation` and `extra`, absent fields, the difference report |
| [Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution), [Comparing on dep1ex01](Tutorial-Comparing-On-dep1ex01) | The linear-programming benchmark, `linearize`, declarations, a first labour comparison |
| [Several periods](Tutorial-Several-Periods), [The two-year experiment](Tutorial-The-Two-Year-Experiment), [Your own evolution rule](Tutorial-Your-Own-Evolution-Rule) | `run_periods`, evolution rules, warm starts, cross-period differences |
| [Real input-output data](Tutorial-Real-Input-Output-Data), [Loading WIOD](Tutorial-Loading-WIOD), [Labour in WIOD](Tutorial-WIOD-Labour), [The observed plan](Tutorial-The-Observed-Plan) | Loading WIOD 2016 and choosing a labour measure |
| [Building your own economy](Tutorial-Building-Your-Own-Economy), [An economy from a spreadsheet](Tutorial-Economy-From-A-Spreadsheet), [Changing an economy](Tutorial-Changing-An-Economy) | An economy typed by hand or read from a spreadsheet |
| [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure), [An iterative procedure](Tutorial-An-Iterative-Procedure), [Using the seed](Tutorial-Using-The-Seed) | The `solve(economy, seed)` interface, `iterate`, seeds |
| [Checking your mechanism](Tutorial-Checking-Your-Mechanism), [Bads and technology margins](Tutorial-Bads-And-Technology-Margins), [Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism) | Differences, homogeneity, technology margins |
| [Reproducible results](Tutorial-Reproducible-Results), [The run configuration](Tutorial-The-Run-Configuration), [Repeating a run](Tutorial-Repeating-A-Run) | The run configuration document, and what to publish |

The [reference index](Reference-Index) lists every public name with its parameters and errors. The [Glossary](Glossary) defines the terms.

## Install

demplan needs Python 3.10 or newer and installs from PyPI. Ready-built packages cover Windows (64-bit), macOS and Linux (x86-64 and ARM64), so no compiler is needed. On macOS and Linux:

```sh
mkdir my-research
cd my-research
python3 -m venv .venv
source .venv/bin/activate
python -m pip install demplan
```

On Windows, in PowerShell, the third and fourth lines are `python -m venv .venv` and `.venv\Scripts\Activate.ps1`.

`my-research` holds the virtual environment, your scripts and your data; the tutorial uses the same layout. `python -m pip install --upgrade demplan` updates the library.

Download at least one published economy into `my-research`. Each dep1ex archive is about 56 MB:

```sh
curl -sSL -o dep1ex01.clj.gz https://www.szcz.org/depexperiments/dep1ex01.clj.gz
```

In PowerShell, type `curl.exe` instead of `curl`.

[Installing](Tutorial-Installing) covers each operating system, and [Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting) the common errors and building from source on other systems.

## Your first run

`HahnelBook2021` is the iterative price procedure of Hahnel (2021), *Democratic Economic Planning*, chapter 9, with the price-update rule of the program that produced the book's tables.

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run(HahnelBook2021(), economy, seed=0)

print(result.summary.rounds, result.summary.converged, result.summary.diverged)
```

```text
12 True False
```

`result.plan` holds the whole plan, and `result.differences` the report of what it leaves over or short. [First run](Tutorial-First-Run) explains the summary; [Reading a plan](Tutorial-Reading-A-Plan) reads the rest, and [The difference report](Tutorial-The-Difference-Report) the report.

`load_dep1ex` sets the endowment of natural resources and labour to 1000, the value the published experiments state. It is a parameter because it matters: at a 3% threshold, dep1ex01 converges in 19 rounds at an endowment of 1000 and in 43 at 500.

## The two data structures

An `Economy` is one period of an economy, and a `Plan` is one period's plan. [Economy](Reference-Economy) and [Plan](Reference-Plan) describe every column. [`docs/spec.md`](https://github.com/enshulv/demplan/blob/master/docs/spec.md) is the full specification. [Building your own economy](Tutorial-Building-Your-Own-Economy) builds one by hand.

**`Economy`** holds one period as column tables:

- commodities, each with an endowment;
- producing units, each with its inputs, one or more output entries and a technology label such as `"leontief"` or `"cobb_douglas"`;
- consumer units.

It has no prices and no classes of commodity. An `Economy` cannot be changed after it is built. To move to the next period, build a new one with `dataclasses.replace`, which validates it again.

<details>
<summary>Where a label such as a commodity's class goes</summary>

A label a loader or a prefab needs goes into a named `extra` collection under a key it owns. The dep1ex loader writes each commodity's class into `commodity_extra["hahnel_kind"]`, and `demplan.prefabs.hahnel` turns those labels into the commodity lists the library's tools take (`hahnel.labor(economy)`, `hahnel.shared_goods(economy)` and others).

</details>

**`Plan`** is one period's plan, in two layers:

- The physical layer is the allocation: `output` (one quantity per output entry), `input_use`, `consumption` (per consumer unit and commodity), `consumption_commodity` and `shared_use` (what consumer units use in common).
- The extension layer holds `valuation` (indicative prices, labour values, shadow prices, income, expenditure) and `extra` (any other arrays your mechanism wants to record).

A mechanism that has no per-consumer consumption declares that field absent by passing `None`; the library then refuses to treat the missing quantity as zero. `StatedPlan` and `AllocatedPlan` say whether `consumption` is what the consumer units asked for or what they were given.

## What every run reports

`run` reads the plan it returns and attaches `result.differences`. The report gives:

- supply minus use per commodity;
- income minus expenditure per consumer unit;
- the smallest value and number of negatives in each quantity and price.

Every number is signed, and nothing in a report says "passed" or "failed". A number the report cannot form is `None` with a sentence saying why, never zero.

Declarations the report needs are arguments you pass, such as which `valuation` key holds the prices (`price=`) and which commodities are bads (`bads=`). `plan_differences(economy, plan)` computes the same report for any plan, from any source. See [The difference report](Tutorial-The-Difference-Report#step-6-declare-the-price).

## Writing your own coordination procedure

A coordination procedure is any object with one method:

```python
def solve(self, economy, seed):
    ...
    return plan
```

That is the whole interface. You do not have to subclass anything or merge your code into the library to get the data model, the loaders, round counting, the difference report and the determinism check.

Three ways in, from least to most work:

1. **Change only the price-update rule.** `HahnelBook2021(price_rule=...)` takes a rule that receives the current price, the surplus, the relative imbalance and the state the previous round returned, and returns the next price and the next state. `stateless(f)` in `demplan.prefabs.hahnel` turns a function of the first three into a rule. [The price rule](Reference-Hahnel#the-price-rule) has a worked example.
2. **Change the loop but keep the councils.** `CouncilModel` in `demplan.prefabs.hahnel` is the councils' side of the procedure, with `initial_state`, `step`, `converged` and `plan_of` in the shape `iterate` takes. Using it commits you to the theory its docstring states.
3. **Write `solve` from scratch.** `demplan.tools` has the closed forms of Leontief and Cobb-Douglas technology if they help.

If your procedure iterates to a fixed point, run the loop through `iterate(init, step, converged, max_rounds, plan_of=...)`. The library then counts rounds, applies the cap and stops when a plan goes non-finite, which it cannot do from outside. See [An iterative procedure](Tutorial-An-Iterative-Procedure).

> [!NOTE]
> Rounds are counted as calls to `step`, and convergence is tested after every `step`, never on the starting state. Published round counts depend on this definition, so state it when you report one.

## Several periods

`run_periods(economy, procedure, periods, seed, advance=..., next_procedure=...)` runs a procedure period after period.

- Without `advance`, every period solves the same economy. With it, your evolution rule builds each period's economy from the previous economy and plan.
- `next_procedure` builds each period's procedure from the previous plan, which is how a warm start carries prices forward.
- The Hahnel prefab provides both for the book's two-year experiments (`perturb_exponents` and `WarmStart`).
- The result carries cross-period differences, including a coverage table of what the data model cannot test.

See [Several periods](Tutorial-Several-Periods).

## Real input-output data

`load_wiod(path, year, labor=None, sea=None, exchange_rates=None)` reads one year (2000 to 2014) of the World Input-Output Database, 2016 release. It returns an economy with one Leontief producing unit per product with positive output, plus the year's observed flows as an `AllocatedPlan`.

The world input-output table has no labour data. `labor="compensation"` or `labor="hours"` adds labour from the release's socio-economic accounts, and choosing between them, or neither, is your theoretical decision.

Purchases of a product that no unit produces are not input entries. Each unit's total is in `unit_extra["unproduced_input_use"]`, and the loader warns about them. See [Loading WIOD](Tutorial-Loading-WIOD).

## Randomness and reproducibility

A run is reproducible from one integer seed.

- `split_seed(seed, n)` derives `n` independent sub-seeds; `rng(seed)` returns a numpy generator.
- `check_determinism(procedure, economy, seed, n=3)` runs your procedure `n` times with the same seed and compares the plans bit for bit, including the extension layer. It is a tool, not a gate: randomised procedures are legitimate research, and what it checks is that the same seed gives the same plan.
- `run_configuration(procedure, economy, seed, plan=plan)` returns a settings document you can save with `to_json` and someone else can load with `from_json`. The economy is recorded as a content hash with one digest per column, so `compare_economy_digests(recorded, current)` can tell you which column differs when two runs disagree.

For the library's own procedures, the configuration records a hash of the source file. For yours, it records your parameters but not a hash of your code; use version control for that. See [The run configuration](Tutorial-The-Run-Configuration#what-is-in-runjson).

## Comparing with the reference solution

The reference solution is a centrally computed optimum on the same `Economy`, under an objective you declare. It is a benchmark, not a claim about what planning should be.

It is a linear program, so it needs Leontief technology. For a Cobb-Douglas economy such as dep1ex, `linearize(economy, plan)` first fixes the input ratios a plan chose as Leontief coefficients.

```python
from demplan import MinimizeLabor, input_use_on, load_dep1ex, reference_solution, run
from demplan.prefabs import HahnelBook2021, hahnel
from demplan.tools.linearize import linearize

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

labor = hahnel.labor(economy)
public = hahnel.shared_goods(economy)

floor = plan.total_consumption(economy)
floor[public] = plan.total_output(economy)[public]

objective = MinimizeLabor(floor, counted=labor, shared=public)
best = reference_solution(linearize(economy, plan), objective)

mechanism_labor = input_use_on(economy, plan, labor)
print("status:", best.status)
print(f"labour, iterative procedure: {mechanism_labor:.1f}")
print(f"labour, reference solution:  {best.objective_value:.1f}")
print(f"ratio: {mechanism_labor / best.objective_value:.2f}")
```

```text
status: optimal
labour, iterative procedure: 96539.3
labour, reference solution:  53493.7
ratio: 1.80
```

`counted=` (which commodities are labour), `shared=` (which are used in common) and the floor are your declarations; the library infers none of them from the economy.

Two objectives ship with the library:

- `MinimizeLabor(targets, counted, shared=None)`
- `MaximizeWeightedConsumption(weights, split="equal", shared=None)`

Both carry theoretical commitments, which their docstrings state. You can write your own objective; the attributes it has to declare are documented in `demplan.objectives`.

> [!NOTE]
> **Read this before quoting a comparison.** Linearization turns decreasing returns to scale into constant returns and anchors the benchmark on the plan being compared, so the resulting gap is an upper bound, not an estimate. The reference solution also assumes a closed economy, non-negativity and free disposal, and its result does not yet report any of these assumptions.

[Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution) explains the benchmark on a small economy, and [Comparing on dep1ex01](Tutorial-Comparing-On-dep1ex01) works through the case above, including how much a different floor moves the number.

## Checking a mechanism

None of these reports carries a tolerance or a pass/fail field.

- `technology_margins(economy, plan, technologies)` gives, for each output entry, what the unit's planned inputs can produce minus what the plan records. The library reads the labels `LEONTIEF` and `COBB_DOUGLAS` by itself. For any other label, including dep1ex's, you pass the technology (`{hahnel.TECHNOLOGY: hahnel.technology()}`), and units without one are listed as missing rather than read under a guessed technology.
- `check_homogeneity(procedure, economy, seed, rescale, factor)` reruns a procedure on rescaled inputs and reports how far the plan moved. With only the starting prices rescaled, it is a test of start-independence; with every nominal quantity rescaled, a test of homogeneity of degree zero.
- `compare_plans(a, b)` gives the largest relative difference per physical field, and `input_use_on(economy, plan, commodities)` totals input use over the commodities you name.

See [Checking your mechanism](Tutorial-Checking-Your-Mechanism) and the two pages after it, [Bads and technology margins](Tutorial-Bads-And-Technology-Margins) and [Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism).

## What the library does not promise

- It does not validate your economics. A structurally valid plan can still be a bad plan.
- It does not decide which measure a comparison should use. Declare yours.
- It does not read or hash your code.
- The `source_digest` of a library procedure covers the whole module file, so it changes when a docstring changes, not only when behaviour does.
- It does not yet record the declarations behind a report (`bads`, `price`, `resources`, `counted`, `shared`) in the run configuration document. Write them down with your results.

## Getting help, and reporting a problem

Open an [issue](https://github.com/enshulv/demplan/issues). If a number from demplan disagrees with a paper, another implementation or your own calculation, include the economy, the seed and the code you ran. That kind of report is the most valuable one an outside reader can send, and it is dealt with first.

## Citing

Cite the version you used; each release has its own DOI on Zenodo, and [10.5281/zenodo.23010110](https://doi.org/10.5281/zenodo.23010110) stands for all versions. The README section "How to cite" has the full reference.

## Next

[Tutorial: Before you start](Tutorial-Before-You-Start).
