# demplan wiki

demplan is shared research infrastructure for democratic economic planning: one data model that
several planning mechanisms can run on, deterministic seeding, raw outputs, and a centrally
computed reference solution to compare mechanisms against.

This wiki has a tutorial that starts from an empty computer, a reference for every public name,
and longer guides. Pick your starting page from the table below. The
[README](https://github.com/enshulv/demplan#readme) explains why the library exists and what the
reproduction of the published participatory planning experiments found. [Status](#status) lists
what the library can and cannot do yet.

## Where to start

| You are | Read |
|---|---|
| A researcher who has never used Python and wants to run or compare planning mechanisms | [Tutorial: Before you start](Tutorial-Before-You-Start), then the tutorial pages in order |
| A researcher who wants a one-page overview first | [For Researchers](For-Researchers) |
| Looking up what a function, parameter or error message means | [Reference index](Reference-Index) or [Reference: Errors](Reference-Errors) |
| Unsure what a word means | [Glossary](Glossary) |
| Looking for the exact model and formulas of a planning mechanism | [Mechanisms](Mechanisms) |
| A developer who wants to contribute code, data loaders or documentation | [For Contributors](For-Contributors) |
| Anyone who wants to know how far to trust the results | [Quality Assurance](Quality-Assurance) |
| Anyone comparing with the published experiments or their implementations | [Limitations of Existing Implementations](Limitations-of-Existing-Implementations) |
| Anyone contributing with the help of an AI agent | [AI Development Guide](AI-Development-Guide) |

## Tutorial

The tutorial takes you from installing Python to running, checking and publishing your own
planning mechanism. It has twelve chapters; most go on over one to three more pages, named after
the chapter below and listed in the sidebar. Follow the pages in order; each one starts where the
last one stopped.

1. [Before you start](Tutorial-Before-You-Start): what demplan is and is not, what you need,
   and the words used throughout.
2. [Installing](Tutorial-Installing): Python, a virtual environment and the library, on
   Windows, macOS and Linux; continued in [Installing demplan](Tutorial-Installing-Demplan).
   [Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting) is for when a step fails.
3. [First run](Tutorial-First-Run): load a published economy, run the Hahnel procedure, read
   the result; continued in [Rounds and settings](Tutorial-Rounds-And-Settings).
4. [How an economy is stored](Tutorial-How-An-Economy-Is-Stored): the arrays that hold each
   unit's inputs and outputs.
5. [Reading a plan](Tutorial-Reading-A-Plan): every field of a plan, and the report of what
   it leaves over or short; continued in [Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan)
   and [The difference report](Tutorial-The-Difference-Report).
6. [Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution):
   the linear-programming benchmark and what it assumes; continued in
   [Comparing on dep1ex01](Tutorial-Comparing-On-dep1ex01).
7. [Several periods](Tutorial-Several-Periods): static and evolving economies, warm starts;
   continued in [The two-year experiment](Tutorial-The-Two-Year-Experiment) and
   [Your own evolution rule](Tutorial-Your-Own-Evolution-Rule).
8. [Real input-output data](Tutorial-Real-Input-Output-Data): the World Input-Output Database;
   continued in [Loading WIOD](Tutorial-Loading-WIOD), [Labour in WIOD](Tutorial-WIOD-Labour)
   and [The observed plan](Tutorial-The-Observed-Plan).
9. [Building your own economy](Tutorial-Building-Your-Own-Economy): by hand or from a
   spreadsheet; continued in [An economy from a spreadsheet](Tutorial-Economy-From-A-Spreadsheet)
   and [Changing an economy](Tutorial-Changing-An-Economy).
10. [Writing your own procedure](Tutorial-Writing-Your-Own-Procedure): the Python classes a
    procedure needs, and the one-method interface; continued in
    [An iterative procedure](Tutorial-An-Iterative-Procedure) and
    [Using the seed](Tutorial-Using-The-Seed).
11. [Checking your mechanism](Tutorial-Checking-Your-Mechanism): differences, homogeneity,
    technology margins; continued in
    [Bads and technology margins](Tutorial-Bads-And-Technology-Margins) and
    [Homogeneity and determinism](Tutorial-Homogeneity-And-Determinism).
12. [Reproducible results](Tutorial-Reproducible-Results): recording a run, and what to
    publish with a paper; continued in [The run configuration](Tutorial-The-Run-Configuration)
    and [Repeating a run](Tutorial-Repeating-A-Run).

## Mechanisms

One page per planning mechanism that ships with the library: the participants' models,
the formulas they solve, the price-adjustment and stopping rules, and the sources.

- [Hahnel (2021)](Mechanism-Hahnel-2021): worker and consumer councils and a facilitation
  board adjusting indicative prices.

## Reference

One page per part of the library. Each lists every parameter with its type, default and
meaning, what comes back, the errors with their exact messages, and an example that runs.

- [Reference index](Reference-Index): every public name, one line each.
- [Economy](Reference-Economy) and [Plan](Reference-Plan): the data model.
- [Running a procedure](Reference-Running): `run`, `iterate`, `run_periods`, seeds.
- [Reference solution](Reference-Reference-Solution): the benchmark, objectives, `linearize`.
- [Checks and residuals](Reference-Checks-And-Residuals): difference reports, indicators,
  technology margins, self-tests.
- [Loaders](Reference-Loaders): dep1ex and WIOD.
- [Hahnel prefab](Reference-Hahnel): the published participatory planning procedure.
- [Run configuration](Reference-Run-Configuration): the JSON record of a run.
- [Errors](Reference-Errors): every exception and message.

## Other places

- **Design documents**: [`docs/`](https://github.com/enshulv/demplan/tree/master/docs) in the
  repository. `docs/spec.md` is the current rules; `docs/decisions/` records why each rule is
  what it is, including the options that were turned down.
- **Questions, bug reports, requests**:
  [issues](https://github.com/enshulv/demplan/issues).
- **How to contribute**:
  [CONTRIBUTING.md](https://github.com/enshulv/demplan/blob/master/CONTRIBUTING.md).

## Status

Version 0.1.1, early. The two lists below are the full record of what the library has and what
it does not have yet.

### What exists

- **Data model.** `Economy` for one period, joint products included, and `Plan` with its
  physical and extension layers.
- **Loaders.** The dep1ex archives of the participatory planning experiments, and the WIOD
  2016 release one year at a time, with a choice of labour measure and the year's recorded
  flows as an observed plan.
- **Running.** `run`, `iterate`, and `run_periods` for static and evolving economies, with
  seeds split deterministically from one number.
- **One published procedure.** The Hahnel (2021) prefab, `HahnelBook2021`.
- **Reference solution.** A linear program for Leontief economies, two objectives, and
  `linearize` for Cobb-Douglas ones.
- **Residual reports.** Material balance, budget and non-negativity on every run; cumulative
  resource use and the consumer-unit count across periods.
- **Checks.** Technology margins, the homogeneity and determinism self-tests, and two
  indicators, `compare_plans` and `input_use_on`.
- **Reproducibility tools.** The run configuration document, with a digest of the economy and
  the origin of the procedure.

### What does not exist yet

- data sources other than dep1ex and WIOD 2016: EXIOBASE, emission accounts, the formats of
  other implementations;
- an on-disk output format and a run manifest; plans come back as arrays in memory;
- a capital stock, and the identity that carries a stock from one period to the next;
- a record of the report declarations (`bads`, `price`, `resources`) in the run configuration
  document, and a way to declare where your own procedure comes from;
- a reference solution that reports the assumptions built into it: Leontief technology,
  constant returns after `linearize`, a closed economy, non-negativity and free disposal;
- joint products in the reference solution, `linearize` and the two technology helpers;
- stable identifiers: rows are numbered, so removing a row renumbers the rest;
- a second published procedure;
- prebuilt packages for systems other than 64-bit Windows, macOS and Linux on x86-64 or ARM64:
  elsewhere, pip compiles demplan during installation, which takes minutes and needs a C linker.

> [!NOTE]
> The design documents were first written in Chinese and translated, so wording errors are
> likely.

Next: [Tutorial: Before you start](Tutorial-Before-You-Start).
