---
description: Export a debug folder when asking for help with Fuzzy Macro, and fix permission problems.
---

# Troubleshooting and getting support

## Export a debug folder

When you ask for help, send a debug folder. It saves the back-and-forth of asking for each piece separately.

1. Open the **Config** tab.
2. Find **Export Debug**.
3. Click **Export Debug Folder**. A zip file downloads.
4. Send the zip in the support channel.

The zip holds:

* your exported profile
* the recent log lines
* system info: macOS version, chip (Apple silicon or Intel), Python version, and macro version

Webhook links, Discord bot token, and private server links are blanked in the exported profile, so the zip is safe to share.

If the macro crashed, also click **Open Log Folder** in the same section and send `errors.log`. It records the crash with its stack trace.

## Permission problems

If the macro will not start, or clicks and keys do nothing, reopen permission setup in the [Fuzzy Macro Launcher](../getting-started/how-to-install.md#allow-permissions-macos) (**Settings > Setup > Open Setup**). If you use the command-line installer, see [Terminal Permissions (macOS)](../setup/terminal-permissions.md).

## Other problems

* [The macro won't open](macro-wont-open.md)
* [Install and Python errors](install-errors.md)
* [Walking to the wrong place](wrong-place.md)
* [Gathering problems](gathering.md)
* [Planter problems](planters.md)
* [Report and stream problems](reports.md)
* [Rejoining and join errors](rejoining.md)
* [Importing a profile](../using-the-macro/importing-a-profile.md)
