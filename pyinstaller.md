Sometimes pip gets hairy, this works for me - 

# Install

## Check pip:
* user install is fine on corporate devices
```
py -m pip --version
```
## Upgrade pip:
```
py -m pip install --upgrade pip
```
## Install PyInstaller (user mode):
```
py -m pip install pyinstaller
```
## Verify PyInstaller (two ways—use either):
```
py -m PyInstaller --versionShow more lines
```
_or (direct exe in your user Scripts folder):_
```
"%AppData%\Python\Python311\Scripts\pyinstaller.exe
```

On managed devices, pip installs scripts to

C:\Users\<YOU>\AppData\Roaming\Python\Python311\Scripts
That folder isn’t on PATH, which is OK—use py -m PyInstaller or the full path as above.


# ✅ Recommended (per‑project virtual environment)

This keeps dependencies isolated and avoids policy conflicts:
```
cd C:\Users\JREINA\your-project-folder
py -m venv venv
venv\Scripts\activate

pip install --upgrade pip
pippip install pyinstallerShow more lines
```

## Build an EXE from your script
```
pyinstaller --onefile your_script.py
```

Outputs will be under:
```
dist\your_script.exe
build\...
your_script.spec
```

Since your PATH is locked down, running inside the activated venv is the smoothest: venv\Scripts\pyinstaller.exe will be directly available.


# 🧪 Quick sanity check
Run these and paste the output if anything looks off:
```
py --version
py -m pip --version
py -m pip show pyinstaller
py -m PyInstaller --version
```

# Common gotchas (and fixes)

* Still in REPL?
Prompt shows >>>. Use exit() or Ctrl+Z then Enter to return to the terminal.


* Permission warnings like “site‑packages not writeable”:
Expected on corporate images—pip automatically switches to user installs. That’s fine.


* pyinstaller: command not found after install:
Use the module form: py -m PyInstaller --version
or call the full script path:
```
"%AppData%\Python\Python311\Scripts\pyinstaller.exe" --version
```

* Antivirus/Endpoint Protection blocks EXE output:
If your build succeeds but EXE vanishes/quarantines, we can add --noupx or adjust build options; worst case, request an exception via IT.
Example:
```
pyinstaller --onefile --noupx your_script.py
```


&nbsp; 

&nbsp;

&nbsp;

&nbsp;

[[Python]] | [[Software|Software Support]]