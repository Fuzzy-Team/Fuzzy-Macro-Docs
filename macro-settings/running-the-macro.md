---
description: Start Fuzzy Macro on macOS or Windows, what to check first, and how to fix errors when it won't open.
---

# Running the Macro

**Before you start the macro, make sure you have done the following things:**

* Make sure Roblox is in full-screen when running the macro
* Make sure to disconnect any external monitors. They _may_ not work with the macro (only applies to laptops/MacBooks)
* Make sure Roblox is on your main monitor (It is the one with the "1" when in display settings on Windows)
* Claim a hive before starting the macro
* Pick a macro mode on the Home tab (Normal, Alt, Field, Quest, Bug Run, Boost, Resources or Vic Hop)

## Fuzzy Macro Launcher (recommended)

Open the [Fuzzy Macro Launcher](../launcher-and-remote/fuzzy-macro-launcher.md), select your instance, and press **Launch**.

If you installed with the command-line installer instead of the launcher, follow the steps for your operating system below.

## macOS:

{% hint style="warning" %}
**IMPORTANT:** The `run_macro.command` The file has to stay in the macro folder. Moving it outside the folder will cause the macro to break.
{% endhint %}

![](../.gitbook/assets/image)

#### Permission check

When you press Start, the macro checks that Terminal has Accessibility and Screen & System Audio Recording access. If one is missing, macOS asks you for it. Allow it, then start the macro again. See [Terminal Permissions](../common-fixes/terminal-permissions.md).

#### Errors when opening the macro

There are mainly two different errors:

**Error: Unidentified Developer**

![](<../.gitbook/assets/image (1)>)

To fix this, right-click `run_macro.command` and press Open.

**Error: Could not verify it is free of malware**

![](<../.gitbook/assets/image (2)>)

{% stepper %}
{% step %}
### Open anyway

Go to System Settings -> Privacy and Security -> scroll all the way down -> click "Open Anyway" for `run_macro.command`.
{% endstep %}
{% endstepper %}

## Windows:

Double-click on the `run_macro.bat` file, and it should open up a new window; it will then ask for administration privileges (Needed so the macro can control your keyboard + mouse):\
![](../.gitbook/assets/image.png)

> Example image from: top-password.com



{% hint style="success" %}
That's all the steps you need for now. If you need help or have any questions, please visit the Discord server: [https://discord.gg/c4XM7XJjrP](https://discord.gg/c4XM7XJjrP)
{% endhint %}
