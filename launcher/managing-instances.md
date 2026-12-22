---
description: Launch, schedule, update, repair and back up Fuzzy Macro instances, and change launcher settings.
---

# Managing instances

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

The **Remote Access** tab links this computer and all of its instances to Fuzzy Remote so you can control and watch the macro from your phone or another computer. See [Fuzzy Remote](../remote/fuzzy-remote.md) for setup.
