# Reference: Errors

This page lists every exception class demplan raises and every error message a researcher can
meet, grouped by what you were doing when it appeared. Find your message by searching this
page for its first few words. Each entry says when the message appears and what to change.

Before this page: [Reference: Run configuration](Reference-Run-Configuration).

| What you were doing | Section | Raises |
|---|---|---|
| Building an `Economy` | [Building an economy](#building-an-economy) | `SchemaError` |
| Building a `Plan`, checking it, reading a field | [Building or checking a plan](#building-or-checking-a-plan) | `SchemaError`, `PlanFieldAbsent`, `ValueError` |
| Passing `resources=`, `bads=`, `commodities=`, `counted=`, `shared=` | [Declarations of commodities](#declarations-of-commodities) | `ValueError` |
| `iterate`, `split_seed`, `run_periods` | [Running a procedure](#running-a-procedure) | `ValueError`, `TypeError`, `PeriodWarning` |
| The reference solution, the objectives, `linearize` | [Using the reference solution](#using-the-reference-solution) | `ValueError`, `ReferenceInfeasible` |
| `plan_differences`, `period_differences`, `compare_plans`, the checks | [Checking a plan or a procedure](#checking-a-plan-or-a-procedure) | `ValueError`, `TypeError` |
| `load_dep1ex`, `load_wiod` | [Loading data](#loading-data) | `LoadError`, `SchemaError`, `ValueError`, `NotImplementedError`, two warnings |
| `HahnelBook2021` and `demplan.prefabs.hahnel` | [Using the Hahnel prefab](#using-the-hahnel-prefab) | `ValueError`, `TypeError` |
| `run_configuration`, `RunConfiguration`, the digests | [Recording a run](#recording-a-run) | `ConfigurationError` |

## How to read the tables

Python shows an error as several lines ending in `ExceptionName: message`. The last line is
the one to look up here.

Text in angle brackets, such as `<column>`, stands for a value the message fills in: a column
name, a number, a type. Everything else is the message word for word. A message that names a
Python type (`list`, `int64`, `NoneType`) tells you what you passed; the fix is usually to
build that argument as the type the message expected.

<details>
<summary>Articles, plurals and shortened messages</summary>

`<a/an>` is the article that goes with the type name that follows: `a list`, `an int`.

A count in a message agrees with its noun. The tables write the plural (`<n> rows`,
`<n> entries`); when the count is 1 the message says `1 row` or `1 entry`.

In the messages shortened with `...`, the full text explains the rule in more words; the
start is enough to find it here.

</details>

## Exception classes

| Class | Import from | Subclass of | Raised when |
|---|---|---|---|
| `SchemaError` | `demplan` | `ValueError` | An economy or a plan breaks the data model, including an economy a loader read from a file. |
| `PlanFieldAbsent` | `demplan` | `SchemaError` | An accessor needs a plan field the plan declares absent. |
| `ConfigurationError` | `demplan` | `ValueError` | A run cannot be described, or a configuration document cannot be read. |
| `ReferenceInfeasible` | `demplan` | `RuntimeError` | The reference solution's linear program has no optimum. |
| `LoadError` | `demplan` | `ValueError` | A data file cannot be read, or does not have the layout a loader expects. |
| `ValueError` | Python | | A wrong argument: a declaration, a count, a factor, a label. |
| `TypeError` | Python | | An object of the wrong kind: not a `Plan`, a function returning the wrong thing. |
| `NotImplementedError` | Python | | The compiled core lacks a loader (see [Loading data](#loading-data)). |

Three warnings are issued, not raised; the run continues:

| Warning | Import from | Subclass of | Issued when |
|---|---|---|---|
| `PeriodWarning` | `demplan` | `UserWarning` | An evolution rule returns an economy whose `period` is not one more than the last. |
| `WiodLaborGap` | `demplan` | `UserWarning` | `load_wiod` with a labour measure finds producing units without a labour figure. |
| `WiodUnproducedInputs` | `demplan` | `UserWarning` | `load_wiod` finds producing units that use products no unit produces. |

Every demplan error class above except `ReferenceInfeasible` is a `ValueError`, so
`except ValueError` catches all the data-handling errors at once. `except demplan.SchemaError`
catches a breach of the data model wherever it was found: in `Economy(...)`, in a plan check,
or in a file a loader read.

<details>
<summary>Check: each class's parents as Python reports them</summary>

```python
import demplan

for error_class in (demplan.SchemaError, demplan.PlanFieldAbsent, demplan.ConfigurationError,
                    demplan.ReferenceInfeasible, demplan.LoadError, demplan.PeriodWarning,
                    demplan.WiodLaborGap, demplan.WiodUnproducedInputs):
    parents = [parent.__name__ for parent in error_class.__mro__[1:-1]]
    print(error_class.__module__, error_class.__name__, "->", ", ".join(parents))
```

```text
demplan.economy SchemaError -> ValueError, Exception, BaseException
demplan.plan PlanFieldAbsent -> SchemaError, ValueError, Exception, BaseException
demplan.configuration ConfigurationError -> ValueError, Exception, BaseException
demplan.reference ReferenceInfeasible -> RuntimeError, Exception, BaseException
demplan.io LoadError -> ValueError, Exception, BaseException
demplan.periods PeriodWarning -> UserWarning, Warning, Exception, BaseException
demplan.io WiodLaborGap -> UserWarning, Warning, Exception, BaseException
demplan.io WiodUnproducedInputs -> UserWarning, Warning, Exception, BaseException
```

</details>

## Building an economy

Raised by `Economy(...)`, `Economy.from_arrays`, `economy.validate()` and
`dataclasses.replace(economy, ...)`. All are `SchemaError`. The rules behind them are on
[Reference: Economy](Reference-Economy#validation-rules).

| Message | Meaning and fix |
|---|---|
| `<column>: expected a numpy array, got <type>` | You passed a Python list (or a number) for a numeric column. Wrap it: `np.array([...])`. |
| `<column>: expected dtype <expected>, got <actual>` | Wrong number type. Integer columns need `dtype=np.int64`; coefficient and endowment columns need floats (`np.array([1.0, ...])`). |
| `<column>: expected a one-dimensional column, got <n> dimensions` | The column is a table, not a list. Pass one row per entry. |
| `<column>: expected a numpy text array or a list of str, got <type>` | A text column (`technology_kind`) needs text labels. |
| `<column>: expected text labels (a numpy array of dtype kind 'U' or a list of str), got dtype <dtype>` | A text column holds numbers or objects. Pass a list of `str`. |
| `<column>: a text column is one-dimensional, one label per row; got <n> dimensions` | Pass one label per row. |
| `<column>: the label at row <row> is empty` | Every label needs at least one character. |
| `<column>: a list is accepted as a text column only when it holds str, and position <i> holds <a/an> <type>` | A list for a text column holds something other than text. |
| `<column>: the label at row <row> ends in a NUL character, which a numpy text array cannot hold` | Remove the trailing `\0` from the label. |
| `<column>: the label at row <row> holds a lone surrogate, which cannot be encoded as UTF-8` | A label holds a broken character, often from text decoded with the wrong encoding. Read the source file as UTF-8. |
| `period: expected an integer, got <type>` | `period` must be a whole number, such as `0`. |
| `<column>: has <n> rows, expected <m> (<reason>)` | Two columns of one table differ in length. The reason names the table: `one row per commodity`, `one row per producing unit`, `one row per unit input`, `one row per output entry`, `one row per consumer unit`, or `one bound per unit plus a sentinel` for the offsets, which need `n_units + 1` entries. |
| `<column>: must equal the row number, found <value> at row <row>` | `commodity_id`, `unit_id` and `consumer_id` must be 0, 1, 2 and so on. Use `np.arange(n, dtype=np.int64)`. |
| `<column>: <value> at row <row> is outside the commodity range [0, <n>)` | An input or output names a commodity that does not exist. Commodities are numbered from 0. |
| `<column>: row <row> is not finite` | A number is infinity or `NaN` (not a number). Every coefficient and endowment must be an ordinary number. |
| `output_coefficient: entry <entry> (unit <unit>) is <value>; an output coefficient has to be above zero` | An output coefficient is 0 or negative. A unit that does not deliver a commodity does not list it among its outputs. |
| `<offsets>: must start at 0, starts at <value>` | The first offset is always 0. |
| `<offsets>: must end at the input count <n>, ends at <value>` | The last input offset must equal the number of input entries. |
| `<offsets>: must end at the output entry count <n>, ends at <value>` | The same for outputs. |
| `<offsets>: must not decrease, drops from <a> to <b> at row <row>` | Offsets count up: each unit's part starts where the last one ended. |
| `output_offsets: unit <unit> owns no output entry, and every producing unit has at least one` | Two neighbouring output offsets are equal. Every unit makes something. |
| `output_commodity: unit <unit> lists commodity <c> more than once among its output entries` | Merge the two entries into one. |
| `<bag>['<key>']: expected a numpy array or a list of str, got <type>` | An `extra` value is neither an array nor a list of text. |
| `<bag>['<key>']: expected numbers, text labels of dtype kind 'U' or a list of str, got dtype <dtype>` | An `extra` array holds Python objects (dtype `object`), bytes or records with named fields. Store labels as a list of `str` and numbers as a numeric array. |
| `<bag>['<key>']: leading dimension is <shape>, expected <rows> rows (one per <subject>)` | An `extra` array has the wrong number of rows for its table. |
| `consumer_extra['utility_exponent_commodity']: expected a one-dimensional int64 array` | The column map needs `dtype=np.int64`. |
| `consumer_extra['utility_exponent']: expected two dimensions, got <n>, because utility_exponent_commodity maps its columns to commodities` | Give `utility_exponent` one row per consumer unit and one column per mapped commodity. |
| `consumer_extra['utility_exponent_commodity']: has <k> entries, expected one per column of utility_exponent, which has <n>` | The map and the exponent table disagree on the number of columns. |
| `from_arrays: unknown keys <keys>` | A dictionary key is not a field name of `Economy`. Check the spelling. |

## Building or checking a plan

`Plan(...)` raises the first three at construction; `plan.validate(economy)`, the accessors,
`plan_differences` and `technology_margins` raise the others. All are `SchemaError` except
where noted. See [Reference: Plan](Reference-Plan#checks).

| Message | Meaning and fix |
|---|---|
| `Plan.<field> is None, but it is a required field: every mechanism that plans production has both Plan.output and Plan.input_use. The fields a mechanism may declare absent are Plan.consumption, Plan.consumption_commodity and Plan.shared_use.` | Pass an array for `output` and `input_use`. |
| `Plan.<absent> is None while Plan.<present> carries an array. The two describe one quantity -- who gets how much of which commodity -- so a plan either declares both absent or gives both.` | Pass both `consumption` and `consumption_commodity`, or `None` for both. |
| `Plan.valuation['<key>']: expected a float64 array, got <type>. A valuation is refused rather than converted, because converting it would hide that the mechanism computed the quantity in another type.` | Compute the valuation as floats, or build it with `dtype=np.float64`. |
| `Plan.<field>: expected a float64 array` | `output`, `input_use`, `shared_use` or `consumption` holds integers or is not an array. |
| `Plan.<field> has <n> entries but the economy has <m> <what>` | The field's length does not match the economy: `output entries` for `output`, `unit inputs` for `input_use`, `commodities` for `shared_use`. |
| `Plan.consumption_commodity: expected a one-dimensional int64 array` | Build it with `dtype=np.int64`. |
| `Plan.consumption_commodity holds <value> at column <i>, outside the commodity range [0, <n>)` | A consumption column names a commodity that does not exist. |
| `Plan.consumption has shape <shape> but the economy has <n> consumer units and the plan has <k> consumption columns` | `consumption` needs one row per consumer unit and one column per entry of `consumption_commodity`. |
| `Plan.<field>: row <row> is not finite` | A physical field holds infinity or `NaN` (from `validate` only). |
| `Plan.valuation['<key>'] has shape <shape>, but this key is registered as one entry per <thing> and the economy has <n> <things>` | A registered valuation key has the wrong length: prices are one per commodity, `income` and `expenditure` one per consumer unit. |
| `Plan.valuation['<key>'] has shape <shape>, expected a leading dimension of <a> producing units, <b> consumer units or <c> commodities` | A valuation key of your own has a length that matches no table. |
| `Plan.extra['<key>']: expected a numpy array, got <type>` | Wrap the value in `np.array(...)`. |
| `Plan.extra['<key>'] has shape <shape>, expected a leading dimension of <a> producing units, <b> consumer units or <c> commodities` | An `extra` array's length matches no table. |
| `Plan.extra['<key>']: row <row> is not finite` | An `extra` array holds infinity or `NaN`. |
| `Plan.consumption is absent from this plan, and total_consumption needs it because it sums the consumption block over consumer units and files each column under the commodity that column stands for. If your mechanism has no such quantity, total_consumption does not apply to it; if it has one, pass it instead of None.` | `PlanFieldAbsent`. The plan declares consumption absent, so there is nothing to add up. |
| `<one class> and <other class> are not comparable: consumption on a StatedPlan is what the consumer units asked for, and on an AllocatedPlan it is what the mechanism allocated to them. Subtracting one from the other reports a difference in meaning as if it were a difference in the economy. Compare two plans of the same kind, or either against a plain Plan.` | `ValueError` from `require_comparable`. The two class names are `StatedPlan` and `AllocatedPlan`, in the order you passed the plans. |

### Declarations of commodities

`resources=`, `bads=`, `commodities=`, `counted=` and `shared=` all take a one-dimensional
int64 array of distinct commodity numbers. A wrong one raises `ValueError` naming the
argument:

| Message | Meaning and fix |
|---|---|
| `<argument>: expected a one-dimensional int64 array of commodity indices, got <a/an> <type>` | You passed a list or a number. Use `np.array([...], dtype=np.int64)`. |
| `<argument>: expected a one-dimensional int64 array of commodity indices, got dtype <dtype> with <n> dimensions` | The array has the wrong type or shape. |
| `<argument>: commodity <c> is listed more than once` | List each commodity once. |
| `<argument>: <index> is outside the commodity range [0, <n>)` | The commodity does not exist in this economy. |

Inside the reference solution the argument is named after the objective, for example
`minimize_labor: counted_commodities`.

## Running a procedure

Raised by `iterate`, `split_seed` and `run_periods`. `run` passes on whatever your `solve`
raises, unchanged.

| Message | Exception | Meaning and fix |
|---|---|---|
| `max_rounds must be at least 1, got <n>` | `ValueError` | `iterate` needs a round cap of 1 or more. |
| `seed must be an integer, got <type>` | `ValueError` | `split_seed` and `run_periods` need a whole-number seed. |
| `seed must be in [0, 2**64), got <seed>` | `ValueError` | The seed is negative or too large. |
| `n must not be negative, got <n>` | `ValueError` | `split_seed` cannot make a negative number of sub-seeds. |
| `periods must be an integer of at least 1, got <periods>` | `ValueError` | `run_periods` needs one period or more. |
| `advance returned <type> after period <i>, expected an Economy` | `TypeError` | Your evolution rule must return an `Economy`. A function that forgets `return` returns `NoneType`. |
| `next_procedure returned <type> after period <i>, expected an object with a callable solve method` | `TypeError` | Your `next_procedure` must return a procedure. |
| `advance returned an economy with period <p>, expected <q>; pass check_period=False to silence this warning` | `PeriodWarning` (warning) | Your evolution rule did not move `period` on by one. Set `period=economy.period + 1` in `dataclasses.replace`. |

## Using the reference solution

`reference_solution`, `ReferenceProcedure`, the objectives, `linearize` and the tools in
`demplan.tools`. `ValueError` unless noted.

`<label>` is `weights`, `targets` or `counted` for the library's objectives, and
`<objective>: weights`, `<objective>: final_demand_lower_bound` or
`<objective>: counted_commodities` when the reference solution checks an objective, yours or
the library's.

| Message | Meaning and fix |
|---|---|
| `reference_solution needs Leontief technology, every unit labelled 'leontief', but unit <unit> carries technology_kind '<label>'; convert the economy with demplan.tools.linearize.linearize first` | Linearise the economy first, and report that you did. |
| `<reader> needs exactly one output entry per producing unit, but unit <unit> has <n>; joint products are not supported by <reader> yet` | The reader is `the reference solution`, `linearize`, `input_requirements_flat`, `cost_minimizing_inputs_flat` or `CouncilModel`. These cannot read a unit with joint products. |
| `the reference program for <objective> has no optimum: <solver message>` | `ReferenceInfeasible`. The solver message says infeasible or unbounded. Unbounded usually means a commodity the objective rewards can be made from nothing, for example by an idle unit after `linearize`. |
| `<objective>: declares <present> without <absent>; an objective is read as a minimisation only when it carries both of final_demand_lower_bound, counted_commodities` | Your objective has one of the two minimisation attributes. Give it both, or neither. |
| `<objective>: the declaration it optimises has shape <shape>, expected one entry per commodity (<n>,)` | The weights or the floor do not have one entry per commodity. |
| `<label>: shape <shape>, expected one entry per commodity (<n>,)` | `weights` or `targets` has the wrong length for this economy. |
| `<label>: commodity <index> is outside the range [0, <n>)` | A mapping of weights names a commodity that does not exist. |
| `<label>: commodity <key> carries a non-finite value` | A weight in a mapping is infinity or `NaN`. |
| `<label>: every entry must be finite` | A weight, target or floor is infinity or `NaN`. |
| `<label>: commodity <c> carries <value>, and a floor on final consumption cannot be negative` | A target is below 0. |
| `split: <split> is not implemented, only 'equal' is` | `MaximizeWeightedConsumption` knows one split. |
| `<label>: lists no commodity, so the labour the objective minimises is zero for every plan; name the commodities whose input use it totals` | Give the objective at least one labour commodity: in `counted` for `MinimizeLabor`, in `counted_commodities` for an objective you wrote. |
| `allocate: the economy has no consumer unit to split final consumption among` | The economy has no consumer units but the optimum has final consumption. |
| `aggregate: shape <shape>, expected one entry per commodity (<n>,)` | Raised by `allocate` when called with a wrong-length total (from your own code). |
| `linearize: unit <unit> has negative output <value>, which has no reading as a technology` | The anchor plan has a negative output. |
| `linearize: unit <unit> produced <output> while drawing <input> of commodity <c>, a ratio too large for a float64 coefficient` | An almost-idle unit used a large input. Drop it or give it coefficients of your own. |

## Checking a plan or a procedure

`plan_differences`, `period_differences`, `technology_margins` and `input_use_on` also raise
the `SchemaError` messages of [Building or checking a plan](#building-or-checking-a-plan) when a
plan does not fit its economy.

| Message | Exception | Raised by | Meaning and fix |
|---|---|---|---|
| `expected a demplan.Plan, got <type>` | `TypeError` | `plan_differences`, `period_differences` | Pass a `Plan`, not a `RunResult`: use `result.plan`. |
| `price='<key>' names a valuation key registered as one entry per <thing>; a price is one entry per commodity` | `ValueError` | `plan_differences` | `price=` names `income` or `expenditure`, which the library registers as one entry per consumer unit. Name the key your prices are filed under. |
| `price='<key>' names Plan.valuation['<key>'], which has shape <shape>; a price is one entry per commodity, and the economy has <n>` | `ValueError` | `plan_differences` | `price=` names a key that is not a price. |
| `period_differences takes one plan per economy, got <n> economies and <m> plans` | `ValueError` | `period_differences` | The two lists differ in length. With one of either the message says `1 economy` or `1 plan`. |
| `period_differences needs at least one period, got none` | `ValueError` | `period_differences` | The lists are empty. |
| `constraints names <names>, which <is or are> not a cross-period quantity; the quantities are 'cumulative_resource_use', 'consumer_unit_count', 'capital_stock_non_negativity', 'stock_flow_identity'` | `ValueError` | `period_differences`, `run_periods` | Check the spelling. `run_periods` checks `constraints` and `resources` before the first period runs. |
| `Plan.<field> has shape <shape> in one plan and <shape> in the other, so its entries cannot be matched` | `ValueError` | `compare_plans` | The two plans are for different economies. |
| `n must be at least 1, got <n>` | `ValueError` | `check_determinism` | Run at least once. |
| `factor must be a finite number above zero other than 1, got <factor>` | `ValueError` | `check_homogeneity` | Use a factor such as 2.0 or 0.5. |
| `rescale must return a pair (procedure, economy), got <type>` | `TypeError` | `check_homogeneity` | Your rescaling function must `return procedure, economy`. |
| `unit <unit> has <n> output entries, and its technology '<label>' is read with one output. A unit with joint products needs a technology that reads them: build a SeparableTechnology with an output side such as FixedRatios and pass it to technology_margins under the unit's label.` | `ValueError` | `technology_margins` | See [Building a technology](Reference-Checks-And-Residuals#building-a-technology). |
| `the technology for '<label>' returned a margin of shape <shape> for unit <unit>, which has <n> output entries; a margin is one number per output entry` | `ValueError` | `technology_margins` | Your technology's `margin` must return one number per output entry of the unit. |

## Loading data

### Arguments

| Message | Exception | Meaning and fix |
|---|---|---|
| `year is <year>; the WIOD 2016 release covers the years 2000 to 2014, given as an integer` | `ValueError` | `load_wiod` takes a whole number from 2000 to 2014. `2014.0` and `"2014"` are refused too. |
| `labor is <value>; expected None, 'compensation' or 'hours'` | `ValueError` | `load_wiod` knows two labour measures. |
| `labor='hours' needs sea, the path of Socio_Economic_Accounts.xlsx, which holds the hours worked by employees per economy and industry` | `ValueError` | Pass `sea=`. |
| `labor='compensation' needs sea, the path of Socio_Economic_Accounts.xlsx, which holds the compensation of employees per economy and industry` | `ValueError` | Pass `sea=`. |
| `labor='compensation' needs exchange_rates, the path of Exchange_Rates.xlsx, which holds the rate that converts compensation from national currency to US$` | `ValueError` | Pass `exchange_rates=`. |
| `the demplan core does not provide <loader> yet; rebuild the extension module with a core that exports it` | `NotImplementedError` | The compiled part of demplan is older than its Python part. Build the library again ([Tutorial: Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting#building-from-source)). |

### dep1ex files

All `LoadError`. `<reason>` is the operating system's message, in its language.

| Message | Meaning and fix |
|---|---|
| ``cannot read scenario file `<path>`: <reason>`` | The file is not there, or you may not read it. Check the name and the folder you run Python in. |
| ``cannot decompress scenario file `<path>`: <reason>`` | The file is not a complete gzip archive. Download it again. |
| ``scenario file has no `<section>` section`` | The file is not a dep1ex archive. |
| `<record kind> record <n> is not closed` | The file is cut off or damaged. Download it again. |
| ``<record kind> record <n> has no `:<key>` key`` | The same. |
| ``<record kind> record <n>: `:<key>` holds `<text>`, expected a number`` | The same. |
| ``<record kind> record <n>: reading `:<key>`, expected <what>`` | The same. |
| `production unit <n>: the <segment> segment lists <a> commodities but <b> exponents` | The same. |
| ``production unit <n>: `:industry` is <value>, expected 0, 1 or 2`` | The same. |
| ``consumption unit <n>: `:<key>` lists <a> exponents, expected <b> to match the first record`` | The same. |
| `production unit <n>: commodity number <value> in the <section> section is outside the range [1, <bound>]` | The same. |
| `the loaded economy breaches the data model: <rule>` | `SchemaError`, the class `Economy(...)` raises. The file's economy breaks a rule of the data model. |

### WIOD files

All `LoadError`, except the last.

| Message | Meaning and fix |
|---|---|
| ``cannot read `<path>`: <reason>`` | The file is not there, or you may not read it. |
| ``` `<path>` is not a readable zip archive: <message> ``` | The file is damaged or not the release file. `.zip`, `.xlsb` and `.xlsx` files are all zip archives inside. |
| ``` `<path>` holds neither `<entry>` (the table for <year> in the release zip) nor an .xlsb workbook ``` | You passed a zip that is not the release zip `WIOTS_in_EXCEL.zip`. |
| ``cannot read the workbook `<path>`: <message>`` | The workbook is damaged. Download it again. |
| ``the table for <year> is on a sheet named `<year>`, but the workbook has the sheets <sheets>`` | You passed one year's `.xlsb` file with a different `year`. |
| ``the workbook `<path>` has no sheet `<sheet>` `` | `sea` or `exchange_rates` points to the wrong workbook. |
| `cell (<row>, <column>) lies outside the <rows> × <columns> cells the sheet declares` | The workbook is damaged. |
| `WIOT cell (<row>, <column>): expected <what>, found <found>` | The table does not have the release's layout. |
| ``the WIOT has <n> rows coded `<code>` below the product rows, expected exactly one`` | The same. |
| `WIOT cell (<row>, <column>) in <block> holds <found>, expected a number` | The same. |
| `product <region> <industry> has gross output <value> but records intermediate inputs; a product without positive output gets no producing unit, so they would be dropped` | The table records inputs for a product with no output. |
| `the WIOT for <year> records intermediate use <value> of <region> <industry> by <region> <industry>; negative intermediate use is not supported` | A negative input in the table. |
| ``the sheet `<sheet>` has no `<column>` column in its header`` | `sea` or `exchange_rates` points to a workbook without the expected column. |
| `the socio-economic accounts list <variable> for <region> <industry> more than once` | The socio-economic accounts file has a repeated row. |
| ``the exchange-rate workbook lists a rate for <code> twice, under the codes `<first>` and `<second>` `` | `exchange_rates` lists one economy twice, under one code or as both `ROM` and `ROU`. Use the release's `Exchange_Rates.xlsx`. |
| `the loaded economy breaches the data model: <rule>` | `SchemaError`. |

### WIOD warnings

`load_wiod` issues these and returns the table. Hide one with
`warnings.simplefilter("ignore", <warning class>)` once you have read it.

| Message | Warning | Meaning |
|---|---|---|
| `<n> producing units use products that no unit produces, <total> million US$ in all: <products>. These uses are not input entries; each unit's total is in unit_extra['unproduced_input_use'].` | `WiodUnproducedInputs` | Units buy products with no output and no producing unit. Every year of the release has them. See [Reference: Loaders](Reference-Loaders#load_wiod). With one unit the message says `1 producing unit uses`. |
| `<n> producing units have no labour figure, so they have no labour input and unit_extra['labor_observed'] is 0.0: <economy> (<k> units), ...` | `WiodLaborGap` | Units in the listed economies have no labour figure under the chosen measure. With one unit the message says `1 producing unit has no labour figure, so it has no labour input`. |

## Using the Hahnel prefab

`ValueError` unless noted. See [Reference: Hahnel prefab](Reference-Hahnel).

| Message | Raised by | Meaning and fix |
|---|---|---|
| `<reader> needs commodity_extra['hahnel_kind'], which this economy does not carry. It is a text label per commodity naming which of the Hahnel model's five classes the commodity belongs to: <labels>. demplan.load_dep1ex writes it; for an economy built by hand, pass commodity_extra={'hahnel_kind': [...]} with one of those labels per commodity.` | the class helpers, `CouncilModel`, `real_gdp_growth` | The economy has no class labels. |
| `<reader> needs commodity_extra['hahnel_kind'] to hold text labels, one per commodity, and it holds dtype <dtype>. The labels are <labels>.` | the same | The labels are not text. |
| `<reader> reads commodity_extra['hahnel_kind'], which holds '<label>' for commodity <c>. That is not one of the five labels: <labels>.` | the same | A label is misspelt. |
| `CouncilModel is the closed form of the Cobb-Douglas technology with an effort factor, Q = a * e**c * prod(x_j ** b_j), which an economy labels 'hahnel_cobb_douglas_effort'; unit <unit> carries technology_kind '<label>'. If that unit's technology is this one, label it demplan.prefabs.hahnel.TECHNOLOGY, as demplan.load_dep1ex does.` | `HahnelBook2021`, `CouncilModel` | The economy is not a Hahnel economy. |
| `CouncilModel reads each unit's output straight off the production function Q = a * e**c * prod(x_j ** b_j), which has no output coefficient, so a coefficient other than 1 would be ignored without a word; unit <unit> carries output_coefficient <value>. Set every output_coefficient to 1, as demplan.load_dep1ex does.` | `HahnelBook2021`, `CouncilModel` | The Hahnel model has no output coefficient. |
| `CouncilModel needs <bag> keys <keys>` | `HahnelBook2021`, `CouncilModel` | `unit_extra` needs `effort_c`, `effort_s`, `effort_k`; `consumer_extra` needs `entitlement`, `utility_exponent`, `utility_exponent_commodity`. |
| `initial_price: expected a number or a float64 array, got <type>` | `HahnelBook2021.solve` | Pass a number or a float64 array. |
| `initial_price has shape <shape>, but the economy has n_commodities = <n>, one price each` | the same | An array of starting prices needs one per commodity. |
| `initial_price holds <value> for commodity <c>; every price must be finite and above zero` | the same | A starting price is 0, negative or not a number. |
| `<which state>: expected a float64 numpy array, got <type>` | the same | `initial_rule_state`, or the state a price rule returned, is not a float64 array. |
| `<which state> has shape <shape>, but its first dimension has to be n_commodities = <n>` | the same | The rule state needs one row per commodity. |
| `<which state> holds a value that is not finite` | the same | The rule state holds infinity or `NaN`. |

`<which state>` is `initial_rule_state` when you passed one, `the state price_rule.initial_state returned`
for a rule's starting state, and `the state the price rule returned` for the state a rule
returned in a round.

| Message | Raised by | Meaning and fix |
|---|---|---|
| `relative_imbalance needs plan.extra['consumer_demand'], the consumer councils' share of demand, which a plan filed by CouncilModel carries` | `relative_imbalance` | The plan was not made by the councils. |
| `perturb_exponents needs consumer_extra['utility_exponent'], the consumer councils' utility exponents` | `perturb_exponents` | The economy is not a Hahnel economy. |
| `perturb_exponents left <count> of <n> entries of <array> at or below zero; an exponent has to stay above zero, and none is clipped` | `perturb_exponents` | A random step pushed an exponent to 0 or below. |
| `the previous plan has no <keys>, so it was not produced by HahnelBook2021 and a warm start has nothing to start from` | `WarmStart` | Year one's plan lacks `next_indicative_price` or `price_rule_state`. |
| `share must be between 0 and 1, got <share>` | `increasing_returns` | Pass a `share` between 0 and 1. |
| `increment must be finite, got <increment>` | `increasing_returns` | Pass a finite `increment`. |
| `the two economies differ in n_commodities: <a> and <b>` | `real_gdp_growth` | Compare two years of the same economy. |
| `the two economies differ in commodity_extra['hahnel_kind']` | `real_gdp_growth` | The same. |
| `<plan_1 or plan_2> has no valuation['next_indicative_price']` | `real_gdp_growth` | The plan was not made by `HahnelBook2021`. |
| `year one's final goods are worth 0 at <year one's or year two's> final prices; growth is measured relative to that value, so the ratio is undefined` | `real_gdp_growth` | Year one's private and public goods have no value at those prices, so growth has no base to be measured against. |
| `<function> rescales the initial price of a HahnelBook2021, and got <a/an> <type>` | `scale_starting_price`, `scale_nominal_quantities` (`TypeError`) | These rescalings work only on `HahnelBook2021`. |
| `the Hahnel production function needs plan.extra['effort'], which this plan does not carry. ...` | `hahnel.technology()` | The message goes on to say what effort is and how to pass it: `extra={'effort': ...}` with one effort per producing unit. |
| `the Hahnel production function needs unit_extra['effort_c'], which this economy does not carry. ...` | `hahnel.technology()` | Pass `unit_extra={'effort_c': ...}` with one exponent per producing unit. |
| `unit <unit> has <n> output entries, and the Hahnel production function 'hahnel_cobb_douglas_effort' has one output per unit` | `hahnel.technology()` | A unit has joint products. Give each unit one output entry. |
| `the Hahnel production function 'hahnel_cobb_douglas_effort' reads each unit's output straight off Q = a * e**c * prod(x_j ** b_j), which has no output coefficient, so a coefficient other than 1 would be ignored without a word; unit <unit> carries output_coefficient <value>. Set every output_coefficient to 1, as demplan.load_dep1ex does.` | `hahnel.technology()` | The same rule as for `CouncilModel`. |

## Recording a run

All `ConfigurationError`. See [Reference: Run configuration](Reference-Run-Configuration).

| Message | Raised by | Meaning and fix |
|---|---|---|
| `seed must be an integer, got <type>` | `run_configuration` | Pass a whole-number seed. |
| `seed must be in [0, 2**64), got <seed>` | `run_configuration` | The seed is negative or too large. |
| `periods must be an integer of at least 1, got <periods>` | `run_configuration`, `from_json` | Pass `periods` as a whole number of 1 or more. |
| `<advance and/or next_procedure>: a single-period run never calls <it or them>, since run_periods calls the evolution rule and the next-procedure slot only between two periods. Pass periods greater than 1, or leave <it or them> out.` | `run_configuration`, `to_json`, `from_json` | Pass `periods=` to `run_configuration` when the run had several periods. |
| `loader: expected a mapping declaring where the economy came from, or None to record that nothing was declared, got <type>` | `run_configuration` | Pass a dictionary, such as `{"file": "dep1ex01.clj.gz"}`. |
| `loader: is not JSON serialisable: <error>` | `run_configuration` | The loader dictionary holds something JSON cannot store, such as a numpy array. |
| `plan: expected an object carrying absent_fields, which is the one attribute of a plan this document records, and <a/an> <type> has none` | `run_configuration` | Pass `result.plan`, not `result`. |
| `plan.absent_fields: expected a sequence of field names, got the string '<text>'. ...` | `run_configuration` | Only for a plan-like object of your own. |
| `plan.absent_fields: expected a sequence of field names, got <a/an> <type>` | `run_configuration` | The same. |
| `plan.absent_fields: expected field names, got <value>` | `run_configuration` | The same. |
| `<parameter>: <value> is not a number JSON can carry, so this run cannot be written as a configuration document` | `run_configuration` | A parameter of your procedure is `NaN` or infinity. |
| `<module>: has no source file, so its content digest cannot be taken` | `run_configuration` | A library module has no file on disk. |
| `<column>: a structured dtype (<dtype>) has no digest here, because its field names never reach the column header: ... Give each field a column of its own.` | `economy_digest`, `run_configuration` | An `extra` array has named fields. |
| `<column>: a column of dtype '<dtype>' has no digest here, because its bytes are not its values, ...` | `economy_digest`, `run_configuration` | An `extra` array holds Python objects. Store labels as text: a list of `str`. |
| `<column>: a label holds a character UTF-8 cannot encode (<reason>), so the column has no byte form this digest can claim anything about` | `economy_digest`, `run_configuration` | A text label holds an invalid character. |
| `this configuration cannot be written as JSON: <error>` | `to_json` | A field holds something JSON cannot store. |
| `a configuration document is a JSON object, this one is <a/an> <type>` | `from_json` | The file is not a configuration document. |
| `configuration_version: expected an integer, got <type>` | `from_json` | The file was edited by hand. |
| `configuration_version <v>: this library writes and reads version 1, so the document was written by a newer demplan than <version>. Upgrade demplan to read it.` | `from_json` | Install a newer demplan. |
| `'<key>': this version of demplan has no such setting and never had one, so the document was written by a newer library than <version>. Upgrade demplan to read it.` | `from_json` | Upgrade, or remove the key if you added it by hand. With several unknown keys the message has one sentence per key. |
| `these digests were taken under different algorithms, '<a>' and '<b>', so they cannot be compared` | `compare_economy_digests` | Recompute both digests with the same library version. |
| `<recorded or current>: expected an economy digest block, got <a/an> <type>` | `compare_economy_digests` | Pass the `economy` block of a document, or the result of `economy_digest`. |
| `<recorded or current>: this is not an economy digest block, it carries no <keys>. A block comes from economy_digest and holds algorithm, digest, columns.` | `compare_economy_digests` | The same. |
| `<recorded or current>: columns maps a column name to its digest, this one is <a/an> <type>` | `compare_economy_digests` | The same. |

<details>
<summary>When you can meet the three column messages of <code>economy_digest</code></summary>

`Economy` refuses the arrays behind the three messages that start `<column>: a structured
dtype`, `<column>: a column of dtype` and `<column>: a label holds a character` when you build
it, so you meet them only when you pass `economy_digest` an object of your own in place of an
`Economy`.

</details>

Next: [Home](Home).
