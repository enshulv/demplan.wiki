# Tutorial: First run

This page downloads one published economy, runs a planning procedure on it, and explains the four
numbers the run reports. It then changes the seed, the threshold, the round cap and the endowment,
one at a time, so you see what each one does.

You finish with five small scripts that each run in a few seconds.

**Before this page:** [Tutorial: Installing](Tutorial-Installing).

| Step | Script you create |
|---|---|
| [1. Download the data file](#step-1-download-the-data-file) | none |
| [2. Run a planning procedure](#step-2-run-a-planning-procedure) | `first_run.py` |
| [3. What the numbers mean](#step-3-what-the-numbers-mean) | none |
| [4. Change the seed](#step-4-change-the-seed) | `same_seed.py` |
| [5. Change the threshold](#step-5-change-the-threshold) | `threshold.py` |
| [6. When the round cap runs out](#step-6-when-the-round-cap-runs-out) | `round_cap.py` |
| [7. Change the endowment](#step-7-change-the-endowment) | `endowment.py` |

If a script stops with an error, see [If something goes wrong](#if-something-goes-wrong).

## Before you begin

Open a terminal, move into the `my-research` folder and activate the environment, as in
[Each time you come back](Tutorial-Installing#each-time-you-come-back). The prompt starts with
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

- `from demplan import load_dep1ex, run` makes two functions of the library available in the
  script: `load_dep1ex`, which reads a dep1ex file, and `run`, which runs a procedure.
- `from demplan.prefabs import HahnelBook2021` makes one [prefab](Glossary#prefab) available. A
  prefab is a procedure set up to reproduce a published study. `HahnelBook2021` is the iterative
  price procedure of Hahnel (2021), *Democratic Economic Planning*, chapter 9, with the
  price-update rule of the program that produced the book's tables.
- `economy = load_dep1ex("dep1ex01.clj.gz")` reads the file and stores the
  [economy](Glossary#economy) under the name `economy`. The `=` sign gives a name to a result; it
  is not an equation.
- `economy.n_commodities` and the two lines after it read three counts off the economy. `print`
  shows them.
- `HahnelBook2021()` creates the procedure with its default settings. The empty brackets mean "no
  changes to the defaults".
- `run(HahnelBook2021(), economy, seed=0)` runs the procedure on the economy with
  [seed](Glossary#seed) 0, and stores what came back under the name `result`.
- `result.summary` describes how the run went. The next four lines print its parts.

## Step 3: What the numbers mean

Each round of `HahnelBook2021` has three parts:

1. Every worker council proposes the output and inputs that are best for it at the current
   [indicative prices](Glossary#indicative-price).
2. Every consumer council states what its entitlement buys at those prices.
3. The [facilitation board](Glossary#facilitation-board) measures, for each commodity, the
   [relative imbalance](Glossary#relative-imbalance) between supply and demand, and moves each
   price against its imbalance: down where supply exceeds demand, up where it falls short.

The run starts with every price at 700. It stops when the worst imbalance over all 500 commodities
is below the threshold, 5% by default.

The library computes an imbalance as a fraction, so 5% is 0.05; step 5 below prints it as a
percentage.

The four numbers the run printed:

- **`rounds: 12`.** The number of rounds the procedure ran. Hahnel (2021), Table 9.1, reports 12
  rounds for experiment 1 at the 5% threshold.
- **`converged: True`.** The run stopped because the stopping rule held: every commodity's
  imbalance fell below 5%.
- **`diverged: False`.** The library looked at the plan after every round, and no quantity in it
  became infinite or undefined. `True` would mean the procedure blew up.
- **`seconds: 0.74`.** The time the procedure took, not counting the time to read the file.

The plan itself is in `result.plan`. The [next page](Tutorial-Reading-A-Plan) reads it.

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

## Step 4: Change the seed

Create `same_seed.py`:

```python
import numpy as np
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
with_seed_0 = run(HahnelBook2021(), economy, seed=0)
with_seed_7 = run(HahnelBook2021(), economy, seed=7)
print("rounds:", with_seed_0.summary.rounds, with_seed_7.summary.rounds)
print("same output:", np.array_equal(with_seed_0.plan.output, with_seed_7.plan.output))
```

`import numpy as np` loads numpy, the library for arrays of numbers, under the short name `np`.
`np.array_equal` answers whether two [arrays](Glossary#array) hold the same numbers.

Run it:

```sh
python same_seed.py
```

```text
rounds: 12 12
same output: True
```

The two runs agree. `HahnelBook2021` makes no random choices, so it accepts a seed and ignores it.

The seed still belongs in every call, because other procedures do make random choices. The
two-year experiments of the book change the economy at random between the years, and the seed fixes
those draws. With the same seed, anyone who reruns your script gets your numbers. The page
[Several periods](Tutorial-Several-Periods) uses a seed that matters.

A seed is a whole number from 0 up to $`2^{64} - 1`$. Any such number is as good as any other;
what matters is that you report the one you used.

## Step 5: Change the threshold

Create `threshold.py`. It runs the procedure twice, once at the default 5% threshold and once at 3%:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021, hahnel

economy = load_dep1ex("dep1ex01.clj.gz")
for threshold in (5.0, 3.0):
    result = run(HahnelBook2021(threshold_pct=threshold), economy, seed=0)
    worst = hahnel.relative_imbalance(economy, result.plan).max()
    print(f"threshold {threshold}%: {result.summary.rounds} rounds, worst imbalance {100 * worst:.2f}%")
```

Three new things appear here:

- `for threshold in (5.0, 3.0):` repeats the indented lines below it, once with `threshold` equal
  to 5.0 and once with 3.0. The indentation (four spaces) marks which lines repeat. Keep it exactly
  as shown.
- `HahnelBook2021(threshold_pct=threshold)` changes one setting of the procedure. `threshold_pct`
  is the threshold in percent.
- `hahnel.relative_imbalance(economy, result.plan)` recomputes each commodity's imbalance from the
  plan, as a fraction; `.max()` takes the largest. The text in `f"..."` is a template: Python
  replaces each `{...}` with the value inside it, and `:.2f` means "two decimals".

Run it:

```sh
python threshold.py
```

```text
threshold 5.0%: 12 rounds, worst imbalance 4.54%
threshold 3.0%: 19 rounds, worst imbalance 2.91%
```

A stricter threshold costs rounds: 7 more on this economy.

In each run the worst imbalance of the final plan is slightly below the threshold, which is the
stopping rule at work. Hahnel (2021) reports runs at both thresholds, in Tables 9.1 (5%) and 9.2
(3%).

## Step 6: When the round cap runs out

A procedure that does not converge would run for ever, so `HahnelBook2021` stops after at most 250
rounds (its setting `max_rounds`). Set the cap far too low to see what that looks like.

Create `round_cap.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

economy = load_dep1ex("dep1ex01.clj.gz")
result = run(HahnelBook2021(max_rounds=5), economy, seed=0)
print("rounds:", result.summary.rounds)
print("converged:", result.summary.converged)
print("diverged:", result.summary.diverged)
```

Run it:

```sh
python round_cap.py
```

```text
rounds: 5
converged: False
diverged: False
```

`converged: False` together with `diverged: False` says the run stopped because it spent its
rounds while every quantity stayed finite. That is a statement about the cap you set, not about the
mechanism.

A run that stops with `diverged: True` is a statement about the mechanism. Keep the two apart when
you report a run that did not converge.

## Step 7: Change the endowment

The data files do not contain the [endowment](Glossary#endowment), the quantity of each natural
resource and each kind of labour available in the period. `load_dep1ex` sets it to 1000, the value
the published experiments state, and you can pass another value.

Create `endowment.py`:

```python
from demplan import load_dep1ex, run
from demplan.prefabs import HahnelBook2021

for endowment in (1000.0, 500.0):
    economy = load_dep1ex("dep1ex01.clj.gz", endowment=endowment)
    result = run(HahnelBook2021(threshold_pct=3.0), economy, seed=0)
    print(f"endowment {endowment}: {result.summary.rounds} rounds at the 3% threshold")
```

Run it:

```sh
python endowment.py
```

```text
endowment 1000.0: 19 rounds at the 3% threshold
endowment 500.0: 43 rounds at the 3% threshold
```

Halving the resources and labour more than doubles the rounds on this economy.

A round count is a property of the economy and the procedure together, so report the endowment
with any count you publish.

## If something goes wrong

**`ModuleNotFoundError: No module named 'demplan'`.** The environment is not active in this
terminal. See [Each time you come back](Tutorial-Installing#each-time-you-come-back).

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

## Next

[Tutorial: Reading a plan](Tutorial-Reading-A-Plan).
