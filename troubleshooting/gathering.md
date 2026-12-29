---
description: Fix field drift, gathers that reset early, a backpack that never empties and AI Gathering problems.
---

# Gathering problems

## The character drifts out of the field

* Turn on **Field Drift Compensation** on the **Gather** tab. With some patterns it makes things worse. If you use a skillet pattern, turn it off or try another pattern.
* Lower **Size**.
* Check that **Sprinkler Type** and **Sprinkler Slot** are right.

## The bag is "full" after a few minutes

If the gather ends early and you see your character step out of the field, drift is the likely cause. With a skillet pattern, turn **Field Drift Compensation** off and try another pattern, such as `kettle`.

## AI Gathering pauses between tokens

Older Macs, mostly Intel ones, can take several seconds to read each frame. Use a normal pattern such as `kettle` instead.

## The character stands still after converting a balloon

This was reported on 1.3.5 and can end in an idle kick. Update to 1.4.0 or later.

## Gathers reset in the middle

**Inactive Honey Reset (Beta)** is on by default. It resets when the macro sees no honey gain for 30 seconds, even while gathering with a full backpack. Turn it off under **Config → Rejoin & Failsafes** if it resets gathers you want to keep. From 1.5.0 you can change how long it waits, with **Timeout** under that setting.

## The backpack doesn't empty

Raise **Max Convert Time**. **When Time Runs Out** decides what happens when that time runs out. See [Gathering and converting settings](../using-the-macro/gathering-and-converting.md).

## A gather pattern fails

The macro posts **Gather Pattern Failed** with the error, then uses `e_lol` for the rest of that gather. Fix or re-import the pattern.
