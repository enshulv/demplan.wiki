# Tutorial: Repeating a run

This page is the last of the tutorial. It shows how the `run.json` of
[The run configuration](Tutorial-The-Run-Configuration) identifies your data without holding it, how
someone else turns the file back into your run, and how they find out that their copy of the data
differs from yours. It ends with what to publish and cite with a paper.

**Before this page:** [Tutorial: The run configuration](Tutorial-The-Run-Configuration).

## What you will learn

- Say what a digest is, and compute the digest of an economy and of each of its columns.
- Read `run.json` back, check the economy against it and repeat the run.
- Find the column in which someone's copy of the data differs from yours.
- List what the file does not record, and what to publish and cite with a paper.

| Section | What you do | You save |
|---|---|---|
| [What the economy digest is](#what-the-economy-digest-is) | See how a fingerprint of the data is made, and what changes it | `fingerprint.py` |
| [Reading it back and repeating the run](#reading-it-back-and-repeating-the-run) | Read the file back and repeat the run | `repeat_run.py` |
| [When the data differ](#when-the-data-differ) | Detect that someone's copy of the data differs from yours | `changed_data.py` |
| [What the file does not record](#what-the-file-does-not-record) | Note what you record yourself | |
| [What to publish with a paper](#what-to-publish-with-a-paper) | Put together what to publish | |
| [How to cite](#how-to-cite) | Cite demplan, the data and the experiments | |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). The scripts import
`my_economy.py` and `quantity_iteration.py`, and two read `run.json`, the file
[`save_configuration.py`](Tutorial-The-Run-Configuration#writing-the-configuration) wrote. All three
must be in the `my-research` folder.

## What the economy digest is

The `economy` block of `run.json` identifies your data without holding it.

A **digest**, also called a hash or a fingerprint, is a string of fixed length computed from data
by a fixed formula. demplan uses the standard formula SHA-256, whose digests are 64 hexadecimal
digits long. Two properties make a digest useful:

- The same data always give the same digest.
- Different data give a different digest. Changing one number changes the whole string, not one
  character of it.

So to check that two copies of an economy are the same, you compare two strings of 64 characters
instead of every number in them.

### Step 1: fingerprint your economy

The script below computes the digest of three economies:

1. your `economy` from `my_economy.py`;
2. a copy whose `input_coefficient` array is typed a second time, with the same five numbers;
3. a copy in which one of those numbers is changed.

As a reminder, `input_coefficient` in `my_economy.py` is `[0.1, 0.2, 0.5, 0.1, 0.8]`. Input entries
0 to 2 belong to the farm (grain, steel, labour) and entries 3 and 4 to the steelworks (steel 0.1,
labour 0.8). The changed copy gives the steelworks 0.81 hours of labour per tonne of steel instead
of 0.8.

Save this as `fingerprint.py`:

```python
import dataclasses

import numpy as np
from demplan import economy_digest
from my_economy import economy

mine = economy_digest(economy)
print("columns fingerprinted:", len(mine["columns"]))
print("whole economy:        ", mine["digest"])
print("input_coefficient:    ", mine["columns"]["input_coefficient"])

# The same five coefficients, typed a second time.
retyped = dataclasses.replace(
    economy, input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.8])
)
print()
print("retyped, whole:       ", economy_digest(retyped)["digest"])

# One coefficient changed: the steelworks' labour, 0.8 becomes 0.81.
changed = dataclasses.replace(
    economy, input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.81])
)
theirs = economy_digest(changed)
print()
print("changed, whole:       ", theirs["digest"])
print("changed, coefficients:", theirs["columns"]["input_coefficient"])
print("changed, endowment unchanged:",
      theirs["columns"]["endowment"] == mine["columns"]["endowment"])
```

```sh
python fingerprint.py
```

```text
columns fingerprinted: 16
whole economy:         551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a
input_coefficient:     f5a90c0cb861a45c25a8dadb8f4d1cd3d0ef7661164591ca3e8284ae4c7038d9

retyped, whole:        551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a

changed, whole:        0ca3985f0becbbd646b4133f4005029fecd96a4391b3b31fa4a14b87ee899d3b
changed, coefficients: d6798475f207c43e32fac46910f9a2e3b51dcea50ed0693def1fad78cfc976b6
changed, endowment unchanged: True
```

Line by line:

| Line | Its value | What happened |
|---|---|---|
| `mine = economy_digest(economy)` | a dictionary with the keys `algorithm`, `digest` and `columns` | The same block `run_configuration` wrote under `economy` in `run.json` |
| `len(mine["columns"])` | `16` | One digest per column. The economy has 13 fields that are arrays or numbers, and 3 extra bags with one key each, `name`: $`13 + 3 = 16`$ |
| `mine["digest"]` | `551ebbca…a253a` | The whole economy's digest. It is the `digest` in `run.json` |
| `mine["columns"]["input_coefficient"]` | `f5a90c0c…038d9` | The digest of the column `input_coefficient` alone |
| `retyped = dataclasses.replace(economy, input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.8]))` | a new `Economy` | A copy of `economy` whose `input_coefficient` is a new array holding the same five numbers |
| `economy_digest(retyped)["digest"]` | `551ebbca…a253a` | Same numbers, same digest: the digest depends on the numbers, not on which array holds them |
| `changed = dataclasses.replace(economy, input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.81]))` | a new `Economy` | A copy in which entry 4, the steelworks' labour, is 0.81 |
| `theirs["digest"]` | `0ca3985f…99d3b` | A different whole digest, with nothing in common with `551ebbca…` |
| `theirs["columns"]["input_coefficient"]` | `d6798475…976b6` | The changed column's digest differs from `f5a90c0c…` |
| `theirs["columns"]["endowment"] == mine["columns"]["endowment"]` | `True` | A column that did not change keeps its digest |

Reading the output:

- **Lines 1 to 3**: your economy's 16 columns, its whole digest and one column's digest. The whole
  digest is the one in `run.json`.
- **Line 5**: the retyped copy has the same whole digest. Typing the same numbers again does not
  change the fingerprint.
- **Lines 7 and 8**: one coefficient moved from 0.8 to 0.81, and both the whole digest and the
  `input_coefficient` digest changed completely.
- **Line 9**: the `endowment` column was not touched, and its digest is the same as before.

<details>
<summary>The Python in <code>fingerprint.py</code>, one piece at a time</summary>

- **`dataclasses.replace(economy, input_coefficient=...)`** makes a changed copy of `economy`, as
  in [`my_rule.py`](Tutorial-Your-Own-Evolution-Rule#step-5-the-same-rule-with-the-cross-period-report).
  demplan checks the copy as it checks any new economy.
- **`mine["columns"]["input_coefficient"]`** looks up twice: `mine["columns"]` is the dictionary
  of column digests, and `["input_coefficient"]` picks one entry out of it.
- **`print()`** with nothing inside prints an empty line.
- **`a == b`** between two strings is `True` when they hold the same characters.

</details>

### Step 2: how the digest is computed

A digest is computed for each column first, then for the whole economy.

**One column.** demplan takes four things about the column and runs SHA-256 over them:

- its name;
- its [dtype](Glossary#dtype), the kind of numbers it holds;
- its shape, the number of entries;
- its bytes: the numbers exactly as the computer stores them.

For `input_coefficient`:

```text
name       input_coefficient
dtype      <f8        64-bit floating-point numbers
shape      5          five entries
bytes      40 bytes   5 entries, 8 bytes each
                │
             SHA-256
                ▼
column digest   f5a90c0cb861a45c25a8dadb8f4d1cd3d0ef7661164591ca3e8284ae4c7038d9
```

**The whole economy.** demplan puts the 16 column digests in alphabetical order of their names,
joins them into one string of $`16 \times 64 = 1024`$ characters, and runs SHA-256 over that string:

```text
commodity_extra.name   8885941966aae4cc…
commodity_id           d88584293d2dd3e0…
consumer_extra.name    d910fa07bac90334…
…                      16 column digests in all, in alphabetical order
unit_id                1eb0427d80cfd4dc…
                │
             SHA-256 over the 1024 characters
                ▼
whole digest           551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a
```

Two things follow:

- The digest takes each number at full precision, bit for bit. Two numbers that print alike but
  differ in the last bit give different digests.
- A change in any column changes that column's digest, and so the whole digest. The whole digest
  tells you *whether* the economies differ; the column digests tell you *where*.

<details>
<summary>What exactly goes into a column's digest</summary>

The method is named `sha256-columns-v3`, the `algorithm` in `run.json`. Any change to it takes a
new name.

For a column of numbers, SHA-256 runs over a header followed by the bytes. The header is the name,
the dtype and the shape, each followed by a line break. For `input_coefficient` it is
`input_coefficient`, `<f8`, `5`. The `<` in `<f8` means the bytes are in little-endian order.
demplan converts every column to that order first, so the digest does not depend on the order in
which a computer stores the bytes of a number.

For a column of text labels, such as `commodity_extra.name`, the header carries `text` in place of
the dtype. Each label then follows as its length in bytes and its bytes in UTF-8.

`period` is a single whole number, not an array. demplan treats it as an array of one 64-bit
integer.

</details>

### Step 3: comparing two digests

`compare_economy_digests(recorded, current)` compares two digest blocks column by column:

- `recorded` is the block from a file, such as `configuration.economy`;
- `current` is `economy_digest(...)` of the economy you have now.

It returns a report:

| Field | What it says |
|---|---|
| `identical` | `True` when the whole digests match and no column differs |
| `differing_columns` | The columns whose digests differ |
| `matching_columns` | The columns whose digests match |
| `only_in_recorded`, `only_in_current` | Columns that only one of the two blocks has |
| `digest_contradicts_columns` | `True` when the whole digests and the column digests disagree with each other, which means one block was edited by hand |

It refuses, with a `ConfigurationError`, two blocks computed under different `algorithm` names.

The next two sections use it: once with the same economy, once with a changed one.

## Reading it back and repeating the run

`RunConfiguration.from_json(path)` reads the file. `compare_economy_digests(recorded, current)`
compares the recorded economy digest with the digest of the economy you have now.

The script below does what someone repeating your run would do, in five steps:

1. read `run.json`;
2. check that their economy has the recorded digest;
3. rebuild the procedure from the recorded settings;
4. run it with the recorded seed;
5. check that the seed reproduces the plan.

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

The five steps follow, each with the values its lines produce.

### Step 1: read the file back

```python
configuration = RunConfiguration.from_json("run.json")
```

`from_json` reads `run.json`, the file `save_configuration.py` wrote, and turns it back into a
`RunConfiguration`:

| Expression | Value |
|---|---|
| `configuration.seed` | `7` |
| `configuration.economy["digest"]` | `551ebbca…a253a` |
| `configuration.procedure["kind"]` | `'researcher'` |
| `configuration.periods` | `1`: the file has no `periods` key, so this takes its default, a single-period run |

### Step 2: check that the economy is the same

```python
same_data = compare_economy_digests(configuration.economy, economy_digest(economy))
print("same economy:", same_data.identical)
```

| Expression | Value | What happened |
|---|---|---|
| `configuration.economy` | the `economy` block of `run.json` | The recorded digests |
| `economy_digest(economy)` | a block whose `digest` is `551ebbca…a253a` | The digests of the economy `my_economy.py` builds today |
| `same_data` | `EconomyDigestReport(identical=True, differing_columns=[], matching_columns=[...all 16 columns...], only_in_recorded=[], only_in_current=[], digest_contradicts_columns=False)` | Every column matched |
| `same_data.identical` | `True` | Printed as the first line, `same economy: True` |

If this line says `False`, stop: the run cannot be repeated on this economy.
[When the data differ](#when-the-data-differ) shows how to find the column that moved.

### Step 3: rebuild the procedure from its settings

```python
procedure = QuantityIteration(**configuration.procedure["parameters"])
```

Read the line from the inside out:

| Expression | Value |
|---|---|
| `configuration.procedure` | `{'declared_origin': None, 'kind': 'researcher', 'parameters': {...}}` |
| `configuration.procedure["parameters"]` | `{'goods': [0, 1], 'max_rounds': 1000, 'random_start': False, 'requests': [[60.0, 5.0], [40.0, 5.0]], 'tolerance': 1e-09}` |
| `QuantityIteration(**...)` | `QuantityIteration(requests=[[60.0, 5.0], [40.0, 5.0]], goods=[0, 1], tolerance=1e-09, max_rounds=1000, random_start=False)` |

`**` hands each entry of the dictionary to `QuantityIteration` as the setting of that name:

```text
configuration.procedure["parameters"]            QuantityIteration(
  "goods":        [0, 1]                    ->      goods=[0, 1],
  "max_rounds":   1000                      ->      max_rounds=1000,
  "random_start": False                     ->      random_start=False,
  "requests":     [[60.0, 5.0], [40.0, 5.0]] ->     requests=[[60.0, 5.0], [40.0, 5.0]],
  "tolerance":    1e-09                     ->      tolerance=1e-09,
                                                 )
```

The rebuilt procedure holds lists where you typed tuples, because JSON has no tuples. That does not
change the run: `solve` turns `requests` and `goods` into numpy arrays with `np.array(...)` first,
and a list and a tuple of the same numbers give the same array. The output line of `repeat_run.py`
shows it.

### Step 4: run with the recorded seed

```python
again = run(procedure, economy, seed=configuration.seed)
print("seed:", configuration.seed, "| rounds:", again.summary.rounds)
print("output:", again.plan.output.tolist())
```

`configuration.seed` is 7, the seed in `run.json`. The run takes 14 rounds, as the first run did,
and its output is `[111.11111111111, 35.802469135771005]`. These are the second and third lines of
the output. The output equals the one `save_configuration.py` printed, digit for digit.

### Step 5: confirm the seed reproduces the plan

```python
print(check_determinism(procedure, economy, seed=configuration.seed))
```

As a reminder from [Using the seed](Tutorial-Using-The-Seed#using-the-seed),
`check_determinism` solves three times with the same seed and compares the plans bit for bit. It
prints `DeterminismReport(identical=True, differing_fields=[])`, the last line of the output:

- `identical=True`: the three plans are the same down to the last bit.
- `differing_fields=[]`: no field of the plan differed.

The import list of `repeat_run.py` runs over several lines, as in
[`compare_details.py`](Tutorial-Comparing-On-dep1ex01#step-4-look-closer), and
`configuration.procedure["parameters"]` looks up twice, as `mine["columns"]["input_coefficient"]`
did in `fingerprint.py`.

## When the data differ

Someone repeating your run loads their own copy of the data. If one number differs, the run
differs, and without a check nobody may notice.

The script below plays that other researcher. As in `fingerprint.py`, it builds a copy of your
economy in which the steelworks' labour coefficient was typed as 0.81 instead of 0.8, and compares
its digest with the one recorded in `run.json`. Save this as `changed_data.py`:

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

Line by line:

| Line | Its value | What happened |
|---|---|---|
| `configuration = RunConfiguration.from_json("run.json")` | the configuration; its `economy["digest"]` is `551ebbca…a253a` | Your recorded digests |
| `their_economy = dataclasses.replace(economy, input_coefficient=...)` | an `Economy` whose `input_coefficient` is `[0.1, 0.2, 0.5, 0.1, 0.81]` | Their copy. Yours is `[0.1, 0.2, 0.5, 0.1, 0.8]` |
| `economy_digest(their_economy)` | a block whose `digest` is `0ca3985f…99d3b` | Their digests, the same as the changed copy in `fingerprint.py` |
| `report` | `EconomyDigestReport(identical=False, differing_columns=['input_coefficient'], matching_columns=[...the other 15 columns...], only_in_recorded=[], only_in_current=[], digest_contradicts_columns=False)` | The comparison, column by column |

Reading the output:

- `same economy: False`: the whole digests differ, `551ebbca…` against `0ca3985f…`.
- `columns that differ: ['input_coefficient']`: only this column's digest differs. The other 15
  columns match, so the offsets, the commodity numbers, the endowment and the labels are the same.

You now know where to look: compare the five input coefficients of the two copies, and you find
the 0.81.

<details>
<summary>The same data on two computers: a difference in the last digit</summary>

The per-column digests also help with a subtler case: the same data loaded on two computers can
differ in the last digit of a number, and the report then tells you which column moved.

Whether such a difference matters is your call; the report only states it.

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

## Key points

- A digest is a fixed-length string computed from data: the same data always give the same digest,
  and changing one number changes the whole string.
- demplan computes a SHA-256 digest per column of the economy, then one over the 16 column digests.
  The whole digest says whether two economies differ; the column digests say where.
- `RunConfiguration.from_json` reads the file back. `compare_economy_digests` checks the economy
  you hold against the recorded one before you repeat the run.
- The library does not rebuild your procedure: whoever repeats the run needs your source file, at
  the version you ran.
- The file does not yet record the declarations you passed to the reports, your code or where the
  data came from. Record them yourself, and publish them with the configuration files.

## Exercises

1. Someone's copy of your economy has 1,200 hours of labour instead of 1,000. Which column does
   `compare_economy_digests` name? Check it with a script like `changed_data.py`.

<details>
<summary>Answer</summary>

The endowment is the only column that changed, so it is the only column named:

```python
import dataclasses

import numpy as np
from demplan import RunConfiguration, compare_economy_digests, economy_digest
from my_economy import economy

configuration = RunConfiguration.from_json("run.json")
more_labour = dataclasses.replace(economy, endowment=np.array([0.0, 0.0, 1200.0]))
report = compare_economy_digests(configuration.economy, economy_digest(more_labour))
print("same economy:", report.identical)
print("columns that differ:", report.differing_columns)
```

```text
same economy: False
columns that differ: ['endowment']
```

</details>

2. A reader has your `run.json` and your data, but not your procedure's source file. Which step of
   `repeat_run.py` can they not do?

<details>
<summary>Answer</summary>

They can read the file back and check that their economy has the recorded digest, steps 1 and 2.
They cannot rebuild the procedure, step 3: the file records the settings of `QuantityIteration`,
not its code, and the library does not import your code. Without step 3 they cannot run it with
the recorded seed or check that the seed reproduces the plan. That is why your procedure's source
code, at the version you ran, is on the list of what to publish.

</details>

## Next

[Reference index](Reference-Index).
