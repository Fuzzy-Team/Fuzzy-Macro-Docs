---
description: Install Fuzzy Macro with one command on Windows, or with the Fuzzy Macro Launcher on macOS.
---

# How to Install

Coming from Existance Macro on macOS? Follow [Migrating from Existance Macro](migrating-from-existance-macro.md) instead.

* **Windows:** use the [install command](#windows).
* **macOS:** use the [Fuzzy Macro Launcher](#install-the-launcher). If you'd rather use a terminal, see the [command-line installer](command-line-installer.md#macos).

## Requirements

macOS 13 or newer on Apple silicon, macOS 10.12 or newer on Intel, or Windows 10 or newer.

## Windows

1. Right-click the Start button and open **Terminal (Admin)** or **Windows PowerShell (Admin)**.
2. Paste this command and press Enter:

```ps1
& ([ScriptBlock]::Create((irm "https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/windows/install.ps1"))) stable
```

3. A second window opens to install Python and the libraries. Wait for it to finish.
4. Double-click **Fuzzy Macro** on your Desktop and allow the administrator prompt. The macro needs it to control your keyboard and mouse.

Fuzzy Macro goes in a folder called `Fuzzy Macro` in your Downloads folder. If something fails, see [Install and Python errors](../troubleshooting/install-errors.md). When it opens, go to [Next steps](#next-steps).

### Launcher on Windows (optional)

{% hint style="warning" %}
Windows Defender may flag the launcher as a trojan and remove it. Microsoft checked version 0.9.2 and confirmed it was a false alarm. If it happens, [update Defender and download the launcher again](../troubleshooting/install-errors.md#windows-defender-flags-the-launcher-as-a-trojan). If it's still flagged, leave it blocked and use the install command above.
{% endhint %}

You need the launcher for [Fuzzy Remote](../remote/fuzzy-remote.md), schedules and managing several copies of the macro in one place. To get it, download `Fuzzy-Macro-Launcher-<version>-Windows-Setup.exe` from the [launcher releases](https://github.com/Fuzzy-Team/Fuzzy-Macro-Launcher/releases) and run it. It installs for your user account. Then [set up Fuzzy Macro](#set-up-fuzzy-macro) in it.

If SmartScreen says it doesn't recognize the app, press **More info**, then **Run anyway**. That is a different message from a Defender trojan alert.

## Install the launcher

These steps are for macOS.

1. Open the [Fuzzy Macro Launcher releases](https://github.com/Fuzzy-Team/Fuzzy-Macro-Launcher/releases).
2. Download `Fuzzy-Macro-Launcher-<version>-macOS.dmg`, open it and drag Fuzzy Macro Launcher onto Applications.
3. Open Fuzzy Macro Launcher.

You don't need the `.zip` files on that page. The launcher uses them to update itself.

### Open it the first time (macOS)

macOS blocks the launcher the first time you open it. This is expected. Press **Done**.

![macOS says Fuzzy Macro Launcher.app was not opened](../.gitbook/assets/launcher/gatekeeper.png)

1. Open **System Settings > Privacy & Security**.
2. Scroll down to **Security**. Next to "Fuzzy Macro Launcher.app was blocked to protect your Mac", press **Open Anyway**.
3. Press **Open Anyway** again in the prompt and enter your password.

![Open Anyway in Privacy & Security](../.gitbook/assets/launcher/open-anyway.png)

## Allow permissions (macOS)

On macOS, the first launch walks you through the permissions Fuzzy Macro needs. Allow each one until it shows **Allowed**, then press **Done**.

| Permission | Required | What it's for |
| --- | --- | --- |
| Accessibility (see below for its name on macOS 27) | Yes | Pressing keys and clicking in Roblox |
| Screen & System Audio Recording | Yes | Seeing what's on screen |
| Input Monitoring | No | Hotkeys while Roblox is in front |
| Files & Folders | No | Opening the Fuzzy Macro window in Google Chrome. Only listed if you have Chrome. |

macOS 27.0 to 27.2 calls the first one **Device Control and Data Access**.

![The Set up screen with every permission allowed](../.gitbook/assets/launcher/setup.png)

### macOS 27.3 and later

Here the first permission is **System & App Protection Override**, and you add it by hand:

1. In System Settings, scroll down and press **System & App Protection Override**.
2. Press **+** and choose Fuzzy Macro Launcher in Applications.
3. Press **Choose Apps**, then **+**, and choose Roblox.
4. Go back to Fuzzy Macro Launcher and change **Ask First** to **Always**.

The launcher can't tell whether it's set to **Always**. If macOS keeps asking you to **Allow Until Tomorrow**, change it in System Settings.

{% hint style="warning" %}
Fuzzy Macro 1.4.0 and older can't press keys or click on macOS 27.3 and later. Use 1.5.0 or newer.
{% endhint %}

## Set up Fuzzy Macro

These steps are for the launcher. If you used the Windows install command, skip to [Next steps](#next-steps).

The launcher keeps each copy of Fuzzy Macro as an instance. It looks for copies already on your computer and lists them under **Instances**. If yours is there, select it and press **Launch**. Otherwise, make a new one.

![No instances yet, with the New Instance button](../.gitbook/assets/launcher/no-instances.png)

1. Press **New Instance**.
2. Enter a name, or keep **Fuzzy Macro**.
3. Choose a version and press **Create**. Turn on **Include betas** only if you want beta releases.
4. Wait for the install to finish, then press **Launch**.

If you don't have the Python environment Fuzzy Macro needs, the launcher downloads it for you.

Have a Fuzzy Macro folder the launcher didn't find? Press **+** and choose **Add Existing…**.

## Next steps

{% hint style="success" %}
After installing, go through **Computer and Roblox Setup**, starting with [Display Settings](../setup/display-settings.md), then **First Run**, starting with [Important settings](../first-run/important-settings.md). **You can skip these if you have used Existance Macro previously.**
{% endhint %}
