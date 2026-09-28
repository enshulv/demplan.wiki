# Tutorial: Before you start

This page tells you what demplan is, what it does not do, and what you need before you install it.
It also introduces the ten words every later page uses, each with an example from the published
data you will load in the tutorial.

Reading it takes about fifteen minutes and needs no software.

**Before this page:** [Home](Home).

## What demplan is

demplan is a Python [library](Glossary#library) for research on democratic economic planning. A
library is a collection of ready-made functions that you call from your own short programs, called
[scripts](Glossary#script).

demplan has no windows or buttons. You write a script of ten to thirty lines, run it, and read
numbers that the script prints.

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

You do not need to know Python to start:

- On pages 2 to 8 every script is complete. You copy it into a file, save it and run it. Each page
  explains the new pieces of Python where they first appear.
- From page 9 on, you write code of your own: a planning procedure, which in Python is a class with
  a method. [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure) starts with a short
  section that teaches the part of Python it needs, with an example you can run.

<details>
<summary>Where to learn more Python</summary>

The official Python tutorial at <https://docs.python.org/3/tutorial/> covers functions in section
4.8 (*Defining Functions*), lists and list comprehensions in section 5.1 and classes in section 9.

</details>

## Ten words used throughout

The tutorial uses one published economy, dep1ex01, from the participatory planning experiments of
Hahnel, Szczepanczyk and Weisdorf. Hahnel (2021), *Democratic Economic Planning*, chapter 9,
reports the results of these experiments. The examples below come from that file.

### Economy

One period of an economy, held in three tables: a table of commodities, a table of producing units
and a table of consumer units. In demplan it is a Python object of type `Economy`.

It holds no prices; prices belong to a mechanism.

*Example:* dep1ex01 loads as one economy with 500 commodities, 30,000 producing units and 30,000
consumer units, in period 0.

### Commodity

Anything a plan accounts for in physical units: a good, a natural resource, a kind of labour. Each
commodity is a row of the commodity table and has a number, its [index](Glossary#index), starting
from 0.

*Example:* in dep1ex01, commodities are grouped by index:

- 0 to 99 are private goods;
- 100 to 199 are public goods;
- 200 to 299 are intermediate goods;
- 300 to 399 are natural resources;
- 400 to 499 are kinds of labour.

The data model does not know these classes. The dep1ex loader writes them as text labels in a
column called `hahnel_kind`.

### Producing unit

An agent that turns inputs into outputs: a firm, a sector, a worker council. Each producing unit
lists its inputs, its outputs and a label naming its technology.

*Example:* producing unit 0 of dep1ex01 is a worker council. It makes commodity 100, a public good,
from five inputs: commodities 281 and 295 (intermediate goods), 380 (a natural resource), and 426
and 489 (two kinds of labour).

Its technology is [Cobb-Douglas](Glossary#cobb-douglas-technology) with an effort factor: a number
the council chooses, which raises its output and costs its members effort.

### Consumer unit

An agent on the consumption side: a household, a region, a consumer council.

*Example:* consumer unit 0 of dep1ex01 is a consumer council with an
[entitlement](Glossary#entitlement) of 5000 and a utility function over 100 private and 100 public
goods.

A utility function is a formula that says how much the council values each bundle of goods. A
public good is one that the consumer units use in common, such as a park, rather than one each.

### Endowment

The quantity of a commodity available in the period without producing it. Natural resources and
labour have an endowment; produced goods have an endowment of 0.

*Example:* dep1ex01 has an endowment of 1000 for each of its 100 natural resources and each of its
100 kinds of labour. The data file does not contain this number. The published experiments state
it, and the loader applies it unless you pass another value.

### Plan

What a mechanism decided for one period: how much each producing unit makes, how much of each input
it uses, what each consumer unit gets, and any prices or other values the mechanism computed. In
demplan it is a Python object of type `Plan`.

*Example:* in the plan the tutorial computes, producing unit 0 makes 4.027 units of commodity 100
and uses 0.665 units of commodity 281.

### Coordination procedure

The planning mechanism itself: the method that takes an economy and produces a plan. In demplan it
is any object with a method `solve(economy, seed)` that returns a plan. You can use one that ships
with the library or write your own.

*Example:* `HahnelBook2021` is the iterative price procedure of Hahnel (2021), chapter 9. On
dep1ex01 it stops after 12 rounds at a 5% threshold. In each round:

1. Worker councils and consumer councils propose at the current
   [indicative prices](Glossary#indicative-price).
2. A [facilitation board](Glossary#facilitation-board) moves each price against the gap between
   supply and demand.

The rounds stop when every commodity's gap is below a threshold.

### Seed

A whole number that fixes every random choice in a run. Two runs with the same seed, on the same
economy, with the same procedure, give the same plan, bit for bit. A seed is how someone else
repeats your run.

*Example:* the tutorial runs with `seed=0`. `HahnelBook2021` makes no random choices, so it gives
the same plan whatever seed you pass. The two-year experiments of the book do make random choices,
and there the seed decides them.

### Reference solution

The best plan for the same economy under an objective you declare, computed centrally by a solver
for [linear programs](Glossary#linear-program). It is a benchmark for measuring a mechanism, not a
claim about how planning should work.

*Example:* asked to deliver the same final consumption as the iterative procedure's plan with the
least labour, the reference solution needs 53,493.7 units of labour. The iterative procedure's plan
uses 96,539.3. The [comparison page](Tutorial-Comparing-With-The-Reference-Solution) explains why
this gap is an upper bound and not an estimate.

### Difference (residual)

The signed gap between the two sides of an accounting identity, such as supply minus use of a
commodity.

An accounting identity is an equation that holds by the definition of its terms when the books are
complete: what is supplied of a commodity is either used or left over.

A difference is not a "violation". It is a number you study, and in some research it is the object
of study. The design documents call it a residual; the code and these pages call it a difference.

*Example:* in the tutorial plan, supply minus use lies between 14.9 and 45.9 for every commodity,
so the plan leaves some of every commodity unused.

## Next

[Tutorial: Installing](Tutorial-Installing). The [Glossary](Glossary) defines every other term the
tutorial uses.
