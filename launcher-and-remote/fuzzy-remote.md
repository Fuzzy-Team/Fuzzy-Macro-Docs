---
description: Pair Fuzzy Macro with Fuzzy Remote to start, stop and watch the macro, read its logs and see live reports from a browser or phone.
---

# Fuzzy Remote

Fuzzy Remote is a web dashboard at [dashboard.fuzzymacro.com](https://dashboard.fuzzymacro.com). Once you pair a computer, you can start and stop the macro, watch its stream, read its logs and see live reports without touching your computer or using Discord commands. It works the same on your phone.

{% hint style="warning" %}
Fuzzy Remote is in beta and invite only. To get access, join the Discord and DM Logan. Slots are limited.
{% endhint %}

## What you need

- The [Fuzzy Macro Launcher](fuzzy-macro-launcher.md), version 0.7.4 or newer. Remote runs through the launcher, not Fuzzy Macro itself.
- Fuzzy Macro 1.4.1d or newer on the instances you want to control, so they can link up
- An invited account on the dashboard

You pair a whole computer, not one instance. Every instance in the launcher on that computer shows up on the dashboard, where they're called profiles, and they all share the same access settings.

## Choose what to share

1. In the launcher, open **Remote Access**.
2. Tick what the dashboard can see and do on this computer:
   - **Allow remote controls** lets you launch, start, pause and stop the macro.
   - **Show live stream to owner**
   - **Share interactive reports**
   - **Show recent Macro logs to owner** fills the Activity feed.
3. Optionally, add up to five Discord user IDs as read-only viewers. They can see status, and reports too if you tick **Let viewers read shared reports**.
4. Press **Save access**.

![The Remote Access tab in the launcher](../.gitbook/assets/launcher-remote-access.png)

## Pair the computer

1. In **Remote Access**, press **Pair Remote**.
2. Press **Open Dashboard** and sign in.

   ![The Pair this computer dialog in the launcher](../.gitbook/assets/launcher-pair-remote.png)

3. On the dashboard, open **Devices** and press **+ Pair computer**.
4. Complete the Cloudflare check and copy the one-time code. It expires after five minutes.

   ![Pair a computer on the dashboard](../.gitbook/assets/remote-pair-device.png)

5. Back in the launcher, paste the code into **Pairing code** and press **Pair**.
6. Close the dialog on the dashboard and refresh. The computer and all of its instances now show on the Devices page.

Pairing again replaces the computer's previous key. After you update the launcher, restart any open Macro instance so it picks up the new connection. Your current pairing keeps working. If you paired single instances with an older launcher, pair the computer again with a new code. The old pairings are removed.

## Overview

Overview totals honey earned, honey per hour, macro time and how many profiles are running across every computer you've paired. Below that is each computer with its profiles and the latest activity.

![Overview with one profile running](../.gitbook/assets/remote-overview.png)

The button on each profile changes with its state:

- **Launch** opens Fuzzy Macro when it's closed. The launcher on that computer does the opening.
- **Start** starts the macro once it's open.
- **Pause** and **Stop** show while it runs.

Each computer runs one profile at a time. While one is open, the others on that computer say "Close Macro to switch profiles".

The **...** menu edits the profile. While the macro is open it also jumps to that profile's reports, stream or activity, and can close the macro.

While the macro runs, the profile shows its **Pause** and **Stop** buttons and what it's doing, such as "gather · pine tree" or "travelling · hive". Use **Search profiles** to find one when you have a lot.

## Activity

Activity is a live feed of the macro's logs, like the Discord webhook. Pick one instance or all of them, and search the feed. Searching "stream", for example, shows only stream messages.

This needs **Show recent Macro logs to owner** turned on in the launcher.

![The Activity feed](../.gitbook/assets/remote-activity.png)

## Reports

Reports are interactive versions of the hourly and session reports. Choose **Hourly** or **Session** at the top. They refresh about every 15 seconds and show:

- Honey earned, hourly average, current honey and session time
- Honey per second and backpack fill over time
- How the time split between gathering, converting and other tasks
- Bosses, bugs, vicious bees, quests and disconnects

![A live session report](../.gitbook/assets/remote-reports.png)

Further down is buff uptime. Click a buff to show or hide it, and hover over a point to see every buff that was active then.

![Buff uptime with a hover readout](../.gitbook/assets/remote-reports-buffs.png)

Drag across a graph to zoom, and use the arrow keys to move the readout. **Export CSV** and **Export JSON** download the data.

**Compare** overlays up to five past sessions or hours on the same graphs, or shows them side by side. The dashboard keeps your last 10 sessions.

![Comparing two sessions](../.gitbook/assets/remote-reports-compare.png)

A new session shows "No report data yet" until it has collected a few minutes of samples.

## Streams

Streams shows a blurred preview of each instance's stream. Click it to watch live, or press **Fullscreen**. Expect a little lag.

You can also **Disable stream**, **Hide stream**, or **Rotate viewing link** to replace the stream link so the old one stops working.

![Watching a live stream](../.gitbook/assets/remote-streams.jpg)

## Devices

Devices lists every paired computer with its profiles. Each profile shows its status, launcher version and what it shares, with **Details** and **Edit** to manage it. To change what a computer shares or who can view it, use **Remote Access** in the launcher.

**Disconnect computer** unpairs that computer and removes all of its profiles from the dashboard. Pair it again to bring them back.

If a profile's macro is too old, it shows "Macro update available" and some features stay off until you update, such as task details and rotating the stream link.

![The Devices page](../.gitbook/assets/remote-devices.png)
