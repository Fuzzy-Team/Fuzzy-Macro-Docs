---
description: Fix field drift, gathers that reset early, a backpack that never empties and AI Gathering problems.
---

# Gathering problems

## The character drifts out of the field

* Turn on **Field Drift Compensation** on the **Gather** tab. With some patterns it makes things worse. If you use a skillet pattern, turn it off or try another pattern.
* Lower **Size**.
* Check that **Sprinkler Type** and **Sprinkler Slot** are right.

## Gathers reset in the middle

**Inactive Honey Reset (Beta)** is on by default. It resets when the macro sees no honey gain for 30 seconds, even while gathering with a full backpack. Turn it off under **Config → Rejoin & Recovery** if it resets gathers you want to keep. From 1.4.1c you can change **Inactive Honey Timeout (secs)**.

## The backpack doesn't empty

Raise **Max Convert Time (Mins)**. **Timeout Behavior** decides what happens when that time runs out. See [Gathering and converting settings](../using-the-macro/gathering-and-converting.md).

## A gather pattern fails

The macro posts **Gather Pattern Failed** with the error, then uses `e_lol` for the rest of that gather. Fix or re-import the pattern.
