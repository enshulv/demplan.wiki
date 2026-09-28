# Glossary

This page defines, in plain words, every term the tutorial and reference pages use. Each entry starts with a one-sentence definition; where a tutorial page shows the term at work, the entry links to it.

**Before this page:** nothing. The tutorial pages link here the first time they use a term; you can also read it from top to bottom.

The design documents keep their own [glossary](https://github.com/enshulv/demplan/blob/master/docs/glossary.md), and this page uses the same words with the same meanings.

| Section | Terms |
|---|---|
| [Economics and planning](#economics-and-planning) | [Bad](#bad) · [Budget difference](#budget-difference) · [Cobb-Douglas technology](#cobb-douglas-technology) · [Cold start](#cold-start) · [Commodity](#commodity) · [Consumer unit](#consumer-unit) · [Coordination procedure](#coordination-procedure) · [Economy](#economy) · [Endowment](#endowment) · [Entitlement](#entitlement) · [Evolution rule](#evolution-rule) · [Facilitation board](#facilitation-board) · [Final consumption](#final-consumption) · [Hahnel model](#hahnel-model) · [Indicative price](#indicative-price) · [Input-output coefficient](#input-output-coefficient) · [Iteration](#iteration) · [Joint product](#joint-product) · [Leontief technology](#leontief-technology) · [Linear program](#linear-program) · [Material balance](#material-balance) · [Objective](#objective) · [Period](#period) · [Plan](#plan) · [Producing unit](#producing-unit) · [Reference solution](#reference-solution) · [Relative imbalance](#relative-imbalance) · [Returns to scale](#returns-to-scale) · [Round](#round) · [Shadow price](#shadow-price) · [Shared use](#shared-use) · [Threshold](#threshold) · [Warm start](#warm-start) |
| [demplan](#demplan) | [Absent field](#absent-field) · [Accessor](#accessor) · [Allocated plan](#allocated-plan) · [Converged](#converged) · [Coverage table](#coverage-table) · [Declaration](#declaration) · [dep1ex](#dep1ex) · [Difference](#difference) · [Diverged](#diverged) · [Extension layer](#extension-layer) · [Extra bag](#extra-bag) · [Hahnel class label](#hahnel-class-label) · [Homogeneity of degree zero](#homogeneity-of-degree-zero) · [Linearization](#linearization) · [N/A reason](#na-reason) · [Non-negativity check](#non-negativity-check) · [Output entry](#output-entry) · [Physical layer](#physical-layer) · [Prefab](#prefab) · [Residual](#residual) · [Round cap](#round-cap) · [Run](#run) · [Seed](#seed) · [Start-independence](#start-independence) · [Stated plan](#stated-plan) · [Technology label](#technology-label) · [Technology margin](#technology-margin) · [Valuation](#valuation) · [WIOD](#wiod) |
| [Software and the terminal](#software-and-the-terminal) | [Activate](#activate) · [Array](#array) · [Class](#class) · [Dataclass](#dataclass) · [Decorator](#decorator) · [dtype](#dtype) · [Folder](#folder) · [Function](#function) · [git](#git) · [Import](#import) · [Index](#index) · [Library](#library) · [maturin](#maturin) · [Method](#method) · [numpy](#numpy) · [Package](#package) · [PATH](#path) · [pip](#pip) · [Prompt](#prompt) · [Python](#python) · [Rust](#rust) · [SciPy](#scipy) · [Script](#script) · [Terminal](#terminal) · [Traceback](#traceback) · [Tuple](#tuple) · [Virtual environment](#virtual-environment) |

## Economics and planning

The economics and planning terms the pages use.

### Bad

A commodity with negative value, such as an emission.

Which commodities are bads is your declaration, passed as `bads=`. The Hahnel model has none.

The non-negativity check does not check a bad's price, because a bad may carry a negative price. It still checks its quantities.

### Budget difference

Income minus expenditure, per consumer unit.

The library computes it only when the plan carries a price, `income` and `expenditure` in its `valuation`, and you name the price with `price=`. See [Reading a plan](Tutorial-The-Difference-Report#step-6-declare-the-price).

### Cobb-Douglas technology

A production function in which output is a product of powers of the inputs:

```math
Q = a \cdot x_1^{b_1} \cdot x_2^{b_2} \cdots
```

The library's label for it is `cobb_douglas`. The dep1ex units use a variant with an effort factor, labelled `hahnel_cobb_douglas_effort`.

<details>
<summary>Substitution and returns to scale under Cobb-Douglas</summary>

Inputs can substitute for one another. When the exponents $`b`$ sum to less than 1, the unit has decreasing returns to scale.

</details>

### Cold start

A planning run in which every indicative price starts from the same arbitrary value.

The value is 700 in the dep1ex experiments. Year one of the published experiments is a cold start. Its opposite is a [warm start](#warm-start).

### Commodity

Anything a plan accounts for in physical units: a good, a natural resource, a kind of labour.

Each commodity is one row of the commodity table of an [economy](#economy) and is known by its [index](#index).

### Consumer unit

An agent on the consumption side of an economy: a household, a region, a consumer council.

One row of the plan's `consumption` table is one consumer unit.

### Coordination procedure

The planning mechanism: the method that takes an economy and produces a plan.

In demplan it is any object with a method `solve(economy, seed)` that returns a `Plan`. You write it, or use a [prefab](#prefab). It is called `Procedure` in the code.

### Economy

One period of an economy, as three tables, held in a Python object of type `Economy`.

The three tables are:

- commodities, with their endowments;
- producing units, with their inputs, outputs and technology labels;
- consumer units.

<details>
<summary>What an Economy does not hold, and how to move to another period</summary>

An `Economy` holds no prices and no classes of commodity. It cannot be changed after it is built; to move to another period, you build a new one.

</details>

### Endowment

The quantity of a commodity available in the period without producing it: natural resources and labour.

Produced goods have an endowment of 0. The dep1ex files do not contain it; `load_dep1ex` sets 1000, the value the published experiments state.

### Entitlement

What a consumer council may spend in the period, in the Hahnel model.

It is 5000 for every council in dep1ex01. It is a flow given from outside, not a stock of money that accumulates. In a plan it appears as `valuation["income"]`.

### Evolution rule

What the economy becomes after one period's plan: capital accumulation, technical change, resource depletion, population change.

It belongs to you, and it is an argument (`advance`) of the multi-period tool. [The two-year experiment](Tutorial-The-Two-Year-Experiment) uses one, and [Your own evolution rule](Tutorial-Your-Own-Evolution-Rule) writes one.

It is not called an iteration rule; see [iteration](#iteration).

### Facilitation board

In participatory planning, the body that publishes indicative prices and adjusts them between rounds.

In the Hahnel model it measures each commodity's relative imbalance and applies the price-update rule.

### Final consumption

Goods that leave production for the consumer units, as opposed to goods used as inputs.

The reference solution's objectives are stated in terms of it.

### Hahnel model

The participatory planning model whose computer experiments Hahnel (2021), *Democratic Economic Planning*, chapter 9, reports.

Worker councils and consumer councils propose at indicative prices, and a facilitation board adjusts the prices until every commodity's relative imbalance is below a threshold. demplan's prefab `HahnelBook2021` runs it.

### Indicative price

A price the facilitation board publishes as an estimate of social cost, for the councils to plan against.

Nothing is bought or sold at it, so it is not a market price. In a Hahnel plan it is `valuation["indicative_price"]`.

### Input-output coefficient

Under Leontief technology, the quantity of an input a unit needs per unit of its output.

`linearize` computes these coefficients from a plan.

### Iteration

The rounds inside one run of a coordination procedure, as in "converged after 12 iterations".

Moving from one period to the next is not called iteration; it is evolution.

### Joint product

Two or more commodities made by the same producing unit.

The data model allows them: a unit may list several output entries. The reference solution, `linearize` and some tools do not accept such units yet.

### Leontief technology

A production function with fixed input proportions: to make one unit of output, a unit needs fixed quantities of each input.

The library's label for it is `leontief`. The reference solution needs it.

<details>
<summary>Returns to scale and substitution under Leontief</summary>

Doubling output doubles every input. This means constant returns to scale and no substitution between inputs.

</details>

### Linear program

A problem of choosing numbers that make a total as small or as large as possible while a set of linear inequalities holds.

The reference solution is one.

### Material balance

For each commodity, supply minus use.

- Supply is output plus endowment.
- Use is input use plus consumption plus shared use.

A positive number means the plan leaves some of the commodity unused; a negative number means it uses more than exists.

### Objective

What the reference solution optimises, which you declare.

It also says how final consumption is shared among consumer units. Every objective carries a theoretical commitment, and the library sets no default.

<details>
<summary>Two examples of objectives</summary>

- "deliver this much final consumption with the least labour" (`MinimizeLabor`);
- "maximise this weighted sum of final consumption" (`MaximizeWeightedConsumption`).

</details>

### Period

The time span one `Economy` and one `Plan` describe, such as a year.

`Economy.period` is its number, starting at 0.

### Plan

What a coordination procedure decided for one period, as a Python object of type `Plan`.

It has two layers:

- the [physical layer](#physical-layer): who makes, uses and gets how much of what;
- the [extension layer](#extension-layer): prices and other values.

See [Reading a plan](Tutorial-Reading-A-Plan#the-two-layers-of-a-plan).

### Producing unit

An agent that turns inputs into outputs: a firm, a sector, a worker council.

Each producing unit lists its inputs, its [output entries](#output-entry) and a [technology label](#technology-label). It is called a unit in the code.

### Reference solution

The best plan for an economy under an [objective](#objective) you declare, computed centrally as a [linear program](#linear-program).

It is the benchmark demplan offers for comparing mechanisms, not a claim about what planning should be. It needs Leontief technology. See [Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution).

### Relative imbalance

For one commodity, the gap between supply and demand relative to their average:

```math
\left\lvert \frac{2\,(\text{supply} - \text{demand})}{\text{supply} + \text{demand}} \right\rvert
```

The Hahnel procedure stops when the largest relative imbalance over all commodities is below the threshold.

### Returns to scale

How output responds when every input is scaled by the same factor.

- Constant returns: doubling inputs doubles output.
- Decreasing returns: output less than doubles.
- Increasing returns: output more than doubles.

### Round

One step of an iterative procedure.

In the Hahnel procedure a round is the proposals at the current prices, the board's measurement of imbalances, and the price update.

<details>
<summary>How demplan counts rounds</summary>

demplan counts a round each time the procedure's step runs, and tests the stopping rule after every step, never before the first.

</details>

### Shadow price

In a linear program, how much the objective would improve if one more unit of a commodity were available for free.

The reference solution reports one per commodity, in `valuation["shadow_price"]`. A commodity left over at the optimum has a shadow price of 0.

### Shared use

For each commodity, the quantity the consumer units use in common and that is attributed to no single one of them.

One party's use does not reduce another's. In the Hahnel model, the public goods are shared use. The plan field is `shared_use`. It records a use, not a supply.

### Threshold

In the Hahnel procedure, the relative imbalance below which the board declares the plan feasible and stops.

It is 5% by default and 3% in the book's stricter runs. The setting is `threshold_pct`, in percent.

### Warm start

A planning run that starts from the prices where the previous period's run ended, instead of from one arbitrary value.

Year two of the published experiments is a warm start.

## demplan

The names demplan gives to its own concepts.

### Absent field

A physical field of a plan that the mechanism declares it does not have, by passing `None`.

The fields that can be absent are `consumption`, `consumption_commodity` and `shared_use`; `output` and `input_use` cannot be absent. `plan.absent_fields` lists them.

<details>
<summary>What the library does with an absent field</summary>

The library never treats an absent field as zero. An accessor that needs it raises `PlanFieldAbsent`, and a report says it could not compute.

</details>

### Accessor

A function attached to a plan that computes a total from it, such as `plan.total_output(economy)`.

Accessors take the economy the plan was made for.

### Allocated plan

A plan whose `consumption` is what the mechanism handed out to the consumer units (`AllocatedPlan`).

The reference solution returns one. See [stated plan](#stated-plan).

### Converged

`True` in a run's summary when the procedure stopped because its stopping rule held.

- `False`: it stopped for another reason, because it ran out of rounds or it diverged.
- `None`: the procedure did not show its rounds to the library.

### Coverage table

The part of the multi-period report that says, for each of four cross-period quantities, whether it was computed and, if not, why.

The four quantities are:

- cumulative resource use;
- the number of consumer units;
- a non-negative capital stock;
- the stock-flow identity.

See [Your own evolution rule](Tutorial-Your-Own-Evolution-Rule#the-coverage-table).

### Declaration

A list of commodity numbers that you pass to a library function to say which commodities play a role.

The library never infers these groupings from the economy. The declarations are:

- `counted=`: what a cost counts;
- `shared=`: what is used in common;
- `resources=`: what is drawn from the endowment;
- `bads=`;
- `commodities=`.

<details>
<summary>The array a declaration must be, and the helpers for dep1ex</summary>

A declaration is a one-dimensional array of whole numbers (`int64`), each listed at most once.

For dep1ex, `demplan.prefabs.hahnel` builds them from the class labels: `hahnel.labor(economy)`, `hahnel.shared_goods(economy)` and others.

</details>

### dep1ex

The 40 input files of the participatory planning experiments of Hahnel, Szczepanczyk and Weisdorf, `dep1ex01` to `dep1ex40`.

They are published at <https://www.szcz.org/depexperiments/>, and `load_dep1ex` reads them. Each is one economy with 500 commodities, 30,000 worker councils and 30,000 consumer councils, compressed with gzip.

### Difference

The signed gap between the two sides of an accounting identity, such as supply minus use.

The library computes the differences of every plan a run returns (`result.differences`) and of any plan you pass to `plan_differences`.

<details>
<summary>Why it is not called a residual or a violation</summary>

The design documents call it a residual. It is not called a violation, because for some research the gap is the object of study.

</details>

### Diverged

`True` in a run's summary when a quantity in the plan became infinite or undefined during the run, and the library stopped it.

- `False`: the library watched every round and nothing of the kind happened.
- `None`: the library could not watch.

### Extension layer

The part of a plan that depends on the mechanism.

It holds `valuation` (prices, labour values, shadow prices, income, expenditure) and `extra` (other physical quantities). See [physical layer](#physical-layer).

### Extra bag

A named collection of arrays attached to an economy (`commodity_extra`, `unit_extra`, `consumer_extra`) or to a plan (`extra`).

It holds data that the fixed fields have no place for. The loader or mechanism that writes a key decides what it means.

<details>
<summary>Examples of what an extra bag holds</summary>

- the Hahnel class labels;
- the effort parameters of worker councils;
- the effort each council chose.

</details>

### Hahnel class label

The class of a dep1ex commodity: `private_good`, `public_good`, `intermediate`, `natural_resource` or `labor`.

The loader writes it into `commodity_extra["hahnel_kind"]`. It belongs to the Hahnel prefab, not to the data model.

### Homogeneity of degree zero

A property a mechanism may have: scaling every nominal quantity (prices, incomes) by the same factor leaves the physical plan unchanged.

`check_homogeneity` measures how far a mechanism is from it. See [Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism).

### Linearization

Treating the input proportions a plan chose as a fixed Leontief technology: `linearize(economy, plan)`.

It lets the reference solution run on a Cobb-Douglas economy.

<details>
<summary>What linearization costs</summary>

It turns decreasing returns into constant returns, and it anchors the benchmark on that plan.

</details>

### N/A reason

The sentence a report puts beside a number it cannot compute, saying what is missing.

The number is `None`, never 0 and never NaN. The sentence is `why_not_computed`, or an entry of `not_checked`. [Reading a plan](Tutorial-The-Difference-Report#every-reason-a-number-is-not-computed) lists every reason.

### Non-negativity check

The part of the difference report that gives, for each quantity and each registered price, the smallest value and the number of negative values.

It states numbers only; whether a negative value is a problem is your judgement.

### Output entry

One output of a producing unit.

A unit with one output has one output entry; a unit with joint products has several. `Plan.output` holds one quantity per output entry.

### Physical layer

The part of a plan every mechanism produces: `output`, `input_use`, `consumption`, `consumption_commodity` and `shared_use`.

### Prefab

A coordination procedure, with its parameters, set up to reproduce a published study.

Its theoretical commitments belong to it, not to the library. `demplan.prefabs.HahnelBook2021` is the one that ships today.

### Residual

The design documents' word for a [difference](#difference).

### Round cap

The largest number of rounds a procedure may run: `max_rounds`.

It is 250 by default in `HahnelBook2021`. A run that reaches it reports `converged: False` and `diverged: False`.

### Run

One call of a coordination procedure on an economy with a seed, through `run(procedure, economy, seed)`.

It returns the plan, a summary (rounds, converged, diverged, seconds) and the difference report.

### Seed

A whole number from 0 to $`2^{64} - 1`$ that fixes every random choice in a run.

The same seed, economy and procedure give the same plan, bit for bit. A procedure that makes no random choices accepts the seed and ignores it.

### Start-independence

A property a mechanism may have: its final plan does not depend on where its iteration starts.

`check_homogeneity` can measure it by scaling only the starting prices.

### Stated plan

A plan whose `consumption` is what the consumer units asked for (`StatedPlan`).

The Hahnel procedure returns one. The library does not subtract a stated plan's consumption from an allocated plan's, because the two mean different things.

### Technology label

The text naming a producing unit's technology, in `technology_kind`, such as `leontief` or `cobb_douglas`.

Any non-empty text is allowed.

<details>
<summary>Which labels the library reads by itself</summary>

The library reads `leontief` and `cobb_douglas` by itself, and any other label only when you supply an implementation.

</details>

### Technology margin

For one output entry, what the unit's planned inputs can produce under its technology minus what the plan records.

Negative means the plan asks for more than the inputs can make. `technology_margins` computes it. See [Bads and technology margins](Tutorial-Bads-And-Technology-Margins#checking-a-plan-against-a-technology).

### Valuation

The named collection of arrays in a plan that holds values a mechanism computed.

- one per commodity: `indicative_price`, `labor_value` and `shadow_price`;
- one per consumer unit: `income` and `expenditure`;
- any key of the mechanism's own.

### WIOD

The World Input-Output Database, 2016 release: input-output tables of 43 economies and the rest of the world, 2000 to 2014.

`load_wiod` reads one year of it. See [Real input-output data](Tutorial-Real-Input-Output-Data) and [Loading WIOD](Tutorial-Loading-WIOD).

## Software and the terminal

The software terms a reader new to programming meets on the way.

### Activate

To switch a terminal to a virtual environment, so that `python` means the Python inside it.

- On Windows: `.venv\Scripts\Activate.ps1`
- On macOS and Linux: `source .venv/bin/activate`

The prompt then starts with `(.venv)`. It lasts until you close the terminal.

### Array

A numbered list of numbers, or a table of them, all of the same kind.

demplan stores every column of an economy and every field of a plan as a numpy array. `array[0]` is the first entry; `table[0, :3]` is row 0, first three columns.

### Class

A template for objects of one kind, written `class Name:` with its contents indented below.

An object built from it carries the class's settings and can use its methods. A demplan procedure is usually a class with a method `solve`. See [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure#the-python-this-page-uses).

### Dataclass

A class whose settings are declared as fields, one per line, such as `tolerance: float = 1e-9`.

The line `@dataclasses.dataclass` above the class writes the code that builds an object from the fields and prints it with them.

<details>
<summary>Frozen dataclasses</summary>

With `frozen=True`, fields cannot be changed after the object is built; `dataclasses.replace` makes a changed copy.

</details>

### Decorator

A line that starts with `@` directly above a class or function, such as `@dataclasses.dataclass(frozen=True)`.

It hands the class or function to another function, which adds to it.

### dtype

The kind of number an array holds.

`float64` holds numbers with decimals; `int64` holds whole numbers. demplan checks dtypes and refuses an array of the wrong kind instead of converting it.

### Folder

A directory on your disk.

The terminal is always "in" one folder, shown in the prompt.

- `cd name` moves into a folder.
- `cd ..` moves one level up.
- `ls` lists what is in the current folder.

### Function

A named piece of code that takes arguments and returns a value.

You define one with `def name(arguments):` and its indented body; `return` hands the value back. `print(...)` and `load_dep1ex(...)` are functions too. See [Several periods](Tutorial-Your-Own-Evolution-Rule#writing-your-own-evolution-rule).

### git

A program that downloads a project's source code (`git clone`) and later fetches its updates (`git pull`).

### Import

The line at the top of a script that makes a library's functions available.

`from demplan import run` makes `run` usable in the script.

### Index

The position of an entry, counting from 0.

In demplan, a commodity's index is its row number in the commodity table: commodity 0 is the first row. Producing units and consumer units are numbered the same way.

### Library

A collection of ready-made functions that your scripts call.

demplan, numpy and SciPy are libraries.

### maturin

The tool that compiles demplan's Rust core and installs the result into the virtual environment: `maturin develop --release`.

You need it only when you build demplan from source.

### Method

A function defined inside a class.

You call it on an object with a dot, such as `procedure.solve(economy, seed)`. Its first argument, `self`, is the object it was called on.

### numpy

The Python library for arrays of numbers.

demplan's data is numpy arrays, so numpy functions such as `.sum()`, `.max()` and `np.array_equal` work on it.

### Package

A library prepared for installation.

demplan, numpy, SciPy and maturin are installed as packages.

### PATH

The list of folders where the terminal looks for the program you name.

A program that was installed without being added to PATH is not found by name.

### pip

The program that installs Python packages: `python -m pip install <name>`.

### Prompt

The text the terminal shows where you type, such as `PS C:\Users\yourname\my-research>` or `(.venv) yourname@computer my-research %`.

A command has finished when the prompt comes back.

### Python

The programming language your scripts are written in.

demplan needs version 3.10 or newer.

### Rust

A programming language that compiles to fast machine code. demplan's core is written in it.

<details>
<summary>When you need a Rust compiler</summary>

You never write Rust to use demplan, and the ready-built packages on PyPI need no Rust compiler. You need one only to build the library from source.

</details>

### SciPy

A Python library of scientific functions.

demplan uses it to solve the reference solution's linear program.

### Script

A text file whose name ends in `.py`, holding Python commands.

You run it with `python name.py` in a terminal whose current folder holds the file.

### Terminal

A window where you type commands and read their output: PowerShell on Windows, Terminal on macOS and Linux.

### Traceback

The report Python prints when a script stops on an error.

It starts with `Traceback (most recent call last):`. Read its last line first: it names the error and gives the reason.

### Tuple

A fixed sequence of values in round brackets, such as `(60.0, 5.0)`.

A function can return several values as one tuple (`return start, np.inf`), and `output, _ = state` takes a tuple apart into names.

### Virtual environment

A folder (here `.venv`) holding its own copy of Python and its own libraries.

It keeps demplan and its dependencies apart from other Python software on the computer. You [activate](#activate) it in each new terminal.

## Next

[Tutorial: Before you start](Tutorial-Before-You-Start).
