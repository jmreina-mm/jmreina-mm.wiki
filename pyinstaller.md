Sometimes pip gets hairy, this works for me - 

# Install

## Check pip
* user install is fine on corporate devices):

BATpy -m pip --versionShow more lines

## Upgrade pip:

BATpy -m pip install --upgrade pip``Show more lines

## Install PyInstaller (user mode):

BATpy -m pip install pyinstallerShow more lines

## Verify PyInstaller (two ways—use either):

BATpy -m PyInstaller --versionShow more lines
or (direct exe in your user Scripts folder):
BAT"%AppData%\Python\Python311\Scripts\pyinstaller.exeShow more lines

On managed devices, pip installs scripts to
C:\Users\<YOU>\AppData\Roaming\Python\Python311\Scripts
That folder isn’t on PATH, which is OK—use py -m PyInstaller or the full path as above.


# ✅ Recommended (per‑project virtual environment)
This keeps dependencies isolated and avoids policy conflicts:
BATcd C:\Users\JREINA\your-project-folderpy -m venv venvvenv\Scripts\activatepip install --upgrade pippippip install pyinstallerShow more lines

## Build an EXE from your script
BATpyinstaller --onefile your_script.py``Show more lines
Outputs will be under:
dist\your_script.exe
build\...
your_script.spec


Since your PATH is locked down, running inside the activated venv is the smoothest: venv\Scripts\pyinstaller.exe will be directly available.


# 🧪 Quick sanity check
Run these and paste the output if anything looks off:
BATpy --versionpy -m pip --versionpy -m pip show pyinstallerpy -m PyInstaller --versionShow more lines

# Common gotchas (and fixes)

Still in REPL?
Prompt shows >>>. Use exit() or Ctrl+Z then Enter to return to the terminal.


Permission warnings like “site‑packages not writeable”:
Expected on corporate images—pip automatically switches to user installs. That’s fine.


pyinstaller: command not found after install:
Use the module form: py -m PyInstaller --version
or call the full script path:
"%AppData%\Python\Python311\Scripts\pyinstaller.exe" --version


Antivirus/Endpoint Protection blocks EXE output:
If your build succeeds but EXE vanishes/quarantines, we can add --noupx or adjust build options; worst case, request an exception via IT.
Example:
BATpyinstaller --onefile --noupx your_script.py``Show more lines


&nbsp; 

&nbsp;

&nbsp;

&nbsp;

[[Python]] | [[Software|Software Support]]