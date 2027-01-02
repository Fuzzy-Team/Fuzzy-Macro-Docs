---
description: Fuzzy Macro's standalone tools, including the auto clicker, what each one does and how to start and stop them.
---

# Standalone tools

The **Tools** tab holds small tools that run on their own. Stop the main macro before you use one, and stop the tool before you start the macro. The macro stop keybind (F3 by default) stops them. Alarms and the Boost Tracker are the exceptions and run with or without the macro.

Keybinds for starting tools are under **Config → Keybinds & Mini Window**: **Start Hotbar Buff**, **Start Auto Clicker** and **Start Gifted Basic Bee**. Click a box and press the keys you want. Backspace or Delete clears it while recording.

## Auto Clicker

Left-clicks over and over.

* **Click Interval**: milliseconds between clicks. Lower is faster.
* **Start Delay**: seconds to wait before clicking begins. Default is 3.
* Use **Start** and **Stop**, or the keybinds.

## Hotbar Buff

Presses hotbar slots on a timer while you play. For each slot from 1 to 7:

* **Use Slot** lets the tool press that slot.
* **Item Preset** (1.5.1) shows the item you picked. Click **Apply** to set its usual timer and one press per use. You can edit both afterward. Picking a different item leaves your settings alone until you click **Apply**.
* **Start Delay** sets how many seconds to wait after starting the tool.
* **Presses per Use** (1.5.1) sets how many times to press the key, from 1 to 10. **Between Presses** sets the gap from 50 to 5000 milliseconds. The defaults are two presses 400 milliseconds apart.
* **Use Every** sets how often, in seconds or minutes.
* **Only When Buffs Are Active** (1.5.0) waits until every buff you pick is on the buff bar. Roblox has to be in front.

Click **Start** or press F4. Each enabled slot shows its countdown or whether it's waiting for buffs. Roblox may ignore a press while an item is on cooldown.

Presses hold while another app is in front, and the tool stops when the macro starts. Press F2 before clicking into chat: it freezes the timers, while switching apps or opening chat lets them count down. If you opened chat with `/`, press Enter or Escape in Roblox to resume. Change these keybinds under **Config → Keybinds & Mini Window**.

## Boost Tracker

Shows your boosts in a small window you can keep beside Roblox: Precision, Super Smoothie, Scorching Star, Pop Star, Gummy Star, Focus, Bomb Combo and Balloon Aura, with stack counts where they apply and the time since the tracker first saw each one. It reads the buff bar about once a second, so Roblox has to be in front, unless it runs on the macro's virtual display.

Click **Start** while the macro is stopped. Tracking starts and the window opens. **Open Window** opens it again if you close it. **Always on Top** keeps the window over Roblox, but not when it opens in your browser, and **Open Full Window** brings the main window back. A count the tracker can't read shows as **x?**, and if it can't read the buff bar it says why.

It keeps running while the macro does. Open its window before you start the macro. The window stops staying on top during a run so it doesn't cover what the macro reads.

## Alarms (1.5.0)

Countdown timers that play a sound or say their name when they finish. Press **+ New Alarm**. A finished alarm keeps alerting until you silence or reset it. An alarm's hotkey silences it and starts it again.

## Server Hop (1.5.0)

Moves Roblox to another public Bee Swarm server. Sign in to Roblox and stop the macro first. It doesn't claim a hive.

* **Hop to Emptiest** and **Hop to Fullest** join one server. Full servers are skipped, and so are ones you couldn't join in the last 30 minutes or visited in the last 10.
* **Find a Night Server** keeps joining servers until one is night. It ignores the two options below.
* **Keep Hopping** waits 15 seconds in each server, then moves on until you press **Stop** or reach the **Hop Limit** (10 by default, up to 100).
* **Stop at Night** stays in the first night server it reaches.

**Public Servers** lists player counts and ping. Sort it emptiest or fullest first, and press **Refresh** or **Load More**. Roblox only allows a few list requests a minute, so you may have to wait before it loads again.

## Server Finder (1.5.2)

Lists private servers that players share, so you can join one or save it for rejoining. Unlike the other tools, you can browse and save while the macro runs. Only **Join now** needs it stopped. See [Server Finder](server-finder.md).

## Bond Calculator and Ticket Price Calculator

These are **Bonds** and **Ticket Prices** in the list. They only calculate. They do not control the game, so you can use them any time.

## Rolling tools

* [Auto Gifted Basic Bee](auto-gifted-basic-bee.md)
* [SSA Roller](ssa-roller.md)
