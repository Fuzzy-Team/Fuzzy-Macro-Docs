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

Paths are stored as Python scripts (`.py`) or macOS Automator workflows (`.workflow`) in subdirectories under the `paths/` folder.

## Path Types & Directory Structure

```
paths/
├── boss/                # Boss and challenge routes (ant_challenge, king_beetle, tunnel_bear)
│
├── cannon_to_field/     # From the red cannon to field center
│   ├── sunflower.py
│   ├── dandelion.py
│   ├── mushroom.py
│   └── ... 
│
├── ramp_to_field/       # From the hive ramp to a field, used by Walk to Fields
│   └── ...
│
├── collect/             # Navigation to dispensers and collectibles
│   ├── wealth_clock.py
│   ├── blueberry_dispenser.py
│   ├── glue_dispenser.py
│   ├── blender.py
│   └── ... 
│
├── field_to_hive/       # Return paths from fields
│   └── ... 
│
├── field_to_hive_fast/  # Shorter return paths, used by Faster Walk Home
│   └── ...
│
├── field_to_field/      # Straight walks between fields after placing a planter
│   └── <from field>/<to field>.py
│
├── planter_to_center/   # From a planter spot to the center of its field
│   └── ...
│
├── mob_runs/            # Inter-field navigation during mob runs
│   ├── clover.py
│   ├── spider.py
│   └── ...
│
├── planters/            # Planter placement locations
│   └── ...
│
├── quests/              # Quest giver navigation
│   ├── polar bear.py
│   ├── bucko bee.py
│   ├── riley bee.py
│   └── ...
│
└── vic/                 # Vicious Bee hunt paths
    ├── travel/          # Walks between the Stinger Hunt fields
    │   ├── cactus_to_rose.py
    │   ├── edge_to_spider.py
    │   └── ...
    └── kill_vic/        # Combat paths for each field
        ├── pepper.py
        ├── rose.py
        ├── cactus.py
        └── ...
```

### Path Type Details

| Path Type             | Purpose                                      | Execution Context              |
| --------------------- | -------------------------------------------- | ------------------------------ |
| **cannon\_to\_field** | Navigate from the red cannon to field center | After `cannon()` is called. The path presses E to fire |
| **ramp\_to\_field**   | Navigate from the hive ramp to field center  | When Walk to Fields is on, and always for Mushroom |
| **collect**           | Walk to dispensers/collectibles              | Usually after `cannon()`. The Honey Dispenser and Gingerbread House start at the hive |
| **field\_to\_hive**   | Return from field to hive                    |                                |
| **field\_to\_hive\_fast** | Shorter return from field to hive       | When Faster Walk Home is on and a file exists for the field |
| **field\_to\_field**  | Walk from one field's center to another      | Turned off in the macro for now. Starts facing north at the center of the first field |
| **planter\_to\_center** | Walk from a planter spot to its field center | Before a field\_to\_field path |
| **boss**              | Boss and challenge routes                    | During King Beetle, Tunnel Bear and Ant Challenge |
| **mob\_runs**         | Move between areas during mob combat         | After killing mob in field     |
| **planters**          | Position for planter placement               | During planter cycles          |
| **quests**            | Navigate to quest givers                     | Usually after `cannon()`. Mother Bear starts at the hive |
| **vic/travel**        | Walk between the Stinger Hunt fields         | During Stinger Hunt            |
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
# Examples:
self.keyboard.press(".")          # Rotate camera right
self.keyboard.press("space")      # Jump
```

**Camera Control**

```python
self.keyboard.press(",")          # Rotate left
self.keyboard.press(".")          # Rotate right
self.keyboard.press("pageup")     # Rotate up
self.keyboard.press("pagedown")   # Rotate down
self.keyboard.press("i")          # Zoom in
self.keyboard.press("o")          # Zoom out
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
