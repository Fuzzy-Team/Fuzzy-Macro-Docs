---
description: Example Fuzzy Macro paths for fields, dispensers, mob runs, quest givers and Vicious Bee.
---

# Path examples

{% hint style="info" %}
These are simplified to show how a path is put together. The macro's own files with these names are different, and the distances here won't work in the game.
{% endhint %}

## Example 1: Simple Cannon-to-Field Path

**File:** `paths/cannon_to_field/sunflower.py`

```python
# Path from the red cannon to Sunflower Field center

# Fire the cannon and wait to land
self.keyboard.slowPress("e")
sleep(3)

self.keyboard.walk("w", 1.5)
self.keyboard.walk("a", 0.8)
self.keyboard.walk("w", 3.2)
```

## Example 2: Collect Path with Camera Adjustment

**File:** `paths/collect/wealth_clock.py`

```python
# Navigate to Wealth Clock dispenser from the red cannon
# Includes camera rotation to face dispenser

# Fire the cannon and wait to land
self.keyboard.slowPress("e")
sleep(3)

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

## Example 3: Mob Run Inter-Field Path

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

These paths are optional (the macro works without them).

## Example 4: Vicious Bee Combat Path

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
    return self.viciousFight()

result = run(self)
```

**How it works:**

* Travels to the spot where Vicious Bee spawns in Rose Field
* Stops with `False` if Vicious Bee is not summoned
* Fights Vicious Bee and returns whether Vicious Bee was defeated

See the [Path Creation Guide](path-creation-guide.md) for the methods these use, and [Testing and sharing paths](path-testing.md) to try your own.
