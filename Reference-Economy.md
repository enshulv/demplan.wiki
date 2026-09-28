# Reference: Economy

`Economy` is the one type in demplan that every procedure, loader and tool shares. This page
lists its fields, the rules the library checks when you build one, its properties and methods,
and how to change an economy from one period to the next.

Before this page: [Reference index](Reference-Index).

| Name | What it is | Section |
|---|---|---|
| `Economy(...)` | One period of an economy, built from named columns. | [Constructor](#constructor) |
| `n_commodities`, `n_units`, `n_consumers`, `n_inputs`, `n_outputs` | Table sizes. | [Properties and methods](#properties-and-methods) |
| `inputs_of(unit)` | The positions of one unit's inputs. | [Properties and methods](#properties-and-methods) |
| `validate()` | Checks every rule again. | [Validation rules](#validation-rules) |
| `Economy.from_arrays(mapping)` | Builds an economy from a dictionary. | [Properties and methods](#properties-and-methods) |
| `commodity_extra`, `unit_extra`, `consumer_extra` | Named arrays for one theory or data source. | [The `extra` bags](#the-extra-bags) |
| `SchemaError` | Raised on the first rule an economy breaks. | [Validation rules](#validation-rules) |
| `LEONTIEF`, `COBB_DOUGLAS` | The two technology labels the library's tools read. | [Constants](#constants) |

## How to use this page

The examples run in order in one Python session: the first block builds the economy the later
blocks use. Each output block below an example is what that example printed when this page was
checked. Words such as [economy](Glossary), [producing unit](Glossary) and
[endowment](Glossary) are defined in the [Glossary](Glossary).

## What an `Economy` is

An `Economy` is one period of an economy, stored as three tables of columns:

- the **commodity table**, one row per commodity;
- the **producing-unit table**, one row per producing unit (a sector, a firm, a worker
  council), with each unit's inputs and outputs;
- the **consumer table**, one row per consumer unit (a household, a consumer council).

Each table can also carry an `extra` bag: named arrays for data that belongs to one theory or
one data source, such as a commodity's class or a council's income. The library never reads an
`extra` key of an economy; loaders write them and prefabs read them.

An `Economy` holds no prices. Prices, labour values and shadow prices are results of a
mechanism, so they live on the [plan](Reference-Plan).

Import it with:

```python
import numpy as np
from demplan import COBB_DOUGLAS, LEONTIEF, Economy, SchemaError
```

## Constructor

**Signature:** `Economy(period, commodity_id, endowment, unit_id, technology_kind,
technology_scale, input_offsets, input_commodity, input_coefficient, output_offsets,
output_commodity, output_coefficient, consumer_id, commodity_extra={}, unit_extra={},
consumer_extra={})`

Builds one period of an economy and checks it. Pass every argument by name. The thirteen fields
before the `extra` bags have no default. The constructor raises `SchemaError` on the first rule
it breaks (see [Validation rules](#validation-rules)).

### Commodity table

| Field | Type | Meaning |
|---|---|---|
| `commodity_id` | int64 array, one entry per commodity | The commodity's number. It must equal the row number: 0, 1, 2 and so on. |
| `endowment` | float64 array, one entry per commodity | The quantity available this period without producing it, such as land or labour time. 0 for a commodity that is only produced. Every entry must be finite. |

### Producing-unit table

| Field | Type | Meaning |
|---|---|---|
| `unit_id` | int64 array, one entry per unit | The unit's number. It must equal the row number. |
| `technology_kind` | text, one label per unit | The name of the unit's technology. Any non-empty label is accepted. The library's own tools read two: `"leontief"` (the constant `LEONTIEF`) and `"cobb_douglas"` (the constant `COBB_DOUGLAS`). A Python list of `str` is accepted. |
| `technology_scale` | float64 array, one entry per unit | A scale coefficient. Under Cobb-Douglas it is the $`a`$ in $`Q = a\, x_1^{b_1} x_2^{b_2} \cdots`$. Every entry must be finite. |
| `input_offsets` | int64 array, one entry per unit plus one | Where each unit's inputs start and end in the two input arrays below. |
| `input_commodity` | int64 array, one entry per input entry | Which commodity each input entry is. |
| `input_coefficient` | float64 array, one entry per input entry | A number per input whose meaning the technology sets: under Leontief the quantity of that input per unit of output, under Cobb-Douglas the exponent. Every entry must be finite. |
| `output_offsets` | int64 array, one entry per unit plus one | Where each unit's outputs start and end in the two output arrays below. |
| `output_commodity` | int64 array, one entry per output entry | Which commodity each output entry is. |
| `output_coefficient` | float64 array, one entry per output entry | A number per output whose meaning the technology sets. The library's own technologies read it as output per unit of activity; 1.0 means activity is measured in units of the output. Every entry must be above zero: 0 would list an output the unit never delivers. |

### Consumer table

| Field | Type | Meaning |
|---|---|---|
| `consumer_id` | int64 array, one entry per consumer unit | The consumer unit's number. It must equal the row number. |

### Other fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `period` | integer | none | Which period this economy is. A Python `int` or a numpy integer; `True` and `False` are refused. |
| `commodity_extra` | mapping from text to array | `{}` | Named arrays with one row per commodity. |
| `unit_extra` | mapping from text to array | `{}` | Named arrays with one row per producing unit. |
| `consumer_extra` | mapping from text to array | `{}` | Named arrays with one row per consumer unit. |

## The flat input and output layout

The economy stores every unit's inputs one after another in two long arrays, `input_commodity`
and `input_coefficient`, and `input_offsets` says where each unit's part starts. Unit `i` owns
the entries from position `input_offsets[i]` up to, but not including, position
`input_offsets[i + 1]`. Outputs use the same layout with `output_offsets`, `output_commodity`
and `output_coefficient`.

This is how a unit can have any number of inputs without a table that has one column per
possible input.

The example below has six commodities (bread, cloth, a park, steel, land, labour) and four
producing units, one per produced good. Each unit has one output. Unit 0 makes bread from
steel, land and labour, so it owns input positions 0, 1 and 2; unit 1 makes cloth from steel
and labour, positions 3 and 4; and so on.

```python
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
    commodity_extra={"name": ["bread", "cloth", "park", "steel", "land", "labour"]},
)
print(economy.n_commodities, economy.n_units, economy.n_consumers)
print(economy.n_inputs, economy.n_outputs)
```

```text
6 4 2
9 4
```

> [!NOTE]
> `np.arange(6, dtype=np.int64)` makes the numbers 0 to 5 as 64-bit integers. Write
> `dtype=np.int64` every time: the economy refuses any other integer type, and some platforms
> make a different one by default.

A unit with two or more output entries is a unit with [joint products](Glossary). The data
model records no ratio between a unit's outputs and assumes none. Several tools still refuse
such units; each tool's page says so.

## Properties and methods

| Name | Returns | Meaning |
|---|---|---|
| `n_commodities` | int | Number of rows in the commodity table. |
| `n_units` | int | Number of producing units. |
| `n_consumers` | int | Number of consumer units. |
| `n_inputs` | int | Length of the flat input arrays: all input entries of all units. |
| `n_outputs` | int | Length of the flat output arrays. Equal to `n_units` when every unit has one output. |
| `inputs_of(unit)` | `slice` | The positions of one unit's inputs in the flat input arrays. |
| `validate()` | `None` | Checks every rule again. Raises `SchemaError` on the first rule broken. The constructor already calls it. |
| `from_arrays(mapping)` | `Economy` | Class method. Builds an economy from a mapping whose keys are the field names. The three `extra` bags may be left out. Raises `SchemaError` for a key that is not a field name. |

`inputs_of` gives you one unit's inputs:

```python
window = economy.inputs_of(0)
print(window)
print(economy.input_commodity[window], economy.input_coefficient[window])
```

```text
slice(0, 3, None)
[3 4 5] [0.2 0.3 0.5]
```

`from_arrays` takes a dictionary. It is the form the loaders hand over.

<details>
<summary>Example: the same economy built with <code>from_arrays</code></summary>

```python
columns = {
    "period": 0,
    "commodity_id": economy.commodity_id,
    "endowment": economy.endowment,
    "unit_id": economy.unit_id,
    "technology_kind": ["leontief"] * 4,
    "technology_scale": economy.technology_scale,
    "input_offsets": economy.input_offsets,
    "input_commodity": economy.input_commodity,
    "input_coefficient": economy.input_coefficient,
    "output_offsets": economy.output_offsets,
    "output_commodity": economy.output_commodity,
    "output_coefficient": economy.output_coefficient,
    "consumer_id": economy.consumer_id,
}
same_shape = Economy.from_arrays(columns)
print(same_shape.n_units)
```

```text
4
```

The [Equality](#equality) example below uses `same_shape`.

</details>

## The `extra` bags

`commodity_extra`, `unit_extra` and `consumer_extra` hold named arrays. The library requires no
key. The rules:

- each array has one row per row of its table: its first dimension equals `n_commodities`,
  `n_units` or `n_consumers`;
- an array may have more dimensions after the first, for example one row per consumer unit and
  one column per good;
- an array is numeric or text. A text array holds one non-empty label per row; a Python list of
  `str` is accepted and stored as a numpy text array;
- a numpy array of Python objects (dtype `object`) or of bytes is refused: store labels as a
  list of `str`;
- numeric entries must be finite.

One key is the exception to the first rule: `consumer_extra["utility_exponent_commodity"]`.

<details>
<summary>The shape of <code>utility_exponent_commodity</code></summary>

`consumer_extra["utility_exponent_commodity"]` maps the columns of the two-dimensional
`consumer_extra["utility_exponent"]` to commodities. It is a one-dimensional int64 array with one
entry per column of `utility_exponent`, each a commodity number in range. Every other array in a
bag has the row count of its table as its first dimension.

</details>

The keys the dep1ex loader writes, and what they mean to the Hahnel prefab, are on
[Reference: Loaders](Reference-Loaders) and [Reference: Hahnel prefab](Reference-Hahnel).

## Arrays are read-only

The economy keeps read-only views of the arrays you pass. Writing into one raises numpy's
`ValueError`:

```python
try:
    economy.endowment[4] = 500.0
except ValueError as error:
    print(error)
```

```text
assignment destination is read-only
```

This protects a comparison: a procedure cannot edit its input and leave the next procedure a
different economy.

> [!NOTE]
> The arrays you passed stay writeable in your own hands, so changing them after construction
> changes the economy too. Build a new economy instead, as the next section shows.

## Changing an economy between periods

`Economy` is frozen: you cannot assign to its fields. Make a changed copy with
`dataclasses.replace`, which runs every check again on the result:

```python
import dataclasses

next_year = dataclasses.replace(
    economy,
    period=economy.period + 1,
    endowment=np.array([0.0, 0.0, 0.0, 0.0, 100.0, 210.0]),
)
print(next_year.period, next_year.endowment)
print(economy.period, economy.endowment)
```

```text
1 [  0.   0.   0.   0. 100. 210.]
0 [  0.   0.   0.   0. 100. 200.]
```

The original economy is unchanged. [Reference: Running](Reference-Running) shows how
`run_periods` calls a function of yours that does this between periods.

## Equality

Two economies compare equal only when they are the same object. `==` on two economies with
identical numbers is `False`, because numpy arrays have no single true-or-false comparison.

To test whether two economies hold the same numbers, compare their content digests with
`economy_digest` and `compare_economy_digests` ([Reference: Run configuration](Reference-Run-Configuration)).

```python
print(economy == economy, economy == same_shape)
```

```text
True False
```

## Validation rules

The constructor, `validate()` and `dataclasses.replace` check nine rules in order and raise
`SchemaError` at the first one broken. `SchemaError` is a subclass of `ValueError`. Every
`SchemaError` message the economy can raise is listed on
[Reference: Errors](Reference-Errors#building-an-economy).

<details>
<summary>The nine rules, in the order they are checked</summary>

1. A text column given as a list holds only `str`, and no label ends in a NUL character.
2. Every column is a numpy array of the right type (int64, float64, or text) with one
   dimension, no label in `technology_kind` is empty, and every label can be encoded as
   UTF-8.
3. `period` is an integer.
4. Commodity table: `endowment` has one entry per commodity; `commodity_id` equals the row
   numbers; `endowment` is finite.
5. Producing-unit table: `technology_kind` and `technology_scale` have one entry per unit;
   `unit_id` equals the row numbers; `technology_scale` is finite.
6. Inputs: `input_commodity` and `input_coefficient` have the same length; `input_offsets` has
   `n_units + 1` entries, starts at 0, ends at the number of input entries and never
   decreases; every input commodity is a commodity number; every coefficient is finite.
7. Outputs: the same rules as for inputs, plus: every unit owns at least one output entry,
   every output coefficient is above zero, and no unit lists the same commodity twice among its
   outputs.
8. Consumer table: `consumer_id` equals the row numbers.
9. `extra` bags: the rules in [The `extra` bags](#the-extra-bags).

</details>

<details>
<summary>Two common first mistakes and their messages</summary>

A Python list where a numeric column is expected:

```python
try:
    dataclasses.replace(economy, endowment=[0.0, 0.0, 0.0, 0.0, 100.0, 200.0])
except SchemaError as error:
    print(error)
```

```text
endowment: expected a numpy array, got list
```

Wrap the list in `np.array(...)`. The next mistake is an offset that does not match the
number of entries:

```python
try:
    dataclasses.replace(economy, input_offsets=np.array([0, 3, 5, 7, 8], dtype=np.int64))
except SchemaError as error:
    print(error)
```

```text
input_offsets: must end at the input count 9, ends at 8
```

</details>

## Constants

| Name | Value | Meaning |
|---|---|---|
| `LEONTIEF` | `"leontief"` | Fixed input proportions: `input_coefficient` is the input per run of the unit. |
| `COBB_DOUGLAS` | `"cobb_douglas"` | Output is $`a \prod_j x_j^{b_j}`$, with $`a`$ the unit's `technology_scale`, $`x_j`$ its inputs and $`b_j`$ their `input_coefficient`. |

Next: [Reference: Plan](Reference-Plan).
