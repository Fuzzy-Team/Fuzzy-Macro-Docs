---
description: Install Fuzzy Macro on macOS or Windows using the Fuzzy Macro Launcher (recommended), or with the command-line installer.
---

# How to Install

{% hint style="danger" %}
Guide for migrating from Existance macro (macOS) has been moved to here: [https://fuzzy-team.gitbook.io/fuzzy-macro/getting-started/migrating-from-existance-macro](https://fuzzy-team.gitbook.io/fuzzy-macro/getting-started/migrating-from-existance-macro)
{% endhint %}

## Fuzzy Macro Launcher (recommended)

The [Fuzzy Macro Launcher](../launcher-and-remote/fuzzy-macro-launcher.md) is the easiest way to install, update, and run Fuzzy Macro on macOS and Windows. It also handles permissions, schedules, repairs, backups, and multiple instances from one window.

1. Open the [Fuzzy Macro Launcher releases](https://github.com/Fuzzy-Team/Fuzzy-Macro-Launcher/releases).
2. Download `Fuzzy-Macro-Launcher-<version>-macOS.zip` or `Fuzzy-Macro-Launcher-<version>-Windows.zip`.
3. Double-click the zip to unpack it, then open **Fuzzy Macro Launcher**.
4. On macOS, if it is blocked the first time you open it, press **Done**, open **System Settings > Privacy & Security**, scroll to **Security**, and press **Open Anyway** (twice, then enter your password).
5. Follow the setup screen to grant the required permissions.
6. Press **New Instance** to install Fuzzy Macro, or add an existing copy from the **+** menu.

See the [Fuzzy Macro Launcher guide](../launcher-and-remote/fuzzy-macro-launcher.md) for screenshots and full details.

## Command-line installer (alternative)

If you prefer not to use the launcher, you can still install Fuzzy Macro from a terminal.

### macOS

The installer works on macOS 10.12 and newer, on both Apple silicon and Intel Macs.

To install, open Terminal and paste this command.

Command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)"
```

### Windows (beta)

Open up PowerShell (as Administrator) and paste this command:

```ps1
& ([ScriptBlock]::Create((irm "https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/windows/install.ps1"))) main
```

{% hint style="success" %}
After installing, go through the remaining pages; all pages before the Discord setup section are mandatory. If you used the command-line installer and it stops with an error, fix the error it shows and run the command again. **The rest of the pages do not need to be done if you have used Existance Macro previously.**
{% endhint %}

