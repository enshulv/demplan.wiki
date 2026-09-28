# Reproducing the limitations: rules and numbering

This guide reproduces entry
[3](Limitations-of-Existing-Implementations#3-the-numbering-of-the-books-experiments-is-not-stated),
which data file each of the book's experiments used, and the part of entry
[1](Limitations-of-Existing-Implementations#1-no-published-text-states-the-price-update-rule-the-published-runs-used)
that runs the councils under each price rule. It runs two scripts. The first uses only upstream
files. The second runs demplan's model of the councils, because the round counts of a rule can
only be seen by running it.

**Before this guide:** [Setup](Reproducing-Limitations-Setup), steps 1 to 4. The
[output files guide](Reproducing-Limitations-Output-Files) is not required, but it explains the
output files these scripts compare with.

The steps:

- [Step 1](#step-1-match-the-input-files) matches the public archives with the repository's
  input files by hash. It covers experiments 1 to 18. About 2 minutes.
- [Step 2](#step-2-run-the-councils-under-each-price-rule) runs the councils under five price
  rules. It covers all 40 experiments. 7 to 11 minutes.
- [Step 3](#step-3-read-one-experiment) and [step 4](#step-4-read-the-summary) read that
  output.
- [What would show the entries wrong](#what-would-show-the-entries-wrong) lists the results that
  would refute the entries.

## Background

The book numbers its experiments 1 to 40. The public data site has 40 economies,
`dep1ex01.clj.gz` to `dep1ex40.clj.gz`. The `pequod-cljs` repository has output files named
`dep1ex61.csv` to `dep1ex100.csv`. The book does not say how these three numberings relate.
The claim of entry 3 is that book experiment N is the public file `dep1exNN` and the output file
`dep1ex(60+N).csv`.

<details>
<summary>How step 1 can prove two files identical: Git LFS pointers</summary>

The repository stores its large input files in Git LFS. What is committed for an LFS file is a
three-line pointer holding the sha256 and the size of the real file. The public archive and the
repository's file differ in exactly one place: the first line, which names the file,
`(ns pequod-cljs.dep1ex01)` in the public one. If that line is set to
`(ns pequod-cljs.dep1ex61)` and the result has the sha256 in the pointer `dep1ex61.clj`, the two
are the same file byte for byte.

</details>

## Step 1: Match the input files

```sh
python research/upstream/check_inputs.py
```

This takes about 2 minutes: it decompresses each of the 40 archives (160 MB each) and hashes it
once for every pointer. It downloads the archives first if they are missing (2.2 GB).

The result is a matrix of all 40 × 20 comparisons, one row per archive and one column per
pointer, `#` for a match:

```text
Hit matrix: row N = archive dep1exNN, column M = pointer dep1exMM.clj; # = sha256 and size equal, . = not equal
       51 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78
    1   .  .  #  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .
    2   .  .  .  #  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .
    3   .  .  .  .  #  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .
```

```text
   18   .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  #
   19   .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .
```

```text
Archives whose hits are exactly [60 + N] where that pointer exists and none otherwise: 40 of 40
```

- Rows 1 to 18 have exactly one `#`, on the diagonal $`N \to 60 + N`$.
- Every other cell of the matrix is a comparison that should not match, and none does.
- Rows 19 to 40 have no `#` because the repository has no pointers `dep1ex79` to `dep1ex100`.

For experiments 19 to 40, the mapping therefore has to come from the runs themselves: steps 2
to 4.

<details>
<summary>The per-archive lines above the matrix</summary>

The output first lists the 20 pointers in the repository, then one entry per archive:

```text
  dep1ex01  (ns pequod-cljs.dep1ex01)   160896411 bytes  c6bf68bcc1f660ccbdcac8abe359fd52ee53c2e980a549c7a70933ef272dda84
           renamed: sha256 and size equal for M = [61]; size alone equal for M = [61]; as published (not renamed): none
```

For `dep1ex01`, the archive with its first line renamed to M has the sha256 and size of pointer
M only for M = 61. Unrenamed, it matches no pointer, as it should not, since the first line
differs.

</details>

<details>
<summary>The last table: the repository has no pointers for rows 19 to 40</summary>

The last table confirms that the repository has no pointers `dep1ex79` to `dep1ex100`: the
script asks GitHub for those file names at two commits and gets `404` (not found), after asking
for `dep1ex61.clj`, which exists (`200`):

```text
    M   dbcc1f1   8bd46b5
   61       200       200
   52       404       404
```

</details>

## Step 2: Run the councils under each price rule

```sh
python research/upstream/check_rules.py --experiments 1-40
```

This takes 7 to 11 minutes for all 40 experiments, depending on the computer. The default,
experiments 1 to 5, takes about 1 minute.

For each experiment it loads the public archive into demplan and runs the councils from the
initial price of 700 until every imbalance is below 3%. It does so five times, once per price
rule:

| Label in the output | Rule |
|---|---|
| `program` | the program's lagged rule, as entry 1 states it (demplan's `book_2021_rule`) |
| `book p.181 as printed` | the rule as the book prints it |
| `paper p.7 as printed` | the rule as the paper prints it |
| `book p.181 + floor 0.001`, `paper p.7 + floor 0.001` | the two printed rules with the program's floor added |

Only the price rule changes between the five runs. The script then compares each run, round by
round, with the program's output file for the same economy.

The first lines state what ran:

```text
Councils: demplan.prefabs.hahnel.CouncilModel, cold start at 700, endowment 1000, round cap 250.
Program output: year one of dep1ex(60+N).csv (rows before the first 'exponent-sum' row); worst = largest :threshold-report-* value of the row.
```

## Step 3: Read one experiment

Each experiment gets a block. Experiment 1:

```text
== Experiment 1: dep1ex01.clj.gz against dep1ex61.csv ==
  loaded in 0.8 s: 500 commodities, 30000 producing units; dep1ex61.csv: 19 year-one rows
  program (book_2021_rule)    19 rounds, diverged=False,   1.8 s; first < 5% / < 3%: 12 / 19; vs dep1ex61.csv: max |diff| 8.598e-13 pp at round 5 of 19
                             HahnelBook2021 stops at 12 (5%) and 19 (3%); same as the series: True
                             control, vs dep1ex62.csv: max |diff| 5.005e+00 pp at round 4 of 19
  book p.181 as printed       19 rounds, diverged=False,   1.4 s; first < 5% / < 3%: 11 / 19; vs dep1ex61.csv: max |diff| 4.429e+00 pp at round 7 of 19
  paper p.7 as printed        23 rounds, diverged=False,   1.8 s; first < 5% / < 3%: 14 / 23; vs dep1ex61.csv: max |diff| 2.690e+01 pp at round 2 of 19
  book p.181 + floor 0.001    19 rounds, diverged=False,   1.4 s; first < 5% / < 3%: 11 / 19; vs dep1ex61.csv: max |diff| 4.416e+00 pp at round 7 of 19
  paper p.7 + floor 0.001     23 rounds, diverged=False,   2.3 s; first < 5% / < 3%: 14 / 23; vs dep1ex61.csv: max |diff| 2.691e+01 pp at round 2 of 19
```

- Under the **program**'s rule, the largest difference from `dep1ex61.csv` is 8.6 × 10⁻¹³
  percentage points: the two trajectories are the same to twelve digits. The round counts, 12
  and 19, are those of the book's Table 9.1 and 9.2 for experiment 1.
- The **control** line runs the same rule against the next experiment's file, `dep1ex62.csv`. It
  differs by 5 percentage points. So the match with `dep1ex61.csv` is a match with this
  economy's output, not with any output.
- Under the two **printed rules**, the trajectories differ from the output by 4.4 and 26.9
  percentage points, and the book's rule reaches 5% one round early (11 instead of 12).
- Adding the **floor** to a printed rule changes the trajectory slightly and the round counts
  not at all.

<details>
<summary>How to read a rule's line, and the round-by-round table below it</summary>

Read each rule's line from left to right:

- how many rounds the run took;
- the first round in which every imbalance was below 5% (the number Table 9.1 prints) and below
  3% (Table 9.2);
- the largest difference, in percentage points, between the run's worst imbalance and the output
  file's, over all rounds.

Below that, the block prints the worst imbalance of every round for the output file and the five
runs side by side, so the comparison can be read round by round:

```text
  worst relative imbalance per round, percent
  round            dep1ex61.csv                 program                    book                   paper                 book+fl                paper+fl
      1        109.776065049251        109.776065049251        109.776065049251        109.776065049251        109.776065049251        109.776065049251
      2        48.5150104126651        48.5150104126645        48.0588119919955        75.4199795205281        48.0596511343677        75.4226699034973
      3        45.1111096219868        45.1111096219868        43.0768927217398         51.861006839892        43.0765862823871        51.8657918089829
```

Round 1 is equal in all columns: every rule starts from the same prices. From round 2 on, the
program column follows the file to the last digits, and the others do not.

</details>

## Step 4: Read the summary

After the 40 blocks come four tables with one row per experiment, then a summary over the whole
run:

```text
Summary over experiments 1-40
  comparison                                     largest max |diff|  smallest max |diff|  rounds equal first < 5% equal
  program rule vs own file                         1.902e-12 (#36)     4.050e-13 (#14)      40/40           40/40    
  book rule vs own file                            1.089e+01 (#15)     4.379e+00 (#17)      26/40            8/40    
  paper rule vs own file                           4.694e+01 (#28)     1.188e+01 (#23)       0/40            2/40    
  book+fl rule vs own file                         1.089e+01 (#15)     4.368e+00 (#17)      26/40            8/40    
  paper+fl rule vs own file                        4.694e+01 (#28)     1.187e+01 (#23)       0/40            2/40    
  program rule vs next experiment's file           2.217e+01 (#28)     1.548e+00 (#24)      23/40           30/40    
  HahnelBook2021 under the program's rule stops where its series first falls below 5% and 3%: 40/40
  Experiments where the floor of 0.001 changes the first round below 5% or 3%: book 0 of 40, paper 0 of 40, either 0 of 40
```

- **program rule vs own file**: in every experiment, the program's rule reproduces the output
  file to within 2 × 10⁻¹² percentage points. This includes experiments 19 to 40, which step 1
  could not match by hash. Entry 3 takes this to mean that experiment N is `dep1ex(60+N).csv` for
  all 40.
- **program rule vs next experiment's file**, the control: differences of 1.5 to 22 percentage
  points. Round counts often coincide (23 and 30 of 40), because they take few values. That is
  why the check compares whole trajectories and not only round counts.
- **book** and **paper**: the printed rules match the first round below 5% in 8 and 2 of the 40
  experiments (entry 1).
- The last line: adding the floor to a printed rule changes no round count in any experiment.

> [!NOTE]
> Two randomly generated economies giving the same trajectory to twelve digits is read as their
> being the same economy. That step is an inference, and entry 3 says so.

<details>
<summary>How to read the summary's columns, and the four per-experiment tables above it</summary>

Each row of the summary compares one rule with the output files over all 40 experiments:

- the largest and the smallest of the 40 per-experiment differences, with the experiment in
  brackets;
- in how many experiments the number of rounds is the same;
- in how many the first round below 5% is the same.

The first two per-experiment tables set each rule's round counts next to the output file and the
printed table. Table 9.2, first rows:

```text
First round with every relative imbalance below 3% (Table 9.2). demplan: read from each rule's series ('-': not within the cap); output: first year-one row with every threshold-report below 3, and first row whose :color is :blue
  exp   program      book     paper   book+fl  paper+fl  output   :blue  printed
    1        19        19        23        19        23      19      19       19
    2        20        19        23        19        23      20      20       19
    3        19        19        22        19        22      19      19       20
```

**output** and **:blue** are two ways of reading the same count from the program's output file;
**printed** is the book. Experiments 2 and 3 are two of the four printed cells of entry 2: the
program's rule agrees with the output, and the output differs from the print.

The third table sets each printed rule next to the same rule with the floor added. The last
column, `floor changes`, is `-` in all 40 rows: the floor changes no round count.

</details>

## What would show the entries wrong

- Entry 3 is wrong if any row of the hit matrix in step 1 has a `#` off the diagonal, or rows 1
  to 18 lack one on it. It is also wrong if, in step 4, the program's rule differs from the file
  of the same experiment by much more than 10⁻¹² percentage points for any experiment from 19 to
  40.
- The part of entry 1 this guide covers is wrong if a printed rule matches the output files as
  closely as the program's rule does, or if the floor changes a round count.

If you get either result, please [open an issue](https://github.com/enshulv/demplan/issues) with
the output attached.

**Next:** [Effort](Reproducing-Limitations-Effort).
