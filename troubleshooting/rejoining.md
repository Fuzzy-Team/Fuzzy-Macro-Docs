---
description: What Fuzzy Macro does when it disconnects or Roblox won't let it back in, and what each join error code means.
---

# Rejoining and join errors

When the macro disconnects or has to rejoin, it works through your servers in order:

1. Your private server link, with up to **Rejoin Attempts Per Private Server** tries (default 5).
2. Each backup server, with the same number of tries. Set up to three under **Fallback Private Servers** (click **Manage Servers**).
3. A public server, if every private link fails.

All of these settings are under **Config → Rejoin & Recovery → Joining**. Raise **Rejoin Attempts Per Private Server** if your connection can stay down for a while.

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
