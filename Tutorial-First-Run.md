# Tutorial: First run

This page downloads one published economy, runs a planning procedure on it, and explains the four
numbers the run reports. The next page, [Rounds and settings](Tutorial-Rounds-And-Settings), watches
the run round by round and changes its settings one at a time.

The page goes through its script line by line and shows the value each line produces.

**Before this page:** [Tutorial: Installing demplan](Tutorial-Installing-Demplan).

## What you will learn

- Download a published economy and check that the file arrived whole.
- Run a planning procedure on it with a script of eleven lines.
- Say what each line of that script does, and which value it produces.
- Explain what one round of the Hahnel procedure is, and compute a relative imbalance by hand.
- Read the four numbers a run reports: rounds, converged, diverged and seconds.

The steps of this page:

| Step | Script you create |
|---|---|
| [1. Download the data file](#step-1-download-the-data-file) | none |
| [2. Run a planning procedure](#step-2-run-a-planning-procedure) | `first_run.py` |
| [3. What the numbers mean](#step-3-what-the-numbers-mean) | none |

If a script stops with an error, see [If something goes wrong](#if-something-goes-wrong).

## Before you begin

Open a terminal, move into the `my-research` folder and activate the environment, as in
[Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). The prompt starts with
`(.venv)` and ends in `my-research`.

Every file on this page goes into the `my-research` folder, and every command runs there. Nothing
goes into the `demplan` folder: it holds the library only.

## Step 1: Download the data file

The participatory planning experiments of Hahnel, Szczepanczyk and Weisdorf used 40 economies.
Their input files, `dep1ex01` to `dep1ex40`, are public at <https://www.szcz.org/depexperiments/>.

Each file describes one economy: 30,000 worker councils (producing units), 30,000 consumer councils
(consumer units) and 500 commodities.

The files are compressed with gzip, which is what the ending `.gz` means. demplan reads them
compressed; do not unpack them.

1. Download the first one. On Windows, type `curl.exe`, with `.exe`, because in older versions of
   PowerShell `curl` names a different command:

```powershell
curl.exe -sSL -o dep1ex01.clj.gz https://www.szcz.org/depexperiments/dep1ex01.clj.gz
```

On macOS and Linux:

```sh
curl -sSL -o dep1ex01.clj.gz https://www.szcz.org/depexperiments/dep1ex01.clj.gz
```

The download is 56 MB and prints nothing; the prompt comes back when it is done. It took about 35
seconds when these pages were tested.

2. Check the size of the file. On Windows:

```powershell
(Get-Item dep1ex01.clj.gz).Length
```

```text
56130708
```

On macOS and Linux:

```sh
wc -c < dep1ex01.clj.gz
```

The answer is the same number, `56130708`; macOS may print spaces before it.

<details>
<summary>If the number is smaller: the download stopped early</summary>

A smaller number means the download stopped early. Delete the file and download it again.

</details>

<details>
<summary>What the curl options mean</summary>

`-o dep1ex01.clj.gz` names the file to save. `-sSL` makes curl stay quiet unless something goes
wrong and follow the server if it redirects.

</details>

<details>
<summary>Downloading with a browser instead</summary>

You can also download the file with a browser: open <https://www.szcz.org/depexperiments/>, click
`dep1ex01.clj.gz`, and move the downloaded file into the `my-research` folder.

Some browsers unpack `.gz` files on their own and leave a file called `dep1ex01.clj` of
160,896,411 bytes. demplan cannot read that file. If this happens, use curl.

</details>

## Step 2: Run a planning procedure

The script below does three things:

1. it reads the file you downloaded into memory, as an economy;
2. it prints how many commodities, producing units and consumer units the economy has;
3. it runs a planning procedure on the economy and prints four numbers about how the run went.

The procedure is a series of rounds in which the councils propose and the prices are adjusted,
until supply and demand are close enough. Step 3 explains a round in detail.

1. Create a script called `first_run.py` in the `my-research` folder, the way you created
   `check_install.py` on the installation page: `notepad first_run.py` on Windows,
   `touch first_run.py` and `open -e first_run.py` on macOS, `nano first_run.py` on Linux.
2. Paste this into it and save:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
print("commodities:", economy.n_commodities)
print("producing units:", economy.n_units)
print("consumer units:", economy.n_consumers)

result = run(HahnelBook2021(), economy, seed=0)
print("rounds:", result.summary.rounds)
print("converged:", result.summary.converged)
print("diverged:", result.summary.diverged)
print("seconds:", round(result.summary.wall_seconds, 2))
```

3. Run it:

```sh
python first_run.py
```

```text
commodities: 500
producing units: 30000
consumer units: 30000
rounds: 12
converged: True
diverged: False
seconds: 0.74
```

The script needs a few seconds to read the file before it prints anything. The number of seconds
depends on your computer; every other line must match.

If you see an error instead, look at [If something goes wrong](#if-something-goes-wrong) below.

### What each line of the script does

This section goes through `first_run.py` from top to bottom. The values shown are what each line
produces for `dep1ex01.clj.gz`.

#### Lines 1 and 2: making the library's names available

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021
```

A script starts knowing only Python's own names. These two lines are
[imports](Glossary#import): they fetch names from the demplan library so the rest of the script can
use them.

| Line | Makes available | What it is |
|---|---|---|
| `from demplan import load_dep1ex, run` | `load_dep1ex` | A function that reads a dep1ex file |
| | `run` | A function that runs a procedure on an economy |
| `from demplan.prefabs import HahnelBook2021` | `HahnelBook2021` | A [prefab](Glossary#prefab) |

A prefab is a procedure set up to reproduce a published study. `HahnelBook2021` is the iterative
price procedure of Hahnel (2021), *Democratic Economic Planning*, chapter 9, with the price-update
rule of the program that produced the book's tables.

`demplan.prefabs` is the part of the library that holds the prefabs; the dot means "inside".

#### Line 3: reading the file

```python
economy = load_dep1ex("dep1ex01.clj.gz")
```

`load_dep1ex("dep1ex01.clj.gz")` reads the file and returns an [economy](Glossary#economy): an
object of the library's class `Economy`, which holds everything the file says about one period, in
memory. The `=` sign stores it under the name `economy`, so later lines can use it. The `=` sign
gives a name to a result; it is not an equation.

An economy is a set of tables: one row per commodity, one row per producing unit, one row per
consumer unit. `economy.` followed by a name reads one part of it. The parts this page uses:

| Expression | Value | What it is |
|---|---|---|
| `economy.n_commodities` | `500` | Rows in the commodity table |
| `economy.n_units` | `30000` | Rows in the producing-unit table: the worker councils |
| `economy.n_consumers` | `30000` | Rows in the consumer table: the consumer councils |
| `economy.commodity_extra["hahnel_kind"][:3]` | `array(['private_good', 'private_good', 'private_good'], dtype='<U16')` | The [class label](Glossary#hahnel-class-label) of commodities 0, 1 and 2 |
| `economy.endowment[0]` | `0.0` | The [endowment](Glossary#endowment) of commodity 0 |
| `economy.endowment[300]` | `1000.0` | The endowment of commodity 300 |

`[0]` picks entry 0 of a list of numbers; `[:3]` picks entries 0, 1 and 2. Python counts from 0.

The 500 commodities come in five blocks of 100, one block per class label. Only the last two
blocks have an endowment:

| Commodities | `hahnel_kind` | Endowment |
|---|---|---|
| 0 to 99 | `private_good` | 0 |
| 100 to 199 | `public_good` | 0 |
| 200 to 299 | `intermediate` | 0 |
| 300 to 399 | `natural_resource` | 1000 |
| 400 to 499 | `labor` | 1000 |

So the economy has 1000 units of each natural resource and each kind of labour, and everything
else has to be produced. [Step 7](Tutorial-Rounds-And-Settings#step-7-change-the-endowment) changes the 1000.

<details>
<summary>What else the economy holds</summary>

Each producing unit makes one commodity and uses a few others as inputs. Producing unit 0, for
example, makes commodity 100 and uses commodities 281, 295, 380, 426 and 489.

Each worker council also carries three numbers that describe its effort,
`economy.unit_extra["effort_c"]`, `["effort_k"]` and `["effort_s"]`. Each consumer council carries
an entitlement, `economy.consumer_extra["entitlement"]` (5000 for councils 0 and 1), and its
utility exponents. `HahnelBook2021` reads these. You do not need them on this page;
[Tutorial: Building your own economy](Tutorial-Building-Your-Own-Economy) explains how an economy
is laid out.

</details>

#### Lines 4 to 6: printing three counts

```python
print("commodities:", economy.n_commodities)
print("producing units:", economy.n_units)
print("consumer units:", economy.n_consumers)
```

`print` writes its items on one line, with a space between them. The first item is text in quotes,
printed as it is; the second is a number read off the economy, from the table above. These three
lines print the first three lines of the output:

```text
commodities: 500
producing units: 30000
consumer units: 30000
```

#### Line 7: running the procedure

```python
result = run(HahnelBook2021(), economy, seed=0)
```

`HahnelBook2021()` creates the procedure with its default settings. The empty brackets mean "no
changes to the defaults". The defaults are:

| Setting | Default | What it means |
|---|---|---|
| `threshold_pct` | `5.0` | Stop when the worst imbalance is below 5%. [Step 5](Tutorial-Rounds-And-Settings#step-5-change-the-threshold) changes it |
| `max_rounds` | `250` | Stop after 250 rounds at most. [Step 6](Tutorial-Rounds-And-Settings#step-6-when-the-round-cap-runs-out) changes it |
| `initial_price` | `700.0` | Every price starts at 700 |
| `initial_rule_state` | `None` | Where the price-update rule starts. `None` means its own starting point |
| `record_trajectory` | `False` | Whether to keep the plan of every round. [Watch every round](Tutorial-Rounds-And-Settings#watch-every-round) sets it to `True` |
| `price_rule` | `None` | The price-update rule. `None` means the rule of the program behind the book's tables |

`run(HahnelBook2021(), economy, seed=0)` runs the procedure on the economy with
[seed](Glossary#seed) 0, and stores what came back under the name `result`. [Step 4](Tutorial-Rounds-And-Settings#step-4-change-the-seed)
explains the seed.

`run` starts a clock, lets the procedure work round after round, stops the clock, and hands back a
`RunResult`. That is an object with three parts:

| Part | What it holds | Where it is explained |
|---|---|---|
| `result.plan` | The plan: who produces, uses and consumes how much of what, and the prices | [Tutorial: Reading a plan](Tutorial-Reading-A-Plan) |
| `result.summary` | How the run went | The next section |
| `result.differences` | What the plan leaves over or short, per commodity | [Reading a plan, step 5](Tutorial-The-Difference-Report#step-5-the-difference-report) |

Printed as a whole, `result.summary` looks like this on the run traced for this page:

```text
RunSummary(rounds=12, converged=True, diverged=False, wall_seconds=1.7776639999938197, trajectory=None)
```

#### Lines 8 to 11: printing the summary

```python
print("rounds:", result.summary.rounds)
print("converged:", result.summary.converged)
print("diverged:", result.summary.diverged)
print("seconds:", round(result.summary.wall_seconds, 2))
```

`result.summary` describes how the run went. These four lines print its parts, one per line:

| Expression | Value | What it means |
|---|---|---|
| `result.summary.rounds` | `12` | The procedure ran 12 rounds |
| `result.summary.converged` | `True` | It stopped because the stopping rule held |
| `result.summary.diverged` | `False` | No quantity became infinite or undefined |
| `result.summary.wall_seconds` | `1.7776639999938197` on the traced run | How long the procedure took, in seconds |
| `round(result.summary.wall_seconds, 2)` | `1.78` on the traced run | The same, rounded to 2 decimals. The output above shows `0.74` from another computer |
| `result.summary.trajectory` | `None` | The plan of every round, kept only when `record_trajectory` is `True`. This script does not print it |

`True` and `False` are Python's two answers to a yes-or-no question. `None` means "no value".
Step 3 explains each of the printed numbers.

<details>
<summary>The Python in <code>first_run.py</code>, one piece at a time</summary>

- **`from demplan import load_dep1ex, run`** reads as "from the library `demplan`, make the names
  `load_dep1ex` and `run` available". Several names are separated by commas.
- **`"dep1ex01.clj.gz"`** is text, called a string. The quotes mark where it starts and ends; they
  are not part of the text.
- **`load_dep1ex(...)`** calls a [function](Glossary#function): it runs the function on what is
  between the brackets, and the whole expression stands for what the function returns.
- **`name = expression`** computes the expression on the right and stores the result under the name
  on the left.
- **`economy.n_units`** reads the part called `n_units` of the object `economy`. The dot means
  "the part of … called …".
- **`seed=0`** passes a value by name: the function has a setting called `seed`, and this sets it
  to 0. `HahnelBook2021(threshold_pct=3.0)` in [step 5](Tutorial-Rounds-And-Settings#step-5-change-the-threshold) works the same
  way.
- **`result.summary.rounds`** reads two dots deep: the part `summary` of `result`, then the part
  `rounds` of that.
- **`round(x, 2)`** rounds the number `x` to 2 decimals.

</details>

## Step 3: What the numbers mean

This step explains what a round is and how the imbalance is measured, then reads the four printed
numbers. The next page prints the state of the run after every round.

### What one round is

Each round of `HahnelBook2021` has three parts:

1. Every worker council proposes the output and inputs that are best for it at the current
   [indicative prices](Glossary#indicative-price).
2. Every consumer council states what its entitlement buys at those prices.
3. The [facilitation board](Glossary#facilitation-board) measures, for each commodity, the
   [relative imbalance](Glossary#relative-imbalance) between supply and demand, and moves each
   price against its imbalance: down where supply exceeds demand, up where it falls short.

In a picture:

```text
prices of this round
   │
   ├──► every worker council proposes output and inputs ───┐
   └──► every consumer council states what it asks for ────┤
                                                           ▼
                        supply and demand of each of the 500 commodities
                                                           │
                                                           ▼
                        relative imbalance of each commodity
                                                           │
           worst imbalance below the threshold? ── yes ──► stop: this round's plan is the result
                                                           │ no
                                                           ▼
           new prices: up where demand is larger, down where supply is larger
                                                           │
                                                           ▼
                                                   the next round
```

The run starts with every price at 700. It stops when the worst imbalance over all 500 commodities
is below the threshold, 5% by default.

A [round](Glossary#round) is one pass through this picture. The plan the run returns, `result.plan`,
is what the councils proposed and asked for in the last round.

### How the imbalance is measured

For one commodity:

- **supply** is what the producing units make of it, plus its endowment;
- **demand** is what the producing units use of it as input, plus what the consumer councils ask
  for.

The relative imbalance is the gap between the two, divided by their average. Written with $`s`$ for
supply and $`d`$ for demand:

```math
v = \left\lvert \frac{2\,(s - d)}{s + d} \right\rvert = \frac{\lvert s - d \rvert}{(s + d)/2}
```

The bars $`\lvert \ldots \rvert`$ drop the sign, so a shortage and a surplus of the same size give
the same imbalance. The board still knows which one it is, because it compares $`s`$ and $`d`$ to
decide which way to move the price.

A small example with three commodities:

| Commodity | Supply $`s`$ | Demand $`d`$ | $`2(s - d) / (s + d)`$ | Imbalance $`v`$ |
|---|---|---|---|---|
| A | 110 | 90 | $`40 / 200`$ | 0.20, that is 20% |
| B | 100 | 98 | $`4 / 198`$ | 0.0202, that is 2.02% |
| C | 50 | 52 | $`-4 / 102`$ | 0.0392, that is 3.92% |

The worst imbalance is the largest of the three, 20%, from commodity A. It is above 5%, so this
economy would need another round, even though B and C are already below 5%.

The largest possible imbalance is 2, that is 200%: it happens when one side is 0 and the other is
not. When both sides are 0, the library counts the imbalance as 0.

The library computes an imbalance as a fraction, so 5% is 0.05; [step 5](Tutorial-Rounds-And-Settings#step-5-change-the-threshold)
prints it as a percentage.

The same computation on dep1ex01, for commodity 0 in round 1, when every price is 700:

| | Value |
|---|---|
| Supply: total output of commodity 0, plus its endowment of 0 | 657.88 |
| Demand: input use of commodity 0 (0.00), plus what the consumer councils ask for (1069.13) | 1069.13 |
| $`2(s - d)/(s + d) = 2(657.88 - 1069.13)/(657.88 + 1069.13)`$ | $`-822.50 / 1727.01 = -0.4763`$ |
| Imbalance | 0.4763, that is 47.63% |

Demand is larger than supply, so the board raises the price of commodity 0: in round 2 it is
757.95. The script in [Watch every round](Tutorial-Rounds-And-Settings#watch-every-round) prints both numbers.

### The four printed numbers

The four numbers the run printed:

- **`rounds: 12`.** The number of rounds the procedure ran. Hahnel (2021), Table 9.1, reports 12
  rounds for experiment 1 at the 5% threshold.
- **`converged: True`.** The run stopped because the stopping rule held: every commodity's
  imbalance fell below 5%.
- **`diverged: False`.** The library looked at the plan after every round, and no quantity in it
  became infinite or undefined. `True` would mean the procedure blew up.
- **`seconds: 0.74`.** The time the procedure took, not counting the time to read the file.

The plan itself is in `result.plan`. [Reading a plan](Tutorial-Reading-A-Plan) and the two pages
after it read it.

<details>
<summary>How the library counts rounds, and when <code>diverged</code> is <code>None</code></summary>

The library counts a round each time the procedure takes one step, and it tests the stopping rule
after every step, never before the first one. Published round counts depend on this definition, so
state it when you report a count.

`diverged: None` would mean the library could not look, which happens with procedures that do not
show their rounds to the library. The page
[Writing your own procedure](Tutorial-Writing-Your-Own-Procedure) explains how a procedure does
that.

</details>

## If something goes wrong

**`ModuleNotFoundError: No module named 'demplan'`.** The environment is not active in this
terminal. See [Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back).

**`can't open file '...first_run.py': [Errno 2] No such file or directory`.** Python cannot find
the script in the folder the terminal is in. Type `ls` to list the folder.

- If the script is missing, you saved it somewhere else.
- If it is listed as `first_run.py.txt`, Notepad added `.txt`. Save it again from Notepad with
  **Save as type: All files**, or rename it.

**The data file cannot be read.** The last line of the error names the problem:

```text
demplan.io.LoadError: cannot read scenario file `dep1ex01.clj.gz`: ...
```

The file is not in the folder the terminal is in, or it has another name. Type `ls` and check that
`dep1ex01.clj.gz` is listed.

After the second colon comes the reason your operating system gives, in its own language, such as
`The system cannot find the file specified. (os error 2)` on Windows or
`No such file or directory (os error 2)` on macOS and Linux.

```text
demplan.io.LoadError: cannot decompress scenario file `dep1ex01.clj`: invalid gzip header
```

The file was unpacked, or it is not a dep1ex archive. Download it again with curl, as in step 1.

**`IndentationError`.** The lines inside a `for` block are not indented consistently. Copy the
script again from this page instead of retyping it.

## Key points

- `load_dep1ex("dep1ex01.clj.gz")` reads the compressed file into an `Economy`: 500 commodities,
  30,000 producing units and 30,000 consumer units. Do not unpack the file.
- `run(HahnelBook2021(), economy, seed=0)` runs the procedure and returns a result with three
  parts: `plan`, `summary` and `differences`.
- In one round the councils propose at the current prices, and the board moves each price against
  its commodity's imbalance.
- The relative imbalance of a commodity is $`\lvert 2(s - d)/(s + d) \rvert`$. The run stops at the
  first round in which the worst imbalance is below the threshold, 5% by default.
- On dep1ex01 the run takes 12 rounds and reports `converged: True` and `diverged: False`.

## Exercises

1. A commodity has supply 120 and demand 80 in some round. What is its relative imbalance? Is it
   below the 5% threshold, and which way does the board move its price?

<details>
<summary>Answer</summary>

$`\lvert 2(120 - 80)/(120 + 80) \rvert = 80/200 = 0.40`$, that is 40%. That is far above 5%, so the
run goes on. Supply is larger than demand, so the board moves the price down, as in the picture in
[What one round is](#what-one-round-is).

</details>

2. Add a line to `first_run.py`, after the three `print` lines that count rows, that prints the
   endowment of commodity 450. What do you expect it to print, and what does it print?

<details>
<summary>Answer</summary>

Commodities 400 to 499 are kinds of labour, which have an endowment of 1000, as in the table under
[Line 3](#line-3-reading-the-file). The added line:

```python
print("endowment of commodity 450:", economy.endowment[450])
```

The output, with the number of seconds from the computer these pages were tested on:

```text
commodities: 500
producing units: 30000
consumer units: 30000
endowment of commodity 450: 1000.0
rounds: 12
converged: True
diverged: False
seconds: 1.69
```

</details>

## Next

[Tutorial: Rounds and settings](Tutorial-Rounds-And-Settings).
