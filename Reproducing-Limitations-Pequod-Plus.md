# Reproducing the limitations: pequod-plus in Docker

This guide reproduces entries
[4](Limitations-of-Existing-Implementations#4-pequod-plus-consumer-demand-for-private-and-public-goods-is-not-separated-by-commodity),
[5](Limitations-of-Existing-Implementations#5-pequod-plus-the-step-multiplier-is-one-signed-mean-per-category),
[6](Limitations-of-Existing-Implementations#6-pequod-plus-solution-5-does-not-return-the-optimum-of-the-councils-with-five-inputs)
and the `pequod-plus` half of
[7](Limitations-of-Existing-Implementations#7-pequod-cljs-and-pequod-plus-the-effort-of-councils-with-8-or-10-inputs-has-two-terms-of-the-wrong-sign).
It builds `pequod-plus` from its own repository and calls the program's own functions, so what
you see is what the program computes, not a reading of its code.

**Before this guide:** [Setup](Reproducing-Limitations-Setup), steps 1 to 4 and step 6 (Docker).

You type one command (step 1). The other steps tell you where to look in its output:

| Step | What you check | Entry |
|---|---|---|
| [1](#step-1-run-the-script) | Run the script | all |
| [2](#step-2-find-your-way-through-the-output) | Find the sections of the output | all |
| [3](#step-3-demand-by-commodity-entry-4) | Private and public goods get the demand of their whole category | 4 |
| [4](#step-4-the-category-multiplier-entry-5) | Opposite imbalances cancel in the step multiplier | 5 |
| [5](#step-5-the-closed-forms-entries-6-and-7) | Councils with 5 or 8 inputs do not get their optimum | 6, 7 |
| [6](#step-6-entry-6-up-close) | The first input ignores the third input's price; one term fixes it | 6 |
| [7](#step-7-entry-7-up-close) | Two signs account for the whole effort error | 7 |
| [8](#step-8-compare-the-commits) | The head of `db` has the same problems; the older commit differs where expected | 4 to 7 |

## What the script does

The script builds `pequod-plus` four times, each in its own Docker image, from the repository at
a fixed commit and with the library versions its own `project.clj` names:

| Image | What it is |
|---|---|
| `44a6d08` | the commit the limitations page cites |
| `44a6d08-log-p3` | the same, with the one term of entry 6 changed (see step 6) |
| `44d8c15` | the head of the branch `db` on 2026-09-28, to see whether the problems are still there |
| `10da5d2` | the code committed when the author made the timed runs of entry 8 |

<details>
<summary>How the script checks the program: the probes and the maximiser</summary>

`pequod-plus` is written in Clojure. In each image the script runs three small Clojure programs,
the probes, which load the program's namespaces and call its functions on inputs small enough to
check by hand. The probes are part of demplan's repository
(`research/upstream/docker/pequod-plus/probe/`); they contain no code of `pequod-plus`. A Python
script then checks the program's worker-council solutions against a numerical maximiser that uses
no code of `pequod-plus` either.

</details>

## Step 1: Run the script

Make sure Docker Desktop is running, then:

```sh
python research/upstream/docker/pequod-plus/run_all.py
```

The first run builds the images: it downloads the Clojure base image and the program's
libraries, which takes 10 to 15 minutes. Later runs reuse them and take about 4 to 7 minutes.

Docker's build messages (lines starting with `#`) scroll past first; the results follow.

## Step 2: Find your way through the output

The output repeats one block per image. Each block starts like this:

```text
commit 44a6d08be631b57e1638d39555d1f6089f0ca68b 2026-08-26T15:28:19Z Fix extremely slow convergence
changes to pequod-plus against the commit:
lines listed in lines/44a6d08.json, sha256 as recorded:
```

Nothing is listed under `changes to pequod-plus against the commit:`, so the program in the
image is the commit unchanged.

A line such as `(8 Leiningen plugin warnings 'update-vals/update-keys already refers to' omitted)`
is normal: Clojure warns about two function names when the program loads.

<details>
<summary>What the block header shows, and why the cited lines are not quoted here</summary>

The first line is the commit the image was built from, read inside the image with git. In the
edited image of step 6, the change is listed under `changes to pequod-plus against the commit:`.

Then comes a list of the source lines the entries cite, each with its file and line number,
printed after checking its sha256. They are not reproduced here, because `pequod-plus` is
licensed GPL-3.0 and demplan's pages quote none of its code; read them in your own output.

</details>

After the list come three sections, one per probe:

| Section heading | Entry |
|---|---|
| `Demand by commodity, part 1` and `part 2` | 4 |
| `Category multiplier, part 1` to `part 3` | 5 |
| `closed-forms: 31409 cases through csvgen/process-wc` | 6 and 7, checked at the end |

## Step 3: Demand by commodity (entry 4)

Part 1 gives the program an economy with two commodities per category and two consumer
councils, and calls `update-surpluses-prices`, the function that computes every commodity's
supply and demand in one round:

```text
category             id  side    program  per_commodity  category_wide  program=per_commodity  program=category_wide
-------------------  --  ------  -------  -------------  -------------  ---------------------  ---------------------
private-goods        1   supply  25.0     25.0           -              yes                    -
private-goods        1   demand  100.0    30.0           100.0          no                     yes
private-goods        2   supply  75.0     75.0           -              yes                    -
private-goods        2   demand  100.0    70.0           100.0          no                     yes
intermediate-inputs  1   supply  12.0     12.0           -              yes                    -
intermediate-inputs  1   demand  8.0      8.0            -              yes                    -
```

The two councils together want 30 units of private good 1 and 70 of private good 2. The program
reports a demand of 100 for each: the category total. Public goods, further down, show the same
pattern.

<details>
<summary>The columns, and why the other rows are the control</summary>

**program** is what the program returned. **per_commodity** is the councils' demand for this
commodity alone, **category_wide** their demand for all commodities of the category, both added
up by the probe.

The other rows are the control. Supply, and the demand for intermediate inputs, nature and labour,
come out per commodity (`program=per_commodity` is `yes`). So the probe's inputs and sums are
right, and the category-wide sum appears only where entry 4 says.

</details>

Part 2 does the same through the program's other per-round path, which keeps the economy in an
SQLite database, on 100 commodities per category. Its summary counts every commodity:

```text
category             side    commodities  equal_to_per_commodity  equal_to_category_wide
-------------------  ------  -----------  ----------------------  ----------------------
private-goods        supply  100          100                     0
private-goods        demand  100          0                       100
intermediate-inputs  supply  100          100                     0
intermediate-inputs  demand  100          100                     0
nature               supply  100          100                     0
nature               demand  100          100                     0
labor                supply  100          100                     0
labor                demand  100          100                     0
public-goods         supply  100          100                     0
public-goods         demand  100          0                       100
```

All 100 private and all 100 public goods get the category-wide demand; everything else is per
commodity.

## Step 4: The category multiplier (entry 5)

Part 1 calls the three functions that make the step: `calculate-price-deltas` (the multiplier),
`get-delta` and `force-to-one`. It puts two commodities in one category and chooses their
imbalances:

```text
scenario                             commodity  supply  demand  imbalance  category_m            own_m  step_with_category_m   step_with_own_m
-----------------------------------  ---------  ------  ------  ---------  --------------------  -----  ---------------------  --------------------
+20% and -20%                        1          110.0   90.0    0.2        0.0                   0.2    0.001                  0.03588988734077519
+20% and -20%                        2          90.0    110.0   -0.2       0.0                   0.2    0.001                  0.03588988734077519
+20% and +20% (control)              1          110.0   90.0    0.2        0.2                   0.2    0.03588988734077519    0.03588988734077519
+20% and +20% (control)              2          110.0   90.0    0.2        0.2                   0.2    0.03588988734077519    0.03588988734077519
```

In the first scenario one commodity is 20% in surplus and the other 20% short. The program's
multiplier is 0, and both steps fall to the floor of 0.001. From its own imbalance each commodity
would get a step of 0.036.

<details>
<summary>The columns, the control scenarios and the mixed scenarios</summary>

**category_m** is the multiplier the program computes for the category; **own_m** is the one
each commodity's own imbalance would give. In the first scenario the two surpluses cancel, so the
category value is 0 although each commodity is 20% out of balance.

The control scenarios put both commodities on the same side. There the category value equals each
commodity's own value, and the two steps agree, as they should when there is nothing to average
away.

The mixed scenarios below them show a step that is too small for the commodity further from
balance and too large for the one closer to it:

```text
+20% and -5%                         1          110.0   90.0    0.2        0.075                 0.2    0.013458707752790693   0.03588988734077519
+20% and -5%                         2          97.5    102.5   -0.05      0.075                 0.05   0.0063047753306365835  0.004203183553757722
```

</details>

Parts 2 and 3 check that the program actually applies the category value when it runs a round,
on both per-round paths. The last column pair says which multiplier the applied step equals:

```text
commodities  applied=category  applied=own
-----------  ----------------  -----------
100          100               0
```

## Step 5: The closed forms (entries 6 and 7)

The third probe passes 31,409 worker councils to `csvgen/process-wc`, the function that returns a
council's proposal: its output, its effort and its inputs. The Python script afterwards finds the
optimum of each council's problem numerically and compares. The results come at the end of the
output, one table per image:

```text
commit   cases             N   count  all_match  output    effort    x1        x2..xN    max_FOC_residual  entry_point
-------  ----------------  --  -----  ---------  --------  --------  --------  --------  ----------------  -----------------
44a6d08  dep1ex01-final    3   1872   1872       1.80e-14  3.67e-14  1.73e-14  1.80e-14  1.39e-13          csvgen/process-wc
44a6d08  dep1ex01-final    4   5717   5717       1.40e-14  4.66e-15  2.10e-14  2.29e-14  2.58e-14          csvgen/process-wc
44a6d08  dep1ex01-final    5   7492   0          1.58e-14  5.16e-14  3.97e-01  2.75e-14  4.13e-01          csvgen/process-wc
44a6d08  dep1ex01-final    6   7492   7492       1.58e-14  5.33e-15  2.26e-14  2.65e-14  2.93e-14          csvgen/process-wc
44a6d08  dep1ex01-final    7   5570   5570       1.01e-14  6.56e-14  1.93e-14  2.02e-14  2.14e-13          csvgen/process-wc
44a6d08  dep1ex01-final    8   1857   0          7.33e-15  9.87e-01  2.24e-14  2.30e-14  1.57e+01          csvgen/process-wc
```

Each row is one group of councils with $`N`$ inputs. **all_match** counts the councils whose
output, effort and every input agree with the optimum.

- $`N = 3, 4, 6, 7`$: every council matches, to about 10⁻¹⁴.
- $`N = 5`$ (entry 6): no council matches. The output and effort are right; only `x1`, the first
  input, is off, by up to 39.7%.
- $`N = 8`$ (entry 7): no council matches. The output and inputs are right; only the effort is
  off, by up to 98.7%.

Before the tables, the script checks the maximiser itself:

```text
Cases with sum(b) + c < 1 and k > 1 (objective strictly concave, one maximum): 31409 of 31409
Largest first-order-condition residual at the numerical maximiser: 1.78e-15
```

Every council's problem has exactly one maximum, and the maximiser found it to 10⁻¹⁵.

<details>
<summary>The cases, the other columns, and why the rows that match matter</summary>

`dep1ex01-final` are the 30,000 worker councils of the book's experiment 1, at the prices of the
last round of year one in the program's output. After **all_match**, the next five columns give
the largest relative difference of each quantity.

The rows for $`N = 3, 4, 6, 7`$ show that the program's closed forms solve the same problem the
maximiser solves, so a difference elsewhere is not a difference in the problem.

</details>

## Step 6: Entry 6 up close

Entry 6 says that the first input of `solution-5` uses the second input's price where the third
input's belongs, so it does not respond to the third input's price. The script tests that
directly: it takes worker council 1 of experiment 1, sets every price to 700 and then varies only
the third input's price $`p_3`$:

```text
p3/700  p2/p3   x1_program          x1_max               x1_program/x1_max - 1  predicted_with_log_p2  x2..x5 max |program/max - 1|
------  ------  ------------------  -------------------  ---------------------  ---------------------  ----------------------------
0.25    4.0000  0.4140556520568406  1.0806610535145265   -6.17e-01              -6.17e-01              9.55e-15
0.5     2.0000  0.4140556520568406  0.668919888451068    -3.81e-01              -3.81e-01              5.55e-15
1.0     1.0000  0.4140556520568406  0.4140556520568401   1.11e-15               0.00e+00               6.88e-15
2.0     0.5000  0.4140556520568406  0.256296883917148    6.16e-01               6.16e-01               8.33e-15
4.0     0.2500  0.4140556520568406  0.1586455646223679   1.61e+00               1.61e+00               4.00e-15
```

**x1_program** stays at 0.41405565... whatever $`p_3`$ is, while the optimum **x1_max** moves
from 1.08 to 0.16. Four of the nine rows are left out here.

<details>
<summary>The row where they agree, the predicted error, and the other inputs</summary>

At $`p_3 = 700`$, where the second and third prices are equal, the two agree; that is why the
error is zero at the initial prices.

**predicted_with_log_p2** is the error that the wrong term predicts, derived on paper; it equals
the observed error in every row. The inputs `x2` to `x5` are right throughout.

</details>

The second image, `44a6d08-log-p3`, has that one term changed. In its table, the five-input
councils all match:

```text
44a6d08-log-p3  dep1ex01-final    5   7492   7492       1.58e-14  5.16e-14  1.95e-14  2.75e-14  1.85e-13          csvgen/process-wc
```

In its version of the table above, `x1_program` equals `x1_max` in every row. Changing that one
term is enough to make the program's answer the optimum.

<details>
<summary>How the edit is applied, and the further controls</summary>

The block of `44a6d08-log-p3` starts by printing the edit it applied, as a diff of line 228 of
`csvgen.clj`, after checking that the line had the sha256 recorded for it.

The groups `dep1ex01-uniform` (every price 700) and `generator` (councils drawn like the
program's own generator) are further controls. At uniform prices $`N = 5`$ matches (100 of 100),
as entry 6 predicts.

</details>

## Step 7: Entry 7 up close

```text
commit   N   count  min        median     max        max |observed - predicted_with_flipped_signs|
-------  --  -----  ---------  ---------  ---------  ---------------------------------------------
44a6d08  8   2057   -9.87e-01  -9.59e-01  -6.20e-01  6.66e-16
44a6d08  10  100    -8.98e-01  -7.79e-01  -6.65e-01  5.55e-16
```

For every council with 8 or 10 inputs, this is the program's effort relative to the optimum
effort, minus 1: between 62% and 98.7% too low. The last column agrees to 10⁻¹⁶, so the two
wrongly signed terms account for the whole error.

<details>
<summary>What the last column compares</summary>

The last column compares each council's error with the error that the two wrongly signed terms
predict. The [effort guide](Reproducing-Limitations-Effort) shows the same error in the output
`pequod-cljs` committed.

</details>

## Step 8: Compare the commits

The blocks for `44d8c15` print the same numbers as `44a6d08`: the problems are still present at
the head of `db` on 2026-09-28. The block for `10da5d2` differs in two places, both expected.
The first is this line:

```text
  pequod-plus.csvgen/iterate-plan-improved cannot be loaded at this commit: java.io.FileNotFoundException: Could not locate pequod_plus/ppex004__init.class, pequod_plus/ppex004.clj or pequod_plus/ppex004.cljc on classpath. Please check that namespaces with dashes use underscores in the Clojure file name.
```

The second is that this older code has no closed form for 9 or 10 inputs
(`util/proposal returned no solution` in the `generator` rows). The results for entries 4 to 7
are otherwise the same.

<details>
<summary>Why the code at 10da5d2 cannot be loaded, and what the probes use instead</summary>

At that commit, `csvgen.clj` requires a namespace `ppex004` whose file is not in the repository
(entry 8), so the probes use the in-memory functions in `util.cljc` instead
(`entry_point` `util/proposal`).

</details>

## What would show the entries wrong

- Entry 4: `program=per_commodity` is `yes` for private or public goods demand.
- Entry 5: `step_with_category_m` equals `step_with_own_m` in the `+20% and -20%` scenario, or the
  applied step follows `own_m`.
- Entry 6: `all_match` is 7492 of 7492 for $`N = 5`$ in the unedited `44a6d08` image, or
  `x1_program` changes with $`p_3`$.
- Entry 7: `all_match` is 1857 of 1857 for $`N = 8`$, or the last column of step 7 is far from 0.

Each of these would also contradict a control that passes. If you see one, please
[open an issue](https://github.com/enshulv/demplan/issues) with the output attached.

## If something goes wrong

<details>
<summary>A download error during the build, or Docker cannot connect</summary>

**The build stops with a download error.** One of Docker Hub, GitHub, Clojars or Maven Central
was not reachable. Run the command again; completed build steps are kept.

**An error saying that Docker cannot connect.** Docker Desktop is not running; start it and wait
until it reports that it is running.

</details>

**Next:** [pequod-cljs in Docker](Reproducing-Limitations-Pequod-Cljs).
