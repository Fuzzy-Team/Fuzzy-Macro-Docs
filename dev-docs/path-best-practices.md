---
description: Best practices and advanced techniques for writing Fuzzy Macro paths.
---

# Path best practices

## Best Practices

### 1. Start from Known Positions

* Cannon paths (`cannon_to_field`, most `collect`, and most `quests`) start beside the red cannon after `cannon()`. Press E in your path to fire it.
* A collect path can travel to a field first with `self.goToField()`, as the Blue Booster path does.

### 2. Test with Different Configurations

Test paths with:

* Different hive numbers (1-6)
* Different move speeds
* Lag/lower FPS
* Day and night time

### 3. Don't Include Verification

```python
# ❌ BAD - Don't add verification in paths
self.keyboard.walk("w", 3.0)
if not self.isBesideE(["wealth", "clock"]):
    self.keyboard.walk("w", 1.0)

# ✅ GOOD - Just navigation
self.keyboard.walk("w", 3.0)
# Macro handles verification after path
```

### 4. Account for Elevation Changes

```python
# Climbing ramp
for _ in range(3):
    self.keyboard.walk("w", 1.0)
    sleep(0.1)  # Stability pause

# Going down stairs
self.keyboard.walk("s", 2.0)
sleep(0.2)  # Let character land
```

### 5. Use Diagonal Movement When Appropriate

```python
# Instead of:
self.keyboard.walk("w", 2.0)
self.keyboard.walk("d", 2.0)

# More efficient:
self.keyboard.multiWalk(["w", "d"], 2.0)
```

## Camera-Relative Navigation

Maintain orientation during complex paths:

```python
# Reset camera to known position
for _ in range(4):
    self.keyboard.press("pageup")

# Navigate with known camera angle
self.keyboard.walk("w", 3.0)
self.keyboard.press(".")  # Turn 45° right
self.keyboard.walk("w", 2.0)
```

See the [Path Creation Guide](path-creation-guide.md) for every method, and [Testing and sharing paths](path-testing.md) to try your path.
