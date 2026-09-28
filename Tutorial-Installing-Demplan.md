# Tutorial: Installing demplan

This page continues [Installing](Tutorial-Installing). With Python installed and the virtual
environment active, it installs demplan and checks the installation with a two-line script that
prints `demplan 0.1.1`.

**Before this page:** [Tutorial: Installing](Tutorial-Installing).

## What you will learn

- Install demplan with pip, and read what pip prints.
- Write and run your first script, and say what each piece of it does.
- Start work again in a new terminal, and recognise the error you get when you forget to.

| Step | What you do | What you see when it worked |
|---|---|---|
| [4](#step-4-install-demplan) | Install demplan | The last line starts `Successfully installed` and names `demplan-0.1.1` |
| [5](#step-5-check-the-installation) | Check the installation with `check_install.py`, and read it line by line; optionally, `look_inside.py` prints each piece | `python check_install.py` prints `demplan 0.1.1` |
| [Each time you come back](#each-time-you-come-back) | Activate the environment in a new terminal | The prompt starts with `(.venv)` |

Before you start, the prompt starts with `(.venv)` and ends in `my-research`, as at the end of
[step 3](Tutorial-Installing#step-3-make-your-work-folder-and-a-virtual-environment).

## Step 4: Install demplan

A [package](Glossary#package) is a library prepared for installation: one file that holds the
library and a description of what else it needs. [pip](Glossary#pip) is the program that downloads
packages from PyPI, the public index of Python packages, and installs them into the active
environment's `site-packages` folder.

With the prompt starting `(.venv)`, run on any system:

```sh
python -m pip install demplan
```

| Part | Meaning |
|---|---|
| `python` | The Python inside `.venv`, because the environment is active |
| `-m pip` | Run pip with that Python, so pip installs into `.venv` and nowhere else |
| `install` | What pip should do |
| `demplan` | The package to install |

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

The output, line by line:

| Lines | What pip is doing |
|---|---|
| `Collecting demplan` | pip looks up demplan on PyPI |
| `Downloading demplan-...whl.metadata (47 kB)` | It downloads only demplan's description first, to find out what demplan needs |
| `Collecting numpy>=1.26 (from demplan)` | demplan needs numpy, version 1.26 or newer. `(from demplan)` says why pip is fetching it: you did not ask for numpy, demplan did |
| `Collecting scipy>=1.11 (from demplan)` | The same for SciPy, version 1.11 or newer |
| The two `Downloading ...metadata` lines under them | The descriptions of numpy and SciPy |
| `Downloading demplan-0.1.1-cp310-abi3-win_amd64.whl (735 kB)` | Now the package itself. A file ending in `.whl` (a "wheel") is a ready-built package |
| `-------- 735.1/735.1 kB 1.8 MB/s  0:00:00` | A progress bar: how much is downloaded out of the total, the speed, and how long it took |
| The next four lines | The same for numpy (12.6 MB) and SciPy (36.6 MB), the largest downloads |
| `Installing collected packages: numpy, scipy, demplan` | pip copies the three packages into `.venv`, the ones demplan needs first |
| `Successfully installed demplan-0.1.1 numpy-2.5.3 scipy-1.18.1` | All three are installed, with the versions it names |

The name of a wheel file says which systems it is for. For demplan's:

```text
demplan-0.1.1-cp310-abi3-win_amd64.whl
│       │     │     │    └─ for 64-bit Windows
│       │     │     └─ one file for Python 3.10 and every newer 3.x version
│       │     └─ built for Python ("cp" = CPython, the usual Python) from version 3.10
│       └─ the demplan version
└─ the package name
```

numpy's file says `cp313-cp313`: it is built for Python 3.13 only, and pip picks the file that
matches your Python. On macOS and Linux the last part names your system instead of `win_amd64`.

<details>
<summary>Other lines you may see</summary>

A notice that "a new release of pip is available" may follow; it is harmless.

If the output says `Building wheel for demplan` instead of downloading a file that ends in `.whl`,
pip is compiling demplan; read [error 3](Tutorial-Updating-And-Troubleshooting#3-pip-compiles-demplan-slowly-or-with-a-linker-error).

</details>

**When this step worked:** the last line starts with `Successfully installed` and names
`demplan-0.1.1`, or a newer version.

| If instead you see | It means |
|---|---|
| `ERROR: Could not find a version that satisfies the requirement demplan` | Your Python is older than 3.10: [error 4](Tutorial-Updating-And-Troubleshooting#4-no-version-of-demplan-is-found) |
| `Building wheel for demplan` | No ready-built package for your system; pip compiles it: [error 3](Tutorial-Updating-And-Troubleshooting#3-pip-compiles-demplan-slowly-or-with-a-linker-error) |
| A message about the network or a timeout | The download was interrupted. Run the same command again |

## Step 5: Check the installation

You now write your first [script](Glossary#script): a text file whose name ends in `.py`, holding
Python commands.

The script asks demplan for its version number. If demplan is installed in the active environment,
this works and prints the number; if not, Python stops at the first line with an error. So one
line of output tells you whether steps 3 and 4 worked.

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

In the editors of point 2: `notepad`, `open -e` and `nano` each open a text editor on the file
named after them. `touch` on macOS creates an empty file, because TextEdit cannot open a file that
does not exist yet. In nano, Ctrl+O writes the file to disk, Enter confirms its name, and Ctrl+X
leaves the editor.

### What the two lines do

The values below are what each piece of the script produces, from a run of the same two lines on a
computer with demplan 0.1.1 installed.

```python
import demplan
```

This line finds the demplan package in the active environment and loads it. After it, the name
`demplan` in the script stands for the library, and everything the library offers is reached with
`demplan.` followed by a name. This is called an [import](Glossary#import).

It is also the line that fails when the environment is not active: Python looks for demplan only
in the environment the terminal is using.

```python
print("demplan", demplan.core_version())
```

Python works this line from the inside out:

| Piece | Its value | What happened |
|---|---|---|
| `demplan.core_version` | `<built-in function core_version>` | A [function](Glossary#function) of the demplan library, reached with a dot after `demplan` |
| `demplan.core_version()` | `'0.1.1'` | The round brackets call the function: it runs and hands back the version number, as a piece of text |
| `"demplan"` | `'demplan'` | A piece of text typed in the script. The quotation marks mark where the text starts and ends; they are not printed |
| `print("demplan", '0.1.1')` | writes `demplan 0.1.1` | `print` writes the values it is given, in order, with one space between them, then starts a new line |

So the output line has two parts:

```text
demplan 0.1.1
└──┬──┘ └─┬─┘
   │      └─ the value demplan.core_version() handed back
   └─ the text "demplan" from the script
```

`0.1.1` is the demplan version that is installed. If a newer version of demplan has been released,
you see its number instead. Note it: [Updating demplan](Tutorial-Updating-And-Troubleshooting#updating-demplan) explains why the version
matters when you report results.

<details>
<summary>The Python in <code>check_install.py</code>, one piece at a time</summary>

The table above covers each piece. Three details it leaves out:

- **`( )`**: what goes between the brackets is handed to the function. `core_version` needs
  nothing, so the brackets are empty.
- **`"demplan"`** is called a string. In your script, single and double quotes mean the same;
  Python itself writes a string's value with single quotes, `'demplan'`.
- **`print`** takes any number of values. With three, `print("a", "b", "c")` writes `a b c`.

</details>

<details>
<summary>Optional: print each piece yourself</summary>

To see the values in the table above on your own computer, save this as `look_inside.py` in
`my-research` and run `python look_inside.py`:

```python
import demplan
print("type(demplan):", type(demplan))
print("demplan.core_version:", demplan.core_version)
v = demplan.core_version()
print("demplan.core_version():", repr(v))
print("type of that value:", type(v))
print("print('demplan', v) writes:")
print("demplan", v)
print("print('a', 'b', 'c') writes:")
print("a", "b", "c")
```

```text
type(demplan): <class 'module'>
demplan.core_version: <built-in function core_version>
demplan.core_version(): '0.1.1'
type of that value: <class 'str'>
print('demplan', v) writes:
demplan 0.1.1
print('a', 'b', 'c') writes:
a b c
```

- `<class 'module'>`: after `import`, `demplan` is a module, Python's word for a loaded library file.
- `<built-in function core_version>`: without brackets, the function itself, not yet called.
- `'0.1.1'` and `<class 'str'>`: called, it hands back the text `0.1.1`; `str` is Python's type for
  text. `repr(v)` shows a value the way Python writes it, quotes included.
- The last four lines show `print` putting one space between its values.

</details>

**When this step worked:** the terminal shows `demplan 0.1.1` under the command.

| If instead you see | It means |
|---|---|
| `ModuleNotFoundError: No module named 'demplan'` | The environment is not active in this terminal, or step 4 did not finish: see [Each time you come back](#each-time-you-come-back) |
| `can't open file '...check_install.py': [Errno 2] No such file or directory` | The terminal is in another folder than the file. Check that the prompt ends in `my-research`, and that the file was saved there under exactly that name |
| `SyntaxError` | The two lines were not copied exactly. Open the file again and compare it with the lines above, quotation marks and brackets included |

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

These are the same two moves as in
[step 3](Tutorial-Installing#step-3-make-your-work-folder-and-a-virtual-environment): `cd` moves the terminal into your work folder, and the
second line activates the environment that already exists there. You do not create the environment
again. When the prompt starts with `(.venv)` and ends in `my-research`, you are ready.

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

The same message, line by line:

| Line | Meaning |
|---|---|
| `Traceback (most recent call last):` | The script stopped with an error. The lines below say where |
| `File "C:\Users\yourname\my-research\check_install.py", line 1, in <module>` | The path of the script, and the line number in it where Python stopped: line 1. `<module>` means the script's own lines, not a function inside it |
| `    import demplan` | The text of that line |
| `ModuleNotFoundError: No module named 'demplan'` | The error's name, then the reason: Python found no package called demplan |

Python found no demplan because, without the environment, `python` is the Python installed in step
2, and demplan was installed only into `.venv`.

## Key points

- `python -m pip install demplan` installs demplan with numpy and SciPy, ready-built, into the
  active environment.
- The last line of pip's output, `Successfully installed ...`, names the versions it installed.
- `python check_install.py` printing `demplan 0.1.1` shows that the installation works.
- Activate the environment in every new terminal before you run a script.
- An error message that starts with `Traceback` is read from its last line.

## Exercises

1. Tomorrow you open a new terminal on Windows, and `python check_install.py` stops with
   `ModuleNotFoundError: No module named 'demplan'`. Which two commands fix it?

<details>
<summary>Answer</summary>

Move into your work folder and activate the environment, as in
[Each time you come back](#each-time-you-come-back):

```powershell
cd my-research
.venv\Scripts\Activate.ps1
```

Then run `python check_install.py` again. On macOS and Linux the second command is
`source .venv/bin/activate`.

</details>

2. Change the second line of `check_install.py` so that it prints `demplan version 0.1.1`. Run it
   to check.

<details>
<summary>Answer</summary>

Give `print` three values; it puts one space between each:

```python
import demplan
print("demplan", "version", demplan.core_version())
```

```text
demplan version 0.1.1
```

</details>

## Next

[Tutorial: First run](Tutorial-First-Run).

If a step on this page failed, or you want to update demplan or build it from source, see
[Updating and troubleshooting](Tutorial-Updating-And-Troubleshooting).
