# Tutorial: How an economy is stored

dep1ex01 has 30,000 producing units, too many to look at one by one. This page uses an economy
small enough to write on paper, with three commodities and two producing units, and shows how
demplan stores what each unit uses and makes.

No script and no data file are needed: a pen and paper are enough. The next pages build on this
one. [Reading a plan](Tutorial-Reading-A-Plan) lines a plan's numbers up with the arrays of this
page, and [Building your own economy](Tutorial-Building-Your-Own-Economy) types the same economy
into a script.

**Before this page:** [Tutorial: Rounds and settings](Tutorial-Rounds-And-Settings).

## What you will learn

- Describe a small economy as three tables: commodities, producing units and consumer units.
- Write what each unit uses as one row per input entry, and what it makes as one row per output
  entry.
- Compute an offsets array, and read from it which entries belong to which unit.
- Explain why the entries of one unit have to sit next to each other.

The sections of this page:

| Section | What it shows |
|---|---|
| [The economy on paper](#the-economy-on-paper) | The example economy: grain, steel and labour; a farm and a steelworks |
| [How inputs and outputs are stored](#how-inputs-and-outputs-are-stored) | The six fields that hold what each unit uses and makes, built in three steps |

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
want: that is a question for the procedure you write on
[Writing your own procedure](Tutorial-Writing-Your-Own-Procedure).

## How inputs and outputs are stored

This section explains the six fields that hold what each producing unit uses and makes. They are
the least familiar part of an `Economy`, and the pages that follow rely on them: a plan lines its
numbers up with them, and a script that builds an economy has to type them in.

| Field | What it holds |
|---|---|
| `input_commodity` | Which commodity each input is |
| `input_coefficient` | How much of it the unit uses per unit of its output |
| `input_offsets` | Where each unit's inputs start |
| `output_commodity` | Which commodity each output is |
| `output_coefficient` | How much of it the unit makes per unit of activity |
| `output_offsets` | Where each unit's outputs start |

The explanation below uses the economy from the tables above. As a reminder:

- Commodities: 0 grain, 1 steel, 2 labour.
- Producing unit 0, the farm, uses 0.1 grain, 0.2 steel and 0.5 labour for each tonne of grain.
- Producing unit 1, the steelworks, uses 0.1 steel and 0.8 labour for each tonne of steel.

### Why there is no table with one row per unit

On paper, the natural layout is one row per unit, with its inputs written across:

| Unit | Inputs |
|---|---|
| 0 farm | grain 0.1, steel 0.2, labour 0.5 |
| 1 steelworks | steel 0.1, labour 0.8 |

The farm's row has three inputs and the steelworks' row has two. A numpy array is a rectangle:
every row must have the same length. The rows above cannot be stored in one array as they are.

demplan solves this by writing **one row per input** instead of one row per unit. Each such row is
called an input entry: one unit, one commodity it uses, and the amount. "The farm uses 0.2 steel"
is one input entry.

### Step 1: write one row per input entry

The same information, with one row per input entry:

| Input entry | Unit | Commodity | Coefficient |
|---|---|---|---|
| 0 | 0 farm | 0 grain | 0.1 |
| 1 | 0 farm | 1 steel | 0.2 |
| 2 | 0 farm | 2 labour | 0.5 |
| 3 | 1 steelworks | 1 steel | 0.1 |
| 4 | 1 steelworks | 2 labour | 0.8 |

Two rules for the order of the rows:

1. All entries of one unit sit next to each other. The farm's three entries come first, together;
   then the steelworks' two entries, together.
2. The units come in order of their number: unit 0, then unit 1, then unit 2, and so on.

Within one unit, the order of its entries does not matter. The farm could list labour first.

### Step 2: two columns become two arrays

The `Commodity` column and the `Coefficient` column of that table, read from top to bottom,
become two arrays:

```python
input_commodity = np.array([0, 1, 2, 1, 2], dtype=np.int64)
input_coefficient = np.array([0.1, 0.2, 0.5, 0.1, 0.8])
```

`np.array([...])` makes a [numpy](Glossary#numpy) array from the numbers in the brackets, and
`dtype=np.int64` says that they are whole numbers, as commodity numbers are. You meet both again
when you type an economy in on [Building your own economy](Tutorial-Building-Your-Own-Economy).

Position 0 of both arrays is input entry 0 (the farm uses 0.1 grain), position 1 is input entry 1
(the farm uses 0.2 steel), and so on. The two arrays always have the same length: the number of
input entries, 5 here.

The `Unit` column is not stored. Because rule 1 keeps each unit's entries together, it is enough
to record where each unit's block of entries starts. That is the third array.

### Step 3: the offsets mark where each block starts

To compute `input_offsets`:

1. Count the entries of each unit: the farm has 3, the steelworks has 2.
2. Start with 0.
3. Add each count to the previous number: $`0 + 3 = 3`$, then $`3 + 2 = 5`$.

The result is `input_offsets = [0, 3, 5]`. In a picture:

```text
input entry         0     1     2     3     4
input_commodity     0     1     2     1     2
input_coefficient   0.1   0.2   0.5   0.1   0.8
                    └─── unit 0 ────┘ └ unit 1 ─┘
input_offsets       0                 3           5
```

Each offset stands at the left edge of a unit's block. The last offset, 5, stands just after the
last entry, and is the total number of entries.

To find the entries of unit $`i`$, read two neighbouring offsets: `input_offsets[i]` and
`input_offsets[i + 1]`. The unit owns the entries from the first number up to, but not including,
the second:

| Unit $`i`$ | `input_offsets[i]` | `input_offsets[i + 1]` | Owns input entries | Number of inputs |
|---|---|---|---|---|
| 0 farm | 0 | 3 | 0, 1, 2 | $`3 - 0 = 3`$ |
| 1 steelworks | 3 | 5 | 3, 4 | $`5 - 3 = 2`$ |

"Up to, but not including" is the way Python cuts a piece out of an array, called a slice:
`input_commodity[0:3]` is `[0, 1, 2]`, the farm's three commodities, and `input_commodity[3:5]` is
`[1, 2]`, the steelworks' two. So two neighbouring offsets can be used directly as the start and the
end of a slice.

Because of how it is built, every offsets array:

- starts at 0;
- has one entry more than there are units: 3 entries for 2 units;
- never goes down from one entry to the next;
- ends at the number of input entries, the length of `input_commodity`.

`Economy` checks all four and names the one that fails; see
[Validation errors and their fixes](Tutorial-Changing-An-Economy#validation-errors-and-their-fixes).

### Outputs are stored the same way

What a unit makes is stored in three arrays built exactly like the three input arrays. Each row is
an output entry: one unit, one commodity it makes, and the amount per unit of activity.

In this economy each unit makes one commodity:

| Output entry | Unit | Commodity | Coefficient |
|---|---|---|---|
| 0 | 0 farm | 0 grain | 1.0 |
| 1 | 1 steelworks | 1 steel | 1.0 |

The same three steps give:

- `output_commodity = [0, 1]`
- `output_coefficient = [1.0, 1.0]`
- `output_offsets = [0, 1, 2]`: each unit owns one output entry, so each count is 1.

A coefficient of 1.0 means the unit's activity is measured in units of what it makes: one unit of
activity of the farm is one tonne of grain.

The input arrays and the output arrays are independent of each other. They share only the unit
numbers: the farm is unit 0 in both, and owns input entries 0 to 2 and output entry 0.

## Key points

- An economy holds one row per commodity, per producing unit and per consumer unit, each numbered
  from 0.
- What the units use is stored as one row per input entry: `input_commodity` says which commodity,
  `input_coefficient` how much per unit of output.
- `input_offsets` says where each unit's block of entries starts. Unit $`i`$ owns the entries from
  `input_offsets[i]` up to, but not including, `input_offsets[i + 1]`.
- The entries of one unit sit next to each other, and the units come in order. Nothing else
  records which unit an entry belongs to.
- Outputs are stored the same way, in `output_commodity`, `output_coefficient` and
  `output_offsets`.

## Exercises

1. Three units have 2, 4 and 1 inputs. What is `input_offsets`, and which input entries does the
   second unit, unit 1, own?

<details>
<summary>Answer</summary>

Start with 0 and add each count: $`0`$, $`0 + 2 = 2`$, $`2 + 4 = 6`$, $`6 + 1 = 7`$. So
`input_offsets` is `[0, 2, 6, 7]`. Unit 1 owns the entries from `input_offsets[1]` up to, but not
including, `input_offsets[2]`: entries 2, 3, 4 and 5. The last offset, 7, is the number of input
entries.

</details>

2. An economy has `input_offsets = [0, 3, 6, 8]`. How many inputs does unit 2 have, and which
   entries are they?

<details>
<summary>Answer</summary>

Read two neighbouring offsets: `input_offsets[2]` is 6 and `input_offsets[3]` is 8, so unit 2 owns
entries 6 and 7, $`8 - 6 = 2`$ inputs. (This is the economy of
[Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution), where unit
2 is the steelworks.)

</details>

3. You list the steelworks' labour before its steel. Which of the three input arrays change, and
   which stays the same?

<details>
<summary>Answer</summary>

Within one unit the order of its entries does not matter, as long as the unit's entries stay
together. Entries 3 and 4 swap:

- `input_commodity` becomes `[0, 1, 2, 2, 1]`;
- `input_coefficient` becomes `[0.1, 0.2, 0.5, 0.8, 0.1]`;
- `input_offsets` stays `[0, 3, 5]`: the steelworks still has two entries, starting at entry 3.

</details>

## Next

[Tutorial: Reading a plan](Tutorial-Reading-A-Plan).
