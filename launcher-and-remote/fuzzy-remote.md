---
description: Pair Fuzzy Macro with Fuzzy Remote to start, stop and watch the macro, read its logs and see live reports from a browser or phone.
---

# Fuzzy Remote

Fuzzy Remote is a web dashboard at [dashboard.fuzzymacro.com](https://dashboard.fuzzymacro.com). Once you pair an instance, you can start and stop the macro, watch its stream, read its logs and see live reports without touching your computer or using Discord commands. It works the same on your phone.

{% hint style="warning" %}
Fuzzy Remote is in beta and invite only. To get access, join the Discord and DM Logan. Slots are limited.
{% endhint %}

## What you need

- The [Fuzzy Macro Launcher](fuzzy-macro-launcher.md), version 0.7.3 or newer. Remote runs through the launcher, not Fuzzy Macro itself.
- Fuzzy Macro 1.4.1d or newer on the instance you pair, so the two can link up
- An invited account on the dashboard

## Choose what to share

1. In the launcher, open **Remote Access** and pick the instance.
2. Tick what the dashboard can see and do:
   - **Allow remote controls** lets you launch, start, pause and stop the macro.
   - **Show live stream to owner**
   - **Share interactive reports**
   - **Show recent Macro logs to owner** fills the Activity feed.
3. Optionally, add up to five Discord user IDs as read-only viewers. They can see status, and reports too if you tick **Let viewers read shared reports**.
4. Press **Save access**.

![The Remote Access tab in the launcher](../.gitbook/assets/launcher-remote-access.png)

## Pair the instance

1. In **Remote Access**, press **Pair Remote**. Keep or change the device name.
2. Press **Open Dashboard** and sign in.

   ![The Pair Remote dialog in the launcher](../.gitbook/assets/launcher-pair-remote.png)

3. On the dashboard, open **Devices** and press **+ Pair device**.
4. Complete the Cloudflare check and copy the one-time code. It expires after five minutes.

   ![Pair a device on the dashboard](../.gitbook/assets/remote-pair-device.png)

5. Back in the launcher, paste the code into **Pairing code** and press **Pair**.
6. Close the dialog on the dashboard and refresh. The instance now shows on the Devices page.

Pairing replaces any key the instance had before. To unpair it, press **Revoke** next to it on the Devices page.

## Overview

Overview totals honey earned, honey per hour, macro time and active instances across everything you've paired. Below that is each computer with its instances and the latest activity.

![Overview with a closed instance and its Launch button](../.gitbook/assets/remote-overview-launch.png)

The button on each instance changes with its state:

- **Launch** opens Fuzzy Macro when it's closed. The launcher on that computer does the opening.
- **Start** starts the macro once it's open.
- **Pause** and **Stop** show while it runs.

The **...** menu jumps to that instance's reports, stream or activity, edits it, or closes the macro.

![The ... menu for an instance](../.gitbook/assets/remote-overview-menu.png)

While the macro runs, each instance shows what it's doing, such as "gather · pine tree" or "travelling · hive".

![Overview with the macro running](../.gitbook/assets/remote-overview-running.png)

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

![An hourly report](../.gitbook/assets/remote-reports-hourly.png)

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

Devices lists every paired instance grouped by computer. Each one shows its status, launcher and macro versions, and what it shares. Use **Details**, **Edit** or **Revoke** to manage it. To change what an instance shares or who can view it, use **Remote Access** in the launcher.

If an instance's macro is too old, it shows "Macro update available" and some features stay off until you update, such as task details and rotating the stream link.

![The Devices page](../.gitbook/assets/remote-devices.png)
