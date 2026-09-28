# Tutorial: An economy from a spreadsheet

This page first looks at the labels `my_economy.py` attached to its rows. It then reads the economy
of [Building your own economy](Tutorial-Building-Your-Own-Economy) from four CSV files, the format a
spreadsheet saves, and checks with a fingerprint that it is the same economy you typed by hand.

**Before this page:** [Tutorial: Building your own economy](Tutorial-Building-Your-Own-Economy).

## What you will learn

- Attach labels to rows with the `extra` bags, and say what the library does with them.
- Keep an economy's tables in CSV files, one file per table.
- Turn names into row numbers, sort the inputs by unit and compute the offsets in a script.
- Check with `economy_digest` that two economies hold the same numbers and labels.

| Section | What you do | You save |
|---|---|---|
| [Labels in `extra`](#labels-in-extra) | Attach names to its rows | |
| [Reading it from a spreadsheet](#reading-it-from-a-spreadsheet) | Read the same economy from CSV files | four CSV files, `economy_from_csv.py` |

Open a terminal in the `my-research` folder with the environment active. `my_economy.py`, from
[Typing it in](Tutorial-Building-Your-Own-Economy#typing-it-in), must be in that folder.

## Labels in `extra`

`commodity_extra`, `unit_extra` and `consumer_extra` are the [extra bags](Glossary#extra-bag):
named arrays, one entry per row of their table, for anything the fixed columns have no place for.

As a reminder, these are the last three lines inside `Economy(...)` in `my_economy.py`:

```python
    commodity_extra={"name": ["grain", "steel", "labour"]},
    unit_extra={"name": ["farm", "steelworks"]},
    consumer_extra={"name": ["north", "south"]},
```

Each bag is a dictionary. Its keys are names you choose; here each bag has one key, `"name"`. The
value under a key is a list with one entry per row of the table the bag belongs to. This is what
the economy holds after it is built:

| Bag | `bag["name"]` in the economy | Entries |
|---|---|---|
| `commodity_extra` | `array(['grain', 'steel', 'labour'], dtype='<U6')` | 3, one per commodity |
| `unit_extra` | `array(['farm', 'steelworks'], dtype='<U10')` | 2, one per producing unit |
| `consumer_extra` | `array(['north', 'south'], dtype='<U5')` | 2, one per consumer unit |

"One entry per row" means that the position in the list is the row number. Entry 0 of
`unit_extra["name"]` belongs to producing unit 0, the farm; entry 1 to unit 1, the steelworks. So
`economy.unit_extra["name"][1]` is `'steelworks'`. A list with one entry too few or too many is
refused; [Validation errors and their fixes](Tutorial-Changing-An-Economy#validation-errors-and-their-fixes) shows the message.

Here they hold names. They can also hold numbers: a region per unit, an emission factor per
commodity, a utility exponent per consumer unit.

The library reads no key of these bags. A prefab or your own procedure reads the keys it knows.

<details>
<summary>Why the library reads no key: keeping theory out of the data model</summary>

That keeps theory out of the data model. Whether a commodity is a public good, or which units form
a sector, is a statement of some theory. So it lives in a bag under a name the theory's code owns.

</details>

A text column may be a Python list of strings, as above; demplan stores it as a numpy text array.
That is why [`check_economy.py`](Tutorial-Building-Your-Own-Economy#reading-the-economy-back) calls
`.tolist()` before printing.

The `dtype` shown in the table says what kind of text array it is: `'<U6'` holds texts of at most
6 characters, the length of the longest name, `'labour'`. You never need to write it yourself.

## Reading it from a spreadsheet

For more than a handful of rows, keep the data in a spreadsheet and save it as CSV files
("comma-separated values"). Each table gets its own file. In Excel, choose **File → Save As** and
the file type CSV UTF-8.

A CSV file is plain text. Its first line, the header, names the columns; each later line is one row,
with the values separated by commas.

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

These are the tables of [The economy on paper](Tutorial-How-An-Economy-Is-Stored#the-economy-on-paper), with names instead of
numbers. `inputs.csv` is the table of
[Step 1: write one row per input entry](Tutorial-How-An-Economy-Is-Stored#step-1-write-one-row-per-input-entry): one row per input
entry, naming the unit and the commodity.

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

What the three lines say:

1. The economy has 3 commodities, 2 producing units and 2 consumer units: one for each data row of
   `commodities.csv`, `units.csv` and `consumers.csv`. The `|` signs are only separators the
   `print` writes between the counts.
2. The input offsets are `[0, 3, 5]`, the same as in `my_economy.py`: the farm owns input entries
   0, 1 and 2, the steelworks entries 3 and 4.
3. `True`: the economy read from the four files is the same, column by column, as the one you
   typed in `my_economy.py`.

`economy_digest` computes a fingerprint of every column of an economy. Two economies with the same
fingerprint hold the same numbers and labels, bit for bit. The last line of the output says the
CSV files and `my_economy.py` describe the same economy.
[Tutorial: Repeating a run](Tutorial-Repeating-A-Run) uses the fingerprint to check that
someone else's data is yours.

The rest of this section goes through the script in six steps. The values shown are what each
line produces with the four files above.

### Step 1: read the four files

```python
def read(path):
    """Every row of a CSV file, as a dictionary keyed by the header."""
    with open(path, newline="", encoding="utf-8-sig") as file:
        return list(csv.DictReader(file))


commodities = read("commodities.csv")
units = read("units.csv")
inputs = read("inputs.csv")
consumers = read("consumers.csv")
```

`def read(path):` defines a [function](Glossary#function) named `read`, as `def flatten(side):` did
in [`flat_arrays.py`](Tutorial-Building-Your-Own-Economy#more-units-built-with-a-loop). `read("units.csv")` runs its indented lines with `path` equal to
`"units.csv"`, and gives back a list with one dictionary per data row of the file. The keys of each
dictionary are the column names from the header line.

After the four calls, the variables hold:

| Expression | Value |
|---|---|
| `commodities[0]` | `{'name': 'grain', 'endowment': '0'}` |
| `commodities[1]` | `{'name': 'steel', 'endowment': '0'}` |
| `commodities[2]` | `{'name': 'labour', 'endowment': '1000'}` |
| `units[0]` | `{'name': 'farm', 'output': 'grain', 'technology': 'leontief'}` |
| `units[1]` | `{'name': 'steelworks', 'output': 'steel', 'technology': 'leontief'}` |
| `inputs[0]` | `{'unit': 'farm', 'commodity': 'grain', 'coefficient': '0.1'}` |
| `inputs[1]` | `{'unit': 'farm', 'commodity': 'steel', 'coefficient': '0.2'}` |
| `inputs[2]` | `{'unit': 'farm', 'commodity': 'labour', 'coefficient': '0.5'}` |
| `inputs[3]` | `{'unit': 'steelworks', 'commodity': 'steel', 'coefficient': '0.1'}` |
| `inputs[4]` | `{'unit': 'steelworks', 'commodity': 'labour', 'coefficient': '0.8'}` |
| `consumers[0]` | `{'name': 'north'}` |
| `consumers[1]` | `{'name': 'south'}` |

The header line is not a row: `commodities[0]` is grain, the first line after the header. So a
row's position in the list is its row number, counting from 0, and that is the number the economy
will use for it.

Every value is text, in quotes: `'1000'` and `'0.1'`, not the numbers 1000 and 0.1. A CSV file holds
only text. Step 5 turns the texts into numbers.

### Step 2: turn names into numbers

```python
commodity_index = {row["name"]: number for number, row in enumerate(commodities)}
unit_index = {row["name"]: number for number, row in enumerate(units)}
```

`inputs.csv` names the unit and the commodity of each input: `farm,steel,0.2`. The economy needs
their numbers instead. These two lines build two dictionaries that look a name up and give its row
number:

| Expression | Value |
|---|---|
| `commodity_index` | `{'grain': 0, 'steel': 1, 'labour': 2}` |
| `unit_index` | `{'farm': 0, 'steelworks': 1}` |
| `commodity_index["steel"]` | `1` |
| `unit_index["steelworks"]` | `1` |

They are built the way `number` was built in
[`flat_arrays.py`](Tutorial-Building-Your-Own-Economy#more-units-built-with-a-loop): `enumerate` numbers the rows 0, 1,
2, and each row's `"name"` becomes a key with its row number as the value.

### Step 3: sort the inputs by unit

```python
inputs.sort(key=lambda row: unit_index[row["unit"]])
```

As a reminder, rule 1 of [Step 1: write one row per input entry](Tutorial-How-An-Economy-Is-Stored#step-1-write-one-row-per-input-entry)
says that all entries of one unit sit next to each other, and rule 2 that the units come in order of
their number. [The mistake no check catches](Tutorial-Building-Your-Own-Economy#the-mistake-no-check-catches) showed what happens
when rule 1 is broken: the inputs go to the wrong units, without an error.

This line makes sure both rules hold, whatever the order of the rows in `inputs.csv`. It sorts the
rows by a key: for each row, the number of its unit, `unit_index[row["unit"]]`.

For the file as written above, the keys are `[0, 0, 0, 1, 1]`. The rows are already in order, so
the sort changes nothing and `inputs` is the same list as after Step 1.

To see the sort at work, give `inputs.csv` the mixed-up order of `mixed_up.py`: farm grain, farm
steel, steelworks steel, farm labour, steelworks labour. Change `inputs.csv` to:

```text
unit,commodity,coefficient
farm,grain,0.1
farm,steel,0.2
steelworks,steel,0.1
farm,labour,0.5
steelworks,labour,0.8
```

and run the script again:

```sh
python economy_from_csv.py
```

```text
commodities: 3 | units: 2 | consumer units: 2
input offsets: [0, 3, 5]
same as the hand-built economy: True
```

The output has not changed: the economy is still the one in `my_economy.py`. Here is what the sort
did to the mixed-up rows:

| Position | Before the sort | Key | After the sort |
|---|---|---|---|
| 0 | farm, grain, 0.1 | 0 | farm, grain, 0.1 |
| 1 | farm, steel, 0.2 | 0 | farm, steel, 0.2 |
| 2 | steelworks, steel, 0.1 | 1 | farm, labour, 0.5 |
| 3 | farm, labour, 0.5 | 0 | steelworks, steel, 0.1 |
| 4 | steelworks, labour, 0.8 | 1 | steelworks, labour, 0.8 |

The keys before the sort are `[0, 0, 1, 0, 1]`; after it, `[0, 0, 0, 1, 1]`. Rows with the same key
keep the order they had in the file: the farm's grain, steel and labour stay in that order. You can
leave `inputs.csv` in either order; no other script uses it.

<details>
<summary>Optional: what happens without the sort</summary>

Put a `#` in front of the line `inputs.sort(...)`, so that Python skips it, and run the script
again with the mixed-up `inputs.csv`:

```text
commodities: 3 | units: 2 | consumer units: 2
input offsets: [0, 3, 5]
same as the hand-built economy: False
```

The economy is built without an error, and the offsets are the same, but the fingerprint no longer
matches: the rows went into the input arrays in the mixed-up order, as in `mixed_up.py`. Remove the
`#` afterwards.

</details>

### Step 4: count each unit's inputs and compute the offsets

```python
per_unit = np.bincount([unit_index[row["unit"]] for row in inputs], minlength=len(units))
input_offsets = np.concatenate([[0], np.cumsum(per_unit)]).astype(np.int64)
```

These two lines do [Step 3: the offsets mark where each block starts](Tutorial-How-An-Economy-Is-Stored#step-3-the-offsets-mark-where-each-block-starts)
in code: count the entries of each unit, start with 0, and add each count to the previous number.
Read them from the inside out:

| Expression | Value | What happened |
|---|---|---|
| `[unit_index[row["unit"]] for row in inputs]` | `[0, 0, 0, 1, 1]` | The unit number of each input row, after the sort |
| `np.bincount(..., minlength=len(units))` | `array([3, 2])` | How often each unit number occurs: 0 three times, 1 twice |
| `per_unit` | `array([3, 2])` | The farm has 3 inputs, the steelworks 2 |
| `np.cumsum(per_unit)` | `array([3, 5])` | The running total: 3, then $`3 + 2 = 5`$ |
| `np.concatenate([[0], np.cumsum(per_unit)])` | `array([0, 3, 5])` | A 0 put in front |
| `.astype(np.int64)` | `array([0, 3, 5])` | The same numbers, as 64-bit integers, which `Economy` requires |

So `input_offsets` is `[0, 3, 5]`, the array you typed in `my_economy.py`.

### Step 5: build the economy

The `Economy(...)` call fills each field from the lists of Step 1. Every argument, and the value it
produces:

| Field | Written as | Value |
|---|---|---|
| `commodity_id` | `np.arange(len(commodities), dtype=np.int64)` | `array([0, 1, 2])` |
| `endowment` | `np.array([float(row["endowment"]) for row in commodities])` | `array([   0.,    0., 1000.])` |
| `unit_id` | `np.arange(len(units), dtype=np.int64)` | `array([0, 1])` |
| `technology_kind` | `[row["technology"] for row in units]` | `['leontief', 'leontief']` |
| `technology_scale` | `np.ones(len(units))` | `array([1., 1.])` |
| `input_offsets` | `input_offsets` | `array([0, 3, 5])`, from Step 4 |
| `input_commodity` | `np.array([commodity_index[row["commodity"]] for row in inputs], dtype=np.int64)` | `array([0, 1, 2, 1, 2])` |
| `input_coefficient` | `np.array([float(row["coefficient"]) for row in inputs])` | `array([0.1, 0.2, 0.5, 0.1, 0.8])` |
| `output_offsets` | `np.arange(len(units) + 1, dtype=np.int64)` | `array([0, 1, 2])` |
| `output_commodity` | `np.array([commodity_index[row["output"]] for row in units], dtype=np.int64)` | `array([0, 1])` |
| `output_coefficient` | `np.ones(len(units))` | `array([1., 1.])` |
| `consumer_id` | `np.arange(len(consumers), dtype=np.int64)` | `array([0, 1])` |

Things to notice:

- numpy prints `0.` and `1.` for 0.0 and 1.0: the point marks a float.
- `float(...)` turns the texts of Step 1 into numbers: `'1000'` becomes 1000.0, `'0.1'` becomes 0.1.
- `input_commodity` looks each commodity name of `inputs.csv` up in `commodity_index`: grain 0,
  steel 1, labour 2, steel 1, labour 2.
- `technology_kind` is the text `'leontief'` from `units.csv`. In `my_economy.py` you wrote
  `LEONTIEF`, which is the name demplan gives the same text, `"leontief"`.
- `output_offsets`, `output_commodity` and `output_coefficient` rely on each unit having exactly one
  output, the one named in the `output` column of `units.csv`, with coefficient 1.0.
- The three `extra` bags get the `name` column of their file, as in
  [Labels in `extra`](#labels-in-extra).

Compare the values with the table in [Typing it in](Tutorial-Building-Your-Own-Economy#typing-it-in): they are the same.

### Step 6: compare with the hand-built economy

```python
from my_economy import economy as by_hand
```

This line at the top of the script runs `my_economy.py` and takes its variable `economy`, as
`check_economy.py` did. `as by_hand` gives it another name in this script, because this script
builds its own `economy`.

```python
print("same as the hand-built economy:",
      economy_digest(economy)["digest"] == economy_digest(by_hand)["digest"])
```

| Expression | Value |
|---|---|
| `economy_digest(economy)["digest"]` | `'551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a'` |
| `economy_digest(by_hand)["digest"]` | `'551ebbcac66f67fff42076b20d6b24b3a9681ef21a2b68ef29197fd2f70a253a'` |
| `... == ...` | `True` |

`economy_digest(...)` returns a dictionary; its entry `"digest"` is the fingerprint, a text of 64
letters and digits. `==` compares the two texts and gives `True` when they are equal.

<details>
<summary>The Python in <code>economy_from_csv.py</code>, one piece at a time: read this when you adapt it to your own files</summary>

The function definition works as in [`my_rule.py`](Tutorial-Your-Own-Evolution-Rule#writing-your-own-evolution-rule),
the dictionary comprehension as `number` in [`flat_arrays.py`](Tutorial-Building-Your-Own-Economy#more-units-built-with-a-loop),
and `np.arange` and `np.ones` as in [`io_table_by_hand.py`](Tutorial-Real-Input-Output-Data#step-4-the-same-steps-in-a-script).
What is new:

- **`import csv`** loads Python's own module for reading CSV files. It comes with Python; there is
  nothing to install.
- **`with open(path, ...) as file:`** opens the file under the name `file` for the indented line
  below it, and closes it again when that line is done.
- **`csv.DictReader(file)`** reads one row at a time as a dictionary, a collection of values looked
  up by name: `row["name"]` is the row's entry in the column `name`. `list(...)` collects all rows
  into one list.
- **`encoding="utf-8-sig"`** reads files saved by Excel as "CSV UTF-8", which start with an
  invisible marker, as well as plain files.
- **`[float(row["endowment"]) for row in commodities]`** is a list comprehension, as in
  [`wiod_first_look.py`](Tutorial-Loading-WIOD#wiod_first_lookpy-line-by-line). A CSV file holds
  text, so `float(...)` turns the text `"1000"` into the number 1000.0.
- **`inputs.sort(key=lambda row: unit_index[row["unit"]])`** sorts the input rows by the number of
  the unit they belong to. `lambda row: ...` is a function written in one line without a name: it
  takes a row and returns the value to sort by.
- **`np.bincount(...)`** without `weights` counts how often each unit number occurs, so `per_unit`
  is the number of inputs of each unit: `[3, 2]`. `minlength=len(units)` gives a unit without
  inputs a count of 0 instead of leaving it out.
- **`np.cumsum(per_unit)`** adds the counts up as it goes: `[3, 5]`. With a 0 in front, that is
  `input_offsets`, `[0, 3, 5]`: where each unit's inputs start, and where the last ones end.
- **`np.concatenate([a, b])`** joins two arrays end to end. **`.astype(np.int64)`** makes a copy with
  the dtype int64.
- **`output_offsets`** is $`0, 1, \ldots, n_\text{units}`$ because every unit here has exactly one
  output.
- **`from my_economy import economy as by_hand`** imports `economy` under the name `by_hand`.
- **`economy_digest(economy)["digest"]`** calls a function and looks up one entry of the dictionary
  it returns, in one expression.

</details>

> [!NOTE]
> If you have the `pandas` package installed, `pandas.read_csv` reads the same files into tables,
> and `.to_numpy()` turns a column into a numpy array. demplan does not need pandas, and nothing on
> these pages uses it.

## Key points

- The `extra` bags hold one entry per row, under names you choose. The library reads none of them.
- A CSV file is plain text: a header line that names the columns, then one line per row.
- A row's position in the file, counting from 0 after the header, becomes its row number.
- Sorting the input rows by the number of their unit keeps each unit's entries together, whatever
  the order in the file.
- Counting each unit's inputs and adding the counts up, with a 0 in front, gives the offsets.
- Two economies with the same `economy_digest` hold the same numbers and labels, bit for bit.

## Exercises

1. Change labour's endowment in `commodities.csv` from 1000 to 1200 and run `economy_from_csv.py`
   again. What does the last line say, and why?

<details>
<summary>Answer</summary>

```text
commodities: 3 | units: 2 | consumer units: 2
input offsets: [0, 3, 5]
same as the hand-built economy: False
```

The endowment column now holds 1200.0 where `my_economy.py` holds 1000.0, so the fingerprints
differ. Change the file back to 1000 afterwards.

</details>

2. Three units have 3, 2 and 4 inputs. What does
   `np.concatenate([[0], np.cumsum([3, 2, 4])]).astype(np.int64)` give?

<details>
<summary>Answer</summary>

The running total of 3, 2 and 4 is 3, 5 and 9; with a 0 in front:

```text
[0 3 5 9]
```

These are the offsets, as in [Step 4](#step-4-count-each-units-inputs-and-compute-the-offsets).

</details>

## Next

[Tutorial: Changing an economy](Tutorial-Changing-An-Economy).
