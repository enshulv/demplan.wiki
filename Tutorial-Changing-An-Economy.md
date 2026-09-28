# Tutorial: Changing an economy

This page changes the economy of [Building your own economy](Tutorial-Building-Your-Own-Economy): it
gives a unit a second output, derives next year's economy, and reads the message `Economy` gives
for each kind of mistake.

**Before this page:** [Tutorial: An economy from a spreadsheet](Tutorial-Economy-From-A-Spreadsheet).

## What you will learn

- Give a producing unit two outputs, and see where joint products are not accepted yet.
- Build a changed economy with `dataclasses.replace`, and say why an economy cannot be edited in
  place.
- Read a `SchemaError` message: which field, which rule, and how to fix it.

| Section | What you do | You save |
|---|---|---|
| [A unit with two outputs](#a-unit-with-two-outputs) | Give a producing unit two outputs | `joint_products.py` |
| [Next year's economy](#next-years-economy) | Derive next year's economy from this year's | `next_year.py` |
| [Validation errors and their fixes](#validation-errors-and-their-fixes) | Read an error message and fix the field it names | `broken_economy.py`, `every_mistake.py` |

Open a terminal in the `my-research` folder with the environment active. Every script imports
`my_economy.py` from [Typing it in](Tutorial-Building-Your-Own-Economy#typing-it-in).

## A unit with two outputs

A producing unit may make more than one commodity at once: a farm that makes grain and straw, a
refinery that makes petrol and diesel. These are [joint products](Glossary#joint-product). The unit
lists each output as its own [output entry](Glossary#output-entry) in the flat output arrays.

This section gives the farm of `my_economy.py` a second output, straw, and asks demplan for the
[reference solution](Glossary#reference-solution) of the result. The reference solution refuses:
the point is to see how the arrays look and where joint products are not accepted yet.

### Step 1: the output arrays on paper

As a reminder, in `my_economy.py` each unit has one output entry:

```text
output entry        0     1
output_commodity    0     1
output_coefficient  1.0   1.0
                    └ 0 ┘ └ 1 ┘
output_offsets      0     1     2
```

Now the farm makes 1 tonne of grain and 0.5 tonnes of straw per unit of activity. Straw is a new
commodity, number 3. The farm owns two output entries, the steelworks one:

| Output entry | Unit | Commodity | Coefficient |
|---|---|---|---|
| 0 | 0 farm | 0 grain | 1.0 |
| 1 | 0 farm | 3 straw | 0.5 |
| 2 | 1 steelworks | 1 steel | 1.0 |

The three steps of [How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored) give,
with the counts 2 and 1:

```text
output entry        0     1     2
output_commodity    0     3     1
output_coefficient  1.0   0.5   1.0
                    └ unit 0 ─┘ └ 1 ┘
output_offsets      0           2     3
```

So `output_offsets = [0, 2, 3]`: the farm owns output entries 0 and 1, the steelworks entry 2. The
input arrays do not change.

### Step 2: a new commodity is a new row in every commodity column

Adding straw adds a row to the commodity table. Every field with one entry per commodity grows by
one entry:

| Field | In `my_economy.py` | With straw |
|---|---|---|
| `commodity_id` | `[0, 1, 2]` | `[0, 1, 2, 3]` |
| `endowment` | `[0.0, 0.0, 1000.0]` | `[0.0, 0.0, 1000.0, 0.0]` |
| `commodity_extra["name"]` | `['grain', 'steel', 'labour']` | `['grain', 'steel', 'labour', 'straw']` |

Straw has an endowment of 0: it has to be produced, like grain and steel.

### Step 3: run it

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

What the output says:

- `output entries: 3 for 2 units`: the new economy was built without an error. It has three output
  entries, two of the farm and one of the steelworks, for two producing units.
- `...` stands for the lines of the [traceback](Glossary#traceback) between the first line and the
  last, which show where in demplan the error arose.
- The last line is the error. `ValueError` is its kind. The rest says why: the reference solution
  needs one output entry per unit, and unit 0, the farm, has 2.

### Step 4: what each line did

`with_straw = dataclasses.replace(economy, ...)` builds a new economy from `economy`, the one
`my_economy.py` built. It takes the six fields named in the call from the call, and every other
field from `economy`:

| Field | In `economy` | In `with_straw` |
|---|---|---|
| `commodity_id` | `[0, 1, 2]` | `[0, 1, 2, 3]`, from the call |
| `endowment` | `[0.0, 0.0, 1000.0]` | `[0.0, 0.0, 1000.0, 0.0]`, from the call |
| `commodity_extra["name"]` | `['grain', 'steel', 'labour']` | `['grain', 'steel', 'labour', 'straw']`, from the call |
| `output_offsets` | `[0, 1, 2]` | `[0, 2, 3]`, from the call |
| `output_commodity` | `[0, 1]` | `[0, 3, 1]`, from the call |
| `output_coefficient` | `[1.0, 1.0]` | `[1.0, 0.5, 1.0]`, from the call |
| `input_offsets` | `[0, 3, 5]` | `[0, 3, 5]`, kept |
| `input_commodity` | `[0, 1, 2, 1, 2]` | `[0, 1, 2, 1, 2]`, kept |
| `input_coefficient` | `[0.1, 0.2, 0.5, 0.1, 0.8]` | `[0.1, 0.2, 0.5, 0.1, 0.8]`, kept |
| `period`, `unit_id`, `technology_kind`, `technology_scale`, `consumer_id`, `unit_extra`, `consumer_extra` | | kept |

Reading the output entries of `with_straw` back, unit by unit, as
[`flat_arrays.py`](Tutorial-Building-Your-Own-Economy#more-units-built-with-a-loop) did:

| Unit | `output_offsets[i]`, `output_offsets[i + 1]` | Output entries | Commodities | Coefficients |
|---|---|---|---|---|
| 0 farm | 0, 2 | 0, 1 | `[0, 3]`: grain, straw | `[1.0, 0.5]` |
| 1 steelworks | 2, 3 | 2 | `[1]`: steel | `[1.0]` |

The remaining lines:

| Line | Value | What happened |
|---|---|---|
| `with_straw.n_outputs` | `3` | The number of output entries of all units together; it was 2 in `economy` |
| `with_straw.n_units` | `2` | Still two producing units |
| `MinimizeLabor(targets=..., counted=...)` | an [objective](Glossary#objective) | "Deliver at least 100 grain to consumers, with as little labour as possible" |
| `targets` | `[100.0, 0.0, 0.0, 0.0]` | One floor per commodity, four now: 100 of grain, nothing of steel, labour and straw |
| `counted` | `[2]` | The commodities whose use counts as the cost: commodity 2, labour |
| `reference_solution(with_straw, objective)` | `ValueError` | It checks that every unit has exactly one output entry, and unit 0 has 2 |

[Tutorial: Comparing with the reference solution](Tutorial-Comparing-On-dep1ex01#objectives)
explains objectives and the reference solution.

<details>
<summary>The Python in <code>joint_products.py</code>, one piece at a time</summary>

- **`dataclasses.replace(economy, commodity_id=..., ...)`** works as in
  [`my_rule.py`](Tutorial-Your-Own-Evolution-Rule#step-5-the-same-rule-with-the-cross-period-report):
  the object to copy first, then one `field=value` pair for each field to change. An `Economy` is a
  [dataclass](Glossary#dataclass), so `dataclasses.replace` works on it.
- **`MinimizeLabor(targets=..., counted=...)`** builds an objective object, as on
  [Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution#letting-demplan-solve-it). It does not compute
  anything yet; `reference_solution` reads it.
- **`reference_solution(with_straw, objective)`** would return the reference plan. Its result is not
  kept in a variable here, because the call stops with the error.

</details>

### What the tools accept

The data model accepts joint products, and some tools do not yet:

- The reference solution, `linearize` and the Leontief and Cobb-Douglas helpers in
  `demplan.tools` refuse a unit with more than one output and say so.
- `technology_margins` reads joint products when you give it a technology for them;
  [Units with two outputs](Tutorial-Bads-And-Technology-Margins#units-with-two-outputs) shows how.

Two rules for outputs: every unit has at least one output entry, and a unit lists a commodity at
most once among its outputs.

## Next year's economy

An `Economy` cannot be changed after it is built. That protects your runs: a procedure cannot alter
the economy another run will use.

To get a changed economy, build a new one with `dataclasses.replace(economy, field=new_value, ...)`.
It copies every field you do not name, puts in the ones you do, and checks the result like any new
economy.

The script below makes the economy of the next period: the period number goes up by one, and 2%
more labour is available. The other fields stay as they are. Save this as `next_year.py`:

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

The first output line is `economy`, the economy of `my_economy.py`, printed after `next_year` was
built. The second is `next_year`.

### What each line did

| Line | Value | What happened |
|---|---|---|
| `economy.period` | `0` | The period of `my_economy.py` |
| `period=economy.period + 1` | `1` | The new economy is period 1 |
| `economy.endowment` | `[0.0, 0.0, 1000.0]` | Grain, steel, labour |
| `np.array([1.0, 1.0, 1.02])` | `[1.0, 1.0, 1.02]` | One growth factor per commodity |
| `economy.endowment * np.array([1.0, 1.0, 1.02])` | `[0.0, 0.0, 1020.0]` | Each entry times the factor at the same position |

Multiplying two numpy arrays of the same length multiplies them entry by entry:

```text
economy.endowment          0.0    0.0    1000.0
times                      1.0    1.0    1.02
gives                      0.0    0.0    1020.0
```

For labour, $`1000 \times 1.02 = 1020`$. Grain and steel have an endowment of 0, so any factor
leaves them at 0.

### Before and after

Every field of the two economies:

| Field | `economy` | `next_year` |
|---|---|---|
| `period` | `0` | `1` |
| `endowment` | `[0.0, 0.0, 1000.0]` | `[0.0, 0.0, 1020.0]` |
| `commodity_id` | `[0, 1, 2]` | `[0, 1, 2]` |
| `unit_id` | `[0, 1]` | `[0, 1]` |
| `technology_kind` | `['leontief', 'leontief']` | `['leontief', 'leontief']` |
| `technology_scale` | `[1.0, 1.0]` | `[1.0, 1.0]` |
| `input_offsets` | `[0, 3, 5]` | `[0, 3, 5]` |
| `input_commodity` | `[0, 1, 2, 1, 2]` | `[0, 1, 2, 1, 2]` |
| `input_coefficient` | `[0.1, 0.2, 0.5, 0.1, 0.8]` | `[0.1, 0.2, 0.5, 0.1, 0.8]` |
| `output_offsets` | `[0, 1, 2]` | `[0, 1, 2]` |
| `output_commodity` | `[0, 1]` | `[0, 1]` |
| `output_coefficient` | `[1.0, 1.0]` | `[1.0, 1.0]` |
| `consumer_id` | `[0, 1]` | `[0, 1]` |
| `commodity_extra["name"]` | `['grain', 'steel', 'labour']` | `['grain', 'steel', 'labour']` |
| `unit_extra["name"]` | `['farm', 'steelworks']` | `['farm', 'steelworks']` |
| `consumer_extra["name"]` | `['north', 'south']` | `['north', 'south']` |

Only the two fields named in the call differ. `economy` is still period 0 with 1,000 hours of
labour: `dataclasses.replace` built a second economy and left the first as it was.

> [!NOTE]
> `economy.endowment[2] = 1020.0` does not work: the arrays inside an economy are read-only, and
> numpy raises `ValueError: assignment destination is read-only`. Copy first with
> `np.array(economy.endowment)`, change the copy, and pass it to `dataclasses.replace`.

<details>
<summary>Optional: change one number by copying first</summary>

Save this as `change_one_number.py`:

```python
import dataclasses

import numpy as np
from my_economy import economy

endowment = np.array(economy.endowment)  # a copy you are allowed to change
endowment[2] = 1020.0
changed = dataclasses.replace(economy, endowment=endowment)
print("before:", economy.endowment.tolist())
print("after: ", changed.endowment.tolist())
```

```sh
python change_one_number.py
```

```text
before: [0.0, 0.0, 1000.0]
after:  [0.0, 0.0, 1020.0]
```

`np.array(economy.endowment)` makes a new array with the same numbers, and a new array can be
changed. `endowment[2] = 1020.0` sets entry 2, labour. `dataclasses.replace` then builds an economy
with the changed copy.

</details>

## Validation errors and their fixes

When a rule is broken, building the economy stops with a `SchemaError`. Python prints a long
[traceback](Glossary#traceback); the last line is the one to read.

`Economy` stops at the first rule that is broken, so you see one message at a time. Fix it, run
again, and the next message, if any, appears.

### One error, read line by line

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

The full output is longer than shown. What its lines are:

| Part of the output | What it tells you |
|---|---|
| `Traceback (most recent call last):` | The script stopped on an error. What follows is where it happened |
| `...` | The lines left out here. The first of them names your file and the line that failed: `broken_economy.py`, line 6, the `dataclasses.replace` line. The others show the calls in between, through Python's `dataclasses.py` and ending in demplan's `economy.py`, where the rules are checked |
| `demplan.economy.SchemaError` | The kind of error: a `SchemaError`, from demplan's `economy` module |
| `endowment:` | The field that breaks a rule |
| `expected dtype float64, got int64` | What the rule wants, then what the field holds |

`float64` is the dtype of numbers with a decimal point, `int64` the dtype of whole numbers.
`np.array([0, 0, 1200])` has no decimal points, so numpy made it an int64 array. The fix is
`np.array([0.0, 0.0, 1200.0])`.

### Every message, one mistake at a time

The script below makes one mistake per line, each by changing one field of the economy of
`my_economy.py`. It tries each mistake in turn and prints the message, instead of stopping at the
first. Save it as `every_mistake.py`:

```python
import dataclasses

import numpy as np
from demplan import SchemaError
from my_economy import economy

# Each entry names a mistake and the one field of my_economy.py it changes.
mistakes = {
    "a list, not an array": dict(input_offsets=[0, 3, 5]),
    "int32 row numbers": dict(unit_id=np.array([0, 1], dtype=np.int32)),
    "row numbers with decimal points": dict(commodity_id=np.array([0.0, 1.0, 2.0])),
    "whole-number endowments": dict(endowment=np.array([0, 0, 1000])),
    "period 1.0": dict(period=1.0),
    "an endowment missing": dict(endowment=np.array([0.0, 1000.0])),
    "an input coefficient missing": dict(input_coefficient=np.array([0.1, 0.2, 0.5, 0.1])),
    "a commodity name missing": dict(commodity_extra={"name": ["grain", "steel"]}),
    "input offsets ending at 4": dict(input_offsets=np.array([0, 3, 4], dtype=np.int64)),
    "input offsets starting at 1": dict(input_offsets=np.array([1, 3, 5], dtype=np.int64)),
    "the steelworks owns no output": dict(output_offsets=np.array([0, 2, 2], dtype=np.int64)),
    "rows numbered from 1": dict(commodity_id=np.array([1, 2, 3], dtype=np.int64)),
    "commodity 3, which does not exist": dict(input_commodity=np.array([0, 1, 2, 1, 3], dtype=np.int64)),
    "an output coefficient of 0": dict(output_coefficient=np.array([1.0, 0.0])),
    "a missing number": dict(input_coefficient=np.array([0.1, 0.2, np.nan, 0.1, 0.8])),
    "an empty technology label": dict(technology_kind=["leontief", ""]),
}

for mistake, change in mistakes.items():
    try:
        dataclasses.replace(economy, **change)
    except SchemaError as error:
        print(f"{mistake}:\n    {error}")
```

```sh
python every_mistake.py
```

```text
a list, not an array:
    input_offsets: expected a numpy array, got list
int32 row numbers:
    unit_id: expected dtype int64, got int32
row numbers with decimal points:
    commodity_id: expected dtype int64, got float64
whole-number endowments:
    endowment: expected dtype float64, got int64
period 1.0:
    period: expected an integer, got float
an endowment missing:
    endowment: has 2 rows, expected 3 (one row per commodity)
an input coefficient missing:
    input_coefficient: has 4 rows, expected 5 (one row per unit input)
a commodity name missing:
    commodity_extra['name']: leading dimension is (2,), expected 3 rows (one per commodity)
input offsets ending at 4:
    input_offsets: must end at the input count 5, ends at 4
input offsets starting at 1:
    input_offsets: must start at 0, starts at 1
the steelworks owns no output:
    output_offsets: unit 1 owns no output entry, and every producing unit has at least one
rows numbered from 1:
    commodity_id: must equal the row number, found 1 at row 0
commodity 3, which does not exist:
    input_commodity: 3 at row 4 is outside the commodity range [0, 3)
an output coefficient of 0:
    output_coefficient: entry 1 (unit 1) is 0.0; an output coefficient has to be above zero
a missing number:
    input_coefficient: row 2 is not finite
an empty technology label:
    technology_kind: the label at row 1 is empty
```

Each mistake prints two lines: the name the script gave it, then, indented, the message
`Economy` gave. Every message starts with the field that breaks the rule. The messages come in
four forms, one per table below. Each table gives the mistake, the change in `every_mistake.py`
that makes it, the message after `SchemaError:`, and the fix.

As a reminder, the correct values in `my_economy.py` are: `commodity_id = [0, 1, 2]`,
`endowment = [0.0, 0.0, 1000.0]`, `input_offsets = [0, 3, 5]`,
`input_commodity = [0, 1, 2, 1, 2]`, `input_coefficient = [0.1, 0.2, 0.5, 0.1, 0.8]`,
`output_offsets = [0, 1, 2]`, `output_coefficient = [1.0, 1.0]`.

<details>
<summary>The Python in <code>every_mistake.py</code>, one piece at a time</summary>

- **`from demplan import SchemaError`** imports the kind of error `Economy` raises, so that the
  script can name it below.
- **`dict(input_offsets=[0, 3, 5])`** is a dictionary with one key, `"input_offsets"`, and its value.
  It is the same as `{"input_offsets": [0, 3, 5]}`.
- **`mistakes = {...}`** is a dictionary whose keys are the names of the mistakes and whose values
  are those one-entry dictionaries.
- **`for mistake, change in mistakes.items():`** takes the pairs one at a time, as in
  [`wiod_compare.py`](Tutorial-The-Observed-Plan#wiod_comparepy-line-by-line): `mistake` is the
  name, `change` the dictionary.
- **`dataclasses.replace(economy, **change)`** is the same as writing the pair inside the call:
  with `change = dict(period=1.0)`, it means `dataclasses.replace(economy, period=1.0)`. The two
  stars unpack the dictionary into `field=value` arguments.
- **`try:` … `except SchemaError as error:`** catches the error and goes on, as in
  [`small_mistakes.py`](Tutorial-Reading-A-Plan#what-validate-catches-and-what-it-cannot).
- **`f"{mistake}:\n    {error}"`** is an f-string. `\n` starts a new line; `{error}` is the message.
- **`np.nan`** is numpy's value for a missing number: "not a number".

</details>

### Messages of the form "expected …, got …"

The field has the wrong kind of value. The message says which kind the rule wants, then which kind
you gave.

| Mistake | Change | Message after `SchemaError:` | Fix |
|---|---|---|---|
| A Python list where an array is needed | `input_offsets=[0, 3, 5]` | `input_offsets: expected a numpy array, got list` | Wrap it: `np.array([0, 3, 5], dtype=np.int64)` |
| Whole numbers of another width, such as `dtype=np.int32` | `unit_id=np.array([0, 1], dtype=np.int32)` | `unit_id: expected dtype int64, got int32` | Use `dtype=np.int64` |
| Row numbers written with decimal points | `commodity_id=np.array([0.0, 1.0, 2.0])` | `commodity_id: expected dtype int64, got float64` | `np.array([0, 1, 2], dtype=np.int64)` |
| Whole numbers where decimals are needed | `endowment=np.array([0, 0, 1000])` | `endowment: expected dtype float64, got int64` | Write `1000.0`, not `1000` |
| `period=1.0` | `period=1.0` | `period: expected an integer, got float` | `period=1` |

`int32` and `int64` are both whole numbers, with 32 and 64 bits of room. `Economy` accepts only
`int64`.

### Messages of the form "has … rows, expected …"

The field has the wrong number of entries. The part in brackets says which table sets the number.

| Mistake | Change | Message after `SchemaError:` | Fix |
|---|---|---|---|
| A column one entry short | `endowment=np.array([0.0, 1000.0])` | `endowment: has 2 rows, expected 3 (one row per commodity)` | One entry per row of the table |
| An input coefficient missing | `input_coefficient=np.array([0.1, 0.2, 0.5, 0.1])` | `input_coefficient: has 4 rows, expected 5 (one row per unit input)` | `input_commodity` and `input_coefficient` have the same length |
| A label list one short | `commodity_extra={"name": ["grain", "steel"]}` | `commodity_extra['name']: leading dimension is (2,), expected 3 rows (one per commodity)` | One label per row |

- `endowment` needs one entry per commodity. There are 3 commodities, and the array has 2.
- `input_coefficient` needs one entry per input entry, the length of `input_commodity`: 5. "Unit
  input" is the message's word for an input entry.
- For an `extra` array the message says `leading dimension is (2,)`. That is numpy's way of writing
  the length of the array, 2.

### Messages about offsets

The offsets break one of the four rules of
[Step 3: the offsets mark where each block starts](Tutorial-How-An-Economy-Is-Stored#step-3-the-offsets-mark-where-each-block-starts):
start at 0, one entry more than there are units, never go down, end at the number of entries.

| Mistake | Change | Message after `SchemaError:` | Fix |
|---|---|---|---|
| Offsets that do not end at the number of inputs | `input_offsets=np.array([0, 3, 4], dtype=np.int64)` | `input_offsets: must end at the input count 5, ends at 4` | The last offset is the length of `input_commodity` |
| Offsets that do not start at 0 | `input_offsets=np.array([1, 3, 5], dtype=np.int64)` | `input_offsets: must start at 0, starts at 1` | The first offset is 0 |
| A unit with no output | `output_offsets=np.array([0, 2, 2], dtype=np.int64)` | `output_offsets: unit 1 owns no output entry, and every producing unit has at least one` | Give every unit an output entry |

- `input_offsets` ending at 4 would give the steelworks entries 3 up to, but not including, 4: only
  one of its two inputs. The input arrays have 5 entries, so the last offset has to be 5.
- With `output_offsets = [0, 2, 2]`, unit 1 owns the output entries from 2 up to, but not
  including, 2: none. The farm would own both output entries.

### Messages that point at one row

One value is wrong. The message names its position: "row 4" or "entry 1" is the position in the
array, counted from 0, so `input_commodity[4]` is the value to look at.

| Mistake | Change | Message after `SchemaError:` | Fix |
|---|---|---|---|
| Row numbers starting at 1 | `commodity_id=np.array([1, 2, 3], dtype=np.int64)` | `commodity_id: must equal the row number, found 1 at row 0` | Number rows from 0 |
| An input naming a commodity that does not exist | `input_commodity=np.array([0, 1, 2, 1, 3], dtype=np.int64)` | `input_commodity: 3 at row 4 is outside the commodity range [0, 3)` | Commodity numbers run from 0 to the number of commodities minus 1 |
| An output coefficient of 0 | `output_coefficient=np.array([1.0, 0.0])` | `output_coefficient: entry 1 (unit 1) is 0.0; an output coefficient has to be above zero` | Every output coefficient is above zero; leave out an output the unit does not deliver |
| A missing number (`nan`) in a coefficient | `input_coefficient=np.array([0.1, 0.2, np.nan, 0.1, 0.8])` | `input_coefficient: row 2 is not finite` | Fill in the value |
| An empty technology label | `technology_kind=["leontief", ""]` | `technology_kind: the label at row 1 is empty` | Every unit needs a label |

- `found 1 at row 0`: `commodity_id[0]` should be 0, its row number, and is 1.
- `3 at row 4`: `input_commodity[4]`, the steelworks' second input, is 3. `[0, 3)` means from 0 up
  to, but not including, 3: the commodities 0, 1 and 2. Commodity 3 does not exist.
- `entry 1 (unit 1)`: `output_coefficient[1]`, which belongs to unit 1, the steelworks, is 0.0.
- `row 2 is not finite`: `input_coefficient[2]`, the farm's labour, is `nan`, a missing number.
- `the label at row 1`: `technology_kind[1]`, the steelworks' label, is empty.

### A field left out

Forgetting a field altogether gives a Python `TypeError` that lists the missing names, for example
`Economy.__init__() missing 11 required positional arguments: 'endowment', 'unit_id', ...`.

That message comes from Python, not from demplan: `Economy(...)` was called without some of the
fields it needs. Here only `period` and `commodity_id` were given, so the 11 other fields from
`endowment` to `consumer_id` are missing. Add each field the message names.

[Reference: Errors](Reference-Errors) lists every message the library can raise.

## Key points

- A unit with joint products lists each output as its own output entry, so `output_offsets` gives it
  more than one.
- The reference solution, `linearize` and the Leontief and Cobb-Douglas helpers refuse a unit with
  more than one output and say so.
- An `Economy` cannot be changed after it is built. `dataclasses.replace` builds a new one with the
  fields you name and checks it again.
- A `SchemaError` names the field first, then what the rule wants and what the field holds.
- `Economy` stops at the first broken rule, so you fix one message at a time.

## Exercises

1. Change `next_year.py` so that labour grows by 5% instead of 2%. What does the second line print?

<details>
<summary>Answer</summary>

Change the factor array to `np.array([1.0, 1.0, 1.05])`. The script prints:

```text
period 0 endowment [0.0, 0.0, 1000.0]
period 1 endowment [0.0, 0.0, 1050.0]
```

</details>

2. You pass `input_offsets=np.array([0, 3, 6], dtype=np.int64)` to `dataclasses.replace`. Which
   rule does it break, and what does the message say?

<details>
<summary>Answer</summary>

The last offset has to be the number of input entries, 5, as in
[Messages about offsets](#messages-about-offsets). A script that tries the change inside `try:` …
`except SchemaError as error:`, as `every_mistake.py` does, and prints the offsets before the
message, prints:

```text
[0, 3, 6] SchemaError: input_offsets: must end at the input count 5, ends at 6
```

</details>

3. The farm makes grain, straw and chaff, the steelworks steel. What is `output_offsets`?

<details>
<summary>Answer</summary>

The output counts are 3 and 1, so `output_offsets` is `[0, 3, 4]`: the farm owns output entries 0,
1 and 2, the steelworks entry 3.

</details>

## Next

[Tutorial: Writing your own procedure](Tutorial-Writing-Your-Own-Procedure).
