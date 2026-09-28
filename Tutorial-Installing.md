# Tutorial: Installing

This page and the next install demplan on your computer, step by step, on Windows, macOS or Linux.
This page installs Python and prepares a work folder with a virtual environment. The next page,
[Installing demplan](Tutorial-Installing-Demplan), installs the library itself and ends with a
two-line script that prints `demplan 0.1.1`, which proves the installation works.

Plan for 15 to 30 minutes; most of it is installing Python.

**Before this page:** [Tutorial: Before you start](Tutorial-Before-You-Start).

## What you will learn

- Open a terminal and run a command in it.
- Install Python 3.10 or newer and check its version number.
- Read a path and a prompt, and move the terminal into a folder.
- Make a work folder with a virtual environment, and activate it.

The steps of this page and the next:

| Step | What you do | What you see when it worked |
|---|---|---|
| [1](#step-1-open-a-terminal) | Open a terminal | A window with a prompt such as `PS C:\Users\yourname>` |
| [2](#step-2-install-python) | Install Python | `python --version` prints `Python 3.` and a number of 10 or more |
| [3](#step-3-make-your-work-folder-and-a-virtual-environment) | Make your work folder and a virtual environment | The prompt starts with `(.venv)` and ends in `my-research` |
| [4](Tutorial-Installing-Demplan#step-4-install-demplan) | Install demplan | The last line starts `Successfully installed` and names `demplan-0.1.1` |
| [5](Tutorial-Installing-Demplan#step-5-check-the-installation) | Check the installation with `check_install.py`, and read it line by line; optionally, `look_inside.py` prints each piece | `python check_install.py` prints `demplan 0.1.1` |

After the steps: what to do [each time you come back](Tutorial-Installing-Demplan#each-time-you-come-back). A separate page,
[Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting), covers how to [update](Tutorial-Updating-And-Troubleshooting#updating-demplan),
[the four most likely errors](Tutorial-Updating-And-Troubleshooting#the-four-most-likely-errors), and
[building from source](Tutorial-Updating-And-Troubleshooting#building-from-source), which you need only to change demplan's own code.

## What you will install

| What | Why |
|---|---|
| Python, version 3.10 or newer | The language you write your scripts in |
| A virtual environment | A private folder of Python [packages](Glossary#package) (installable libraries) for demplan, kept apart from anything else on your computer |
| demplan | The library. pip, Python's installer, fetches it together with numpy and SciPy, the two numerical libraries it uses |

Each of these words is explained again where the step that needs it begins: Python in
[step 2](#step-2-install-python), the virtual environment in
[step 3](#step-3-make-your-work-folder-and-a-virtual-environment), packages and pip in
[step 4](Tutorial-Installing-Demplan#step-4-install-demplan).

demplan is published on PyPI, the public index of Python packages, as ready-built packages for:

- Windows (64-bit);
- macOS (Apple silicon and Intel);
- Linux (x86-64 and ARM64).

On these systems nothing is compiled. On any other system, pip compiles demplan from its source
code by itself; see [error 3](Tutorial-Updating-And-Troubleshooting#3-pip-compiles-demplan-slowly-or-with-a-linker-error) for what that
needs.

"Compiled" means turned from source code, the text a programmer writes, into a program the computer
can run. A ready-built package has been compiled already, so installing it is only a download.

Where a step differs by operating system, the page has one section for each. Follow only the
section for your system.

## Step 1: Open a terminal

A [terminal](Glossary#terminal) is a window where you type commands instead of clicking. You type a
command, press Enter, and the computer prints its answer below it. Every command on these pages
goes into a terminal.

A command is one line of text: first the name of a program, then what the program should do. In
`mkdir my-research`, which you type in step 3, `mkdir` is the program and `my-research` is what it
works on. Where a command first appears, the page explains each of its parts.

- **Windows.** Open the Start menu, type `PowerShell`, and click **Windows PowerShell** (or
  **PowerShell**, if you have the newer version). A blue or black window opens with a line such as
  `PS C:\Users\yourname>`. That line is the prompt. It shows the folder you are in.
- **macOS.** Open Finder, go to **Applications**, then **Utilities**, and open **Terminal**. The
  prompt ends with `%` or `$`.
- **Linux.** Open the application menu and start **Terminal**. On Ubuntu, Ctrl+Alt+T also opens it.
  The prompt ends with `$`.

The [prompt](Glossary#prompt) is the text at the start of the line where you type. On Windows it
reads like this:

```text
PS C:\Users\yourname>
│  └───────┬───────┘│
│          │        └─ the end of the prompt: what you type goes after it
│          └─ the folder the terminal is in (step 3 explains how to read it)
└─ "PowerShell"
```

`yourname` stands for the name of your user account on the computer. On your screen it is your own
name.

To run a command from these pages:

1. Copy it.
2. Paste it after the prompt: Ctrl+V on Windows, Cmd+V on macOS and Ctrl+Shift+V in most Linux
   terminals.
3. Press Enter.
4. Wait until the prompt comes back before you type the next command.

Where a command differs between systems, the text directly above it says which system it is for.
A command without such a note works on every system.

**When this step worked:** a window is open and its last line is a prompt with a blinking cursor
after it. If the window shows no prompt yet, wait a few seconds: the terminal is still starting.

## Step 2: Install Python

[Python](Glossary#python) is the programming language your scripts are written in. Installing it
puts a program called `python` (on macOS and Linux, `python3`) on your computer; that program reads
a script and carries out its lines.

### Which version you need

A Python version number has three parts separated by dots. `3.13.9` means major version 3, minor
version 13 and patch 9. demplan needs 3.10 or newer, which means: major version 3 and a minor
version of 10 or more.

Compare the minor versions as whole numbers, not digit by digit:

| Version | Minor version | Works with demplan? |
|---|---|---|
| `3.13.9` | 13 | Yes: 13 is 10 or more |
| `3.10.0` | 10 | Yes |
| `3.9.18` | 9 | No: 9 is less than 10, although "3.9" looks larger than "3.10" |

The patch number, the last part, does not matter.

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

| Part | Meaning |
|---|---|
| `python` | The program to start: Python |
| `--version` | An option: an instruction to the program, written with two dashes. This one asks Python to print its version number and stop |

```text
Python 3.13.9
```

This one line is the whole answer: the word `Python` and the version number. `3.13.9` is 3.10 or
newer, as the table in [Which version you need](#which-version-you-need) shows.

Your version number may differ. Any version from 3.10 up works.

If you see a message about the Microsoft Store instead, read
[error 1](Tutorial-Updating-And-Troubleshooting#1-python-is-not-found-or-the-microsoft-store-opens).

| If instead you see | It means |
|---|---|
| A message about the Microsoft Store, or that `python` was not found | Python is not installed, or the PATH box was not ticked: [error 1](Tutorial-Updating-And-Troubleshooting#1-python-is-not-found-or-the-microsoft-store-opens) |
| `Python 3.9.` or lower | An older Python is installed. Install the newest one as in point 1, then close and reopen PowerShell |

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

`--version` asks Python to print its version number and stop. Check the number against the table in
[Which version you need](#which-version-you-need). If you see `command not found: python3`, the
installation did not finish, or Terminal was not reopened.

### Linux

Most Linux systems include Python 3. On Debian and Ubuntu, install it together with the pieces the
later steps need (the virtual-environment module, pip and curl):

```sh
sudo apt update
sudo apt install python3 python3-venv python3-pip curl
```

`sudo` asks for your password. The screen shows nothing while you type it; that is normal.

| Part | Meaning |
|---|---|
| `sudo` | Run the rest of the line with administrator rights |
| `apt update` | apt, the installer of Debian and Ubuntu, fetches the current list of available software |
| `apt install ...` | apt installs the programs named after it |
| `python3` | Python itself |
| `python3-venv` | The part of Python that makes virtual environments, needed in step 3 |
| `python3-pip` | pip, Python's installer, needed in step 4 |
| `curl` | A program that downloads files, used on the first-run page |

apt may ask `Do you want to continue? [Y/n]`; type `y` and press Enter.

Then check:

```sh
python3 --version
```

The answer is one line that starts with `Python 3.`. The version must be 3.10 or newer.

Check the number against the table in [Which version you need](#which-version-you-need).

On other distributions, install the same packages with your distribution's package manager.

## Step 3: Make your work folder and a virtual environment

Your terminal starts in your home [folder](Glossary#folder): `C:\Users\yourname` on Windows,
`/Users/yourname` on macOS, `/home/yourname` on Linux.

### Folders and paths

A folder (also called a directory) is a place on your disk that holds files and other folders.
Your home folder is the folder that belongs to your user account; your documents and downloads are
inside it.

A path is the address of a folder or file: the names of the folders you pass through to reach it,
from the top of the disk down. Windows separates the names with `\`, macOS and Linux with `/`.
For example, after [step 5](Tutorial-Installing-Demplan#step-5-check-the-installation) your first script has this path on
Windows:

```text
C:\Users\yourname\my-research\check_install.py
│  │     │        │           └─ the file
│  │     │        └─ your work folder, made in this step
│  │     └─ your home folder
│  └─ the folder that holds every user's home folder
└─ the disk
```

On macOS the same file is `/Users/yourname/my-research/check_install.py`, and on Linux
`/home/yourname/my-research/check_install.py`. The first `/` is the top of the disk.

The terminal is always in one folder, the one its prompt shows. A command that names a file without
a path, such as `python check_install.py`, looks for the file in that folder.

### Make the work folder

1. Make a folder called `my-research` there and move into it. On every system:

```sh
mkdir my-research
cd my-research
```

`mkdir` ("make directory") creates a folder, and `cd` ("change directory") moves the terminal into
it. On Windows, `mkdir` prints a short table that describes the new folder; on macOS and Linux it
prints nothing. The prompt now ends in `my-research`.

The table Windows prints starts with a line `Directory: C:\Users\yourname`, the folder the new
folder was made in. Below it are four columns, `Mode`, `LastWriteTime`, `Length` and `Name`; the
`Name` column shows `my-research`, and the `d` under `Mode` marks it as a directory.

The prompt before and after `cd my-research`:

| System | Before | After |
|---|---|---|
| Windows | `PS C:\Users\yourname>` | `PS C:\Users\yourname\my-research>` |
| macOS | `yourname@computer ~ %` | `yourname@computer my-research %` |
| Linux | `yourname@computer:~$` | `yourname@computer:~/my-research$` |

On macOS and Linux, `~` is short for your home folder. Your prompt may be worded a little
differently; what matters is that `my-research` now appears in it.

Every later page of the tutorial works in this folder: your scripts, your data and the virtual
environment all live here.

If `mkdir` says the folder already exists, you made it earlier; run `cd my-research` and go on.

### Make and activate the virtual environment

2. Create and activate a virtual environment.

A [virtual environment](Glossary#virtual-environment) is a folder, here called `.venv`, that holds
its own copy of Python and its own packages. Installing demplan into it keeps it apart from other
Python software on your computer.

An example of why this matters: you may later start a second study that needs a different version
of numpy. With one virtual environment per work folder, each study keeps the versions it was run
with, and installing something for one cannot change the other.

Windows (PowerShell, inside the `my-research` folder):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

> [!NOTE]
> On most Windows computers, the second command fails the first time you run it, with a red
> message that says running scripts is disabled on this system. Windows blocks script files such
> as `Activate.ps1` until you allow them for your user account.
> [Error 2](Tutorial-Updating-And-Troubleshooting#2-windows-refuses-to-activate-the-environment) has the one command that allows them. Run it, then run `.venv\Scripts\Activate.ps1` again. You
> do this once per computer.

macOS and Linux (inside the `my-research` folder):

```sh
python3 -m venv .venv
source .venv/bin/activate
```

The first command creates the environment and prints nothing. The second command activates it:
from now on, `python` in this terminal means the Python inside `.venv`.

The first command, part by part:

| Part | Meaning |
|---|---|
| `python` (or `python3`) | Start Python |
| `-m venv` | Run the tool called `venv`, which comes with Python. `-m` means "run the module named next", a module being one part of Python |
| `.venv` | The name of the folder to create. The leading dot is part of the name; on macOS and Linux it also hides the folder from a plain file listing |

After it, `my-research` holds a new folder. The parts of it that the rest of this page uses:

On Windows:

```text
my-research\
└── .venv\
    ├── Scripts\
    │   ├── python.exe          ← the environment's own Python
    │   └── Activate.ps1        ← the file the second command runs
    └── Lib\
        └── site-packages\      ← where step 4 puts demplan, numpy and SciPy
```

On macOS and Linux, where `3.X` is your Python version:

```text
my-research/
└── .venv/
    ├── bin/
    │   ├── python              ← the environment's own Python
    │   └── activate            ← the file the second command runs
    └── lib/
        └── python3.X/
            └── site-packages/  ← where step 4 puts demplan, numpy and SciPy
```

The second command runs the file `Activate.ps1` (Windows) or `activate` (macOS and Linux) from that
folder. `source` on macOS and Linux means "run this file in the current terminal", so that the
change stays in the terminal. To [activate](Glossary#activate) means to switch the terminal so that
`python` and `pip` mean the ones inside `.venv`.

The prompt now starts with `(.venv)`.

| System | Prompt after activating |
|---|---|
| Windows | `(.venv) PS C:\Users\yourname\my-research>` |
| macOS | `(.venv) yourname@computer my-research %` |
| Linux | `(.venv) yourname@computer:~/my-research$` |

On macOS and Linux, `python` also works from now on, so the rest of the tutorial uses `python` on
every system.

**When this step worked:** the prompt starts with `(.venv)` and ends in `my-research`.

| If instead you see | It means |
|---|---|
| A red message with `running scripts is disabled on this system` (Windows) | Windows blocks the activation script: [error 2](Tutorial-Updating-And-Troubleshooting#2-windows-refuses-to-activate-the-environment) |
| The prompt does not start with `(.venv)`, and no message | The second command was not run, or was run in another terminal. Run it again in this one |
| A message that `ensurepip is not available` and names `python3-venv` (Debian, Ubuntu) | `python3-venv` is not installed. Run the `sudo apt install` line of step 2, then the first command again |

## Key points

- Every command on these pages goes into a terminal. The prompt shows the folder the terminal is
  in.
- demplan needs Python 3.10 or newer. Compare the minor version as a whole number: 3.9 is older
  than 3.10.
- Your scripts, your data and the virtual environment all live in the work folder `my-research`.
- `python -m venv .venv` creates the virtual environment; activating it makes the prompt start with
  `(.venv)`.

## Exercises

1. Which of these Python versions can run demplan: `3.12.1`, `3.9.20`, `3.10.14`?

<details>
<summary>Answer</summary>

`3.12.1` and `3.10.14`. Their minor versions, 12 and 10, are 10 or more. `3.9.20` has minor
version 9, which is less than 10, as in the table in [Which version you need](#which-version-you-need).

</details>

2. On Windows the prompt reads `PS C:\Users\ana>`. Which command moves the terminal into the work
   folder, and how does the prompt read afterwards?

<details>
<summary>Answer</summary>

`cd my-research`. The prompt then reads `PS C:\Users\ana\my-research>`, as in the table in
[Make the work folder](#make-the-work-folder), with `ana` in place of `yourname`.

</details>

3. On macOS you ran `python3 -m venv .venv`, and the prompt does not start with `(.venv)`. What is
   missing?

<details>
<summary>Answer</summary>

The first command only creates the environment. The second activates it:

```sh
source .venv/bin/activate
```

</details>

## Next

[Tutorial: Installing demplan](Tutorial-Installing-Demplan).

If a step on this page failed, see
[Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting).
