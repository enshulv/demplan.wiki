# Reference: Run configuration

This page describes the run configuration document: a JSON file that records the settings of
one run so that someone else can repeat it. The file holds the economy's content digest, the
seed, the procedure and its parameters, and the library version.

Before this page: [Reference: Hahnel prefab](Reference-Hahnel).

| Name | What it is |
|---|---|
| [`run_configuration`](#run_configuration) | Describes one run as a `RunConfiguration`, without running it |
| [`RunConfiguration`](#runconfiguration) | The document, with `to_json` and `from_json` |
| [Every key of the document](#every-key-of-the-document) | What each key of the file holds |
| [Origin blocks](#origin-blocks) | How a procedure, an evolution rule and a `next_procedure` are recorded |
| [`economy_digest`](#economy_digest) | The content digest of one economy |
| [`compare_economy_digests`](#compare_economy_digests) | Compares a recorded digest with the economy you have |
| [Errors when reading a document](#errors-when-reading-a-document) | What `from_json` says about a key it does not know |

## How to use this page

The examples run in order in one Python session and write one file, `run.json`, into the
folder you run Python in. The first block rebuilds the six-commodity economy from
[Reference: Economy](Reference-Economy) and defines a small procedure of the researcher's
own, written as a dataclass so that its parameters can be recorded.

```python
import dataclasses
import json

import numpy as np
from demplan import (
    LEONTIEF, ConfigurationError, Economy, Plan, RunConfiguration, compare_economy_digests,
    economy_digest, run, run_configuration,
)
from demplan.prefabs import HahnelBook2021

economy = Economy(
    period=0,
    commodity_id=np.arange(6, dtype=np.int64),
    endowment=np.array([0.0, 0.0, 0.0, 0.0, 100.0, 200.0]),
    unit_id=np.arange(4, dtype=np.int64),
    technology_kind=[LEONTIEF, LEONTIEF, LEONTIEF, LEONTIEF],
    technology_scale=np.ones(4),
    input_offsets=np.array([0, 3, 5, 7, 9], dtype=np.int64),
    input_commodity=np.array([3, 4, 5, 3, 5, 4, 5, 4, 5], dtype=np.int64),
    input_coefficient=np.array([0.2, 0.3, 0.5, 0.1, 0.6, 0.4, 0.3, 0.1, 0.4]),
    output_offsets=np.array([0, 1, 2, 3, 4], dtype=np.int64),
    output_commodity=np.array([0, 1, 2, 3], dtype=np.int64),
    output_coefficient=np.ones(4),
    consumer_id=np.arange(2, dtype=np.int64),
)


@dataclasses.dataclass(frozen=True)
class FixedShares:
    """Produce each good in proportion to one number per unit; no consumption block."""

    scale: float = 10.0
    shares: tuple = (5.0, 3.0, 1.0, 1.3)

    def solve(self, economy, seed):
        output = self.scale * np.array(self.shares)
        owner = np.repeat(np.arange(economy.n_units), np.diff(economy.input_offsets))
        return Plan(output=output, input_use=economy.input_coefficient * output[owner],
                    consumption=None, consumption_commodity=None, shared_use=None)


procedure = FixedShares()
result = run(procedure, economy, seed=7)
```

## Settings, not results

The document is an input: whoever wants to repeat a run feeds the file back. It holds no
plan, no round count and no difference report.

`run` does not write one for you; call `run_configuration` once per setting you report. Writing
one costs a SHA-256 hash of the whole economy: about 0.2 seconds for dep1ex01 on the computer
this page was checked on.

## `run_configuration`

**Signature:** `run_configuration(procedure, economy, seed, loader=None, plan=None, *,
periods=1, advance=None, next_procedure=None) -> RunConfiguration`

Describes one run. It never runs the procedure. `periods`, `advance` and `next_procedure` must
be passed by name.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `procedure` | object with `solve` | none | The procedure, described as an origin block (see [Origin blocks](#origin-blocks)). |
| `economy` | `Economy` | none | The economy, recorded by its content digest. For a run over several periods, the first period's economy. |
| `seed` | int | none | From $`0`$ to $`2^{64} - 1`$. |
| `loader` | mapping or `None` | `None` | Your own statement of where the economy came from, such as `{"file": "dep1ex01.clj.gz"}`. Must be JSON-serialisable. `None` records that you stated nothing. |
| `plan` | a plan or `None` | `None` | Only its `absent_fields` is read, to record which physical fields the mechanism does not fill. |
| `periods` | int | 1 | The `periods` given to `run_periods`, at least 1. |
| `advance` | function or `None` | `None` | The evolution rule given to `run_periods`. Refused when `periods` is 1. |
| `next_procedure` | function or `None` | `None` | The `next_procedure` given to `run_periods`. Refused when `periods` is 1. |

**Returns** a `RunConfiguration`. **Raises** `ConfigurationError` (a subclass of `ValueError`)
when an argument cannot be recorded. The messages are on
[Reference: Errors](Reference-Errors#recording-a-run).

<details>
<summary>When <code>run_configuration</code> raises <code>ConfigurationError</code></summary>

- the seed or `periods` is out of range;
- `advance` or `next_procedure` is given to a single-period run;
- `loader` is not a JSON-serialisable mapping;
- `plan` has no usable `absent_fields`;
- a parameter holds `NaN` or infinity;
- an economy column cannot be digested.

</details>

```python
configuration = run_configuration(procedure, economy, seed=7,
                                  loader={"built_by_hand": True}, plan=result.plan)
configuration.to_json("run.json")
with open("run.json", encoding="utf-8") as file:
    print(file.read())
```

<details>
<summary>Output: the document <code>run.json</code> in full</summary>

```text
{
  "configuration_version": 1,
  "core_version": "0.1.1",
  "economy": {
    "algorithm": "sha256-columns-v3",
    "columns": {
      "commodity_id": "b2333b2bc616ad3df33a953cfe889e667f94088d895282d4dc9fd4774574725e",
      "consumer_id": "4c92fb4058988e55152acc00477acd7232ede997f81529613c8d0c76e1e5d9b4",
      "endowment": "ea327e1f621eea6a431ba6767bf4d79a312f202a7ca8e9d4aa6f9797a89faf2e",
      "input_coefficient": "b0f18cdf466face66b74a5118583356a2e43bac6d8f46ea635230ef7b2ce0261",
      "input_commodity": "0c214e7058927d6aa8f2d5fadf4eaa8d7544e8f6e3811b4f56cd4305465739fb",
      "input_offsets": "65922e4ac71ac79b1430da16e5bc19baae4fd2af4ba4da15e159f927a4919ed6",
      "output_coefficient": "ca12b1f10db0eece22b446594725c01b7ccdfac95c33dc73a2947fc244b60511",
      "output_commodity": "9558df1ba80c1416a20cdc62fdbf3300dc2f4f7c6fcab3ac159f86f1733e1881",
      "output_offsets": "f45a1830505e3a0319a7aa0f7e6e21528b14037f788549094533011e6dfb17f3",
      "period": "8113d5816eadf76f26daf54aa71f51fb07b8f9cbf01405b462591049c0c68840",
      "technology_kind": "c2e305d8eca5124f976e70ec9a20f6017e591b4df5f3a3f212d52b33a3cae7bd",
      "technology_scale": "f32d21314f23317979abc9ec723ff70f9950ce8cd78ec51503f55bf5c9789f89",
      "unit_id": "dfdade2629920bc567cb8b17c853f27f53e625a4d717fc3ee1b551095f0cee00"
    },
    "digest": "4920f6b7f5801094628c598ab1427a426f5bd06ef67b3a5d96de116d964a552e"
  },
  "library_version": "0.1.1",
  "loader": {
    "built_by_hand": true
  },
  "plan_fields_absent": [
    "consumption",
    "consumption_commodity",
    "shared_use"
  ],
  "procedure": {
    "declared_origin": null,
    "kind": "researcher",
    "parameters": {
      "scale": 10.0,
      "shares": [
        5.0,
        3.0,
        1.0,
        1.3
      ]
    }
  },
  "seed": 7
}
```

</details>

## `RunConfiguration`

A frozen dataclass whose fields are the keys of the file. Every field has a default, so a
file written by an older library, which lacks newer keys, still loads.

| Method | Meaning |
|---|---|
| `to_json(path)` | Writes the document as UTF-8 JSON. `NaN` and infinity are refused. |
| `RunConfiguration.from_json(path)` | Reads a document back. A key the document lacks takes its default; a key this library does not know raises `ConfigurationError`. |

<details>
<summary>The file layout <code>to_json</code> writes, and what <code>from_json</code> refuses</summary>

`to_json`:

- writes keys sorted, indented by two spaces, with `\n` line endings on every platform;
- prepares the whole document before the file is opened, so a failure leaves no half-written
  file;
- leaves out `periods`, `advance` and `next_procedure` in a single-period document.

`from_json` raises `ConfigurationError` for a key this library does not know, and for a
`configuration_version` above the one this library writes.

</details>

```python
loaded = RunConfiguration.from_json("run.json")
print(loaded.seed, loaded.procedure["kind"], loaded.plan_fields_absent)
print(loaded == configuration)
```

```text
7 researcher ('consumption', 'consumption_commodity', 'shared_use')
True
```

## Every key of the document

| Key | Type | Written | Meaning |
|---|---|---|---|
| `configuration_version` | int | always | Layout version of the document. This library writes and reads 1. |
| `library_version` | text | always | The installed demplan version, or `"unknown"` when demplan runs from a source folder without being installed. |
| `core_version` | text | always | The version of the Rust core (`demplan.core_version()`). |
| `seed` | int | always | The run's seed. |
| `economy` | object | always | The economy's content digest: `algorithm`, `digest` and `columns` (see [Economy digest](#economy-digest)). |
| `procedure` | object | always | The procedure's origin block. |
| `loader` | object or `null` | always | What you passed as `loader`; `null` when nothing. |
| `plan_fields_absent` | list of text or `null` | always | The plan's `absent_fields`; `null` when no plan was passed. The names are not checked against `Plan`. |
| `periods` | int | only when more than 1 | Number of periods. A document without it is a single-period run. |
| `advance` | object or `null` | only when `periods` is more than 1 | The evolution rule's origin block; `null` when the run had none. |
| `next_procedure` | object or `null` | only when `periods` is more than 1 | The `next_procedure` origin block; `null` when the run had none. |

### Origin blocks

A procedure, an evolution rule and a `next_procedure` are recorded as origin blocks. The block
has one of two forms, decided by where the object's class or function is defined.

**Defined in the library** (its module name starts with `demplan.`):

| Key | Meaning |
|---|---|
| `kind` | `"library"` |
| `module` | The module that defines it, such as `"demplan.prefabs.hahnel.book_2021"`. |
| `qualname` | Its class or function name. |
| `source_digest` | SHA-256 of that module's source file, with line endings read as `\n`. It covers the whole file, so it changes when a comment changes, not only when behaviour does. |
| `parameters` | Its parameters (see below), or `null`. |

**Defined anywhere else** (your code):

| Key | Meaning |
|---|---|
| `kind` | `"researcher"` |
| `declared_origin` | Always `null`. The library does not hash your code; your version control is the record of it. |
| `parameters` | Its parameters, or `null`. |

**Parameters** are recorded when the object is a dataclass instance: one entry per field. A
non-dataclass procedure gets `"parameters": null`.

<details>
<summary>How each kind of field value is written</summary>

- Numbers, text, `true`/`false` and `null` are written as they are.
- numpy scalars are written as the Python number they hold.
- Lists and tuples become JSON lists; mappings with text keys become JSON objects.
- Anything else is written as an origin block of its own, whose `parameters` is `null` unless
  it is a dataclass: a function, an object, a numpy array, an `Enum`, a `datetime`, a `set`, a
  mapping with non-text keys.
- A numpy array is never written by value.

</details>

```python
library_block = run_configuration(HahnelBook2021(threshold_pct=3.0), economy, seed=0).procedure
print(json.dumps({key: value for key, value in library_block.items() if key != "source_digest"},
                 indent=2))
```

```text
{
  "kind": "library",
  "module": "demplan.prefabs.hahnel.book_2021",
  "qualname": "HahnelBook2021",
  "parameters": {
    "threshold_pct": 3.0,
    "max_rounds": 250,
    "initial_price": 700.0,
    "initial_rule_state": null,
    "record_trajectory": false,
    "price_rule": null
  }
}
```

`price_rule` is `null` here; a rule you pass is recorded as its own origin block.

## Economy digest

The content digest records an economy byte for byte at full precision.

### `economy_digest`

**Signature:** `economy_digest(economy) -> dict`

The content digest of one economy: the `economy` block of a document. It has three keys:

| Key | Meaning |
|---|---|
| `algorithm` | The name of the method, `"sha256-columns-v3"`. Any change to the method takes a new name. |
| `digest` | SHA-256 over the column digests joined in name order. |
| `columns` | One SHA-256 per column. Every field of the economy is a column, and every key of an `extra` bag is a column named `<bag>.<key>`, such as `commodity_extra.name`. |

> [!NOTE]
> A matching digest proves that the arrays are identical and nothing else: not the library
> version, numpy, the platform or the solver.

<details>
<summary>What full precision costs, and which columns are refused</summary>

The same economy loaded on two platforms can differ in the last digit of a number and report
as a different economy. The per-column digests say which column moved.

A column whose bytes are not its values (a numpy array of Python objects, or one with named
fields) is refused with `ConfigurationError`.

</details>

### `compare_economy_digests`

**Signature:** `compare_economy_digests(recorded, current) -> EconomyDigestReport`

Compares two digest blocks: `recorded` from a document, `current` from the economy you have.
It returns a report rather than raising, because whether a difference matters is your call.

| `EconomyDigestReport` field | Meaning |
|---|---|
| `identical` | True when the whole digests match and no column differs. |
| `differing_columns` | Columns both blocks carry under different digests, in name order. |
| `matching_columns` | Columns both carry under the same digest. |
| `only_in_recorded` | Columns only the recorded block carries. |
| `only_in_current` | Columns only the current block carries. |
| `digest_contradicts_columns` | True when the whole digests and the columns disagree with each other, which means one block was edited by hand. |

**Raises** `ConfigurationError` when either argument is not a digest block, or when the two
were taken under different algorithms and so cannot be compared.

```python
recorded = loaded.economy
print(compare_economy_digests(recorded, economy_digest(economy)).identical)
more_labour = dataclasses.replace(economy, endowment=np.array([0.0, 0.0, 0.0, 0.0, 100.0, 200.000001]))
report = compare_economy_digests(recorded, economy_digest(more_labour))
print(report.identical, report.differing_columns, report.digest_contradicts_columns)
```

```text
True
False ['endowment'] False
```

## Errors when reading a document

`from_json` refuses a key it does not know and suggests upgrading, because a newer library is
the usual cause. If you added the key by hand, remove it.

```python
with open("run.json", encoding="utf-8") as file:
    document = json.load(file)
document["tolerance"] = 0.01
with open("edited.json", "w", encoding="utf-8") as file:
    json.dump(document, file)
try:
    RunConfiguration.from_json("edited.json")
except ConfigurationError as error:
    print(error)
```

```text
'tolerance': this version of demplan has no such setting and never had one, so the document was written by a newer library than 0.1.1. Upgrade demplan to read it.
```

Next: [Reference: Errors](Reference-Errors).
