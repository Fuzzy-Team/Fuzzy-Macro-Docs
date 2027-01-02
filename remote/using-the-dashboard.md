---
description: Start and stop the macro, watch streams, read logs and compare reports on the Fuzzy Remote dashboard.
---

# Using the dashboard

Pair a computer first. See [Fuzzy Remote](fuzzy-remote.md).

## Overview

Overview totals honey earned, honey per hour, macro time and how many profiles are running across every computer you've paired. Below that is each computer with its profiles and the latest activity.

![Overview with one profile running](../.gitbook/assets/remote/overview.png)

The button on each profile changes with its state:

- **Launch** opens Fuzzy Macro when it's closed. The launcher on that computer does the opening.
- **Start** starts the macro once it's open.
- **Pause** and **Stop** show while it runs.

Each computer runs one profile at a time. While one is open, the others on that computer say "Close Macro to switch profiles".

The **...** menu edits the profile. While the macro is open it also jumps to that profile's reports, stream or activity, and can close the macro.

While the macro runs, the profile shows its **Pause** and **Stop** buttons and what it's doing, such as "gather · pine tree" or "travelling · hive". Use **Search profiles** to find one when you have a lot.

## Change settings

These buttons show on the open instance when **Allow remote controls** is on.

**Configure** changes which profile is loaded, the gather rotation, boosted field gathering, collect and booster toggles, mob toggles and balloon converting.

**Macro settings** replaces it when you also allow full settings and the instance runs Fuzzy Macro 1.5.0. It shows the macro's own pages. Webhook, bot, private server link and password settings are left out, and you can't run updates, delete or import profiles or start tools that send input.

You can read settings at any time, but only change them while the macro is stopped and no tool is running.

## Switch instance or install updates

**Switch instance** closes the open instance and opens another one on the same computer.

The dashboard tells you when a newer launcher is out. It can install it for you while the macro is closed. Very old launchers need one update on the computer first.

When a newer Fuzzy Macro is out, the profile says so and shows **Update Macro**. Close the macro first, then press it. The launcher installs the newest version, or the newest beta if that instance uses betas. Your profiles and patterns are kept, and the macro stays closed until you press **Launch**. This needs **Allow remote controls** and a launcher newer than 0.9.2.

If the instance has **Keep Running** on, turn it off in the launcher before you update.

## Activity

Activity is a live feed of the macro's logs, like the Discord webhook. Pick one instance or all of them, and search the feed. Searching "stream", for example, shows only stream messages.

This needs **Show recent Macro logs to owner** turned on in the launcher.

![The Activity feed](../.gitbook/assets/remote/activity.png)

## Reports

Reports are interactive versions of the hourly and session reports. Choose **Hourly** or **Session** at the top. They refresh about every 15 seconds and show:

- Honey earned, hourly average, current honey and session time
- Honey per second and backpack fill over time
- How the time split between gathering, converting and other tasks
- Bosses, bugs, vicious bees, quests and disconnects

![A live session report](../.gitbook/assets/remote/reports.png)

Further down is buff uptime. Click a buff to show or hide it, and hover over a point to see every buff that was active then.

![Buff uptime with a hover readout](../.gitbook/assets/remote/reports-buffs.png)

Drag across a graph to zoom, and use the arrow keys to move the readout. **Export CSV** and **Export JSON** download the data.

**Compare** overlays up to five sessions or hours on the same graphs, or shows two side by side. Fuzzy Macro keeps your last 10 sessions and 24 hours by default. To keep more, change **Past Sessions to Keep** and **Past Hours to Keep** in **Config → Reports**. 0 keeps them all.

![Comparing two sessions](../.gitbook/assets/remote/reports-compare.png)

A new session shows "No report data yet" until it has collected a few minutes of samples.

## Streams

Streams shows a blurred preview of each instance's stream. Click it to watch live, or press **Fullscreen**. Expect a little lag.

You can also **Disable stream**, **Hide stream**, or **Rotate viewing link** to replace the stream link so the old one stops working.

![Watching a live stream](../.gitbook/assets/remote/streams.jpg)

## Devices

Devices lists every paired computer with its profiles. Each profile shows its status, launcher version and what it shares, with **Details** and **Edit** to manage it. To change what a computer shares or who can view it, use **Remote Access** in the launcher.

**Disconnect computer** unpairs that computer and removes all of its profiles from the dashboard. Pair it again to bring them back.

If a profile's macro is too old, it shows "Macro update available" and some features stay off until you update, such as task details and rotating the stream link.

![The Devices page](../.gitbook/assets/remote/devices.png)
