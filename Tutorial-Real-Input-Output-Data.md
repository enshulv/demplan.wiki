# Tutorial: Real input-output data

This page loads a published world input-output table into demplan: the 2016 release of the World Input-Output Database ([WIOD](Glossary#wiod)).

| Section | What you do |
|---|---|
| [Downloading the release](#downloading-the-release) | Download three files with your web browser |
| [Loading one year](#loading-one-year) | Load 2014 and see how the table becomes an economy |
| [Choosing how labour enters](#choosing-how-labour-enters) | Add labour as hours worked or as compensation of employees |
| [The observed plan](#the-observed-plan) | Read the economy's recorded flows as a plan |
| [A first comparison](#a-first-comparison-with-the-observed-plan) | Compare a procedure's plan with that recorded plan |
| [Limits of this data](#limits-of-this-data) | What the data cannot tell you |

**Before this page:** [Tutorial: Several periods](Tutorial-Several-Periods).

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in [Each time you come back](Tutorial-Installing#each-time-you-come-back). Each script below is complete: create it, save it in the `my-research` folder and run it with `python <name>.py`.

You need about 1 GB of free disk space and a web browser. Loading one year takes a few seconds. The last script on this page takes one to three minutes.

## What the WIOD 2016 release is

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

Cite the dataset as well, with its identifier `doi:10.34894/PJ2M1C`. [Tutorial: Reproducible results](Tutorial-Reproducible-Results) lists everything to cite in a paper.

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

## Loading one year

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

### How the table becomes an economy

| In the table | In the `Economy` |
|---|---|
| One industry of one economy (for example `AUS A01`, Australian crop and animal production) | One **commodity**. There are 44 × 56 = 2,464. `commodity_extra["region"]` and `commodity_extra["industry"]` hold the two codes |
| An industry with positive gross output | One **producing unit** that makes that commodity. Industries with no output that year keep their commodity and get no unit: in 2014 there are 137 of them, so 2,464 − 137 = 2,327 units |
| The column of intermediate purchases of an industry | The unit's inputs. Each input coefficient is the purchase divided by the unit's gross output |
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

### Products that no unit produces

Some units buy a product that has no output that year, and so has no producing unit. The loader does not turn these purchases into input entries. Instead, each unit's total purchases of such products go into `unit_extra["unproduced_input_use"]`, 0.0 for a unit that buys none, and the loader issues the `WiodUnproducedInputs` warning you saw. Every year of the release has such purchases.

<details>
<summary>Which products, how much, and why they are not inputs</summary>

In 2014 two such products are bought:

- `ROW M73` has zero gross output in every year of the release, yet about 2,240 units buy it, for 6,992.5 million US$ in 2014. The table balances its row with negative final demand of the same size.
- Purchases of `MLT A02` add up to less than 0.00001 million US$.

Why they are not input entries: nothing produces the product and no endowment holds it, so a Leontief unit that needed it could produce nothing.

The observed plan follows the input entries: its `input_use` leaves these purchases out, and its `consumption` keeps final demand as the table records it. [The observed plan](#the-observed-plan) shows what that does to supply minus use.

</details>

### Units that buy no product

In every year of the release, 29 to 31 units with positive output buy nothing from the table. The next section gives these units their labour input, except the rest of the world's `ROW T`: the rest of the world has no labour data.

<details>
<summary>Which units, and why they need an input</summary>

In 2014 they are industry `T` of 28 economies and `IND O84`.

Without a labour commodity such a unit has no input entry at all, and a Leontief technology reads a unit without inputs as able to produce any quantity at no cost.

</details>

## Choosing how labour enters

The input-output table has no labour data. The argument `labor=` decides whether labour enters the economy, and as what:

| `labor=` | Labour is measured as | Files needed |
|---|---|---|
| `None` (the default) | No labour commodity | The zip file only |
| `"hours"` | Hours worked by employees (the SEA variable `H_EMPE`), millions of hours | `sea=` |
| `"compensation"` | Compensation of employees (the SEA variable `COMP`), converted from national currency to millions of US$ at the year's exchange rate | `sea=` and `exchange_rates=` |

Neither measure counts the self-employed: both cover employees only. Which measure stands for labour input, or whether either does, is a theoretical choice. The library does not make it for you.

With a measure chosen, each economy that has data gets one labour commodity, placed after the 2,464 products. Its endowment is the economy's total labour input that year. Each unit uses its economy's labour at the unit's labour figure divided by its gross output.

Save this as `wiod_labour.py`:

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

## The observed plan

`table.observed` is an `AllocatedPlan` ([allocated plan](Glossary#allocated-plan)): a plan whose consumption is what was handed out, not what anybody asked for. [Tutorial: Reading a plan](Tutorial-Reading-A-Plan) explains the two kinds.

Its fields are the table's flows:

| Plan field | From the table |
|---|---|
| `output` | Each unit's gross output |
| `input_use` | The intermediate purchases, entry by entry |
| `consumption` | Final demand: one row per consumer unit (final-demand column), one column per commodity. Negative entries, such as inventory draw-downs, are kept |
| `shared_use` | Zero everywhere: the table has no quantity used in common |

Save this as `wiod_observed.py`:

```python
import warnings

import numpy as np
from demplan import WiodUnproducedInputs, load_wiod, plan_differences

warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod("wiod/WIOTS_in_EXCEL.zip", 2014)
economy, observed = table.economy, table.observed

print("absent fields:", observed.absent_fields)
print("consumption block:", observed.consumption.shape)
print("shared use, largest entry:", observed.shared_use.max())

report = plan_differences(economy, observed)
balance = report.material_balance
produced = np.zeros(economy.n_commodities, dtype=bool)
produced[economy.output_commodity] = True
relative = np.abs(balance.difference[produced]) / balance.supply[produced]
print("largest supply-minus-use gap of a produced commodity, relative to supply:",
      f"{relative.max():.1e}")
region = economy.commodity_extra["region"]
industry = economy.commodity_extra["industry"]
for commodity in np.flatnonzero(~produced & (balance.difference != 0.0)):
    print("gap on", region[commodity], industry[commodity], "(no producing unit):",
          f"{balance.difference[commodity]:.6g}")
print("use of products no unit produces, million US$:",
      round(economy.unit_extra["unproduced_input_use"].sum(), 1))

negatives = report.non_negativity.negative_count
print("negative entries:", dict(negatives))
category = economy.consumer_extra["final_demand"]
for code in ("GFCF", "INVEN"):
    print(code, "negative entries:", int((observed.consumption[category == code] < 0).sum()))
print(report.budget.why_not_computed)
```

```sh
python wiod_observed.py
```

```text
absent fields: ()
consumption block: (220, 2464)
shared use, largest entry: 0.0
largest supply-minus-use gap of a produced commodity, relative to supply: 1.7e-14
gap on MLT A02 (no producing unit): 4.55274e-06
gap on ROW M73 (no producing unit): 6992.5
use of products no unit produces, million US$: 6992.5
negative entries: {'output': 0, 'input_use': 0, 'consumption': 2109, 'shared_use': 0}
GFCF negative entries: 54
INVEN negative entries: 2055
the budget difference needs a price, income per consumer unit and total expenditure per consumer unit, all filed by the mechanism in Plan.valuation; this plan has no declared price (pass price= naming the valuation key the prices are filed under; this plan carries no valuation key); no valuation['income']; no valuation['expenditure']
```

Read it as follows:

- **Supply minus use is zero for every produced commodity**, to within rounding.
- **The two products without a producing unit show a gap**: 6,992.5 million US$ for `ROW M73`, the same amount as the purchases filed in `unproduced_input_use`.
- **2,109 consumption entries are negative**: 54 in fixed capital formation and 2,055 in inventory changes. They are data, not errors.
- **No budget difference.** The table records quantities in money but no prices, incomes or expenditures of consumer units, so the report says what is missing instead of printing a number.

<details>
<summary>Why each of these holds</summary>

**Produced commodities balance.** In an input-output table each product's intermediate and final use add up to its gross output, and the loader keeps that identity for every product that has a producing unit. `produced` marks those commodities: `economy.output_commodity` lists the commodity of every output entry.

**The gap on the two products.** Their purchases by units are not input entries, so the observed plan's use of them is their final demand alone, which is negative. Their supply is 0, so supply minus use is the size of that negative final demand.

**Negative entries.** A negative inventory change means the year drew on stocks built up before.

</details>

> [!WARNING]
> Every quantity in this economy is money: millions of US dollars at the year's prices. "One unit of steel" means one million dollars' worth. A procedure written for physical quantities runs on it without complaint, and you have to decide whether its results mean anything in money terms.

## A first comparison with the observed plan

A procedure's plan and the observed plan describe the same economy, so `compare_plans` can set them side by side.

This section runs the reference solution as the procedure: the plan that meets a declared final demand with the fewest hours of labour. [Tutorial: Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution) introduced it.

`ReferenceProcedure(objective)` wraps the reference solution in the shape of a coordination procedure, an object with a `solve(economy, seed)` method. `run` can then run it like any other procedure and attach its round count, time and difference report. The linear program makes no random choices, so it ignores the seed.

Two statements are yours to make before the program can run:

1. **Negative final demand.** A floor on final consumption cannot be negative. This script meets at least the positive part of final demand, and treats each inventory draw-down as a stock available this year without production: it adds the drawn-down amount to the commodity's endowment.
2. **What counts as cost.** Hours worked by employees, in the 42 economies that have them.

Without the first statement the program has no solution.

<details>
<summary>Why the program is infeasible without the first statement</summary>

Each economy's labour endowment is the hours its employees worked in 2014, and the observed plan uses all of them. With the negative final demand cut to zero and no endowment in its place, the goods the table drew from stocks have to be produced this year. That needs more hours than the endowments hold.

`reference_solution` then stops with `demplan.reference.ReferenceInfeasible: the reference program for minimize_labor has no optimum: The problem is infeasible.` followed by the solver's status in brackets.

</details>

Save this as `wiod_compare.py`:

```python
import dataclasses
import warnings

import numpy as np
from demplan import (
    MinimizeLabor,
    ReferenceProcedure,
    WiodLaborGap,
    WiodUnproducedInputs,
    compare_plans,
    input_use_on,
    load_wiod,
    run,
)

warnings.simplefilter("ignore", WiodLaborGap)
warnings.simplefilter("ignore", WiodUnproducedInputs)
table = load_wiod(
    "wiod/WIOTS_in_EXCEL.zip",
    2014,
    labor="hours",
    sea="wiod/Socio_Economic_Accounts.xlsx",
)
economy, observed = table.economy, table.observed
labour = np.flatnonzero(economy.commodity_extra["industry"] == "labor")

# Final demand per commodity. Inventory draw-downs make some of it negative.
final_demand = observed.total_consumption(economy)
print("commodities with negative final demand:", int((final_demand < 0).sum()))

# Your statement 1: a draw-down is a stock available this year without production.
endowment = economy.endowment + np.maximum(-final_demand, 0.0)
economy_with_stocks = dataclasses.replace(economy, endowment=endowment)

# Your statement 2: meet at least the positive final demand, spending the fewest hours.
objective = MinimizeLabor(targets=np.maximum(final_demand, 0.0), counted=labour)

result = run(ReferenceProcedure(objective), economy_with_stocks, seed=0)
print("solver seconds:", round(result.summary.wall_seconds))

print("hours, observed:", round(input_use_on(economy, observed, labour), 1))
print("hours, reference:", round(input_use_on(economy, result.plan, labour), 1))

comparison = compare_plans(observed, result.plan)
for field, value in comparison.max_relative_difference.items():
    print("largest relative difference in", field, f"{value:.2e}")
gap = abs(result.plan.output - observed.output)
print("largest absolute difference in output, million US$:", round(gap.max(), 2))
for field, reason in comparison.not_compared.items():
    print(field, "not compared:", reason)
```

```sh
python wiod_compare.py
```

The solver needs one to three minutes. Your number of seconds will differ from the one below:

```text
commodities with negative final demand: 50
solver seconds: 58
hours, observed: 2025756.6
hours, reference: 2025756.3
largest relative difference in output 1.35e-02
largest relative difference in input_use 1.35e-02
largest relative difference in shared_use 0.00e+00
largest absolute difference in output, million US$: 0.22
consumption not compared: the two plans' consumption columns name different commodities
```

What the numbers say:

- **The hours agree.** With fixed coefficients and exactly one producer per product, meeting the table's final demand leaves no choice about how much to produce. The reference plan and the observed plan need the same labour, up to the solver's rounding.
- **The largest relative difference is 1.35%**, on a small industry. The largest absolute gap in the whole plan is 0.22 million US$. Look at both numbers before you read a relative difference as a finding.
- **Consumption is not compared.** The reference plan has one consumption column per commodity with a positive floor, the observed plan one per commodity, so their columns name different commodities.

<details>
<summary>Where the 1.35% comes from</summary>

`compare_plans` reports, for each field, the largest

```math
\frac{\lvert a - b\rvert}{\max(\lvert a\rvert, \lvert b\rvert)}
```

over all entries.

The linear-programming solver stops once every constraint holds to within a small absolute tolerance. On the smallest industries that tolerance is a noticeable share of output: the 1.35% sits on an industry whose output is about 1.2 million US$.

</details>

This comparison checks the setup rather than a mechanism: a procedure that makes no choices reproduces the table. A procedure that makes choices, such as your own from [Tutorial: Writing your own procedure](Tutorial-Writing-Your-Own-Procedure), runs on the same economy in the same way. `compare_plans` then measures how far its choices move the plan from the recorded one.

## Limits of this data

- **Money, not physical quantities.** See the warning above.
- **Labour is employees only**, and missing for the rest of the world under both measures and for China under hours.
- **Some purchases are not inputs.** Purchases of products that no unit produces (`ROW M73` in every year) are kept in `unit_extra["unproduced_input_use"]`, not in any unit's technology.
- **Some units buy no product.** In 2014, industry `T` of 28 economies and `IND O84` have no input from the table; only a labour measure gives them one, and `ROW T` has none even then.
- **One year is one economy.** You can load 2000 to 2014 as fifteen economies, but consecutive tables were not produced by one evolution rule. If you run them as a trajectory, say how you read the change between years.
- **The data model is a closed economy.** The world table is closed as a whole, so this holds for the 44 economies together, not for any one of them.

## Next

[Tutorial: Building your own economy](Tutorial-Building-Your-Own-Economy).
