---
description: Fix the macro missing the cannon, missing the field, or ending up in the shop or another field.
---

# Walking to the wrong place

If the macro misses the cannon or a field, or ends up at the shop or on Mountain Top, check these in order.

1. **Game Mode is off.** It turns itself back on, so check while Roblox is running. See [Disable game mode](../setup/disable-game-mode.md).
2. **Movespeed is your speed without haste.** Set it under **Config → Hive & Travel** (before 1.5.1, **Config → Bee Swarm**).
3. **Camera Mode is Classic** and the rest of your [Roblox Settings](../setup/roblox-settings.md) match.
4. **Your hive slot is right.** A wrong slot can send you to the shop. See below.
5. **Faster Walk Home is off.** It can get the macro lost, because it was tested on Hive 3 only.
6. **You're on a recent version.** 1.5.0 fixed some cannon misses. See [Updates and betas](../using-the-macro/updates.md).

## The walk to the cannon is short or jumps early

The macro's saved hive slot probably isn't the hive you're standing on. The log shows `Could not find cannon (attempt 1/3)`, and after a few tries the macro rejoins.

Under **Config → Hive & Travel → Hive**:

* With **Always Rejoin** on, check **Preferred Hive Slot**.
* With it off, set **Hive Slot** to the hive you own. This setting needs 1.5.0 or later. 1.4.0 has no way to set it.

## If it keeps missing the cannon

Under **Config → Rejoin & Failsafes** (before 1.5.1, **Config → Rejoin & Recovery**, with longer names):

* **Max Cannon Attempts** is how many times it tries before it rejoins.
* **Recheck Hive Slot After** resets to the hive and reads your slot number again after that many misses. It's off at 0. Try 1 if you suspect the wrong hive slot.

**Walk to Fields** skips the cannon. It's slower. See [Your first gather](../first-run/your-first-gather.md).

## Known issue

The glue dispenser path can miss the gummy bee. Turn **Glue Dispenser** off if it keeps failing.
