# Tutorial: The run configuration

This page writes the four things that fix a run, named on
[Reproducible results](Tutorial-Reproducible-Results#what-makes-a-run-repeatable), to a file: first
for a single period, then for several. It reads the file key by key.

**Before this page:** [Tutorial: Reproducible results](Tutorial-Reproducible-Results).

## What you will learn

- Describe a run with `run_configuration` and write it to a JSON file with `to_json`.
- Read `run.json` key by key, and say what it records of your procedure and of a library procedure.
- Say which settings the file cannot hold.
- Record a multi-period run with `periods`, `advance` and `next_procedure`.

| Section | What you do | You save |
|---|---|---|
| [Writing the configuration](#writing-the-configuration) | Write a run's settings to a file | `save_configuration.py` |
| [What is in `run.json`](#what-is-in-runjson) | Read that file key by key | |
| [Multi-period runs](#multi-period-runs) | Record a multi-period run | `save_two_years.py` |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). The scripts import
`my_economy.py` and `quantity_iteration.py`, and `save_two_years.py` reads `dep1ex01.clj.gz`. All
three must be in the `my-research` folder;
[Reproducible results](Tutorial-Reproducible-Results#before-you-begin) says where each comes from.

## Writing the configuration

`run_configuration(procedure, economy, seed, loader=None, plan=None)` describes one run. It does
not run anything.

- `loader` is your own note of where the economy came from, as a dictionary. The library does
  not read it; it stores it.
- `plan` is the plan the run returned. The configuration takes one thing from it: which fields
  the plan declares absent.

The script below runs `QuantityIteration` once with seed 7, describes that run, and writes the
description to a file called `run.json`. Save this as `save_configuration.py`:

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

The first line is the plan's output: 111.11 tonnes of grain and 35.80 tonnes of steel, the same
plan as on [An iterative procedure](Tutorial-An-Iterative-Procedure#an-iterative-procedure).
The second line says the file was written.

### `save_configuration.py`, line by line

| Line | Its value | What happened |
|---|---|---|
| `procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))` | `QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1), tolerance=1e-09, max_rounds=1000, random_start=False)` | The procedure object. The three settings you did not type take the defaults written in `quantity_iteration.py` |
| `result = run(procedure, economy, seed=7)` | a result whose `summary.rounds` is 14 and whose `plan.absent_fields` is `()` | `run` called `procedure.solve(economy, 7)`. With `random_start=False` the start is zero and the seed goes unused. `()` is an empty tuple: the plan declares no field absent |
| `configuration = run_configuration(...)` | a `RunConfiguration` | Nothing ran. It read the procedure's settings, computed the economy's digest, looked up the library version, and took `absent_fields` from the plan |
| `configuration.to_json("run.json")` | the file `run.json` | The description, written as JSON |
| `print("output:", result.plan.output.tolist())` | `[111.11111111111, 35.802469135771005]` | The first line of the output |

Before it is written, `configuration` holds these values:

| Field of `configuration` | Value |
|---|---|
| `configuration_version` | `1` |
| `library_version` | `'0.1.1'` |
| `core_version` | `'0.1.1'` |
| `seed` | `7` |
| `loader` | `{'source': 'my_economy.py', 'note': 'three commodities typed by hand'}` |
| `plan_fields_absent` | `()` |
| `periods` | `1` |
| `advance`, `next_procedure` | `None`, `None` |

`periods`, `advance` and `next_procedure` describe multi-period runs. With `periods` equal to 1,
`to_json` leaves all three out of the file.

<details>
<summary>The Python in <code>save_configuration.py</code>, one piece at a time</summary>

- **`run_configuration(procedure, economy, seed=7, ...)`** spreads its arguments over several
  lines, as the call in
  [`two_years.py`](Tutorial-The-Two-Year-Experiment#what-the-rest-of-the-script-does) does; the
  comma after the last argument is allowed too.
- **`seed=7`**, **`loader=...`**, **`plan=...`** are keyword arguments: each value is handed to the
  parameter of that name. `procedure` and `economy` are handed over by position, first and second.
- **`{"source": "my_economy.py", "note": "three commodities typed by hand"}`** is a dictionary whose
  two keys you chose yourself.
- **`configuration.to_json("run.json")`** is a method of the configuration: it writes the
  configuration to the file named in the brackets, in the current folder.

</details>

### What is in `run.json`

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

JSON looks much like Python:

- `{ ... }` is an object: named entries, like a Python dictionary. An object can hold objects:
  `economy` holds `algorithm`, `columns` and `digest`.
- `[ ... ]` is a list. A tuple you typed, such as `goods=(0, 1)`, comes out as a list, `[0, 1]`,
  because JSON has no tuples.
- `null` is Python's `None`, `false` is `False` and `true` is `True`.
- `1e-09` is $`1 \times 10^{-9}`$, that is 0.000000001.
- The keys are in alphabetical order, whatever order they were created in.

Key by key:

| Key | Value in your file | What it records |
|---|---|---|
| `configuration_version` | `1` | The layout of this file. A newer demplan that changes the layout uses a new number |
| `library_version`, `core_version` | `"0.1.1"`, `"0.1.1"` | The version of demplan's Python package and of its compiled core |
| `economy` | an object with `algorithm`, `columns` and `digest` | A **digest** of the economy: a 64-character fingerprint computed from its bytes. `digest` covers the whole economy, `columns` has one per column. Two economies with the same digest hold the same numbers and labels, bit for bit. The economy itself is not in the file |
| `economy.algorithm` | `"sha256-columns-v3"` | The name of the method that computed the digests. Only digests computed by the same method can be compared |
| `economy.columns` | 16 digests, from `commodity_extra.name` to `unit_id` | One digest per column of the economy |
| `economy.digest` | `"551ebbca…a253a"` | One digest for the whole economy |
| `loader` | `{"note": ..., "source": ...}` | Your note on where the economy came from |
| `plan_fields_absent` | `[]` | The plan fields your procedure declared absent; empty here |
| `procedure` | an object with `declared_origin`, `kind` and `parameters` | Where the procedure came from, and its settings |
| `procedure.kind` | `"researcher"` | The procedure is your code, not the library's |
| `procedure.declared_origin` | `null` | The library does not fingerprint your code |
| `procedure.parameters` | the five settings of `QuantityIteration` | One entry per dataclass field |
| `seed` | `7` | The seed |

[What the economy digest is](Tutorial-Repeating-A-Run#what-the-economy-digest-is) takes the `economy` block apart.

`procedure.parameters` holds every field of the `QuantityIteration` dataclass, the three you left at
their defaults included:

| Field | You typed | In `run.json` |
|---|---|---|
| `requests` | `((60.0, 5.0), (40.0, 5.0))` | `[[60.0, 5.0], [40.0, 5.0]]` |
| `goods` | `(0, 1)` | `[0, 1]` |
| `tolerance` | nothing; the default is `1e-9` | `1e-09` |
| `max_rounds` | nothing; the default is `1000` | `1000` |
| `random_start` | nothing; the default is `False` | `false` |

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

## Multi-period runs

For a run of [Tutorial: Several periods](Tutorial-Several-Periods), pass the same `periods`,
`advance` and `next_procedure` you passed to `run_periods`.

As a reminder, that page ran dep1ex01 for two years with three pieces from the prefab
`demplan.prefabs.hahnel`:

- `HahnelBook2021(threshold_pct=3.0)` plans year one;
- `perturb_exponents`, the evolution rule, changes the economy between the years by steps drawn at
  random from the seed it receives;
- `WarmStart` builds year two's procedure from year one's plan, starting from the prices year one
  ended at.

The script below does not run the two years. It describes them with `run_configuration`, writes
`two_years.json`, then reads that file back as plain JSON and prints four of its keys. Save this
as `save_two_years.py`:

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

### `save_two_years.py`, line by line

| Line | Its value | What happened |
|---|---|---|
| `economy = load_dep1ex("dep1ex01.clj.gz")` | an `Economy` whose `period` is 0 | The first period's economy, the one the file's `economy` block fingerprints |
| `HahnelBook2021(threshold_pct=3.0)` | `HahnelBook2021(threshold_pct=3.0, max_rounds=250, initial_price=700.0, initial_rule_state=None, record_trajectory=False, price_rule=None)` | Year one's procedure; the five settings you did not type take their defaults |
| `seed=0` | `0` | The one seed of the whole run |
| `loader={...}` | `{'function': 'load_dep1ex', 'file': 'dep1ex01.clj.gz', 'endowment': 1000.0}` | Your note: which function loaded the economy, from which file, with which endowment |
| `periods=2` | `2` | Two periods |
| `advance=perturb_exponents` | a function | The evolution rule. A function is not a dataclass, so it has no settings to record |
| `next_procedure=WarmStart()` | `WarmStart(threshold_pct=3.0, max_rounds=250, record_trajectory=False, price_rule=None)` | The slot that builds year two's procedure |
| `configuration.to_json("two_years.json")` | the file `two_years.json` | With `periods` equal to 2, the file includes `periods`, `advance` and `next_procedure` |
| `document = json.load(file)` | a dictionary with 11 keys, from `advance` to `seed` | The file read as plain JSON, without demplan |

The `for` loop then prints the four keys in turn: `periods = 2`, then each block after its name,
indented by two spaces per level.

Reading the output:

- **`procedure`** lists all six settings of `HahnelBook2021`, the five defaults included.
  `initial_price` is 700.0: year one starts every price at 700.
- **`advance`** has `"parameters": null`, because `perturb_exponents` is a function and has no
  dataclass fields.
- **`next_procedure`** lists the four settings of `WarmStart`.
- **`qualname`** is the name of the class or function: `HahnelBook2021`, `perturb_exponents`,
  `WarmStart`.
- **`source_digest`** is the same in all three blocks, because all three are defined in the same
  file, the module `demplan.prefabs.hahnel.book_2021`.

The script passes no `plan`, so the file's `plan_fields_absent` is `null`: nothing was declared.

<details>
<summary>The Python in <code>save_two_years.py</code>, one piece at a time</summary>

- **`import json`** loads Python's module for reading and writing JSON.
- **`advance=perturb_exponents`** hands over the function itself, without calling it, as
  `homogeneity.py` handed over its `rescale` functions in
  [Reading `homogeneity.py` line by line](Tutorial-Homogeneity-And-Determinism#reading-homogeneitypy-line-by-line).
- **`with open("two_years.json", encoding="utf-8") as file:`** opens the file for reading and
  calls it `file` inside the indented block. The file is closed when the block ends.
- **`json.load(file)`** reads the JSON in the file into Python: objects become dictionaries, lists
  become lists, `null` becomes `None`.
- **`json.dumps(document[key], indent=2)`** turns one value back into JSON text, indenting by two
  spaces per level.

</details>

<details>
<summary>The error when you pass <code>advance</code> to a single-period run</summary>

Passing `advance` with the default `periods=1` stops with:

```text
demplan.configuration.ConfigurationError: advance: a single-period run never calls it, since run_periods calls the evolution rule and the next-procedure slot only between two periods. Pass periods greater than 1, or leave it out.
```

</details>

## Key points

- `run_configuration` describes a run without running anything, and `to_json` writes the
  description as a JSON file. Call it once per run you report.
- The file holds the settings, the seed, the library version and a digest of the economy, not the
  economy itself.
- For your own procedure the file records every dataclass field, not the code. For a library
  procedure it adds the module, the class name and a `source_digest` of the module's source file.
- Numbers, text, lists, tuples and dictionaries are recorded by value. A numpy array is not, and a
  number that is not finite is refused.
- For a multi-period run, pass `periods`, `advance` and `next_procedure` as you passed them to
  `run_periods`. Later periods' economies are recomputed by rerunning, not recorded.

## Exercises

1. Copy `save_configuration.py` to `loose.py` and change three lines: pass `tolerance=1e-6` to
   `QuantityIteration`, write `run_loose.json` instead of `run.json`, and print `written
   run_loose.json`. Then add three lines at the end:

   ```python
   print("rounds:", result.summary.rounds)
   print("tolerance recorded:", configuration.procedure["parameters"]["tolerance"])
   print("economy digest:", configuration.economy["digest"])
   ```

   Which of these differ from the run of `save_configuration.py`?

<details>
<summary>Answer</summary>

The changed procedure line is
`procedure = QuantityIteration(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1), tolerance=1e-6)`.
The script prints:

```text
output: [111.11111111, 35.80246911100001]
written run_loose.json
rounds: 11
tolerance recorded: 1e-06
economy digest: 551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a
```

The looser tolerance stops the loop after 11 rounds instead of 14, and the output differs from
`[111.11111111111, 35.802469135771005]` from the eighth decimal on. The file records the new
tolerance, `1e-06`. The economy digest is the same `551ebbca…a253a`, because the economy did not
change. Writing to another file name leaves `run.json` as it was, for the next page.

</details>

2. In `two_years.json`, why is the `parameters` entry of `advance` `null`, while those of
   `procedure` and `next_procedure` list settings?

<details>
<summary>Answer</summary>

The file records a procedure's settings as its dataclass fields. `HahnelBook2021` and `WarmStart`
are dataclasses, so their fields are listed. `perturb_exponents` is a function: it has no
dataclass fields, so there is nothing to record, and `parameters` is `null`.

</details>

## Next

[Tutorial: Repeating a run](Tutorial-Repeating-A-Run).
