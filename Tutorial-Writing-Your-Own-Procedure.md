# Tutorial: Writing your own procedure

This page shows how to write a coordination procedure of your own and run it with demplan. It first
teaches the part of Python a procedure needs, then writes a first procedure in twenty lines. The
next two pages turn it into an iterative procedure and give it a seed.

From this page on, the tutorial explains what is new and links back to the page that explained the
rest.

**Before this page:** [Tutorial: Changing an economy](Tutorial-Changing-An-Economy).

## What you will learn

- Write a class with fields and a method, and say what `self` is.
- Use `@dataclasses.dataclass(frozen=True)`, and say why settings are then fixed.
- Write a procedure with a `solve(economy, seed)` method that returns a `Plan`, and run it with
  `run`.
- Build each field of the plan so that it lines up with the economy's arrays.

| Section | What you do | You save |
|---|---|---|
| [The Python this page uses](#the-python-this-page-uses) | Learn classes and methods, the part of Python a procedure needs | `python_classes.py` |
| [The interface](#the-interface) | See the one method demplan asks of a procedure | |
| [A first procedure](#a-first-procedure) | Write a first procedure in twenty lines | `first_procedure.py` |
| [Step 4: the `Plan`, field by field](#step-4-the-plan-field-by-field) | See how each field of the plan lines up with the economy's arrays | |

## Before you begin

Open a terminal in the `my-research` folder with the environment active, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back).

- The scripts here import `my_economy.py`, from
  [Typing it in](Tutorial-Building-Your-Own-Economy#typing-it-in), so it has to be in the `my-research`
  folder.
- Save each script below in that folder and run it with `python <name>.py`.

## The Python this page uses

In Python a procedure is a class. This section teaches the four things you need to write one: a
class, a method, `self`, and the line `@dataclasses.dataclass(frozen=True)` that stands above each
class on this page.

It uses a small example from outside planning, a flat income tax, so that the Python is the only
new thing. The tax has two settings: a rate, and an allowance, the part of an income that is not
taxed. The script builds two taxes with different allowances and asks each how much tax is due on
an income of 30,000. Save this as `python_classes.py`:

```python
import dataclasses


@dataclasses.dataclass(frozen=True)
class FlatTax:
    """A tax on the part of an income above an allowance."""

    rate: float
    allowance: float = 0.0

    def due(self, income):
        taxable = max(income - self.allowance, 0.0)
        return self.rate * taxable


plain = FlatTax(rate=0.2)
generous = FlatTax(rate=0.2, allowance=10000.0)
print(plain)
print(generous)
print("tax on 30000:", plain.due(30000.0), "and", generous.due(30000.0))

try:
    plain.rate = 0.3
except dataclasses.FrozenInstanceError as error:
    print("FrozenInstanceError:", error)
```

```sh
python python_classes.py
```

```text
FlatTax(rate=0.2, allowance=0.0)
FlatTax(rate=0.2, allowance=10000.0)
tax on 30000: 6000.0 and 4000.0
FrozenInstanceError: cannot assign to field 'rate'
```

What each line of the output says:

| Output line | Printed by | What it means |
|---|---|---|
| `FlatTax(rate=0.2, allowance=0.0)` | `print(plain)` | `plain` is a `FlatTax` with rate 0.2 and no allowance |
| `FlatTax(rate=0.2, allowance=10000.0)` | `print(generous)` | `generous` has the same rate and an allowance of 10,000 |
| `tax on 30000: 6000.0 and 4000.0` | the third `print` | `plain` taxes all 30,000; `generous` taxes only the 20,000 above its allowance |
| `FrozenInstanceError: cannot assign to field 'rate'` | the `try` block | Changing a setting after the object is built is refused |

The four steps below explain what each part of the script does.

### Step 1: a class, and objects built from it

**A [class](Glossary#class)** is a template for objects of one kind. `class FlatTax:` starts the
template, and the indented lines below it are its contents.

`FlatTax(rate=0.2)` builds one object from the template, and
`FlatTax(rate=0.2, allowance=10000.0)` builds a second one with other settings. The script names
them `plain` and `generous`.

```text
the template          class FlatTax
                        │
            ┌───────────┴────────────┐
objects     plain                    generous
            rate = 0.2               rate = 0.2
            allowance = 0.0          allowance = 10000.0
```

Both objects come from the same template and differ only in their settings.

### Step 2: fields, the settings of each object

**Fields.** `rate: float` and `allowance: float = 0.0` are the settings every `FlatTax` object
carries. Each line gives a name, a colon and the kind of value the field is meant to hold:

- `float` is a number with decimals;
- `int` a whole number;
- `tuple` a fixed list such as `(60.0, 5.0)`;
- `bool` `True` or `False`.

Python does not check that kind. The line's job is to declare the field.

`= 0.0` is a default: `FlatTax(rate=0.2)` leaves `allowance` out, so it is 0.0. A field without a
default has to be given each time.

You read a field with a dot: `generous.allowance` is 10000.0, and `plain.allowance` is 0.0.

### Step 3: a method, and `self`

As a reminder from [Your own evolution rule](Tutorial-Your-Own-Evolution-Rule#writing-your-own-evolution-rule),
`def name(arguments):` starts a [function](Glossary#function), the indented lines below are its
body, and `return` hands a value back.

**A [method](Glossary#method)** is a function defined inside a class: `def due(self, income):`. You
call it on an object, with a dot: `plain.due(30000.0)`.

**`self`** is the object the method was called on. When you write `generous.due(30000.0)`, Python
passes `generous` as `self` and 30000.0 as `income`. So `self.allowance` is 10000.0 and the tax is
$`0.2 \times 20000 = 4000.0`$.

Here is every value inside `due` during the call `generous.due(30000.0)`:

| This line | Its value | What happened |
|---|---|---|
| `def due(self, income):` | `self` is `generous`, `income` is 30000.0 | Python fills the names in the brackets: the object before the dot, then the value in the call |
| `taxable = max(income - self.allowance, 0.0)` | 20000.0 | $`30000 - 10000 = 20000`$, and `max` keeps it because it is larger than 0.0 |
| `return self.rate * taxable` | 4000.0 | $`0.2 \times 20000`$, handed back to the `print` line |

For `plain.due(30000.0)`, `self` is `plain`, whose allowance is 0.0, so `taxable` is 30000.0 and
the result is 6000.0: the first number on the third output line.

You write `self` as the first name in every method's brackets, and you leave it out when you call
the method. demplan calls your procedure's method the same way: `run` writes
`procedure.solve(economy, seed)`, and `self` is your procedure with its settings.

### Step 4: the decorator line

**The line `@dataclasses.dataclass(frozen=True)`** is a decorator: a line that starts with `@`,
stands directly above a class, and hands the class to a function that adds to it.

`dataclasses.dataclass` reads the field lines and writes the rest of the class for you: building
an object from the fields you name, and printing it as `FlatTax(rate=0.2, allowance=0.0)`. A class
built this way is a [dataclass](Glossary#dataclass).

`frozen=True` forbids changing a field after the object is built, which is why
`plain.rate = 0.3` fails. To get a changed copy, use `dataclasses.replace(plain, rate=0.3)`, as for
an `Economy`. That call returns a new object, `FlatTax(rate=0.3, allowance=0.0)`, and leaves
`plain` as it was.

<details>
<summary>A class without the decorator line</summary>

A class can also be written without the decorator line. The tutorial does that once, for a class
with no settings: `BadHarvest` on [Tutorial: Bads and technology margins](Tutorial-Bads-And-Technology-Margins),
which you build with empty brackets, `BadHarvest()`.

</details>

<details>
<summary>The Python in <code>python_classes.py</code>, one piece at a time</summary>

- **`max(a, b)`** is the larger of the two numbers. `max(income - self.allowance, 0.0)` keeps the
  taxable part from going below zero when the income is smaller than the allowance.
- **The docstring** in triple quotes can be the first line of a class, as of a function.

`import dataclasses` and `try:` … `except ... as error:` work as in
[`my_rule.py`](Tutorial-Your-Own-Evolution-Rule#step-5-the-same-rule-with-the-cross-period-report) and
[`small_mistakes.py`](Tutorial-Reading-A-Plan#what-validate-catches-and-what-it-cannot).

</details>

## The interface

A [coordination procedure](Glossary#coordination-procedure) is the part of a planning mechanism
that turns an economy into a plan: the part you study.

demplan asks one thing of it. It is an object with a method `solve` that takes an economy and a
seed and returns a `Plan`:

```text
solve(economy, seed) -> Plan
```

Read the line as: a method named `solve`, with two arguments, that returns (`->`) a `Plan`.

- `economy` is an `Economy`, such as the one `my_economy.py` builds on
  [Building your own economy](Tutorial-Building-Your-Own-Economy#typing-it-in).
- `seed` is a whole number that fixes every random choice; [Using the seed](Tutorial-Using-The-Seed#using-the-seed)
  shows how to use it.
- `Plan` is the library's class for one period's [plan](Glossary#plan): what each producing unit
  makes and uses, and who gets what. [Tutorial: Reading a plan](Tutorial-Reading-A-Plan) goes
  through its fields.

You never call `solve` yourself. You call `run`, and `run` calls `solve`:

```text
you write         result = run(procedure, economy, seed=0)
run calls         procedure.solve(economy, 0)
inside solve      self is procedure, economy is economy, seed is 0
solve returns     a Plan
run returns       result.plan        the Plan solve returned
                  result.summary     rounds, converged, diverged, seconds
                  result.differences what the plan leaves over or short
```

Nothing else is required. You do not register the procedure with the library or add it to the
library's code. Any object with such a method gets:

- the data model;
- `run`;
- the round count;
- the seed tools;
- the difference reports;
- the determinism check.

This page writes procedures as **dataclasses**, like `FlatTax` above: the procedure's settings are
its fields, and its `solve` is a method. Two things make this the right shape here: the settings
show up when you print the object, and [Tutorial: The run configuration](Tutorial-The-Run-Configuration)
records them in the run's configuration file without any work from you.

## A first procedure

The simplest plan anybody could propose: every unit makes exactly what the consumer units request
of its output, and nothing more.

This plan ignores that production itself uses inputs. That is the point: the library will show the
shortfall.

### The economy it runs on

Every script on this page runs on the economy of `my_economy.py`: grain, steel and labour, with
1,000 hours of labour; the farm and the steelworks; north and south. Its input entries are laid out
as in [How inputs and outputs are stored](Tutorial-How-An-Economy-Is-Stored#step-3-the-offsets-mark-where-each-block-starts):
entries 0 to 2 are the farm's, 3 and 4 the steelworks'. Its output entries, one per unit:

```text
output entry         0          1
output_commodity     0 grain    1 steel
output_coefficient   1.0        1.0
unit                 0 farm     1 steelworks
```


### The script

The consumer units' requests are a setting of the procedure. North asks for 60 grain and 5 steel,
south for 40 grain and 5 steel. Save this as `first_procedure.py`:

```python
import dataclasses

import numpy as np
from demplan import Plan, run
from demplan.tools import unit_of_input
from my_economy import economy


@dataclasses.dataclass(frozen=True)
class ProduceWhatIsRequested:
    """Every unit makes exactly what the consumer units request of its output."""

    requests: tuple  # one row per consumer unit, one column per commodity in goods
    goods: tuple     # the commodities the consumer units request

    def solve(self, economy, seed):
        requests = np.array(self.requests)
        goods = np.array(self.goods, dtype=np.int64)
        final = np.zeros(economy.n_commodities)
        final[goods] = requests.sum(axis=0)

        output = final[economy.output_commodity] / economy.output_coefficient
        input_use = economy.input_coefficient * output[unit_of_input(economy)]
        return Plan(
            output=output,
            input_use=input_use,
            consumption=requests,
            consumption_commodity=goods,
            shared_use=np.zeros(economy.n_commodities),
        )


procedure = ProduceWhatIsRequested(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))
result = run(procedure, economy, seed=0)

print("output:", result.plan.output.round(2).tolist())
print("rounds:", result.summary.rounds, "| converged:", result.summary.converged)
print("supply minus use:", result.differences.material_balance.difference.round(2).tolist())
```

```sh
python first_procedure.py
```

```text
output: [100.0, 10.0]
rounds: None | converged: None
supply minus use: [-10.0, -21.0, 942.0]
```

The script has three parts: the imports at the top, the class `ProduceWhatIsRequested`, and four
lines at the bottom that build the procedure, run it and print the result. The five steps below go
through them in order. The values shown are what each line produces for this economy.

### Step 1: the imports

`import dataclasses` brings the decorator of `python_classes.py`; `import numpy as np` and
`from my_economy import economy` are the lines of earlier scripts. The two new names:

| This line | What it makes available |
|---|---|
| `from demplan import Plan, run` | `Plan`, the class every `solve` returns, and `run`, which calls `solve` |
| `from demplan.tools import unit_of_input` | A helper that says which producing unit owns each input entry |

### Step 2: the settings

`requests: tuple` and `goods: tuple` are the procedure's two settings.
`ProduceWhatIsRequested(requests=..., goods=(0, 1))` builds the procedure with them, and inside
`solve` they are `self.requests` and `self.goods`. The `#` after each field starts a comment.

The line `procedure = ProduceWhatIsRequested(requests=((60.0, 5.0), (40.0, 5.0)), goods=(0, 1))`
gives them these values:

| Setting | Value | Read it as |
|---|---|---|
| `self.requests` | `((60.0, 5.0), (40.0, 5.0))` | Row 0, north: 60 grain, 5 steel. Row 1, south: 40 grain, 5 steel |
| `self.goods` | `(0, 1)` | The two columns of `requests` are commodity 0, grain, and commodity 1, steel |

`requests` is a [tuple](Glossary#tuple) of two tuples, one per consumer unit. Laid out as a table:

```text
                  goods[0] = 0 grain   goods[1] = 1 steel
row 0  north      60.0                 5.0
row 1  south      40.0                 5.0
```

### Step 3: `solve`, line by line

`run(procedure, economy, seed=0)` calls `procedure.solve(economy, 0)`. Here is every value inside
`solve` during that call:

| This line | Its value | What happened |
|---|---|---|
| `requests = np.array(self.requests)` | `array([[60., 5.], [40., 5.]])` | The tuple of tuples as a numpy array with 2 rows and 2 columns |
| `goods = np.array(self.goods, dtype=np.int64)` | `array([0, 1])` | The commodity numbers as whole numbers |
| `final = np.zeros(economy.n_commodities)` | `array([0., 0., 0.])` | One zero per commodity: `economy.n_commodities` is 3 |
| `requests.sum(axis=0)` | `array([100., 10.])` | Each column added up: $`60 + 40 = 100`$ grain, $`5 + 5 = 10`$ steel |
| `final[goods] = requests.sum(axis=0)` | `final` is `array([100., 10., 0.])` | 100 written at position 0, 10 at position 1; labour stays 0 |
| `final[economy.output_commodity]` | `array([100., 10.])` | `output_commodity` is `[0, 1]`, so this reads `final[0]` for output entry 0 and `final[1]` for output entry 1 |
| `output = ... / economy.output_coefficient` | `array([100., 10.])` | Divided by `[1.0, 1.0]`, so unchanged |
| `unit_of_input(economy)` | `array([0, 0, 0, 1, 1])` | The unit of each input entry: 0, 1, 2 are the farm's, 3 and 4 the steelworks' |
| `output[unit_of_input(economy)]` | `array([100., 100., 100., 10., 10.])` | Each unit's output, repeated once per input entry it owns |
| `input_use = economy.input_coefficient * ...` | `array([10., 20., 50., 1., 8.])` | `[0.1, 0.2, 0.5, 0.1, 0.8]` times the line above, entry by entry |

So `final` is the total request per commodity: 100 grain, 10 steel, 0 labour. `output` has one
entry per output entry of the economy. `final[economy.output_commodity]` picks, for each unit, the
request for the commodity it makes. Dividing by `output_coefficient` turns a quantity of the
commodity into a level of activity. Both coefficients are 1 here.

`input_use` has one entry per input entry. `unit_of_input(economy)` says which unit owns each
input entry, so `output[unit_of_input(economy)]` repeats each unit's output once per input.
Multiplying by the coefficient gives the quantity used.

<details>
<summary>The Python in <code>solve</code>, one piece at a time</summary>

- **`np.array(x)`** turns a tuple of tuples into a table: `requests[0]` is row 0, `[60., 5.]`.
- **`.sum(axis=0)`** adds a table down its columns: one total per column. `.sum(axis=1)` would add
  across each row instead and give `[65., 45.]`, the total each consumer unit requests.
- **`array[other_array]`** reads one entry for each number in `other_array`. With
  `final = [100., 10., 0.]`, `final[np.array([1, 0])]` is `array([ 10., 100.])`. That is how
  `final[economy.output_commodity]` follows each output entry to its commodity, and how
  `output[unit_of_input(economy)]` follows each input entry to its unit.

`dtype`, `np.zeros`, writing into `final[goods]` and the entry-by-entry `*` and `/` work as on the
pages before; see [`io_table_by_hand.py`](Tutorial-Real-Input-Output-Data#step-4-the-same-steps-in-a-script)
and [`declarations.py`](Tutorial-Comparing-On-dep1ex01#step-2-declare-what-you-compare).

</details>

### Step 4: the `Plan`, field by field

`solve` ends with `return Plan(...)`. A `Plan` is not free-form: each field has to line up with
the economy's arrays, so that entry $`k`$ of the plan and entry $`k`$ of the economy talk about the
same unit or the same commodity. `run` checks the lengths and stops with an error if they do not
match.

| Field | One entry per | Lines up with | Value here |
|---|---|---|---|
| `output` | output entry | `economy.output_commodity` | `[100., 10.]` |
| `input_use` | input entry | `economy.input_commodity` | `[10., 20., 50., 1., 8.]` |
| `consumption` | consumer unit (rows) and requested commodity (columns) | `economy.consumer_id` and `consumption_commodity` | `[[60., 5.], [40., 5.]]` |
| `consumption_commodity` | column of `consumption` | commodity numbers | `[0, 1]` |
| `shared_use` | commodity | `economy.commodity_id` | `[0., 0., 0.]` |

**`output`** has one entry per output entry of the economy, in the order of
`economy.output_commodity`:

```text
output entry         0          1
output_commodity     0 grain    1 steel
unit                 0 farm     1 steelworks
output               100.0      10.0
```

Read a column top to bottom: output entry 0 is the farm's grain, and the plan says the farm makes
100 of it.

**`input_use`** has one entry per input entry, in the order of `economy.input_commodity`. The
table in Step 3 built it like this:

```text
input entry                0      1      2      3      4
unit (unit_of_input)       0      0      0      1      1
input_commodity            0      1      2      1      2
input_coefficient          0.1    0.2    0.5    0.1    0.8
output of that unit        100.0  100.0  100.0  10.0   10.0
input_use                  10.0   20.0   50.0   1.0    8.0
```

Input entry 1, for example, is the farm's steel: the farm makes 100 tonnes of grain and uses 0.2
steel per tonne, so it uses 20 tonnes of steel.

**`consumption`** is who gets what: one row per consumer unit, one column per commodity listed in
`consumption_commodity`. The procedure hands each consumer unit exactly what it asked for, so
`consumption` is the `requests` array itself:

```text
consumption_commodity    0 grain    1 steel
row 0  north             60.0       5.0
row 1  south             40.0       5.0
```

**`consumption_commodity`** names the commodity of each column of `consumption`: `[0, 1]`, grain
and steel. Labour has no column, because nobody requested it.

**`shared_use`** is what the consumer units use in common, zero here. It has one entry per
commodity, `[0., 0., 0.]`: nothing in this economy is used in common, like a park would be.

To see the whole plan, add the line `print(result.plan)` at the end of `first_procedure.py`. It
prints:

```text
Plan(output=array([100.,  10.]), input_use=array([10., 20., 50.,  1.,  8.]), consumption=array([[60.,  5.],
       [40.,  5.]]), consumption_commodity=array([0, 1]), shared_use=array([0., 0., 0.]), valuation=mappingproxy({}), extra=mappingproxy({}))
```

`valuation` and `extra` are the two fields `solve` did not name. They are empty: this procedure
computes no prices and no quantities outside the fixed fields.
[Tutorial: Reading a plan](Tutorial-The-Difference-Report#step-4-valuation-and-extra) explains them.

### Step 5: what the run reports

The last three lines of the script print parts of `result`, what `run` returned:

| This line | Prints | Where the value comes from |
|---|---|---|
| `result.plan.output.round(2).tolist()` | `[100.0, 10.0]` | `output` from the plan, rounded to 2 decimals and turned into a plain list |
| `result.summary.rounds`, `result.summary.converged` | `None`, `None` | The run's summary: how many rounds, and whether the loop settled |
| `result.differences.material_balance.difference` | `[-10.0, -21.0, 942.0]` | The material balance, per commodity |

What the output says:

- `rounds: None`: the procedure computed its plan in one step, and the library saw no loop, so it
  has no round count to report. `None` means "not known", which is different from zero.
- `supply minus use` is the material balance from [Tutorial: Reading a plan](Tutorial-Reading-A-Plan),
  per commodity. Grain is 10 short and steel 21 short, because the farm and the steelworks use
  grain and steel that nobody produced. 942 hours of labour are left over.

As a reminder, supply is output plus endowment, and use is input use plus consumption plus shared
use. Here are the parts, per commodity:

| | grain | steel | labour |
|---|---|---|---|
| Output | 100 | 10 | 0 |
| Endowment | 0 | 0 | 1000 |
| Supply | 100 | 10 | 1000 |
| Input use | 10 (farm) | 21 (20 farm, 1 steelworks) | 58 (50 farm, 8 steelworks) |
| Consumption | 100 (60 north, 40 south) | 10 (5 north, 5 south) | 0 |
| Shared use | 0 | 0 | 0 |
| Use | 110 | 31 | 58 |
| Supply minus use | -10 | -21 | 942 |

The input-use row adds up `input_use` by commodity: input entries 0 for grain; 1 and 3 for steel;
2 and 4 for labour.

## Key points

- A class is a template; `FlatTax(rate=0.2)` builds one object from it. Fields are the settings
  every object carries.
- A method is a function defined inside a class; `self` is the object it was called on.
- `@dataclasses.dataclass(frozen=True)` writes the rest of the class from the fields and forbids
  changing them; `dataclasses.replace` makes a changed copy.
- demplan asks one thing of a procedure: a method `solve(economy, seed)` that returns a `Plan`. You
  call `run`, and `run` calls `solve`.
- Each field of the plan lines up with the economy's arrays: `output` with the output entries,
  `input_use` with the input entries.

## Exercises

1. With the `FlatTax` of `python_classes.py`, what is `generous.due(8000.0)`? And what does a copy
   of `generous` with a rate of 0.25 charge on 30,000?

<details>
<summary>Answer</summary>

An income of 8,000 is below the allowance of 10,000, so `max(8000 - 10000, 0.0)` is 0.0 and no tax
is due. The copy taxes the 20,000 above the allowance at 0.25:

```python
generous = FlatTax(rate=0.2, allowance=10000.0)
print("tax on 8000:", generous.due(8000.0))
print(dataclasses.replace(generous, rate=0.25).due(30000.0))
```

```text
tax on 8000: 0.0
5000.0
```

</details>

2. In `first_procedure.py`, let south request 15 tonnes of steel instead of 5. Work out the steel
   output and the steel shortfall first, then run the script.

<details>
<summary>Answer</summary>

Steel requested is now $`5 + 15 = 20`$, so the steelworks makes 20. Steel used as input is 20 on
the farm and $`0.1 \times 20 = 2`$ in the steelworks, 22 in all, and 20 go to consumers: supply
minus use is $`20 - 42 = -22`$. With
`requests=((60.0, 5.0), (40.0, 15.0))` the script prints:

```text
output: [100.0, 20.0]
rounds: None | converged: None
supply minus use: [-10.0, -22.0, 934.0]
```

Labour is $`1000 - (50 + 0.8 \times 20) = 934`$.

</details>

## Next

[Tutorial: An iterative procedure](Tutorial-An-Iterative-Procedure).
