# Tutorial: Labour in WIOD

The input-output table holds no labour figures. This page adds labour to the economy of
[Loading WIOD](Tutorial-Loading-WIOD) from the socio-economic accounts, as hours worked or as
compensation of employees, and follows one economy's labour from one unit to its total.

**Before this page:** [Tutorial: Loading WIOD](Tutorial-Loading-WIOD).

## What you will learn

- Choose how labour enters with `labor=`, and name the files each choice needs.
- Say which units have no labour figure under each measure, and why that matters.
- Find one economy's labour commodity, and check a unit's labour coefficient by hand.
- Read the error `load_wiod` gives for a wrong argument or a missing file.

| Section | What you do | You save |
|---|---|---|
| [Choosing how labour enters](#choosing-how-labour-enters) | Add labour as hours worked or as compensation of employees | `wiod_labour.py` |
| [Germany's labour, looked at closely](#germanys-labour-looked-at-closely) | Follow one economy's labour from one unit to its total | `wiod_labour_germany.py` |
| [Errors you may meet](#errors-you-may-meet) | The errors of a wrong argument or a missing file | |

Open a terminal in the `my-research` folder with the environment active; the `wiod` folder with the
three files must be in it.

## Choosing how labour enters

The input-output table has no labour data. The argument `labor=` decides whether labour enters the economy, and as what:

| `labor=` | Labour is measured as | Files needed |
|---|---|---|
| `None` (the default) | No labour commodity | The zip file only |
| `"hours"` | Hours worked by employees (the SEA variable `H_EMPE`), millions of hours | `sea=` |
| `"compensation"` | Compensation of employees (the SEA variable `COMP`), converted from national currency to millions of US$ at the year's exchange rate | `sea=` and `exchange_rates=` |

Neither measure counts the self-employed: both cover employees only. Which measure stands for labour input, or whether either does, is a theoretical choice. The library does not make it for you.

With a measure chosen, each economy that has data gets one labour commodity, placed after the 2,464 products. Its endowment is the economy's total labour input that year. Each unit uses its economy's labour at the unit's labour figure divided by its gross output.

The next script loads 2014 with hours as the labour measure, and prints how many labour commodities there are, the German one's endowment, and how many units have no labour figure. Save this as `wiod_labour.py`:

```python
import numpy as np
from demplan import load_wiod

table = load_wiod(
    "wiod/WIOTS_in_EXCEL.zip",
    2014,
    labor="hours",
    sea="wiod/Socio_Economic_Accounts.xlsx",
)
economy = table.economy
region = economy.commodity_extra["region"]
industry = economy.commodity_extra["industry"]

labour = np.flatnonzero(industry == "labor")
print("commodities:", economy.n_commodities)
print("labour commodities:", labour.size)
print("first labour commodity:", labour[0], region[labour[0]], industry[labour[0]])

germany = labour[region[labour] == "DEU"][0]
print("hours worked by employees in Germany, millions:", round(economy.endowment[germany], 1))

observed_flag = economy.unit_extra["labor_observed"]
print("units without a labour figure:", int((observed_flag == 0.0).sum()))
```

```sh
python wiod_labour.py
```

```text
...\wiod_labour.py:4: WiodUnproducedInputs: 2298 producing units use products that no unit produces, 6,992.50 million US$ in all: MLT A02, ROW M73. These uses are not input entries; each unit's total is in unit_extra['unproduced_input_use'].
  table = load_wiod(
...\wiod_labour.py:4: WiodLaborGap: 102 producing units have no labour figure, so they have no labour input and unit_extra['labor_observed'] is 0.0: CHN (47 units), ROW (55 units)
  table = load_wiod(
commodities: 2506
labour commodities: 42
first labour commodity: 2464 AUS labor
hours worked by employees in Germany, millions: 49721.0
units without a labour figure: 102
```

The first two lines are the warning you met in the first script. The next two are a second warning, `WiodLaborGap`. It lists the economies whose units have no labour figure:

- **The rest of the world (`ROW`)** has no socio-economic accounts, so it has no labour figure under either measure.
- **China (`CHN`)** has no hours worked by employees in the SEA. Under `labor="compensation"` China has data.

A unit without a figure gets no labour input, and `unit_extra["labor_observed"]` is 0.0 for it (1.0 for every other unit). Such a unit produces without labour in this economy, so any result that counts labour treats its output as free. Examples are a labour total or a labour-minimising plan.

Decide how your study handles those units before you draw conclusions, and say so in the paper.

The five lines after the warnings:

- **2,506 commodities**: the 2,464 products and 42 labour commodities, $`2464 + 42 = 2506`$.
- **42 labour commodities**: one for each of the 44 economies except China and the rest of the world, which have no hours.
- **The first labour commodity is number 2464**, Australia's, right after the last product (2463).
- **Germany's employees worked 49,721.0 million hours** in 2014. That is the endowment of Germany's labour commodity.
- **102 units have no labour figure**: the 47 Chinese and 55 rest-of-the-world units the warning names.

<details>
<summary>Optional: compensation of employees instead of hours</summary>

For compensation of employees, save this as `wiod_compensation.py`:

```python
import numpy as np
from demplan import load_wiod

table = load_wiod(
    "wiod/WIOTS_in_EXCEL.zip",
    2014,
    labor="compensation",
    sea="wiod/Socio_Economic_Accounts.xlsx",
    exchange_rates="wiod/Exchange_Rates.xlsx",
)
economy = table.economy
region = economy.commodity_extra["region"]
labour = np.flatnonzero(economy.commodity_extra["industry"] == "labor")
germany = labour[region[labour] == "DEU"][0]
print("labour commodities:", labour.size)
print("compensation of employees in Germany, million US$:", round(economy.endowment[germany], 1))
```

```sh
python wiod_compensation.py
```

```text
...\wiod_compensation.py:4: WiodUnproducedInputs: 2298 producing units use products that no unit produces, 6,992.50 million US$ in all: MLT A02, ROW M73. These uses are not input entries; each unit's total is in unit_extra['unproduced_input_use'].
  table = load_wiod(
...\wiod_compensation.py:4: WiodLaborGap: 55 producing units have no labour figure, so they have no labour input and unit_extra['labor_observed'] is 0.0: ROW (55 units)
  table = load_wiod(
labour commodities: 43
compensation of employees in Germany, million US$: 1969898.5
```

The script differs from `wiod_labour.py` in the call to `load_wiod`: `labor="compensation"` and one more argument, `exchange_rates=`. The output differs in three places:

- the `WiodLaborGap` warning names only the rest of the world's 55 units, because China has compensation figures;
- there are 43 labour commodities, China's included;
- Germany's labour endowment is now money, 1,969,898.5 million US$ of compensation, not hours.

</details>

<details>
<summary>Optional: hiding the two warnings</summary>

To hide the two warnings once you have read them, add these lines before `load_wiod`:

```python
import warnings
from demplan import WiodLaborGap, WiodUnproducedInputs

warnings.simplefilter("ignore", WiodLaborGap)
warnings.simplefilter("ignore", WiodUnproducedInputs)
```

What each line does:

- `import warnings` loads Python's own module for warnings.
- `from demplan import WiodLaborGap, WiodUnproducedInputs` takes the two kinds of warning demplan issues.
- `warnings.simplefilter("ignore", X)` tells Python to drop every warning of kind `X` for the rest of the script. It has to come before `load_wiod`, because the warnings are issued while `load_wiod` runs.

`wiod_one_unit.py`, `wiod_labour_germany.py`, `wiod_observed.py` and `wiod_compare.py` on this page use one or both of these lines.

</details>

### wiod_labour.py, line by line

`load_wiod` now gets two more arguments, `labor="hours"` and `sea=`, the path of the socio-economic accounts. The call is spread over several lines; Python allows that inside brackets.

The rest of the script finds the labour commodities by their industry code. The loader gives each labour commodity the industry code `labor` and the region code of its economy.

| Line or expression | Value | What happened |
|---|---|---|
| `economy.n_commodities` | `2506` | 2,464 products and 42 labour commodities |
| `industry == "labor"` | `array([False, False, False, ...])`, 2,506 entries, 42 of them `True` | `True` where the industry code is `labor`. The first `True` is at position 2464 |
| `labour = np.flatnonzero(industry == "labor")` | `array([2464, 2465, 2466, ..., 2505])` | The positions of the `True` entries: the 42 labour commodities' numbers |
| `labour.size` | `42` | How many numbers `labour` holds |
| `labour[0]`, `region[labour[0]]`, `industry[labour[0]]` | `2464`, `'AUS'`, `'labor'` | The first labour commodity, Australia's |
| `region[labour]` | `['AUS', 'AUT', 'BEL', 'BGR', 'BRA', 'CAN', 'CHE', 'CYP', 'CZE', 'DEU', ..., 'USA']`, 42 codes | The region of each labour commodity. `'DEU'` is at position 9 |
| `region[labour] == "DEU"` | `True` at position 9 only | Which labour commodity is Germany's |
| `labour[region[labour] == "DEU"]` | `array([2473])` | The entry of `labour` at that position |
| `germany = ...[0]` | `2473` | The one number in that array |
| `economy.endowment[germany]` | `49721.0` | Germany's labour endowment, millions of hours |
| `observed_flag = economy.unit_extra["labor_observed"]` | `array([1., 1., 1., 1., 1., ...])`, 2,327 entries | 1.0 for a unit with a labour figure, 0.0 for one without |
| `(observed_flag == 0.0).sum()` | `102` | The number of 0.0 entries: `True` counts as 1, `False` as 0 |

<details>
<summary>The Python in <code>wiod_labour.py</code>, one piece at a time</summary>

- **`np.flatnonzero(mask)`** gives the positions where an array of `True` and `False` is `True`.
- **`.size`** is the number of entries in an array.
- `labour[region[labour] == "DEU"]` combines two tools of earlier pages: `region[labour]` picks the entries at the positions listed in `labour`, as `produced[private]` did in [`totals.py`](Tutorial-Reading-The-dep1ex01-Plan#totalspy-line-by-line), and the mask `== "DEU"` then keeps the one whose region is `DEU`.

</details>

### Germany's labour, looked at closely

`wiod_labour.py` printed Germany's labour endowment: 49,721.0 million hours. The next script follows it from the other side. It finds one German unit, the car industry (industry `C29`), checks that its labour coefficient is its hours divided by its gross output, and then adds up the hours of every input entry that uses German labour.

Save this as `wiod_labour_germany.py`:

```python
import warnings

import numpy as np
from demplan import WiodLaborGap, WiodUnproducedInputs, load_wiod

warnings.simplefilter("ignore", WiodLaborGap)
warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod(
    "wiod/WIOTS_in_EXCEL.zip",
    2014,
    labor="hours",
    sea="wiod/Socio_Economic_Accounts.xlsx",
)
economy, observed = table.economy, table.observed
region = economy.commodity_extra["region"]
industry = economy.commodity_extra["industry"]
labour = np.flatnonzero(industry == "labor")
germany = labour[region[labour] == "DEU"][0]
print("Germany's labour commodity:", germany)
print("its endowment, millions of hours:", round(economy.endowment[germany], 1))

# One unit: German manufacture of motor vehicles, industry C29.
unit_region = economy.unit_extra["region"]
unit_industry = economy.unit_extra["industry"]
car_maker = np.flatnonzero((unit_region == "DEU") & (unit_industry == "C29"))[0]
output = observed.output[car_maker]
window = economy.inputs_of(car_maker)
is_labour = economy.input_commodity[window] == germany
coefficient = economy.input_coefficient[window][is_labour][0]
hours = observed.input_use[window][is_labour][0]
print("car maker: unit", car_maker, "with", window.stop - window.start, "input entries")
print("its gross output, million US$:", round(output, 1))
print("its hours, millions:", round(hours, 1))
print("its labour coefficient:", f"{coefficient:.6f}", "=", round(hours, 1), "/", round(output, 1))

# Every input entry that uses German labour, added up.
uses_germany = economy.input_commodity == germany
print("input entries that use German labour:", int(uses_germany.sum()))
print("their hours added up, millions:", round(observed.input_use[uses_germany].sum(), 1))
```

```sh
python wiod_labour_germany.py
```

```text
Germany's labour commodity: 2473
its endowment, millions of hours: 49721.0
car maker: unit 539 with 2242 input entries
its gross output, million US$: 445470.9
its hours, millions: 1194.0
its labour coefficient: 0.002680 = 1194.0 / 445470.9
input entries that use German labour: 55
their hours added up, millions: 49721.0
```

What each line says:

- **Germany's labour commodity is 2473**, with 49,721.0 million hours, as in `wiod_labour.py`.
- **The German car industry is unit 539.** It has 2,242 input entries: purchases of products and, as its last entry, German labour.
- **Its gross output is 445,470.9 million US$, and its employees worked 1,194.0 million hours.**
- **Its labour coefficient is its hours divided by its gross output**: the rule of Step 2, with hours in place of a purchase. The formula follows this list.
- **55 input entries use German labour**, one per German producing unit. Germany has 56 industries; one of them, `DEU U`, had no output in 2014 and so has no unit.
- **Their hours add up to 49,721.0 million**, the endowment. The observed plan uses all of Germany's hours.

The labour coefficient of the car industry:

```math
\text{labour coefficient} = \frac{\text{hours worked by the unit's employees}}{\text{the unit's gross output}} = \frac{1194.0}{445470.9} = 0.002680
```

It is measured in millions of hours per million US$ of output: 0.002680 million hours, or 2,680 hours, per million US$ of cars.

Adding labour adds one input entry per unit that has a labour figure, at the end of the unit's block. Without labour the 2014 economy has 5,051,390 input entries and unit 0 has 2,242; with hours it has 5,053,615 entries, $`2327 - 102 = 2225`$ more, and unit 0 has 2,243, the last one on commodity 2464, Australia's labour.

<details>
<summary>What each line of <code>wiod_labour_germany.py</code> produces</summary>

| Line or expression | Value | What happened |
|---|---|---|
| `germany` | `2473` | Found as in `wiod_labour.py` |
| `unit_region = economy.unit_extra["region"]` | 2,327 region codes, one per unit | Units carry their region and industry codes too |
| `(unit_region == "DEU") & (unit_industry == "C29")` | 2,327 entries, `True` at position 539 only | `&` is `True` where both sides are `True` |
| `car_maker = np.flatnonzero(...)[0]` | `539` | The position of that `True` |
| `output = observed.output[car_maker]` | `445470.878207735` | The unit's gross output |
| `window = economy.inputs_of(car_maker)` | `slice(1171391, 1173633, None)` | Its 2,242 input entries |
| `is_labour = economy.input_commodity[window] == germany` | 2,242 entries, `True` only at the last position, 2241 | Which of its entries is on German labour |
| `economy.input_coefficient[window][is_labour]` | `array([0.00268031])` | First the unit's coefficients, then the one on German labour |
| `coefficient = ...[0]` | `0.0026803098887267906` | That one number |
| `hours = observed.input_use[window][is_labour][0]` | `1194.0` | The hours the observed plan records for that entry |
| `uses_germany = economy.input_commodity == germany` | 5,053,615 entries, 55 of them `True` | Every input entry of the economy, compared with 2473 |
| `observed.input_use[uses_germany].sum()` | `49721.0` | The hours of those 55 entries added up |

`a[window][is_labour][0]` reads from left to right: cut the unit's slice out of `a`, keep the entries where `is_labour` is `True`, and take the first of them.

</details>

### Errors you may meet

A wrong argument or a missing file stops `load_wiod` with a `ValueError` that names the fix.

<details>
<summary>The five errors, what their last line says, and the fix</summary>

| What you did | What the last line of the error says | Fix |
|---|---|---|
| `labor="hours"` without `sea=` | `ValueError: labor='hours' needs sea, the path of Socio_Economic_Accounts.xlsx, which holds the hours worked by employees per economy and industry` | Add `sea="wiod/Socio_Economic_Accounts.xlsx"` |
| `labor="compensation"` without `exchange_rates=` | `ValueError: labor='compensation' needs exchange_rates, the path of Exchange_Rates.xlsx, which holds the rate that converts compensation from national currency to US$` | Add `exchange_rates="wiod/Exchange_Rates.xlsx"` |
| A measure the loader does not know, such as `labor="employment"` | `ValueError: labor is 'employment'; expected None, 'compensation' or 'hours'` | Use one of the three |
| A year outside the release, or a year in quotes such as `"2014"` | `ValueError: year is 2015; the WIOD 2016 release covers the years 2000 to 2014, given as an integer` | Use a whole number from 2000 to 2014, without quotes |
| A path that does not exist | ``demplan.io.LoadError: cannot read `WIOTS_in_EXCEL.zip`: ...`` followed by your operating system's own words for "file not found" | Check that the file is in the `wiod` folder and that the path in the script starts with `wiod/` |

`LoadError` is a kind of `ValueError`, so code that catches `ValueError` catches it too. Import it with `from demplan import LoadError`.

</details>

## Key points

- `labor=None`, the default, adds no labour. `labor="hours"` needs `sea=`; `labor="compensation"`
  needs `sea=` and `exchange_rates=`.
- Each economy with data gets one labour commodity after the 2,464 products; its endowment is the
  economy's total labour input that year.
- A unit's labour coefficient is its labour figure divided by its gross output.
- Both measures cover employees only. Units without a figure, flagged 0.0 in
  `unit_extra["labor_observed"]`, produce without labour; decide how your study treats them.
- Which measure stands for labour input, if either does, is a theoretical choice the library does
  not make for you.

## Exercises

1. Under `labor="compensation"`, how many units have no labour figure, and why fewer than under
   `labor="hours"`?

<details>
<summary>Answer</summary>

55, the rest of the world's units, as the `WiodLaborGap` warning of `wiod_compensation.py` says.
Under hours there are 102, because China has no hours worked by employees in the SEA but does have
compensation figures.

</details>

2. Change `wiod_labour.py` to print the labour commodity and the hours of the United States (`USA`)
   instead of Germany.

<details>
<summary>Answer</summary>

Replace `"DEU"` by `"USA"` in the line that finds the commodity:

```python
usa = labour[region[labour] == "USA"][0]
print("USA's labour commodity:", usa)
print("hours worked by employees in the USA, millions:", round(economy.endowment[usa], 1))
```

```text
USA's labour commodity: 2505
hours worked by employees in the USA, millions: 262614.2
```

2505 is the last labour commodity, as the table under `wiod_labour.py` shows: the 42 labour
commodities run from 2464 to 2505, in the order of the region codes.

</details>

## Next

[Tutorial: The observed plan](Tutorial-The-Observed-Plan).
