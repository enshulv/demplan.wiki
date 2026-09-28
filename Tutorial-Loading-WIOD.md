# Tutorial: Loading WIOD

This page loads one year of the WIOD 2016 release, the files you downloaded on
[Real input-output data](Tutorial-Real-Input-Output-Data#downloading-the-release), and shows how
the table becomes an economy: the same steps you took by hand for three industries, now for 2,464.
The next page adds labour, which the table itself does not hold.

**Before this page:** [Tutorial: Real input-output data](Tutorial-Real-Input-Output-Data).

## What you will learn

- Load one year with `load_wiod`, and read the two warnings it can issue.
- Say what becomes a commodity, a producing unit and a consumer unit, and where the table's other
  rows go.
- Check one real unit's input coefficients against the table's purchases.
- Recognise the purchases and the units the loader cannot turn into input entries.

| Section | What you do | You save |
|---|---|---|
| [Loading one year](#loading-one-year) | Load 2014 and see how the table becomes an economy | `wiod_first_look.py` |
| [One unit, looked at closely](#one-unit-looked-at-closely) | Check one real unit's input coefficients against the table's purchases | `wiod_one_unit.py` |

Open a terminal in the `my-research` folder with the environment active. The folder `wiod` with
the three files must be in it. Loading one year takes a few seconds.

## Loading one year

The first script loads 2014 and prints what the economy holds: how many commodities and units it has, and the labels that name them.

`load_wiod(path, year)` reads one year of the release. `path` is the zip file; `year` is a whole number from 2000 to 2014. Save this as `wiod_first_look.py`:

```python
import numpy as np
from demplan import load_wiod

table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
economy = table.economy
observed = table.observed

print("commodities:", economy.n_commodities)
print("producing units:", economy.n_units)
print("consumer units:", economy.n_consumers)
print("technology labels:", economy.technology_kind[0], "on all units:",
      bool(np.all(economy.technology_kind == economy.technology_kind[0])))

region = economy.commodity_extra["region"]
industry = economy.commodity_extra["industry"]
print("first commodity:", region[0], industry[0])
print("last commodity:", region[-1], industry[-1])

buyers = economy.consumer_extra
print("first five consumer units:",
      [f"{r} {d}" for r, d in zip(buyers["region"][:5], buyers["final_demand"][:5])])
print("unit_extra keys:", sorted(economy.unit_extra))

print("observed plan:", type(observed).__name__)
print("gross output of the first unit, million US$:", round(observed.output[0], 1))
```

```sh
python wiod_first_look.py
```

```text
...\wiod_first_look.py:4: WiodUnproducedInputs: 2298 producing units use products that no unit produces, 6,992.50 million US$ in all: MLT A02, ROW M73. These uses are not input entries; each unit's total is in unit_extra['unproduced_input_use'].
  table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
commodities: 2464
producing units: 2327
consumer units: 220
technology labels: leontief on all units: True
first commodity: AUS A01
last commodity: ROW U
first five consumer units: ['AUS CONS_h', 'AUS CONS_np', 'AUS CONS_g', 'AUS GFCF', 'AUS INVEN']
unit_extra keys: ['cif_fob_adjustment', 'industry', 'international_transport_margins', 'purchases_by_nonresidents', 'purchases_by_residents_abroad', 'region', 'taxes_less_subsidies', 'unproduced_input_use', 'value_added']
observed plan: AllocatedPlan
gross output of the first unit, million US$: 70292.0
```

The first two lines are a **warning**, not an error: the script went on and printed its results. [Products that no unit produces](#products-that-no-unit-produces) explains this warning.

Python starts a warning line with the script's path (shortened to `...` here) and the line number, and shows the line of the script that caused the warning below it.

`load_wiod` returns a `WiodTable` with two fields:

- `economy`, the economy the table describes;
- `observed`, the flows the table records, laid out as a plan of that economy.

The remaining lines, one by one:

- **2,464 commodities**: one per industry of each economy, $`44 \times 56`$.
- **2,327 producing units**: one per industry that produced something in 2014.
- **220 consumer units**: five final-demand columns per economy, $`44 \times 5`$.
- **`leontief` on all units**: every unit has fixed input coefficients, as in the small table.
- **First and last commodity**: commodity 0 is Australian crop and animal production (`AUS A01`); the last is industry `U` of the rest of the world.
- **The first five consumer units** are Australia's five final-demand columns.
- **`unit_extra` keys**: the names of the extra numbers stored per unit, explained in [How the table becomes an economy](#how-the-table-becomes-an-economy).
- **The last two lines**: the observed plan is an `AllocatedPlan`, and unit 0 produced 70,292.0 million US$ in 2014.

### wiod_first_look.py, line by line

This subsection shows what each line of `wiod_first_look.py` produces for the 2014 table.

**Loading.**

| Line | Value | What happened |
|---|---|---|
| `table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)` | a `WiodTable` | Reads the 2014 table out of the zip file. This is line 4, the line the warning names |
| `economy = table.economy` | an `Economy` | The first field of `table` |
| `observed = table.observed` | an `AllocatedPlan` | The second field |

**Counting rows.** `economy.n_commodities`, `economy.n_units` and `economy.n_consumers` are the number of commodities, producing units and consumer units: `2464`, `2327` and `220`.

**The technology labels.**

| Expression | Value | What happened |
|---|---|---|
| `economy.technology_kind[0]` | `'leontief'` | The label of unit 0 |
| `economy.technology_kind == economy.technology_kind[0]` | `array([ True,  True,  True, ...,  True,  True,  True], shape=(2327,))` | Every unit's label compared with unit 0's: one `True` or `False` per unit |
| `np.all(...)` | `True` | `True` only when every entry is `True` |
| `bool(...)` | `True` | A plain Python `True`, for printing |

**The commodity labels.**

| Expression | Value | What happened |
|---|---|---|
| `region = economy.commodity_extra["region"]` | `array(['AUS', 'AUS', 'AUS', ..., 'ROW', 'ROW', 'ROW'], shape=(2464,))` | The economy each commodity belongs to, one code per commodity |
| `industry = economy.commodity_extra["industry"]` | `array(['A01', 'A02', 'A03', ..., 'R_S', 'T', 'U'], shape=(2464,))` | The industry code of each commodity |
| `region[0], industry[0]` | `'AUS'`, `'A01'` | Commodity 0 |
| `region[-1], industry[-1]` | `'ROW'`, `'U'` | `-1` counts from the end: the last commodity |

Commodities follow the table's row order: numbers 0 to 55 are Australia's 56 industries, number 56 is Austria's `A01`, and the rest of the world comes last.

**The consumer units.**

| Expression | Value | What happened |
|---|---|---|
| `buyers = economy.consumer_extra` | a read-only dictionary with the keys `final_demand` and `region` | The labels of the consumer units |
| `buyers["region"][:5]` | `array(['AUS', 'AUS', 'AUS', 'AUS', 'AUS'])` | The first five region codes |
| `buyers["final_demand"][:5]` | `array(['CONS_h', 'CONS_np', 'CONS_g', 'GFCF', 'INVEN'])` | The first five final-demand codes |
| `zip(...)` | `('AUS', 'CONS_h')`, `('AUS', 'CONS_np')`, … | The two lists paired up |
| `[f"{r} {d}" for r, d in zip(...)]` | `['AUS CONS_h', 'AUS CONS_np', 'AUS CONS_g', 'AUS GFCF', 'AUS INVEN']` | Each pair joined with a space |

**The `unit_extra` keys.** `sorted(economy.unit_extra)` gives the names of the extra numbers per unit, in alphabetical order.

**The observed plan.**

| Expression | Value | What happened |
|---|---|---|
| `type(observed).__name__` | `'AllocatedPlan'` | The name of the plan's kind |
| `observed.output[0]` | `70292.03449229615` | Unit 0's gross output, million US$ |
| `round(observed.output[0], 1)` | `70292.0` | Rounded to one decimal |

`observed.output` holds one number per output entry: 2,327 numbers. Each unit has exactly one output entry, and output entry $`i`$ belongs to unit $`i`$, so `observed.output[0]` is unit 0's gross output.

<details>
<summary>The Python in <code>wiod_first_look.py</code>, one piece at a time</summary>

- **`np.all(a)`** is `True` when every entry of `a` is `True`. `array == value` gives such an array, a boolean mask as in [`one_total.py`](Tutorial-Reading-The-dep1ex01-Plan#checking-one-total-by-hand).
- **`a[-2]`** is the entry before the last, as `a[-1]` is the last.
- **`[f"{r} {d}" for r, d in zip(a, b)]`** is a list comprehension. Read it from the middle: for each pair `r`, `d` taken from `a` and `b` together, compute the f-string `f"{r} {d}"`, and collect the results in a list.

Slices, dictionary lookups, `sorted`, `type(x).__name__` and `round` work as on [Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan#step-1-list-the-fields).

</details>

### How the table becomes an economy

| In the table | In the `Economy` |
|---|---|
| One industry of one economy (for example `AUS A01`, Australian crop and animal production) | One **commodity**. There are 44 × 56 = 2,464. `commodity_extra["region"]` and `commodity_extra["industry"]` hold the two codes |
| An industry with positive gross output | One **producing unit** that makes that commodity. Industries with no output that year keep their commodity and get no unit: in 2014 there are 137 of them, so 2,464 − 137 = 2,327 units |
| The column of intermediate purchases of an industry | The unit's inputs. Each input coefficient is the purchase divided by the unit's gross output, as in [Step 2](Tutorial-Real-Input-Output-Data#step-2-input-coefficients-by-hand) |
| A purchase of a product that has no producing unit | No input entry. The unit's total of such purchases is in `unit_extra["unproduced_input_use"]` |
| One final-demand column of one economy | One **consumer unit**. Five per economy, 44 × 5 = 220 |
| The rows below the table body (taxes less subsidies, value added and the others) | Arrays in `unit_extra`, one entry per unit |

Every unit carries the label `leontief` ([Leontief technology](Glossary#leontief-technology)): fixed input coefficients, no substitution between inputs. The coefficients are the table's own ratios for that year.

> [!NOTE]
> demplan files every final-demand column as a consumer unit, investment and inventory changes included. This is a layout, not a theory: it keeps every number of the table in the plan. Your procedure decides what to do with each column.

<details>
<summary>The six rows below the table body, and the five final-demand codes</summary>

The rows below the table body sit between the industries' intermediate purchases and their gross output. The loader keeps six of them, each under its own `unit_extra` key, in millions of US dollars, with the label the table itself gives the row:

| `unit_extra` key | Row code | The table's label |
|---|---|---|
| `taxes_less_subsidies` | `TXSP` | taxes less subsidies on products |
| `cif_fob_adjustment` | `EXP_adj` | Cif/ fob adjustments on exports |
| `purchases_by_residents_abroad` | `PURR` | Direct purchases abroad by residents |
| `purchases_by_nonresidents` | `PURNR` | Purchases on the domestic territory by non-residents |
| `value_added` | `VA` | Value added at basic prices |
| `international_transport_margins` | `IntTTM` | International Transport Margins |

"Cif" and "fob" are two ways of valuing traded goods: cif (cost, insurance, freight) includes the cost of delivering them to the importing country's border, fob (free on board) values them at the exporting country's border.

demplan stores these rows so that no number of the table is lost. No function of the library reads them.

The five final-demand codes in `consumer_extra["final_demand"]` are named in the table's own header:

| Code | Final demand |
|---|---|
| `CONS_h` | final consumption expenditure by households |
| `CONS_np` | final consumption expenditure by non-profit organisations serving households (NPISH) |
| `CONS_g` | final consumption expenditure by government |
| `GFCF` | gross fixed capital formation |
| `INVEN` | changes in inventories and valuables |

</details>

### One unit, looked at closely

The table above says each input coefficient is a purchase divided by the unit's gross output, as in [Step 2](Tutorial-Real-Input-Output-Data#step-2-input-coefficients-by-hand) of the small table. This script checks that on unit 0, Australian crop and animal production, and shows where its input entries sit in the flat arrays of [Step 3](Tutorial-Real-Input-Output-Data#step-3-from-coefficients-to-input-entries).

As a reminder of Step 3: `input_commodity` and `input_coefficient` hold one entry per input, each unit's entries next to each other, and unit $`i`$ owns the entries from `input_offsets[i]` up to, but not including, `input_offsets[i + 1]`. The observed plan adds a third array in the same order: `observed.input_use`, what each input entry records as bought, in million US$.

Save this as `wiod_one_unit.py`:

```python
import warnings

import numpy as np
from demplan import WiodUnproducedInputs, load_wiod

warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
economy, observed = table.economy, table.observed
region = economy.commodity_extra["region"]
industry = economy.commodity_extra["industry"]

print("input_offsets, first four:", economy.input_offsets[:4].tolist())

unit = 0
made = economy.output_commodity[unit]
output = observed.output[unit]
print("unit", unit, "makes", region[made], industry[made])
print("gross output, million US$:", round(output, 1))

window = economy.inputs_of(unit)
print("its input entries:", window.start, "up to", window.stop, "=", window.stop - window.start, "entries")

# The first five of its input entries.
for entry in range(window.start, window.start + 5):
    seller = economy.input_commodity[entry]
    bought = observed.input_use[entry]
    print(f"entry {entry}: buys {region[seller]} {industry[seller]:7}",
          f"{bought:9.1f} / {output:.1f} = {bought / output:.6f}",
          f"coefficient {economy.input_coefficient[entry]:.6f}")

gap = economy.input_coefficient[window] - observed.input_use[window] / output
print("largest gap between coefficient and purchase / output, over all its entries:",
      np.abs(gap).max())
```

```sh
python wiod_one_unit.py
```

```text
input_offsets, first four: [0, 2242, 4433, 6662]
unit 0 makes AUS A01
gross output, million US$: 70292.0
its input entries: 0 up to 2242 = 2242 entries
entry 0: buys AUS A01       12924.2 / 70292.0 = 0.183864 coefficient 0.183864
entry 1: buys AUS A02          83.0 / 70292.0 = 0.001181 coefficient 0.001181
entry 2: buys AUS A03          19.1 / 70292.0 = 0.000272 coefficient 0.000272
entry 3: buys AUS B           115.9 / 70292.0 = 0.001649 coefficient 0.001649
entry 4: buys AUS C10-C12    1590.8 / 70292.0 = 0.022632 coefficient 0.022632
largest gap between coefficient and purchase / output, over all its entries: 0.0
```

What each line says:

- **`input_offsets` starts `[0, 2242, 4433, 6662]`.** Unit 0 owns input entries 0 to 2,241, unit 1 owns 2,242 to 4,432, unit 2 starts at 4,433. It is the picture of Step 3, with blocks of about 2,200 entries instead of 3.
- **Unit 0 makes `AUS A01`**, and its gross output is 70,292.0 million US$, the number `wiod_first_look.py` printed.
- **It has 2,242 input entries.** 2,327 products have a producing unit; unit 0 buys from 2,242 of them. The 85 it buys nothing from have no entry, as farming has no entry in the services column of the small table. No input entry of the 2014 economy has a coefficient of 0.
- **The five entry lines** do Step 2 by hand for entries 0 to 4. Entry 0: Australian agriculture bought 12,924.2 million US$ of its own products, and $`12924.2 / 70292.0 = 0.183864`$, the coefficient the economy stores.
- **The last line** does the same for all 2,242 entries at once. The largest gap is 0.0: every coefficient is exactly the purchase divided by gross output.

<details>
<summary>What each line of <code>wiod_one_unit.py</code> produces</summary>

| Line | Value | What happened |
|---|---|---|
| `warnings.simplefilter("ignore", WiodUnproducedInputs)` | | Hides the warning `wiod_first_look.py` showed; see [hiding the two warnings](Tutorial-WIOD-Labour#choosing-how-labour-enters) |
| `economy, observed = table.economy, table.observed` | an `Economy` and an `AllocatedPlan` | Two names set at once |
| `economy.input_offsets[:4].tolist()` | `[0, 2242, 4433, 6662]` | The first four offsets |
| `made = economy.output_commodity[unit]` | `0` | The commodity unit 0 makes. Each unit has one output entry, so output entry 0 is unit 0's |
| `output = observed.output[unit]` | `70292.03449229615` | Unit 0's gross output |
| `window = economy.inputs_of(unit)` | `slice(0, 2242, None)` | `input_offsets[0]` is 0 and `input_offsets[1]` is 2242 |
| `window.start`, `window.stop` | `0`, `2242` | The two ends of the slice |

The loop runs `entry` over `range(0, 5)`: 0, 1, 2, 3, 4. The first pass, the second, and the last:

| `entry` | `seller` | `region[seller]`, `industry[seller]` | `bought` | `bought / output` and `economy.input_coefficient[entry]` |
|---|---|---|---|---|
| 0 | `0` | `AUS`, `A01` | `12924.17969130469` | `0.18386407200550084` |
| 1 | `1` | `AUS`, `A02` | `83.02963717643571` | `0.0011812097597706547` |
| 4 | `4` | `AUS`, `C10-C12` | `1590.840589992366` | `0.022631875737879212` |

The last two lines work on whole slices. `economy.input_coefficient[window]` and `observed.input_use[window] / output` are 2,242 numbers each; `gap` is their 2,242 differences, and `np.abs(gap).max()` is the largest of them in absolute value, `0.0`.

Python details:

- `range(a, b)` counts from `a` up to, but not including, `b`.
- In an f-string, `{bought:9.1f}` prints one decimal and pads the number to 9 characters; `{industry[seller]:7}` pads the text to 7 characters. That is what lines the columns up.
- An array divided by a number divides every entry by it.

</details>

> [!NOTE]
> Unit numbers and commodity numbers agree only up to 21. Commodity 22, `AUS C33`, has no producing unit, so unit 22 makes commodity 23, `AUS D35`. To find what a unit makes, look it up in `economy.output_commodity`, as this script does; do not assume unit $`i`$ makes commodity $`i`$.

### Products that no unit produces

Some units buy a product that has no output that year, and so has no producing unit. The loader does not turn these purchases into input entries. Instead, each unit's total purchases of such products go into `unit_extra["unproduced_input_use"]`, 0.0 for a unit that buys none, and the loader issues the `WiodUnproducedInputs` warning you saw. Every year of the release has such purchases.

<details>
<summary>Which products, how much, and why they are not inputs</summary>

In 2014 two such products are bought:

- `ROW M73` has zero gross output in every year of the release, yet about 2,240 units buy it, for 6,992.5 million US$ in 2014. The table balances its row with negative final demand of the same size.
- Purchases of `MLT A02` add up to less than 0.00001 million US$.

Why they are not input entries: nothing produces the product and no endowment holds it, so a Leontief unit that needed it could produce nothing.

The observed plan follows the input entries: its `input_use` leaves these purchases out, and its `consumption` keeps final demand as the table records it. [The observed plan](Tutorial-The-Observed-Plan#the-observed-plan) shows what that does to supply minus use.

</details>

### Units that buy no product

In every year of the release, 29 to 31 units with positive output buy nothing from the table. The next page gives these units their labour input, except the rest of the world's `ROW T`: the rest of the world has no labour data.

<details>
<summary>Which units, and why they need an input</summary>

In 2014 they are industry `T` of 28 economies and `IND O84`.

Without a labour commodity such a unit has no input entry at all, and a Leontief technology reads a unit without inputs as able to produce any quantity at no cost.

</details>

## Key points

- `load_wiod(path, year)` returns a `WiodTable` with two fields: `economy` and `observed`, the
  table's flows as a plan.
- Each industry of each economy is a commodity; each industry with positive output is a Leontief
  producing unit; each final-demand column is a consumer unit.
- Each input coefficient is exactly the purchase divided by the buyer's gross output.
- Unit numbers and commodity numbers agree only up to 21: look up what a unit makes in
  `economy.output_commodity`.
- Purchases of a product that no unit produces are not input entries; each unit's total is in
  `unit_extra["unproduced_input_use"]`.

## Exercises

1. Find the producing unit of US crop and animal production, `USA A01`, and its gross output in
   2014.

<details>
<summary>Answer</summary>

Look the unit up by its region and industry codes, which units carry in `unit_extra` as commodities
carry them in `commodity_extra`:

```python
import warnings

import numpy as np
from demplan import WiodUnproducedInputs, load_wiod

warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
economy, observed = table.economy, table.observed
unit_region = economy.unit_extra["region"]
unit_industry = economy.unit_extra["industry"]
unit = np.flatnonzero((unit_region == "USA") & (unit_industry == "A01"))[0]
made = economy.output_commodity[unit]
print("unit", unit, "makes commodity", made, economy.commodity_extra["region"][made], economy.commodity_extra["industry"][made])
print("gross output, million US$:", round(observed.output[unit], 1))
```

```text
unit 2217 makes commodity 2352 USA A01
gross output, million US$: 435775.0
```

The unit number and the commodity number differ, as the note under `wiod_one_unit.py` warns.

</details>


## Next

[Tutorial: Labour in WIOD](Tutorial-WIOD-Labour).
