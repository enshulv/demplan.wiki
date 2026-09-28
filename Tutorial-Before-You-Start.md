# Tutorial: Before you start

This page tells you what demplan is, what it does not do, and what you need before you install it.
It also introduces the ten words every later page uses, each with an example from the published
data you will load in the tutorial.

Reading it takes about fifteen minutes and needs no software.

**Before this page:** [Home](Home).

## What you will learn

- Say what demplan does for you and which decisions stay yours.
- Recognise the three steps every tutorial page repeats: write a script, run it, read what it prints.
- Check that your computer and your time meet what the tutorial needs.
- Use the ten words the tutorial relies on, each tied to an example from the data you will load.

The sections of this page:

| Section | What it tells you |
|---|---|
| [What demplan is](#what-demplan-is) | What the library gives you |
| [What working with demplan looks like](#what-working-with-demplan-looks-like) | The three steps every page repeats: write a script, run it with a command, read what it prints |
| [What demplan does not do](#what-demplan-does-not-do) | Four things that stay your decision |
| [What you need](#what-you-need) | Computer, disk space, time, one data file; how much Python you need |
| [Ten words used throughout](#ten-words-used-throughout) | Economy, commodity, producing unit, consumer unit, endowment, plan, coordination procedure, seed, reference solution, difference |

## What demplan is

demplan is a Python [library](Glossary#library) for research on democratic economic planning. A
library is a collection of ready-made functions that you call from your own short programs, called
[scripts](Glossary#script).

A function is a named piece of work that the library has already written for you. For example, the
library has a function that reads a data file and hands you the economy it describes. You call it
by writing its name in your script, and you do not need to know how it works inside.

[Python](Glossary#python) is the programming language your scripts are written in. The
[installation page](Tutorial-Installing) installs it.

demplan has no windows or buttons. You write a script of ten to thirty lines, run it, and read
numbers that the script prints. The next section shows what that looks like.

The library gives you four things:

- **One data model.** Every planning mechanism reads the economy in the same form (an
  [economy](Glossary#economy)) and returns its result in the same form (a [plan](Glossary#plan)).
  Two studies that use demplan can therefore run on the same data and be compared.
- **Loaders.** Functions that read published data into that form: the
  Hahnel-Szczepanczyk-Weisdorf experiment files (dep1ex) and the World Input-Output Database (WIOD).
- **A way to run a mechanism.** You hand the library a
  [coordination procedure](Glossary#coordination-procedure) and an economy. The library runs it,
  counts the rounds, times it and reports what the plan leaves over or short.
- **A benchmark.** The [reference solution](Glossary#reference-solution) computes the best plan
  under an objective you state, so you can measure how far a mechanism's plan is from it.

The core of the library is written in Rust, a programming language that runs fast. You never write
Rust. On Windows, macOS and Linux you do not need a Rust compiler either: the library installs
ready-built. The [installation page](Tutorial-Installing) walks you through it.

<details>
<summary>What "compiler" and "ready-built" mean</summary>

A compiler is a program that turns source code, the text a programmer writes, into a program the
computer can run. Turning demplan's Rust code into a runnable library takes a compiler and several
minutes.

"Ready-built" means this has already been done for Windows, macOS and Linux. When you install
demplan on one of these systems, you download the finished result, and nothing is compiled on your
computer.

</details>

## What working with demplan looks like

Every tutorial page repeats the same three steps. This section walks through them once with the
smallest script in the tutorial, the one that the [installation page](Tutorial-Installing) uses to
check that demplan works. You do not have to run anything yet.

```text
  1. you write a file              2. you type a command           3. you read what it prints
┌─────────────────────────────┐   ┌─────────────────────────────┐   ┌──────────────────────┐
│ check_install.py            │   │ python check_install.py     │   │ demplan 0.1.1        │
│                             │──▶│                             │──▶│                      │
│ import demplan              │   │ (typed in a terminal,       │   │ (shown in the same   │
│ print("demplan", ...)       │   │  then Enter)                │   │  terminal)           │
└─────────────────────────────┘   └─────────────────────────────┘   └──────────────────────┘
```

### Step 1: you write a script

A [script](Glossary#script) is a plain text file whose name ends in `.py`. It holds instructions to
Python, usually one per line. You write it in a text editor, such as Notepad on Windows, and save it in a
[folder](Glossary#folder) on your computer.

This is the script from the installation page, saved as `check_install.py`:

```python
import demplan
print("demplan", demplan.core_version())
```

| Line | What it does |
|---|---|
| `import demplan` | Makes the demplan library available to the rest of the script. This is called an [import](Glossary#import). |
| `print("demplan", demplan.core_version())` | Asks demplan for its version number and prints the word `demplan` followed by that number. |

The [installation page](Tutorial-Installing-Demplan#step-5-check-the-installation) goes through these two
lines piece by piece.

### Step 2: you run it with a command

A [terminal](Glossary#terminal) is a window where you type instructions to the computer as text
instead of clicking. Each instruction is called a command: one line of text that names a program
and tells it what to work on. You type it and press Enter.

To run the script above, the command is:

```sh
python check_install.py
```

| Part | Meaning |
|---|---|
| `python` | The program to start: Python. |
| `check_install.py` | What Python should work on: the script file. |

The [installation page](Tutorial-Installing#step-1-open-a-terminal) shows how to open a terminal on
your computer.

### Step 3: you read what it prints

The script's `print` line writes text into the terminal, below the command. For this script it is
one line:

```text
demplan 0.1.1
```

`demplan` is the word the script prints first, and `0.1.1` is the version number the library
reported. Later scripts print more lines, such as the number of rounds a procedure took or the gap
between two plans. Each tutorial page shows the output you should get and explains every line of it.

## What demplan does not do

- **It does not implement markets.** The library covers democratic and participatory planning
  only. The benchmark it compares mechanisms with is a centrally computed optimum, not a market
  outcome.
- **It does not take a side in economic theory.** Prices, labour values, behavioural rules and cost
  measures come with a mechanism. They are not built into the data model. Where a tool does carry a
  theoretical commitment, its documentation says so. An example is an objective that counts only
  labour as a cost.
- **It does not judge your results.** The library is responsible for the process: loading data,
  running the loop, distributing [seeds](Glossary#seed), reporting differences. Whether your
  mechanism is correct, which quantity a comparison should rest on and what the numbers mean are
  your decisions, and your responsibility.
- **It does not replace reading the numbers.** No report in the library says "passed" or "failed".
  Every report states signed numbers, and you decide what size of gap matters.

A signed number is one that keeps its plus or minus sign. For example, a report gives 20 when a plan
leaves 20 units of a commodity over, and −20 when it is 20 units short. It does not say "too much"
or "wrong".

## What you need

- **A computer** running Windows 10 or 11, macOS, or Linux, with an internet connection.
- **About 1 GB of free disk space.** Python, demplan with numpy and SciPy, and one data file
  together take well under this.
- **Permission to install software.** On a work computer you may need your IT department. On Linux
  you need to be able to run `sudo`.
- **About an hour** for installation and the first three tutorial pages. Most of the installation
  time is downloads.
- **One data file.** The tutorial uses `dep1ex01.clj.gz`, about 56 MB. The
  [first-run page](Tutorial-First-Run) shows how to download it.

numpy and SciPy are two libraries for calculating with numbers. demplan uses them, and the
installation brings them in by itself.

`sudo` is a Linux command that runs another command with administrator rights. It asks for your
password first. If your computer is managed by someone else, they may have to run it for you.

You do not need to know Python to start:

- Until [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure), every script is
  complete. You copy it into a file, save it and run it. Each piece of Python is explained where it
  first appears, and later pages link back to that explanation.
- From [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure) on, you write code of your
  own: a planning procedure, which in Python is a class with a method. That page starts with a short
  section that teaches the part of Python it needs, with an example you can run.
- The first pages explain every line. Later pages explain only what is new and link back to the
  first explanation of everything else.

"Class" and "method" are two Python terms that page explains. You do not need them before then.

<details>
<summary>Where to learn more Python</summary>

The official Python tutorial at <https://docs.python.org/3/tutorial/> covers functions in section
4.8 (*Defining Functions*), lists and list comprehensions in section 5.1 and classes in section 9.

</details>

## Ten words used throughout

The tutorial uses one published economy, dep1ex01, from the participatory planning experiments of
Hahnel, Szczepanczyk and Weisdorf. Hahnel (2021), *Democratic Economic Planning*, chapter 9,
reports the results of these experiments. The examples below come from that file.

The ten words build on one another. As you read, keep this picture in mind:

```text
  economy (one period)                           plan (one period)
┌────────────────────────────┐                 ┌────────────────────────────┐
│ commodities + endowments   │   coordination  │ what each producing unit   │
│ producing units            │  ─────────────▶ │ makes and uses, what each  │
│ consumer units             │    procedure,   │ consumer unit gets         │
└────────────────────────────┘   with a seed   └────────────────────────────┘
                                                             │
                                                             ├─▶ differences: supply minus use of each commodity
                                                             └─▶ measured against the reference solution
```

### Economy

One period of an economy, held in three tables: a table of commodities, a table of producing units
and a table of consumer units. In demplan it is a Python object of type `Economy`.

It holds no prices; prices belong to a mechanism.

*Example:* dep1ex01 loads as one economy with 500 commodities, 30,000 producing units and 30,000
consumer units, in period 0.

| Table | Rows in dep1ex01 | One row is |
|---|---|---|
| commodities | 500 | one commodity, numbered 0 to 499 |
| producing units | 30,000 | one worker council |
| consumer units | 30,000 | one consumer council |

A period is the stretch of time one economy describes, such as a year. Periods are numbered from 0,
so period 0 is the first.

<details>
<summary>What "a Python object of type <code>Economy</code>" means</summary>

An object is one value that your script holds under a name and can pass to functions. A number is
an object, a piece of text is an object, and so is a whole economy.

Its type says what kind of value it is. `5` has the type `int` (a whole number) and `"grain"` has
the type `str` (a piece of text). `Economy` is a type that demplan defines. An object of type
`Economy` carries the three tables, and the library's functions know how to read them.

</details>

### Commodity

Anything a plan accounts for in physical units: a good, a natural resource, a kind of labour. Each
commodity is a row of the commodity table and has a number, its [index](Glossary#index), starting
from 0.

Starting from 0 means the first row is commodity 0, the second is commodity 1, and the last of 500
commodities is commodity 499.

*Example:* in dep1ex01, commodities are grouped by index:

- 0 to 99 are private goods;
- 100 to 199 are public goods;
- 200 to 299 are intermediate goods;
- 300 to 399 are natural resources;
- 400 to 499 are kinds of labour.

The data model does not know these classes. The dep1ex loader writes them as text labels in a
column called `hahnel_kind`. These are the labels it writes:

| Indexes | Label in `hahnel_kind` |
|---|---|
| 0 to 99 | `private_good` |
| 100 to 199 | `public_good` |
| 200 to 299 | `intermediate` |
| 300 to 399 | `natural_resource` |
| 400 to 499 | `labor` |

A private good is one that each consumer unit gets for itself, such as food. An intermediate good is
one that producing units use to make other goods and that consumer units do not get.

### Producing unit

An agent that turns inputs into outputs: a firm, a sector, a worker council. Each producing unit
lists its inputs, its outputs and a label naming its technology.

*Example:* producing unit 0 of dep1ex01 is a worker council. It makes commodity 100, a public good,
from five inputs: commodities 281 and 295 (intermediate goods), 380 (a natural resource), and 426
and 489 (two kinds of labour).

The same unit as a table. The group of each commodity follows from its index, as in the table under
[Commodity](#commodity):

| | Commodity | Group |
|---|---|---|
| Makes | 100 | public good (100 to 199) |
| Uses | 281 | intermediate good (200 to 299) |
| Uses | 295 | intermediate good (200 to 299) |
| Uses | 380 | natural resource (300 to 399) |
| Uses | 426 | labour (400 to 499) |
| Uses | 489 | labour (400 to 499) |

Its technology is [Cobb-Douglas](Glossary#cobb-douglas-technology) with an effort factor: a number
the council chooses, which raises its output and costs its members effort.

A technology says how much output a unit gets from given amounts of its inputs. Its label in the
data is `hahnel_cobb_douglas_effort`.

### Consumer unit

An agent on the consumption side: a household, a region, a consumer council.

*Example:* consumer unit 0 of dep1ex01 is a consumer council with an
[entitlement](Glossary#entitlement) of 5000 and a utility function over 100 private and 100 public
goods.

The entitlement is what the council may spend in the period. In dep1ex01 every consumer council has
the same entitlement, 5000.

A utility function is a formula that says how much the council values each bundle of goods. A
public good is one that the consumer units use in common, such as a park, rather than one each.

### Endowment

The quantity of a commodity available in the period without producing it. Natural resources and
labour have an endowment; produced goods have an endowment of 0.

*Example:* dep1ex01 has an endowment of 1000 for each of its 100 natural resources and each of its
100 kinds of labour. The data file does not contain this number. The published experiments state
it, and the loader applies it unless you pass another value.

| Commodity | Group | Endowment |
|---|---|---|
| 0 | private good | 0 |
| 281 | intermediate good | 0 |
| 380 | natural resource | 1000 |
| 426 | labour | 1000 |

Commodity 0 and commodity 281 have to be produced within the period. Commodity 380 and commodity 426
are there from the start, 1000 units of each.

### Plan

What a mechanism decided for one period: how much each producing unit makes, how much of each input
it uses, what each consumer unit gets, and any prices or other values the mechanism computed. In
demplan it is a Python object of type `Plan`.

*Example:* in the plan the tutorial computes, producing unit 0 makes 4.027 units of commodity 100
and uses 0.665 units of commodity 281.

As a reminder, producing unit 0 is the worker council from [Producing unit](#producing-unit):
commodity 100 is the public good it makes, and commodity 281 is its first input. The economy says
which commodities the unit makes and uses; the plan says how much.

### Coordination procedure

The planning mechanism itself: the method that takes an economy and produces a plan. In demplan it
is any object with a method `solve(economy, seed)` that returns a plan. You can use one that ships
with the library or write your own.

`solve(economy, seed)` reads as: a piece of work called `solve` that is given an economy and a seed
and hands back a plan. You meet the seed in the next word.

*Example:* `HahnelBook2021` is the iterative price procedure of Hahnel (2021), chapter 9. On
dep1ex01 it stops after 12 rounds at a 5% threshold. In each round:

1. Worker councils and consumer councils propose at the current
   [indicative prices](Glossary#indicative-price).
2. A [facilitation board](Glossary#facilitation-board) moves each price against the gap between
   supply and demand.

The rounds stop when every commodity's gap is below a threshold.

```text
round 1:     councils propose ──▶ board compares supply and demand ──▶ some gap too large ──▶ board moves prices
round 2:     councils propose ──▶ board compares supply and demand ──▶ some gap too large ──▶ board moves prices
  ...
last round:  councils propose ──▶ board compares supply and demand ──▶ every gap below the threshold ──▶ stop
```

The threshold is the size of gap the procedure accepts, 5% in this example.

### Seed

A whole number that fixes every random choice in a run. Two runs with the same seed, on the same
economy, with the same procedure, give the same plan, bit for bit. A seed is how someone else
repeats your run.

A seed works like the starting position of a shuffled deck of cards. A procedure that has to pick
something at random, such as an order in which to visit units, draws from that deck. With the same
seed, the deck is shuffled the same way and every draw comes out the same.

*Example:* the tutorial runs with `seed=0`. `HahnelBook2021` makes no random choices, so it gives
the same plan whatever seed you pass. The two-year experiments of the book do make random choices,
and there the seed decides them.

### Reference solution

The best plan for the same economy under an objective you declare, computed centrally by a solver
for [linear programs](Glossary#linear-program). It is a benchmark for measuring a mechanism, not a
claim about how planning should work.

An objective is the one thing the reference solution tries to make as small or as large as
possible, such as the labour used. A solver is a program that finds the best plan for that
objective.

*Example:* asked to deliver the same final consumption as the iterative procedure's plan with the
least labour, the reference solution needs 53,493.7 units of labour. The iterative procedure's plan
uses 96,539.3. The [comparison page](Tutorial-Comparing-With-The-Reference-Solution) explains why
this gap is an upper bound and not an estimate.

| Plan | Labour used |
|---|---|
| The iterative procedure's plan | 96,539.3 |
| The reference solution | 53,493.7 |

Final consumption is the goods that reach the consumer units. Both rows deliver the same final
consumption; they differ in how much labour they use for it.

### Difference (residual)

The signed gap between the two sides of an accounting identity, such as supply minus use of a
commodity.

An accounting identity is an equation that holds by the definition of its terms when the books are
complete: what is supplied of a commodity is either used or left over.

A small example with made-up numbers. Supply is what is produced plus the endowment; use is what
producing units use as inputs plus what consumer units get:

| Commodity | Supply | Use | Difference, supply minus use | Reading |
|---|---|---|---|---|
| A | 120 | 100 | 20 | 20 units left over |
| B | 90 | 100 | −10 | 10 units short: the plan uses more than exists |
| C | 100 | 100 | 0 | nothing left, nothing short |

A difference is not a "violation". It is a number you study, and in some research it is the object
of study. The design documents call it a residual; the code and these pages call it a difference.

*Example:* in the tutorial plan, supply minus use lies between 14.9 and 45.9 for every commodity,
so the plan leaves some of every commodity unused.

All 500 differences are positive: like commodity A in the small example, every commodity has some
left over, at least 14.9 units and at most 45.9.

## Key points

- demplan is a Python library: you write short scripts, run them in a terminal and read the numbers
  they print.
- It covers democratic planning only. Its benchmark is the reference solution, a centrally computed
  optimum, not a market outcome.
- Every report states signed numbers. Which gap matters, and what it means, is your decision.
- An economy is one period, held in three tables; a plan is what a procedure decided for that
  period.
- A seed fixes every random choice of a run, so the same seed gives the same plan.
- A difference is supply minus use: positive means left over, negative means short.

## Exercises

No software is needed for these.

1. A plan supplies 75 units of commodity D and uses 80. What is the difference for D, and what does
   it say?

<details>
<summary>Answer</summary>

Supply minus use is $`75 - 80 = -5`$. The plan uses 5 units more of D than exists: it is 5 units
short, like commodity B in the small example above.

</details>

2. In dep1ex01, which group is commodity 250 in, and does it have an endowment?

<details>
<summary>Answer</summary>

Commodities 200 to 299 are intermediate goods, labelled `intermediate`. Produced goods have an
endowment of 0, so commodity 250 has to be produced within the period, like commodity 281 in the
endowment table.

</details>

3. A procedure makes no random choices. You run it once with seed 0 and once with seed 7. Do the
   two plans differ?

<details>
<summary>Answer</summary>

No. A seed changes a run only through the random choices it fixes, and this procedure makes none.
`HahnelBook2021` is such a procedure. You still pass a seed and report it, because other
procedures do make random choices.

</details>

## Next

[Tutorial: Installing](Tutorial-Installing). The [Glossary](Glossary) defines every other term the
tutorial uses.
