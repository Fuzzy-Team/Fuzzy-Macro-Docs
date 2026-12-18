---
description: Install the Fuzzy Macro Launcher on macOS or Windows, grant its permissions, and manage your Fuzzy Macro installs from one window.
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

## Run and manage an instance

Pick an instance on the left to see its version, a **Launch** button and its log. Use **Change Version** to switch to another release.

The **...** menu has everything else:

- **Open Folder**, **Health Check** and **Run History**
- **Schedule**, to run the macro at set times
- **Copy Start Link**
- **Change Version**, **Update from a Commit** and **Go Back** to the version you had before
- **Repair**, **Duplicate**, **Back Up**, **Rename** and **Remove**

![An instance with its ... menu open](../.gitbook/assets/launcher-instance-menu.png)

{% hint style="info" %}
**Update from a Commit** installs an unreleased build from GitHub. Commits aren't releases, so they can be unfinished. Your profiles and patterns are kept.
{% endhint %}

## Settings

| Setting | What it does |
| --- | --- |
| Check for Updates | Checks for a newer launcher. It also checks each time it opens. |
| Show status in the menu bar | Shows whether the macro is running, and launches it without opening the window |
| Open at startup | Opens the launcher when you log in, so schedules still run after a restart |
| Stay open in the background | Keeps Remote and schedules running when you close the window. Reopen it from the Dock. |
| Restart the macro if it crashes | Starts it again 10 seconds after it stops with an error, up to 3 times an hour |
| Notifications | Tells you when the macro stops with an error and when updates are out |

![Launcher settings](../.gitbook/assets/launcher-settings.png)

## Remote Access

The **Remote Access** tab links this computer and all of its instances to Fuzzy Remote so you can control and watch the macro from your phone or another computer. See [Fuzzy Remote](fuzzy-remote.md) for setup.
