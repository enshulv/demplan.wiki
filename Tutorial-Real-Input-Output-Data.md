# Tutorial: Real input-output data

This page explains what an input-output table is, on a table with three industries that you work through by hand, and how demplan turns such a table into an economy. It then introduces the 2016 release of the World Input-Output Database ([WIOD](Glossary#wiod)) and downloads it. The next two pages load it: [Loading WIOD](Tutorial-Loading-WIOD) reads one year into an economy, and [The observed plan](Tutorial-The-Observed-Plan) reads the table's flows as a plan.

**Before this page:** [Tutorial: Your own evolution rule](Tutorial-Your-Own-Evolution-Rule).

## What you will learn

- Read an input-output table: rows as sellers, columns as buyers, final demand and gross output.
- Compute input coefficients by hand: each purchase divided by the buyer's gross output.
- Lay the coefficients out as the input entries of an `Economy`, and build it in a script.
- Download the WIOD 2016 release, and say what it covers and how to cite it.

| Section | What you do | You save |
|---|---|---|
| [Input-output tables, starting small](#input-output-tables-starting-small) | Read a three-industry table, compute its input coefficients by hand, and turn them into an economy | `io_table_by_hand.py` |
| [What the WIOD 2016 release is](#what-the-wiod-2016-release-is) | What the release covers, its licence and how to cite it | |
| [Downloading the release](#downloading-the-release) | Download three files with your web browser | |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in [Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). Each script below is complete: create it, save it in the `my-research` folder and run it with `python <name>.py`.

You need about 1 GB of free disk space and a web browser for the download at the end of this page. The script of this page, `io_table_by_hand.py`, reads no data file. You can run it before you download anything.

## Input-output tables, starting small

The WIOD table for one year has 2,464 industries. Before you load it, this section works through a table with three. It takes the same steps demplan takes with the real table, by hand:

1. read the table;
2. divide each purchase by the buyer's gross output, which gives the input coefficients;
3. lay the coefficients out as the arrays of an `Economy`;
4. do steps 1 to 3 again in a short script.

### Step 1: a table with three industries

An input-output table records, for one year, who sold how much to whom. Here is one for an imaginary economy with three industries: farming, manufacturing and services. The values are millions of US dollars.

| Sold by ↓ / bought by → | Farming | Manufacturing | Services | Final demand | Gross output |
|---|---|---|---|---|---|
| Farming | 10 | 40 | 0 | 50 | 100 |
| Manufacturing | 20 | 50 | 30 | 100 | 200 |
| Services | 5 | 30 | 20 | 45 | 100 |
| Value added | 65 | 80 | 50 | | |
| Gross output | 100 | 200 | 100 | | |

How to read it:

- **A row is one industry as a seller.** The manufacturing row says: manufacturing sold 20 to farming, 50 to manufacturing itself, 30 to services and 100 to final demand.
- **A column is one industry as a buyer.** The farming column says: to produce, farming bought 10 from farming, 20 from manufacturing and 5 from services.
- **Final demand** is what went to final use instead of to another industry: households, government, investment and so on.
- **Gross output** is the value of everything an industry produced in the year. Along a row it is everything the industry sold. For farming: $`10 + 40 + 0 + 50 = 100`$.
- **Value added** is what is left of an industry's gross output after its purchases from industries. For farming: $`100 - (10 + 20 + 5) = 65`$. So in this table each column, value added included, also adds up to gross output.

One cell, read in full: row manufacturing, column farming holds 20. Farming bought 20 million US$ of manufactured goods.

In formulas, write $`z_{ij}`$ for the purchase in row $`i`$, column $`j`$: what industry $`i`$ sold to industry $`j`$. Write $`f_i`$ for industry $`i`$'s final demand and $`x_i`$ for its gross output. Then each row says

```math
x_i = \sum_{j} z_{ij} + f_i
```

For manufacturing, $`i`$ is the second row: $`x = 20 + 50 + 30 + 100 = 200`$.

### Step 2: input coefficients, by hand

The table says how much farming bought in total. A plan needs something else: how much farming needs **per unit of its output**. Only then can it ask what farming would need if it produced 120 instead of 100.

That ratio is the [input coefficient](Glossary#input-output-coefficient). It is the purchase divided by the gross output of the industry that **buys**, the total of the column:

```math
a_{ij} = \frac{z_{ij}}{x_j}
```

The farming column, worked out. Farming's gross output is 100:

| Farming bought from | Purchase $`z_{ij}`$ | Divided by farming's gross output | Input coefficient $`a_{ij}`$ |
|---|---|---|---|
| Farming | 10 | 100 | 0.10 |
| Manufacturing | 20 | 100 | 0.20 |
| Services | 5 | 100 | 0.05 |

So farming uses 0.20 million US$ of manufactured goods for each million US$ of its own output.

The other two columns go the same way. Manufacturing divides by its gross output, 200; services divides by 100:

| Sold by ↓ / bought by → | Farming (÷ 100) | Manufacturing (÷ 200) | Services (÷ 100) |
|---|---|---|---|
| Farming | 0.10 | 0.20 | 0 |
| Manufacturing | 0.20 | 0.25 | 0.30 |
| Services | 0.05 | 0.15 | 0.20 |

For example, manufacturing buys from manufacturing $`50 / 200 = 0.25`$.

Every unit in this page has [Leontief technology](Glossary#leontief-technology): fixed input coefficients, no substitution between inputs. A unit then uses each input in proportion to its output:

```math
\text{input used} = a_{ij} \times x_j
```

Multiplying back gives the table again: $`0.20 \times 100 = 20`$. If farming produced 120 instead, it would use $`0.20 \times 120 = 24`$ of manufactured goods.

Value added has no coefficient in this list: it is not bought from any industry. For the WIOD table, demplan keeps each unit's value added as a separate number next to the unit, as [How the table becomes an economy](Tutorial-Loading-WIOD#how-the-table-becomes-an-economy) shows.

### Step 3: from coefficients to input entries

demplan does not store the coefficients as a grid. It stores them as input entries, the layout of [How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored). This step applies that layout to the three industries.

Each industry becomes one **producing unit** that makes one **commodity**. As a reminder of the numbering:

- Commodities: 0 farming products, 1 manufactured goods, 2 services.
- Producing units: 0 farming, 1 manufacturing, 2 services. Unit 0 makes commodity 0, and so on.

Now write one row per **input entry**: one unit (the buyer, a column of the grid), one commodity it uses (the seller, a row of the grid) and its coefficient. Go through the columns one after another, and leave out the zero:

| Input entry | Unit (buyer) | Commodity (seller) | Coefficient |
|---|---|---|---|
| 0 | 0 farming | 0 farming | 0.10 |
| 1 | 0 farming | 1 manufacturing | 0.20 |
| 2 | 0 farming | 2 services | 0.05 |
| 3 | 1 manufacturing | 0 farming | 0.20 |
| 4 | 1 manufacturing | 1 manufacturing | 0.25 |
| 5 | 1 manufacturing | 2 services | 0.15 |
| 6 | 2 services | 1 manufacturing | 0.30 |
| 7 | 2 services | 2 services | 0.20 |

Services buys nothing from farming, so it has no entry for farming. The three units now have 3, 3 and 2 entries, which give the three arrays:

- `input_commodity` is the Commodity column read from top to bottom: `[0, 1, 2, 0, 1, 2, 1, 2]`.
- `input_coefficient` is the Coefficient column: `[0.1, 0.2, 0.05, 0.2, 0.25, 0.15, 0.3, 0.2]`.
- `input_offsets` says where each unit's block of entries starts. Count each unit's entries (3, 3, 2), start with 0 and keep adding: $`0`$, $`0 + 3 = 3`$, $`3 + 3 = 6`$, $`6 + 2 = 8`$. So `input_offsets` is `[0, 3, 6, 8]`.

In a picture:

```text
input entry         0     1     2     3     4     5     6     7
input_commodity     0     1     2     0     1     2     1     2
input_coefficient   0.1   0.2   0.05  0.2   0.25  0.15  0.3   0.2
                    └─── unit 0 ────┘ └─── unit 1 ────┘ └ unit 2 ─┘
input_offsets       0                 3                 6           8
```

As a reminder, unit $`i`$ owns the entries from `input_offsets[i]` up to, but not including, `input_offsets[i + 1]`:

| Unit $`i`$ | `input_offsets[i]` | `input_offsets[i + 1]` | Owns input entries | Number of inputs |
|---|---|---|---|---|
| 0 farming | 0 | 3 | 0, 1, 2 | $`3 - 0 = 3`$ |
| 1 manufacturing | 3 | 6 | 3, 4, 5 | $`6 - 3 = 3`$ |
| 2 services | 6 | 8 | 6, 7 | $`8 - 6 = 2`$ |

As a slice, `input_commodity[6:8]` is `[1, 2]`, the two commodities services buys.

What each unit makes is stored the same way, in `output_commodity`, `output_coefficient` and `output_offsets`. Here each unit makes one commodity, so:

- `output_commodity` is `[0, 1, 2]`;
- `output_coefficient` is `[1.0, 1.0, 1.0]`: one unit of a unit's activity is one million US$ of its output;
- `output_offsets` is `[0, 1, 2, 3]`: each unit owns one output entry.

### Step 4: the same steps in a script

`io_table_by_hand.py` types the table in, computes gross output and the input coefficients, builds the three input arrays with a loop, builds an `Economy` from them, and multiplies each coefficient back by gross output to check that the table's purchases come back. Save this as `io_table_by_hand.py`:

```python
import numpy as np
from demplan import LEONTIEF, Economy

industries = ["farming", "manufacturing", "services"]

# Intermediate purchases, million US$.
# Row: the industry that sells. Column: the industry that buys.
purchases = np.array([
    [10.0, 40.0, 0.0],
    [20.0, 50.0, 30.0],
    [5.0, 30.0, 20.0],
])
final_demand = np.array([50.0, 100.0, 45.0])

# Gross output: everything an industry sells, to industries and to final demand.
gross_output = purchases.sum(axis=1) + final_demand
print("gross output:", gross_output.tolist())

# Input coefficient: each purchase divided by the gross output of the industry that buys.
coefficients = purchases / gross_output
print("input coefficients, row = seller, column = buyer:")
print(coefficients)

# Each column becomes the input entries of one producing unit. Zero purchases are left out.
input_offsets, input_commodity, input_coefficient = [0], [], []
for buyer in range(3):
    for seller in range(3):
        if purchases[seller, buyer] > 0.0:
            input_commodity.append(seller)
            input_coefficient.append(float(coefficients[seller, buyer]))
    input_offsets.append(len(input_commodity))
print("input_offsets:    ", input_offsets)
print("input_commodity:  ", input_commodity)
print("input_coefficient:", input_coefficient)

economy = Economy(
    period=0,
    commodity_id=np.arange(3, dtype=np.int64),
    endowment=np.zeros(3),
    unit_id=np.arange(3, dtype=np.int64),
    technology_kind=[LEONTIEF] * 3,
    technology_scale=np.ones(3),
    input_offsets=np.array(input_offsets, dtype=np.int64),
    input_commodity=np.array(input_commodity, dtype=np.int64),
    input_coefficient=np.array(input_coefficient),
    output_offsets=np.arange(4, dtype=np.int64),
    output_commodity=np.arange(3, dtype=np.int64),
    output_coefficient=np.ones(3),
    consumer_id=np.arange(1, dtype=np.int64),
)

# Reading it back: coefficient times the buyer's gross output is the purchase again.
for unit in range(economy.n_units):
    window = economy.inputs_of(unit)
    for seller, a in zip(economy.input_commodity[window], economy.input_coefficient[window]):
        x = gross_output[unit]
        print(f"{industries[unit]} buys {industries[seller]}: {a:.2f} x {x:.0f} = {a * x:.0f}")
```

```sh
python io_table_by_hand.py
```

```text
gross output: [100.0, 200.0, 100.0]
input coefficients, row = seller, column = buyer:
[[0.1  0.2  0.  ]
 [0.2  0.25 0.3 ]
 [0.05 0.15 0.2 ]]
input_offsets:     [0, 3, 6, 8]
input_commodity:   [0, 1, 2, 0, 1, 2, 1, 2]
input_coefficient: [0.1, 0.2, 0.05, 0.2, 0.25, 0.15, 0.3, 0.2]
farming buys farming: 0.10 x 100 = 10
farming buys manufacturing: 0.20 x 100 = 20
farming buys services: 0.05 x 100 = 5
manufacturing buys farming: 0.20 x 200 = 40
manufacturing buys manufacturing: 0.25 x 200 = 50
manufacturing buys services: 0.15 x 200 = 30
services buys manufacturing: 0.30 x 100 = 30
services buys services: 0.20 x 100 = 20
```

Read the output against Steps 1 to 3:

- **Line 1** is the Gross output column of Step 1: 100, 200 and 100.
- **Lines 2 to 5** are the grid of coefficients from Step 2. numpy prints 0 as `0.` and pads the numbers so the columns line up.
- **Lines 6 to 8** are the three arrays of Step 3, the same numbers as the picture.
- **The last eight lines** take each input entry, multiply its coefficient by the buyer's gross output, and get back the eight purchases of the table that are not zero. The zero, farming sold to services, has no entry and no line.

The rest of this step goes through the script part by part, with the value each line produces.

#### The table as two arrays

```python
purchases = np.array([
    [10.0, 40.0, 0.0],
    [20.0, 50.0, 30.0],
    [5.0, 30.0, 20.0],
])
final_demand = np.array([50.0, 100.0, 45.0])
```

`purchases` holds the nine purchases of the grid in Step 1, one inner list per row. `final_demand` holds the Final demand column.

| Expression | Value | What it means |
|---|---|---|
| `purchases.shape` | `(3, 3)` | 3 rows and 3 columns |
| `purchases[1, 0]` | `20.0` | Row 1 (manufacturing sells), column 0 (farming buys) |
| `purchases[0, 2]` | `0.0` | Row 0 (farming sells), column 2 (services buys): nothing |

Rows and columns count from 0, like commodities and units.

#### Gross output

```python
gross_output = purchases.sum(axis=1) + final_demand
```

| Expression | Value | What happened |
|---|---|---|
| `purchases.sum(axis=1)` | `array([ 50., 100.,  55.])` | Each row added up: what each industry sold to industries. Farming: $`10 + 40 + 0 = 50`$ |
| `... + final_demand` | `array([100., 200., 100.])` | `[50.0, 100.0, 45.0]` added entry by entry |
| `gross_output.tolist()` | `[100.0, 200.0, 100.0]` | The same numbers as a plain list, for printing |

This is the formula $`x_i = \sum_{j} z_{ij} + f_i`$ of Step 1, for all three rows at once.

#### The coefficients

```python
coefficients = purchases / gross_output
```

`purchases` has 3 columns and `gross_output` has 3 numbers. numpy divides the first column by the first number, the second column by the second, and the third column by the third. That is Step 2: each purchase divided by the gross output of the industry that buys.

| Expression | Value | Worked out |
|---|---|---|
| `coefficients[0, 0]` | `0.1` | $`10 / 100`$ |
| `coefficients[2, 0]` | `0.05` | $`5 / 100`$ |
| `coefficients[1, 1]` | `0.25` | $`50 / 200`$ |
| `coefficients[1, 2]` | `0.3` | $`30 / 100`$ |

#### The loop that builds the input arrays

```python
input_offsets, input_commodity, input_coefficient = [0], [], []
for buyer in range(3):
    for seller in range(3):
        if purchases[seller, buyer] > 0.0:
            input_commodity.append(seller)
            input_coefficient.append(float(coefficients[seller, buyer]))
    input_offsets.append(len(input_commodity))
```

This does Step 3. It starts with `input_offsets = [0]` and two empty lists. The outer loop takes the columns one at a time: `buyer` is 0, then 1, then 2, and each buyer is one producing unit. For each buyer, the inner loop goes down the rows: `seller` is 0, 1, 2. A purchase above zero becomes one input entry. When a column is done, the number of entries so far is appended to `input_offsets`.

Every pass of the inner loop:

| `buyer` | `seller` | `purchases[seller, buyer]` | Entry added? | `input_commodity` afterwards |
|---|---|---|---|---|
| 0 | 0 | 10.0 | yes | `[0]` |
| 0 | 1 | 20.0 | yes | `[0, 1]` |
| 0 | 2 | 5.0 | yes | `[0, 1, 2]` |
| 1 | 0 | 40.0 | yes | `[0, 1, 2, 0]` |
| 1 | 1 | 50.0 | yes | `[0, 1, 2, 0, 1]` |
| 1 | 2 | 30.0 | yes | `[0, 1, 2, 0, 1, 2]` |
| 2 | 0 | 0.0 | **no** | `[0, 1, 2, 0, 1, 2]` |
| 2 | 1 | 30.0 | yes | `[0, 1, 2, 0, 1, 2, 1]` |
| 2 | 2 | 20.0 | yes | `[0, 1, 2, 0, 1, 2, 1, 2]` |

The three lists after each buyer:

| After buyer | `input_commodity` | `input_coefficient` | `input_offsets` |
|---|---|---|---|
| (start) | `[]` | `[]` | `[0]` |
| 0 farming | `[0, 1, 2]` | `[0.1, 0.2, 0.05]` | `[0, 3]` |
| 1 manufacturing | `[0, 1, 2, 0, 1, 2]` | `[0.1, 0.2, 0.05, 0.2, 0.25, 0.15]` | `[0, 3, 6]` |
| 2 services | `[0, 1, 2, 0, 1, 2, 1, 2]` | `[0.1, 0.2, 0.05, 0.2, 0.25, 0.15, 0.3, 0.2]` | `[0, 3, 6, 8]` |

The loop finishes one buyer before it starts the next, so each unit's entries end up next to each other, as Step 3 requires.

#### Building the economy

`Economy(...)` takes every field of the economy by name. It checks every rule of the data model as it builds the economy, so if the script gets past this line, the economy is valid.

| Argument | Value here | What it says |
|---|---|---|
| `period` | `0` | This is period 0 |
| `commodity_id` | `np.arange(3, dtype=np.int64)`, which is `[0, 1, 2]` | Three commodities, numbered 0 to 2 |
| `endowment` | `np.zeros(3)`, which is `[0., 0., 0.]` | Nothing is available without being produced: this small table has no labour |
| `unit_id` | `[0, 1, 2]` | Three producing units |
| `technology_kind` | `['leontief', 'leontief', 'leontief']` | Every unit has Leontief technology |
| `technology_scale` | `[1., 1., 1.]` | One number per unit; Leontief does not read it |
| `input_offsets`, `input_commodity`, `input_coefficient` | The three lists the loop built, turned into arrays | Step 3 |
| `output_offsets` | `np.arange(4, dtype=np.int64)`, which is `[0, 1, 2, 3]` | Each unit owns one output entry |
| `output_commodity` | `[0, 1, 2]` | Unit 0 makes commodity 0, and so on |
| `output_coefficient` | `np.ones(3)`, which is `[1., 1., 1.]` | One unit of activity makes one unit of output |
| `consumer_id` | `np.arange(1, dtype=np.int64)`, which is `[0]` | One consumer unit, standing for the final-demand column |

#### Reading it back

```python
for unit in range(economy.n_units):
    window = economy.inputs_of(unit)
    for seller, a in zip(economy.input_commodity[window], economy.input_coefficient[window]):
        x = gross_output[unit]
        print(f"{industries[unit]} buys {industries[seller]}: {a:.2f} x {x:.0f} = {a * x:.0f}")
```

`economy.n_units` is 3, so the outer loop runs with `unit` equal to 0, 1 and 2. `economy.inputs_of(unit)` reads two neighbouring offsets and returns the unit's slice. The values in the first pass, `unit` equal to 0 (farming):

| Line | Value when `unit` is 0 | What happened |
|---|---|---|
| `window = economy.inputs_of(unit)` | `slice(0, 3, None)` | `input_offsets[0]` is 0 and `input_offsets[1]` is 3 |
| `economy.input_commodity[window]` | `array([0, 1, 2])` | Entries 0, 1, 2 |
| `economy.input_coefficient[window]` | `array([0.1 , 0.2 , 0.05])` | Entries 0, 1, 2 |
| `x = gross_output[unit]` | `100.0` | Farming's gross output |
| first `print` | `farming buys farming: 0.10 x 100 = 10` | `seller` 0, `a` 0.1 |

The last pass, with `unit` equal to 2 (services), reads `slice(6, 8, None)`, entries 6 and 7, and prints the last two lines of the output. This inner loop works like the loop over unit 0's inputs in [`one_unit.py`](Tutorial-Reading-The-dep1ex01-Plan#the-producing-unit-line-by-line).

<details>
<summary>The Python in <code>io_table_by_hand.py</code>, one piece at a time</summary>

- **`["farming", "manufacturing", "services"]`** is a list. `industries[0]` is `"farming"`.
- **`.sum(axis=1)`** adds along each row; `axis=0` would add down each column.
- **`/`** between two arrays works entry by entry, as `+` does in [`balance_by_hand.py`](Tutorial-The-Difference-Report#supply-minus-use-rebuilt-by-hand).
- **`for buyer in range(3):`** runs the indented lines below it three times, with `buyer` equal to 0, 1 and 2. A loop inside a loop runs completely for each pass of the outer one.
- **`.append(x)`** adds `x` to the end of a list.
- **`float(...)`** turns numpy's number into a plain Python number, so the list prints as `0.1` and not as `np.float64(0.1)`.
- **`a, b, c = [0], [], []`** gives three names three values at once.
- **`np.arange(3, dtype=np.int64)`** is `[0, 1, 2]`. **`np.zeros(3)`** and **`np.ones(3)`** are three zeros and three ones.
- **`[LEONTIEF] * 3`** is a list with `LEONTIEF` repeated three times.
- **`:.0f`** in an f-string prints no decimals, as `:.2f` prints two.

The rest works as on earlier pages: the two-dimensional array and `.tolist()` as in [`small_plan.py`](Tutorial-Reading-A-Plan#checking-the-hand-calculation-with-a-script), `if` as in [`two_years.py`](Tutorial-The-Two-Year-Experiment#what-the-rest-of-the-script-does), `zip` as in [`one_unit.py`](Tutorial-Reading-The-dep1ex01-Plan#the-producing-unit-line-by-line).

</details>

`load_wiod` does the same with the WIOD table, for 2,327 producing units instead of three. [One unit, looked at closely](Tutorial-Loading-WIOD#one-unit-looked-at-closely), on the next page, checks this on one real unit.

## What the WIOD 2016 release is

As a reminder of the words from the small table above:

- An **input-output table** records, for one year, how much each industry bought from every other industry and how much of each industry's output went to final use: households, government, investment and so on.
- That final use is called **final demand**.
- An industry's **gross output** is the value of everything it produced in the year, before subtracting what it bought from other industries.
- A **world** input-output table does this across countries, so a German car maker's purchases of Korean steel are a cell of the table.

The WIOD 2016 release covers 28 EU countries and 15 other major countries, plus a model of the rest of the world, for each year from 2000 to 2014. Each economy is split into 56 industries. Values in the tables are millions of US dollars at current prices.

The release also has **socio-economic accounts** (SEA): figures per economy and industry, among them employment, hours worked and compensation of employees. The input-output table itself holds no labour figures; demplan reads them from the SEA when you ask for them.

<details>
<summary>How the 56 industries are classified</summary>

The industries are mainly at the two-digit level of ISIC revision 4 or groups of them. ISIC, the International Standard Industrial Classification of All Economic Activities, is the United Nations' classification of industries. Its two-digit level has divisions such as crop and animal production (`A01`) or manufacture of basic metals (`C24`).

</details>

### Licence and citation

The WIOD 2016 release is licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may use and share it, including in published work, as long as you credit it.

The release asks every user to cite this paper:

> Timmer, M. P., Dietzenbacher, E., Los, B., Stehrer, R. and de Vries, G. J. (2015). An Illustrated User Guide to the World Input–Output Database: the Case of Global Automotive Production. *Review of International Economics* 23: 575–605.

Cite the dataset as well, with its identifier `doi:10.34894/PJ2M1C`. [How to cite](Tutorial-Repeating-A-Run#how-to-cite) lists everything to cite in a paper.

## Downloading the release

The release is on dataverse.nl, a Dutch research-data repository. Download with your web browser. The site checks that a visitor is a person before it hands out files, so a download started from the terminal (for example with `curl`) receives the check page instead of the file.

1. Open <https://doi.org/10.34894/PJ2M1C> in your web browser. The link leads to the dataset page on dataverse.nl. If the page first says it is making sure you are not a bot, wait until it moves on by itself.
2. The page lists the files of the release, more than the three you need. Find these three by their names and sizes, and download them:

   | File | Size | What it holds |
   |---|---|---|
   | `WIOTS_in_EXCEL.zip` | 919 MB | The world input-output tables, one Excel workbook per year |
   | `Socio_Economic_Accounts.xlsx` | 5.5 MB | The socio-economic accounts, with the labour figures |
   | `Exchange_Rates.xlsx` | 19 KB | Exchange rates to US dollars, needed for compensation of employees |

3. In the `my-research` folder, create a folder named `wiod`. Move the three files into it.
4. Do not unzip `WIOTS_in_EXCEL.zip`. demplan reads the year you ask for straight out of the zip file.

The `my-research` folder now contains, next to your scripts:

```text
dep1ex01.clj.gz
wiod/
    Exchange_Rates.xlsx
    Socio_Economic_Accounts.xlsx
    WIOTS_in_EXCEL.zip
```

> [!NOTE]
> A browser may rename a file it has downloaded before, for example to `WIOTS_in_EXCEL (1).zip`. Rename it back, or the scripts below will not find it.

## Key points

- In an input-output table a row is an industry as a seller and a column an industry as a buyer.
  Gross output is everything an industry sold, to industries and to final demand.
- The input coefficient $`a_{ij} = z_{ij} / x_j`$ divides a purchase by the gross output of the
  industry that buys.
- Each industry becomes one Leontief producing unit that makes one commodity; zero purchases get no
  input entry.
- The WIOD 2016 release covers 28 EU countries, 15 other major countries and a model of the rest of
  the world, for 2000 to 2014, with 56 industries each, in millions of US dollars. It is licensed
  CC BY 4.0 and asks to be cited.
- Download it with a browser and do not unzip `WIOTS_in_EXCEL.zip`.

## Exercises

1. In the three-industry table, services produces 120 instead of 100 next year, with the same
   coefficients. How much does it buy from manufacturing?

<details>
<summary>Answer</summary>

Services buys $`0.30`$ of manufactured goods per unit of its output, so
$`0.30 \times 120 = 36`$ million US$, where it bought 30 at an output of 100. That is the rule
$`\text{input used} = a_{ij} \times x_j`$ of [Step 2](#step-2-input-coefficients-by-hand).

</details>

2. Raise farming's final demand from 50 to 70 in `io_table_by_hand.py` and run it. What happens to
   farming's gross output and to its input coefficients?

<details>
<summary>Answer</summary>

Change the line to `final_demand = np.array([70.0, 100.0, 45.0])`. The first lines of the output:

```text
gross output: [120.0, 200.0, 100.0]
input coefficients, row = seller, column = buyer:
[[0.08333333 0.2        0.        ]
 [0.16666667 0.25       0.3       ]
 [0.04166667 0.15       0.2       ]]
```

Farming's gross output rises to $`10 + 40 + 0 + 70 = 120`$. Its purchases stay at 10, 20 and 5, so
its coefficients, in the first column, fall to $`10/120`$, $`20/120`$ and $`5/120`$. The other two
columns do not change.

</details>

## Next

[Tutorial: Loading WIOD](Tutorial-Loading-WIOD).
