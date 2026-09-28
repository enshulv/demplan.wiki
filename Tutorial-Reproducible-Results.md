# Tutorial: Reproducible results

This page shows how to record a run so that someone else can repeat it, and what to publish and
cite with a paper.

| Section | What you do |
|---|---|
| [What makes a run repeatable](#what-makes-a-run-repeatable) | See the four things that fix a run |
| [Writing the configuration](#writing-the-configuration) | Write a run's settings to a file |
| [Reading it back and repeating the run](#reading-it-back-and-repeating-the-run) | Read the file back and repeat the run |
| [When the data differ](#when-the-data-differ) | Detect that someone's copy of the data differs from yours |
| [Multi-period runs](#multi-period-runs) | Record a multi-period run |
| [What the file does not record](#what-the-file-does-not-record) | Note what you record yourself |
| [What to publish with a paper](#what-to-publish-with-a-paper) | Put together what to publish |
| [How to cite](#how-to-cite) | Cite demplan, the data and the experiments |

**Before this page:** [Tutorial: Checking your mechanism](Tutorial-Checking-Your-Mechanism).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing#each-time-you-come-back).

The scripts import `my_economy.py` and `quantity_iteration.py`, and one reads
`dep1ex01.clj.gz`; all three must be in the `my-research` folder.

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

## Writing the configuration

`run_configuration(procedure, economy, seed, loader=None, plan=None)` describes one run. It does
not run anything.

- `loader` is your own note of where the economy came from, as a dictionary. The library does
  not read it; it stores it.
- `plan` is the plan the run returned. The configuration takes one thing from it: which fields
  the plan declares absent.

Save this as `save_configuration.py`:

```python
from demplan import run, run_configuration
from my_economy import economy
from quantity_iteration import QuantityIteration

procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))
result = run(procedure, economy, seed=7)

configuration = run_configuration(
    procedure,
    economy,
    seed=7,
    loader={"source": "my_economy.py", "note": "three commodities typed by hand"},
    plan=result.plan,
)
configuration.to_json("run.json")
print("output:", result.plan.output.tolist())
print("written run.json")
```

```sh
python save_configuration.py
```

```text
output: [111.11111111111, 35.802469135771005]
written run.json
```

The script writes `run.json` into the `my-research` folder. Open it in a text editor. It reads
as follows.

The digests are long strings of hexadecimal digits (0 to 9 and a to f), and most of them are cut
short here:

```text
{
  "configuration_version": 1,
  "core_version": "0.1.1",
  "economy": {
    "algorithm": "sha256-columns-v3",
    "columns": {
      "commodity_extra.name": "8885941966aae4cc8dcc88723c8223d99067452bee5f908e70d2120cdcb6a80f",
      "commodity_id": "d88584293d2dd3e0d2e92fd36b197159f045e4978eb9acefd9e690182333e518",
      ...
      "unit_id": "1eb0427d80cfd4dc2768c870d6ce55ebb875b897192f25f8d01f2db212088ad2"
    },
    "digest": "551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a"
  },
  "library_version": "0.1.1",
  "loader": {
    "note": "three commodities typed by hand",
    "source": "my_economy.py"
  },
  "plan_fields_absent": [],
  "procedure": {
    "declared_origin": null,
    "kind": "researcher",
    "parameters": {
      "goods": [
        0,
        1
      ],
      "max_rounds": 1000,
      "random_start": false,
      "requests": [
        [
          60.0,
          5.0
        ],
        [
          40.0,
          5.0
        ]
      ],
      "tolerance": 1e-09
    }
  },
  "seed": 7
}
```

Key by key:

| Key | What it records |
|---|---|
| `configuration_version` | The layout of this file. A newer demplan that changes the layout uses a new number |
| `library_version`, `core_version` | The version of demplan's Python package and of its compiled core |
| `economy` | A **digest** of the economy: a 64-character fingerprint computed from its bytes. `digest` covers the whole economy, `columns` has one per column. Two economies with the same digest hold the same numbers and labels, bit for bit. The economy itself is not in the file |
| `loader` | Your note on where the economy came from |
| `plan_fields_absent` | The plan fields your procedure declared absent; empty here |
| `procedure` | Where the procedure came from, and its settings |
| `seed` | The seed |

**Your procedure versus the library's.** `QuantityIteration` is your code, so `kind` is
`"researcher"` and `declared_origin` is `null`. The library records its settings, the dataclass
fields, and does not fingerprint its code.

Version control is the better record of your code: a way of keeping every version of your files
with a date and a note, either with a program such as [git](Glossary#git) or by keeping dated
copies.

For a procedure the library ships, such as `HahnelBook2021`, `kind` is `"library"`, and the block
adds the module, the class name and a digest of the module's source file (see the multi-period
example below).

<details>
<summary>Settings the file cannot hold: numpy arrays and numbers that are not finite</summary>

Numbers, text, `True`/`False`, lists, tuples and dictionaries with text keys are recorded by
value.

A numpy array is not: it is recorded as a block that says nothing was declared, because an array
can be of any size. That is why `QuantityIteration` takes tuples.

A number that is not finite (`inf`, `nan`) cannot go into JSON at all, and `run_configuration`
refuses it with a `ConfigurationError` naming the setting.

</details>

Call `run_configuration` once per run you report, not once per run of a parameter scan.

<details>
<summary>Why <code>run</code> does not write the configuration for you</summary>

Writing the file computes a digest of the whole economy, which takes time on a large one: 0.064
seconds on dep1ex01. `run` therefore does not do it for you.

</details>

## Reading it back and repeating the run

`RunConfiguration.from_json(path)` reads the file. `compare_economy_digests(recorded, current)`
compares the recorded economy digest with the digest of the economy you have now.

Save this as `repeat_run.py`:

```python
from demplan import (
    RunConfiguration,
    check_determinism,
    compare_economy_digests,
    economy_digest,
    run,
)
from my_economy import economy
from quantity_iteration import QuantityIteration

configuration = RunConfiguration.from_json("run.json")

same_data = compare_economy_digests(configuration.economy, economy_digest(economy))
print("same economy:", same_data.identical)

procedure = QuantityIteration(**configuration.procedure["parameters"])
again = run(procedure, economy, seed=configuration.seed)
print("seed:", configuration.seed, "| rounds:", again.summary.rounds)
print("output:", again.plan.output.tolist())
print(check_determinism(procedure, economy, seed=configuration.seed))
```

```sh
python repeat_run.py
```

```text
same economy: True
seed: 7 | rounds: 14
output: [111.11111111111, 35.802469135771005]
DeterminismReport(identical=True, differing_fields=[])
```

The output matches the first run digit for digit.

The library does not rebuild your procedure for you, because it does not import your code.
Whoever repeats the run needs your procedure's source file, the version you ran.

<details>
<summary>The Python: how <code>**</code> rebuilds the procedure from the file</summary>

`QuantityIteration(**configuration.procedure["parameters"])` builds the procedure from the
recorded settings: `**` hands each key of the dictionary to the dataclass as the field of that
name.

</details>

## When the data differ

Someone repeating your run loads their own copy of the data. If one number differs, the run
differs, and without a check nobody may notice.

Save this as `changed_data.py`:

```python
import dataclasses

import numpy as np
from demplan import RunConfiguration, compare_economy_digests, economy_digest
from my_economy import economy

configuration = RunConfiguration.from_json("run.json")

# Someone else's copy of the data, where one coefficient was typed differently.
their_economy = dataclasses.replace(
    economy, input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.81])
)
report = compare_economy_digests(configuration.economy, economy_digest(their_economy))
print("same economy:", report.identical)
print("columns that differ:", report.differing_columns)
```

```sh
python changed_data.py
```

```text
same economy: False
columns that differ: ['input_coefficient']
```

The per-column digests are what name the column.

<details>
<summary>The same data on two computers: a difference in the last digit</summary>

The per-column digests also help with a subtler case: the same data loaded on two computers can
differ in the last digit of a number, and the report then tells you which column moved.

Whether such a difference matters is your call; the report only states it.

</details>

## Multi-period runs

For a run of [Tutorial: Several periods](Tutorial-Several-Periods), pass the same `periods`,
`advance` and `next_procedure` you passed to `run_periods`.

Save this as `save_two_years.py`:

```python
import json

from demplan import load_dep1ex, run_configuration
from demplan.prefabs.hahnel import HahnelBook2021, WarmStart, perturb_exponents

economy = load_dep1ex("dep1ex01.clj.gz")
configuration = run_configuration(
    HahnelBook2021(threshold_pct=3.0),
    economy,
    seed=0,
    loader={"function": "load_dep1ex", "file": "dep1ex01.clj.gz", "endowment": 1000.0},
    periods=2,
    advance=perturb_exponents,
    next_procedure=WarmStart(),
)
configuration.to_json("two_years.json")

with open("two_years.json", encoding="utf-8") as file:
    document = json.load(file)
for key in ("periods", "procedure", "advance", "next_procedure"):
    print(key, "=", json.dumps(document[key], indent=2))
```

```sh
python save_two_years.py
```

```text
periods = 2
procedure = {
  "kind": "library",
  "module": "demplan.prefabs.hahnel.book_2021",
  "parameters": {
    "initial_price": 700.0,
    "initial_rule_state": null,
    "max_rounds": 250,
    "price_rule": null,
    "record_trajectory": false,
    "threshold_pct": 3.0
  },
  "qualname": "HahnelBook2021",
  "source_digest": "bee909e965b2bc3d61f1a819fed1fdb18aab675c5329f23586712c50e19d0c81"
}
advance = {
  "kind": "library",
  "module": "demplan.prefabs.hahnel.book_2021",
  "parameters": null,
  "qualname": "perturb_exponents",
  "source_digest": "bee909e965b2bc3d61f1a819fed1fdb18aab675c5329f23586712c50e19d0c81"
}
next_procedure = {
  "kind": "library",
  "module": "demplan.prefabs.hahnel.book_2021",
  "parameters": {
    "max_rounds": 250,
    "price_rule": null,
    "record_trajectory": false,
    "threshold_pct": 3.0
  },
  "qualname": "WarmStart",
  "source_digest": "bee909e965b2bc3d61f1a819fed1fdb18aab675c5329f23586712c50e19d0c81"
}
```

All three come from the library, so each block names its module and carries a `source_digest`,
a fingerprint of that module's source file.

Your `source_digest` will differ if your copy of demplan is a different version. It also changes
when a comment in the module changes, so a different digest means "a different file", not
necessarily "different behaviour".

The file records the first period's economy and everything needed to rerun the trajectory from
it. It does not record later periods' economies or a warm start's prices: those are recomputed
by rerunning.

`periods`, `advance` and `next_procedure` belong to multi-period runs only.

<details>
<summary>The error when you pass <code>advance</code> to a single-period run</summary>

Passing `advance` with the default `periods=1` stops with:

```text
demplan.configuration.ConfigurationError: advance: a single-period run never calls it, since run_periods calls the evolution rule and the next-procedure slot only between two periods. Pass periods greater than 1, or leave it out.
```

</details>

## What the file does not record

Record these yourself, next to the file, until the library does:

- **The declarations you passed to the reports**: `bads=`, `price=`, `resources=` and
  `constraints=`. The configuration file does not hold them yet.
- **Your procedure's code.** Name the file and its version: a git commit, or a dated copy.
- **Where your data came from.** The `loader` note is free text; write the file name, the source
  and the date you downloaded it.

## What to publish with a paper

| Item | Why |
|---|---|
| The configuration file of every run you report | Settings, seed, library version and the economy's digest in one place |
| Your procedure's source code, at the version you ran | The configuration records your settings, not your code |
| Your evolution rule's source code, if you wrote one | Same reason; a different rule sends a trajectory elsewhere |
| The declarations: `bads`, `price`, `resources`, `constraints`, and your objective for any reference solution | The file does not hold them yet |
| Where the data came from, with the version and download date | Anyone repeating the run needs the same economy; the digest proves they have it |
| The `check_determinism` result | Shows that the seed reproduces the plan |
| Your thresholds | The library states numbers; which gap counts as small is yours |
| The raw plans, if the journal or a repository accepts data files | Any measure you argue about can then be recomputed from them |

## How to cite

The entry for demplan comes first. The entries for the data and the experiments your work may use
are in the second block below.

**demplan.** Every release is archived on Zenodo with its own DOI. Cite the version you used;
`library_version` in your configuration file has it. For version 0.1.1:

> Mark, E. (2026). *demplan: shared research infrastructure for democratic economic planning* (Version 0.1.1) [Computer software]. Zenodo. <https://doi.org/10.5281/zenodo.23010111>

<details>
<summary>Which DOI to use, and where the citation details are kept</summary>

The DOI [10.5281/zenodo.23010110](https://doi.org/10.5281/zenodo.23010110) stands for all
versions and resolves to the latest, and the Zenodo page lists each version's DOI.

The file `CITATION.cff` in the repository holds the details, and GitHub shows a "Cite this
repository" button for it.

</details>

<details>
<summary>Citations for the dep1ex data, the Hahnel experiments and the WIOD 2016 release</summary>

**The dep1ex data.** Szczepanczyk, M. Participatory planning experiment data (`dep1ex01` to `dep1ex40`). <https://www.szcz.org/depexperiments/>

**The Hahnel experiments**, if your work uses `HahnelBook2021` or compares with the published results: Hahnel, R. (2021). *Democratic Economic Planning.* Routledge; and the pseudocode paper, Szczepanczyk, M. (2023). Pseudocode and algorithms for computer simulations of democratically planned economies. *Journal of Information Economics* 1(3), 15, 43–54. <https://doi.org/10.58567/jie01030004>. The [README](https://github.com/enshulv/demplan#references) lists the full references, including the 2020 slides of Hahnel, Szczepanczyk and Weisdorf.

**The WIOD 2016 release.** The release asks users to cite Timmer, M. P., Dietzenbacher, E., Los, B., Stehrer, R. and de Vries, G. J. (2015). An Illustrated User Guide to the World Input–Output Database: the Case of Global Automotive Production. *Review of International Economics* 23: 575–605. The data are licensed CC BY 4.0, which requires that you credit them; give the dataset identifier `doi:10.34894/PJ2M1C` as well.

</details>

## Next

[Reference index](Reference-Index).
