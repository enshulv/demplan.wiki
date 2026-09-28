# Tutorial: Building your own economy

This page shows how to describe an economy of your own to demplan. Each step saves one script in
the `my-research` folder:

| Section | What you do | You save |
|---|---|---|
| [Typing it in](#typing-it-in) | Type a three-commodity economy by hand and print it | `my_economy.py`, `check_economy.py` |
| [Labels in `extra`](#labels-in-extra) | Attach names to its rows | |
| [Reading it from a spreadsheet](#reading-it-from-a-spreadsheet) | Read the same economy from CSV files | four CSV files, `economy_from_csv.py` |
| [A unit with two outputs](#a-unit-with-two-outputs) | Give a producing unit two outputs | `joint_products.py` |
| [Next year's economy](#next-years-economy) | Derive next year's economy from this year's | `next_year.py` |
| [Validation errors and their fixes](#validation-errors-and-their-fixes) | Read an error message and fix the field it names | `broken_economy.py` |

**Before this page:** [Tutorial: Real input-output data](Tutorial-Real-Input-Output-Data).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing#each-time-you-come-back).

- Save each script below in the `my-research` folder and run it with `python <name>.py`.
- Keep the file `my_economy.py`. The next three pages reuse the economy you build here.

## The economy on paper

The example economy has three commodities, two producing units and two consumer units:

| Commodity | Number | Endowment |
|---|---|---|
| grain | 0 | 0 |
| steel | 1 | 0 |
| labour | 2 | 1000 |

The [endowment](Glossary#endowment) is what is available this period without being produced.
Here only labour has one: 1,000 hours, say. Grain and steel have to be produced.

| Producing unit | Number | Makes | Uses, per unit of its output |
|---|---|---|---|
| farm | 0 | grain | 0.1 grain, 0.2 steel, 0.5 labour |
| steelworks | 1 | steel | 0.1 steel, 0.8 labour |

Both units have [Leontief technology](Glossary#leontief-technology): fixed input coefficients, no
substitution between inputs. A unit uses each input in proportion to its output:

```math
\text{input used} = \text{input coefficient} \times \text{output}
```

A farm that makes 100 tonnes of grain uses 10 tonnes of grain, 20 of steel and 50 hours of labour.

The two consumer units are called north and south. This economy says nothing about what they
want: that is a question for the procedure you write on the next page.

## Typing it in

An `Economy` holds its data as **columns**: one numpy [array](Glossary#array) per field, one entry
per row of a table. [numpy](Glossary#numpy) is the Python package for arrays of numbers; demplan
installs it.

The table below maps the paper version onto the fields. [Reference: Economy](Reference-Economy)
describes every field in full.

| Field | Holds | Here |
|---|---|---|
| `period` | Which period this is | 0 |
| `commodity_id` | 0, 1, 2, … : the row number of each commodity | `[0, 1, 2]` |
| `endowment` | One number per commodity | `[0, 0, 1000]` |
| `unit_id` | 0, 1, … : the row number of each producing unit | `[0, 1]` |
| `technology_kind` | One text label per unit, naming its technology | `["leontief", "leontief"]` |
| `technology_scale` | One number per unit; Leontief does not read it | `[1, 1]` |
| `input_commodity`, `input_coefficient` | Every input of every unit, one after the other | see below |
| `input_offsets` | Where each unit's inputs start and end in those two arrays | see below |
| `output_commodity`, `output_coefficient`, `output_offsets` | The same for outputs | see below |
| `consumer_id` | 0, 1, … : the row number of each consumer unit | `[0, 1]` |

**The flat input arrays.** Units have different numbers of inputs. demplan therefore lists all
inputs of all units in one long array, unit after unit, and records where each unit's part starts:

| Position | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| `input_commodity` | 0 (grain) | 1 (steel) | 2 (labour) | 1 (steel) | 2 (labour) |
| `input_coefficient` | 0.1 | 0.2 | 0.5 | 0.1 | 0.8 |
| belongs to | farm | farm | farm | steelworks | steelworks |

`input_offsets` is `[0, 3, 5]`: the farm owns positions 0 up to 3, not including 3; the steelworks
owns 3 up to 5. An offsets array always:

- starts at 0;
- has one more entry than there are units;
- ends at the number of inputs.

Outputs are stored the same way. With one output per unit, `output_offsets` is `[0, 1, 2]`.

Save this as `my_economy.py`:

```python
import numpy as np
from demplan import LEONTIEF, Economy

economy = Economy(
    period=0,
    # Commodities: 0 grain, 1 steel, 2 labour.
    commodity_id=np.array([0, 1, 2], dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0]),
    # Producing units: 0 the farm, 1 the steelworks.
    unit_id=np.array([0, 1], dtype=np.int64),
    technology_kind=[LEONTIEF, LEONTIEF],
    technology_scale=np.array([1.0, 1.0]),
    # The farm's inputs are entries 0 to 2, the steelworks' are entries 3 and 4.
    input_offsets=np.array([0, 3, 5], dtype=np.int64),
    input_commodity=np.array([0, 1, 2, 1, 2], dtype=np.int64),
    input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.8]),
    # Each unit has one output entry: the farm makes grain, the steelworks steel.
    output_offsets=np.array([0, 1, 2], dtype=np.int64),
    output_commodity=np.array([0, 1], dtype=np.int64),
    output_coefficient=np.array([1.0, 1.0]),
    # Consumer units: 0 north, 1 south.
    consumer_id=np.array([0, 1], dtype=np.int64),
    # Labels for people to read. The library reads none of them.
    commodity_extra={"name": ["grain", "steel", "labour"]},
    unit_extra={"name": ["farm", "steelworks"]},
    consumer_extra={"name": ["north", "south"]},
)
```

Three rules that trip people up:

- **Whole numbers need `dtype=np.int64`.** The [dtype](Glossary#dtype) is the kind of number an
  array holds. Row numbers, offsets and commodity numbers are 64-bit integers. Writing the `dtype`
  every time makes that hold on every computer.
- **Other numbers need a decimal point.** `np.array([0.0, 0.0, 1000.0])` is a float array;
  `np.array([0, 0, 1000])` is an integer array and is refused.
- **Lines starting with `#` are comments.** Python ignores them.

This file only builds the economy. `Economy(...)` checks every rule as it builds it, so if the file
runs without an error, the economy is valid.

Save this second script as `check_economy.py`:

```python
from my_economy import economy

names = economy.commodity_extra["name"].tolist()
print("commodities:", economy.n_commodities, names)
print("producing units:", economy.n_units, economy.unit_extra["name"].tolist())
print("consumer units:", economy.n_consumers, economy.consumer_extra["name"].tolist())

for unit in range(economy.n_units):
    window = economy.inputs_of(unit)
    inputs = [names[c] for c in economy.input_commodity[window]]
    amounts = economy.input_coefficient[window].tolist()
    print(economy.unit_extra["name"][unit], "uses", dict(zip(inputs, amounts)))
```

```sh
python check_economy.py
```

```text
commodities: 3 ['grain', 'steel', 'labour']
producing units: 2 ['farm', 'steelworks']
consumer units: 2 ['north', 'south']
farm uses {'grain': 0.1, 'steel': 0.2, 'labour': 0.5}
steelworks uses {'steel': 0.1, 'labour': 0.8}
```

`from my_economy import economy` ([import](Glossary#import)) runs `my_economy.py` and takes the
`economy` it built. This works because both files are in the same folder.

`economy.inputs_of(unit)` returns the part of the flat input arrays that belongs to one unit.

## Labels in `extra`

`commodity_extra`, `unit_extra` and `consumer_extra` are the [extra bags](Glossary#extra-bag):
named arrays, one entry per row of their table, for anything the fixed columns have no place for.

Here they hold names. They can also hold numbers: a region per unit, an emission factor per
commodity, a utility exponent per consumer unit.

The library reads no key of these bags. A prefab or your own procedure reads the keys it knows.

<details>
<summary>Why the library reads no key: keeping theory out of the data model</summary>

That keeps theory out of the data model. Whether a commodity is a public good, or which units form
a sector, is a statement of some theory. So it lives in a bag under a name the theory's code owns.

</details>

A text column may be a Python list of strings, as above; demplan stores it as a numpy text array.
That is why `check_economy.py` calls `.tolist()` before printing.

## Reading it from a spreadsheet

For more than a handful of rows, keep the data in a spreadsheet and save it as CSV files
("comma-separated values"). Each table gets its own file. In Excel, choose **File → Save As** and
the file type CSV UTF-8.

Create these four files in the `my-research` folder, with exactly this content. You can type them
in a text editor or in a spreadsheet.

`commodities.csv`:

```text
name,endowment
grain,0
steel,0
labour,1000
```

`units.csv`:

```text
name,output,technology
farm,grain,leontief
steelworks,steel,leontief
```

`inputs.csv`, one row per input of a unit:

```text
unit,commodity,coefficient
farm,grain,0.1
farm,steel,0.2
farm,labour,0.5
steelworks,steel,0.1
steelworks,labour,0.8
```

`consumers.csv`:

```text
name
north
south
```

The script below reads the four files with Python's own `csv` module, turns names into row
numbers, sorts the inputs by unit and computes the offsets. Save it as `economy_from_csv.py`:

```python
import csv

import numpy as np
from demplan import Economy, economy_digest
from my_economy import economy as by_hand


def read(path):
    """Every row of a CSV file, as a dictionary keyed by the header."""
    with open(path, newline="", encoding="utf-8-sig") as file:
        return list(csv.DictReader(file))


commodities = read("commodities.csv")
units = read("units.csv")
inputs = read("inputs.csv")
consumers = read("consumers.csv")

commodity_index = {row["name"]: number for number, row in enumerate(commodities)}
unit_index = {row["name"]: number for number, row in enumerate(units)}

# The flat input arrays hold each unit's inputs together, units in order.
inputs.sort(key=lambda row: unit_index[row["unit"]])
per_unit = np.bincount([unit_index[row["unit"]] for row in inputs], minlength=len(units))
input_offsets = np.concatenate([[0], np.cumsum(per_unit)]).astype(np.int64)

economy = Economy(
    period=0,
    commodity_id=np.arange(len(commodities), dtype=np.int64),
    endowment=np.array([float(row["endowment"]) for row in commodities]),
    unit_id=np.arange(len(units), dtype=np.int64),
    technology_kind=[row["technology"] for row in units],
    technology_scale=np.ones(len(units)),
    input_offsets=input_offsets,
    input_commodity=np.array([commodity_index[row["commodity"]] for row in inputs], dtype=np.int64),
    input_coefficient=np.array([float(row["coefficient"]) for row in inputs]),
    output_offsets=np.arange(len(units) + 1, dtype=np.int64),
    output_commodity=np.array([commodity_index[row["output"]] for row in units], dtype=np.int64),
    output_coefficient=np.ones(len(units)),
    consumer_id=np.arange(len(consumers), dtype=np.int64),
    commodity_extra={"name": [row["name"] for row in commodities]},
    unit_extra={"name": [row["name"] for row in units]},
    consumer_extra={"name": [row["name"] for row in consumers]},
)

print("commodities:", economy.n_commodities, "| units:", economy.n_units,
      "| consumer units:", economy.n_consumers)
print("input offsets:", economy.input_offsets.tolist())
print("same as the hand-built economy:",
      economy_digest(economy)["digest"] == economy_digest(by_hand)["digest"])
```

```sh
python economy_from_csv.py
```

```text
commodities: 3 | units: 2 | consumer units: 2
input offsets: [0, 3, 5]
same as the hand-built economy: True
```

`economy_digest` computes a fingerprint of every column of an economy. Two economies with the same
fingerprint hold the same numbers and labels, bit for bit. The last line of the output says the
CSV files and `my_economy.py` describe the same economy.
[Tutorial: Reproducible results](Tutorial-Reproducible-Results) uses the fingerprint to check that
someone else's data is yours.

<details>
<summary>How <code>economy_from_csv.py</code> works, part by part: read this when you adapt it to your own files</summary>

- **`def read(path):`** defines a [function](Glossary#function), as `my_rule.py` did on
  [Tutorial: Several periods](Tutorial-Several-Periods#writing-your-own-evolution-rule).
- **`with open(path, ...) as file:`** opens the file under the name `file` for the indented line
  below it, and closes it again when that line is done.
- **`csv.DictReader(file)`** reads one row at a time as a dictionary, a collection of values looked
  up by name: `row["name"]` is the row's entry in the column `name`. `list(...)` collects all rows
  into one list.
- **`encoding="utf-8-sig"`** reads files saved by Excel as "CSV UTF-8", which start with an
  invisible marker, as well as plain files.
- **`[float(row["endowment"]) for row in commodities]`** is a list comprehension: it builds a list
  by computing the expression before `for` once for each row. A CSV file holds text, so
  `float(...)` turns the text `"1000"` into the number 1000.0. The other lines that end in
  `for row in ...]` work the same way.
- **`{row["name"]: number for number, row in enumerate(commodities)}`** is a dictionary
  comprehension. `enumerate` numbers the rows from 0, and the result maps each name to its row
  number: `{"grain": 0, "steel": 1, "labour": 2}`. The script uses it to turn the names in
  `inputs.csv` into commodity and unit numbers.
- **`inputs.sort(key=lambda row: unit_index[row["unit"]])`** sorts the input rows by the number of
  the unit they belong to. `lambda row: ...` is a function written in one line without a name: it
  takes a row and returns the value to sort by.
- **`np.bincount(...)`** counts how often each unit number occurs in the list, so `per_unit` is the
  number of inputs of each unit: `[3, 2]`. `minlength=len(units)` gives a unit without inputs a
  count of 0 instead of leaving it out.
- **`np.cumsum(per_unit)`** adds the counts up as it goes: `[3, 5]`. With a 0 in front, that is
  `input_offsets`, `[0, 3, 5]`: where each unit's inputs start, and where the last ones end.
- **`np.arange(n, dtype=np.int64)`** gives $`0, 1, \ldots, n - 1`$: the row numbers.
- **`output_offsets`** is $`0, 1, \ldots, n_\text{units}`$ because every unit here has exactly one
  output.

</details>

> [!NOTE]
> If you have the `pandas` package installed, `pandas.read_csv` reads the same files into tables,
> and `.to_numpy()` turns a column into a numpy array. demplan does not need pandas, and nothing on
> these pages uses it.

## A unit with two outputs

A producing unit may make more than one commodity at once: a farm that makes grain and straw, a
refinery that makes petrol and diesel. These are [joint products](Glossary#joint-product). The unit
lists each output as its own [output entry](Glossary#output-entry) in the flat output arrays.

The script below adds straw as commodity 3 and gives the farm two output entries: 1 tonne of grain
and 0.5 tonnes of straw per unit of activity. `dataclasses.replace` copies the economy and swaps
the fields you name; the next section explains it.

Save this as `joint_products.py`:

```python
import dataclasses

import numpy as np
from demplan import MinimizeLabor, reference_solution
from my_economy import economy

# A fourth commodity, straw, which the farm makes together with its grain.
with_straw = dataclasses.replace(
    economy,
    commodity_id=np.array([0, 1, 2, 3], dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0, 0.0]),
    commodity_extra={"name": ["grain", "steel", "labour", "straw"]},
    # The farm owns output entries 0 and 1, the steelworks entry 2.
    output_offsets=np.array([0, 2, 3], dtype=np.int64),
    output_commodity=np.array([0, 3, 1], dtype=np.int64),
    output_coefficient=np.array([1.0, 0.5, 1.0]),
)
print("output entries:", with_straw.n_outputs, "for", with_straw.n_units, "units")

objective = MinimizeLabor(
    targets=np.array([100.0, 0.0, 0.0, 0.0]),
    counted=np.array([2], dtype=np.int64),
)
reference_solution(with_straw, objective)
```

```sh
python joint_products.py
```

The first line prints, then the script stops with an error. The last line of the output is:

```text
output entries: 3 for 2 units
...
ValueError: the reference solution needs exactly one output entry per producing unit, but unit 0 has 2; joint products are not supported by the reference solution yet
```

The data model accepts joint products, and some tools do not yet:

- The reference solution, `linearize` and the Leontief and Cobb-Douglas helpers in
  `demplan.tools` refuse a unit with more than one output and say so.
- `technology_margins` reads joint products when you give it a technology for them;
  [Tutorial: Checking your mechanism](Tutorial-Checking-Your-Mechanism) shows how.

Two rules for outputs: every unit has at least one output entry, and a unit lists a commodity at
most once among its outputs.

## Next year's economy

An `Economy` cannot be changed after it is built. That protects your runs: a procedure cannot alter
the economy another run will use.

To get a changed economy, build a new one with `dataclasses.replace(economy, field=new_value, ...)`.
It copies every field you do not name, puts in the ones you do, and checks the result like any new
economy.

Save this as `next_year.py`:

```python
import dataclasses

import numpy as np
from my_economy import economy

next_year = dataclasses.replace(
    economy,
    period=economy.period + 1,
    endowment=economy.endowment * np.array([1.0, 1.0, 1.02]),
)
print("period", economy.period, "endowment", economy.endowment.tolist())
print("period", next_year.period, "endowment", next_year.endowment.tolist())
```

```sh
python next_year.py
```

```text
period 0 endowment [0.0, 0.0, 1000.0]
period 1 endowment [0.0, 0.0, 1020.0]
```

Labour grew by 2%; the original economy is unchanged. An evolution rule for
[Tutorial: Several periods](Tutorial-Several-Periods) is this same call inside a function.

> [!NOTE]
> `economy.endowment[2] = 1020.0` does not work: the arrays inside an economy are read-only, and
> numpy raises `ValueError: assignment destination is read-only`. Copy first with
> `np.array(economy.endowment)`, change the copy, and pass it to `dataclasses.replace`.

## Validation errors and their fixes

When a rule is broken, building the economy stops with a `SchemaError`. Python prints a long
[traceback](Glossary#traceback); the last line is the one to read.

For example, this script passes integer endowments. Save it as `broken_economy.py`:

```python
import dataclasses

import numpy as np
from my_economy import economy

more_labour = dataclasses.replace(economy, endowment=np.array([0, 0, 1200]))
```

```sh
python broken_economy.py
```

```text
Traceback (most recent call last):
...
demplan.economy.SchemaError: endowment: expected dtype float64, got int64
```

The message starts with the field name, then says what was expected and what was found.

The table lists the messages you are most likely to see. Each was produced by changing one field
of `my_economy.py`:

| Mistake | Message after `SchemaError:` | Fix |
|---|---|---|
| A Python list where an array is needed | `input_offsets: expected a numpy array, got list` | Wrap it: `np.array([0, 3, 5], dtype=np.int64)` |
| Whole numbers of another width, such as `dtype=np.int32` | `unit_id: expected dtype int64, got int32` | Use `dtype=np.int64` |
| Row numbers written with decimal points | `commodity_id: expected dtype int64, got float64` | `np.array([0, 1, 2], dtype=np.int64)` |
| Whole numbers where decimals are needed | `endowment: expected dtype float64, got int64` | Write `1000.0`, not `1000` |
| Row numbers starting at 1 | `commodity_id: must equal the row number, found 1 at row 0` | Number rows from 0 |
| A column one entry short | `endowment: has 2 rows, expected 3 (one row per commodity)` | One entry per row of the table |
| An input coefficient missing | `input_coefficient: has 4 rows, expected 5 (one row per unit input)` | `input_commodity` and `input_coefficient` have the same length |
| Offsets that do not end at the number of inputs | `input_offsets: must end at the input count 5, ends at 4` | The last offset is the length of `input_commodity` |
| Offsets that do not start at 0 | `input_offsets: must start at 0, starts at 1` | The first offset is 0 |
| An input naming a commodity that does not exist | `input_commodity: 3 at row 4 is outside the commodity range [0, 3)` | Commodity numbers run from 0 to the number of commodities minus 1 |
| A unit with no output | `output_offsets: unit 1 owns no output entry, and every producing unit has at least one` | Give every unit an output entry |
| An output coefficient of 0 | `output_coefficient: entry 1 (unit 1) is 0.0; an output coefficient has to be above zero` | Every output coefficient is above zero; leave out an output the unit does not deliver |
| A missing number (`nan`) in a coefficient | `input_coefficient: row 2 is not finite` | Fill in the value |
| An empty technology label | `technology_kind: the label at row 1 is empty` | Every unit needs a label |
| A label list one short | `commodity_extra['name']: leading dimension is (2,), expected 3 rows (one per commodity)` | One label per row |
| `period=1.0` | `period: expected an integer, got float` | `period=1` |

Forgetting a field altogether gives a Python `TypeError` that lists the missing names, for example
`Economy.__init__() missing 11 required positional arguments: 'endowment', 'unit_id', ...`.

[Reference: Errors](Reference-Errors) lists every message the library can raise.

## Next

[Tutorial: Writing your own procedure](Tutorial-Writing-Your-Own-Procedure).
