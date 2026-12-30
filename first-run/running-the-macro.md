---
description: Start Fuzzy Macro on macOS or Windows, and what to check first.
---

# Running the Macro

**Before you start the macro, make sure you have done the following things:**

* Make sure Roblox is in full-screen when running the macro
* Make sure to disconnect any external monitors. They _may_ not work with the macro (only applies to laptops/MacBooks)
* Make sure Roblox is on your main monitor (It is the one with the "1" when in display settings on Windows)
* With **Always Rejoin** on (the default), the macro rejoins and claims a hive for you. With it off, claim a hive first and set **Hive Slot** (1.5.0)
* Pick a macro mode in the bar at the top (Normal, Alt, Field, Quest, Bug Run, Boost or Resources). See [Macro modes and task order](../using-the-macro/macro-modes.md)

## Fuzzy Macro Launcher (recommended)

Open the [Fuzzy Macro Launcher](../launcher/fuzzy-macro-launcher.md), select your instance, and press **Launch**.

If you installed with the command-line installer instead of the launcher, follow the steps for your operating system below.

## macOS:

Double-click **Fuzzy Macro Shortcut** on your Desktop, or `run_macro.command` in the macro folder.

{% hint style="warning" %}
**IMPORTANT:** The `run_macro.command` file has to stay in the macro folder. Moving it outside the folder will cause the macro to break.
{% endhint %}

![](../.gitbook/assets/first-run/macro-folder.png)

#### Permission check

When you press Start, the macro checks that Terminal has Accessibility and Screen & System Audio Recording access. If one is missing, macOS asks you for it. Allow it, then start the macro again. See [Terminal Permissions](../setup/terminal-permissions.md).

If macOS won't open `run_macro.command`, see [The macro won't open](../troubleshooting/macro-wont-open.md).

## Windows:

Double-click **Fuzzy Macro** on your Desktop, or the `run_macro.bat` file in the macro folder, and it should open up a new window. Versions before 1.5.2 also ask for administrator rights, so choose **Yes** there.

If the macro says that Roblox is running as administrator, close Roblox and start the macro again. If you always run Roblox as administrator, right-click `run_macro.bat` and choose **Run as administrator**.

{% hint style="success" %}
That's all the steps you need for now. If you need help or have any questions, please visit the Discord server: [https://discord.gg/rGRVG8Rpsb](https://discord.gg/rGRVG8Rpsb)
{% endhint %}

If something goes wrong, see [Troubleshooting and getting support](../troubleshooting/getting-support.md).
