# Tutorial: Building your own economy

This page shows how to describe an economy of your own to demplan: you type it in by hand, read it
back, and build the arrays with a loop when there are more units. The next two pages attach labels
and read an economy from a spreadsheet, then change one that exists.

## What you will learn

- Type an economy into a script, field by field, and read every unit back to check it.
- Name the three rules about numbers that `Economy` enforces most often: `int64` row numbers,
  decimal points for other numbers, one entry per row.
- Build the six input and output arrays with a loop from units written as on paper.
- Recognise the one mistake no check catches, and avoid it.

Each step saves one script in the `my-research` folder:

| Section | What you do | You save |
|---|---|---|
| [Typing it in](#typing-it-in) | Type a three-commodity economy by hand and print it | `my_economy.py`, `check_economy.py` |
| [Reading the economy back](#reading-the-economy-back) | Follow `check_economy.py` line by line | |
| [More units, built with a loop](#more-units-built-with-a-loop) | Write units as on paper and let a loop build the six fields | `flat_arrays.py` |
| [The mistake no check catches](#the-mistake-no-check-catches) | See what happens when one unit's inputs are not kept together | `mixed_up.py` |

**Before this page:** [Tutorial: The observed plan](Tutorial-The-Observed-Plan).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back).

- Save each script below in the `my-research` folder and run it with `python <name>.py`.
- Keep the file `my_economy.py`. The rest of the tutorial reuses the economy you build here.

As a reminder, the economy of this page is the one of
[How an economy is stored](Tutorial-How-An-Economy-Is-Stored#the-economy-on-paper): commodities 0 grain, 1 steel and 2 labour,
with 1,000 hours of labour as the only endowment; producing unit 0, the farm, uses 0.1 grain, 0.2
steel and 0.5 labour per tonne of grain; unit 1, the steelworks, uses 0.1 steel and 0.8 labour per
tonne of steel; consumer units 0 north and 1 south. That page also works out, on paper, the six
input and output arrays you type in below.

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
| `input_commodity` | Which commodity each input entry is | `[0, 1, 2, 1, 2]` |
| `input_coefficient` | How much of it, per unit of output | `[0.1, 0.2, 0.5, 0.1, 0.8]` |
| `input_offsets` | Where each unit's input entries start | `[0, 3, 5]` |
| `output_commodity` | Which commodity each output entry is | `[0, 1]` |
| `output_coefficient` | How much of it, per unit of activity | `[1.0, 1.0]` |
| `output_offsets` | Where each unit's output entries start | `[0, 1, 2]` |
| `consumer_id` | 0, 1, … : the row number of each consumer unit | `[0, 1]` |

The six input and output fields are the arrays worked out in
[How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored).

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

If your output matches, the economy holds what the tables on paper say. The next section explains
how the script got there.

## Reading the economy back

`check_economy.py` does two things: it prints how many rows each table has, and it prints each
producing unit's inputs by name. This section goes through it line by line. The values shown are
what each line produces for this economy.

### Line 1: getting the economy

```python
from my_economy import economy
```

This line runs the file `my_economy.py` and takes from it the variable `economy`, the `Economy` that
file built. `my_economy` is the file name without `.py`. This is called an
[import](Glossary#import). It works because both files are in the same folder, `my-research`.

### Line 2: the commodity names

```python
names = economy.commodity_extra["name"].tolist()
```

In `my_economy.py` you gave the commodities names with
`commodity_extra={"name": ["grain", "steel", "labour"]}`. `economy.commodity_extra["name"]` fetches
that entry back. The economy stores it as a numpy array, and `.tolist()` turns it into an ordinary
Python list:

| Expression | Value |
|---|---|
| `economy.commodity_extra["name"]` | `array(['grain', 'steel', 'labour'], dtype='<U6')` |
| `economy.commodity_extra["name"].tolist()` | `['grain', 'steel', 'labour']` |

So `names[0]` is `'grain'`, `names[1]` is `'steel'` and `names[2]` is `'labour'`: the list turns a
commodity number into its name.

### Lines 3 to 5: counting rows

```python
print("commodities:", economy.n_commodities, names)
print("producing units:", economy.n_units, economy.unit_extra["name"].tolist())
print("consumer units:", economy.n_consumers, economy.consumer_extra["name"].tolist())
```

`economy.n_commodities`, `economy.n_units` and `economy.n_consumers` are the number of rows in the
commodity table, the producing-unit table and the consumer table: 3, 2 and 2. The unit and consumer
names come from `unit_extra` and `consumer_extra` the same way the commodity names did. These three
lines print the first three lines of the output.

### The loop: one pass per producing unit

```python
for unit in range(economy.n_units):
    window = economy.inputs_of(unit)
    inputs = [names[c] for c in economy.input_commodity[window]]
    amounts = economy.input_coefficient[window].tolist()
    print(economy.unit_extra["name"][unit], "uses", dict(zip(inputs, amounts)))
```

`range(economy.n_units)` is `range(2)`: the numbers 0 and 1. The four indented lines run once with
`unit` equal to 0, then once with `unit` equal to 1.

Each pass does what the end of
[How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored) did by hand: it reads two
neighbouring offsets, cuts that unit's entries out of the input arrays, and turns commodity numbers
into names. Here is every value of the first pass, with `unit` equal to 0, the farm:

| Line | Value when `unit` is 0 | What happened |
|---|---|---|
| `window = economy.inputs_of(unit)` | `slice(0, 3, None)` | `input_offsets[0]` is 0 and `input_offsets[1]` is 3, so the farm owns entries 0 up to, but not including, 3 |
| `economy.input_commodity[window]` | `array([0, 1, 2])` | Entries 0, 1 and 2 of `input_commodity` |
| `inputs = [names[c] for c in ...]` | `['grain', 'steel', 'labour']` | Each commodity number `c` replaced by `names[c]` |
| `amounts = economy.input_coefficient[window].tolist()` | `[0.1, 0.2, 0.5]` | Entries 0, 1 and 2 of `input_coefficient` |
| `zip(inputs, amounts)` | `('grain', 0.1)`, `('steel', 0.2)`, `('labour', 0.5)` | The first name paired with the first amount, and so on |
| `dict(zip(inputs, amounts))` | `{'grain': 0.1, 'steel': 0.2, 'labour': 0.5}` | The pairs as a dictionary, name → amount |

The `print` line writes `farm uses {'grain': 0.1, 'steel': 0.2, 'labour': 0.5}`.

The second pass, with `unit` equal to 1, the steelworks:

| Line | Value when `unit` is 1 |
|---|---|
| `window` | `slice(3, 5, None)`: entries 3 and 4 |
| `economy.input_commodity[window]` | `array([1, 2])` |
| `inputs` | `['steel', 'labour']` |
| `amounts` | `[0.1, 0.8]` |
| `dict(zip(inputs, amounts))` | `{'steel': 0.1, 'labour': 0.8}` |

It prints `steelworks uses {'steel': 0.1, 'labour': 0.8}`.

<details>
<summary>The Python in the loop, one piece at a time</summary>

- **`slice(0, 3, None)`** is how Python writes "from 0 up to, but not including, 3". `inputs_of`
  returns it so you can put it between square brackets: `economy.input_commodity[window]` means the
  same as `economy.input_commodity[0:3]`. The `None` is a step size you do not need.
- **`[names[c] for c in economy.input_commodity[window]]`** is a list comprehension. Read it from
  the middle: for each `c` in the farm's commodity numbers (0, then 1, then 2), compute `names[c]`,
  and collect the results in a list.
- **`zip(a, b)`** walks along two lists at once and pairs their items: the first with the first, the
  second with the second.
- **`dict(...)`** turns a sequence of pairs into a dictionary: a collection where each value is
  looked up by a key, here each amount by a commodity name.
- **`economy.unit_extra["name"][unit]`** is the unit's name: the list of unit names, entry `unit`.

</details>


## More units, built with a loop

Typing the six arrays by hand is fine for two units. With more units, it is where mistakes happen.
The safer way is to write each unit the way you would on paper, as a list of what it uses and what
it makes, and let a short loop build the arrays.

This section uses a larger example, so that the offsets no longer just count 0, 1, 2. It adds two
commodities and one unit to the economy of this page, and gives the farm a second output, straw. A
unit that makes two commodities at once has [joint products](Glossary#joint-product);
[A unit with two outputs](Tutorial-Changing-An-Economy#a-unit-with-two-outputs) says more about them.

- Commodities: 0 grain, 1 steel, 2 labour, 3 straw, 4 rope.

| Unit | Uses, per unit of activity | Makes, per unit of activity |
|---|---|---|
| 0 farm | 0.1 grain, 0.2 steel, 0.5 labour | 1 grain, 0.5 straw |
| 1 steelworks | 0.1 steel, 0.8 labour | 1 steel |
| 2 rope works | 1.5 straw, 0.3 labour | 1 rope |

Before running anything, here are the six arrays this economy needs, worked out with the three
steps of [How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored):

```text
input entry         0     1     2     3     4     5     6
input_commodity     0     1     2     1     2     3     2
input_coefficient   0.1   0.2   0.5   0.1   0.8   1.5   0.3
                    └─── unit 0 ────┘ └ unit 1 ─┘ └ unit 2 ─┘
input_offsets       0                 3           5           7

output entry        0     1     2     3
output_commodity    0     3     1     4
output_coefficient  1.0   0.5   1.0   1.0
                    └ unit 0 ─┘ └ 1 ┘ └ 2 ┘
output_offsets      0           2     3     4
```

- The input counts are 3, 2 and 2, so `input_offsets` is `[0, 3, 5, 7]`.
- The output counts are 2, 1 and 1, so `output_offsets` is `[0, 2, 3, 4]`.

Save this as `flat_arrays.py`. It writes the units as on paper, builds the six arrays with a loop,
builds the economy, and then reads each unit back the way `check_economy.py` did:

```python
import numpy as np
from demplan import LEONTIEF, Economy

commodities = ["grain", "steel", "labour", "straw", "rope"]
number = {name: row for row, name in enumerate(commodities)}

# Each producing unit, written the way you would on paper.
units = [
    {"name": "farm",
     "inputs": {"grain": 0.1, "steel": 0.2, "labour": 0.5},
     "outputs": {"grain": 1.0, "straw": 0.5}},
    {"name": "steelworks",
     "inputs": {"steel": 0.1, "labour": 0.8},
     "outputs": {"steel": 1.0}},
    {"name": "rope works",
     "inputs": {"straw": 1.5, "labour": 0.3},
     "outputs": {"rope": 1.0}},
]


def flatten(side):
    """The offsets, commodity and coefficient arrays of every unit's inputs or outputs."""
    offsets, commodity, coefficient = [0], [], []
    for unit in units:
        for name, value in unit[side].items():
            commodity.append(number[name])
            coefficient.append(value)
        offsets.append(len(commodity))
    return (np.array(offsets, dtype=np.int64),
            np.array(commodity, dtype=np.int64),
            np.array(coefficient))


input_offsets, input_commodity, input_coefficient = flatten("inputs")
output_offsets, output_commodity, output_coefficient = flatten("outputs")

print("input_offsets:     ", input_offsets.tolist())
print("input_commodity:   ", input_commodity.tolist())
print("input_coefficient: ", input_coefficient.tolist())
print("output_offsets:    ", output_offsets.tolist())
print("output_commodity:  ", output_commodity.tolist())
print("output_coefficient:", output_coefficient.tolist())

economy = Economy(
    period=0,
    commodity_id=np.arange(len(commodities), dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0, 0.0, 0.0]),
    unit_id=np.arange(len(units), dtype=np.int64),
    technology_kind=[LEONTIEF] * len(units),
    technology_scale=np.ones(len(units)),
    input_offsets=input_offsets,
    input_commodity=input_commodity,
    input_coefficient=input_coefficient,
    output_offsets=output_offsets,
    output_commodity=output_commodity,
    output_coefficient=output_coefficient,
    consumer_id=np.arange(2, dtype=np.int64),
)

# Reading it back: unit i owns the entries from offsets[i] up to, not including, offsets[i + 1].
print()
for unit in range(economy.n_units):
    start, end = economy.input_offsets[unit], economy.input_offsets[unit + 1]
    uses = {commodities[c]: float(x) for c, x in
            zip(economy.input_commodity[start:end], economy.input_coefficient[start:end])}
    print(f"unit {unit}: input entries {list(range(start, end))} -> uses {uses}")
    start, end = economy.output_offsets[unit], economy.output_offsets[unit + 1]
    makes = {commodities[c]: float(x) for c, x in
             zip(economy.output_commodity[start:end], economy.output_coefficient[start:end])}
    print(f"unit {unit}: output entries {list(range(start, end))} -> makes {makes}")

print()
print("inputs per unit: ", np.diff(economy.input_offsets).tolist())
print("outputs per unit:", np.diff(economy.output_offsets).tolist())
owner = np.repeat(np.arange(economy.n_units), np.diff(economy.input_offsets))
print("unit of each input entry:", owner.tolist())
```

```sh
python flat_arrays.py
```

```text
input_offsets:      [0, 3, 5, 7]
input_commodity:    [0, 1, 2, 1, 2, 3, 2]
input_coefficient:  [0.1, 0.2, 0.5, 0.1, 0.8, 1.5, 0.3]
output_offsets:     [0, 2, 3, 4]
output_commodity:   [0, 3, 1, 4]
output_coefficient: [1.0, 0.5, 1.0, 1.0]

unit 0: input entries [0, 1, 2] -> uses {'grain': 0.1, 'steel': 0.2, 'labour': 0.5}
unit 0: output entries [0, 1] -> makes {'grain': 1.0, 'straw': 0.5}
unit 1: input entries [3, 4] -> uses {'steel': 0.1, 'labour': 0.8}
unit 1: output entries [2] -> makes {'steel': 1.0}
unit 2: input entries [5, 6] -> uses {'straw': 1.5, 'labour': 0.3}
unit 2: output entries [3] -> makes {'rope': 1.0}

inputs per unit:  [3, 2, 2]
outputs per unit: [2, 1, 1]
unit of each input entry: [0, 0, 0, 1, 1, 2, 2]
```

The first six lines are the arrays the loop built. Compare them with the picture above: they are
the same.

The middle six lines read each unit back. Unit 0, the farm, owns input entries 0, 1 and 2 and output
entries 0 and 1, as in the picture.

The last three lines show two tools that are useful with offsets:

- **`np.diff(offsets)`** subtracts each offset from the next one. That gives the number of entries
  of each unit: 3, 2 and 2 inputs; 2, 1 and 1 outputs. It is Step 3 run backwards.
- **`np.repeat(...)`** rebuilds the `Unit` column of the table in Step 1, the column demplan does
  not store: input entries 0, 1 and 2 belong to unit 0, entries 3 and 4 to unit 1, entries 5 and 6
  to unit 2.

### How `flatten` builds the arrays

`flatten("inputs")` does Steps 1 to 3 in code. It starts with `offsets = [0]` and two empty lists,
`commodity` and `coefficient`. Then, for each unit in order:

1. it appends each of the unit's inputs to `commodity` and `coefficient`, one input entry at a time;
2. it appends `len(commodity)`, the number of entries so far, to `offsets`.

After each unit, the lists hold:

| After unit | `commodity` | `offsets` |
|---|---|---|
| (start) | `[]` | `[0]` |
| 0 farm | `[0, 1, 2]` | `[0, 3]` |
| 1 steelworks | `[0, 1, 2, 1, 2]` | `[0, 3, 5]` |
| 2 rope works | `[0, 1, 2, 1, 2, 3, 2]` | `[0, 3, 5, 7]` |

Because the loop finishes one unit before it starts the next, each unit's entries always end up
next to each other. `flatten("outputs")` does the same with the `outputs` of each unit.

To describe your own economy, change the `commodities` list and the `units` list. The rest of the
script stays as it is.

<details>
<summary>The Python in <code>flat_arrays.py</code>, one piece at a time</summary>

- **`{"grain": 0.1, "steel": 0.2}`** is a dictionary: each commodity name is a key, and the amount is
  its value. Python keeps a dictionary's entries in the order you typed them.
- **`number = {name: row for row, name in enumerate(commodities)}`** maps each commodity name to its
  number: `{"grain": 0, "steel": 1, "labour": 2, "straw": 3, "rope": 4}`. `enumerate` numbers the
  items of a list from 0.
- **`units = [{...}, {...}, {...}]`** is a list of three dictionaries, one per unit. Unit 0 is the
  first dictionary in the list.
- **`unit[side].items()`** gives the pairs of one unit's `inputs` (or `outputs`) dictionary:
  `("grain", 0.1)`, `("steel", 0.2)`, `("labour", 0.5)`. `for name, value in ...` takes them one pair
  at a time.
- **`.append(x)`** adds `x` to the end of a list. **`len(x)`** is the number of items in it.
- **`return (a, b, c)`** hands three values back at once, and
  `input_offsets, input_commodity, input_coefficient = flatten("inputs")` gives each its own name.
- **`[LEONTIEF] * len(units)`** is a list with `LEONTIEF` repeated once per unit.
- **`f"unit {unit}: ..."`** is an f-string: Python replaces each `{...}` with the value inside it.

</details>

## The mistake no check catches

`Economy` checks a great deal when you build it: the lengths of the arrays, the offsets, the types
of the numbers, that every commodity number exists. It cannot check that each input entry belongs
to the unit you meant, because that information is only in the order of the entries.

If one unit's entries are not kept together, the economy is built without any error, and the inputs
are quietly given to the wrong units. The script below types the five input entries of
`my_economy.py` in a mixed order: farm grain, farm steel, steelworks steel, farm labour, steelworks
labour. The offsets are still `[0, 3, 5]`. Save it as `mixed_up.py`:

```python
import numpy as np
from demplan import LEONTIEF, Economy

# The same five inputs as my_economy.py, but typed in the order they came to mind:
# farm grain, farm steel, steelworks steel, farm labour, steelworks labour.
economy = Economy(
    period=0,
    commodity_id=np.array([0, 1, 2], dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0]),
    unit_id=np.array([0, 1], dtype=np.int64),
    technology_kind=[LEONTIEF, LEONTIEF],
    technology_scale=np.array([1.0, 1.0]),
    input_offsets=np.array([0, 3, 5], dtype=np.int64),
    input_commodity=np.array([0, 1, 1, 2, 2], dtype=np.int64),
    input_coefficient=np.array([0.1, 0.2, 0.1, 0.5, 0.8]),
    output_offsets=np.array([0, 1, 2], dtype=np.int64),
    output_commodity=np.array([0, 1], dtype=np.int64),
    output_coefficient=np.array([1.0, 1.0]),
    consumer_id=np.array([0, 1], dtype=np.int64),
)

names = ["grain", "steel", "labour"]
for unit, who in enumerate(["farm", "steelworks"]):
    window = economy.inputs_of(unit)
    uses = [(names[c], float(x)) for c, x in
            zip(economy.input_commodity[window], economy.input_coefficient[window])]
    print(who, "uses", uses)
```

```sh
python mixed_up.py
```

```text
farm uses [('grain', 0.1), ('steel', 0.2), ('steel', 0.1)]
steelworks uses [('labour', 0.5), ('labour', 0.8)]
```

The script runs without an error. But the offsets say that the first three entries belong to the
farm, so the farm now uses steel twice and no labour, and the steelworks uses labour twice and no
steel. Nothing tells you, and any result computed from this economy is wrong.

To avoid it:

- build the arrays with a loop, as `flatten` does, or sort the entries by unit, as
  `economy_from_csv.py` does in [Reading it from a spreadsheet](Tutorial-Economy-From-A-Spreadsheet#reading-it-from-a-spreadsheet);
- then read every unit back, as `check_economy.py` does, and compare with your tables on paper.

## Key points

- `Economy(...)` takes every field by name and checks every rule as it builds the economy. A file
  that runs without an error holds a valid economy.
- Row numbers, offsets and commodity numbers are `int64` arrays; every other number needs a decimal
  point.
- `from my_economy import economy` runs `my_economy.py` and takes the economy it built. Keep that
  file: later pages import it.
- A loop over units written as on paper builds the six input and output arrays with each unit's
  entries together.
- If one unit's entries are not kept together, the economy is built without an error and the
  inputs go to the wrong units. Read every unit back.

## Exercises

1. Add a third consumer unit, east, to `my_economy.py`. Which two fields change, and what does
   `check_economy.py` print on its third line?

<details>
<summary>Answer</summary>

`consumer_id` gets a third row number and `consumer_extra` a third name:

```python
    consumer_id=np.array([0, 1, 2], dtype=np.int64),
```

```python
    consumer_extra={"name": ["north", "south", "east"]},
```

`check_economy.py` then prints:

```text
commodities: 3 ['grain', 'steel', 'labour']
producing units: 2 ['farm', 'steelworks']
consumer units: 3 ['north', 'south', 'east']
farm uses {'grain': 0.1, 'steel': 0.2, 'labour': 0.5}
steelworks uses {'steel': 0.1, 'labour': 0.8}
```

Change the file back afterwards: the later pages expect two consumer units.

</details>

2. In `flat_arrays.py`, give the steelworks a third input, 0.05 grain per tonne of steel. Work out
   `input_offsets` and the unit of each input entry first, then run the script.

<details>
<summary>Answer</summary>

The input counts become 3, 3 and 2, so `input_offsets` is `[0, 3, 6, 8]`. Change the steelworks'
line to `"inputs": {"steel": 0.1, "labour": 0.8, "grain": 0.05},`. The script prints:

```text
input_offsets:      [0, 3, 6, 8]
input_commodity:    [0, 1, 2, 1, 2, 0, 3, 2]
input_coefficient:  [0.1, 0.2, 0.5, 0.1, 0.8, 0.05, 1.5, 0.3]
output_offsets:     [0, 2, 3, 4]
output_commodity:   [0, 3, 1, 4]
output_coefficient: [1.0, 0.5, 1.0, 1.0]

unit 0: input entries [0, 1, 2] -> uses {'grain': 0.1, 'steel': 0.2, 'labour': 0.5}
unit 0: output entries [0, 1] -> makes {'grain': 1.0, 'straw': 0.5}
unit 1: input entries [3, 4, 5] -> uses {'steel': 0.1, 'labour': 0.8, 'grain': 0.05}
unit 1: output entries [2] -> makes {'steel': 1.0}
unit 2: input entries [6, 7] -> uses {'straw': 1.5, 'labour': 0.3}
unit 2: output entries [3] -> makes {'rope': 1.0}

inputs per unit:  [3, 3, 2]
outputs per unit: [2, 1, 1]
unit of each input entry: [0, 0, 0, 1, 1, 1, 2, 2]
```

The loop kept the steelworks' three entries together, and the rope works' entries moved up by
one.

</details>

3. In `my_economy.py` you type `input_offsets=np.array([0, 4, 5], dtype=np.int64)` by mistake.
   Does `Economy` stop you? What does the farm use?

<details>
<summary>Answer</summary>

It does not stop you: the offsets start at 0, never go down and end at 5, the number of input
entries. But the farm now owns entries 0 to 3, so it uses the commodities `[0, 1, 2, 1]`, the
steelworks' steel included, and the steelworks keeps only its labour. This is the kind of mistake
[The mistake no check catches](#the-mistake-no-check-catches) describes. A script that builds the
economy with these offsets and prints the farm's input commodities prints:

```text
[0, 4, 5] builds; farm inputs: [0, 1, 2, 1]
```

</details>

## Next

[Tutorial: An economy from a spreadsheet](Tutorial-Economy-From-A-Spreadsheet).
