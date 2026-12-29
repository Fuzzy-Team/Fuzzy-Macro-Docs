---
description: Every gather field, sprinkler and converting setting in Fuzzy Macro.
---

# Gathering and converting settings

[Your first gather](../first-run/your-first-gather.md) walks through the basics. For settings other players use, see the community [Bee Swarm guides](../guides/bee-swarm-guides.md).

## Pattern

| Setting | What it does |
| --- | --- |
| Shape | The movement pattern. [Gather patterns](gather-patterns.md) shows each one |
| Size | Usually the area covered |
| Width | Usually how many times each loop repeats |
| Alignment | Studs the pattern moves to line itself back up. Only for patterns that align. 1.5.0 |
| Repetitions | Times the pattern repeats before it aligns. Only for patterns that align. 1.5.0 |
| Invert Left/Right, Invert Forward/Back | Mirrors the pattern |

## Camera

**Turn Direction** and **Turns** turn the camera before gathering. From 1.5.0, **Tilt** and **Zoom In** adjust it too.

## Gather until

**Time Limit** and **Backpack Limit** end the gather. 95 is better than 100 for backpack. **Infinite Gathering** ignores both. From 1.5.0, **Full Bag Timeout** under **Config → Rejoin & Failsafes** ends an infinite gather after the backpack has been full that long.

## Sprinklers

Set **Sprinkler Type** and **Sprinkler Slot** under **Config → Hive & Travel → Hotbar Items**, or **Boost → Item Slots** with Top Navigation. From 1.5.0, **Spread Out Sprinklers** places Silver, Golden and Diamond sprinklers across the field. **Sprinkler Spacing (studs)** sets the gap, and 0 uses the whole field. From 1.5.1, both are set for each field, under **Start Location** in its gather settings, beside **Sprinkler Offset**. Older versions have them under **Hotbar Items**, for every field at once.

## Converting

These are under **Config → Converting**. The names below are the 1.5.1 ones.

| Setting | What it does |
| --- | --- |
| Convert Balloon | Always, Every X minutes, Every Gather, on Balloon Blessing, or Never |
| Always Convert At | Convert after a gather when the backpack is at least this full. 0 converts after every gather. 1.5.0 |
| Minimum Backpack, Minimum Time Between Converts, Convert Every | Timing rules below that percentage. 1.5.0 |
| Wait After Converting | Gives the last pollen time to convert |
| Max Convert Time | Minutes converting may take, 5 by default |
| When Time Runs Out | Move on, or rejoin, when that time runs out |
| Exact Balloon Honey | Shows balloon honey in Discord as the full number, like 41,554,000,000 instead of 41.554B. 1.5.1 |

**Disable Tool at Hive** stops clicking while you convert. From 1.5.1 it is under **Config → Hive & Travel**.
