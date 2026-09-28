# Tutorial: Installing

This page installs demplan on your computer, step by step, on Windows, macOS or Linux. At the end you run a two-line script that prints `demplan 0.1.0`, which proves the installation works. Plan for 30 to 60 minutes; most of it is waiting for downloads.

**Before this page:** [Tutorial: Before you start](Tutorial-Before-You-Start).

## What you will install

| What | Why |
|---|---|
| Python, version 3.10 or newer | The language you write your scripts in |
| Rust | The compiler that builds the fast core of demplan. You use it once, during installation |
| git (optional) | The tool that downloads the source code and later updates it. You can download a ZIP file instead |
| A virtual environment | A private folder of Python [packages](Glossary#package) (installable libraries) for demplan, kept apart from anything else on your computer |
| demplan, numpy, scipy, maturin | The library, the two numerical libraries it uses, and the build tool that compiles it |

There is no ready-made download of demplan yet, so you build it from its source code. The steps below do that for you.

Where a step differs by operating system, the page has one section for each. Follow only the section for your system.

## Step 1: Open a terminal

A [terminal](Glossary#terminal) is a window where you type commands instead of clicking. You type a command, press Enter, and the computer prints its answer below it. Every command on these pages goes into a terminal.

**Windows.** Open the Start menu, type `PowerShell`, and click **Windows PowerShell** (or **PowerShell**, if you have the newer version). A blue or black window opens with a line such as `PS C:\Users\yourname>`. That line is the prompt. It shows the folder you are in.

**macOS.** Open Finder, go to **Applications**, then **Utilities**, and open **Terminal**. The prompt ends with `%` or `$`.

**Linux.** Open the application menu and start **Terminal**. On Ubuntu, Ctrl+Alt+T also opens it. The prompt ends with `$`.

To run a command from these pages, copy it, paste it after the prompt and press Enter. Paste with Ctrl+V on Windows, Cmd+V on macOS and Ctrl+Shift+V in most Linux terminals. Wait until the prompt comes back before you type the next command.

Where a command differs between systems, the text directly above it says which system it is for. A command without such a note works on every system.

## Step 2: Install Python

### Windows

1. Go to <https://www.python.org/downloads/windows/> and download the Windows installer (64-bit) of the newest Python 3 release.
2. Run the installer. On the first screen, tick the box **Add python.exe to PATH**, then click **Install Now**. PATH is the list of folders where the terminal looks for programs; without this box, typing `python` finds nothing.
3. Close PowerShell and open it again, so it sees the new program.

Check the result:

```powershell
python --version
```

```text
Python 3.13.9
```

Your version number may differ. Any version from 3.10 up works. If you see a message about the Microsoft Store instead, read error 1 at the end of this page.

### macOS

1. Go to <https://www.python.org/downloads/macos/> and download the macOS installer of the newest Python 3 release.
2. Open the downloaded `.pkg` file and follow the installer.
3. Close Terminal and open it again.

On macOS the command is `python3`, not `python`:

```sh
python3 --version
```

The answer is one line that starts with `Python 3.`, followed by the version number.

### Linux

Most Linux systems include Python 3. On Debian and Ubuntu, install it together with the pieces the later steps need (the virtual-environment module, the C compiler Rust uses, curl and git):

```sh
sudo apt update
sudo apt install python3 python3-venv python3-pip build-essential curl git
```

`sudo` asks for your password. The screen shows nothing while you type it; that is normal. Then check:

```sh
python3 --version
```

The answer is one line that starts with `Python 3.`. The version must be 3.10 or newer. On other distributions, install the same packages with your distribution's package manager.

## Step 3: Install Rust

Rust comes with an installer called rustup. It installs `rustc`, the compiler, which turns Rust source code into a program, and `cargo`, its build tool. At the end of a build, a system program called the linker joins the compiled pieces into one file; Windows and macOS need an extra download for it.

### Windows

Rust on Windows needs Microsoft's C++ build tools, which contain the linker the compiler uses.

1. Go to <https://rustup.rs> and download `rustup-init.exe` (the 64-bit version).
2. Run it. A console window opens. If the C++ build tools are missing, the installer says so and offers to install them through the Visual Studio installer. Accept, and in the Visual Studio installer keep the preselected **Desktop development with C++** workload (the installer's name for a bundle of components). This download is several gigabytes.
3. Back in the rustup window, choose the default installation (type `1` and press Enter).
4. When it says Rust is installed, close PowerShell and open it again.

### macOS

Rust on macOS needs Apple's command-line developer tools, which contain the linker.

```sh
xcode-select --install
```

A dialog opens; click **Install** and wait for it to finish. If it says the tools are already installed, go on. Then install Rust:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

When the installer asks how to proceed, choose the default (press Enter). When it finishes, close Terminal and open it again.

### Linux

You installed the C compiler in step 2. Install Rust:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

When the installer asks how to proceed, choose the default (press Enter). When it finishes, close the terminal and open it again.

### Check Rust (every system)

```sh
rustc --version
cargo --version
```

```text
rustc 1.96.0 (ac68faa20 2026-05-25)
cargo 1.96.0 (30a34c682 2026-05-25)
```

Your version numbers may differ. If the terminal says it does not know `rustc`, you did not reopen the terminal after installing, or the installation did not finish.

## Two folders

This page makes two [folders](Glossary#folder) next to each other in your home folder:

```text
demplan/        the library's source code. You never put your own files here.
my-research/    your scripts, your data and the virtual environment.
```

Keep them apart. When a new version of demplan comes out, you replace or update the `demplan` folder, and `my-research` stays as it is. Every later page of the tutorial works in `my-research`.

## Step 4: Get the source code

Your terminal starts in your home folder (`C:\Users\yourname` on Windows, `/Users/yourname` on macOS, `/home/yourname` on Linux). The steps below put demplan in a folder called `demplan` inside it.

### With git

On Windows, install git first from <https://git-scm.com/download/win> (accept the defaults), then close and reopen PowerShell. On macOS, git came with the developer tools in step 3. On Linux, you installed it in step 2.

```sh
git clone https://github.com/enshulv/demplan
cd demplan
```

The first command downloads the source code into a new folder `demplan`. The second command, `cd` ("change directory"), moves the terminal into that folder. The prompt now ends in `demplan`.

### Without git

1. Open <https://github.com/enshulv/demplan> in your browser.
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip the file. It contains one folder, named `demplan-master`.
4. Rename that folder to `demplan` and move it into your home folder.
5. In the terminal, move into it:

```sh
cd demplan
```

Without git you cannot update with one command later; you download a new ZIP instead.

### Check

Type `ls` and press Enter. It lists the files in the folder. The list includes `README.md`, `pyproject.toml` and the folders `crates` and `python`. If it does not, you are in the wrong folder: type `cd ~` to go back to your home folder and repeat this step.

## Step 5: Make your work folder and a virtual environment

Go back up to your home folder, make the folder `my-research` there and move into it. On every system:

```sh
cd ..
mkdir my-research
cd my-research
```

`cd ..` moves one folder up, `mkdir` ("make directory") creates a folder, and `cd my-research` moves into it. On Windows, `mkdir` prints a short table that describes the new folder; on macOS and Linux it prints nothing. The prompt now ends in `my-research`.

A [virtual environment](Glossary#virtual-environment) is a folder, here called `.venv`, that holds its own copy of Python and its own packages. Installing demplan into it keeps it apart from other Python software on your computer. You create it inside `my-research`, so it survives when you replace the `demplan` folder.

Windows (PowerShell, inside the `my-research` folder):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On most Windows computers, the second command fails the first time you run it, with a red message that says running scripts is disabled on this system. Windows blocks script files such as `Activate.ps1` until you allow them for your user account. Error 2 at the end of this page has the one command that allows them. Run it, then run `.venv\Scripts\Activate.ps1` again. You do this once per computer.

macOS and Linux (inside the `my-research` folder):

```sh
python3 -m venv .venv
source .venv/bin/activate
```

The first command creates the environment and prints nothing. The second command activates it: from now on, `python` in this terminal means the Python inside `.venv`. The prompt now starts with `(.venv)`. On macOS and Linux, `python` also works from now on, so the rest of the tutorial uses `python` on every system.

## Step 6: Build and install demplan

With the prompt starting `(.venv)`, run on any system:

```sh
python -m pip install maturin numpy scipy
```

pip downloads the three packages. The last lines look like this; the version numbers may differ:

```text
Successfully installed maturin-1.15.0 numpy-2.5.3 scipy-1.18.1
```

A notice that "a new release of pip is available" is harmless. Now move into the `demplan` folder, build demplan there, and come back:

```sh
cd ../demplan
maturin develop --release
cd ../my-research
```

The environment stays active while you move between folders, so maturin installs demplan into the `.venv` inside `my-research`.

maturin calls the Rust compiler, which downloads the Rust packages demplan depends on and compiles about sixty of them. On the computer these pages were tested on, the build took under a minute; on a new computer, with the downloads, it can take several minutes. The output starts like this (a Windows run; the folder names are shortened to `C:\Users\yourname\...`):

```text
📦 Including license file `LICENSE`
🍹 Building a mixed python/rust project
🐍 Not using a specific python interpreter (automatically generating windows import library)
🔗 Found pyo3 bindings with abi3-py3.10 support
📡 Using build options features from pyproject.toml
Ignoring pytest: markers 'extra == "dev"' don't match your environment
Ignoring pytest-xdist: markers 'extra == "dev"' don't match your environment
Ignoring hypothesis: markers 'extra == "dev"' don't match your environment
Ignoring pyarrow: markers 'extra == "dev"' don't match your environment
Ignoring psutil: markers 'extra == "dev"' don't match your environment
Requirement already satisfied: numpy>=1.26 in c:\users\yourname\my-research\.venv\lib\site-packages (2.5.3)
Requirement already satisfied: scipy>=1.11 in c:\users\yourname\my-research\.venv\lib\site-packages (1.18.1)
   Compiling target-lexicon v0.13.5
...
```

and ends like this:

```text
...
   Compiling demplan-core v0.1.0 (C:\Users\yourname\demplan\crates\demplan-core)
   Compiling pyo3-macros v0.29.2
   Compiling demplan-py v0.1.0 (C:\Users\yourname\demplan\crates\demplan-py)
    Finished `release` profile [optimized] target(s) in 25.42s
📦 Built wheel for abi3 Python ≥ 3.10 to C:\Users\yourname\AppData\Local\Temp\.tmpjxPgR1\demplan-0.1.0-cp310-abi3-win_amd64.whl
✏️ Setting installed package as editable
🛠 Installed demplan-0.1.0
```

Between the two parts, maturin prints one `Compiling` line per Rust package. What the other lines mean:

- **`Ignoring pytest: ... don't match your environment`** and the four lines like it name packages that only people who change demplan's own code need, for its tests. You are not doing that, so pip skips them. These lines are not errors.
- **`Requirement already satisfied`** says numpy and SciPy are already in the environment, from the `pip install` above.
- **`Not using a specific python interpreter`** and **import library** are maturin describing how it links the Rust code to Python on Windows. They need nothing from you.
- A **wheel** is the file format of an installable Python package. **abi3** means one build works with every Python from 3.10 on. **editable** means the environment uses the files in the `demplan` folder instead of a copy of them, which is why that folder has to stay where it is.

The last line, `Installed demplan-0.1.0`, is the one that matters. The paths show your own folders. If the output ends with `maturin failed` or `error:` instead, find the message among the errors at the end of this page.

**Note.** `--release` asks for an optimised build. Without it the build is faster and the library runs several times slower. Always use `--release` unless you are changing the Rust code.

## Step 7: Check the installation

You now write your first [script](Glossary#script): a text file whose name ends in `.py`, holding Python commands. Save it in the `my-research` folder, the folder your terminal is in. Check that the prompt ends in `my-research`; if it ends in `demplan`, type `cd ../my-research` first.

Open a new file from the terminal:

- **Windows:** type `notepad check_install.py` and press Enter. Notepad asks whether to create a new file; click **Yes**.
- **macOS:** type `touch check_install.py` and press Enter, then `open -e check_install.py`. TextEdit opens the empty file.
- **Linux:** type `nano check_install.py` and press Enter. The editor opens inside the terminal.

Type or paste these two lines:

```python
import demplan
print("demplan", demplan.core_version())
```

The first line loads the library. The second prints its name and version. Save the file (Ctrl+S on Windows, Cmd+S on macOS; in nano, Ctrl+O, Enter, then Ctrl+X to leave), and close the editor. Then run it:

```sh
python check_install.py
```

```text
demplan 0.1.0
```

demplan is installed. If you see `ModuleNotFoundError: No module named 'demplan'`, read the next section.

## Each time you come back

A virtual environment is active only in the terminal where you activated it. When you open a new terminal (tomorrow, or after a restart), move into `my-research` and activate the environment again before running any script.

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

If you forget, Python cannot find demplan and every script stops at its first line (folder name shortened as above):

```text
Traceback (most recent call last):
  File "C:\Users\yourname\my-research\check_install.py", line 1, in <module>
    import demplan
ModuleNotFoundError: No module named 'demplan'
```

A message that starts with `Traceback` is Python's way of reporting an error. Read its last line first: it names the error and gives the reason. Here the fix is to activate the environment.

## Updating demplan

Updating changes only the `demplan` folder. Your scripts, your data and the environment in `my-research` stay as they are. Start in `my-research` with the environment active.

If you used git, update the source code, rebuild, and come back:

```sh
cd ../demplan
git pull
maturin develop --release
cd ../my-research
```

If you downloaded a ZIP:

1. Close every terminal that is in the `demplan` folder.
2. Delete the `demplan` folder. Do not touch `my-research`.
3. Download a new ZIP and unzip it into your home folder as in step 4, so that the new `demplan` folder sits where the old one was.
4. Open a terminal, move into `my-research` and activate the environment, as in [Each time you come back](#each-time-you-come-back).
5. Rebuild with the three commands of step 6 that start with `cd ../demplan`. You do not need to repeat step 5 or the `pip install` command.

Between steps 2 and 5, every script stops with `ModuleNotFoundError: No module named 'demplan._core'`: the compiled part of the library was in the folder you deleted. The rebuild puts it back.

## The five most likely errors

### 1. `python` is not found, or the Microsoft Store opens

On Windows, typing `python` before Python is installed, or when the installer did not add it to PATH, prints:

```text
Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings > Apps > Advanced app settings > App execution aliases.
```

Windows has a shortcut named `python` that points to the Microsoft Store until a real Python is installed. Run the python.org installer again and make sure **Add python.exe to PATH** is ticked. Then close and reopen PowerShell.

On macOS and Linux, a message such as `command not found: python` before step 5 means you should type `python3`. After you activate the environment in step 5, `python` works.

### 2. Windows refuses to activate the environment

Activating prints a red message that contains `Activate.ps1 cannot be loaded because running scripts is disabled on this system`. This is the normal first answer on a Windows computer where nobody has changed the setting.

PowerShell blocks script files until you allow them for your user account. Run this once, and answer `Y` if it asks for confirmation:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then run `.venv\Scripts\Activate.ps1` again. This setting allows scripts you created on your own computer, such as the activation script, and keeps blocking unsigned scripts downloaded from the internet.

### 3. `maturin` is not recognised

Windows prints a message that `The term 'maturin' is not recognized` as a command. macOS and Linux print `command not found: maturin` or `maturin: command not found`.

maturin lives inside the virtual environment. Either the environment is not active in this terminal (the prompt does not start with `(.venv)`), or the `pip install` step failed. Activate the environment as in step 5, run the `pip install` command of step 6 again, and read its last lines.

### 4. Rust is not installed

```text
💥 maturin failed
  Caused by: rustc, the rust compiler, is not installed or not in PATH. This package requires Rust and Cargo to compile extensions. Install it through the system's package manager or via https://rustup.rs/.
```

Install Rust as in step 3. If you installed it already, close the terminal, open a new one, move into `my-research`, activate the environment and run the three build commands of step 6 again (`cd ../demplan`, `maturin develop --release`, `cd ../my-research`). A terminal opened before the installation does not see Rust.

### 5. The linker is missing

The build stops after compiling for a while, with an error that says the linker was not found: ``linker `link.exe` not found`` on Windows, or ``linker `cc` not found`` on macOS and Linux.

Rust needs a system linker to finish the build. On Windows, install the Build Tools for Visual Studio from <https://visualstudio.microsoft.com/visual-cpp-build-tools/> with the workload **Desktop development with C++**, then open a new terminal. On macOS, run `xcode-select --install`. On Debian or Ubuntu, run `sudo apt install build-essential`. Then run the three build commands of step 6 again.

If you meet an error that is not on this list, open an [issue](https://github.com/enshulv/demplan/issues) and paste the whole output of the command that failed, together with your operating system and the output of `python --version` and `rustc --version`.

## Next

[Tutorial: First run](Tutorial-First-Run).
