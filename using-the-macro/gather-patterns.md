---
description: See the path each Fuzzy Macro gather pattern walks, and what Size and Width change.
---

# Gather patterns

These are the patterns that come with the macro. Pick one under **Gather → Pattern → Shape**.

## Reading the pictures

* The character stands where the pattern starts. The white arrow is the way they face.
* The yellow line is one loop. The big yellow arrow at the end is where it stops.
* Each square with flowers is one flower tile. The scale differs between pictures, so compare tiles.
* Blue bars are field walls.

Unless a pattern says otherwise, the pictures use Size M and Width 3. **Invert Left/Right** and **Invert Forward/Back** mirror most patterns.

The gather repeats the pattern from wherever the last loop ended. If a loop ends away from its start, the pattern moves across the field a little each time, unless a wall stops it. **Field Drift Compensation** walks back to the sprinkler after each loop.

## Default patterns

| Field | Pattern |
| --- | --- |
| Sunflower, Mushroom, Strawberry, Bamboo, Pineapple, Pumpkin | `cornerxe_lol` |
| Dandelion, Blue Flower, Cactus, Pepper | `e_lol` |
| Clover, Mountain Top | `diamonds` |
| Spider, Coconut | `lines` |
| Stump | `squares` |
| Pine Tree | `skillet` |
| Rose | `supercat` |

Fields you've already saved keep their settings.

## Patterns for any field

Most of these finish each loop where they started. The text says when one doesn't.

### e_lol

Steps to one side and walks forward and back in lanes until it is back at the start. It does this twice per loop. Size makes the lanes longer, Width adds more of them. If another pattern fails, the macro uses this one.

![Rows of lanes stepping back toward the character, forming a grid](../.gitbook/assets/patterns/e_lol.png)

### old e_lol

An earlier `e_lol` with shorter lanes. Width adds lanes and also spreads them out.

![A smaller grid of close lanes beside the character](../.gitbook/assets/patterns/old-e_lol.png)

### lines

Long lanes to one side, then the same lanes back to the start. Size makes the lanes longer, Width adds more of them.

![Seven long lanes side by side](../.gitbook/assets/patterns/lines.png)

### snake

Four lanes out and the same four back. Size makes the lanes longer, Width widens the gap between them.

![Five wide-set lanes to one side of the character](../.gitbook/assets/patterns/snake.png)

### fork

Cuts across to the far side, then walks forward and back all the way to the start. Size makes the lanes longer, Width adds more of them.

![Lanes like the prongs of a fork, joined by a diagonal path at the bottom](../.gitbook/assets/patterns/fork.png)

### supercat

Long lanes across the field and back. Each lane is a little further forward or back than the last. Size makes the lanes longer, Width adds more of them. A loop ends about 6 flowers from its start, and more with a higher Width.

![Long lanes that shift sideways and forward across the field](../.gitbook/assets/patterns/supercat.png)

### squares

Squares that share one corner, each bigger than the last. Width adds squares.

![Three squares of different sizes sharing the corner where the character stands](../.gitbook/assets/patterns/squares.png)

### diamonds

Diamonds that share one point, each bigger than the last. Width adds diamonds.

![Three diamonds of different sizes sharing the bottom point where the character stands](../.gitbook/assets/patterns/diamonds.png)

### spiral

Square rings that grow around the start, then shrink back in. Width adds rings and makes the outer ones bigger.

![Square rings around the character](../.gitbook/assets/patterns/spiral.png)

### xsnake

Side-to-side lanes in front of the start and behind it, joined by diagonals through the middle. Size makes it bigger, Width repeats it.

![Close lanes at the top and bottom, joined by diagonal lines that cross in the middle](../.gitbook/assets/patterns/xsnake.png)

### auryn

Figure eights joined by a big circle, then the same again facing the other way. Each repeat is bigger. A loop ends about 7 flowers from its start, and much more with a higher Width. **Set Width to 2 or more. At 1 it does not move.**

![Overlapping figure eights and circles around the character](../.gitbook/assets/patterns/auryn.png)

### octo

Laps around four octagons. The picture is Width 1. Above 1, it first looks for the sprinkler on screen and walks to it, and part of the outer lap gets longer. Size does nothing.

![Four octagons of different sizes, one inside the other](../.gitbook/assets/patterns/octo.png)

### blue

Wide side-to-side lanes with a long trip forward each time. Width repeats it. A loop ends about 10 flowers from its start, and more with a higher Width.

![Many wide side-to-side lanes with three long trips forward](../.gitbook/assets/patterns/blue.png)

### general_booster

Short lanes in a patch about 2 flowers wide and 3 long. Width only repeats it. It works in every field except Hive Hub.

![A tiny patch of short lanes around the character](../.gitbook/assets/patterns/general_booster.png)

### slimline

Side to side on a single line. Size makes the line longer. Width barely changes it.

![One straight line to the left and right of the character](../.gitbook/assets/patterns/slimline.png)

### tad_surge_outer

Two long trips there and back at a right angle, about 32 flowers one way and 23 the other. It ignores Size, Width and the invert options. A loop ends about 6 flowers from its start.

![Two long trips at a right angle, up one side and along the bottom](../.gitbook/assets/patterns/tad_surge_outer.png)

### stationary

Stands still.

![The character standing in a field with no path](../.gitbook/assets/patterns/stationary.png)

## Patterns that use a wall

