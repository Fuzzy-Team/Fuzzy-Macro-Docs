---
description: Best practices and advanced techniques for writing Fuzzy Macro paths.
---

# Path best practices

## Best Practices

### 1. Start from Known Positions

**Cannon-to-Field Paths:**

* Always start beside the red cannon, with its E prompt showing
* Macro calls `cannon()` before these paths, which doesn't fire the cannon. Press E in your path

**Collect Paths:**

* Usually start beside the red cannon (after `cannon()`)
* The Honey Dispenser and Gingerbread House start at the hive
* A path can travel to a field first with `self.goToField()`, as the Blue Booster path does

**Quest Paths:**

* Start beside the red cannon after `cannon()`, except Mother Bear, which starts at the hive

### 2. Keep Paths Simple

```python
# ✅ GOOD - Direct, simple path
self.keyboard.walk("w", 3.0)
self.keyboard.walk("d", 2.0)
self.keyboard.walk("w", 1.5)

# ❌ BAD - Overly complex with unnecessary movements
self.keyboard.walk("w", 1.0)
self.keyboard.walk("d", 0.5)
self.keyboard.walk("w", 0.5)
self.keyboard.walk("d", 0.5)
self.keyboard.walk("w", 1.0)
self.keyboard.walk("d", 0.5)
self.keyboard.walk("w", 0.5)
```

### 3. Test with Different Configurations

Test paths with:

* Different hive numbers (1-6)
* Different move speeds
* Lag/lower FPS
* Day and night time

### 4. Don't Include Verification

```python
# ❌ BAD - Don't add verification in paths
self.keyboard.walk("w", 3.0)
if not self.isBesideE(["wealth", "clock"]):
    self.keyboard.walk("w", 1.0)

# ✅ GOOD - Just navigation
self.keyboard.walk("w", 3.0)
# Macro handles verification after path
```

### 5. Account for Elevation Changes

```python
# For ramps, stairs, hills:
# Use shorter segments with pauses

# Climbing ramp
for _ in range(3):
    self.keyboard.walk("w", 1.0)
    sleep(0.1)  # Stability pause

# Going down stairs
self.keyboard.walk("s", 2.0)
sleep(0.2)  # Let character land
```

### 6. Add Helpful Comments

```python
# Exit spawn platform
self.keyboard.walk("w", 2.0)

# Cross bridge to main area
self.keyboard.walk("w", 5.0)

# Navigate around obstacle
self.keyboard.walk("d", 1.5)

# Final approach to dispenser
self.keyboard.walk("w", 2.5)
```

### 7. Use Diagonal Movement When Appropriate

```python
# Instead of: 
self.keyboard.walk("w", 2.0)
self.keyboard.walk("d", 2.0)

# More efficient: 
self.keyboard.multiWalk(["w", "d"], 2.0)
```

### 8. Measure Distances Incrementally

Build paths gradually:

```python
# Start with rough estimates
self.keyboard.walk("w", 3.0)  # Test - too short
self.keyboard.walk("w", 5.0)  # Test - too far
self.keyboard.walk("w", 4.0)  # Test - just right! 

# Then refine
self.keyboard.walk("w", 4.2)  # Perfect
```

### 9. Handle Field-Specific Cases

```python
# If path behavior varies by field:
# (Usually not needed, but possible)

# Get current field from macro
field = self.location

if field == "bamboo":
    self.keyboard.walk("w", 3.0)
elif field == "pine tree":
    self.keyboard.walk("w", 2.5)
else:
    self.keyboard.walk("w", 2.8)
```

## Advanced Techniques

### Dynamic Path Adjustment

```python
# Adjust based on game state
if self.night:
    # Slower at night
    duration = 3.0 * 1.1
else:
    duration = 3.0

self.keyboard.walk("w", duration)
```

### Conditional Navigation

```python
# Different paths based on configuration
if self.setdat["hive_number"] <= 3:
    # Left side hives
    self.keyboard.walk("a", 2.0)
else:
    # Right side hives
    self.keyboard.walk("d", 2.0)
```

### Reusable Path Segments

Create helper functions for common sequences:

```python
# Define reusable segment
def crossBridge():
    self.keyboard.walk("w", 5.0)
    self.keyboard.walk("d", 0.5)
    self.keyboard.walk("w", 2.0)

# Use in path
crossBridge()
self.keyboard.walk("w", 3.0)
```

### Camera-Relative Navigation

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
