# Tutorial: Comparing on dep1ex01

This page compares the plan of the iterative procedure on dep1ex01 with the reference solution. It
works through one labour comparison step by step: 96,539.3 units of labour for the iterative
procedure against 53,493.7 for the reference solution. It also shows why that ratio of 1.80 is an
upper bound and not yet a number to quote.

Every step has a counterpart in the small example of
[Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution), which
this page links back to.

**Before this page:** [Tutorial: Comparing with the reference solution](Tutorial-Comparing-With-The-Reference-Solution).

## What you will learn

- Say what the reference solution assumes, and which two objectives ship with the library.
- Convert dep1ex01 with `linearize` so that the reference solution can read it, and say what that
  conversion changes.
- Declare what counts as cost, what is used in common and what must be delivered on dep1ex01.
- Compute the labour ratio of the two plans, and explain why it is an upper bound.

| Section | What you do or learn | You save |
|---|---|---|
| [What the reference solution is](#what-the-reference-solution-is) | The linear program in general, the two objectives that ship, the assumptions built in | |
| [Step 1](#step-1-why-dep1ex-needs-linearize) | See the refusal on dep1ex01, then convert the economy with `linearize` | `reference_needs_leontief.py`, `linearize_unit.py` |
| [Step 2](#step-2-declare-what-you-compare) | Declare what counts as cost, what is shared and what must be delivered | `declarations.py` |
| [Step 3](#step-3-run-the-comparison) | Run the comparison and get the ratio of 1.80 | `compare.py` |
| [Step 4](#step-4-look-closer) | Read the reference plan, and see a different floor move the result | `compare_details.py` |
| [What the comparison does not tell you](#what-the-comparison-does-not-tell-you) | Why 1.80 is an upper bound | |

Open a terminal in the `my-research` folder with the environment active. `dep1ex01.clj.gz` must be
in that folder. Each script runs the procedure and then solves a linear program over 30,000 units;
each takes several seconds.

## What the reference solution is

The [reference solution](Glossary#reference-solution) is a [linear program](Glossary#linear-program): a problem of choosing numbers to make a total as small (or as large) as possible while a set of linear inequalities holds. demplan solves the program with HiGHS, an open-source solver for linear programs that comes with [SciPy](Glossary#scipy).

A linear inequality compares sums of unknowns multiplied by fixed numbers, such as $`2x + 3y \le 10`$.

The program has one unknown per producing unit, how many times the unit runs, and one per commodity the objective asks to deliver as final consumption. It has one inequality per commodity $`c`$:

```math
\text{output of } c + \text{endowment of } c - \text{input use of } c - \text{final consumption of } c \ \ge\ 0
```

It imposes nothing else: no budget, no prices, no behaviour. The [shadow prices](Glossary#shadow-price) come out of the solution; they do not go in.

The small example had four unknowns ($`x_A`$, $`x_B`$, $`x_S`$, $`g`$) and three inequalities, one each for grain, steel and labour. On dep1ex01 the program has 30,000 unknowns for the units, plus one for each of the 200 commodities with a floor, and 500 inequalities.

### Objectives

The library has no default objective, because "best" means nothing until someone says best by what measure. You declare it. Two objectives ship with the library:

- `MinimizeLabor(targets, counted, shared=None)` delivers at least `targets` of final consumption, commodity by commodity, while using as little as possible of the commodities in `counted`. It counts only labour as a cost.
- `MaximizeWeightedConsumption(weights, split="equal", shared=None)` maximises a weighted sum of final consumption. The weights say how much one unit of each commodity counts. You choose them.

In both, `shared` lists the commodities the consumer units use in common. They go into the plan's `shared_use` whole. Every other commodity the objective delivers is divided equally among the consumer units.

The small example used `MinimizeLabor` throughout. This page does not use `MaximizeWeightedConsumption`.

<details>
<summary>The theoretical commitments in each objective</summary>

- Counting only labour as a cost is the position of the labour theory of value, which measures what a good costs by the labour time it takes. Economists still dispute it.
- The weights of `MaximizeWeightedConsumption` are a social welfare function, a rule that ranks outcomes for society as a whole.
- Dividing every non-shared commodity equally among the consumer units is itself a commitment: equal shares, not need or effort.

</details>

### Assumptions built into the program

The program also builds in assumptions that the result does not yet report:

| Assumption | What it means here |
|---|---|
| [Leontief technology](Glossary#leontief-technology) | Each unit uses its inputs in fixed proportions, and doubling its runs doubles its inputs and its output: constant [returns to scale](Glossary#returns-to-scale) |
| One output per unit | A unit with joint products is refused |
| A closed economy | Nothing is imported or exported |
| Non-negativity | No unit runs a negative number of times, and final consumption is never negative |
| Free disposal | The inequality allows a commodity to be left over at the end of the period |

You met three of them in the small example: fixed proportions and doubling in [The floor](Tutorial-Comparing-With-The-Reference-Solution#the-floor-what-must-be-delivered), $`x_A, x_B, x_S \ge 0`$ in the inequalities, and the 924.69 hours of labour left over.

### What the function returns

`reference_solution(economy, objective)` returns a `ReferenceResult`: one object that holds three things.

| Attribute | What it holds |
|---|---|
| `plan` | The optimal plan, an `AllocatedPlan` with the shadow prices in `plan.valuation["shadow_price"]` |
| `objective_value` | The value the objective reached |
| `status` | Always `"optimal"` |

The scripts below store the result under the name `best` and read its parts as `best.plan`, `best.objective_value` and `best.status`. When the program has no optimum, the function raises the error `ReferenceInfeasible` instead of returning.

## Step 1: Why dep1ex needs `linearize`

The dep1ex units do not have Leontief technology, and the linear program cannot read their technology. Pass dep1ex01 straight to the reference solution and it refuses.

Their production function is [Cobb-Douglas](Glossary#cobb-douglas-technology) with an effort factor:

```math
Q = a \cdot e^{c} \cdot x_1^{b_1} \cdot x_2^{b_2} \cdots
```

Here $`Q`$ is the unit's output, $`e`$ the effort its worker council chose and $`x_1, x_2, \dots`$ its inputs; $`a`$, $`c`$ and the exponents $`b_1, b_2, \dots`$ are fixed numbers of each unit. Doubling the inputs does not double the output, so input use is not a fixed number times the output. The inequalities of the program need exactly that, as in the small example, where farm A always used 0.5 hours of labour per tonne.

Create `reference_needs_leontief.py` to see the refusal:

```python
from demplan import MinimizeLabor, load_dep1ex, reference_solution, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

floor = plan.total_consumption(economy)
public = hahnel.shared_goods(economy)
floor[public] = plan.total_output(economy)[public]
objective = MinimizeLabor(floor, counted=hahnel.labor(economy), shared=public)

try:
    reference_solution(economy, objective)
except ValueError as error:
    print("ValueError:", error)
```

What each part of the script does:

| Lines | What they do |
|---|---|
| The first four | Load dep1ex01 and run the iterative procedure, as on the earlier pages. `plan` is the iterative procedure's plan, a `StatedPlan` |
| The next four | State what the optimum has to achieve. `floor` is how much of each commodity it must deliver, and `MinimizeLabor(...)` asks for that floor with as little labour as possible, like `small_reference.py` did. [Step 2](#step-2-declare-what-you-compare) and [step 3](#step-3-run-the-comparison) explain these lines one by one. For now, copy them as they are |
| `try:` … `except ValueError as error:` | Calls `reference_solution`, catches the error it raises and prints the message, as [`small_mistakes.py`](Tutorial-Reading-A-Plan#what-validate-catches-and-what-it-cannot) did |

```sh
python reference_needs_leontief.py
```

```text
ValueError: reference_solution needs Leontief technology, every unit labelled 'leontief', but unit 0 carries technology_kind 'hahnel_cobb_douglas_effort'; convert the economy with demplan.tools.linearize.linearize first
```

The message names the first unit that is not Leontief, unit 0, and its technology label, `hahnel_cobb_douglas_effort`. The last part says what to do.

### Converting the economy

`linearize(economy, plan)` does that conversion. It returns a copy of the economy in which every unit has Leontief technology, with the input proportions the plan chose. Each input coefficient becomes the unit's input use divided by its output.

Create `linearize_unit.py` to see it on unit 0:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021
from demplan.tools.linearize import linearize

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan
fixed = linearize(economy, plan)

window = economy.inputs_of(0)
print("before:", economy.technology_kind[0], economy.input_coefficient[window])
print("after: ", fixed.technology_kind[0], fixed.input_coefficient[window])
print("input use divided by output:", plan.input_use[window] / plan.output[0])
```

```sh
python linearize_unit.py
```

```text
before: hahnel_cobb_douglas_effort [0.15706457 0.15072449 0.15028467 0.15022766 0.15189313]
after:  leontief [0.16524579 0.15744777 0.18432883 0.17990094 0.17269675]
input use divided by output: [0.16524579 0.15744777 0.18432883 0.17990094 0.17269675]
```

Before, the five numbers are Cobb-Douglas exponents: the powers $`b_1, \dots, b_5`$ in the formula above. After, they are input coefficients: units of each input per unit of output, equal to the ratios in the plan.

The values behind each line, for unit 0:

| Line | Its value | What happened |
|---|---|---|
| `fixed = linearize(economy, plan)` | an `Economy` with 30,000 units, all `leontief` | The converted copy. `economy` itself is unchanged |
| `window = economy.inputs_of(0)` | `slice(0, 5, None)` | Unit 0 owns input entries 0 up to, but not including, 5: five inputs |
| `economy.input_commodity[window]` | `[281, 295, 380, 426, 489]` | Its five inputs are commodities 281, 295, 380, 426 and 489. The script does not print this line |
| `plan.input_use[window]` | `[0.665451, 0.6340481, 0.74229912, 0.72446785, 0.69545632]` | How much of each input unit 0 uses in the plan |
| `plan.output[0]` | `4.02703759803499` | How much unit 0 makes: commodity 100, a public good |
| `plan.input_use[window] / plan.output[0]` | `[0.16524579, ...]` | Each input use divided by the output: $`0.665451 / 4.027 = 0.1652`$ |

The last line equals the `after:` line: the Leontief coefficients are exactly these ratios. With them, unit 0 in `fixed` makes 4.027 units from the same inputs as in the plan, and twice as much from twice the inputs.

`linearize` lives in `demplan.tools.linearize`, so it is imported from there. `economy.technology_kind[0]` is unit 0's technology label.

### What linearization changes

This conversion carries three consequences. Keep them in mind for the rest of the page.

1. **It turns decreasing [returns to scale](Glossary#returns-to-scale) into constant returns.** The optimum over the linearized economy can therefore do better than any plan in the real one.
2. **It is anchored on the plan you compare.** The proportions come from the iterative procedure's own plan. A different plan would give a different linearized economy and a different optimum.
3. **An idle unit becomes free.** It gets zero coefficients, so the program becomes unbounded. No unit is idle in this plan. With another mechanism, drop idle units or give them coefficients of your own first.

<details>
<summary>Why each consequence follows</summary>

- **Returns to scale.** In dep1ex01 the input exponents of each unit sum to between 0.75 and 0.85, so doubling a unit's inputs less than doubles its output. After linearization, doubling the inputs doubles the output.
- **Idle units.** A unit that produced nothing gets zero coefficients, so in the linearized economy it produces from nothing. The program then has no finite optimum.

</details>

## Step 2: Declare what you compare

A comparison needs three declarations, and all three are yours:

- **What counts as cost:** `counted=hahnel.labor(economy)`, the 100 kinds of labour.
- **What is used in common:** `shared=hahnel.shared_goods(economy)`, the 100 public goods.
- **What must be delivered:** the floor `targets`, one number per commodity. This comparison asks the optimum to deliver, for each private good, the quantity the consumer councils asked for, and for each public good, the quantity the iterative plan produces.

These are the three declarations of the small example: `counted=[2]`, `shared=[1]` and the floor of 100 tonnes of grain, now with 500 commodities.

`hahnel.labor` and `hahnel.shared_goods` read the dep1ex class labels and return the commodity numbers. The library itself does not know which commodities are labour or public goods; that is why you pass them.

### Printing the three declarations

`declarations.py` builds the three declarations exactly as `compare.py` will in Step 3, and prints a few entries of each. Save it and run it:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

labor = hahnel.labor(economy)
public = hahnel.shared_goods(economy)
print("commodities in dep1ex01:", economy.n_commodities)
print("labour:", len(labor), "commodities, numbered", labor[0], "to", labor[-1])
print("public goods:", len(public), "commodities, numbered", public[0], "to", public[-1])

floor = plan.total_consumption(economy)
print("floor for 0 to 2:           ", floor[0:3].round(1))
print("floor for 100 to 102, before:", floor[100:103].round(1))

floor[public] = plan.total_output(economy)[public]
print("floor for 100 to 102, after: ", floor[100:103].round(1))
print("commodities with a floor above 0:", (floor > 0).sum())
print("stated use of 100 to 102:    ", plan.shared_use[100:103].round(1))
```

```sh
python declarations.py
```

```text
commodities in dep1ex01: 500
labour: 100 commodities, numbered 400 to 499
public goods: 100 commodities, numbered 100 to 199
floor for 0 to 2:            [1074.  1051.6 1025.6]
floor for 100 to 102, before: [0. 0. 0.]
floor for 100 to 102, after:  [1095.2 1056.1 1039.1]
commodities with a floor above 0: 200
stated use of 100 to 102:     [1063.8 1024.2 1006.3]
```

Line by line:

| Line of the script | Its value | What happened |
|---|---|---|
| `labor = hahnel.labor(economy)` | `[400, 401, ..., 499]`, 100 numbers | The commodities labelled labour. This is `counted` |
| `public = hahnel.shared_goods(economy)` | `[100, 101, ..., 199]`, 100 numbers | The commodities labelled public good. This is `shared` |
| `floor = plan.total_consumption(economy)` | 500 numbers: 1074.0, 1051.6, 1025.6, … for the private goods 0 to 99, then 0 for every other commodity | What the consumer councils asked for, added up over the 30,000 councils |
| `floor[public] = plan.total_output(economy)[public]` | entries 100 to 199 replaced: 1095.2, 1056.1, 1039.1, … | Each public good's floor becomes what the iterative plan produces of it |
| `(floor > 0).sum()` | 200 | The 100 private goods and the 100 public goods now have a floor; intermediate goods, natural resources and labour do not |
| `plan.shared_use[100:103]` | 1063.8, 1024.2, 1006.3 | What the councils stated they use of public goods 100 to 102, for comparison. [Step 4](#step-4-look-closer) uses it as another floor |

Why the floor is built in two lines: the public goods are not in the consumption table, so `total_consumption` gives 0 for them ("before"). The second line fills them in ("after").

For each public good the plan produces a little more than the councils stated: 1095.2 against 1063.8 for commodity 100. The floor here uses the larger number.

<details>
<summary>The Python in <code>declarations.py</code>, one piece at a time</summary>

- **`labor[-1]`** is the last entry; a negative position counts from the end.
- **`floor[public]`** picks the entries whose positions are listed in `public`: 100 entries. On the left of `=`, it replaces those entries and leaves the rest alone. `plan.total_output(economy)[public]` on the right picks the same 100 positions from the plan's output per commodity.
- **`floor > 0`** is a boolean mask like the one in [`one_total.py`](Tutorial-Reading-The-dep1ex01-Plan#checking-one-total-by-hand); `.sum()` counts its `True` entries.
- numpy prints `1074.0` as `1074.` to line the numbers up.

</details>

## Step 3: Run the comparison

`compare.py` puts the pieces together: the iterative plan, the three declarations, the linearized economy and the reference solution. Then it compares the labour of the two plans.

Create `compare.py`:

```python
from demplan import MinimizeLabor, input_use_on, load_dep1ex, reference_solution, run
from demplan.prefabs import HahnelBook2021, hahnel
from demplan.tools.linearize import linearize

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan

labor = hahnel.labor(economy)
public = hahnel.shared_goods(economy)

floor = plan.total_consumption(economy)
floor[public] = plan.total_output(economy)[public]

objective = MinimizeLabor(floor, counted=labor, shared=public)
best = reference_solution(linearize(economy, plan), objective)

mechanism_labor = input_use_on(economy, plan, labor)
print("status:", best.status)
print(f"labour, iterative procedure: {mechanism_labor:.1f}")
print(f"labour, reference solution:  {best.objective_value:.1f}")
print(f"ratio: {mechanism_labor / best.objective_value:.2f}")
```

The lines up to `floor[public] = ...` are those of `declarations.py`. What is new: `MinimizeLabor(floor, counted=labor, shared=public)` states the objective, `reference_solution(linearize(economy, plan), objective)` linearizes and solves, and `input_use_on(economy, plan, labor)` adds up the plan's input use of the labour commodities: its total labour.

```sh
python compare.py
```

```text
status: optimal
labour, iterative procedure: 96539.3
labour, reference solution:  53493.7
ratio: 1.80
```

The values behind the output:

| Line of the script | Its value | What happened |
|---|---|---|
| `labor`, `public`, `floor` | as in [Step 2](#step-2-declare-what-you-compare) | 100 kinds of labour, 100 public goods, a floor on 200 commodities |
| `objective = MinimizeLabor(floor, counted=labor, shared=public)` | a `MinimizeLabor` object | The question: deliver `floor`, use as little labour as possible |
| `linearize(economy, plan)` | the Leontief copy of dep1ex01 | As in [Step 1](#step-1-why-dep1ex-needs-linearize) |
| `best = reference_solution(...)` | a `ReferenceResult` | The program with 500 inequalities, solved |
| `best.status` | `'optimal'` | First output line |
| `mechanism_labor = input_use_on(economy, plan, labor)` | `96539.33492170252` | The iterative plan's labour, added over the 100 kinds. Second output line, 96539.3 |
| `best.objective_value` | `53493.736477374805` | The reference plan's labour. Third output line, 53493.7 |
| `mechanism_labor / best.objective_value` | `1.8046848337568244` | Fourth output line, 1.80 |

Under this objective and these declarations, the reference solution delivers the same floor with 55% of the labour: $`53493.7 / 96539.3 = 0.554`$.

`mechanism_labor` is computed on `economy`, the original, because `plan` belongs to it. `{mechanism_labor:.1f}` in the f-string writes the number with one decimal.

> [!NOTE]
> The 1.80 is an upper bound on the gap, not an estimate of it. [What the comparison does not tell you](#what-the-comparison-does-not-tell-you) lists why.

## Step 4: Look closer

Create `compare_details.py`. It repeats the comparison and then reads the reference plan:

```python
from demplan import (
    MinimizeLabor,
    compare_plans,
    input_use_on,
    load_dep1ex,
    plan_differences,
    reference_solution,
    run,
)
from demplan.prefabs import HahnelBook2021, hahnel
from demplan.tools.linearize import linearize

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan
labor = hahnel.labor(economy)
public = hahnel.shared_goods(economy)
fixed = linearize(economy, plan)

floor = plan.total_consumption(economy)
floor[public] = plan.total_output(economy)[public]
best = reference_solution(fixed, MinimizeLabor(floor, counted=labor, shared=public))

print("kind of plan:", type(best.plan).__name__)
print("units that produce nothing:", int((best.plan.output == 0).sum()), "of", economy.n_units)
print("labour in the reference plan:", input_use_on(fixed, best.plan, labor))

comparison = compare_plans(plan, best.plan)
print("largest relative difference:", dict(comparison.max_relative_difference))
print("not compared:", dict(comparison.not_compared))

balance = plan_differences(fixed, best.plan).material_balance
print("supply minus use, smallest:", balance.difference.min())
print("supply minus use, largest:", balance.difference.max())

# The same comparison with the public-good floor set to the level the councils stated.
stated = plan.total_consumption(economy)
stated[public] = plan.shared_use[public]
other = reference_solution(fixed, MinimizeLabor(stated, counted=labor, shared=public))
print(f"labour with the stated public-good level as floor: {other.objective_value:.1f}")
```

The script has four parts after the comparison itself:

1. three facts about the reference plan;
2. `compare_plans`, which compares the two plans field by field;
3. `plan_differences`, which checks the reference plan's [material balance](Glossary#material-balance);
4. a second reference solution with a different floor.

```sh
python compare_details.py
```

```text
kind of plan: AllocatedPlan
units that produce nothing: 29568 of 30000
labour in the reference plan: 53493.7364773748
largest relative difference: {'output': 1.0, 'input_use': 1.0, 'shared_use': 0.0368744946458706}
not compared: {'consumption': 'StatedPlan and AllocatedPlan are not comparable: consumption on a StatedPlan is what the consumer units asked for, and on an AllocatedPlan it is what the mechanism allocated to them. Subtracting one from the other reports a difference in meaning as if it were a difference in the economy. Compare two plans of the same kind, or either against a plain Plan.'}
supply minus use, smallest: -7.933067536214367e-10
supply minus use, largest: 1000.0
labour with the stated public-good level as floor: 51922.7
```

Line by line:

- **`AllocatedPlan`.** The reference plan's consumption is what the optimum hands out, not what anyone asked for.
- **29,568 idle units.** The optimum runs only 432 of the 30,000 worker councils. This is one reason not to read the optimum as a plan anyone would adopt.
- **The labour total** of the reference plan equals the objective value.
- **`compare_plans`** reports, for each field, the largest relative difference between matching entries. Here a value of 1.0 means a unit produces in one plan and is idle in the other.
- **Not compared.** `consumption` of a stated plan and of an allocated plan mean different things, so the library does not subtract one from the other. The reason says so.
- **Material balance.** Neither extreme is a shortage: the smallest is solver rounding, the largest an unused endowment.
- **Another floor.** Set the public-good floor to the level the councils stated, and the optimum needs 51,922.7 units of labour; the ratio becomes 1.86. The floor is a declaration, and it moves the result. Report the one you used.

### The values behind each line

The first half of the script is `compare.py` again, with the linearized economy kept under the name `fixed`. The rest, part by part:

| Line of the script | Its value | What happened |
|---|---|---|
| `type(best.plan).__name__` | `'AllocatedPlan'` | The name of the plan's kind |
| `best.plan.output == 0` | 30,000 `True`/`False` values, one per unit | `True` where the unit makes nothing |
| `int((best.plan.output == 0).sum())` | 29568 | The number of `True` values: idle units. The other 432 run |
| `input_use_on(fixed, best.plan, labor)` | `53493.7364773748` | Labour of the reference plan, computed on `fixed`, the economy it was solved on. The same as `best.objective_value`, `53493.736477374805`, except in the last digits, which are floating-point rounding |
| `comparison = compare_plans(plan, best.plan)` | a `PlanComparison` with two parts | `max_relative_difference` and `not_compared` |
| `dict(comparison.max_relative_difference)` | `{'output': 1.0, 'input_use': 1.0, 'shared_use': 0.0368744946458706}` | One number per field compared |
| `dict(comparison.not_compared)` | `{'consumption': '...'}` | The field left out, with the reason |
| `balance = plan_differences(fixed, best.plan).material_balance` | a `MaterialBalance` | `balance.difference` holds supply minus use, one number per commodity: 500 numbers |
| `balance.difference.min()` | `-7.933067536214367e-10`, at commodity 21, a private good | Supply 1081.8805143010202, use 1081.8805143018135 |
| `balance.difference.max()` | `1000.0`, at commodity 406, a kind of labour | An endowment of 1,000 that the reference plan does not use at all |
| `stated[public] = plan.shared_use[public]` | 1063.8, 1024.2, 1006.3, … for 100 to 102 | The public-good floor set to what the councils stated, not what the plan produced |
| `other.objective_value` | `51922.68593283135` | Labour of the optimum under that floor. $`96539.3 / 51922.7 = 1.86`$ |

The lower floor for public goods asks for less, so the optimum needs less labour, and the ratio rises from 1.80 to 1.86. In [The floor](Tutorial-Comparing-With-The-Reference-Solution#the-floor-what-must-be-delivered) the same thing happened on the small economy: a different floor, a different labour total.

<details>
<summary>The Python in <code>compare_details.py</code>, one piece at a time</summary>

- **`from demplan import ( ... )`** imports seven names. The brackets let the list run over several lines, one name per line.
- **`int(...)`** turns numpy's count into a plain Python whole number, which prints without numpy's decoration.
- **`-7.933067536214367e-10`** is scientific notation: $`-7.9 \times 10^{-10}`$, that is −0.00000000079.

`type(x).__name__`, `dict(...)` and `.min()` work as in [Reading the dep1ex01 plan](Tutorial-Reading-The-dep1ex01-Plan#step-1-list-the-fields) and [The difference report](Tutorial-The-Difference-Report#step-5-the-difference-report).

</details>

<details>
<summary>More on the idle units, the relative differences and the material balance</summary>

**Idle units.** With constant returns and fixed proportions, nothing is gained by spreading production over many units. The optimum runs the units whose proportions need the least labour and closes down the rest: all but 432 of the 30,000 worker councils. This is what a linear program does.

**Relative differences.** `compare_plans` computes, for each field,

```math
\frac{\lvert a - b\rvert}{\max(\lvert a\rvert, \lvert b\rvert)}
```

over matching entries and reports the largest. A value of 1.0 means that at least one entry is zero in one plan and not in the other. `shared_use` differs by at most 3.7%, the gap between what the plan produces of each public good (the floor) and what the councils stated.

**Material balance.** The smallest difference, −7.9 × 10⁻¹⁰, is rounding inside the solver, not a shortage. The largest, 1000.0, is an endowment the optimum leaves entirely unused, which free disposal allows.

**Slightly negative quantities.** For the same reason a quantity in the reference plan can sit slightly below zero, of the order of 1e-14. If you use the reference plan's quantities as the floor of another objective, clip them first with `np.maximum(quantities, 0.0)`: `MinimizeLabor` refuses a negative floor.

</details>

## What the comparison does not tell you

The 1.80 ratio is not yet a finding to quote. Four limits apply:

- **The ratio is an upper bound, not an estimate.** Linearization turns decreasing returns into constant returns, so the optimum is better than any plan the real dep1ex technology allows. The true gap is smaller than 1.80 by an amount this calculation cannot tell you.
- **The benchmark depends on the plan being compared.** The technology the optimum uses came from the iterative procedure's own input proportions.
- **The result does not list its assumptions yet.** `ReferenceResult` reports none of the assumptions built into the program. Until it does, do not quote the 1.80 ratio as a finding.
- **The declarations are yours.** Which commodities count as cost, which are used in common and what the floor is all change the number. The run configuration document does not record them yet, so write them down with any result you report.

The small example showed two of these at work. Doubling the floor doubled every quantity, which is constant returns ([The floor](Tutorial-Comparing-With-The-Reference-Solution#the-floor-what-must-be-delivered)). Changing `counted` changed which farm won ([`counted`](Tutorial-Comparing-With-The-Reference-Solution#counted-what-counts-as-cost)).

<details>
<summary>The built-in assumptions, and the declarations that moved the result on this page</summary>

The assumptions built in are Leontief technology, constant returns after `linearize`, a closed economy, non-negativity and free disposal. [Assumptions built into the program](#assumptions-built-into-the-program) explains each.

On this page, changing only the public-good floor moved the ratio from 1.80 to 1.86 ([Step 4](#step-4-look-closer)).

</details>

<details>
<summary>When <code>reference_solution</code> raises <code>ReferenceInfeasible</code></summary>

When the program has no optimum, `reference_solution` raises `ReferenceInfeasible` with a message that starts `the reference program for minimize_labor has no optimum:` followed by the solver's own explanation.

The most common cause on a first attempt is an unbounded program: some commodity can be produced without inputs while the objective rewards it, for example through an idle unit after `linearize`.

</details>

## Key points

- `reference_solution` needs Leontief technology. `linearize(economy, plan)` gives every dep1ex unit
  fixed coefficients: its input use divided by its output in the plan.
- Linearization turns decreasing returns into constant returns, and it is anchored on the plan you
  compare.
- The three declarations are yours: `counted` (the 100 kinds of labour), `shared` (the 100 public
  goods) and the floor.
- Under these declarations the reference solution needs 53,493.7 units of labour against 96,539.3,
  a ratio of 1.80. With the stated public-good level as the floor, the ratio is 1.86.
- The ratio is an upper bound, not an estimate. Report the declarations with it.

## Exercises

1. The third consequence of [What linearization changes](#what-linearization-changes) is that an
   idle unit becomes free. Check that the iterative plan has no idle unit.

<details>
<summary>Answer</summary>

Count the units whose output is 0, as `compare_details.py` does for the reference plan:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
plan = run(HahnelBook2021(), economy, seed=0).plan
print("units that produce nothing in the iterative plan:", int((plan.output == 0).sum()), "of", economy.n_units)
print("smallest output:", plan.output.min())
```

```text
units that produce nothing in the iterative plan: 0 of 30000
smallest output: 0.10697366336633318
```

No unit is idle, so `linearize` gives every unit coefficients above zero. The smallest output is the
one the non-negativity report showed in [Step 5](Tutorial-The-Difference-Report#step-5-the-difference-report).

</details>

2. A colleague reads the ratio of 1.80 and says the iterative procedure uses 80% more labour than
   necessary. What do you answer?

<details>
<summary>Answer</summary>

That 1.80 is an upper bound on the gap, under declarations the colleague has to know. The optimum
runs on a linearized economy with constant returns, so it can do better than any plan the real
technology allows, and its technology comes from the iterative plan itself. A different floor
already moves the ratio to 1.86. See
[What the comparison does not tell you](#what-the-comparison-does-not-tell-you).

</details>

## Next

[Tutorial: Several periods](Tutorial-Several-Periods). The [Glossary](Glossary) defines the terms used on this page.
