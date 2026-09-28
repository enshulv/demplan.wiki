# Reference: Loaders

Two functions read published data into an `Economy`: `load_dep1ex` for the dep1ex archives of
the participatory planning experiments, and `load_wiod` for the World Input-Output Database
(WIOD), 2016 release. For each, this page lists the parameters, what the economy contains, the
`extra` keys it writes, and the errors.

Before this page: [Reference: Checks and residuals](Reference-Checks-And-Residuals).

| Name | What it is | Section |
|---|---|---|
| `load_dep1ex` | Loads one dep1ex archive. | [`load_dep1ex`](#load_dep1ex) |
| `load_wiod` | Loads one year of WIOD 2016. | [`load_wiod`](#load_wiod) |
| `WiodTable` | What `load_wiod` returns: economy and observed plan. | [`load_wiod`](#load_wiod) |
| `WiodUnproducedInputs` | Warning: WIOD units use products that no unit produces. | [`load_wiod`](#load_wiod) |
| `WiodLaborGap` | Warning: WIOD units without a labour figure. | [Labour](#labour) |
| `LoadError` | A data file cannot be read, or does not have the layout the loader reads. | [Errors](#errors) |

## How to use this page

The examples run in order in one Python session, in a folder that holds the data files:
`dep1ex01.clj.gz`, and the WIOD files `WIOTS_in_EXCEL.zip`, `Socio_Economic_Accounts.xlsx`
and `Exchange_Rates.xlsx`. [Tutorial: First run](Tutorial-First-Run) shows how to download a
dep1ex archive, and [Tutorial: Real input-output data](Tutorial-Real-Input-Output-Data#downloading-the-release) the
WIOD files.

```python
import warnings

import numpy as np
from demplan import (
    LoadError, SchemaError, WiodLaborGap, WiodUnproducedInputs, load_dep1ex, load_wiod,
)
```

Both loaders read the files in the library's Rust core and return arrays that live in memory.

## `load_dep1ex`

**Signature:** `load_dep1ex(path, endowment=1000.0) -> Economy`

Loads one dep1ex archive (`dep1ex01.clj.gz` to `dep1ex40.clj.gz`), the input data of the
participatory annual planning experiments of Hahnel, Szczepanczyk and Weisdorf, from
<https://www.szcz.org/depexperiments/>. Each archive is about 56 MB.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `path` | text or path | none | The `.clj.gz` file, gzipped as downloaded. |
| `endowment` | float | 1000.0 | The quantity of every natural resource and every kind of labour available in the period. The archives do not carry it; 1000 is the value the published pseudocode paper gives (Szczepanczyk 2023, p. 9). |

**What the economy contains.**

- Commodities in five blocks, in this order: private consumption goods, public goods,
  intermediate goods, natural resources, labour. `commodity_extra["hahnel_kind"]` labels each
  commodity `"private_good"`, `"public_good"`, `"intermediate"`, `"natural_resource"` or
  `"labor"`.
- `endowment` is the `endowment` argument for every natural resource and every kind of
  labour, and 0 for the other commodities.
- One producing unit per worker council, in archive order, each labelled
  `"hahnel_cobb_douglas_effort"` in `technology_kind`, with one output entry of coefficient
  1. `input_coefficient` holds the Cobb-Douglas exponents, `technology_scale` the scale $`a`$.
- One consumer unit per consumer council, in archive order.
- `period` is 0.

**`extra` keys it writes.** They are read by the [Hahnel prefab](Reference-Hahnel), not by the
library.

| Bag | Key | Shape | Meaning |
|---|---|---|---|
| `commodity_extra` | `hahnel_kind` | text, one per commodity | The commodity's class, as above. |
| `unit_extra` | `effort_c`, `effort_s`, `effort_k` | float, one per unit | Parameters of the worker councils' decision. `effort_c` is also the effort exponent $`c`$ in $`Q = a\, e^{c} \prod_j x_j^{b_j}`$. |
| `consumer_extra` | `entitlement` | float, one per consumer unit | The council's consumption entitlement, an exogenous flow. |
| `consumer_extra` | `utility_exponent` | float, consumer units × `k` | Cobb-Douglas utility exponents. |
| `consumer_extra` | `utility_exponent_commodity` | int64, `k` entries | The commodity of each column of `utility_exponent`. |

<details>
<summary>Example: loading <code>dep1ex01.clj.gz</code> and what it holds</summary>

```python
economy = load_dep1ex("dep1ex01.clj.gz")
print(economy.n_commodities, economy.n_units, economy.n_consumers, economy.n_inputs)
print(economy.technology_kind[0], economy.endowment[:3], economy.endowment[-3:])
print(sorted(economy.unit_extra), sorted(economy.consumer_extra))
print(economy.consumer_extra["utility_exponent"].shape)
```

```text
500 30000 30000 164742
hahnel_cobb_douglas_effort [0. 0. 0.] [1000. 1000. 1000.]
['effort_c', 'effort_k', 'effort_s'] ['entitlement', 'utility_exponent', 'utility_exponent_commodity']
(30000, 200)
```

</details>

**Raises** two exceptions, both subclasses of `ValueError` and both importable from `demplan`:

- `LoadError` for a file that cannot be read, decompressed or parsed;
- `SchemaError`, the same class that `Economy(...)` raises, for a file whose economy breaks the
  data model. Its message starts `the loaded economy breaches the data model:`.

Every loader message is on [Reference: Errors](Reference-Errors#loading-data).

<details>
<summary>Example: a missing file, and why the message is partly in Chinese</summary>

```python
try:
    load_dep1ex("dep1ex99.clj.gz")
except ValueError as error:
    print(type(error).__name__)
    print(error)
```

```text
LoadError
cannot read scenario file `dep1ex99.clj.gz`: 系统找不到指定的文件。 (os error 2)
```

The text after the last colon comes from the operating system, in the operating system's
language: this page was checked on a Windows computer set to Chinese. Your computer prints the
same message in its own language, and macOS and Linux word it differently.

</details>

## `load_wiod`

**Signature:** `load_wiod(path, year, labor=None, sea=None, exchange_rates=None) -> WiodTable`

Loads one year of the WIOD 2016 release: the world input-output table (WIOT) of that year,
and, if you ask for it, labour from the release's socio-economic accounts.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `path` | text or path | none | The release zip `WIOTS_in_EXCEL.zip`, from which `WIOT<year>_Nov16_ROW.xlsb` is read without unpacking, or one such `.xlsb` workbook. |
| `year` | int | none | An integer from 2000 to 2014. `2014.0` and `"2014"` are refused. The workbook must have a sheet named after the year. |
| `labor` | `None`, `"compensation"` or `"hours"` | `None` | Whether and how labour enters, see [Labour](#labour). |
| `sea` | text, path or `None` | `None` | The path of `Socio_Economic_Accounts.xlsx`. Needed for either labour measure. |
| `exchange_rates` | text, path or `None` | `None` | The path of `Exchange_Rates.xlsx`. Needed for `labor="compensation"`. |

**Returns** a `WiodTable` with two fields:

| Field | Type | Meaning |
|---|---|---|
| `economy` | `Economy` | The economy the table describes. |
| `observed` | `AllocatedPlan` | The year's recorded flows laid out as a plan of that economy. |

**What the economy contains.** Values are millions of US dollars at current prices.

- One commodity per product: 44 economies (43 countries and the rest of the world, `ROW`)
  times 56 industries, 2464 commodities, in the table's row order. They are labelled in
  `commodity_extra["region"]` (such as `"AUS"`) and `commodity_extra["industry"]` (such as
  `"A01"`).
- One producing unit, labelled `LEONTIEF`, for every product with positive gross output. Its
  inputs are the products it uses that have a producing unit, each at intermediate use
  divided by its gross output, so `input_coefficient` is the table's technical coefficient.
  A product with no output keeps its commodity and gets no unit.
- One consumer unit per final-demand column: five per economy, labelled in
  `consumer_extra["region"]` and `consumer_extra["final_demand"]` (such as `"CONS_h"`).
- `unit_extra` carries each unit's `region` and `industry`, the rows below the table body
  (`taxes_less_subsidies`, `cif_fob_adjustment`, `purchases_by_residents_abroad`,
  `purchases_by_nonresidents`, `value_added` and `international_transport_margins`), and
  `unproduced_input_use`, described below.

**What `observed` contains.**

- `output` is gross output;
- `input_use` is intermediate use;
- `consumption` is final demand, one row per final-demand column and one column per product;
- `shared_use` is 0 everywhere.

Negative entries, such as inventory draw-downs, are kept. No field is absent.

**Products that no unit produces.** A unit may use a product that has no output and so no
producing unit. Such a use is not an input entry. Each unit's total use of these products is in
`unit_extra["unproduced_input_use"]`, 0.0 for a unit that uses none, and the loader issues one
`WiodUnproducedInputs` warning, a `UserWarning`. Every year of the release has such use.

<details>
<summary>Why these uses are left out, how the plan records them, and which products they are</summary>

Nothing produces the product and nothing holds it, and a Leontief unit that needed it could
produce nothing. `observed.input_use` leaves the use out, as the input entries do;
`observed.consumption` keeps final demand as recorded. The warning names the products, how many
units use them and the total value.

- The rest of the world's product `ROW M73` has zero gross output in each year, yet about 2,240
  units use it, for 5,500 to 15,300 million US dollars a year. Its row balances through
  negative final demand of the same size.
- Malta's `MLT A02` has no output either and is used for less than 1e-5 million US dollars a
  year.

</details>

**Units that use no product.** A unit that uses no product of the table has no input entry
unless `labor` gives it its labour, and a Leontief technology reads a unit without inputs as
able to produce any quantity. Pass `labor` to give them their labour input.

<details>
<summary>How many such units there are, and the one that stays without labour</summary>

Every year of the release has 29 to 31 such units; in 2014 they are industry `T` of 28
economies and `IND O84`. The rest of the world's `ROW T` stays without a labour input, because
`ROW` has no labour data.

</details>

<details>
<summary>Example: loading 2014 without labour, and the warning</summary>

```python
with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    table = load_wiod("WIOTS_in_EXCEL.zip", 2014)
print([warning.category.__name__ for warning in caught])
print(caught[0].message)
economy = table.economy
print(economy.n_commodities, economy.n_units, economy.n_consumers)
print(economy.commodity_extra["region"][:2], economy.commodity_extra["industry"][:2])
print(sorted(economy.unit_extra))
print(type(table.observed).__name__, table.observed.consumption.shape)
print(int((economy.unit_extra["unproduced_input_use"] > 0).sum()))
```

```text
['WiodUnproducedInputs']
2298 producing units use products that no unit produces, 6,992.50 million US$ in all: MLT A02, ROW M73. These uses are not input entries; each unit's total is in unit_extra['unproduced_input_use'].
2464 2327 220
['AUS' 'AUS'] ['A01' 'A02']
['cif_fob_adjustment', 'industry', 'international_transport_margins', 'purchases_by_nonresidents', 'purchases_by_residents_abroad', 'region', 'taxes_less_subsidies', 'unproduced_input_use', 'value_added']
AllocatedPlan (220, 2464)
2298
```

</details>

### Labour

The world input-output table has no labour data. `labor` picks a measure from the
socio-economic accounts:

| `labor` | What it reads | Unit |
|---|---|---|
| `None` | nothing: no labour commodity | |
| `"compensation"` | compensation of employees (`COMP`), converted from national currency at the year's rate in `exchange_rates` (US dollars per unit of national currency) | millions of US dollars |
| `"hours"` | hours worked by employees (`H_EMPE`) | millions of hours |

Neither measure includes the self-employed. Which one stands for labour input, or neither, is
a theoretical choice the library does not make.

With a measure chosen, each economy with data gets one labour commodity after the products.
Its endowment is that economy's total labour input for the year, and each unit uses its
economy's labour at its labour figure divided by its gross output.

A unit with no figure gets no labour input, and `unit_extra["labor_observed"]` is 0.0 for it
and 1.0 for the others. The key exists only when a measure is chosen. The loader then issues one
`WiodLaborGap` warning, a `UserWarning`, naming each economy affected and how many units it has.
A figure of 0 is data, not a gap.

<details>
<summary>Which economies lack data, and how economies are matched</summary>

The rest of the world has no data under either measure, and China (`CHN`) has no hours; a
figure that is not a number counts as missing. The loader matches the exchange-rate code `ROM`
to the table's `ROU` (Romania); it matches every other economy by its code as written.

</details>

<details>
<summary>Examples: loading 2014 with hours and with compensation, and the warnings</summary>

```python
with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    hours = load_wiod("WIOTS_in_EXCEL.zip", 2014, labor="hours",
                      sea="Socio_Economic_Accounts.xlsx")
print([warning.category.__name__ for warning in caught])
print(caught[1].message)
print(hours.economy.n_commodities, int((hours.economy.unit_extra["labor_observed"] == 0.0).sum()))
```

```text
['WiodUnproducedInputs', 'WiodLaborGap']
102 producing units have no labour figure, so they have no labour input and unit_extra['labor_observed'] is 0.0: CHN (47 units), ROW (55 units)
2506 102
```

```python
with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    money = load_wiod("WIOTS_in_EXCEL.zip", 2014, labor="compensation",
                      sea="Socio_Economic_Accounts.xlsx", exchange_rates="Exchange_Rates.xlsx")
print(caught[1].message)
print(money.economy.n_commodities)
```

```text
55 producing units have no labour figure, so they have no labour input and unit_extra['labor_observed'] is 0.0: ROW (55 units)
2507
```

</details>

### Errors

`load_wiod` raises `ValueError` for a wrong argument before it opens any file.

A file that cannot be read or does not have the release's layout raises `LoadError`, a
subclass of `ValueError`. So do:

- a workbook without a sheet for the year;
- an exchange-rate workbook that lists one economy twice, under one code or as both `ROM` and
  `ROU`.

Every loader message is on [Reference: Errors](Reference-Errors#loading-data).

<details>
<summary>Examples: five wrong arguments, and a file that is not the table</summary>

```python
for year, arguments in ((1999, {}), (2014.0, {}), (2014, {"labor": "workers"}),
                        (2014, {"labor": "hours"}),
                        (2014, {"labor": "compensation", "sea": "Socio_Economic_Accounts.xlsx"})):
    try:
        load_wiod("WIOTS_in_EXCEL.zip", year, **arguments)
    except ValueError as error:
        print(error)
```

```text
year is 1999; the WIOD 2016 release covers the years 2000 to 2014, given as an integer
year is 2014.0; the WIOD 2016 release covers the years 2000 to 2014, given as an integer
labor is 'workers'; expected None, 'compensation' or 'hours'
labor='hours' needs sea, the path of Socio_Economic_Accounts.xlsx, which holds the hours worked by employees per economy and industry
labor='compensation' needs exchange_rates, the path of Exchange_Rates.xlsx, which holds the rate that converts compensation from national currency to US$
```

```python
try:
    load_wiod("Exchange_Rates.xlsx", 2014)
except LoadError as error:
    print(type(error).__name__)
    print(error)
```

```text
LoadError
`Exchange_Rates.xlsx` holds neither `WIOT2014_Nov16_ROW.xlsb` (the table for 2014 in the release zip) nor an .xlsb workbook
```

</details>

Next: [Reference: Hahnel prefab](Reference-Hahnel).
