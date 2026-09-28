# Reference index

This page lists every public name in demplan, one line each, with a link to the reference page
that describes it. Use it to find what a name you met in someone's code does, or to see what
the library offers before you write something yourself.

Before this page: [Tutorial: Reproducible results](Tutorial-Reproducible-Results).

## How the reference is organised

| Page | Covers |
|---|---|
| [Economy](Reference-Economy) | The data model of one period. |
| [Plan](Reference-Plan) | What a procedure returns, and its accessors. |
| [Running a procedure](Reference-Running) | `run`, `iterate`, `run_periods`, seeds. |
| [Reference solution](Reference-Reference-Solution) | The linear-programming benchmark, objectives, `linearize`, the tools. |
| [Checks and residuals](Reference-Checks-And-Residuals) | Difference reports, indicators, technology margins, self-tests. |
| [Loaders](Reference-Loaders) | `load_dep1ex`, `load_wiod`. |
| [Hahnel prefab](Reference-Hahnel) | The participatory planning procedure of Hahnel (2021). |
| [Run configuration](Reference-Run-Configuration) | The JSON record of a run's settings. |
| [Errors](Reference-Errors) | Every exception and error message. |

Names under [`demplan`](#demplan) are imported with `from demplan import <name>`. The other
sections say which module each name lives in.

On this page:

- [`demplan`](#demplan): [data model](#data-model), [running](#running),
  [reference solution](#reference-solution),
  [checks, differences and indicators](#checks-differences-and-indicators),
  [loading data](#loading-data), [recording a run](#recording-a-run),
  [subpackages](#subpackages)
- [`demplan.prefabs`](#demplanprefabs)
- [`demplan.prefabs.hahnel`](#demplanprefabshahnel)
- [`demplan.tools`](#demplantools)
- [Other modules](#other-modules)

## `demplan`

### Data model

| Name | Kind | What it is | Page |
|---|---|---|---|
| `Economy` | class | One period of an economy: commodities, producing units, consumer units. | [Economy](Reference-Economy) |
| `SchemaError` | exception | An economy or a plan breaks the data model, including an economy read from a file. | [Errors](Reference-Errors#exception-classes) |
| `LEONTIEF` | constant | The technology label `"leontief"`. | [Economy](Reference-Economy#constants) |
| `COBB_DOUGLAS` | constant | The technology label `"cobb_douglas"`. | [Economy](Reference-Economy#constants) |
| `Plan` | class | One period's plan: physical layer plus valuations and extras. | [Plan](Reference-Plan) |
| `StatedPlan` | class | A plan whose `consumption` is what consumer units asked for. | [Plan](Reference-Plan#statedplan-allocatedplan-and-require_comparable) |
| `AllocatedPlan` | class | A plan whose `consumption` is what the mechanism handed out. | [Plan](Reference-Plan#statedplan-allocatedplan-and-require_comparable) |
| `require_comparable` | function | Refuses to compare a stated plan with an allocated one. | [Plan](Reference-Plan#statedplan-allocatedplan-and-require_comparable) |
| `PlanFieldAbsent` | exception | An accessor needs a field the plan declares absent. | [Plan](Reference-Plan#absent-fields) |
| `INDICATIVE_PRICE` | constant | Valuation key `"indicative_price"`. | [Plan](Reference-Plan#extension-layer) |
| `LABOR_VALUE` | constant | Valuation key `"labor_value"`. | [Plan](Reference-Plan#extension-layer) |
| `SHADOW_PRICE` | constant | Valuation key `"shadow_price"`. | [Plan](Reference-Plan#extension-layer) |
| `INCOME` | constant | Valuation key `"income"`. | [Plan](Reference-Plan#extension-layer) |
| `EXPENDITURE` | constant | Valuation key `"expenditure"`. | [Plan](Reference-Plan#extension-layer) |
| `EFFORT` | constant | Extra key `"effort"`. | [Plan](Reference-Plan#extension-layer) |
| `CONSUMER_DEMAND` | constant | Extra key `"consumer_demand"`. | [Plan](Reference-Plan#extension-layer) |
| `core_version` | function | The version of the compiled Rust core, as text. | [Run configuration](Reference-Run-Configuration#every-key-of-the-document) |

### Running

| Name | Kind | What it is | Page |
|---|---|---|---|
| `Procedure` | interface | Any object with `solve(economy, seed) -> Plan`. | [Running](Reference-Running#the-procedure-interface) |
| `run` | function | Runs a procedure once, times it, reports differences. | [Running](Reference-Running#run) |
| `RunResult` | class | What `run` returns: plan, summary, differences. | [Running](Reference-Running#runresult) |
| `RunSummary` | class | Rounds, convergence, divergence, time, trajectory. | [Running](Reference-Running#runsummary) |
| `iterate` | function | The loop tool that lets the library count rounds and watch for divergence. | [Running](Reference-Running#iterate) |
| `IterateResult` | class | What `iterate` returns. | [Running](Reference-Running#iterate) |
| `run_periods` | function | Runs a procedure over several periods. | [Running](Reference-Running#run_periods) |
| `PeriodsResult` | class | Every period of a multi-period run, plus the cross-period report. | [Running](Reference-Running#periodsresult-and-periodresult) |
| `PeriodResult` | class | One period: economy, run result, seeds. | [Running](Reference-Running#periodsresult-and-periodresult) |
| `Advance` | interface | An evolution rule: `(economy, plan, seed) -> Economy`. | [Running](Reference-Running#advance-and-nextprocedure) |
| `NextProcedure` | interface | `(previous_plan) -> Procedure`. | [Running](Reference-Running#advance-and-nextprocedure) |
| `PeriodWarning` | warning | An evolution rule did not move `period` on by one. | [Running](Reference-Running#periodwarning) |
| `split_seed` | function | Derives sub-seeds from one seed. | [Running](Reference-Running#seeds-split_seed-and-rng) |
| `rng` | function | The library's random generator for one seed. | [Running](Reference-Running#seeds-split_seed-and-rng) |

### Reference solution

| Name | Kind | What it is | Page |
|---|---|---|---|
| `reference_solution` | function | Solves a Leontief economy to optimality under an objective. | [Reference solution](Reference-Reference-Solution#reference_solution) |
| `ReferenceResult` | class | Plan, objective value, status. | [Reference solution](Reference-Reference-Solution#reference_solution) |
| `ReferenceInfeasible` | exception | The linear program has no optimum. | [Reference solution](Reference-Reference-Solution#referenceinfeasible) |
| `ReferenceProcedure` | class | `reference_solution` as a procedure. | [Reference solution](Reference-Reference-Solution#referenceprocedure) |
| `Objective` | interface | What a reference solution optimises and how it shares the result. | [Reference solution](Reference-Reference-Solution#writing-your-own-objective) |
| `MinimizeLabor` | class | Meet a consumption floor with the least labour. | [Reference solution](Reference-Reference-Solution#minimizelabor) |
| `MaximizeWeightedConsumption` | class | Maximise a weighted sum of final consumption. | [Reference solution](Reference-Reference-Solution#maximizeweightedconsumption) |

### Checks, differences and indicators

These names are defined in the modules `demplan.technology`, `demplan.differences` and
`demplan.indicators`. Import them from `demplan`.

| Name | Kind | What it is | Page |
|---|---|---|---|
| `plan_differences` | function | Supply minus use, budget difference, non-negativity of one plan. | [Checks](Reference-Checks-And-Residuals#plan_differences) |
| `PlanDifferences` | class | The three reports of `plan_differences`. | [Checks](Reference-Checks-And-Residuals#plan_differences) |
| `MaterialBalance` | class | Supply minus use per commodity. | [Checks](Reference-Checks-And-Residuals#materialbalance) |
| `BudgetDifference` | class | Income minus expenditure per consumer unit. | [Checks](Reference-Checks-And-Residuals#budgetdifference) |
| `NonNegativity` | class | Smallest value and negative count per quantity and price. | [Checks](Reference-Checks-And-Residuals#nonnegativity) |
| `period_differences` | function | Cumulative resource use and consumer-unit counts over periods. | [Checks](Reference-Checks-And-Residuals#period_differences) |
| `PeriodDifferences` | class | What `period_differences` returns. | [Checks](Reference-Checks-And-Residuals#period_differences) |
| `Coverage` | class | One row of the cross-period coverage table. | [Checks](Reference-Checks-And-Residuals#period_differences) |
| `compare_plans` | function | Largest relative difference between two plans, field by field. | [Checks](Reference-Checks-And-Residuals#compare_plans) |
| `PlanComparison` | class | What `compare_plans` returns. | [Checks](Reference-Checks-And-Residuals#compare_plans) |
| `input_use_on` | function | A plan's input use added up over the commodities you name. | [Checks](Reference-Checks-And-Residuals#input_use_on) |
| `technology_margins` | function | What each unit's inputs can deliver minus what the plan records. | [Checks](Reference-Checks-And-Residuals#technology_margins) |
| `TechnologyReport` | class | What `technology_margins` returns. | [Checks](Reference-Checks-And-Residuals#technology_margins) |
| `Technology` | interface | One reading of a technology label. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `SeparableTechnology` | class | A technology made of an input side and an output side. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `InputSide` | interface | How much a unit can run on its inputs. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `OutputSide` | interface | What that much running delivers of each output. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `Leontief` | class | Input side with fixed proportions. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `CobbDouglas` | class | Cobb-Douglas input side. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `SingleOutput` | class | Output side for a unit with one output. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `FixedRatios` | class | Output side for joint products in fixed proportions. | [Checks](Reference-Checks-And-Residuals#building-a-technology) |
| `check_determinism` | function | Solves several times with one seed and compares byte for byte. | [Checks](Reference-Checks-And-Residuals#check_determinism) |
| `DeterminismReport` | class | What `check_determinism` returns. | [Checks](Reference-Checks-And-Residuals#check_determinism) |
| `check_homogeneity` | function | Reruns on rescaled inputs and compares the plans. | [Checks](Reference-Checks-And-Residuals#check_homogeneity) |
| `HomogeneityReport` | class | What `check_homogeneity` returns. | [Checks](Reference-Checks-And-Residuals#check_homogeneity) |

### Loading data

| Name | Kind | What it is | Page |
|---|---|---|---|
| `load_dep1ex` | function | Loads one dep1ex archive. | [Loaders](Reference-Loaders#load_dep1ex) |
| `load_wiod` | function | Loads one year of WIOD 2016. | [Loaders](Reference-Loaders#load_wiod) |
| `WiodTable` | class | What `load_wiod` returns: economy and observed plan. | [Loaders](Reference-Loaders#load_wiod) |
| `LoadError` | exception | A data file cannot be read, or does not have the layout the loader reads. | [Loaders](Reference-Loaders) |
| `WiodUnproducedInputs` | warning | WIOD units use products that no unit produces. | [Loaders](Reference-Loaders#load_wiod) |
| `WiodLaborGap` | warning | WIOD units without a labour figure. | [Loaders](Reference-Loaders#labour) |

### Recording a run

| Name | Kind | What it is | Page |
|---|---|---|---|
| `run_configuration` | function | Describes one run's settings. | [Run configuration](Reference-Run-Configuration#run_configuration) |
| `RunConfiguration` | class | The document, with `to_json` and `from_json`. | [Run configuration](Reference-Run-Configuration#runconfiguration) |
| `ConfigurationError` | exception | A run cannot be described, or a document cannot be read. | [Errors](Reference-Errors#recording-a-run) |
| `economy_digest` | function | Content digest of an economy, whole and per column. | [Run configuration](Reference-Run-Configuration#economy-digest) |
| `compare_economy_digests` | function | Names the columns two digests disagree on. | [Run configuration](Reference-Run-Configuration#economy-digest) |
| `EconomyDigestReport` | class | What `compare_economy_digests` returns. | [Run configuration](Reference-Run-Configuration#economy-digest) |

### Subpackages

| Name | What it is | Page |
|---|---|---|
| `prefabs` | Procedures set up to reproduce a published experiment. | [Hahnel prefab](Reference-Hahnel) |
| `tools` | Optional tools that carry a theory of production. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |

## `demplan.prefabs`

| Name | What it is | Page |
|---|---|---|
| `HahnelBook2021` | The procedure of Hahnel (2021), chapter 9. | [Hahnel prefab](Reference-Hahnel#hahnelbook2021) |
| `hahnel` | The Hahnel prefab package. | [Hahnel prefab](Reference-Hahnel) |

## `demplan.prefabs.hahnel`

| Name | Kind | What it is | Page |
|---|---|---|---|
| `HahnelBook2021` | class | The procedure. | [Hahnel prefab](Reference-Hahnel#hahnelbook2021) |
| `Book2021Rule` | class | The price rule of the program behind the book's tables. | [Hahnel prefab](Reference-Hahnel#book2021rule-and-book_2021_rule) |
| `book_2021_rule` | object | The instance of `Book2021Rule` the procedure uses by default. | [Hahnel prefab](Reference-Hahnel#book2021rule-and-book_2021_rule) |
| `PriceRule` | interface | A price rule the board can run. | [Hahnel prefab](Reference-Hahnel#writing-your-own-rule) |
| `StatelessPriceRule` | class | A rule made from a price function, with an all-zero state. | [Hahnel prefab](Reference-Hahnel#writing-your-own-rule) |
| `stateless` | function | Wraps a price function into a `StatelessPriceRule`. | [Hahnel prefab](Reference-Hahnel#writing-your-own-rule) |
| `CouncilModel` | class | The councils and the board without the loop. | [Hahnel prefab](Reference-Hahnel#councilmodel) |
| `relative_imbalance` | function | Each commodity's relative imbalance, rebuilt from a plan. | [Hahnel prefab](Reference-Hahnel#relative_imbalance) |
| `NEXT_INDICATIVE_PRICE` | constant | Valuation key `"next_indicative_price"`. | [Hahnel prefab](Reference-Hahnel#what-the-plan-carries) |
| `PRICE_RULE_STATE` | constant | Extra key `"price_rule_state"`. | [Hahnel prefab](Reference-Hahnel#what-the-plan-carries) |
| `perturb_exponents` | function | The book's random change between two years; an evolution rule. | [Hahnel prefab](Reference-Hahnel#perturb_exponents) |
| `WarmStart` | class | Builds year two's procedure from year one's plan. | [Hahnel prefab](Reference-Hahnel#warmstart) |
| `increasing_returns` | function | Gives a share of the units increasing returns to scale. | [Hahnel prefab](Reference-Hahnel#increasing_returns) |
| `real_gdp_growth` | function | Real GDP growth between two years, as the book reports it. | [Hahnel prefab](Reference-Hahnel#real_gdp_growth) |
| `scale_starting_price` | function | Rescaling for the start-independence check. | [Hahnel prefab](Reference-Hahnel#homogeneity-checks) |
| `scale_nominal_quantities` | function | Rescaling for the homogeneity-of-degree-zero check. | [Hahnel prefab](Reference-Hahnel#homogeneity-checks) |
| `PRIVATE_GOOD` | constant | Class label `"private_good"`. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `PUBLIC_GOOD` | constant | Class label `"public_good"`. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `INTERMEDIATE` | constant | Class label `"intermediate"`. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `NATURAL_RESOURCE` | constant | Class label `"natural_resource"`. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `LABOR` | constant | Class label `"labor"`. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `private_goods` | function | Indices of the private goods. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `shared_goods` | function | Indices of the public goods. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `intermediate_goods` | function | Indices of the intermediate goods. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `natural_resources` | function | Indices of the natural resources. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `labor` | function | Indices of the kinds of labour. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `resources` | function | Indices of natural resources and labour. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `bads` | function | An empty index array: the model has no bads. | [Hahnel prefab](Reference-Hahnel#commodity-classes) |
| `TECHNOLOGY` | constant | Technology label `"hahnel_cobb_douglas_effort"`. | [Hahnel prefab](Reference-Hahnel#production-function) |
| `technology` | function | The Hahnel production function as a technology. | [Hahnel prefab](Reference-Hahnel#production-function) |

## `demplan.tools`

| Name | What it is | Page |
|---|---|---|
| `unit_of_input` | For each input entry, the unit that owns it. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |
| `segment_sum` | Adds one value per input entry into one value per unit. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |
| `leontief.input_requirements` | Inputs one Leontief unit needs for an output. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |
| `leontief.input_requirements_flat` | Inputs every unit needs, all at once. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |
| `cobb_douglas.cost_minimizing_inputs` | Cheapest input bundle of one Cobb-Douglas unit. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |
| `cobb_douglas.cost_minimizing_inputs_flat` | The same for every unit at once. | [Reference solution](Reference-Reference-Solution#helpers-in-demplantools) |
| `linearize.linearize` | Reads a plan's input ratios as a Leontief technology. | [Reference solution](Reference-Reference-Solution#linearize) |

## Other modules

| Name | Where | What it is | Page |
|---|---|---|---|
| `CUMULATIVE_RESOURCE_USE`, `CONSUMER_UNIT_COUNT`, `CAPITAL_STOCK_NON_NEGATIVITY`, `STOCK_FLOW_IDENTITY` | `demplan.differences` | The four coverage row names, as text constants. | [Checks](Reference-Checks-And-Residuals#period_differences) |

Next: [Reference: Economy](Reference-Economy).
