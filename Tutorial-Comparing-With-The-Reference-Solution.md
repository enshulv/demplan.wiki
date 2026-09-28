# Tutorial: Comparing with the reference solution

The reference solution is the best plan for an economy under an objective you declare. This page
works out what that means on a small economy of three commodities, where you can check every number
by hand: first on paper, then with demplan. The next page,
[Comparing on dep1ex01](Tutorial-Comparing-On-dep1ex01), does the same on dep1ex01 and compares the
labour of the iterative procedure's plan with the reference solution's: 96,539.3 against 53,493.7.

**Before this page:** [Tutorial: The difference report](Tutorial-The-Difference-Report).

## What you will learn

- Turn a question such as "deliver 100 tonnes of grain with as little labour as possible" into a
  linear program: unknowns, one inequality per commodity, and an objective.
- Solve a small linear program by hand, and then with `reference_solution`.
- Say what each of the three declarations does: the floor `targets`, the cost `counted`, and
  `shared`.
- Explain why a linear program leaves some units idle.

| Section | What you do or learn | You save |
|---|---|---|
| [A small example first](#a-small-example-first) | Write down a small economy and the question the reference solution answers | |
| [The linear program, written out](#the-linear-program-written-out) | Turn the question into unknowns, inequalities and an objective, and solve it by hand | |
| [Letting demplan solve it](#letting-demplan-solve-it) | Solve the same program with demplan and read the result line by line | `small_economy.py`, `small_reference.py` |
| [The floor: what must be delivered](#the-floor-what-must-be-delivered) | Change the floor and see every quantity follow | `small_floor.py` |
| [`counted`: what counts as cost](#counted-what-counts-as-cost) | Change what counts as cost and see a different farm win | `small_counted.py` |
| [`shared`: what is used in common](#shared-what-is-used-in-common) | See where a commodity used in common ends up in the plan | `small_shared.py` |
| [From three commodities to 500](#from-three-commodities-to-500) | Match each part of the small example to dep1ex01 | |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in [Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). The scripts of this page need no data file; each finishes in a second or two.

Save every script in the `my-research` folder and run it with `python <name>.py`.

## A small example first

The reference solution answers one question: what is the best plan for this economy, judged by a measure you choose? This section asks that question of an economy small enough to answer on paper.

### The small economy

The three commodities are those of [How an economy is stored](Tutorial-How-An-Economy-Is-Stored#the-economy-on-paper): 0 grain, 1 steel and 2 labour. Only labour has an [endowment](Glossary#endowment), 1,000 hours; grain and steel have to be produced.

Three producing units, one more than before:

| Producing unit | Number | Makes | Uses, for each tonne it makes |
|---|---|---|---|
| farm A | 0 | grain | 0.1 grain, 0.2 steel, 0.5 labour |
| farm B | 1 | grain | 0.1 grain, 0.05 steel, 0.7 labour |
| steelworks | 2 | steel | 0.1 steel, 0.8 labour |

Both farms make grain. Farm A needs more steel and less labour; farm B needs less steel and more labour.

All three units have [Leontief technology](Glossary#leontief-technology): each uses its inputs in fixed proportion to what it makes. Farm A making 10 tonnes of grain uses 1 tonne of grain, 2 of steel and 5 hours of labour; making 20 tonnes, it uses twice as much of each.

Two consumer units, north and south, receive what is delivered as final consumption.

### The question, in words

> Deliver at least 100 tonnes of grain to the consumer units, and use as little labour as possible.

The sentence has two parts, and you will write each one down for demplan:

| Part of the sentence | Name in demplan | Value here |
|---|---|---|
| "at least 100 tonnes of grain" | the floor, `targets` | 100 for grain, 0 for steel and labour |
| "as little labour as possible" | the counted commodities, `counted` | commodity 2, labour |

A third declaration, `shared`, says which commodities the consumer units use in common. It changes nothing in this first question; [`shared`: what is used in common](#shared-what-is-used-in-common) shows what it does.

The question and its declarations together are the [objective](Glossary#objective): what "best" means. demplan has no default one. `MinimizeLabor` is the objective that asks this kind of question.

## The linear program, written out

The reference solution turns the question into a [linear program](Glossary#linear-program) and hands it to a solver. This section writes that program out for the small economy, one part at a time.

### The unknowns

The program chooses four numbers:

| Unknown | Meaning |
|---|---|
| $`x_A`$ | tonnes of grain farm A makes |
| $`x_B`$ | tonnes of grain farm B makes |
| $`x_S`$ | tonnes of steel the steelworks makes |
| $`g`$ | tonnes of grain delivered to the consumer units as final consumption |

In general there is one unknown per producing unit, how many times the unit runs, and one per commodity the floor asks to deliver. Here each run of a unit makes one tonne, so runs and tonnes are the same number.

Steel and labour get no final-consumption unknown, because their floor is 0.

### One inequality per commodity

For each commodity, the program requires that nothing is used that does not exist:

```math
\text{output} + \text{endowment} - \text{input use} - \text{final consumption} \ \ge\ 0
```

With the numbers of the small economy, one line per commodity:

```math
\begin{aligned}
\text{grain:}\quad & (x_A + x_B) + 0 - (0.1\,x_A + 0.1\,x_B) - g \ \ge\ 0
\\ \text{steel:}\quad & x_S + 0 - (0.2\,x_A + 0.05\,x_B + 0.1\,x_S) - 0 \ \ge\ 0
\\ \text{labour:}\quad & 0 + 1000 - (0.5\,x_A + 0.7\,x_B + 0.8\,x_S) - 0 \ \ge\ 0
\end{aligned}
```

Read the grain line from left to right: both farms make grain; there is no grain endowment; each farm puts back 0.1 tonne of grain for every tonne it makes; what remains goes to the consumer units.

Two more kinds of condition complete the rules:

- Nothing is negative: $`x_A, x_B, x_S \ge 0`$.
- The floor: $`g \ge 100`$.

The inequality says "at least 0", not "exactly 0". A commodity may be left over at the end of the period. This is called free disposal.

### The objective

The number to make as small as possible is the labour used, the labour line's input use:

```math
\text{labour} = 0.5\,x_A + 0.7\,x_B + 0.8\,x_S
```

Its three coefficients are the labour each unit uses per run. They are the entries of the unit table whose commodity is in `counted`. With `counted` naming only labour, grain and steel used as inputs cost nothing in this objective.

A problem of this form is a linear program: choose numbers to make a total as small (or as large) as possible, while a set of linear inequalities holds. "Linear" means every term is a fixed number times an unknown.

### Solving it by hand

The small economy can be solved with three observations.

1. **How much grain to make.** Whichever farm makes it, 0.1 of every tonne goes back in as input. To deliver 100 tonnes, the farms must make $`100 / 0.9 = 111.11`$ tonnes.
2. **Which farm.** Count all the labour behind one tonne of grain, including the labour in its steel. One tonne of steel delivered to a farm needs $`1 / 0.9`$ tonnes made, because the steelworks puts 0.1 of each tonne back in; that takes $`0.8 / 0.9 = 0.889`$ hours of labour. So:

   | Farm | Labour on the farm | Labour in its steel | Labour per tonne of grain |
   |---|---|---|---|
   | A | 0.5 | $`0.2 \times 0.889 = 0.178`$ | 0.678 |
   | B | 0.7 | $`0.05 \times 0.889 = 0.044`$ | 0.744 |

   Farm A needs less labour per tonne, so the best plan uses farm A only. Farm B stays idle.
3. **The rest follows.** Farm A makes 111.11 tonnes and uses $`0.2 \times 111.11 = 22.22`$ tonnes of steel. The steelworks makes $`22.22 / 0.9 = 24.69`$ tonnes. The labour is:

```math
0.5 \times 111.11 + 0.8 \times 24.69 = 55.56 + 19.75 = 75.31
```

The best plan delivers 100 tonnes of grain with 75.31 hours of labour. Every other plan that delivers 100 tonnes uses more.

Farm B's idleness is what a linear program does: with fixed proportions, nothing is gained by spreading production over several units, so the cheapest one takes everything. On dep1ex01 the same thing happens to 29,568 of 30,000 units ([Step 4](Tutorial-Comparing-On-dep1ex01#step-4-look-closer)).

## Letting demplan solve it

demplan does the same work in two scripts: one that builds the economy, one that states the objective and solves.

### Building the economy

Save this as `small_economy.py`. It only builds the economy and prints nothing:

```python
import numpy as np
from demplan import LEONTIEF, Economy

economy = Economy(
    period=0,
    # Commodities: 0 grain, 1 steel, 2 labour. Only labour is available without being produced.
    commodity_id=np.array([0, 1, 2], dtype=np.int64),
    endowment=np.array([0.0, 0.0, 1000.0]),
    # Producing units: 0 farm A, 1 farm B, 2 the steelworks.
    unit_id=np.array([0, 1, 2], dtype=np.int64),
    technology_kind=[LEONTIEF, LEONTIEF, LEONTIEF],
    technology_scale=np.array([1.0, 1.0, 1.0]),
    # Farm A uses entries 0 to 2, farm B entries 3 to 5, the steelworks entries 6 and 7.
    input_offsets=np.array([0, 3, 6, 8], dtype=np.int64),
    input_commodity=np.array([0, 1, 2, 0, 1, 2, 1, 2], dtype=np.int64),
    input_coefficient=np.array([0.1, 0.2, 0.5, 0.1, 0.05, 0.7, 0.1, 0.8]),
    # Each unit makes one commodity: both farms grain, the steelworks steel.
    output_offsets=np.array([0, 1, 2, 3], dtype=np.int64),
    output_commodity=np.array([0, 0, 1], dtype=np.int64),
    output_coefficient=np.array([1.0, 1.0, 1.0]),
    # Consumer units: 0 north, 1 south.
    consumer_id=np.array([0, 1], dtype=np.int64),
)
```

The fields hold the two tables of [The small economy](#the-small-economy):

| Fields | What they hold here |
|---|---|
| `commodity_id`, `endowment` | Three commodities; 1,000 of labour, nothing of grain or steel |
| `unit_id`, `technology_kind`, `technology_scale` | Three producing units, all Leontief. Leontief does not read the scale |
| `input_offsets`, `input_commodity`, `input_coefficient` | The "Uses" column of the unit table, one entry per input |
| `output_offsets`, `output_commodity`, `output_coefficient` | The "Makes" column: both farms make grain, the steelworks steel, one tonne per run |
| `consumer_id` | Two consumer units |

The input and output fields are laid out as in [How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#how-inputs-and-outputs-are-stored), now with three units.

<details>
<summary>How <code>small_economy.py</code> stores the three units' inputs</summary>

Each input of each unit is one entry of `input_commodity` and `input_coefficient`, the units in order. `input_offsets` marks where each unit's entries start:

```text
input entry         0     1     2     3     4     5     6     7
input_commodity     0     1     2     0     1     2     1     2
input_coefficient   0.1   0.2   0.5   0.1   0.05  0.7   0.1   0.8
                    └─── farm A ────┘ └─── farm B ────┘ └ steelworks┘
input_offsets       0                 3                 6           8
```

Farm A owns entries 0 up to, but not including, 3: grain 0.1, steel 0.2, labour 0.5. The output fields work the same way, with one output entry per unit.

`LEONTIEF` is the text label `"leontief"`, imported from demplan so it cannot be misspelt.

</details>

### Stating the objective and solving

Save this as `small_reference.py`:

```python
import numpy as np
from demplan import MinimizeLabor, reference_solution
from small_economy import economy

objective = MinimizeLabor(
    targets=np.array([100.0, 0.0, 0.0]),
    counted=np.array([2], dtype=np.int64),
)
best = reference_solution(economy, objective)
plan = best.plan

print("status:", best.status)
print("labour used:", round(best.objective_value, 2))
print("output of farm A, farm B, steelworks:", plan.output.round(2).tolist())
print("made:             ", plan.total_output(economy).round(2).tolist())
print("used as inputs:   ", plan.total_input_use(economy).round(2).tolist())
print("final consumption:", plan.total_consumption(economy).round(2).tolist())
print("grain for north and south:", plan.consumption.round(2).tolist())
```

```sh
python small_reference.py
```

```text
status: optimal
labour used: 75.31
output of farm A, farm B, steelworks: [111.11, 0.0, 24.69]
made:              [111.11, 24.69, 0.0]
used as inputs:    [11.11, 24.69, 75.31]
final consumption: [100.0, 0.0, 0.0]
grain for north and south: [[50.0], [50.0]]
```

demplan found the plan worked out by hand: farm A makes 111.11 tonnes, farm B nothing, the steelworks 24.69, with 75.31 hours of labour.

### Reading `small_reference.py` line by line

`from small_economy import economy` runs `small_economy.py` and takes from it the variable `economy`. This is an [import](Glossary#import); it works because both files are in the same folder.

The lines up to `plan = best.plan` state the question and solve it:

| Line | Its value | What happened |
|---|---|---|
| `targets=np.array([100.0, 0.0, 0.0])` | the floor: grain 100, steel 0, labour 0 | One number per commodity, in commodity order |
| `counted=np.array([2], dtype=np.int64)` | `array([2])` | The commodities whose input use is the cost: only 2, labour |
| `objective = MinimizeLabor(...)` | a `MinimizeLabor` object | It stores the floor and `counted`. No `shared` was given, so no commodity is used in common |
| `best = reference_solution(economy, objective)` | a `ReferenceResult` | demplan built the program of [The linear program, written out](#the-linear-program-written-out) and the solver HiGHS solved it |
| `plan = best.plan` | an `AllocatedPlan` | The best plan. "Allocated" because its consumption is what the optimum hands out |

The `print` lines read the result. Each output line comes from one of them:

| Output line | Expression | Full value | Where it comes from |
|---|---|---|---|
| `status: optimal` | `best.status` | `'optimal'` | A result is only returned when the solver found an optimum |
| `labour used: 75.31` | `best.objective_value` | `75.30864197530865` | The objective: $`0.5 \times 111.11 + 0.8 \times 24.69`$ |
| `output of ...` | `plan.output` | `[111.11111111, 0., 24.69135802]` | One number per producing unit: $`x_A`$, $`x_B`$, $`x_S`$ |
| `made:` | `plan.total_output(economy)` | `[111.11111111, 24.69135802, 0.]` | Output added up per commodity: both farms' grain, the steel, no labour |
| `used as inputs:` | `plan.total_input_use(economy)` | `[11.11111111, 24.69135802, 75.30864198]` | Input use added up per commodity |
| `final consumption:` | `plan.total_consumption(economy)` | `[100., 0., 0.]` | What the consumer units receive, per commodity |
| `grain for north and south:` | `plan.consumption` | `[[50.], [50.]]` | A table: one row per consumer unit, one column per delivered commodity |

The input use per commodity is built from the plan's input entries, `plan.input_use`, one per entry of `input_commodity`:

| Input entry | Unit | Commodity | Input use |
|---|---|---|---|
| 0 | farm A | grain | 11.11 |
| 1 | farm A | steel | 22.22 |
| 2 | farm A | labour | 55.56 |
| 3, 4, 5 | farm B | grain, steel, labour | 0, 0, 0 |
| 6 | steelworks | steel | 2.47 |
| 7 | steelworks | labour | 19.75 |

Steel used as input is $`22.22 + 2.47 = 24.69`$ and labour is $`55.56 + 19.75 = 75.31`$.

Now put the output lines side by side, one row per commodity. Each row is the commodity's inequality from [One inequality per commodity](#one-inequality-per-commodity) with the numbers filled in:

| Commodity | Made | Endowment | Used as inputs | Final consumption | Left over |
|---|---|---|---|---|---|
| grain | 111.11 | 0 | 11.11 | 100 | 0 |
| steel | 24.69 | 0 | 24.69 | 0 | 0 |
| labour | 0 | 1000 | 75.31 | 0 | 924.69 |

- Grain and steel are used up exactly: the optimum makes no more than it needs.
- 924.69 hours of labour are left over. Free disposal allows it, and using more labour would only make the objective worse.
- The 100 tonnes of grain are divided equally: 50 to north, 50 to south. `MinimizeLabor` divides every delivered commodity equally among the consumer units, except those in `shared`.

<details>
<summary>The Python in <code>small_reference.py</code>, one piece at a time</summary>

- **`best.plan`, `best.status`, `best.objective_value`**: a `ReferenceResult` holds three things, and the dot reads one of them.
- **`.round(2)`** rounds every entry of an array to two decimals, as `round(x, 2)` rounds one number.

The other pieces, the imports, the named arguments and `.tolist()`, work as in [`small_plan.py`](Tutorial-Reading-A-Plan#checking-the-hand-calculation-with-a-script).

</details>

<details>
<summary>Optional: the shadow prices of the small example (<code>small_prices.py</code>)</summary>

The solution also carries one [shadow price](Glossary#shadow-price) per commodity: how much labour the optimum would save if one more tonne of the commodity were available for free. They come out of the solution; they do not go in.

Save this as `small_prices.py`:

```python
import numpy as np
from demplan import MinimizeLabor, reference_solution
from small_economy import economy

objective = MinimizeLabor(
    targets=np.array([100.0, 0.0, 0.0]),
    counted=np.array([2], dtype=np.int64),
)
best = reference_solution(economy, objective)
prices = best.plan.valuation["shadow_price"]
print("shadow prices of grain, steel, labour:", prices.round(3).tolist())
```

```sh
python small_prices.py
```

```text
shadow prices of grain, steel, labour: [0.753, 0.889, 0.0]
```

- **Grain, 0.753.** Farm A needs 0.678 hours per tonne made, and 1/0.9 tonnes must be made per tonne delivered: $`0.678 / 0.9 = 0.753`$.
- **Steel, 0.889.** The labour in one tonne of steel, $`0.8 / 0.9`$, worked out in [Solving it by hand](#solving-it-by-hand).
- **Labour, 0.** Labour is left over, so one more free hour saves nothing.

`best.plan.valuation` is the plan's collection of values, and `["shadow_price"]` picks the array stored under that name.

</details>

## The floor: what must be delivered

The floor, `targets`, is the least the optimum must deliver of each commodity, one number per commodity. `small_floor.py` solves the small economy twice, with a floor of 100 and of 200 tonnes of grain:

```python
import numpy as np
from demplan import MinimizeLabor, reference_solution
from small_economy import economy

for grain in [100.0, 200.0]:
    objective = MinimizeLabor(
        targets=np.array([grain, 0.0, 0.0]),
        counted=np.array([2], dtype=np.int64),
    )
    best = reference_solution(economy, objective)
    print(f"floor {grain} grain: labour {best.objective_value:.2f},",
          "output", best.plan.output.round(2).tolist())
```

```sh
python small_floor.py
```

```text
floor 100.0 grain: labour 75.31, output [111.11, 0.0, 24.69]
floor 200.0 grain: labour 150.62, output [222.22, 0.0, 49.38]
```

`for grain in [100.0, 200.0]:` runs the indented lines twice. Each pass builds a new objective with a different floor and solves it again:

| Pass | `grain` | `targets` | Labour | Output of farm A, farm B, steelworks |
|---|---|---|---|---|
| 1 | 100.0 | `[100.0, 0.0, 0.0]` | 75.31 | 111.11, 0, 24.69 |
| 2 | 200.0 | `[200.0, 0.0, 0.0]` | 150.62 | 222.22, 0, 49.38 |

Two things to read from it:

- **The floor moves the result.** The floor is your declaration, and the labour total follows it. On dep1ex01, changing the public-good part of the floor moves the result too ([Step 4](Tutorial-Comparing-On-dep1ex01#step-4-look-closer)).
- **Doubling the floor doubles everything.** That is constant [returns to scale](Glossary#returns-to-scale): Leontief units make twice as much from twice the inputs. dep1ex units do not work that way, which is why the dep1ex01 ratio is only an upper bound ([What the comparison does not tell you](Tutorial-Comparing-On-dep1ex01#what-the-comparison-does-not-tell-you)).

The floor is a lower bound. Delivering more than it asks earns nothing in `MinimizeLabor`, so the optimum delivers exactly the floor, 100.0 or 200.0.

The loop and the f-string work as in [`rounds.py`](Tutorial-Rounds-And-Settings#watch-every-round); a `print(...)` call may continue on the next line while its brackets are open.

## `counted`: what counts as cost

`counted` lists the commodities whose input use the objective adds up. The library does not know which commodities are labour; you name them. `small_counted.py` solves the small economy twice: once counting labour, once counting labour and steel.

```python
import numpy as np
from demplan import MinimizeLabor, input_use_on, reference_solution
from small_economy import economy

labour = np.array([2], dtype=np.int64)
labour_and_steel = np.array([1, 2], dtype=np.int64)

for counted in [labour, labour_and_steel]:
    objective = MinimizeLabor(targets=np.array([100.0, 0.0, 0.0]), counted=counted)
    best = reference_solution(economy, objective)
    print("counted", counted.tolist(), "-> objective value", round(best.objective_value, 2))
    print("   output of farm A, farm B, steelworks:", best.plan.output.round(2).tolist())
    print("   labour used:", round(input_use_on(economy, best.plan, labour), 2))
```

```sh
python small_counted.py
```

```text
counted [2] -> objective value 75.31
   output of farm A, farm B, steelworks: [111.11, 0.0, 24.69]
   labour used: 75.31
counted [1, 2] -> objective value 88.89
   output of farm A, farm B, steelworks: [0.0, 111.11, 6.17]
   labour used: 82.72
```

The two passes of the loop:

| Pass | `counted` | What is minimised | Objective value | Farm used | Labour used |
|---|---|---|---|---|---|
| 1 | `[2]` | labour | 75.31 | A | 75.31 |
| 2 | `[1, 2]` | labour plus steel used as input | 88.89 | B | 82.72 |

In pass 2, steel used as input costs as much as labour. Farm B uses a quarter of farm A's steel, so it wins. The steel used as input is 5.556 tonnes on farm B and 0.617 in the steelworks, $`5.556 + 0.617 = 6.173`$ tonnes, and the objective value is $`82.716 + 6.173 = 88.889`$.

`input_use_on(economy, best.plan, labour)` adds up the plan's input use of the commodities in `labour`: its total labour. In pass 1 it equals the objective value, because the objective counts exactly that.

The same economy and the same floor gave two different "best" plans. What counts as cost is a declaration, and it decides which plan wins. On dep1ex01 you declare the 100 kinds of labour ([Step 2](Tutorial-Comparing-On-dep1ex01#step-2-declare-what-you-compare)).

## `shared`: what is used in common

`shared` lists the commodities the consumer units use in common. Suppose the steel delivered to consumers goes into a bridge between north and south: both use the whole bridge, and one's use does not reduce the other's. That is [shared use](Glossary#shared-use).

`small_shared.py` asks for 100 tonnes of grain and 20 tonnes of steel, once without `shared` and once with steel in `shared`:

```python
import numpy as np
from demplan import MinimizeLabor, reference_solution
from small_economy import economy

floor = np.array([100.0, 20.0, 0.0])
labour = np.array([2], dtype=np.int64)

for shared in [None, np.array([1], dtype=np.int64)]:
    best = reference_solution(economy, MinimizeLabor(floor, counted=labour, shared=shared))
    plan = best.plan
    print("shared:", shared)
    print("   labour used:", round(best.objective_value, 2))
    print("   consumption columns are commodities", plan.consumption_commodity.tolist())
    print("   north and south get", plan.consumption.round(2).tolist())
    print("   shared_use:", plan.shared_use.round(2).tolist())
```

```sh
python small_shared.py
```

```text
shared: None
   labour used: 93.09
   consumption columns are commodities [0, 1]
   north and south get [[50.0, 10.0], [50.0, 10.0]]
   shared_use: [0.0, 0.0, 0.0]
shared: [1]
   labour used: 93.09
   consumption columns are commodities [0]
   north and south get [[50.0], [50.0]]
   shared_use: [0.0, 20.0, 0.0]
```

`shared=None` says no commodity is used in common.

| Pass | `shared` | Labour | `consumption` columns | North and south each get | `shared_use` |
|---|---|---|---|---|---|
| 1 | `None` | 93.09 | grain, steel | 50 grain, 10 steel | nothing |
| 2 | `[1]` | 93.09 | grain | 50 grain | 20 steel |

- **Without `shared`**, the 20 tonnes of steel are divided equally like the grain: 10 each.
- **With steel in `shared`**, the 20 tonnes go whole into `shared_use`, the plan's field for use in common, and to no single consumer unit.
- **The labour is the same.** `shared` changes where the delivered steel is written in the plan, not how much has to be made. In both passes the steelworks makes 46.91 tonnes instead of 24.69, so that 20 tonnes are left for the consumer units, and the labour rises from 75.31 to 93.09.

## From three commodities to 500

dep1ex01 asks the same kind of question of a much larger economy. Each part of the small example has a counterpart:

| Small example | dep1ex01 |
|---|---|
| 3 commodities | 500: private goods, public goods, intermediate goods, natural resources and labour, 100 of each |
| 3 producing units | 30,000 worker councils |
| 2 consumer units | 30,000 consumer councils |
| Leontief technology | Cobb-Douglas technology, which the program cannot read ([Step 1](Tutorial-Comparing-On-dep1ex01#step-1-why-dep1ex-needs-linearize)) |
| `counted=[2]` | `counted=hahnel.labor(economy)`, the 100 kinds of labour |
| `shared=[1]` | `shared=hahnel.shared_goods(economy)`, the 100 public goods |
| floor: 100 tonnes of grain | a floor on each of the 200 private and public goods ([Step 2](Tutorial-Comparing-On-dep1ex01#step-2-declare-what-you-compare)) |
| farm B idle | 29,568 of 30,000 units idle ([Step 4](Tutorial-Comparing-On-dep1ex01#step-4-look-closer)) |

The difference that matters most is the technology row. It is the reason for [Step 1](Tutorial-Comparing-On-dep1ex01#step-1-why-dep1ex-needs-linearize), and the reason the result is an upper bound.

## Key points

- The reference solution answers one question: the best plan for this economy, judged by an
  objective you declare. demplan has no default objective.
- It is a linear program: one unknown per producing unit and per delivered commodity, one
  inequality per commodity, and an objective to make as small as possible.
- `targets` is the floor: the least to deliver of each commodity. `counted` names the commodities
  whose use is the cost. `shared` names the commodities the consumer units use in common.
- With fixed proportions the cheapest unit takes everything, and the others stay idle.
- Doubling the floor doubles every quantity: Leontief units have constant returns to scale.

## Exercises

1. Change `small_floor.py` to solve with floors of 50 and 100 tonnes of grain. Predict the labour
   for 50 before you run it.

<details>
<summary>Answer</summary>

Halving the floor halves every quantity, for the reason doubling doubles it: $`75.31 / 2 = 37.65`$.
With `for grain in [50.0, 100.0]:` the script prints:

```text
floor 50.0 grain: labour 37.65, output [55.56, 0.0, 12.35]
floor 100.0 grain: labour 75.31, output [111.11, 0.0, 24.69]
```

</details>

2. In `small_counted.py`, count steel alone as the cost: `counted=np.array([1], dtype=np.int64)`.
   Which farm wins, and how much labour does the plan use?

<details>
<summary>Answer</summary>

Farm B wins, because it needs a quarter of farm A's steel. Replace `labour_and_steel` by
`steel = np.array([1], dtype=np.int64)` in the loop. The script prints:

```text
counted [2] -> objective value 75.31
   output of farm A, farm B, steelworks: [111.11, 0.0, 24.69]
   labour used: 75.31
counted [1] -> objective value 6.17
   output of farm A, farm B, steelworks: [0.0, 111.11, 6.17]
   labour used: 82.72
```

The objective value, 6.17, is now the steel used as input, 5.556 on farm B and 0.617 in the
steelworks. The plan is the one of pass 2 in [`counted`](#counted-what-counts-as-cost), and uses
82.72 hours of labour.

</details>

## Next

[Tutorial: Comparing on dep1ex01](Tutorial-Comparing-On-dep1ex01).