These walk into a wall or corner to line themselves up again, so set **Start Location** and turn the camera to suit the field. The pictures show them once the walls have lined them up, except `bowl`, which shows its first loop.

### cornerxe_lol

Walks into a corner, comes back out, then walks two sets of lanes. Size makes the lanes longer, Width adds more of them. This is Mushroom with its default settings.

![A path into the corner of Mushroom, then a grid of lanes away from it](../.gitbook/assets/patterns/cornerxe_lol.png)

### cornerxsnake

Side-to-side lanes, then a run into the corner, then more lanes on the way back. Size makes it bigger. Width pushes further along the wall into the corner. This is Mushroom from the upper right, at Size S.

![A path into the corner of Mushroom, then close side-to-side lanes](../.gitbook/assets/patterns/cornerxsnake.png)

### skillet

Straight lanes, then diagonal ones, turning the camera in between. It pushes against the walls to line up. Turn **Field Drift Compensation** off if it drifts out of the field. Width does nothing. This is Pine Tree with its default settings.

![Straight and diagonal lanes on top of each other in the upper left corner of Pine Tree](../.gitbook/assets/patterns/skillet.png)

### kettle

Long and short lanes, straight then diagonal, with pushes against the walls. Width does nothing. If AI Gathering is slow on an older Mac, try this instead. This is Pine Tree from the upper left, turned right 3 times.

![Straight lanes and diagonal lanes along the left wall of Pine Tree](../.gitbook/assets/patterns/kettle.png)

### cup

Straight shapes, then diagonal ones, with pushes against the walls. It ignores Size and Width. This is Pine Tree from the upper left, turned right 3 times.

![Straight and diagonal squares in the upper left corner of Pine Tree](../.gitbook/assets/patterns/cup.png)

### bowl

Overlapping squares and diamonds that turn the camera. It adds small pushes in two directions to make up for drift. Width does nothing. This is Pine Tree from the upper left, turned right 3 times.

![Overlapping squares and diamonds near the left wall of Pine Tree](../.gitbook/assets/patterns/bowl.png)

## Patterns for certain fields

**Shape** only lists these in the fields they work in. In any other field, the gather uses `e_lol`, or Mixed AI if you picked Red AI, Blue AI or White AI. From 1.5.0, **Show Disabled Patterns** under **Config → Appearance** lets you use them anywhere.

### PineSkirt

**Pine Tree.** Two long trips there and back at a right angle, about 30 flowers one way and 24 the other. It ignores Size and Width. A loop ends about 6 flowers from its start.

![Two long trips at a right angle, forward and to the left](../.gitbook/assets/patterns/pineskirt.png)

### pine_drift

**Pine Tree.** Sets of lanes, turning the camera in between. It ignores Size and Width. This is its first loop from the upper left, turned right 3 times.

![Side-to-side lanes against the left wall of Pine Tree](../.gitbook/assets/patterns/pine_drift.png)

### pine_dupe

**Pine Tree.** Octagon laps with stops to look for duped tokens. When it sees one, it walks over and comes back. The picture is the route when it sees none. **Dupe Detection** picks how it looks, **Pixel** or **AI**. Width makes the biggest lap longer. Size does nothing.

![Octagon laps of different sizes, one inside the other](../.gitbook/assets/patterns/pine_dupe.png)

### bamb_dupe

**Bamboo.** Long octagon laps. It walks the same route every time and does not look for duped tokens. Width makes the first lap longer. Size does nothing.

![Long octagon laps of different sizes, one inside the other](../.gitbook/assets/patterns/bamb_dupe.png)

### bambe

**Bamboo**, and **Spider** from 1.5.0. Loops out to one side, then walks four lanes. Size makes it bigger, Width repeats the lanes. A loop ends about 9 flowers from its start.

![Four lanes behind a longer path that loops out to the right](../.gitbook/assets/patterns/bambe.png)

### bambootiquev2

**Bamboo.** Tall lanes to one side, then one straight line back. Size makes the lanes longer, Width repeats them. A loop ends about 5 flowers from its start.

![Six tall lanes with a short hook on the right](../.gitbook/assets/patterns/bambootiquev2.png)

## Patterns that watch the screen

These choose where to go from what is on screen, so there is no fixed path to show. They ignore Size and Width.

| Pattern | Fields |
| --- | --- |
| `pepper_sense` | Pepper |
| `rose_sense` | Rose |
| `strabry_sense` | Strawberry |
| `target_sense` | Pepper, Rose, Strawberry |

The first three walk to targets they see. With none in view, they circle and look for the sprinkler so they can get back to it.

`target_sense` is for boosting with Precision, Scorching Star and X-Flame. It checks which buffs you have, then picks which targets to walk to and which to walk around. With none in view, it walks a small loop until it sees one.

## AI patterns

These also choose their own path, so there is no picture.

* **Mixed AI** walks to the tokens you prefer, then goes back to the sprinkler. Before 1.5.2 it was called **Fuzzy AI Gather**.
* **Blue AI** (1.5.2) stays under your balloons and pops bubbles during a Pop Star.
* **Red AI** (1.5.2) hits Precise Bee's targets and picks up tokens in between.
* **White AI** (1.5.2) plays the targets for a white hive and stretches Vector Bee's triangles over marks.
* **BloomsAI** finds blooms, waits for them to pop, then walks around them to collect the petals.

Width lets them go further from the sprinkler. See [AI Gathering](ai-gathering.md).

## Make your own

See the [Pattern Creation Guide](../dev-docs/pattern-creation-guide.md).
