---
description: Choose what Fuzzy Macro sends to Discord, what goes in reports, and which events ping you.
---

# Reports and pings

The settings below are on the **Setup & Messages**, **Reports** and **Pings & Sounds** pages of the **Config** tab. Before 1.5.1 they are under **Config → Discord**.

## What gets sent

| Setting | What it does |
| --- | --- |
| Delivery Mode | **Use Both**, **Use Webhook** or **Use Discord Bot** |
| Send Screenshots | Attaches game screenshots |
| Only Send Reports | Sends only hourly and session reports |
| Live Gather Report | Updates one message every 10 seconds while you gather |
| Item Monitor | Sends a separate report of loot popups |

## Reports

**Buff Uptime Options** picks the buffs to track. **Side Buff Options** picks up to 5 for the side card. **Card Report Layout** (1.5.0) gives the first 9 buffs their own graphs. **Past Sessions to Keep** and **Past Hours to Keep** set how many finished reports stay in the interactive report. 0 keeps them all. All profiles share these reports, so the profile that keeps the most decides. For live reports in a browser, see [Fuzzy Remote](../remote/using-the-dashboard.md). To work out what a report is telling you, see [Reading hourly reports](../guides/reading-hourly-reports.md).

## Statistics (1.5.0)

The interactive report has a **Statistics** tab showing how your runs went over time. Open the report from the Home tab, or with `/interactivereport`. Pick **This session**, **Today**, **Last 7 days**, **Last 30 days** or **Lifetime**.

It shows time spent gathering, converting, collecting and on planters, and on bugs and bosses. You can also chart boss kills, Vicious Bee kills, bug fights won, quests done, planter harvests and disconnects.

* History starts when you update. Older reports aren't imported.
* Totals cover every profile in one copy of the macro.
* Paused time is left out, so times can be lower than in the hourly and session reports.
* Walking counts toward the task you're walking to.

Anyone with your report link can see these totals.

## Pings

Enter your **Discord User ID**, then choose events: critical errors, disconnects, deaths, emergency balloon, reports, unusual sprouts, Windy Bee, Gummyball, Guiding Star and night detected. Night detected needs Stinger Hunt. Under **Emergency Balloon**, set **Ping After** higher than your balloon convert timing.

### Sticker Picked Up (after 1.5.1)

Turn on **Sticker Picked Up** to get a message with the name and the field when you pick up a sticker, hive skin, cub or voucher while gathering. With **Send Screenshots** on, it also has a screenshot. It pings you if your Discord User ID is set. It works with **Item Monitor** off.

* It reads the pop-up text, so a very long sticker name can be missed.
* **Only Send Reports** stops it, like other messages.

## Sounds (1.5.1)

**Config → Pings & Sounds → Buff Sounds** plays a sound on the computer running the macro when Gummyball reaches 8x or 9x. Play it once, or repeat it every 10 seconds until the buff is gone. You can also pick the sound and its volume. It's off by default and works without Discord.
