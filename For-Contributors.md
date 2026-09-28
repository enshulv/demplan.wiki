# For contributors

This page is for developers who want to contribute code, data loaders, procedures or
documentation. It covers where help is most useful and the design you will be working inside.
The rules are in [CONTRIBUTING.md](https://github.com/enshulv/demplan/blob/master/CONTRIBUTING.md).

- [Where help is most useful](#where-help-is-most-useful): four areas, in rough order of usefulness
- [Design in five rules](#design-in-five-rules) and [Architecture](#architecture): what is settled
- [How changes are checked](#how-changes-are-checked) and [Documentation](#documentation): how a
  change is tested and recorded
- [AI-assisted contributions](#ai-assisted-contributions): see also the
  [AI Development Guide](AI-Development-Guide)

## Where help is most useful

Open an issue before starting on any of these, so the design can be agreed first. They are
listed in rough order of how much duplicated work each would remove from the field.

1. **More input-output data.** WIOD 2016 loads, with labour from its socio-economic
   accounts. EXIOBASE tables and emission accounts do not load yet; a loader that turns them
   into an `Economy` in one command is the next step. `docs/research/wiod-field-mapping.md`
   records how the WIOD release's fields map onto the data model.
2. **Output format.** Long-format Parquet output and a run manifest, so that every number in a
   result can be traced back to the run that produced it.
3. **Interoperability.** Reading the data formats of other planning implementations, and
   exporting plans in a form other tools can check.
4. **More procedures.** Labour-time planning in the tradition of Cockshott and Cottrell, and
   the published algorithms of OLIN-EP and I-EPOS, reimplemented from their papers. Those code
   bases are GPL-licensed and demplan is MIT, so the implementation has to be written from the
   paper, not copied or adapted from their code.

## Design in five rules

These are settled. Each has a decision record in `docs/decisions/` with the reasons and the
alternatives that lost.

1. **The base layer is theory-neutral.** Before adding something to `Economy`, `Plan` or the
   loop, ask which school of economic thought would disagree with it. If you can name one, it
   belongs in an optional tool or a prefab, not in the base layer. Prices are not in
   `Economy`; material balance is a computed residual, not an enforced constraint.
2. **Only two things are fixed**: the `Economy` data model and deterministic seeding.
   Invariants, metrics and comparison benchmarks are optional tools that a researcher chooses
   and declares.
3. **The extension point is an interface, not an operator set.** A coordination procedure is
   any object with `solve(economy, seed) -> Plan`. The library does not break procedures into
   operators, so a researcher never waits for the maintainer to add one.
4. **Comparability comes from raw output.** Two mechanisms are comparable because they ran on
   the same economy and their full plans are kept, not because they were scored by the same
   metric.
5. **The whole economy stays in memory.** One round never touches the disk. The data is
   column arrays of `f64` and `int64`, with variable-length input lists stored flat with
   offsets.

## Architecture

| Layer | Language | Contents |
|---|---|---|
| `crates/demplan-core` | Rust | The `Economy` data model, schema validation, the dep1ex loader. No Python dependency |
| `crates/demplan-py` | Rust (PyO3) | Bindings, built as the extension module `demplan._core` |
| `python/demplan` | Python | The user interface: data classes, `run`, `iterate`, seeds, checks, the reference solution, tools, prefabs |

A TypeScript/WebAssembly front end for visualisation and human-in-the-loop planning is
planned, not built.

<details>
<summary>Why the work is split between Python and Rust</summary>

Python is the primary interface because the users are researchers, and researchers work in
Python notebooks. Rust holds what is slow in Python (parsing large archives) and what has to be
identical across languages (the data model and its validation).

</details>

## How changes are checked

A contributor meets five parts of the approach that the [Quality Assurance](Quality-Assurance)
page describes in full:

- **Reference implementations.** `tests/reference/` holds numpy implementations of the
  published model. The Rust loader is tested against them bit for bit, and the prefab against
  their round counts and final prices.
- **Reproduction targets.** The prefab must keep producing the round counts of the original
  program's output on dep1ex01 to 05: 12, 12, 12, 12, 12 at the 5% threshold, the values Table 9.1
  of Hahnel (2021) prints for experiments 1 to 5, and 19, 20, 19, 19, 19 at 3%. The book lists all
  40 experiments individually; the README compares the prefab with it on all 40.
- **Bit-identical refactors.** A change that is not meant to alter results must leave every plan
  array on dep1ex01 to 05 bit-identical.
- **README examples are tests.** `tests/test_readme_examples.py` runs the code blocks of the
  README, so an example that stops working fails the suite.
- **Mutation testing.** For the key assertions of a change, show that the test fails when the
  behaviour it protects is broken.

## Documentation

`docs/` has three kinds of document, and each has one job:

| Document | Answers |
|---|---|
| `docs/spec.md` | What the rules are now. Terms, observable contracts, system-wide invariants |
| `docs/decisions/` | Why the rules are what they are, and what was considered and rejected |
| `docs/progress.md` | What is done and what is next |

If your change alters a rule, update `docs/spec.md` in the same pull request and add a decision
record. A decision record is never rewritten to say the opposite of what it said; a new record
supersedes it. The format, including the required "Human in the loop" section, is in
CONTRIBUTING.md.

## AI-assisted contributions

AI-assisted work is welcome, and a person stays accountable for every change. The decision
record or pull request shows how:

- which parts had AI help;
- what the contributor verified themselves;
- what they did not verify.

Tests must be shown to fail when the behaviour they protect is broken, and numbers must come
from runs. CONTRIBUTING.md has the reasons, which come from a failure mode specific to this
field: a wrong coordination procedure produces a plausible plan, not a crash. The
[AI Development Guide](AI-Development-Guide) explains how to set up an agent in this repository.
