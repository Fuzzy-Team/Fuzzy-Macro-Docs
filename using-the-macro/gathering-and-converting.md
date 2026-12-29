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

**Direction** and **Turn X times** turn the camera before gathering. From 1.5.0, **Tilt** and **Zoom In** adjust it too.

## Gather until

**Mins** and **Backpack%** end the gather. 95 is better than 100 for backpack. **Infinite Gathering** ignores both. From 1.5.0, **Full Bag Timeout (secs)** under **Config → Rejoin & Recovery** ends an infinite gather after the backpack has been full that long.

## Sprinklers

Set **Sprinkler Type** and **Sprinkler Slot** under **Hotbar Items**. From 1.5.0, **Spread Out Sprinklers** places Silver, Golden and Diamond sprinklers across the field. **Sprinkler Spacing (studs)** sets the gap, and 0 uses the whole field. From 1.5.1, both are set for each field, under **Start location** in its gather settings. Older versions have them under **Hotbar Items**, for every field at once.

## Converting

These are under **Config → Bee Swarm**.

| Setting | What it does |
| --- | --- |
| Convert Balloon | Always, Every X minutes, Every Gather, on Balloon Blessing, or Never |
| Always Convert At Backpack % | Convert after a gather when the backpack is at least this full. 0 converts after every gather. 1.5.0 |
| Min / Max Mins Between Converts | Timing rules below that percentage. 1.5.0 |
| Wait X secs after converting | Gives the last pollen time to convert |
| Max Convert Time (Mins) | How long converting may take, 5 by default |
| Timeout Behavior | Move on, or rejoin, when that time runs out |
| Disable Tool at Hive | Stops clicking while you convert |
| Exact Balloon Honey | Shows balloon honey in Discord as the full number, like 41,554,000,000 instead of 41.554B. 1.5.1 |
