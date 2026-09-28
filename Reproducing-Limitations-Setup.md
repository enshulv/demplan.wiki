# Reproducing the limitations: setup

This page prepares your computer to run the checks behind
[Limitations of Existing Implementations](Limitations-of-Existing-Implementations), which lists
nine problems in the published simulations of Hahnel, Szczepanczyk and Weisdorf. Each one can be
checked by running a script from demplan's repository. The guides after this page each run one
script and explain its output line by line.

You do not need to know Clojure, the language the upstream programs are written in, or to read
their code. The scripts download upstream's own files, run upstream's own programs, and print
the numbers on both sides of each comparison.

**Before this page:** if you have never used a terminal or installed Python, read steps 1 and 2
of [Tutorial: Installing](Tutorial-Installing) first. This page assumes you can open a terminal
and that `python --version` (`python3 --version` on macOS and Linux) prints 3.11 or newer.

The steps:

- [Steps 1 to 4](#step-1-install-git), needed for every guide: install git, get demplan's
  repository, create a virtual environment, install demplan.
- [Step 5](#step-5-download-the-upstream-files-optional), optional: download all upstream files
  at once.
- [Step 6](#step-6-install-docker-only-for-the-two-docker-guides), only for the two Docker
  guides: install Docker.

## Which guide you need

| Guide | Entries | Needs, beyond this page | Run time |
|---|---|---|---|
| [The output files](Reproducing-Limitations-Output-Files) | 1, 2 | nothing | 10 s |
| [Rules and numbering](Reproducing-Limitations-Rules-And-Numbering) | 1, 3 | nothing | 2 min, then 1 to 11 min |
| [Effort](Reproducing-Limitations-Effort) | 7 | nothing | 1 to 2 min |
| [pequod-plus in Docker](Reproducing-Limitations-Pequod-Plus) | 4, 5, 6, 7 | Docker (step 6) | 4 min, plus 10 to 15 min to build the first time |
| [pequod-cljs in Docker](Reproducing-Limitations-Pequod-Cljs) | 1, 9 | Docker (step 6) with 8 GB of memory | about 20 min |
| [Repository history](Reproducing-Limitations-History) | 8, 9 | nothing | 7 to 9 min, after cloning about 1 GB |

The first guide is the quickest way to see what the checks look like: it needs no Docker, no
demplan and 10 seconds.

## What you will install and download

| What | Size | For |
|---|---|---|
| git | small | getting the scripts; the history guide also uses it |
| demplan's repository | about 15 MB | the scripts live in `research/upstream/` |
| demplan from PyPI, with numpy and SciPy | about 200 MB installed | the scripts' only Python dependencies |
| upstream files | 4.0 GB | the 40 public input archives (2.2 GB) and the output files `pequod-cljs` committed (1.8 GB) |
| Docker Desktop | about 1 GB | only for the two Docker guides; their images take another 3.3 GB |

Every script downloads the files it is missing by itself, so you can skip step 5 and let each
guide fetch what it needs. Step 5 fetches everything at once, which is convenient on a good
connection.

## Step 1: Install git

git is the program that copies a repository to your computer.

- **Windows:** download the installer from <https://git-scm.com/download/win>, run it and accept
  the default settings. Close PowerShell and open it again.
- **macOS:** run `git --version` in Terminal. If git is missing, macOS offers to install the
  command line developer tools, which include it. Click **Install**.
- **Linux:** on Ubuntu and Debian, `sudo apt install git`; on Fedora, `sudo dnf install git`.

Check it:

```sh
git --version
```

Any version works.

## Step 2: Get demplan's repository

The scripts are in the repository, not in the package you install with pip. Choose a folder for
it (your home folder is fine), then:

```sh
git clone https://github.com/enshulv/demplan.git
cd demplan
```

Every command in these guides runs from this `demplan` folder. If you close the terminal, `cd`
back into it before you continue.

## Step 3: Create a virtual environment

A virtual environment keeps the packages for these scripts apart from anything else on your
computer. [Tutorial: Installing](Tutorial-Installing), step 3, explains it in more detail.

Windows:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

macOS and Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
```

The prompt now starts with `(.venv)`. From here on, `python` means the Python of this
environment on every system. Each time you open a new terminal, run the `activate` line again.

## Step 4: Install demplan

```sh
python -m pip install demplan
```

pip installs numpy and SciPy together with demplan. Check all three:

```sh
python -c "import demplan, numpy, scipy; from importlib.metadata import version; print('demplan', version('demplan'), '| numpy', numpy.__version__, '| scipy', scipy.__version__)"
```

```text
demplan 0.1.1 | numpy 2.5.3 | scipy 1.18.1
```

Your version numbers may be newer.

## Step 5: Download the upstream files (optional)

```sh
python research/upstream/fetch.py
```

This downloads 4.0 GB. The 40 public archives `dep1ex01.clj.gz` to `dep1ex40.clj.gz` go to
`research/data/`; the files from the `pequod-cljs` repository go to `research/data/upstream/`.
The download is complete when the last line reads:

```text
112 of 112 files match the manifest (4049 MB in all)
```

Run the command again at any time; it only downloads what is missing. Keep `research/data/`: no
script downloads a file it already has, so deleting it means downloading the 4 GB again.

<details>
<summary>What each line of the download means</summary>

Each file is taken at a fixed commit and checked against the sha256 recorded for it in
`research/upstream/manifest.tsv`. A file that is downloaded prints a line like this:

```text
downloaded  pequod-cljs@71e44d3/csvgen.clj  91602 bytes  sha256 453e335898c0733e  from https://raw.githubusercontent.com/msszczep/pequod-cljs/71e44d39a36a22b1acf9355baa7e96c20ad18273/src/clj/pequod_cljs/csvgen.clj
```

`pequod-cljs@71e44d3` is the repository and the commit, the eight-character start of a commit
id. The URL shows the full commit, so the file is the one the authors committed then, whatever
has happened to the repository since. A file already on disk is hashed again and prints
`verified` instead of `downloaded`. The last line counts both.

</details>

<details>
<summary>Using files you already have: a second copy of the repository, or the dep1ex archives in another folder</summary>

If you make a second copy of the repository, point it at the files of the first with
`--cache FIRST/research/data/upstream` and `--data-dir FIRST/research/data` instead of
downloading them again.

If you already have the dep1ex archives somewhere else, point the scripts at that folder with
`--data-dir FOLDER` on every command, or set the environment variable `DEMPLAN_DATA_DIR` to it
once.

</details>

## Step 6: Install Docker (only for the two Docker guides)

Docker runs a program inside a container: a small, separate Linux system with exactly the
software versions the program was built with. The Docker guides use it to build `pequod-cljs`
and `pequod-plus` from their own build files, so you do not have to install Java or Clojure.

1. Install Docker Desktop from <https://www.docker.com/products/docker-desktop/>. On Linux, the
   Docker Engine for your distribution is enough.
2. Start Docker Desktop and wait until it reports that it is running.
3. For the pequod-cljs guide: open **Settings**, then **Resources**, and give Docker at least
   8 GB of memory. The program is given a 6 GB Java heap and used up to 4.5 GB in our runs.

Check it:

```sh
docker version
```

The output has a `Client` section and a `Server` section. If the `Server` section is missing
or an error says the command cannot connect to the Docker daemon, Docker Desktop is not running
yet.

> [!NOTE]
> The first run of each Docker guide downloads base images and libraries from Docker Hub,
> GitHub, Clojars and Maven Central. Behind a firewall that blocks any of them, the build stops
> with a download error.

## How every check is built

Every guide's output follows the same three rules: pinned inputs, two controls, and no upstream
code in demplan's repository.

<details>
<summary>The three rules, and where they show in the output</summary>

1. **Pinned inputs.** Every upstream file is fixed by commit and sha256. The first lines of a
   script's output list each file with `verified` and the start of its hash. If a file has
   changed, the script stops before it computes anything.
2. **Two controls.** Next to each comparison, a script runs one that should agree and one that
   should not. A check that could not fail proves nothing; the control that should not agree
   shows that this one can. Each guide points out which lines are the controls.
3. **Upstream code stays upstream.** `pequod-cljs` has no licence and `pequod-plus` is
   GPL-3.0, so demplan's repository stores no line of either. Where a check needs a changed
   upstream line, it stores only the line number, the sha256 of the line as committed and the
   replacement, and prints the resulting change when it runs.

</details>

## If something goes wrong

<details>
<summary><code>ModuleNotFoundError: No module named 'demplan'</code> (or <code>'numpy'</code>, <code>'scipy'</code>)</summary>

The virtual environment is not active. Run the `activate` line from step 3 and try again.

</details>

<details>
<summary>A line starting with <code>FAILED</code> during a download, ending in <code>delete the file to download it again</code></summary>

The file on disk differs from the one recorded in the manifest, usually because a download was
interrupted. Delete the file named in the message and run the command again. If a fresh download
fails the same way, the file on the server has changed; please
[open an issue](https://github.com/enshulv/demplan/issues).

</details>

<details>
<summary>The download is slow or breaks off</summary>

Run the same command again; files already complete are kept.

</details>

**Next:** [The output files](Reproducing-Limitations-Output-Files).
