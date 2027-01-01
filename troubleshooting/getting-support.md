---
description: Export a debug folder when asking for help with Fuzzy Macro, and fix permission problems.
---

# Troubleshooting and getting support

## Export a debug folder

When you ask for help, send a debug folder. It saves the back-and-forth of asking for each piece separately.

1. Open the **Config** tab.
2. Open **Updates & Support** (before 1.5.1, **App Settings**) and find **Export Debug**.
3. Click **Export Debug Folder**. A zip file downloads.
4. Send the zip in the support channel.

The zip holds:

* your exported profile
* the recent log lines
* system info: macOS version, chip (Apple silicon or Intel), Python version, and macro version
* your last performance diagnostics result (1.5.0), if you recorded one
* recent failure recordings in `failures/` (the last 30 seconds of game screenshots, keys and messages before the macro got lost, stuck, died, or failed a planter/hive check)

Webhook links, Discord bot token, and private server links are blanked in the exported profile. The recent log lines are not blanked: if you use screen streaming, they can include the stream link, which lets others watch until the stream stops. The screenshots in `failures/` capture the Roblox window and can show Roblox usernames and in-game chat — check or remove the `failures/` folder inside the zip before sharing if you do not want those visible.

If the macro crashed, also click **Open Log Folder** in the same section and send `errors.log`. It records the crash with its stack trace.

## Record performance diagnostics (1.5.0)

If Fuzzy Macro is slow or uses a lot of memory, record how much CPU and memory it uses. The result stays on your computer and holds no screenshots or personal details.

1. Start the macro, so the recording measures it running.
2. Go to **Config → Updates & Support → Performance Diagnostics**.
3. Pick a **Session Length** of 2, 5 or 10 minutes.
4. To include how long screen captures take and how many fail, turn on **Time Screen Captures**.
5. Press **Start Recording**. It ends early if the macro stops or you close Fuzzy Macro.
6. Press **Copy** or **Save to File**, then send the result in the support channel.

A new recording replaces the last one. **Clear Result** deletes it.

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
