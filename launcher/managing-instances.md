---
description: Add, launch, schedule, update, repair and back up Fuzzy Macro instances, read their logs and change launcher settings.
---

# Managing instances

## Add an instance

Press **New Instance** to install a version of Fuzzy Macro. Turn on **Include betas** to see beta releases. The **+** menu also has **Add Existing…**, for a Fuzzy Macro folder you already have, and **Restore a Backup…**. On macOS it also has **Migrate Existance Macro…**. See [Migrating from Existance Macro](../getting-started/migrating-from-existance-macro.md).

## Run and manage an instance

Pick an instance on the left to see its version, a **Launch** button and its log. Use **Change Version** to switch to another release.

The **...** menu has everything else:

- **Open Folder**, **Health Check** and **Run History**
- **Schedule**, to run the macro at set times
- **Copy Start Link**
- **Change Version**, **Update from a Commit** and **Go Back** to the version you had before
- **Repair**, **Duplicate**, **Back Up** and **Rename**
- **Remove**, which stops listing the instance and leaves its folder, or **Delete**, which moves its files to the Trash

Only one instance can run at a time.

![An instance with its ... menu open](../.gitbook/assets/launcher/instance-menu.png)

{% hint style="info" %}
**Update from a Commit** installs an unreleased build from GitHub. Commits aren't releases, so they can be unfinished. Your profiles and patterns are kept.
{% endhint %}

## Schedule

**Schedule** starts Fuzzy Macro at one time and closes it at another, every day. The launcher has to be open, so turn on **Open at startup** and **Stay open in the background** if you rely on it. **Update before starting** installs the newest version first. If that fails, it starts the one you have.

**Copy Start Link** gives you a link that launches the instance. Open it from Shortcuts, Terminal or a Stream Deck.

## Logs and problems

The log under each instance can be searched or cut down to **Errors only**. You can also copy it, save it or clear it.

**Health Check** looks at permissions, Roblox, the Python environment, disk space and the macro's files. Press **Copy Report** and paste it into your support message. **Export Debug…** saves a debug folder to attach as well. See [Getting support](../troubleshooting/getting-support.md).

**Repair** has two choices. **Repair Install** puts the version's files back and keeps your profiles and patterns. **Repair Environment** replaces the Python environment in `fuzzy-macro-env`, which every instance and `run_macro` share. If the download fails, you keep the one you have.

## Settings

| Setting | What it does |
| --- | --- |
| Check for Updates | Checks for a newer launcher. It also checks each time it opens. |
| Show status in the menu bar (notification area on Windows) | Shows whether the macro is running, and launches it without opening the window |
| Open at startup | Opens the launcher when you log in, so schedules still run after a restart |
| Stay open in the background | Keeps Remote and schedules running when you close the window. Reopen it from the menu bar, or the tray on Windows. |
| Open Fuzzy Macro in a launcher window | Opens Fuzzy Macro in its own window instead of your browser. See [Launcher window](#launcher-window). |
| Restart the macro if it crashes | Starts it again 10 seconds after it stops with an error, up to 3 times an hour |
| Notifications | Tells you when the macro stops with an error and when updates are out |
| Setup | Reopens permissions and the search for copies of Fuzzy Macro |
| Launcher folder, Python environment | Opens those folders |

![Launcher settings](../.gitbook/assets/launcher/settings.png)

## Launcher window

Fuzzy Macro normally opens in Google Chrome or another browser on your computer. To give it a window of its own, turn on **Settings > Open Fuzzy Macro in a launcher window**, then launch your instance again. It's off by default.

You need launcher 0.9.0 or newer. On a Mac, you also need macOS 13 or later.

From launcher 0.9.2, the **Open** button on the **Interactive Report** card on the Home tab opens the report in a launcher window too. The report stays open until you close it, even after you close Fuzzy Macro. The guide buttons still open in your browser.

The first launch downloads Chromium, which takes up about 250 MB on a Mac. Later launches reuse it. If the download fails, Fuzzy Macro opens in your usual browser and the instance's log says why.

**macOS:** while the Fuzzy Macro window is open, it has the only Dock icon and the launcher moves to the menu bar. To get back to the launcher, click its status in the menu bar and choose **Show Launcher**. It returns to the Dock when you close the Fuzzy Macro window. The mini window doesn't use the launcher window on a Mac.

**Windows:** the mini window uses the launcher window too. Restart the launcher after you change this setting so both share one taskbar button. If you pinned the launcher to the taskbar, it may show as a second button next to the pin.

## Remote Access

The **Remote Access** tab links this computer and all of its instances to Fuzzy Remote so you can control and watch the macro from your phone or another computer. See [Fuzzy Remote](../remote/fuzzy-remote.md) for setup.
