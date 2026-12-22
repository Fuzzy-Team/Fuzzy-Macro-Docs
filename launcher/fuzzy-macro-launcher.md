---
description: Install the Fuzzy Macro Launcher on macOS or Windows and grant its permissions.
---

# Fuzzy Macro Launcher

The launcher installs, updates and runs Fuzzy Macro. Think of it as a Minecraft launcher for Fuzzy Macro. Each copy of the macro on your computer shows up as an instance, and you can launch, schedule, update, repair or back up each one from the same window.

You need launcher 0.7.3 or newer for everything on this page.

## Download

1. Open the [Fuzzy Macro Launcher releases](https://github.com/Fuzzy-Team/Fuzzy-Macro-Launcher/releases).
2. Download `Fuzzy-Macro-Launcher-<version>-macOS.zip` or `Fuzzy-Macro-Launcher-<version>-Windows.zip`.
3. Double-click the zip to unpack it, then open Fuzzy Macro Launcher.

## Open it the first time (macOS)

macOS blocks the launcher the first time you open it. This is expected. Press **Done**.

![macOS says Fuzzy Macro Launcher.app was not opened](../.gitbook/assets/launcher-gatekeeper.png)

1. Open **System Settings > Privacy & Security**.
2. Scroll down to **Security**. Next to "Fuzzy Macro Launcher.app was blocked to protect your Mac", press **Open Anyway**.
3. Press **Open Anyway** again in the prompt and enter your password.

![Open Anyway in Privacy & Security](../.gitbook/assets/launcher-open-anyway.png)

## Set up permissions

On first launch the launcher walks you through the permissions Fuzzy Macro needs. Allow each one until it shows **Allowed**, then press **Done**.

| Permission | Required | What it's for |
| --- | --- | --- |
| Device Control and Data Access | Yes | Pressing keys and clicking in Roblox |
| Screen & System Audio Recording | Yes | Seeing what's on screen |
| Input Monitoring | No | Hotkeys while Roblox is in front |
| Files & Folders | No | Opening the Fuzzy Macro window in Google Chrome |

![The Set up screen with every permission allowed](../.gitbook/assets/launcher-setup.png)

The launcher then looks for copies of Fuzzy Macro on your computer and lists them under **Instances**. If you don't have one yet, press **New Instance** to install Fuzzy Macro, or add a copy you already have from the **+** menu.

![No instances yet, with the New Instance button](../.gitbook/assets/launcher-no-instances.png)

You can reopen this screen any time from **Settings > Setup > Open Setup**.

Next: [manage your instances](managing-instances.md).
