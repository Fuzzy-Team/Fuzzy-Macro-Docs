---
description: Pair Fuzzy Macro with Fuzzy Remote to start, stop and watch the macro, read its logs and see live reports from a browser or phone.
---

# Fuzzy Remote

Fuzzy Remote is a web dashboard at [dashboard.fuzzymacro.com](https://dashboard.fuzzymacro.com). Once you pair a computer, you can start and stop the macro, watch its stream, read its logs and see live reports without touching your computer or using Discord commands. It works the same on your phone.

{% hint style="warning" %}
Fuzzy Remote is in beta and invite only. To get access, join the [Discord](https://discord.gg/rGRVG8Rpsb) and DM Logan. Slots are limited.
{% endhint %}

## What you need

- The [Fuzzy Macro Launcher](../launcher/fuzzy-macro-launcher.md), version 0.7.4 or newer. Remote runs through the launcher, not Fuzzy Macro itself.
- Fuzzy Macro 1.5.0 or newer on the instances you want to control, so they can link up
- An invited account on the dashboard

You pair a whole computer, not one instance. Every instance in the launcher on that computer shows up on the dashboard, where they're called profiles, and they all share the same access settings.

## Choose what to share

1. In the launcher, open **Remote Access**.
2. Tick what the dashboard can see and do on this computer:
   - **Allow remote controls** lets you launch, start, pause and stop the macro.
   - **Show live stream to owner**
   - **Share interactive reports**
   - **Show recent Macro logs to owner** fills the Activity feed.
   - **Allow full Macro settings from the dashboard** lets you change nearly any setting from the dashboard. It's off by default, needs **Allow remote controls** and needs launcher 0.7.7 or newer.
3. Optionally, add up to five Discord user IDs as read-only viewers. They can see status, and reports too if you tick **Let viewers read shared reports**.
4. Press **Save access**.

![The Remote Access tab in the launcher](../.gitbook/assets/launcher/remote-access.png)

## Pair the computer

1. In **Remote Access**, press **Pair Remote**.
2. Press **Open Dashboard** and sign in.

   ![The Pair this computer dialog in the launcher](../.gitbook/assets/launcher/pair-remote.png)

3. On the dashboard, open **Devices** and press **+ Pair computer**.
4. Complete the Cloudflare check and copy the one-time code. It expires after five minutes.

   ![Pair a computer on the dashboard](../.gitbook/assets/remote/pair-device.png)

5. Back in the launcher, paste the code into **Pairing code** and press **Pair**.
6. Close the dialog on the dashboard and refresh. The computer and all of its instances now show on the Devices page.

Pairing again replaces the computer's previous key. After you update the launcher, restart any open Macro instance so it picks up the new connection. Your current pairing keeps working. If you paired single instances with an older launcher, pair the computer again with a new code. The old pairings are removed.

You can pair up to four computers, with 24 instances between them. From launcher 0.8.1, pairing the same computer again doesn't use another slot.

## Windows

Launcher 0.10.0 and older start the macro as administrator. So that remote **Launch** and **Close** don't stall on a Windows prompt there, press **Restart as Administrator** on the **Remote Access** tab, or update the launcher.

The computer has to be awake with the launcher open. Turn on **Stay open in the background** if you close the window.

Once paired, see [Using the dashboard](using-the-dashboard.md).
