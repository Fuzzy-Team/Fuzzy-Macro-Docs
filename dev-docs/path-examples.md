---
description: Example Fuzzy Macro paths for fields, dispensers, mob runs, quest givers and Vicious Bee.
---

# Path examples

## Example 1: Simple Cannon-to-Field Path

**File:** `paths/cannon_to_field/sunflower.py`

```python
# Path from cannon landing to Sunflower Field center
# Sunflower is close to spawn, simple path

self.keyboard.walk("w", 1.5)
self.keyboard.walk("a", 0.8)
self.keyboard.walk("w", 3.2)
```

**How it works:**

1. Land from cannon
2. Walk forward toward field
3. Walk left to align
4. Walk forward into field center

## Example 2: Collect Path with Camera Adjustment

**File:** `paths/collect/wealth_clock.py`

```python
# Navigate to Wealth Clock dispenser from spawn
# Includes camera rotation to face dispenser

# Walk to clock area
self.keyboard.walk("w", 4.0)
self.keyboard.walk("d", 2.5)
self.keyboard.walk("w", 1.0)

# Rotate camera to face dispenser (optional but helpful)
for _ in range(2):
    self.keyboard.press(".")

# Small adjustment for final positioning
self.keyboard.walk("w", 0.3)
```

**How it works:**

1. Walk from spawn toward clock
2. Turn right to approach
3. Walk forward to clock
4. Rotate camera to face dispenser
5. Fine-tune position

## Example 3: Complex Multi-Stage Path

**File:** `paths/collect/blender.py`

```python
# Navigate to Blender (requires climbing ramps)
# Complex path with elevation changes

# Initial approach
self.keyboard.walk("w", 3.0)
self.keyboard.walk("d", 4.5)

# Climb first ramp (requires multiple movements)
for _ in range(3):
    self.keyboard.walk("w", 1.0)
    sleep(0.1)  # Brief pause for stability

# Navigate platform
self.keyboard.walk("d", 1.5)
self.keyboard.walk("w", 2.0)

# Climb second ramp
for _ in range(2):
    self.keyboard.walk("w", 0.8)
    sleep(0.1)

# Final positioning at blender
self.keyboard.walk("d", 0.5)
self.keyboard.walk("w", 1.2)
```

**How it works:**

1. Walk from spawn to base of ramps
2. Climb first ramp with controlled movements
3. Navigate across platform
4. Climb second ramp
5. Position at blender interface

## Example 4: Mob Run Inter-Field Path

**File:** `paths/mob_runs/clover.py`

```python
# Walk between Clover Field sections during mob runs
# Helps collect loot across entire field

# Move to opposite corner
self.keyboard.walk("w", 2.0)
self.keyboard.walk("d", 1.5)

# Sweep back
self.keyboard.walk("s", 2.5)
self.keyboard.walk("a", 1.5)
```

**How it works:**

* After killing mob in one area, sweep to other areas
* Collects any missed loot tokens
* Optional (macro works without these paths)

## Example 5: Quest Giver Path

**File:** `paths/quests/polar_bear.py`

```python
# Navigate to Polar Bear (in far corner of map)
# Long path requiring multiple stages

# Exit spawn area
self.keyboard.walk("w", 5.0)

# Navigate to far side of map
self.keyboard.walk("a", 8.0)
self.keyboard.walk("w", 10.0)

# Approach Polar Bear area
self.keyboard.walk("d", 2.0)
self.keyboard.walk("w", 3.0)

# Fine positioning
self.keyboard.walk("a", 0.5)
```

**How it works:**

1. Leave spawn heading forward
2. Walk left toward far corner
3. Walk forward to Polar Bear area
4. Approach and position near NPC

## Example 6: Vicious Bee Combat Path

**File:** `paths/vic/kill_vic/rose.py` (shortened)

```python
def run(self):
    self.viciousWalk('w', 24)
    self.viciousJump()
    sleep(0.34)
    self.viciousWalk('wd', 6.5)
    self.viciousActivateGlider()
    sleep(1.0)
    self.disableShiftLock()
    if not self.checkIfVicSummoned():
        return False
    self.viciousWalk('s', 8)
    return self.viciousKillPattern()

result = run(self)
```

**How it works:**

* Travels to the spot where Vicious Bee spawns in Rose Field
* Stops with `False` if Vicious Bee is not summoned
* Runs the kill pattern and returns whether Vicious Bee was defeated

## Example 8: Move Speed Adjusted Path

**File:** `paths/cannon_to_field/mountain_top.py`

```python
# Navigate to Mountain Top (far field)
# Adjusts for different move speed settings

# Calculate move speed adjustment
moveSpeedFactor = 18 / self.setdat["movespeed"]

# Long journey with speed adjustment
self.keyboard.walk("w", 8.0 * moveSpeedFactor)
self.keyboard.walk("d", 3.0 * moveSpeedFactor)
self.keyboard.walk("w", 5.0 * moveSpeedFactor)

# Climb mountain
for _ in range(5):
    self.keyboard.walk("w", 1.5 * moveSpeedFactor)
    sleep(0.2)

# Final positioning
self.keyboard. walk("w", 2.0 * moveSpeedFactor)
```

**How it works:**

* Calculates scaling factor based on move speed
* All walk durations scale proportionally
* Works correctly regardless of speed settings
