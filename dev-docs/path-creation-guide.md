---
description: Write custom navigation paths for Fuzzy Macro to move your character between places in Bee Swarm Simulator.
---

# Path Creation Guide

## What are Paths?

Paths are navigation scripts that move your character from one location to another in Bee Swarm Simulator. They handle movement between:

* Hive → Cannon → Fields
* Fields → Dispensers/Collectibles
* Field → Field (during mob runs)
* Any location → Quest givers
* Vicious Bee travel and combat

Paths are stored as Python scripts (`.py`) in subfolders under `paths/`. On macOS, a same-named `.workflow` file runs *instead of* the `.py` file.

## Path Types

| Path Type             | Purpose                                      | Execution Context              |
| --------------------- | -------------------------------------------- | ------------------------------ |
| **cannon\_to\_field** | Navigate from the red cannon to field center | After `cannon()` is called. The path presses E to fire |
| **ramp\_to\_field**   | Navigate from the hive ramp to field center  | When Walk to Fields is on, and always for Mushroom |
| **collect**           | Walk to dispensers/collectibles              | Usually after `cannon()`. The Honey Dispenser and Gingerbread House start at the hive |
| **field\_to\_hive**   | Return from field to hive                    |                                |
| **field\_to\_hive\_fast** | Shorter return from field to hive       | When Faster Walk Home is on and a file exists for the field |
| **boss**              | Boss and challenge routes                    | During King Beetle, Tunnel Bear and Ant Challenge |
| **mob\_runs**         | Move between areas during mob combat         | After killing mob in field     |
| **planters**          | Position for planter placement               | During planter cycles          |
| **quests**            | Navigate to quest givers                     | Usually after `cannon()`. Mother Bear starts at the hive |
| **vic/travel**        | Walk between the Stinger Hunt fields (`<from>_to_<to>.py`) | During Stinger Hunt |
| **vic/kill\_vic**     | Fight Vicious Bee once it is found           | During Vicious Bee combat      |

`cannon()` walks from the hive to the red cannon and stops when its E prompt shows. It doesn't fire it, so a path that starts there has to press E itself.

## Path File Structure

### Python Paths (.py)

Paths are Python scripts with access to the macro instance:

```python
# Basic path structure
# Available:  self, ws (walk speed)

# Navigate to location
self.keyboard.walk("w", 2.5)
self.keyboard.walk("d", 1.0)
self.keyboard.walk("w", 1.8)

# Adjust camera if needed
for _ in range(2):
    self.keyboard.press(".")
```

### File Naming Convention

Path files must match the field or collectible name in lowercase. Field and quest giver names keep their spaces; collectible names use underscores:

```python
# Field paths
sunflower.py          # For "Sunflower" field
blue flower.py        # For "Blue Flower" field
mountain top.py       # For "Mountain Top" field

# Collectible paths
wealth_clock.py       # For Wealth Clock
blueberry_dispenser.py # For Blueberry Dispenser
ant_pass_dispenser.py  # For Ant Pass Dispenser
```

## Available Methods & Variables

### Variables in Path Namespace

```python
self        # The macro instance (access all macro methods)
ws          # Walk speed from settings (self.setdat["movespeed"])
```

### Essential Macro Methods

**Movement**

```python
# Walk in single direction
self.keyboard.walk(key, duration)
# Examples:
self.keyboard.walk("w", 2.5)      # Walk forward 2.5 seconds
self.keyboard.walk("a", 1.0)      # Walk left 1 second

# Walk in multiple directions simultaneously (diagonal)
self.keyboard.multiWalk([keys], duration)
# Examples:
self.keyboard.multiWalk(["w", "a"], 1.5)  # Walk diagonally forward-left
self.keyboard.multiWalk(["s", "d"], 2.0)  # Walk diagonally backward-right

# Press key once
self.keyboard.press(key)
# Common keys: "," / "." (rotate left/right), "pageup" / "pagedown" (up/down),
# "i" / "o" (zoom in/out), "space" (jump)
```

**Timing & Sleeps**

```python
sleep(seconds)                    # Pause execution
# Example:
sleep(0.5)                        # Wait 0.5 seconds
```

**Move speed**

`self.keyboard.walk` already adjusts durations for your movespeed, so write times once and don't scale them yourself. Times are measured at a speed of 28.

### Vicious Bee Paths

Files in `vic/` wrap their steps in `def run(self):` and end with `result = run(self)`. The macro reads `result` when the path finishes. For `vic/kill_vic/` paths, a true `result` means Vicious Bee was defeated. A `vic/travel/` path can return `False` to stop the hunt early. These paths use helpers made for Stinger Hunt:

```python
self.viciousWalk('w', 24)       # Walk with the Stinger Hunt key timing
self.viciousJump()
self.viciousActivateGlider()
self.checkIfVicSummoned()       # False when Vicious Bee is not there
self.viciousFight()             # Fights, returns True when Vic is defeated (1.5.0)
```

## More on paths

* [Path examples](path-examples.md)
* [Best practices and advanced techniques](path-best-practices.md)
* [Testing, troubleshooting and sharing](path-testing.md)
