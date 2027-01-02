---
description: Reinstall Fuzzy Macro without losing your profiles, patterns or data. Useful for undoing a buggy beta update.
---

# Reinstall macro

If your version has the [Testing Library](../using-the-macro/updates.md#if-fuzzy-wont-open), try **Disable All Tests** or **Restore Last Working Version** first. Both work even when the macro won’t open. The commit and version controls below are for older installations.

## Fuzzy Macro Launcher (recommended)

If you use the [Fuzzy Macro Launcher](../launcher/fuzzy-macro-launcher.md), select your instance and open its **...** menu:

* **Repair** to repair the instance
* **Change Version** or **Go Back** to switch to another release or return to the version you had before
* **Update from a Commit** to install a specific commit from GitHub (keeps your profiles and patterns)

## Command-line installer (alternative)

### macOS

Running the installer again reinstalls the macro. Your profiles, patterns and data are kept, and the old folder goes to the Trash.

Open Terminal and paste this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)"
```

#### Macro is not in Downloads

The installer reinstalls the macro in your Downloads folder. If your Fuzzy Macro folder is somewhere else, use the migrate command instead. It asks you to pick your macro folder.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/migrate_from_existance.command)"
```

{% hint style="warning" %}
**PLEASE make sure you select the folder of your old macro folder when prompted by Finder.**
{% endhint %}

#### Reinstall old version

If you need to, for whatever reason, reinstall an old version, you can run this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/update_from_commit.command)"
```

And then provide a commit ID/beta tester ID to roll back your macro to that version. You can get a tester ID from the Discord server.

### Windows

Open PowerShell (as Administrator) and run the installer again. It keeps your profiles, patterns and data, and sends the old folder to the Recycle Bin.

```ps1
& ([ScriptBlock]::Create((irm "https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/windows/install.ps1"))) stable
```
