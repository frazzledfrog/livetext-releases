# Mercury

Mercury adds a **Mercury** tab to Excel and PowerPoint, so figures in your slides stay linked to your spreadsheets.
(It was called **LiveText** before version 2.0. Installing Mercury replaces LiveText, and existing decks keep working.)

## Install

1. **[Download Mercury.zip](https://github.com/frazzledfrog/mercury-releases/releases/latest/download/Mercury.zip)**
2. Right-click the downloaded **Mercury.zip** → **Extract All** → **Extract**.
   (Opening the zip and double-clicking inside it doesn't work: it has to be extracted first.)
3. In the folder that opens, double-click **Install Mercury.cmd**. It's the only file you'll see; the others are
   hidden because the installer uses them. You don't need administrator rights.
4. If Windows asks whether to run it, click **Run** (or, in a blue **"Windows protected your PC"** box, **More info**,
   then **Run anyway**). That's expected for a new, unsigned file and doesn't mean anything is wrong with it.
5. A window shows the install, then says **Press any key to continue**. Press a key.
6. Start Excel and PowerPoint (or close and restart them if they were open). You'll see the new **Mercury** tab.

You don't need to close Office to install. Windows that are already open keep the old version until you restart them.
Installing copies Mercury into your user profile, so the extracted folder can be deleted afterwards (but keep it if you
may want to uninstall, see below).

## Updates

Once a day, PowerPoint checks for a new version. When there is one, it shows you the download link and copies it to the
clipboard. Install it the same way: download, extract, double-click **Install Mercury.cmd**.
You can also check yourself with **Mercury → Check for App Updates** in PowerPoint.

## Uninstall

Close Excel and PowerPoint. Then, in PowerShell, in the extracted Mercury folder:

```
powershell -ExecutionPolicy Bypass -File uninstall.ps1 -Channel Prod
```

If you installed with the old `Mercury-Setup.exe` or `LiveText-Setup.exe` (up to version 2.1): Windows
**Settings → Apps → Installed apps → Mercury → Uninstall**.

## Problems

- **No Mercury tab:** in Excel or PowerPoint, **File → Options → Add-ins**, set **Manage** to **COM Add-ins**, click
  **Go**, and tick **Mercury**. If it's listed under **Disabled Items** (same Manage box), enable it there.
- **Log file:** `%LOCALAPPDATA%\Mercury\log.txt` (its first lines show the version). Please attach it to any bug report.

---
This repository only holds the release downloads.
