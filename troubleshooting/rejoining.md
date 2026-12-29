---
description: What Fuzzy Macro does when it disconnects or Roblox won't let it back in, and what each join error code means.
---

# Rejoining and join errors

When the macro disconnects or has to rejoin, it works through your servers in order:

1. Your private server link, with up to **Rejoin Attempts** tries (default 5).
2. Each backup server, with the same number of tries. Set up to three under **Fallback Private Servers** (click **Manage Servers**).
3. A public server, if every private link fails.

## "Game load was not confirmed"

The macro watches for Bee Swarm's loading screen to come and go, with the sprinkler in your hotbar as a backup check. If it sees neither in time, it logs `Game load was not confirmed within N seconds` and tries the next server.

* **Put your sprinkler in the slot set as Sprinkler Slot**, and check **Sprinkler Type**. Without a sprinkler the macro can loop on this, most of all on 1.4.0.
* Keep Roblox full-screen.
* Check Screen Recording permission, then quit and reopen the macro.
* Set your [color profile](../setup/display-settings.md) to sRGB.
* Update. 1.5.0 waits longer for slow joins.

## Rejoin settings

Under **Config → Rejoin & Failsafes** (before 1.5.1, **Config → Rejoin & Recovery**, with some longer setting names):

* **Always Rejoin** is on by default and rejoins whenever the macro starts. Turn it off to keep the Roblox session you already have open. Then set **Hive Slot** to the hive you own.
* **Private Server Link**, **Fallback Private Servers** and **Rejoin Attempts** decide which servers it tries. Raise the attempts if your connection can stay down for a while.
* **Scheduled Rejoin** rejoins every X hours, or daily at a time in local time or UTC.
* **Stop Macro After** stops the macro after that many hours. 0 turns it off.

Under **Config → Hive & Travel → Hive** (before 1.5.1, **Config → Bee Swarm → Hive**):

* **Hive Slot** (1.5.0) is the hive you own. The macro uses it when Always Rejoin is off.
* **Hive Slots to Skip** skips the slots you pick, only on a private server.

## Join error codes

If Roblox shows a join error, the macro reads the error code and reacts:

| Code | What it means | What the macro does |
| ---- | ------------- | ------------------- |
| 279 | Connection failure | Retries |
| 256 | Server data failure, or an active ban | Retries |
| 524 | Permission denied | Skips that link and tries the next server |
| 429 | Too many requests | Waits 30 seconds, then retries |
| 267 | Roblox shows this when you are kicked or the server restarts, during some Bee Swarm updates, and for bans | Stops the macro. Check that you can join the game yourself, then start the macro again |

If the macro reports that you are not logged in, open the Roblox app, sign in, and start the macro again. Rejoining uses the Roblox app, so it needs a signed-in account.

If you are rejoining over and over with a bad private server link, the macro logs `Invalid private server link; trying the next server`. Check the link under **Private Server Link** (see [Private Server Link](../first-run/private-server-link.md)).
