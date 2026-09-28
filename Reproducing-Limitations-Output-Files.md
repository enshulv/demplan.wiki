# Reproducing the limitations: the output files

This guide reproduces entries [1](Limitations-of-Existing-Implementations#1-no-published-text-states-the-price-update-rule-the-published-runs-used)
and [2](Limitations-of-Existing-Implementations#2-four-cells-of-the-books-tables-differ-from-the-programs-output)
from the files the authors themselves committed. It needs no Docker and no demplan, and runs in
about 10 seconds once the files are downloaded.

**Before this guide:** [Setup](Reproducing-Limitations-Setup), steps 1 to 4.

The steps:

- [Step 1](#step-1-run-the-script) runs one script.
- [Steps 2 to 5](#step-2-read-the-header) read Part 1 of its output, the price rule (entry 1).
  Step 4, checking one cell by hand, is optional.
- [Steps 6 and 7](#step-6-read-part-2-the-books-tables-entry-2) read Part 2, the book's tables
  (entry 2).
- [What would show the entries wrong](#what-would-show-the-entries-wrong) lists the results that
  would refute them.

## What the check uses

The program behind the book's chapter-9 tables is `pequod-cljs`. Its authors committed the
program's output for every experiment: one CSV file per run, `dep1ex61.csv` to `dep1ex100.csv`,
in commit `df6dc57`. Each row of a file is one round of the planning procedure. For each of the
500 commodities, a row records:

- the price, the supply and the demand;
- the step the price was moved by (`new-deltas`);
- the stored multiplier (`pdlist`).

That is enough to test a claim about the price rule without running the program: take the supply
and demand the program recorded in a row, compute the step under each candidate rule, and see
which rule gives the step the program recorded. The same files also give the round counts that
the book's tables print.

## Step 1: Run the script

```sh
python research/upstream/check_outputs.py
```

If the output files are not on disk yet, the script downloads them first (1.8 GB). The whole
output is about 400 lines. The steps below go through it in order.

## Step 2: Read the header

The output starts by checking each upstream file against the manifest:

```text
Upstream files (pinned in manifest.tsv, checked by sha256):
  verified    pequod-cljs@71e44d3/csvgen.clj  91602 bytes  sha256 453e335898c0733e
```

It then prints, from that pinned file, the lines of the program the check relies on, each with
its line number, under the heading
`msszczep/pequod-cljs@71e44d3:src/clj/pequod_cljs/csvgen.clj:`. They are not reproduced on this
page, because `pequod-cljs` has no licence. Read them in your own output, or open
[`csvgen.clj` at `71e44d3`](https://github.com/msszczep/pequod-cljs/blob/71e44d39a36a22b1acf9355baa7e96c20ad18273/src/clj/pequod_cljs/csvgen.clj)
on GitHub.

<details>
<summary>The program lines that matter, with their line numbers</summary>

- line 718 computes $`1.05 - 0.5^{v}`$ from this round's supply and demand;
- line 647 multiplies it by the stored `pdlist` value and puts the floor of 0.001 under the
  result;
- lines 787 to 798 store $`v`$ capped at 0.25 as the next round's `pdlist`.

</details>

## Step 3: Read Part 1, the price rule (entry 1)

The first table recomputes the step of every cell under three rules and reports the largest
error of each:

```text
Step recomputed from the row's own supply and demand, relative error |w - w_csv| / w_csv:
rule                               year    cells   max error                 recorded               computed   where
program                               1   384000   2.155e-15    0.0016099659828703412  0.0016099659828703377   exp 10 dep1ex70.csv line 6 year 1 round 5 private-goods-56
program                               2   191500   2.125e-15    0.0011226581802753351  0.0011226581802753328   exp 13 dep1ex73.csv line 26 year 2 round 5 nature-21
book                                  1   384000   7.735e+01                    0.001    0.07834915065101725   exp 3 dep1ex63.csv line 3 year 1 round 2 intermediate-goods-6
book                                  2   191500   2.248e+01                    0.001   0.023476427227716933   exp 23 dep1ex83.csv line 24 year 2 round 3 intermediate-goods-76
paper                                 1   384000   5.128e+01                    0.001   0.052275896186571386   exp 1 dep1ex61.csv line 3 year 1 round 2 intermediate-goods-24
paper                                 2   191500   2.248e+01                    0.001   0.023476427227716933   exp 23 dep1ex83.csv line 24 year 2 round 3 intermediate-goods-76
```

- **program**, the lagged rule stated in entry 1: the largest error is 2 × 10⁻¹⁵, the size of
  the rounding error of double-precision arithmetic. The rule gives the recorded step in every
  cell, to the last digit or two of 17.
- **book** and **paper**, the rules as printed on p. 181 of the book and p. 7 of the paper: the
  recorded step is off by a factor of up to 77 and 51.

<details>
<summary>How to read the columns, and why the printed rules are the control</summary>

Each row takes one rule and one year and recomputes the step in every cell: 384,000 cells in
year one and 191,500 in year two, over the 40 files. **max error** is the largest relative
difference between the step the program recorded and the step the rule gives. **where** is the
cell where that largest difference occurs.

The two printed rules are the control that should not agree. They do not, and so the agreement of
the program's rule is not something any rule would show.

</details>

## Step 4: Check one cell by hand

This step is optional. The **where** column lets you check a row yourself. The paper row names
experiment 1, file `dep1ex61.csv`, line 3 (round 2), commodity `intermediate-goods-24`. Save the
following as `one_cell.py` in the `demplan` folder:

```python
import csv
path = "research/data/upstream/pequod-cljs@df6dc57/dep1ex61.csv"
good = "intermediate-goods-24"
with open(path, newline="") as f:
    rows = csv.reader(f)
    header = next(rows)
    round1, round2 = next(rows), next(rows)
col = {name: i for i, name in enumerate(header)}
def cell(row, quantity):
    return float(row[col[f":{quantity}-{good}"]])
s, d = cell(round2, "supply"), cell(round2, "demand")
v = abs(2 * (s - d)) / (s + d)
v_prev = cell(round1, "pdlist")
print("round 2 supply", s, "demand", d, "v", v)
print("round 1 pdlist (v of round 1, capped at 0.25)", v_prev)
print("recorded step      ", cell(round2, "new-deltas"))
print("program: max(0.001, v_prev * (1.05 - 0.5**v))", max(0.001, v_prev * (1.05 - 0.5 ** v)))
print("book:    min(v, 0.25) * (1.05 - 0.5**v)      ", min(v, 0.25) * (1.05 - 0.5 ** v))
print("paper:   min(v, 0.25) * (1.05 - 0.5**min(v, 0.25))", min(v, 0.25) * (1.05 - 0.5 ** min(v, 0.25)))
```

and run it:

```sh
python one_cell.py
```

```text
round 2 supply 705.2569159567221 demand 977.6740733891595 v 0.3237413288566514
round 1 pdlist (v of round 1, capped at 0.25) 0.0018301376686175035
recorded step       0.001
program: max(0.001, v_prev * (1.05 - 0.5**v)) 0.001
book:    min(v, 0.25) * (1.05 - 0.5**v)       0.06275120970468012
paper:   min(v, 0.25) * (1.05 - 0.5**min(v, 0.25)) 0.052275896186571386
```

This one cell shows what the printed texts leave out:

- In round 1 this commodity was almost in balance ($`v = 0.0018`$).
- In round 2 it is 32% out of balance, and both printed rules would move its price by 5 to 6%.
- The program multiplies by the previous round's value instead, so the step falls to the floor,
  0.001, which is what the file records.

The paper's value, 0.052275896186571386, is the **computed** number in the script's paper row
above.

## Step 5: Read the rest of Part 1

The next table settles how year two starts:

```text
Year two, round one, with the program's rule, the stored state carried over from the
last row of year one or set back to its initial value (multiplier 0.25, price 700):
rule                               year    cells   max error                 recorded               computed   where
step, pdlist carried                  2    20000   1.680e-15    0.0018069417358994144  0.0018069417358994113   exp 26 dep1ex86.csv line 22 year 2 round 1 intermediate-goods-40
step, pdlist reset                    2    20000   1.931e+01    0.0020117544821453117    0.04085956820870651   exp 36 dep1ex96.csv line 22 year 2 round 1 labor-38
price, price carried                  2    20000   0.000e+00   every cell equal
price, price reset                    2    20000   6.697e-01       420.64898081849793      702.3507710156636   exp 28 dep1ex88.csv line 22 year 2 round 1 labor-22
```

The program carries year one's last multiplier and prices into year two (error 0). Starting
again from 0.25 and 700, the control, gives large errors.

The last table of Part 1 checks the other recorded columns:

```text
rule                               year    cells   max error                 recorded               computed   where
pdlist                                1   384000   0.000e+00   every cell equal
pdlist                                2   191500   0.000e+00   every cell equal
price                                 1   384000   0.000e+00   every cell equal
price                                 2   191500   0.000e+00   every cell equal
surplus                               1   384000   0.000e+00   every cell equal
surplus                               2   191500   0.000e+00   every cell equal
threshold                             1   384000   0.000e+00   every cell equal
threshold                             2   191500   0.000e+00   every cell equal
```

They agree with the same reading exactly: the stored multiplier is this round's $`v`$ capped at
0.25, each price is the previous price moved by the recorded step, and so on. Together with the
table in step 3, every quantity the price rule involves is accounted for.

## Step 6: Read Part 2, the book's tables (entry 2)

Part 2 reads, from each file, the numbers the book's tables print, and sets them next to the
printed values. The main table has one row per experiment:

```text
exp output file   |   9.1 <5% |   9.2 <3% |     9.5 |   9.4 #I | 9.4 GDP printed       output  trunc  round | y1 rows y2 rows
                  |  book out |  book out |  bk out | book out |
  1 dep1ex61.csv  |  12  12  |  19  19  |  4  4  |   6  6  |            2.6%   2.60078573    yes     no |      19      10
  2 dep1ex62.csv  |  12  12  |  19  20* |  4  4  |   7  7  |          2.549%   2.54957134    yes     no |      20      10
  3 dep1ex63.csv  |  12  12  |  20  19* |  4  4  |   7  7  |          2.528%   2.52815317    yes    yes |      19      10
```

Scroll through the 40 rows: all but four cells agree. The script then lists the four and shows
the rounds around each:

```text
Cells where the printed table differs from the output: 4

  Table 9.2 #I, experiment 2: printed 19, dep1ex62.csv gives 20
    year 1, per round: line, colour, worst threshold-report, its commodity, values >= 10 / >= 5 / >= 3
    round 18  line  19  :green       3.2640353808574463  intermediate-goods-59  [0, 0, 65]
    round 19  line  20  :green       3.0071567510474613  labor-70               [0, 0, 1]
    round 20  line  21  :blue        2.8865099648072228  labor-27               [0, 0, 0]
    line 22: exponent-sum (the year ends)
```

<details>
<summary>How to read the main table, and why experiment 2 counts 20 in the output</summary>

For each table, **book** is the printed value and **out** the value in the output file; a `*`
marks a cell where they differ. The GDP columns give the printed growth, the growth computed from
the file as the book's note 15 describes, and whether the printed value equals it truncated
(**trunc**) or rounded (**round**) to three decimals.

Table 9.2 counts the first round in which every commodity's imbalance is below 3%. In
`dep1ex62.csv`, round 19 still has one commodity (`labor-70`) at 3.007%. The program itself marks
that round `:green` and the next `:blue`, its colour for "all below 3%". So the output says 20;
the table prints 19. The other three cells are listed the same way.

</details>

The sums show what the book's text used:

```text
Sums and means over experiments 1-40:
  table      output sum      mean   printed sum      mean
  9.1 #I            474   11.8500           474   11.8500
  9.2 #I            768   19.2000           769   19.2250
  9.5 #I            151    3.7750           151    3.7750
  9.4 #I            263    6.5750           261    6.5250
  9.4 GDP                  2.4465                  2.4461

The book's text (Hahnel 2021), against the means above:
  page    figure                                          text    output   printed
  p. 179  mean first round < 5% (Table 9.1)              11.85   11.8500   11.8500
  p. 179  mean first round < 3% (Table 9.2)               19.2   19.2000   19.2250
  p. 179  difference of these two means                   7.35    7.3500    7.3750
  p. 183  mean year-2 first round < 5% (Table 9.4)       6.575    6.5750    6.5250
  p. 183  mean real GDP growth, % (Table 9.4)            2.446    2.4465    2.4461
  p. 185  mean rounds from < 10% to < 5% (Table 9.5)      3.77    3.7750    3.7750
```

Where the output and the printed tables differ (Tables 9.2 and 9.4), the means in the book's
text are the output's means.

## Step 7: Read the control of Part 2

Part 2 assumes that book experiment N is the file `dep1ex(60+N).csv`. The last table tests that
assumption by scoring every file against every row of the book's tables. A score is how many of
the five cells (Tables 9.1, 9.2, 9.5, 9.4 rounds and 9.4 GDP) a file matches in one row.

```text
  file           N = M-60 score   best other score rows with it   rows scoring 5   rows whose GDP cell is equal (their score)
  dep1ex51.csv         -     -                  4           12   -                -
```

```text
  dep1ex61.csv         1     5                  4            3   [1]              1(5), 24(3)
  dep1ex62.csv         2     4                  4            2   -                2(4)
```

- `dep1ex61.csv` matches row 1 in all five cells and no other row fully.
- `dep1ex62.csv` scores 4, the missing cell being the Table 9.2 cell from step 6.
- The files `dep1ex51.csv` to `dep1ex60.csv`, committed alongside the others, are the control:
  none of them matches any row fully.

The mapping itself is the subject of the
[next guide](Reproducing-Limitations-Rules-And-Numbering).

## What would show the entries wrong

- Entry 1 is wrong if the **program** rows of step 3 show an error far above 10⁻¹⁵, or if either
  printed rule shows an error near it.
- Entry 2 is wrong if the list in step 6 does not have exactly the four cells the entry names, or
  if the sums do not come out as printed there.

If you get either result, please [open an issue](https://github.com/enshulv/demplan/issues) with
the output attached.

**Next:** [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering).
