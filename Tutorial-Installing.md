# Tutorial: Installing

This page installs demplan on your computer, step by step, on Windows, macOS or Linux. At the end
you run a two-line script that prints `demplan 0.1.1`, which proves the installation works.

Plan for 15 to 30 minutes; most of it is installing Python.

**Before this page:** [Tutorial: Before you start](Tutorial-Before-You-Start).

| Step | What you do |
|---|---|
| [1](#step-1-open-a-terminal) | Open a terminal |
| [2](#step-2-install-python) | Install Python |
| [3](#step-3-make-your-work-folder-and-a-virtual-environment) | Make your work folder and a virtual environment |
| [4](#step-4-install-demplan) | Install demplan |
| [5](#step-5-check-the-installation) | Check the installation |

After the steps: what to do [each time you come back](#each-time-you-come-back), how to
[update](#updating-demplan), [the four most likely errors](#the-four-most-likely-errors), and
[building from source](#building-from-source), which you need only to change demplan's own code.

## What you will install

| What | Why |
|---|---|
| Python, version 3.10 or newer | The language you write your scripts in |
| A virtual environment | A private folder of Python [packages](Glossary#package) (installable libraries) for demplan, kept apart from anything else on your computer |
| demplan | The library. pip, Python's installer, fetches it together with numpy and SciPy, the two numerical libraries it uses |

demplan is published on PyPI, the public index of Python packages, as ready-built packages for:

- Windows (64-bit);
- macOS (Apple silicon and Intel);
- Linux (x86-64 and ARM64).

On these systems nothing is compiled. On any other system, pip compiles demplan from its source
code by itself; see error 3 at the end of this page for what that needs.

Where a step differs by operating system, the page has one section for each. Follow only the
section for your system.

## Step 1: Open a terminal

A [terminal](Glossary#terminal) is a window where you type commands instead of clicking. You type a
command, press Enter, and the computer prints its answer below it. Every command on these pages
goes into a terminal.

- **Windows.** Open the Start menu, type `PowerShell`, and click **Windows PowerShell** (or
  **PowerShell**, if you have the newer version). A blue or black window opens with a line such as
  `PS C:\Users\yourname>`. That line is the prompt. It shows the folder you are in.
- **macOS.** Open Finder, go to **Applications**, then **Utilities**, and open **Terminal**. The
  prompt ends with `%` or `$`.
- **Linux.** Open the application menu and start **Terminal**. On Ubuntu, Ctrl+Alt+T also opens it.
  The prompt ends with `$`.

To run a command from these pages:

1. Copy it.
2. Paste it after the prompt: Ctrl+V on Windows, Cmd+V on macOS and Ctrl+Shift+V in most Linux
   terminals.
3. Press Enter.
4. Wait until the prompt comes back before you type the next command.

Where a command differs between systems, the text directly above it says which system it is for.
A command without such a note works on every system.

## Step 2: Install Python

### Windows

1. Go to <https://www.python.org/downloads/windows/> and download the Windows installer (64-bit)
   of the newest Python 3 release.
2. Run the installer. On the first screen, tick the box **Add python.exe to PATH**, then click
   **Install Now**.
3. Close PowerShell and open it again, so it sees the new program.
4. Check the result:

```powershell
python --version
```

```text
Python 3.13.9
```

Your version number may differ. Any version from 3.10 up works.

If you see a message about the Microsoft Store instead, read error 1 at the end of this page.

<details>
<summary>Why the PATH box matters</summary>

PATH is the list of folders where the terminal looks for programs; without this box, typing
`python` finds nothing.

</details>

### macOS

1. Go to <https://www.python.org/downloads/macos/> and download the macOS installer of the newest
   Python 3 release.
2. Open the downloaded `.pkg` file and follow the installer.
3. Close Terminal and open it again.
4. Check the result. On macOS the command is `python3`, not `python`:

```sh
python3 --version
```

The answer is one line that starts with `Python 3.`, followed by the version number.

### Linux

Most Linux systems include Python 3. On Debian and Ubuntu, install it together with the pieces the
later steps need (the virtual-environment module, pip and curl):

```sh
sudo apt update
sudo apt install python3 python3-venv python3-pip curl
```

`sudo` asks for your password. The screen shows nothing while you type it; that is normal.

Then check:

```sh
python3 --version
```

The answer is one line that starts with `Python 3.`. The version must be 3.10 or newer.

On other distributions, install the same packages with your distribution's package manager.

## Step 3: Make your work folder and a virtual environment

Your terminal starts in your home [folder](Glossary#folder): `C:\Users\yourname` on Windows,
`/Users/yourname` on macOS, `/home/yourname` on Linux.

1. Make a folder called `my-research` there and move into it. On every system:

```sh
mkdir my-research
cd my-research
```

`mkdir` ("make directory") creates a folder, and `cd` ("change directory") moves the terminal into
it. On Windows, `mkdir` prints a short table that describes the new folder; on macOS and Linux it
prints nothing. The prompt now ends in `my-research`.

Every later page of the tutorial works in this folder: your scripts, your data and the virtual
environment all live here.

2. Create and activate a virtual environment.

A [virtual environment](Glossary#virtual-environment) is a folder, here called `.venv`, that holds
its own copy of Python and its own packages. Installing demplan into it keeps it apart from other
Python software on your computer.

Windows (PowerShell, inside the `my-research` folder):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

> [!NOTE]
> On most Windows computers, the second command fails the first time you run it, with a red
> message that says running scripts is disabled on this system. Windows blocks script files such
> as `Activate.ps1` until you allow them for your user account. Error 2 at the end of this page
> has the one command that allows them. Run it, then run `.venv\Scripts\Activate.ps1` again. You
> do this once per computer.

macOS and Linux (inside the `my-research` folder):

```sh
python3 -m venv .venv
source .venv/bin/activate
```

The first command creates the environment and prints nothing. The second command activates it:
from now on, `python` in this terminal means the Python inside `.venv`.

The prompt now starts with `(.venv)`.

On macOS and Linux, `python` also works from now on, so the rest of the tutorial uses `python` on
every system.

## Step 4: Install demplan

With the prompt starting `(.venv)`, run on any system:

```sh
python -m pip install demplan
```

pip downloads demplan, numpy and SciPy. The output looks like this (a Windows run with Python
3.13; the version numbers and speeds may differ):

```text
Collecting demplan
  Downloading demplan-0.1.1-cp310-abi3-win_amd64.whl.metadata (47 kB)
Collecting numpy>=1.26 (from demplan)
  Downloading numpy-2.5.3-cp313-cp313-win_amd64.whl.metadata (6.6 kB)
Collecting scipy>=1.11 (from demplan)
  Downloading scipy-1.18.1-cp313-cp313-win_amd64.whl.metadata (61 kB)
Downloading demplan-0.1.1-cp310-abi3-win_amd64.whl (735 kB)
   ---------------------------------------- 735.1/735.1 kB 1.8 MB/s  0:00:00
Downloading numpy-2.5.3-cp313-cp313-win_amd64.whl (12.6 MB)
   ---------------------------------------- 12.6/12.6 MB 1.7 MB/s  0:00:07
Downloading scipy-1.18.1-cp313-cp313-win_amd64.whl (36.6 MB)
   ---------------------------------------- 36.6/36.6 MB 1.9 MB/s  0:00:19
Installing collected packages: numpy, scipy, demplan

Successfully installed demplan-0.1.1 numpy-2.5.3 scipy-1.18.1
```

The last line, `Successfully installed ... demplan-0.1.1 ...`, is the one that matters.

<details>
<summary>Other lines you may see</summary>

A notice that "a new release of pip is available" may follow; it is harmless.

If the output says `Building wheel for demplan` instead of downloading a file that ends in `.whl`,
pip is compiling demplan; read error 3 at the end of this page.

</details>

## Step 5: Check the installation

You now write your first [script](Glossary#script): a text file whose name ends in `.py`, holding
Python commands.

1. Check that the prompt ends in `my-research`. The script goes in the `my-research` folder, the
   folder your terminal is in.
2. Open a new file from the terminal:
   - **Windows:** type `notepad check_install.py` and press Enter. Notepad asks whether to create a
     new file; click **Yes**.
   - **macOS:** type `touch check_install.py` and press Enter, then `open -e check_install.py`.
     TextEdit opens the empty file.
   - **Linux:** type `nano check_install.py` and press Enter. The editor opens inside the terminal.
3. Type or paste these two lines:

```python
import demplan
print("demplan", demplan.core_version())
```

The first line loads the library. The second prints its name and version.

4. Save the file (Ctrl+S on Windows, Cmd+S on macOS; in nano, Ctrl+O, Enter, then Ctrl+X to
   leave), and close the editor.
5. Run it:

```sh
python check_install.py
```

```text
demplan 0.1.1
```

demplan is installed. If you see `ModuleNotFoundError: No module named 'demplan'`, read the next
section.

## Each time you come back

A virtual environment is active only in the terminal where you activated it. When you open a new
terminal (tomorrow, or after a restart), move into `my-research` and activate the environment again
before running any script.

Windows:

```powershell
cd my-research
.venv\Scripts\Activate.ps1
```

macOS and Linux:

```sh
cd my-research
source .venv/bin/activate
```

If you forget, Python cannot find demplan and every script stops at its first line (folder name
shortened as above):

```text
Traceback (most recent call last):
  File "C:\Users\yourname\my-research\check_install.py", line 1, in <module>
    import demplan
ModuleNotFoundError: No module named 'demplan'
```

A message that starts with `Traceback` is Python's way of reporting an error. Read its last line
first: it names the error and gives the reason. Here the fix is to activate the environment.

## Updating demplan

Start in `my-research` with the environment active, and run:

```sh
python -m pip install --upgrade demplan
```

Your scripts and your data are not touched.

A new version can change results, so note which version produced the numbers you report.
`demplan.core_version()` prints it, and the run configuration document of
[Reproducible results](Tutorial-Reproducible-Results) records it.

To install one exact version, for example to rerun an old study, name it:

```sh
python -m pip install demplan==0.1.1
```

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

On macOS and Linux, a message such as `command not found: python` before step 3 means you should
type `python3`. After you activate the environment in step 3, `python` works.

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

This setting allows scripts you created on your own computer, such as the activation script, and
keeps blocking unsigned scripts downloaded from the internet.

### 3. pip compiles demplan, slowly or with a linker error

On a system outside the list at the top of this page, there is no ready-built package, so pip
downloads demplan's source code and compiles it. Examples are Windows on ARM and a Linux
distribution built on musl (Alpine).

The whole build takes several minutes, and `still running...` is normal. If the Rust compiler is
not installed, maturin, the build tool, first downloads a temporary copy of it by itself.

The build needs one thing pip cannot fetch: the system linker. If it is missing, the output ends
with an error that mentions ``linker `link.exe` not found`` on Windows or ``linker `cc` not found``
elsewhere. Then:

1. Install the linker as described in [The linker is missing](#the-linker-is-missing).
2. Run `python -m pip install demplan` again.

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

1. Install a newer Python as in step 2.
2. Delete the `.venv` folder in `my-research`.
3. Repeat steps 3 and 4.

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

#### Linux

1. Install the C compiler and git first (`sudo apt install build-essential git` on Debian and
   Ubuntu).
2. Install Rust:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

3. When the installer asks how to proceed, choose the default (press Enter).
4. When it finishes, close the terminal and open it again.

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

The environment now uses the files in the `demplan` folder, so keep that folder where it is. To
update, run `git pull` and `maturin develop --release` inside it.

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

## Next

[Tutorial: First run](Tutorial-First-Run).
