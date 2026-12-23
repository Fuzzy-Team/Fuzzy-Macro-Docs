---
description: Install Fuzzy Macro on macOS or Windows from a terminal, without the Fuzzy Macro Launcher.
---

# Command-line installer

If you prefer not to use the launcher, you can still install Fuzzy Macro from a terminal.

## macOS

The installer needs macOS 13 or newer on Apple silicon Macs, and macOS 10.12 or newer on Intel Macs.

To install, open Terminal and paste this command.

Command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)"
```

## Windows (beta)

Open up PowerShell (as Administrator) and paste this command:

```ps1
& ([ScriptBlock]::Create((irm "https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/windows/install.ps1"))) stable
```

{% hint style="success" %}
If the installer stops with an error, fix the error it shows and run the command again. On macOS, also set up [Terminal Permissions](../setup/terminal-permissions.md).
{% endhint %}
