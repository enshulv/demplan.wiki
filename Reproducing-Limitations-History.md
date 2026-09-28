# Reproducing the limitations: repository history

This guide reproduces entries
[8](Limitations-of-Existing-Implementations#8-pequod-plus-the-run-log-does-not-cover-the-published-data)
and [9](Limitations-of-Existing-Implementations#9-no-timing-is-recorded-for-the-runs-behind-the-book).
Both are statements about what the two upstream repositories contain: the author's run log in
`pequod-plus`, and the absence of any timing record in `pequod-cljs`. The script clones both
repositories and prints, for each statement, the git command that bears on it and that command's
raw output. It draws no conclusion itself.

**Before this guide:** [Setup](Reproducing-Limitations-Setup), steps 1 to 4. The script needs
git and about 1 GB of disk for the clones.

You type one command (step 1). Its output is a series of sections; these are the ones to read:

| Output section | Entry | What to check |
|---|---|---|
| `[run log: round-count tables]` | 8 | every row names a `ppex` experiment |
| `[run log: timed runs]` | 8 | every comparison ends in `equal=True` |
| `[run log: dep1ex data]` | 8 | `occurrences of 'dep1ex': 0` |
| `[timed code: ...]`, three sections | 8 | `setup` never reads the experiment argument; `ppex004.clj` is not in the history |
| `[run log: council counts]` | 8 | the two quoted lines of the log |
| `[pequod-cljs: the timing script]` | 9 | the authors' script runs every experiment under `time` |
| `[pequod-cljs: timing figures in the history]` | 9 | the control is found; the timing patterns find nothing |
| `[both repositories: timing figures in the commit messages]` | 9 | `lines matching a timing pattern: 0` |

## Step 1: Run the script

```sh
python research/upstream/check_history.py
```

The first run clones both repositories with every branch and tag. After cloning, the script
takes about 7 to 9 minutes, most of it spent reading every version of every file of
`pequod-cljs`.

<details>
<summary>Where the clones go, and how later runs update them</summary>

The clones leave out the large files kept in Git LFS, which are not needed. They go to
`research/data/upstream/clones/`. Later runs update the clones with `git fetch` first;
`--no-fetch` skips that and checks the clones as they are.

</details>

## Step 2: How the output is laid out

Each section starts with a line of `=`, a label in brackets, and the sentence of the limitations
page it checks, after `Wiki:`:

```text
====================================================================================================
[run log: timed runs]
Wiki: "The eleven timed runs, 2026-01-24 to 2026-03-15, are `ppex` experiments; their wall-clock times are 159 min 56 s to 253 min 11 s (the `real` lines 81, 115, 138, 157, 178, 199, 219, 238, 257, 276 and 291)."
----------------------------------------------------------------------------------------------------
```

Below that come the commands, each on a line starting with `$` and naming the repository it ran
in, then the output. Where a figure on the page can be compared mechanically, the script prints
both sides and whether they are `equal`. So each section can be read on its own: the claim, the
command, and what the command returned.

<details>
<summary>The first two sections: the state of each repository when you ran the script</summary>

The first two sections record the state of each repository when you ran the script: its branches
and their latest commits, and whether each commit the page cites is still on a branch. Line
numbers on the limitations page refer to those commits, so they stay valid when the repositories
move on.

</details>

## Step 3: Entry 8, the run log

The author of `pequod-plus` keeps a log in `docs/notes.txt`. Five sections check what the page
says about it.

**`[run log: round-count tables]`** prints the tables of round counts in the log. Every row names
a `ppex` experiment with 300 or 3000 worker councils.

**`[run log: timed runs]`** finds every line of the log that starts with `real` and compares
them with the page:

```text
  number of ^real lines: wiki=11  found=11  equal=True
  line numbers: wiki=[81, 115, 138, 157, 178, 199, 219, 238, 257, 276, 291]  found=[81, 115, 138, 157, 178, 199, 219, 238, 257, 276, 291]  equal=True
  shortest (min, s), rounded to the second: wiki=(159, 56)  found=(159, 56)  equal=True
  longest (min, s), rounded to the second: wiki=(253, 11)  found=(253, 11)  equal=True
  commands naming a ppex experiment: 11 of 11
```

<details>
<summary>What a <code>real</code> line is, and what the section prints before the comparison</summary>

A line starting with `real` is the wall-clock time printed by the `time` command. The section
prints each one with the date heading and the command above it, and ends with the comparison
shown above.

</details>

**`[run log: dep1ex data]`** searches the log for the name of the published data:

```text
  occurrences of 'dep1ex': 0
```

It also lists every `lein run` command in the log, so you can see that each names a `ppex`
experiment.

**`[timed code: the experiment argument of setup]`**, **`[timed code: unchanged between
commits]`** and **`[timed code: the namespace ppex004]`** check the code at `10da5d2`, the commit
closest to the timed runs. The first counts where the experiment argument is used:

```text
  setup spans lines 80-100; the symbol 'experiment' appears 1 time(s) on line 80 and 0 time(s) on lines 81-100
```

It appears once, where it is declared, and is never read: whatever experiment the command names,
`setup` loads `ppex004`. The third shows that the file the code loads is not in the repository:

```text
$ git log --all --oneline -- src/clj/pequod_plus/ppex004.clj   [in pequod-plus]
  (no output)
```

<details>
<summary>The rest of the three sections: the start of <code>csvgen.clj</code>, the blob ids, the ClojureScript files</summary>

The first section also prints the start of `csvgen.clj` and its `setup` function.

The second shows that `csvgen.clj` has the same git blob id at `04b6caf` and `10da5d2`, so the
file did not change in between.

In the third, the only files named `ppex` in the whole history are the ClojureScript files
`src/cljs/pequod_plus/ppex001.cljs` to `ppex005.cljs`, which the section lists. The
[pequod-plus guide](Reproducing-Limitations-Pequod-Plus), step 8, shows the consequence at run
time: at `10da5d2`, `csvgen` cannot be loaded.

</details>

**`[run log: council counts]`** prints the two lines of the log the page quotes, lines 74 and 86,
and checks that each contains the quoted words. It also lists every other line of the log that
mentions a number of councils.

## Step 4: Entry 9, no timing records

**`[pequod-cljs: the timing script]`** prints the script `bin/bigger_csv.sh`, which runs each
experiment under `time`:

```text
  50 of 52 lines contain the word 'time'
```

The output of those `time` commands would have to be somewhere in the repository for the cost of
the runs to be known. The next section looks for it.

**`[pequod-cljs: timing figures in the history]`** reads every version of every file ever
committed to `pequod-cljs`, on every branch, and searches each line for the forms a timing takes.
It states the patterns it uses, then reports:

```text
  blobs: 734, 2,366,462,591 bytes; text blobs searched: 734; binary blobs skipped: 0
  blobs a tree names but the clone lacks, and so not searched: 0
  control: 253 distinct (path, line) match \btime lein run\b, in bin/big_csv.sh (49), bin/big_csv_toothaches.sh (50), bin/big_gen.sh (50), bin/bigger_csv.sh (50), bin/bigger_gen.sh (50), bin/scr.py (1), bin/scr3.py (2), src/clj/pequod_cljs/csvgen.clj (1)
  distinct (path, line) matching a 'real' line of time(1) output: 0
  distinct (path, line) matching the word 'real': 1
  distinct (path, line) matching a duration like 12m3.4s: 0
  distinct (path, line) matching a number and a time unit: 0
  distinct (path, line) matching the word minutes, hours or seconds: 0
  distinct (path, line) matching elapsed (as in Clojure's time macro): 0
```

The **control** line shows the search works: the phrase `time lein run`, which is known to be in
the repository, is found 253 times. The timing patterns find nothing, except the word "real"
once.

<details>
<summary>The patterns, the completeness lines, and the one match of "real"</summary>

The forms searched for are a `real` line, a duration such as `12m3.4s`, a number with a unit of
time, the words minutes, hours or seconds, and `elapsed`.

The first two lines of the report show the search was complete: all 734 file versions were read
and none was missing from the clone.

The script prints the one match of "real" in full: a sentence in `docs/pequod2-README.md` about
planning "in a real economy".

</details>

**`[both repositories: timing figures in the commit messages]`** searches the message of every
commit in both repositories the same way. Its control is that every commit the page cites is
among those searched:

```text
  commit messages searched: 273
  control: cited commits among them: 3 of 3 (71e44d3, df6dc57, 0d24482)
  lines matching a timing pattern: 0
```

In `pequod-plus` the only match is the word "real" in "First real commit."

The time the program takes on the book's data can still be measured by running it; the
[pequod-cljs guide](Reproducing-Limitations-Pequod-Cljs) does that.

## What would show the entries wrong

- Entry 8: any `equal=False` in step 3, an occurrence of `dep1ex` in the log, a `lein run`
  command that does not name a `ppex` experiment, or a commit that adds
  `src/clj/pequod_plus/ppex004.clj`.
- Entry 9: any match of the duration, time-unit or `real`-line patterns in step 4, or a control
  that fails (the phrase `time lein run` not found, or a cited commit missing from the search).

Repositories change. If the authors have since added timings or the missing file, the first two
sections show the new commits, and the searches find what was added. Please
[open an issue](https://github.com/enshulv/demplan/issues) so the page can be updated.

This is the last guide. Back to
[Limitations of Existing Implementations](Limitations-of-Existing-Implementations).
