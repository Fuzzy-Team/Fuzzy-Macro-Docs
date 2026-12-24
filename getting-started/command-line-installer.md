---
description: Install Fuzzy Macro on macOS or Windows from a terminal, without the Fuzzy Macro Launcher.
---

# Command-line installer

Use this page to install Fuzzy Macro from a terminal, without the launcher. If you want the launcher instead, see [How to Install](how-to-install.md).

The installer puts Fuzzy Macro in a folder called `Fuzzy Macro` in your Downloads folder, sets up Python and adds a shortcut to your Desktop. If that folder already exists, the installer keeps your profiles, patterns and data and moves the old folder to the Trash or Recycle Bin.

## Video tutorial

### macOS

{% embed url="https://youtu.be/hTA_DSBkfnk" %}

### Windows

Coming soon...

## macOS

You need macOS 13 or newer on Apple silicon, or macOS 10.12 or newer on Intel.

### Run the installer

1. Open **Terminal** from Applications > Utilities.
2. Paste this command and press Return:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)"
```

This installs the latest release. To get the newest beta instead, add `_ beta` to the end of the command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)" _ beta
```

### Allow Terminal permissions

At the end, the installer opens System Settings four times. Each time, turn on **Terminal**, then press **Continue** in the installer's message. If Terminal isn't listed, add it with **+**.

1. **Full Disk Access**
2. **Accessibility.** On macOS 27.0 to 27.2 it's called **Device Control and Data Access**. On macOS 27.3 and later it's **System & App Protection Override**, where you also need to open Terminal's entry, add Roblox and set it to **Always**.
3. **Screen Recording**
4. **Input Monitoring**

See [Terminal Permissions](../setup/terminal-permissions.md) if you need to check these later.

### Open the macro

Double-click **Fuzzy Macro Shortcut** on your Desktop. If macOS won't open it, see [The macro won't open](../troubleshooting/macro-wont-open.md).

## Windows (beta)

### Run the installer

1. Right-click the Start button and open **Terminal (Admin)** or **Windows PowerShell (Admin)**.
2. Paste this command and press Enter:

```ps1
& ([ScriptBlock]::Create((irm "https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/windows/install.ps1"))) main
```

3. A second window opens to install Python and the libraries. Wait for it to finish.

The `main` at the end installs the latest code, which can be newer than the latest release. Change it to `stable` for the latest release or `beta` for the newest beta.

### Open the macro

Double-click **Fuzzy Macro** on your Desktop and allow the administrator prompt. The macro needs it to control your keyboard and mouse.

## If the install fails

Fix the error the installer shows and run the command again. See [Install and Python errors](../troubleshooting/install-errors.md) for common ones.

## Next steps

Set up [your display](../setup/display-settings.md) and [Roblox](../setup/roblox-settings.md). On macOS, also set up [your keyboard](../setup/keyboard-settings.md) and [Roblox scaling](../setup/enable-roblox-scaling.md), and [turn off Game Mode](../setup/disable-game-mode.md). Then check your [Important settings](../first-run/important-settings.md) and follow [Running the Macro](../first-run/running-the-macro.md).
