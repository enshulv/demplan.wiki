# Tutorial: Updating and troubleshooting

This page is for three situations after [Installing](Tutorial-Installing): you want a newer version
of demplan, an installation step failed, or you want to build demplan from its source code. If none
of them applies, go on to [First run](Tutorial-First-Run).

**Before this page:** [Tutorial: Installing](Tutorial-Installing).

## What you will learn

- Update demplan, or install one exact version to rerun an old study.
- Recognise the four most likely installation errors by their messages, and fix each one.
- Build demplan from its source code with the Rust compiler.

The sections of this page:

| Section | When you need it |
|---|---|
| [Updating demplan](#updating-demplan) | A new version is out, or you rerun an old study |
| [The four most likely errors](#the-four-most-likely-errors) | A step of [Installing](Tutorial-Installing) printed an error |
| [Building from source](#building-from-source) | You want to change demplan's own code |

Every command here runs in a terminal in the `my-research` folder, with the environment active, as
in [Each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back), unless the step says
otherwise.

## Updating demplan

Start in `my-research` with the environment active, and run:

```sh
python -m pip install --upgrade demplan
```

`--upgrade` tells pip to replace the installed demplan with the newest version on PyPI. Without it,
pip sees that demplan is already installed and does nothing. The output looks like [step 4](Tutorial-Installing-Demplan#step-4-install-demplan) and ends
with a `Successfully installed` line that names the new version.

Your scripts and your data are not touched.

A new version can change results, so note which version produced the numbers you report.
`demplan.core_version()` prints it, and the run configuration document of
[The run configuration](Tutorial-The-Run-Configuration) records it.

To install one exact version, for example to rerun an old study, name it:

```sh
python -m pip install demplan==0.1.1
```

`==0.1.1` after the name asks for exactly that version; pip replaces whatever version is installed.

## The four most likely errors

### 1. `python` is not found, or the Microsoft Store opens

On Windows, typing `python` before Python is installed, or when the installer did not add it to
PATH, prints:

```text
Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings > Apps > Advanced app settings > App execution aliases.
```

Windows has a shortcut named `python` that points to the Microsoft Store until a real Python is
installed. To fix it:

1. Run the python.org installer again and make sure **Add python.exe to PATH** is ticked.
2. Close and reopen PowerShell.

The message is printed by that shortcut, not by Python. Its first part, `Python was not found`, is
what matters: the terminal did not find a real Python in any folder on its [PATH](Glossary#path),
the list of folders where it looks for programs.

On macOS and Linux, a message such as `command not found: python` before
[step 3](Tutorial-Installing#step-3-make-your-work-folder-and-a-virtual-environment) means you
should type `python3`. After you activate the environment in step 3, `python` works.

### 2. Windows refuses to activate the environment

Activating prints a red message that contains
`Activate.ps1 cannot be loaded because running scripts is disabled on this system`. This is the
normal first answer on a Windows computer where nobody has changed the setting.

PowerShell blocks script files until you allow them for your user account. To allow them:

1. Run this once, and answer `Y` if it asks for confirmation:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

2. Run `.venv\Scripts\Activate.ps1` again.

| Part | Meaning |
|---|---|
| `Set-ExecutionPolicy` | The PowerShell command that sets which script files may run |
| `-ExecutionPolicy RemoteSigned` | The setting: see the paragraph below |
| `-Scope CurrentUser` | Only for your user account, so it needs no administrator rights |

This setting allows scripts you created on your own computer, such as the activation script, and
keeps blocking unsigned scripts downloaded from the internet.

When it worked, the second command prints nothing and the prompt starts with `(.venv)`.

### 3. pip compiles demplan, slowly or with a linker error

On a system outside the list in [What you will install](Tutorial-Installing#what-you-will-install), there is no ready-built package, so pip
downloads demplan's source code and compiles it. Examples are Windows on ARM and a Linux
distribution built on musl (Alpine).

The whole build takes several minutes, and `still running...` is normal. If the Rust compiler is
not installed, maturin, the build tool, first downloads a temporary copy of it by itself.

The build needs one thing pip cannot fetch: the system linker. If it is missing, the output ends
with an error that mentions ``linker `link.exe` not found`` on Windows or ``linker `cc` not found``
elsewhere. Then:

1. Install the linker as described in [The linker is missing](#the-linker-is-missing).
2. Run `python -m pip install demplan` again.

A linker is the program that, at the end of a build, joins the compiled pieces into one file. It
comes with the operating system's developer tools, which is why pip cannot install it.

Either way, you may open an [issue](https://github.com/enshulv/demplan/issues) naming your system,
so that a ready-built package for it can be added.

<details>
<summary>What a successful build prints, and the cache it leaves</summary>

A successful build looks like this (lines left out are marked `...`):

```text
Collecting demplan
  Downloading demplan-0.1.1.tar.gz (169 kB)
  Installing build dependencies: started
  Installing build dependencies: finished with status 'done'
  Getting requirements to build wheel: started
  Getting requirements to build wheel: finished with status 'done'
  Installing backend dependencies: started
  Installing backend dependencies: finished with status 'done'
  Preparing metadata (pyproject.toml): started
  Preparing metadata (pyproject.toml): still running...
  Preparing metadata (pyproject.toml): finished with status 'done'
...
Building wheels for collected packages: demplan
  Building wheel for demplan (pyproject.toml): started
  Building wheel for demplan (pyproject.toml): finished with status 'done'
...
Successfully built demplan
Installing collected packages: numpy, scipy, demplan

Successfully installed demplan-0.1.1 numpy-2.5.3 scipy-1.18.1
```

How to read it:

- `demplan-0.1.1.tar.gz` instead of a `.whl` file: pip downloaded the source code, not a
  ready-built package.
- The `Installing build dependencies`, `Getting requirements` and `Installing backend dependencies`
  lines: pip fetches the tools the build needs, maturin among them.
- `Building wheel for demplan ... finished with status 'done'` and `Successfully built demplan`: the
  compiled package is ready. This is the slow part.
- The last line is the same as in [step 4](Tutorial-Installing-Demplan#step-4-install-demplan).

The downloaded compiler stays in a cache folder of several hundred megabytes (`puccinialin` in
your user's application-data folder); you may delete it after the installation.

</details>

### 4. No version of demplan is found

```text
ERROR: Ignored the following versions that require a different python version: 0.1.1 Requires-Python >=3.10
ERROR: Could not find a version that satisfies the requirement demplan (from versions: none)
ERROR: No matching distribution found for demplan
```

Your Python is older than 3.10. Check with `python --version` inside the environment. To fix it:

1. Install a newer Python as in [step 2](Tutorial-Installing#step-2-install-python).
2. Delete the `.venv` folder in `my-research`.
3. Repeat [steps 3](Tutorial-Installing#step-3-make-your-work-folder-and-a-virtual-environment) and
   [4](Tutorial-Installing-Demplan#step-4-install-demplan).

The three lines of the message:

| Line | Meaning |
|---|---|
| `Ignored the following versions ...: 0.1.1 Requires-Python >=3.10` | pip found demplan 0.1.1 but skipped it: it needs Python 3.10 or newer |
| `Could not find a version that satisfies the requirement demplan (from versions: none)` | After skipping it, no version was left that your Python can use |
| `No matching distribution found for demplan` | So nothing was installed |

The environment has to be made again because a virtual environment keeps the Python it was created
with. Making it with the new Python gives it the new version.

If you meet an error that is not on this list, open an
[issue](https://github.com/enshulv/demplan/issues) and paste the whole output of the command that
failed, together with your operating system and the output of `python --version`.

## Building from source

You need this only if you want to change demplan's own code. On a system with no ready-built
package, `pip install demplan` compiles it for you (error 3).

Building from source compiles the library's core, which is written in Rust, so you first install
the Rust compiler.

<details>
<summary>What the Rust installer puts on your computer</summary>

Rust comes with an installer called rustup. It installs `rustc`, the compiler, which turns Rust
source code into a program, and `cargo`, its build tool. At the end of a build, a system program
called the linker joins the compiled pieces into one file; Windows and macOS need an extra download
for it.

</details>

### Install Rust

#### Windows

Rust on Windows needs Microsoft's C++ build tools, which contain the linker the compiler uses.

1. Go to <https://rustup.rs> and download `rustup-init.exe` (the 64-bit version).
2. Run it. A console window opens. If the C++ build tools are missing, the installer says so and
   offers to install them through the Visual Studio installer. Accept, and in the Visual Studio
   installer keep the preselected **Desktop development with C++** workload (the installer's name
   for a bundle of components). This download is several gigabytes.
3. Back in the rustup window, choose the default installation (type `1` and press Enter).
4. When it says Rust is installed, close PowerShell and open it again.

#### macOS

Rust on macOS needs Apple's command-line developer tools, which contain the linker.

1. Install the developer tools:

```sh
xcode-select --install
```

A dialog opens; click **Install** and wait for it to finish. If it says the tools are already
installed, go on.

2. Install Rust:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

3. When the installer asks how to proceed, choose the default (press Enter).
4. When it finishes, close Terminal and open it again.

The command in point 2 has two halves joined by `|`:

| Part | Meaning |
|---|---|
| `curl ... https://sh.rustup.rs` | Download the rustup installer script. `--proto '=https' --tlsv1.2` allow only a secure connection; `-sSf` makes curl quiet except for errors, and stop on a failed download |
| `\| sh` | Hand what was downloaded to `sh`, which runs it |

#### Linux

1. Install the C compiler and git first (`sudo apt install build-essential git` on Debian and
   Ubuntu).
2. Install Rust:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

3. When the installer asks how to proceed, choose the default (press Enter).
4. When it finishes, close the terminal and open it again.

The command in point 2 is the same as on macOS; its table is under [macOS](#macos).

#### Check Rust

```sh
rustc --version
cargo --version
```

```text
rustc 1.96.0 (ac68faa20 2026-05-25)
cargo 1.96.0 (30a34c682 2026-05-25)
```

Your version numbers may differ.

Each line names the program, its version, and in brackets the identifier and date of the build.
Two lines like these mean both the compiler (`rustc`) and the build tool (`cargo`) are installed.

If the terminal says it does not know `rustc`, you did not reopen the terminal after installing, or
the installation did not finish.

### Build demplan

These commands download the source code next to `my-research` and build it into the environment of
`my-research`.

git is the tool that downloads the source code; on Windows, install it first from
<https://git-scm.com/download/win>.

With the environment active and the prompt in `my-research`:

```sh
cd ..
git clone https://github.com/enshulv/demplan
cd demplan
python -m pip install maturin numpy scipy
maturin develop --release
cd ../my-research
```

The first build downloads and compiles about sixty Rust packages and takes from under a minute to
several minutes. It ends with `Installed demplan-0.1.1`.

The commands, one by one:

| Command | What it does | The terminal is then in |
|---|---|---|
| `cd ..` | Moves one folder up, from `my-research` to your home folder | your home folder |
| `git clone https://github.com/enshulv/demplan` | [git](Glossary#git) downloads demplan's source code into a new folder `demplan` | your home folder |
| `cd demplan` | Moves into that folder | `demplan` |
| `python -m pip install maturin numpy scipy` | pip installs maturin, the build tool, and numpy and SciPy, into the active environment | `demplan` |
| `maturin develop --release` | Compiles demplan and installs it into the active environment | `demplan` |
| `cd ../my-research` | Moves up one folder, then into `my-research` | `my-research` |

Afterwards your home folder holds both folders side by side:

```text
yourname/
├── my-research/     your scripts and data
│   └── .venv/       the environment, now holding the demplan you built
└── demplan/         the source code, made by git clone
```

The environment now uses the files in the `demplan` folder, so keep that folder where it is. To
update, run `git pull` and `maturin develop --release` inside it.

To check the build, run `python check_install.py` in `my-research` as in
[step 5](Tutorial-Installing-Demplan#step-5-check-the-installation).

If you change the library itself,
[CONTRIBUTING.md](https://github.com/enshulv/demplan/blob/master/CONTRIBUTING.md) describes the
rest of the setup.

<details>
<summary>What these commands do</summary>

`cd ..` moves one folder up. maturin, the build tool, calls the Rust compiler and installs the
result into the active environment. `--release` asks for an optimised build; without it the build
is faster and the library runs several times slower.

</details>

### The linker is missing

The build stops after compiling for a while, with an error that says the linker was not found:
``linker `link.exe` not found`` on Windows, or ``linker `cc` not found`` on macOS and Linux.

Rust needs a system linker to finish the build. Install it, then run `maturin develop --release`
again:

- **Windows:** install the Build Tools for Visual Studio from
  <https://visualstudio.microsoft.com/visual-cpp-build-tools/> with the workload **Desktop
  development with C++**, then open a new terminal.
- **macOS:** run `xcode-select --install`.
- **Debian or Ubuntu:** run `sudo apt install build-essential`.

## Key points

- `python -m pip install --upgrade demplan` updates demplan; `python -m pip install demplan==0.1.1`
  installs one exact version. Note the version behind every number you report.
- `Python was not found` on Windows: run the python.org installer again with **Add python.exe to
  PATH** ticked.
- `running scripts is disabled on this system`: allow scripts once for your user account with
  `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.
- `Building wheel for demplan`: there is no ready-built package for your system, and the build
  needs the system linker.
- `No matching distribution found for demplan`: your Python is older than 3.10. Install a newer one
  and make the environment again.
- Building from source needs the Rust compiler; `maturin develop --release` builds demplan into the
  active environment.

## Exercises

1. You want to rerun a study made with demplan 0.1.1, but a newer version is installed. Which
   command installs 0.1.1 again?

<details>
<summary>Answer</summary>

```sh
python -m pip install demplan==0.1.1
```

`==0.1.1` asks for exactly that version, and pip replaces the installed one. See
[Updating demplan](#updating-demplan).

</details>

2. `python -m pip install demplan` prints
   `ERROR: Ignored the following versions that require a different python version: 0.1.1 Requires-Python >=3.10`.
   What is wrong, and why is updating Python not enough on its own?

<details>
<summary>Answer</summary>

The Python in the environment is older than 3.10, as in [error 4](#4-no-version-of-demplan-is-found).
A virtual environment keeps the Python it was created with, so after installing a newer Python you
delete `.venv` and make the environment again before installing demplan.

</details>

3. You built demplan from source with `maturin develop --release`. How do you check that the build
   works?

<details>
<summary>Answer</summary>

Move back into `my-research` and run the script of
[step 5](Tutorial-Installing-Demplan#step-5-check-the-installation):

```sh
python check_install.py
```

It prints `demplan 0.1.1` when the environment uses the demplan you built.

</details>

## Next

[Tutorial: First run](Tutorial-First-Run).
