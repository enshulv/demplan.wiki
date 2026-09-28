# Reproducing the limitations: pequod-cljs in Docker

This guide runs `pequod-cljs`, the program behind the book's tables, on the book's experiment 1.
It reproduces two things:

- the part of entry
  [1](Limitations-of-Existing-Implementations#1-no-published-text-states-the-price-update-rule-the-published-runs-used)
  that concerns the program itself: run unchanged, it prints exactly the output its authors
  committed; run with either printed rule, it does not;
- the timing figures of entry
  [9](Limitations-of-Existing-Implementations#9-no-timing-is-recorded-for-the-runs-behind-the-book).

**Before this guide:** [Setup](Reproducing-Limitations-Setup), steps 1 to 4 and step 6, with at
least 8 GB of memory for Docker. The [output files guide](Reproducing-Limitations-Output-Files)
explains the output file this run is compared with.

You type one command (step 1), then read its output:

| Step | What you check | Entry |
|---|---|---|
| [1](#step-1-run-the-script) | Run the script, about 20 minutes | 1, 9 |
| [2](#step-2-read-the-preparation) | The code and the input are the ones the authors used | 1 |
| [3](#step-3-watch-the-runs) | Each run starts and prints its rounds | 1, 9 |
| [4](#step-4-the-unchanged-program-against-the-committed-output-entry-1) | The unchanged program reproduces the committed output byte for byte | 1 |
| [5](#step-5-the-printed-rules-run-in-the-program-the-control) | With either printed rule, the steps differ from round 1 | 1 |
| [6](#step-6-time-and-memory-entry-9) | How long a round takes and how much memory it needs | 9 |

## What the script does

1. It builds `pequod-cljs` at commit `71e44d3` in a Docker image with the Java and Leiningen
   versions of that time (OpenJDK 11.0.16, Leiningen 2.9.8).
2. It takes the public archive `dep1ex01.clj.gz`, renames its first line to `dep1ex61` and checks
   that the result is byte for byte the input file the repository recorded (the check of the
   [rules and numbering guide](Reproducing-Limitations-Rules-And-Numbering), for this one file).
3. It runs the program as the authors' script `bin/bigger_csv.sh` does,
   `lein run -m pequod-cljs.csvgen ex61`, three times:
   - unchanged, for 12 rounds;
   - with the price step replaced by the book's rule, for 3 rounds;
   - with the price step replaced by the paper's rule, for 3 rounds.
4. It compares each run, column by column, with the output file the authors committed,
   `dep1ex61.csv`, and prints the time and memory of each run.

<details>
<summary>Two details of the setup: stubbed data files, and why only year one is run</summary>

Both are printed in the output.

- The tree at `71e44d3` does not contain the other experiments' data files that `csvgen.clj`
  names at its top. Each missing one is replaced by an empty stub, so that the program loads;
  `csvgen.clj` itself is not changed for the first run, and its git blob id is printed to show it.
- Only year one is run. Before year two the program changes the councils' exponents at random,
  without a seed, so year two cannot be reproduced exactly.

</details>

## Step 1: Run the script

Make sure Docker Desktop is running, then:

```sh
python research/upstream/docker/pequod-cljs/run.py
```

It takes about 20 minutes: each round of the program takes about a minute. The first time, the
image is built first. The results are printed at the end.

## Step 2: Read the preparation

The output first shows that the code and the input are the ones behind the committed output.

```text
== pequod-cljs csvgen.clj, book experiment 1 = dep1ex61, price rules: program, book-p181, paper-p7 ==
```

```text
checked out: 71e44d39a36a22b1acf9355baa7e96c20ad18273
csvgen.clj at 71e44d39a36a22b1acf9355baa7e96c20ad18273: git blob 20b68e5c387f7de15564a1a19e82d003a4dce3c9
csvgen.clj at df6dc57743d2ebb4eb2f9e255472cc87e1f22a23: git blob 20b68e5c387f7de15564a1a19e82d003a4dce3c9
```

The program is `csvgen.clj` at `71e44d3`, and it is the same file (same blob id) as at `df6dc57`,
the commit that added the output files. The output was produced by this code.

```text
== Line edits ==
book-p181: rule-book-p181.json: src/clj/pequod_cljs/csvgen.clj at 71e44d3, line 719: sha256 as recorded, edited
paper-p7: rule-paper-p7.json: src/clj/pequod_cljs/csvgen.clj at 71e44d3, lines 718, 719: sha256 as recorded, edited
```

For the two changed runs, the script replaces one or two lines, after checking that each line is
exactly the one recorded.

<details>
<summary>Where to see the edit, and why it is not quoted here</summary>

When each changed run starts, it prints the change as a diff against the commit. The diff is not
reproduced here, because `pequod-cljs` has no licence; read it in your own output to see that
only the price step changes.

</details>

```text
dep1ex61.clj:            sha256 49eeb787cf57dcb6b5634f55a4ae72340be8e905bdf2ef4577ec4879c01c7e0d size 160896411
LFS pointer:                sha256 49eeb787cf57dcb6b5634f55a4ae72340be8e905bdf2ef4577ec4879c01c7e0d size 160896411
match: True
```

The input is the file the program read when the authors ran it.

## Step 3: Watch the runs

Each run prints its settings and then one line per round:

```text
== Run: program ==
```

```text
  | stubbed 100 of 101 required namespaces; pequod-cljs.dep1ex61 is the input
  | csvgen.clj: git blob 20b68e5c387f7de15564a1a19e82d003a4dce3c9; changes against 71e44d3:
  | java: openjdk version "11.0.16" 2022-07-19; lein: Leiningen 2.9.8 on Java 11.0.16 OpenJDK 64-Bit Server VM; JVM_OPTS=-Xmx6g -Xlog:gc:file=/logs/gc.log
  | starting: lein run -m pequod-cljs.csvgen ex61
round 1: 89.0 s after lein started
round 2: 148.2 s after lein started
```

For the unchanged run, nothing is listed after `changes against 71e44d3:`, and the blob id is
the committed one.

## Step 4: The unchanged program against the committed output (entry 1)

```text
== Run program against the committed output, rounds 1-12 ==
lines byte for byte identical (header, round 1, ...): [True, True, True, True, True, True, True, True, True, True, True, True, True]
         columns   cells   equal  max abs diff  at (round, column)  max rel diff  at (round, column)
          prices    6000    6000     0.000e+00                   -     0.000e+00                   -
      new-deltas    6000    6000     0.000e+00                   -     0.000e+00                   -
          pdlist    6000    6000     0.000e+00                   -     0.000e+00                   -
          supply    6000    6000     0.000e+00                   -     0.000e+00                   -
          demand    6000    6000     0.000e+00                   -     0.000e+00                   -
         surplus    6000    6000     0.000e+00                   -     0.000e+00                   -
threshold-report    6000    6000     0.000e+00                   -     0.000e+00                   -
       wc output  360000  360000     0.000e+00                   -     0.000e+00                   -
       wc effort  360000  360000     0.000e+00                   -     0.000e+00                   -
```

The header and all 12 rounds are identical, byte for byte, to the committed file. The run
reproduces the authors' output exactly.

<details>
<summary>What the identical cells cover, and why the effort matches although entry 7 says it is wrong</summary>

The identical cells are every price, step, supply and demand of the 500 commodities and the
output and effort of all 30,000 worker councils.

The effort column matches too; entry 7 is about the formula, which this run shares with the
committed output.

</details>

The next table recomputes each rule's step from the run's own supply and demand, as in the
[output files guide](Reproducing-Limitations-Output-Files), step 3:

```text
round  program rule  book p.181  paper p.7  price update
    1     5.826e-16   9.927e-01  9.927e-01     0.000e+00
    2     1.016e-15   6.175e+01  5.128e+01     0.000e+00
    3     7.015e-16   5.773e+01  5.128e+01     0.000e+00
```

The program's rule gives the step to 10⁻¹⁵ in every round; the printed rules do not.

## Step 5: The printed rules, run in the program (the control)

The two changed runs are the control that should not agree. Against the committed output:

```text
== Run book-p181 against the committed output, rounds 1-3 ==
lines byte for byte identical (header, round 1, ...): [True, False, False, False]
         columns  cells  equal  max abs diff                          at (round, column)  max rel diff                          at (round, column)
          prices   1500    426     4.514e+01             2, :intermediate-good-prices-93     6.836e-02                        3, :nature-prices-36
      new-deltas   1500    426     6.588e-02        2, :new-deltas-intermediate-goods-23     9.927e-01        1, :new-deltas-intermediate-goods-24
```

Only the header is the same; the steps differ from round 1 on.

Recomputing the steps of this run shows that the edit did what it was meant to do: the book's
rule now gives them to 10⁻¹⁵, and the program's rule no longer does:

```text
run book-p181: largest relative error of each rule's step against the recorded new-deltas,
with v = threshold-report / 100 and, for the program rule, the previous row's pdlist
(0.25 before round 1); last column: recorded price against p_(k-1)(1 -/+ w_k)
round  program rule  book p.181  paper p.7  price update
    1     1.356e+02   7.847e-16  6.412e-01     0.000e+00
    2     1.159e+02   1.263e-15  3.727e-01     0.000e+00
    3     1.105e+01   8.709e-16  3.214e-01     0.000e+00
```

The run with the paper's rule shows the same pattern with the paper column at 10⁻¹⁵.

The last tables set the changed runs against the unchanged one, round by round:

```text
== Run book-p181 against run program, per round ==
round  commodities with a different step (of 500)  max |step difference|  worst imbalance %, program  worst imbalance %, book-p181
    1                                          74              1.769e-02                  109.776065                    109.776065
    2                                         500              6.588e-02                   48.515010                     48.058812
    3                                         500              5.895e-02                   45.111110                     43.076893
```

In round 1, 74 of the 500 commodities already get a different step; from round 2 on, all 500.

<details>
<summary>The same rules in demplan give the same worst imbalances</summary>

The worst imbalance after round 2 is 48.515010% with the program's rule, 48.058812% with the
book's and 75.419980% with the paper's. These are the same numbers as the demplan runs in the
[rules and numbering guide](Reproducing-Limitations-Rules-And-Numbering), step 3, where round 2
reads 48.515010..., 48.058811... and 75.419979...: the program and demplan agree on each rule.

</details>

## Step 6: Time and memory (entry 9)

```text
== Time and memory ==
      run  s to round 1 (load + round 1)                 s per later round  min for 19 rounds (extrapolated)  peak container memory GiB  heap MB before/after GC/size  s in container
  program                             89  59 59 60 65 60 59 64 66 63 72 84                                21                       4.23                3649/3477/3834             807
book-p181                             98                             62 58                                20                       2.26                1701/1259/1931             239
 paper-p7                             98                             70 60                                21                       2.13                1597/1046/1794             235
```

Year one of experiment 1 takes 19 rounds, which comes to about 20 minutes.

- Loading the 160 MB input and computing round 1 took 89 to 98 seconds.
- Each later round took 58 to 84 seconds.
- The unchanged run used up to 4.2 GB of memory.

> [!NOTE]
> These numbers depend on the computer and on what else it is doing. The limitations page gives
> the range over several runs; your run adds a measurement of your own. The repository records
> none for the runs the book reports, which the [history guide](Reproducing-Limitations-History)
> checks.

## What would show the entries wrong

- Entry 1: the unchanged run differs from the committed output in any cell, or a changed run
  matches it.
- The changed runs must also show their own rule at 10⁻¹⁵ (step 5). If they did not, the edit
  would not have changed what it was meant to change, and the control would prove nothing.

If you see either, please [open an issue](https://github.com/enshulv/demplan/issues) with the
output attached.

## If something goes wrong

<details>
<summary>A run stops early and Docker has less than 8 GB of memory</summary>

The program is started with a 6 GB Java heap (`-Xmx6g`). Give Docker at least 8 GB (setup,
step 6), or pass a smaller heap with `--heap 4g`. The unchanged run used a heap of up to 3.8 GB
in the run shown above.

</details>

<details>
<summary>A run stops after 20 minutes</summary>

Each run is stopped after `--timeout-minutes` (default 20). On a slow computer, pass a larger
value, for example `--timeout-minutes 40`.

</details>

<details>
<summary><code>set: pipefail: invalid option name</code>, and each run stops after one second with <code>0 rounds</code></summary>

The script files in your copy have Windows line endings, which the Linux container cannot run.
A fresh `git clone` (setup, step 2) gives them the right line endings; if your copy was made
another way, or converted by an editor, clone the repository again.

</details>

**Next:** [Repository history](Reproducing-Limitations-History).
