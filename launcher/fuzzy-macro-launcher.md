---
description: What the Fuzzy Macro Launcher does and where to find each part of it.
---

# Fuzzy Macro Launcher

The launcher installs, updates and runs Fuzzy Macro. Think of it as a Minecraft launcher for Fuzzy Macro. Each copy of the macro on your computer shows up as an instance, and you can launch, schedule, update, repair or back up each one from the same window.

These pages describe launcher 0.9.2.

To get it, follow [How to Install](../getting-started/how-to-install.md#install-the-launcher) on macOS. On Windows, we recommend the [install command](../getting-started/how-to-install.md#windows) for new installs, because Windows Defender may flag the launcher. You can still [install the launcher on Windows](../getting-started/how-to-install.md#launcher-on-windows-optional).

## What's in the window

| Part | What you do there |
| --- | --- |
| **Instances** | Add, launch, update, schedule, repair and back up copies of Fuzzy Macro, and read their logs. See [Managing instances](managing-instances.md). |
| **Profiles** | Keep your settings the same across instances. See [Sharing profiles between instances](syncing-profiles.md). |
| **Remote Access** | Control and watch the macro from your phone or another computer. See [Fuzzy Remote](../remote/fuzzy-remote.md). |
| **Settings** | Launcher updates, startup, notifications and permissions. See [Settings](managing-instances.md#settings). |

Every instance uses the same Python environment, `fuzzy-macro-env`, which `run_macro` uses too.

On macOS, you can check or change [permissions](../getting-started/how-to-install.md#allow-permissions-macos) any time from **Settings > Setup > Open Setup**.
