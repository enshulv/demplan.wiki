# Reproducing the limitations: effort

This guide reproduces the `pequod-cljs` half of entry
[7](Limitations-of-Existing-Implementations#7-pequod-cljs-and-pequod-plus-the-effort-of-councils-with-8-or-10-inputs-has-two-terms-of-the-wrong-sign):
the effort the program recorded for worker councils with 8 inputs is far below the councils'
optimum, while their output is right. It uses the program's committed output and the public
input data, and needs no Docker and no demplan.

**Before this guide:** [Setup](Reproducing-Limitations-Setup), steps 1 to 4.

## Background

Each worker council chooses how much to produce, which inputs to use and how hard to work (its
effort), so as to maximise its well-being at the current prices. `pequod-cljs` solves this with
one closed-form formula per number of inputs, `solution-1` to `solution-8` in `csvgen.clj`. Every
row of the program's output file records, for every worker council, the output and the effort of
its proposal in that round, in columns named `wc_<id>_output` and `wc_<id>_effort`.

The script takes one round and reads each council's parameters from the public input archive of
the same economy. It finds the council's optimum at that round's prices with a numerical
maximiser that uses no code of the program. Then it compares the recorded values with the
optimum, grouped by the number of inputs N.

<details>
<summary>Which prices the proposals are made at, and the control that uses the other prices</summary>

The proposals of a round are made at the prices held **before** that round's price update,
which are the prices recorded in the previous row (700 for round 1). The script uses those, and
uses the prices after the update as a control (step 4).

</details>

## Step 1: Run the script

```sh
python research/upstream/check_effort.py
```

It checks the last round of year one of experiment 1 and takes one to two minutes; it solves
30,000 council problems. `--experiments 1-5` checks more experiments and `--round 3` another
round.

## Step 2: Read the header

The header prints lines of the pinned `csvgen.clj`. These lines are not reproduced here, because
`pequod-cljs` has no licence; read them in your own output. Two lines of that part matter:

```text
  functions other than solution-1 .. solution-8 among them: get-csv-header, print-csv
  let bindings of solution-8 in order (a binding sees only those above it): output line 613, x1 line 614, x2 line 615, x3 line 616, x4 line 617, x5 line 618, x6 line 619, x7 line 620, x8 line 621, effort line 622
```

- The first line says that, apart from the formulas themselves, the word `effort` appears only
  where the output file is written. The supply lines printed above it sum the councils'
  `:output`, not their effort. So a wrong effort does not reach supply, demand, prices or the
  book's tables.
- The second says that in `solution-8` the effort is computed last, after the output and all
  eight inputs, so those cannot depend on it either.

<details>
<summary>What else the header prints</summary>

The script prints, from the pinned `csvgen.clj`:

- the lines that show at which prices the proposals are made (lines 884 to 889);
- where supply is summed from the councils' output;
- where the output file is written.

Then it lists every line of `csvgen.clj` that contains the word `effort`, with the function each
is in.

</details>

## Step 3: Read the main table

```text
== Experiment 1: dep1ex01.clj.gz, 30000 worker councils; dep1ex61.csv, year one, round 19 of 19 (line 20) ==
Proposals of this round made at the price columns of round 18 (line 19).

Recorded against the optimum at the prices the proposals were made at (match: output and effort within 1e-08 relative):
   N councils  match   max |z_rec/z_opt - 1|   e_rec/e_opt - 1: min     median        max  max |effort cond.|  max |e_rec/e_opt - flipped|
   3     1872   1872               1.299e-14             -3.730e-14  2.220e-16  4.885e-14           1.421e-13                    9.921e-01
   4     5717   5717               1.277e-14             -4.330e-15 -1.110e-16  4.441e-15           1.688e-14                    9.905e-01
   5     7492   7492               1.421e-14             -4.596e-14  4.441e-16  4.907e-14           1.847e-13                    9.894e-01
   6     7492   7492               1.465e-14             -4.552e-15  0.000e+00  4.663e-15           2.309e-14                    9.896e-01
   7     5570   5570               7.883e-15             -6.983e-14  2.220e-16  5.174e-14           2.500e-13                    9.890e-01
   8     1857      0               7.772e-15             -9.868e-01 -9.595e-01 -9.233e-01           1.565e+01                    3.469e-16
```

One row per number of inputs N. Read the rows:

- **N = 3 to 7**: all councils match, to about 10⁻¹⁴. The maximiser and the program solve the
  same problem, and the prices are the right ones.
- **N = 8**: the output is still right (7.8 × 10⁻¹⁵), but no council matches, because the effort
  is 92.3% to 98.7% below the optimum. The recorded output and effort also fail the optimality
  condition, which needs no maximiser at all.
- **The last column** is the explanation. For N = 8, the recorded effort equals the sign-flipped
  formula to 3.5 × 10⁻¹⁶. For N = 3 to 7 the same comparison is off by about 99%, as it should be:
  those formulas have the correct signs.

<details>
<summary>What each column means</summary>

| Column | Meaning |
|---|---|
| `councils`, `match` | how many councils have N inputs, and for how many the recorded output and effort both equal the optimum to 10⁻⁸ |
| `max \|z_rec/z_opt - 1\|` | the largest relative error of the recorded output |
| `e_rec/e_opt - 1` | the smallest, median and largest relative error of the recorded effort |
| `max \|effort cond.\|` | how far the recorded output and effort are from the condition the optimum must satisfy, $`\lambda \cdot c \cdot z = s \cdot k \cdot e^{k}`$; this uses only the recorded numbers |
| `max \|e_rec/e_opt - flipped\|` | how far the recorded effort is from the effort the formula would give with the two terms of entry 7 sign-flipped |

</details>

<details>
<summary>Checking a few councils by eye</summary>

The next table lists the first three councils of each N, with the recorded and optimal values
side by side:

```text
  wc_15           8      0.810342000108978     0.8103420001089795    0.10457749199258136     2.1990210389089078
```

Council 15 has 8 inputs. Its recorded output, 0.8103, is the optimum. Its recorded effort, 0.105,
is about a twentieth of the optimal 2.199.

</details>

## Step 4: Read the control

The control solves the same councils at the prices after the round's update, which the
proposals were not made at:

```text
Control: the same councils against the optimum at the price columns of round 19 itself (the prices after its update), which the proposals were not made at:
   N councils  match   max |z_rec/z_opt - 1|   e_rec/e_opt - 1: min     median        max  max |effort cond.|  max |e_rec/e_opt - flipped|
   3     1872      0               1.545e-03              5.975e-05  3.545e-04  1.019e-03           2.118e-03                    9.931e-01
```

No council matches for any N, with errors around 10⁻³. So the agreement in step 3 depends on
using the right prices; the comparison is sensitive enough to tell two neighbouring rounds apart.

## What would show the entry wrong

- The row for N = 8 in step 3 shows `match` 1857, or its effort error near 0.
- The last column for N = 8 is not near 0, which would mean the error has some other cause.
- The first line of step 2 names a function other than `get-csv-header` and `print-csv`, which
  would mean the effort reaches something else in the program.

If you see one of these, please [open an issue](https://github.com/enshulv/demplan/issues) with
the output attached.

`pequod-plus` has the same error for 8 and 10 inputs; the
[pequod-plus guide](Reproducing-Limitations-Pequod-Plus), step 7, shows it by calling the
program's functions.

**Next:** [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus).
