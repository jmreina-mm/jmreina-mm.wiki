Persistence & config for reliable dev -

_Will this installation of pip and pyinstaller persist overnight and reboots of this machine while I am working at Mercury Marine? What is the risk their IT may reset it and lose these installations/_

**Copilot said:**

Great question, Justin—this is important to understand before you rely on these tools for your workflow.

## ✅ Will pip and PyInstaller persist across reboots?

Yes, under normal circumstances:

pip and any packages you installed (including PyInstaller) are stored in your user profile:
C:\Users\<YourUser>\AppData\Roaming\Python\Python311\site-packages
This location is not wiped on reboot. So if you restart your laptop tonight, everything should still work tomorrow.

## ✅ What could cause them to disappear?

Corporate IT policies can override this in a few scenarios:

Profile reset or cleanup scripts: Some companies run scripts that clear user-installed software periodically.
Endpoint management tools (e.g., SCCM, Intune): They can enforce a “baseline” image and remove anything outside approved software lists.
Disk cleanup or roaming profile refresh: If your profile is reset or synced incorrectly, user-installed packages could vanish.

## ✅ Risk level at Mercury Marine (Brunswick environment)

Most Brunswick-managed laptops allow user-level Python installs for development.
It’s rare for IT to wipe AppData\Roaming unless there’s a compliance reset or reimage.
If your machine is reimaged or migrated to a new device, you’ll lose these installs.

## ✅ How to protect your setup

Use a virtual environment in your project folder:

py -m venv venv
venv\Scripts\activate
pip install pyinstaller
This keeps everything self-contained in your project directory. Even if IT wipes global user packages, your venv survives as long as your project folder does.

Backup requirements:

pip freeze > requirements.txt
If you ever need to rebuild:

pip install -r requirements.txt
Keep a quick-start script:

A .bat file that creates venv and installs dependencies.
Example:



BAT
py -m venv venv
call venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
Optional: Portable Python:

If IT wipes installs often, we can set up a portable Python + PyInstaller bundle in your project folder.

&nbsp; 

&nbsp;

&nbsp;

&nbsp;

[[Python]] | [[Software|Software Support]]