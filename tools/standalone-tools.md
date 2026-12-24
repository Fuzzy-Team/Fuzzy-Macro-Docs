---
description: Fuzzy Macro's standalone tools, including the auto clicker, what each one does and how to start and stop them.
---

# Standalone tools

The **Tools** tab holds small tools that run on their own. Stop the main macro before you use one, and stop the tool before you start the macro. The macro stop keybind (F3 by default) stops them. Alarms are the exception and run with or without the macro.

Keybinds for starting tools are under **Config → App Settings → Keybinds**: **Start Hotbar Buff Keybind**, **Start Auto Clicker Keybind**, **Start Auto Gifted Basic Bee Keybind**, and **Start Mutation Rolling Keybind** (1.5.0). Click a box and press the keys you want. Backspace or Delete clears it while recording.

## Auto Clicker

Left-clicks over and over.

* **Click Interval (ms)**: time between clicks. Lower is faster.
* **Start Delay (seconds)**: wait before clicking begins. Default is 3.
* Use **Start Auto Clicker** and **Stop Auto Clicker**, or the keybinds.

## Hotbar Buff

Presses hotbar slots on a timer while you play. For each slot from 1 to 7:

* **Enabled** lets the tool press that slot.
* **Use Every** sets how often, in seconds or minutes.
* **Only When Buffs Are Active** (1.5.0) waits until every buff you pick is on the buff bar. Roblox has to be in front.

Click **Start**, or press the start keybind (F4 by default).

## Alarms (1.5.0)

Countdown timers that play a sound or say their name when they finish. Press **+ New Alarm**. A finished alarm keeps alerting until you silence or reset it. An alarm's hotkey silences it and starts it again.

## Server Hop (1.5.0)

Moves Roblox to another public Bee Swarm server. Sign in to Roblox and stop the macro first. It doesn't claim a hive.

* **Hop to emptiest** and **Hop to fullest** join one server. Full servers are skipped, and so are ones you couldn't join in the last 30 minutes or visited in the last 10.
* **Find a night server** keeps joining servers until one is night. It ignores the two options below.
* **Keep hopping** waits 15 seconds in each server, then moves on until you press **Stop** or reach the **Hop limit** (10 by default, up to 100).
* **Stop at night** stays in the first night server it reaches.

**Public servers** lists player counts and ping. Sort it emptiest or fullest first, and press **Refresh** or **Load more**. Roblox only allows a few list requests a minute, so you may have to wait before it loads again.

## Bond Calculator and Ticket Price Calculator

These only calculate. They do not control the game, so you can use them any time.

## Rolling tools

* [Auto Gifted Basic Bee](auto-gifted-basic-bee.md)
* [SSA Roller](ssa-roller.md)
* Mutation Rolling (BETA, 1.5.0): uses Royal Jelly on a bee until it gets a mutation you ticked, or hits **Royal Jelly Roll Limit**. Press **Start**, then hover over the bee during the 3 second countdown. With nothing ticked, any mutation counts.
