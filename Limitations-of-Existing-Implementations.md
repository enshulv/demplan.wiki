# Limitations of existing implementations

This page lists where the published participatory planning simulations of Hahnel, Szczepanczyk
and Weisdorf are incomplete or disagree with each other: the published texts, the published
tables, and two of the public implementations, `pequod-cljs` and `pequod-plus`. Each entry gives what was observed, where it is
(repository, file, line and commit, or page), and what it affects. Where a figure comes from
demplan, it was measured on the public dep1ex archives with the prefab
`demplan.prefabs.hahnel`; the scripts and intermediate numbers are in
[`docs/research/reproduction.md`](https://github.com/enshulv/demplan/blob/master/docs/research/reproduction.md)
and
[`docs/research/upstream-code-issues.md`](https://github.com/enshulv/demplan/blob/master/docs/research/upstream-code-issues.md).

Line numbers refer to the stated commit. They go stale as the repositories change; the commit
does not.

## Sources

| Short name | Source | Version cited |
|---|---|---|
| the book | Hahnel, R. (2021). *Democratic Economic Planning.* Routledge. Chapter 9 | pages as printed |
| the slides | Hahnel, R., Szczepanczyk, M., and Weisdorf, M. (2020). *Computer Simulation Experiments of Participatory Annual Planning.* Systems Science Noon Seminar, 4 December 2020 | slide numbers |
| the paper | Szczepanczyk, M. (2023). Pseudocode and algorithms for computer simulations of democratically planned economies. *Journal of Information Economics* 1(3) | pages of the author's version, <http://www.szcz.org/img/jie-paper-2023.pdf> |
| `pequod-cljs` | <https://github.com/msszczep/pequod-cljs>, the program the book's note 7 to chapter 9 (p. 192) names | `src/clj/pequod_cljs/csvgen.clj` at `71e44d3` (2020-06-23); output files at `df6dc57` (2020-06-23) |
| `pequod-plus` | <https://github.com/msszczep/pequod-plus>, branch `db` | `44a6d08` (2026-08-26); for the code the author's timed runs used, `10da5d2` (2026-03-22), whose `util.cljc` and `csvgen.clj` are unchanged since `0d2506d` (2026-01-18) |
| the data | `dep1ex01` to `dep1ex40`, <https://www.szcz.org/depexperiments/> | as downloaded |

## 1. No published text states the price-update rule the published runs used

**Observation.** `pequod-cljs` computes each commodity's step in round k as

`w_k = max(0.001, min(v_{k−1}, 0.25) · (1.05 − 0.5^{v_k}))`, with `v_{−1} = 0.25`,

where `v` is the commodity's relative imbalance. The multiplier is the **previous** round's
imbalance, capped at 0.25; the exponent is this round's, uncapped; the step has a floor of 0.001.
The published texts each give part of this:

- The book, p. 181: "for any v > 0.25 we substituted 0.25 for v where it first appears in the
  price adjustment formula, but not where it appears as an exponent". It states where the cap
  applies. It does not state that the multiplying `v` is the previous round's, or the floor.
- The slides, slide 5: "w = v(1.05 − 0.5ᵛ) except when v > 0.25", without saying what happens
  then. The paper, p. 7: "except when v > 0.25 then v = 0.25"; read literally, that caps `v` in
  both places it appears, which is not what the program does.
- The paper, p. 10 (pseudocode): "Multiply this price adjustment (termed a price delta) to the
  corresponding price adjustment of the previous round and take its absolute value. Then take the
  smaller of this product and the price adjustment just computed. Return this result or 0.001
  whichever is larger." It states the lag and the floor. It does not say which previous-round
  quantity "the corresponding price adjustment" is; the program shows it is the capped imbalance.

**Where.** `pequod-cljs`, `csvgen.clj` at `71e44d3`: line 164 (every commodity's stored
imbalance starts at 0.25); lines 646–647 (`get-deltas`: the floor of 0.001 and the product with
the stored value); line 718 (the base `1.05 − 0.5^v` from this round's surplus); lines 787–789
(`update-pdlist`: the stored value is the imbalance capped at 0.25); lines 890–894 (the price
update receives the stored list from the previous round); lines 899 and 925 (the new list is
computed after the update and stored for the next round).

**Effect.** Measured with demplan's councils on dep1ex01 to 05, cold start, first round with
every imbalance below 5%:

| Rule | Rounds |
|---|---|
| As printed in the book: this round's `v`, capped where it multiplies | 11, 11, 10, 11, 11 |
| As printed in the slides and the paper, with the cap applied to both occurrences | 14, 13, 13, 14, 13 |
| The program's rule | 12, 12, 12, 12, 12 |
| The book, Table 9.1, experiments 1 to 5 | 12, 12, 12, 12, 12 |

With the program's rule, the worst imbalance of every round matches the program's output files
`dep1ex61.csv` to `dep1ex100.csv` (commit `df6dc57`) to within 1.9 × 10⁻¹² percentage points,
in all 40 experiments. An implementation written from
any one of the published texts reproduces the published round counts only if it resolves the
omissions the same way the program does.

## 2. Four cells of the book's tables differ from the program's output

**Observation.** The program's output files `dep1ex61.csv` to `dep1ex100.csv` (`pequod-cljs`,
commit `df6dc57`) hold the per-round results of the runs behind the book's tables (entry 3). The
printed tables differ from them in four cells:

| Table | Experiment | Printed | Program's output |
|---|---|---|---|
| 9.2, first round with every imbalance below 3% | 2 | 19 | 20 (`dep1ex62.csv`) |
| 9.2 | 3 | 20 | 19 (`dep1ex63.csv`) |
| 9.2 | 38 | 19 | 18 (`dep1ex98.csv`: worst imbalance 2.9992% in round 18) |
| 9.4, year two, first round with every imbalance below 5% | 16 | 5 | 7 (`dep1ex76.csv`) |

The book's text follows the output, not the printed tables:

- p. 179: "On average, it took 19.2 iterations … which is 7.35 more iterations than the 11.85".
  The output's 40 values sum to 768, a mean of 19.2, and 19.2 − 11.85 = 7.35. The printed Table
  9.2 sums to 769, a mean of 19.225. Swapping experiments 2 and 3 leaves the sum unchanged; the
  extra round is experiment 38.
- p. 183: "on average it took only 6.575 iterations". The output's 40 values sum to 263, a mean
  of 6.575. The printed Table 9.4 sums to 261, a mean of 6.525.

The slides (slide 7) and the paper (p. 12) give 6.5 for the same figure.

The GDP column of Table 9.4 equals the growth computed from the output as note 15 describes
(p. 193), **truncated** to three decimals, in all 40 experiments; rounded, it equals it in 25.
Tables 9.1 and 9.5 equal the output in all 40 experiments. The repository does not show at which
step the four cells changed.

**Effect.** A reproduction compared with the printed tables shows differences that are not in
the procedure: with the program's rule, demplan matches the output in all four cells and so
differs from the print. The mean of Tables 9.2 and 9.4 depends on whether the text or the table
is taken. Table 9.6 cannot be checked this way: its output files (`dep2ex61` to `dep2ex100`) are
not in the repository.

## 3. The numbering of the book's experiments is not stated

**Observation.** The book numbers its experiments 1 to 40 and does not say which data file each
one used. Experiment N is `dep1exNN` on the public site and `dep1ex(60+N)` in `pequod-cljs`:

- For experiments 1 to 18, the public input file with its first-line namespace changed has the
  same sha256 as the LFS pointer of `dep1ex(60+N).clj` in the repository, and no other pointer.
- For experiments 19 to 40 the repository has no input files. demplan's run on `dep1exNN` gives
  the same worst imbalance as `dep1ex(60+N).csv` in every round, to within 1.9 × 10⁻¹² percentage
  points, and the output matches row N of the book's tables apart from the cells in entry 2.
  That two randomly generated economies give the same trajectory to twelve significant digits
  is taken to mean they are the same economy (an inference).
- The repository's own `dep1ex01` to `dep1ex50` (commit `0d24482`) are a different, smaller data
  set, and its outputs `dep1ex51.csv` to `dep1ex60.csv` do not line up with any row of the book's
  tables.

**Effect.** Without this mapping, a per-experiment comparison with the book has nothing to
compare against. It has to be established from the repository's files; the book does not give it.

## 4. `pequod-plus`: consumer demand for private and public goods is not separated by commodity

**Observation.** `compute-surpluses-prices` computes supply and demand for one commodity at a
time. Its supply branches and its input-demand branches select that commodity by its id. Its
private-good and public-good demand branches do not: each sums the demand of every consumer
council for every private (or public) good, and uses that one total as the demand for each
commodity of the category. Public goods are then divided by the number of councils.
`update-surpluses-prices` passes the full list of consumer councils to every call.

**Where.** `pequod-plus` at `44a6d08`, `src/cljc/pequod_plus/util.cljc`: lines 131–137 (supply
selected by id), lines 159–163 (private-good demand, not selected), lines 182–187 (public-good
demand, not selected), line 319 (the full council lists passed for every commodity). The same
branches are at lines 479–483 and 502–507 at `10da5d2`. The SQLite path has the same pattern:
`src/clj/pequod_plus/csvgen.clj` lines 750–751 at `44a6d08` sum `demand` over all rows of
`private_goods` and `public_goods` with no condition on `good_id`, although that column is stored
(line 844) and indexed (lines 927 and 929).

**Effect.** Each private good's supply is compared with the demand for all private goods
together, so the quantities, prices and surpluses a `pequod-plus` run converges to cannot be
compared with an implementation that aggregates per commodity. The book's tables come from
`pequod-cljs`, not from `pequod-plus`; demplan aggregates per commodity and reproduces the worst
imbalance of every round of `pequod-cljs` (entry 1).

The same structure sets the cost of a round. At 30,000 consumer councils and 100 goods per
category, the size of the dep1ex economies, the two branches walk 200 × 30,000 × 100 = 6.0 × 10⁸ demand entries per
round; one pass that groups demand by commodity would walk 6.0 × 10⁶. These operation counts
are derived from the code. How much of the author's "An iteration with 60,000 councils now takes
about two minutes" (`docs/notes.txt`, line 74) it accounts for is an estimate: it was not
measured on a JVM.

## 5. `pequod-plus`: the step multiplier is one signed mean per category

**Observation.** `pequod-plus` multiplies each commodity's step by one value per category of
goods, computed by `calculate-price-deltas` as the absolute value of the category's mean surplus
divided by the mean of its mean supply and mean demand. Surpluses of opposite sign within a
category offset each other before the absolute value is taken. `pequod-cljs` uses one value per
commodity.

**Where.** `pequod-plus` at `44a6d08`, `src/cljc/pequod_plus/util.cljc`: lines 269–272
(`calculate-price-deltas`), line 628 (`update-price-deltas` calls it once per category), lines
110–115 (`get-delta`: the product, the minimum and the floor of 0.001), line 196 (the category
value passed to `get-delta`). `pequod-cljs`, `csvgen.clj` at
`71e44d3`, lines 787–789.

**Effect.** When a category has commodities in surplus and in shortage at the same time, the
offset reduces its multiplier, to near zero when they balance, and the step of every commodity
in the category shrinks with it, down to the floor of 0.001, however far each commodity is from
balance. This follows from the formula; it was not measured separately.

## 6. `pequod-plus`: one term of `solution-5` uses the second input's price where the pattern gives the third's

**Observation.** The closed-form input demand for worker councils with five inputs has, in the
expression for the first input, a term `b3·k·log(p2)` where the corresponding expressions for
four and six inputs have `b3·k·log(p3)`.

**Where.** `pequod-plus` at `44a6d08`, `src/clj/pequod_plus/csvgen.clj`: line 228 (`x1` of
`solution-5`), against line 175 (`solution-4`) and line 288 (`solution-6`).

**Effect.** For every worker council with exactly five inputs, the demand for its first input is
computed with `log(p2)` in a term where the expressions for four and six inputs use `log(p3)`.

## 7. `pequod-plus`: the run log does not cover the published data

**Observation.** The round-count tables in the author's log come from `ppex` experiments with
300 to 3000 councils (`docs/notes.txt`, lines 9–14 and 35–36). The eleven timed runs, 2026-01-24
to 2026-03-15, are `ppex` experiments; their wall-clock times are 159 min 56 s to 253 min 11 s
(the `real` lines 81, 115, 138, 157, 178, 199, 219, 238, 257, 276 and 291). No run in the log uses
the `dep1ex` data. In the code those runs used, the experiment argument is not read: `csvgen.clj`
requires `pequod-plus.ppex004` on line 2, and `setup` (line 80) loads `ppex004` on lines 99–100,
unchanged from `04b6caf` (2025-06-16) to `10da5d2`. The Clojure namespace it loads,
`src/clj/pequod_plus/ppex004.clj`, is not in the repository's history; the repository has only
the ClojureScript files `src/cljs/pequod_plus/ppex001.cljs` to `ppex005.cljs`.
The council count is stated for one timed run only, the first: "An iteration with 60,000 councils"
(line 74) and "a full-sized experiment complete, with pollutants, in exactly four hours" (line 86).

**Effect.** No recorded run of this code uses the data the published results were obtained on,
and which economy each timed run used cannot be recovered from the repository.

## 8. No timing is recorded for the runs behind the book

**Observation.** `pequod-cljs` contains no wall-clock figure for any run. Its script
`bin/bigger_csv.sh` runs each experiment under `time`, but the output was not saved in the
repository.

**Effect.** The published results carry no measure of what they cost to compute.

## Why these gaps exist, and what demplan adds

Building a simulation that others can reproduce takes engineering work that is separate from
the economic question it serves, and not every researcher has had the chance to learn it. That
gap is the problem demplan exists to address, and closing it is this library's contribution to
the field.

Following the usual practice with prior work, each open point above is taken up where it was
left:

| Entry | What demplan does |
|---|---|
| 1 | `book_2021_rule` implements the program's rule, and its docstring states both differences from the book's text. Round counts match Table 9.1 on all 40 experiments |
| 2 | The reproduction reports the book's tables as printed, and lists each cell that differs from the program's output with the output's value |
| 3 | The mapping is established for all 40 experiments and stated with every per-experiment comparison, together with the kind of evidence for each |
| 4, 5 | Demand is aggregated per commodity and the step multiplier is per commodity; a round on dep1ex01 takes about 0.06 s |
| 6 | The worker councils' closed form is one general expression for any number of inputs, not one expression per input count |
| 7 | All 40 published experiments are run on the published data and compared with the book's five tables |
| 8 | Timing figures in the README state what was run, on which data, and under what load they were measured |
