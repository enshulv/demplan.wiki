# Limitations of existing implementations

This page lists nine places where the published participatory planning simulations of Hahnel,
Szczepanczyk and Weisdorf are incomplete or disagree with each other. Each entry can be rerun with
a script in [`research/upstream/`](https://github.com/enshulv/demplan/tree/master/research/upstream).

| # | Finding | In | Check it |
|---|---|---|---|
| [1](#1-no-published-text-states-the-price-update-rule-the-published-runs-used) | No published text states the price rule the published runs used | book, slides, paper | [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering) |
| [2](#2-four-cells-of-the-books-tables-differ-from-the-programs-output) | Four cells of the book's tables differ from the program's output | book | [The output files](Reproducing-Limitations-Output-Files) |
| [3](#3-the-numbering-of-the-books-experiments-is-not-stated) | The book does not say which data file each experiment used | book | [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering) |
| [4](#4-pequod-plus-consumer-demand-for-private-and-public-goods-is-not-separated-by-commodity) | Each good's supply is compared with the demand for its whole category | `pequod-plus` | [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus) |
| [5](#5-pequod-plus-the-step-multiplier-is-one-signed-mean-per-category) | Each good's step follows its category's mean imbalance | `pequod-plus` | [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus) |
| [6](#6-pequod-plus-solution-5-does-not-return-the-optimum-of-the-councils-with-five-inputs) | Councils with five inputs do not get their optimum | `pequod-plus` | [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus) |
| [7](#7-pequod-cljs-and-pequod-plus-the-effort-of-councils-with-8-or-10-inputs-has-two-terms-of-the-wrong-sign) | The effort of councils with 8 or 10 inputs is far below the optimum | both programs | [Effort](Reproducing-Limitations-Effort) |
| [8](#8-pequod-plus-the-run-log-does-not-cover-the-published-data) | No logged run uses the published data | `pequod-plus` | [Repository history](Reproducing-Limitations-History) |
| [9](#9-no-timing-is-recorded-for-the-runs-behind-the-book) | No timing is recorded for the runs behind the book | `pequod-cljs` | [Repository history](Reproducing-Limitations-History) |

To rerun the checks, start with [Setup](Reproducing-Limitations-Setup). The quickest one is
[The output files](Reproducing-Limitations-Output-Files): 10 seconds, no Docker. What each guide
needs is under [Running the checks](#running-the-checks), and the short names used below are
under [Sources](#sources).

## 1. No published text states the price-update rule the published runs used

`pequod-cljs`, the program behind the book, computes each commodity's step in round $`k`$ as

```math
w_k = \max\bigl(0.001,\ \min(v_{k-1},\ 0.25)\cdot(1.05 - 0.5^{v_k})\bigr), \qquad v_{-1} = 0.25
```

where $`v`$ is the commodity's relative imbalance. The multiplier is the **previous** round's
imbalance, and the step has a floor. The book, the slides and the paper each state part of this
rule. The lag is the part that moves the published round counts: with the rule as printed in the
book, the first round below 5% matches the program's output in 8 of the 40 experiments; with the
program's rule, in all 40.

<details>
<summary>Evidence: what each text says, the code, the measurements</summary>

**The definition of $`v`$.** With supply $`s`$ and demand $`d`$,

```math
v = \frac{\lvert 2(s - d)\rvert}{s + d},
```

the definition the paper's pseudocode gives (p. 10). The book and the paper's p. 7 call it the "percentage excess supply" without a formula.
In the rule, the multiplier is the previous round's imbalance capped at 0.25; the exponent is this
round's, uncapped.

**What each published text says.**

- The book, p. 181: "for any v > 0.25 we substituted 0.25 for v where it first appears in the
  price adjustment formula, but not where it appears as an exponent". It states where the cap
  applies. It does not state that the multiplying $`v`$ is the previous round's, or the floor.
- The slides, slide 5: "$`w = v(1.05 - 0.5^v)`$ except when $`v \gt 0.25`$", without saying what
  happens then. The paper, p. 7: "except when v > 0.25 then v = 0.25"; read literally, that caps
  $`v`$ in both places it appears, which is not what the program does.
- The paper, p. 10 (pseudocode): "Multiply this price adjustment (termed a price delta) to the
  corresponding price adjustment of the previous round and take its absolute value. Then take the
  smaller of this product and the price adjustment just computed. Return this result or 0.001
  whichever is larger." It states the lag and the floor. It does not say which previous-round
  quantity "the corresponding price adjustment" is; the program shows it is the capped imbalance.

**Where in the code.** `pequod-cljs`, `csvgen.clj` at `71e44d3`:

- line 164: every commodity's stored imbalance starts at 0.25;
- lines 646–647: `get-deltas`, the floor of 0.001 and the product with the stored value;
- line 718: the base $`1.05 - 0.5^{v}`$ from this round's surplus;
- lines 787–798: `update-pdlist`, the stored value is the imbalance capped at 0.25;
- lines 890–894: the price update receives the stored list from the previous round;
- lines 899 and 925: the new list is computed after the update and stored for the next round.

**The output files follow the program's rule.** Every row of the program's output files
`dep1ex61.csv` to `dep1ex100.csv` (commit `df6dc57`) records each commodity's supply, demand and
step. Recomputed from the same row's supply and demand, the recorded steps follow the program's
rule to within 2.2 × 10⁻¹⁵ relative error in all 575,500 cells; under the rule as printed in the
book the relative error reaches 77, and under the rule as printed in the paper 51. `csvgen.clj`
at `71e44d3`, run unchanged on the book's experiment 1, prints the first 12 rounds of
`dep1ex61.csv` byte for byte; with only the step replaced by the book's rule (line 719) or the
paper's (lines 718 and 719), the steps differ from round 1.

**Round counts under each rule.** demplan's councils on dep1ex01 to 05, cold start, first round
with every imbalance below 5%:

| Rule | Rounds |
|---|---|
| As printed in the book: this round's $`v`$, capped where it multiplies | 11, 11, 10, 11, 11 |
| As printed in the paper (p. 7), with the cap applied to both occurrences | 14, 13, 13, 14, 13 |
| The program's rule | 12, 12, 12, 12, 12 |
| The book, Table 9.1, experiments 1 to 5 | 12, 12, 12, 12, 12 |

With the program's rule, the worst imbalance of every round matches the program's output files to
within 1.9 × 10⁻¹² percentage points, in all 40 experiments; with the book's rule as printed, the
first round below 5% matches the output in 8 of the 40 experiments, and with the paper's in 2.
Adding the floor of 0.001 to either printed rule changes the round count of none of the 40
experiments. An implementation written from any one of the published texts reproduces the
published round counts only if it resolves the omissions the same way the program does.

**Script output.** `python research/upstream/check_outputs.py` recomputes the recorded steps (no
demplan):

```
rule                               year    cells   max error                 recorded               computed   where
program                               1   384000   2.155e-15    0.0016099659828703412  0.0016099659828703377   exp 10 dep1ex70.csv line 6 year 1 round 5 private-goods-56
program                               2   191500   2.125e-15    0.0011226581802753351  0.0011226581802753328   exp 13 dep1ex73.csv line 26 year 2 round 5 nature-21
book                                  1   384000   7.735e+01                    0.001    0.07834915065101725   exp 3 dep1ex63.csv line 3 year 1 round 2 intermediate-goods-6
book                                  2   191500   2.248e+01                    0.001   0.023476427227716933   exp 23 dep1ex83.csv line 24 year 2 round 3 intermediate-goods-76
paper                                 1   384000   5.128e+01                    0.001   0.052275896186571386   exp 1 dep1ex61.csv line 3 year 1 round 2 intermediate-goods-24
paper                                 2   191500   2.248e+01                    0.001   0.023476427227716933   exp 23 dep1ex83.csv line 24 year 2 round 3 intermediate-goods-76
```

`python research/upstream/docker/pequod-cljs/run.py` builds `pequod-cljs` at `71e44d3` in Docker
and runs it on experiment 1 as committed, then with the book's and with the paper's rule:

```
lines byte for byte identical (header, round 1, ...): [True, True, True, True, True, True, True, True, True, True, True, True, True]
```

```
round  commodities with a different step (of 500)  max |step difference|  worst imbalance %, program  worst imbalance %, book-p181
    1                                          74              1.769e-02                  109.776065                    109.776065
    2                                         500              6.588e-02                   48.515010                     48.058812
    3                                         500              5.895e-02                   45.111110                     43.076893
```

`python research/upstream/check_rules.py --experiments 1-40` runs demplan's councils under each
rule and compares every round with the output file of the same experiment and, as a control, of
the next one:

```
  comparison                                     largest max |diff|  smallest max |diff|  rounds equal first < 5% equal
  program rule vs own file                         1.902e-12 (#36)     4.050e-13 (#14)      40/40           40/40    
  book rule vs own file                            1.089e+01 (#15)     4.379e+00 (#17)      26/40            8/40    
  paper rule vs own file                           4.694e+01 (#28)     1.188e+01 (#23)       0/40            2/40    
```

```
  program rule vs next experiment's file           2.217e+01 (#28)     1.548e+00 (#24)      23/40           30/40    
```

</details>

Check it: [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering) ·
[The output files](Reproducing-Limitations-Output-Files) ·
[pequod-cljs in Docker](Reproducing-Limitations-Pequod-Cljs)

## 2. Four cells of the book's tables differ from the program's output

The printed Tables 9.2 and 9.4 differ from the output of the program behind them in four cells.
The book's own text follows the output: its means of 19.2 and 6.575 are the output's, not the
printed tables'. A reproduction compared with the printed tables therefore shows differences
that are not in the procedure.

| Table | Experiment | Printed | Program's output |
|---|---|---|---|
| 9.2, first round with every imbalance below 3% | 2 | 19 | 20 |
| 9.2 | 3 | 20 | 19 |
| 9.2 | 38 | 19 | 18 |
| 9.4, year two, first round with every imbalance below 5% | 16 | 5 | 7 |

<details>
<summary>Evidence: the output files, the book's text, the other tables</summary>

**The output files.** `dep1ex61.csv` to `dep1ex100.csv` (`pequod-cljs`, commit `df6dc57`) hold
the per-round results of the runs behind the book's tables (entry 3). The four cells come from
`dep1ex62.csv`, `dep1ex63.csv`, `dep1ex98.csv` (worst imbalance 2.9992% in round 18) and
`dep1ex76.csv`.

**The book's text follows the output, not the printed tables.**

- p. 179: "On average, it took 19.2 iterations … which is 7.35 more iterations than the 11.85".
  The output's 40 values sum to 768, a mean of 19.2, and 19.2 − 11.85 = 7.35. The printed Table
  9.2 sums to 769, a mean of 19.225. Swapping experiments 2 and 3 leaves the sum unchanged; the
  extra round is experiment 38.
- p. 183: "on average it took only 6.575 iterations". The output's 40 values sum to 263, a mean
  of 6.575. The printed Table 9.4 sums to 261, a mean of 6.525.

The slides (slide 7) and the paper (p. 12) give 6.5 for the same figure.

**The other tables.** The GDP column of Table 9.4 equals the growth computed from the output as
note 15 describes (p. 193), truncated to three decimals, in all 40 experiments; rounded, it
equals it in 25. Tables 9.1 and 9.5 equal the output in all 40 experiments. The repository does
not show at which step the four cells changed. Table 9.6 cannot be checked this way: its output
files (`dep2ex61` to `dep2ex100`) are not in the repository.

**Effect on a reproduction.** With the program's rule, demplan matches the output in all four
cells and so differs from the print. The mean of Tables 9.2 and 9.4 depends on whether the text
or the table is taken.

**Script output.** `python research/upstream/check_outputs.py` reads each output file and sets it
against the tables as printed:

```
Cells where the printed table differs from the output: 4
```

```
Sums and means over experiments 1-40:
  table      output sum      mean   printed sum      mean
  9.1 #I            474   11.8500           474   11.8500
  9.2 #I            768   19.2000           769   19.2250
  9.5 #I            151    3.7750           151    3.7750
  9.4 #I            263    6.5750           261    6.5250
  9.4 GDP                  2.4465                  2.4461
```

```
  printed GDP equals the output truncated to three decimals: 40 of 40; rounded half up: 25 of 40
```

</details>

Check it: [The output files](Reproducing-Limitations-Output-Files)

## 3. The numbering of the book's experiments is not stated

The book numbers its experiments 1 to 40 and does not say which data file each one used.
Experiment N is `dep1exNN` on the public site and `dep1ex(60+N)` in `pequod-cljs`. Without this
mapping, a per-experiment comparison with the book has nothing to compare against.

<details>
<summary>Evidence: how the mapping was established</summary>

- For experiments 1 to 18, the public input file with its first-line namespace changed has the
  same sha256 as the LFS pointer of `dep1ex(60+N).clj` in the repository, and no other pointer.
- For experiments 19 to 40 the repository has no input files. demplan's run on `dep1exNN` gives
  the same worst imbalance as `dep1ex(60+N).csv` in every round, to within 1.9 × 10⁻¹² percentage
  points, and the output matches row N of the book's tables apart from the cells in entry 2.
  That two randomly generated economies give the same trajectory to twelve significant digits
  is taken to mean they are the same economy (an inference).
- The repository's own `dep1ex01` to `dep1ex50` (commit `0d24482`) are a different, smaller data
  set: `dep1ex01.clj` there holds 3,000 consumer councils and 3,000 worker councils, with 10
  utility exponents per consumer council. None of the output files `dep1ex51.csv` to
  `dep1ex60.csv` equals any row of the book's tables in all five columns.

**Script output.** `python research/upstream/check_inputs.py` compares every renamed archive with
every LFS pointer:

```
Archives whose hits are exactly [60 + N] where that pointer exists and none otherwise: 40 of 40
```

The trajectories are compared by `check_rules.py` (entry 1).

</details>

Check it: [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering)

## 4. `pequod-plus`: consumer demand for private and public goods is not separated by commodity

`pequod-plus` compares each private good's supply with the demand for all private goods
together, and the same for public goods. The quantities, prices and surpluses a run converges to
therefore cannot be compared with an implementation that aggregates per commodity. The book's
tables come from `pequod-cljs`, not from `pequod-plus`.

<details>
<summary>Evidence: the code, the cost per round, the script output</summary>

**What the code does.** `compute-surpluses-prices` computes supply and demand for one commodity
at a time. Its supply branches and its input-demand branches select that commodity by its id. Its
private-good and public-good demand branches do not: each sums the demand of every consumer
council for every private (or public) good, and uses that one total as the demand for each
commodity of the category. Public goods are then divided by the number of councils.
`update-surpluses-prices` passes the full list of consumer councils to every call. The SQLite
path, which `-main` runs each round at `44a6d08`, does the same: the demand of every private and
public good is the category-wide sum.

**Where in the code.** `pequod-plus` at `44a6d08`, `src/cljc/pequod_plus/util.cljc`:

- lines 131–137: supply, selected by id;
- lines 159–163: private-good demand, not selected;
- lines 182–187: public-good demand, not selected;
- line 319: the full council lists passed for every commodity.

The same branches are at lines 479–483 and 502–507 at `10da5d2`, where this in-memory path is the
one `-main` runs each round. The SQLite path: `src/clj/pequod_plus/csvgen.clj` lines 750–751 at
`44a6d08` sum `demand` over all rows of `private_goods` and `public_goods` with no condition on
`good_id`, although that column is stored (line 844) and indexed (lines 927 and 929). At
`44d8c15` the SQLite path moved to `update-surpluses-prices-improved-db`, which uses the same
category-wide sum (`util.cljc` line 381).

**Cost per round.** demplan aggregates per commodity and reproduces the worst imbalance of every
round of `pequod-cljs` (entry 1). The structure of `pequod-plus` also sets the cost of a round. At
30,000 consumer councils and 100 goods per category, the size of the dep1ex economies, the two
branches walk 200 × 30,000 × 100 = 6.0 × 10⁸ demand entries per round; one pass that groups
demand by commodity would walk 6.0 × 10⁶. These operation counts are derived from the code.

**Script output.** `python research/upstream/docker/pequod-plus/run_all.py` builds `pequod-plus`
at `44a6d08`, `44d8c15` and `10da5d2` in Docker and calls the program's own functions. On the
in-memory path, with two private goods whose demands are 30 and 70:

```
category             id  side    program  per_commodity  category_wide  program=per_commodity  program=category_wide
-------------------  --  ------  -------  -------------  -------------  ---------------------  ---------------------
private-goods        1   supply  25.0     25.0           -              yes                    -
private-goods        1   demand  100.0    30.0           100.0          no                     yes
private-goods        2   supply  75.0     75.0           -              yes                    -
```

After one round of the SQLite path on an economy with 100 goods per category:

```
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

The output is the same at `44a6d08` and `44d8c15`.

</details>

Check it: [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus)

## 5. `pequod-plus`: the step multiplier is one signed mean per category

`pequod-plus` sets each commodity's step from the mean imbalance of its category, not from its
own. Surpluses and shortages in a category offset each other: when they balance, every commodity
in the category moves by the floor of 0.001, however far each is from balance. `pequod-cljs` uses
one value per commodity.

<details>
<summary>Evidence: the code and the script output</summary>

**What the code does.** `calculate-price-deltas` computes one value per category of goods: the
absolute value of the category's mean surplus divided by the mean of its mean supply and mean
demand. Surpluses of opposite sign within a category offset each other before the absolute value
is taken.

**Where in the code.** `pequod-plus` at `44a6d08`, `src/cljc/pequod_plus/util.cljc`:

- lines 269–272: `calculate-price-deltas`;
- line 628: `update-price-deltas` calls it once per category;
- lines 110–115: `get-delta`, the product, the minimum and the floor of 0.001;
- line 196: the category value passed to `get-delta`.

`pequod-cljs`, `csvgen.clj` at `71e44d3`, lines 787–798, keeps one value per commodity.

**Effect.** A commodity further from balance than its category gets a smaller step than its own
imbalance would give, and one closer to balance a larger step. The category value is a mean of
quantities, so a commodity traded in large quantities outweighs one traded in small quantities.
On both per-round paths, the in-memory one and the SQLite one, the step applied to every
commodity is the one computed from the category value.

**Script output.** `python research/upstream/docker/pequod-plus/run_all.py`, calling
`calculate-price-deltas`, `get-delta` and `force-to-one`:

```
scenario                             commodity  supply  demand  imbalance  category_m            own_m  step_with_category_m   step_with_own_m
-----------------------------------  ---------  ------  ------  ---------  --------------------  -----  ---------------------  --------------------
+20% and -20%                        1          110.0   90.0    0.2        0.0                   0.2    0.001                  0.03588988734077519
+20% and -20%                        2          90.0    110.0   -0.2       0.0                   0.2    0.001                  0.03588988734077519
+20% and +20% (control)              1          110.0   90.0    0.2        0.2                   0.2    0.03588988734077519    0.03588988734077519
```

The script also prints the mixed cases (+20% with +5%, +20% with −5%, 10 units at +20% with 1,000
units at −1%) and, for both per-round paths, which multiplier each applied step was computed from.

</details>

Check it: [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus)

## 6. `pequod-plus`: `solution-5` does not return the optimum of the councils with five inputs

The closed-form input demand for worker councils with five inputs has $`\log p_2`$ in one term
where the forms for four and six inputs have $`\log p_3`$. On dep1ex01, the first input it
returns is between 33.9% below and 39.7% above the council's optimum. With that one term changed
to $`\log p_3`$, it is the optimum.

<details>
<summary>Evidence: the code, the council's problem, the script output</summary>

**The term.** In the expression for the first input, `solution-5` has $`b_3 k \log p_2`$; the
corresponding expressions for four and six inputs have $`b_3 k \log p_3`$. The value it returns for
the first input is not the council's optimum whenever the second and third input prices differ,
and does not change with the third input's price.

**Where in the code.** `pequod-plus` at `44a6d08`, `src/clj/pequod_plus/csvgen.clj`: line 228
(`x1` of `solution-5`), against line 175 (`solution-4`) and line 288 (`solution-6`). The same
term is in `util.cljc` line 215 at `10da5d2` and in `csvgen.clj` line 228 at `44d8c15`.

**The problem the closed forms solve.** Over the inputs $`x_i`$ and the effort $`e`$, with
$`\lambda`$ the price of the council's product,

```math
\max_{x,\,e}\ \ \lambda\, a \prod_i x_i^{b_i}\, e^{c} \;-\; \sum_i p_i x_i \;-\; s\, e^{k}.
```

The paper states this well-being on p. 4 with the disutility of effort written $`e^f`$, without
a coefficient; p. 8 adds $`s`$, the "coefficient for disutility of effort", and `du`, its
exponent, which p. 9 passes on as $`k`$. The code maps $`a`$, $`s`$, $`c`$ and $`k`$ to total
factor productivity, the disutility-of-effort
coefficient, the effort elasticity and the disutility-of-effort exponent. That `pequod-plus`
solves exactly this problem is shown by its own closed forms for 3, 4, 6, 7 and 9 inputs, which
return its optimum to within 1 × 10⁻¹³ on every case below.

**Size of the error.** For the 7,492 councils of dep1ex01 with five inputs, at the prices of the
last round of year one in `pequod-cljs`'s `dep1ex61.csv`, the first input returned by
`solution-5` is between 33.9% below and 39.7% above the optimum (median of the absolute error
8.4%, above 10% for 42.4% of the councils), and the council's objective falls short of its
maximum by 0.27% at the median and 6.8% at most. At equal prices, such as the initial price of
700 for every good, the error is zero.

**Script output.** `python research/upstream/docker/pequod-plus/run_all.py` passes 31,409 worker
councils to `csvgen/process-wc` and checks each result against the first-order conditions and a
numerical maximiser (scipy), which do not use `pequod-plus` code:

```
commit   cases             N   count  all_match  output    effort    x1        x2..xN    max_FOC_residual  entry_point
-------  ----------------  --  -----  ---------  --------  --------  --------  --------  ----------------  -----------------
44a6d08  dep1ex01-final    3   1872   1872       1.80e-14  3.67e-14  1.73e-14  1.80e-14  1.39e-13          csvgen/process-wc
44a6d08  dep1ex01-final    4   5717   5717       1.40e-14  4.66e-15  2.10e-14  2.29e-14  2.58e-14          csvgen/process-wc
44a6d08  dep1ex01-final    5   7492   0          1.58e-14  5.16e-14  3.97e-01  2.75e-14  4.13e-01          csvgen/process-wc
44a6d08  dep1ex01-final    6   7492   7492       1.58e-14  5.33e-15  2.26e-14  2.65e-14  2.93e-14          csvgen/process-wc
44a6d08  dep1ex01-final    7   5570   5570       1.01e-14  6.56e-14  1.93e-14  2.02e-14  2.14e-13          csvgen/process-wc
44a6d08  dep1ex01-final    8   1857   0          7.33e-15  9.87e-01  2.24e-14  2.30e-14  1.57e+01          csvgen/process-wc
```

The same councils through `pequod-plus` built with `log-p2` replaced by `log-p3` in that one term:

```
44a6d08-log-p3  dep1ex01-final    5   7492   7492       1.58e-14  5.16e-14  1.95e-14  2.75e-14  1.85e-13          csvgen/process-wc
```

The row for 8 inputs is entry 7.

</details>

Check it: [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus)

## 7. `pequod-cljs` and `pequod-plus`: the effort of councils with 8 or 10 inputs has two terms of the wrong sign

In the closed-form effort for councils with 8 inputs, and in `pequod-plus` also 10, two terms
have a plus sign where the optimum needs a minus. The recorded effort of every such council is
far below its optimum: 92.3% to 98.7% below in `pequod-cljs`'s output. Supply, input demand and
GDP do not read the effort, so the book's tables are not affected.

<details>
<summary>Evidence: the code, the size of the error, the script output</summary>

**The terms.** In `solution-8` and `solution-10`, the terms $`b_i \log k`$ and $`b_i \log s`$
have a plus sign; in `solution-4` and `solution-6` the corresponding terms have a minus sign, and
the minus sign is the one that gives the optimum. With $`s k \gt 1`$, as in every council the
programs generate ($`s = 1`$, $`k`$ between 3 and 4), the recorded effort of every council with 8 or 10 inputs
is below its optimum. Its output and inputs are not affected, because they are computed before
the effort and do not use it.

**Where in the code.**

- `pequod-cljs`, `csvgen.clj` at `71e44d3`: line 622 (effort of `solution-8`); the closed forms
  of `pequod-cljs` go up to 8 inputs.
- `pequod-plus` at `44a6d08`, `src/clj/pequod_plus/csvgen.clj`: lines 436 (`solution-8`) and 592
  (`solution-10`), against lines 179 (`solution-4`) and 294 (`solution-6`); the same at
  `44d8c15`, and at `10da5d2` in `util.cljc` line 415.

**Size of the error.** In `pequod-cljs`'s output file `dep1ex61.csv`, the effort recorded for the
1,857 councils with 8 inputs is 92.3% to 98.7% below the optimum, and equals the value the sign
change predicts to within 3.5 × 10⁻¹⁶; the output recorded for the same councils is the optimum.
In `pequod-plus`, the effort of councils with 8 inputs is 62% to 98.7% below the optimum, and with
10 inputs 66.5% to 89.8%. In `pequod-cljs`, supply, input demand and GDP do not read the effort
(`csvgen.clj` lines 660–710, 846–852 and 867); the effort enters only the `wc_<id>_effort` columns
of the output files.

**Script output.** `python research/upstream/check_effort.py` solves every worker council of
dep1ex01 at the prices of its last proposal in `dep1ex61.csv` and compares the output and effort
the program recorded:

```
   N councils  match   max |z_rec/z_opt - 1|   e_rec/e_opt - 1: min     median        max  max |effort cond.|  max |e_rec/e_opt - flipped|
   3     1872   1872               1.299e-14             -3.730e-14  2.220e-16  4.885e-14           1.421e-13                    9.921e-01
   4     5717   5717               1.277e-14             -4.330e-15 -1.110e-16  4.441e-15           1.688e-14                    9.905e-01
   5     7492   7492               1.421e-14             -4.596e-14  4.441e-16  4.907e-14           1.847e-13                    9.894e-01
   6     7492   7492               1.465e-14             -4.552e-15  0.000e+00  4.663e-15           2.309e-14                    9.896e-01
   7     5570   5570               7.883e-15             -6.983e-14  2.220e-16  5.174e-14           2.500e-13                    9.890e-01
   8     1857      0               7.772e-15             -9.868e-01 -9.595e-01 -9.233e-01           1.565e+01                    3.469e-16
```

For `pequod-plus`, `python research/upstream/docker/pequod-plus/run_all.py`:

```
commit   N   count  min        median     max        max |observed - predicted_with_flipped_signs|
-------  --  -----  ---------  ---------  ---------  ---------------------------------------------
44a6d08  8   2057   -9.87e-01  -9.59e-01  -6.20e-01  6.66e-16
44a6d08  10  100    -8.98e-01  -7.79e-01  -6.65e-01  5.55e-16
```

</details>

Check it: [Effort](Reproducing-Limitations-Effort) ·
[pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus)

## 8. `pequod-plus`: the run log does not cover the published data

The author's run log for `pequod-plus` records round counts and eleven timed runs of 160 to 253
minutes each, all on `ppex` test economies with 300 to 3000 councils of each kind. No run in the
log uses the `dep1ex` data the published results were obtained on, and which economy each timed
run used cannot be recovered from the repository.

<details>
<summary>Evidence: the log, the code the runs used, the script output</summary>

**The log.** The round-count tables come from `ppex` experiments with 300 to 3000 worker councils
and as many consumer councils (`docs/notes.txt`, lines 9–14 and 35–36). The eleven timed runs,
2026-01-24 to 2026-03-15, are `ppex` experiments; their wall-clock times are 159 min 56 s to 253
min 11 s (the `real` lines 81, 115, 138, 157, 178, 199, 219, 238, 257, 276 and 291).

**The code those runs used.** The experiment argument is not read: `csvgen.clj` requires
`pequod-plus.ppex004` on line 2, and `setup` (line 80) loads `ppex004` on lines 99–100, unchanged
from `04b6caf` (2025-06-16) to `10da5d2`; that the timed runs used the committed code is an
inference. The Clojure namespace it loads, `src/clj/pequod_plus/ppex004.clj`, is not in the
repository's history; the repository has only the ClojureScript files
`src/cljs/pequod_plus/ppex001.cljs` to `ppex005.cljs`.

**Council counts.** The log states a council count for one command only, the one the first timed
run also used: "An iteration with 60,000 councils" (line 74, under 21 January 2026, about a run
still in progress), and "a full-sized experiment complete, with pollutants, in exactly four hours"
(line 86, under 24 January, the day of the first timed run). That the 60,000 councils describe
the timed run is an inference.

**Script output.** `python research/upstream/check_history.py` clones both repositories and
prints, for each statement in this entry, the git or text command that bears on it and its
output, for example:

```
  number of ^real lines: wiki=11  found=11  equal=True
```

```
  occurrences of 'dep1ex': 0
```

</details>

Check it: [Repository history](Reproducing-Limitations-History)

## 9. No timing is recorded for the runs behind the book

`pequod-cljs` contains no wall-clock figure for any run, so the published results carry no
measure of what they cost to compute. Run again in Docker, year one of experiment 1 takes about
18 to 23 minutes.

<details>
<summary>Evidence: the repository search and the Docker measurements</summary>

**The repository.** The script `bin/bigger_csv.sh` runs each experiment under `time`, but the
output was not saved in the repository.

**The Docker measurements.** `csvgen.clj` at `71e44d3`, run in Docker on experiment 1 (OpenJDK
11.0.16, Leiningen 2.9.8 with its default JVM options, a Docker VM with 12 CPUs and 8 GB on a
Windows laptop), takes 81 to 119 s to load the 160 MB input and compute round 1, then 54 to 97 s
per round, with a peak container memory of 2.0 to 4.5 GiB, over three runs of `run.py` under
different background load; year one, 19 rounds, comes to about 18 to 23 minutes.

**Script output.** `python research/upstream/check_history.py` searches every file in the full
history of `pequod-cljs` for the forms a timing takes (`real`, `\d+m\d+(\.\d+)?s`, minutes,
hours, seconds, `elapsed`), with `time lein run` as a control that has to match, and the commit
messages of both repositories:

```
  blobs: 734, 2,366,462,591 bytes; text blobs searched: 734; binary blobs skipped: 0
  blobs a tree names but the clone lacks, and so not searched: 0
```

The only matches of a timing pattern are the word "real", in `docs/pequod2-README.md`, line 27
("… implemented in a real economy"), and in the message of `pequod-plus` commit `a4c01b3` ("First
real commit."); none of the 273 commit messages of `pequod-cljs` matches.
`docker/pequod-cljs/run.py` prints the time and memory of each run.

</details>

Check it: [Repository history](Reproducing-Limitations-History) ·
[pequod-cljs in Docker](Reproducing-Limitations-Pequod-Cljs)

## What demplan does about each entry

| Entry | What demplan does |
|---|---|
| 1 | `book_2021_rule` implements the program's rule, and its docstring states both differences from the book's text. Round counts match Table 9.1 on all 40 experiments |
| 2 | The reproduction reports the book's tables as printed, and lists each cell that differs from the program's output with the output's value |
| 3 | The mapping is established for all 40 experiments and stated with every per-experiment comparison, together with the kind of evidence for each |
| 4, 5 | Demand is aggregated per commodity and the step multiplier is per commodity; a round on dep1ex01 takes about 0.06 s |
| 6, 7 | The worker councils' closed form is one general expression for any number of inputs, not one expression per input count |
| 8 | All 40 published experiments are run on the published data and compared with the book's five tables |
| 9 | Timing figures in the README state what was run, on which data, and under what load they were measured |
| all | Each entry above has a check in `research/upstream/` that reruns it on upstream's own files and programs |

## Running the checks

Each guide takes you through one group of checks: what to install, the command to type, and what
every part of the output means, including which lines are the controls. No knowledge of Clojure
or of the upstream code is needed. Start with the setup page; after that the guides can be
followed in any order.

| Guide | Entries | Needs | Run time |
|---|---|---|---|
| [Setup](Reproducing-Limitations-Setup) | all | Python 3.11 or newer, git; 4.0 GB of downloads | 15 to 30 min, plus the downloads |
| [The output files](Reproducing-Limitations-Output-Files) | 1, 2 | the setup | 10 s |
| [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering) | 1, 3 | the setup | 2 min, then 1 to 11 min |
| [Effort](Reproducing-Limitations-Effort) | 7 | the setup | 1 to 2 min |
| [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus) | 4, 5, 6, 7 | the setup and Docker | 4 to 7 min, plus 10 to 15 min to build the first time |
| [pequod-cljs in Docker](Reproducing-Limitations-Pequod-Cljs) | 1, 9 | the setup and Docker with 8 GB of memory | about 20 min |
| [Repository history](Reproducing-Limitations-History) | 8, 9 | the setup | 7 to 9 min, after cloning about 1 GB |

<details>
<summary>How the checks are built</summary>

The checks use upstream's own artefacts wherever possible: the output files the authors
committed, their programs built from their own `project.clj` in Docker, and their functions
called directly. Every upstream file is pinned by commit and checked by sha256, every check runs
one control that should agree and one that should not, and no upstream code is copied into
demplan's repository. The outputs quoted on this page are excerpts of those scripts' output,
unchanged. A reference of every script's options is in
[`research/upstream/README.md`](https://github.com/enshulv/demplan/blob/master/research/upstream/README.md).

</details>

## Sources

Line numbers refer to the stated commit. They go stale as the repositories change; the commit
does not.

| Short name | Source | Version cited |
|---|---|---|
| the book | Hahnel, R. (2021). *Democratic Economic Planning.* Routledge. Chapter 9 | pages as printed |
| the slides | Hahnel, R., Szczepanczyk, M., and Weisdorf, M. (2020). *Computer Simulation Experiments of Participatory Annual Planning.* Systems Science Noon Seminar, 4 December 2020 | slide numbers |
| the paper | Szczepanczyk, M. (2023). Pseudocode and algorithms for computer simulations of democratically planned economies. *Journal of Information Economics* 1(3) | pages of the author's version, <http://www.szcz.org/img/jie-paper-2023.pdf> |
| `pequod-cljs` | <https://github.com/msszczep/pequod-cljs>, the program the book's note 7 to chapter 9 (p. 192) names | `src/clj/pequod_cljs/csvgen.clj` at `71e44d3` (2020-06-23); output files at `df6dc57` (2020-06-23) |
| `pequod-plus` | <https://github.com/msszczep/pequod-plus>, branch `db` | `44a6d08` (2026-08-26); `44d8c15` (2026-09-12), the head of `db` on 2026-09-28; for the code committed when the author's timed runs were made, `10da5d2` (2026-03-22), whose `util.cljc` and `csvgen.clj` are unchanged since `0d2506d` (2026-01-18) |
| the data | `dep1ex01` to `dep1ex40`, <https://www.szcz.org/depexperiments/> | as downloaded |
