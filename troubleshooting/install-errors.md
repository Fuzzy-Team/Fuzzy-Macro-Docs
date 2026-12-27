---
description: Fix missing Python modules, failed library installs, blocked scripts and installer errors.
---

# Install and Python errors

If you use the [Fuzzy Macro Launcher](../launcher/fuzzy-macro-launcher.md), try **Repair** in the instance's **...** menu first. The steps below are for the command-line installer.

## Windows Defender flags the launcher as a trojan

Defender may remove `Fuzzy Macro Launcher.exe` when you download or open it. Microsoft checked version 0.9.2 and confirmed it was a false alarm, but Defender needs an update to stop flagging it.

1. Open **Windows Security > Virus & threat protection**.
2. Under **Virus & threat protection updates**, press **Protection updates**, then **Check for updates**.
3. Download the launcher again from the [releases page](https://github.com/Fuzzy-Team/Fuzzy-Macro-Launcher/releases/latest) and install it.

If Defender still flags it, leave it blocked and keep Defender on. Install with the Windows command on the [command-line installer](../getting-started/command-line-installer.md) page instead, which doesn't use the launcher.

## No module named ...

Update to the latest version, then double-click `install_dependencies.command` in the macro folder (`install_dependencies.bat` on Windows). For `No module named easyocr`, you need 1.5.0 or later.

If a module is still missing, or it happens after an update mixed old and new files, do a clean install into a new folder.

## "Libraries failed" on macOS 10.12 to 10.14

Run this in Terminal, then start the macro again:

```bash
~/fuzzy-macro-env/bin/python -m pip install "urllib3<2"
```

## macOS says a .command file can't be verified

See [The macro won't open](macro-wont-open.md). If you still can't open the files, remove the quarantine flag from the macro folder. Type the command below, drag the folder onto the Terminal window, then press Return. Only do this for a download from the official Fuzzy Macro releases or installer.

```bash
xattr -dr com.apple.quarantine 
```

## The installer can't fetch the release

`Failed to fetch non-prerelease tag` with a 403 error has been caused by Cloudflare WARP. Turn WARP off and run the installer again.

## Still stuck on macOS

Move the `fuzzy-macro-env` folder in your home folder to the Trash, then run the installer again. It builds a fresh one.
