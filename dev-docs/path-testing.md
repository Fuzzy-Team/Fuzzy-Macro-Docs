---
description: Test, debug, fix and share your Fuzzy Macro paths.
---

# Testing and sharing paths

## Testing & Debugging

### Manual Path Testing

Test paths directly from Python console or test script:

```python
# Create macro instance
macro = MacroInstance(...)

# Test cannon-to-field path
macro.cannon()
macro.runPath("cannon_to_field/sunflower")

# Test collect path
macro. cannon()
macro.runPath("collect/wealth_clock")
```

### Check End Position

After running path:

1.  **For collect paths**: Check if player is beside dispenser

    ```python
    # Macro will verify: 
    reached = self.isBesideE(["wealth", "clock"])
    ```
2. **For field paths**: Check if player is in field center
   * Observe where character ends up
   * Should be near center of field
3.  **For quest paths**: Check if E prompt appears

    ```python
    # Macro will verify:
    reached = self.isBesideE(["talk", "polar", "bear"])
    ```

### Adjust Timings

If path over/undershoots:

```python
# Undershoots (too short)
self.keyboard.walk("w", 3.0)  # Original
self.keyboard.walk("w", 3.5)  # Add 0.5 seconds

# Overshoots (too far)
self.keyboard.walk("w", 3.0)  # Original
self.keyboard.walk("w", 2.5)  # Subtract 0.5 seconds
```

Make small adjustments (0.1-0.3 seconds) and re-test.

### Test with Different Move Speeds

```python
# Test with slower move speed
self.setdat["movespeed"] = 12

# Test with faster move speed
self.setdat["movespeed"] = 24

# If path fails, add speed adjustment: 
moveSpeedFactor = 18 / self.setdat["movespeed"]
self.keyboard.walk("w", 3.0 * moveSpeedFactor)
```

### Use Screen Recording

1. Enable screen recording/streaming in macro
2. Record path execution
3. Review frame-by-frame
4. Identify exact failure point
5. Adjust specific segment

### Common Path Issues

| Issue                                 | Cause                      | Solution                              |
| ------------------------------------- | -------------------------- | ------------------------------------- |
| Path overshoots                       | Walk duration too long     | Decrease walk times                   |
| Path undershoots                      | Walk duration too short    | Increase walk times                   |
| Character gets stuck                  | Obstacle in path           | Add navigation around obstacle        |
| Path works on one hive but not others | Hive-specific positioning  | Macro handles this before path        |
| Path fails at night                   | Visual navigation          | Paths should work day/night           |
| Path fails with lag                   | Timing-dependent movements | Add small sleeps, make more forgiving |

### Debug with Logs

Add temporary debug output:

```python
# Before path
print("Starting path to Wealth Clock")

# During path
self.keyboard.walk("w", 3.0)
print("Walked forward 3.0 seconds")

self.keyboard.walk("d", 2.0)
print("Walked right 2.0 seconds")

# After path
print("Path complete")
```

## Path Troubleshooting

### Path Not Executing

**Check file name:**

```python
# File must match field/collectible name exactly
sunflower. py        # ✅ Correct
Sunflower.py        # ❌ Wrong case
sun_flower.py       # ❌ Wrong format
```

**Check file location:**

```python
paths/cannon_to_field/sunflower.py  # ✅ Correct location
paths/sunflower.py                   # ❌ Wrong location
```

### Path Partially Works

**Check for syntax errors:**

```python
# Missing colon
for _ in range(3)
    self.keyboard.walk("w", 1.0)  # ❌ Error

# Correct
for _ in range(3):
    self.keyboard.walk("w", 1.0)  # ✅ OK
```

**Check indentation:**

```python
# Wrong indentation
for _ in range(3):
self.keyboard.walk("w", 1.0)  # ❌ Error

# Correct indentation
for _ in range(3):
    self.keyboard.walk("w", 1.0)  # ✅ OK
```

### Path Fails Verification

**Adjust final positioning:**

```python
# Path ends too far from target
self.keyboard.walk("w", 5.0)

# Add fine adjustment
self.keyboard.walk("w", 5.0)
self.keyboard.walk("w", 0.5)  # Extra 0.5s to reach E prompt
```

## Contributing Paths

### Before Submitting

1. **Test thoroughly**:
   * Test 10+ times
   * Test from full stop
   * Test with different move speeds
   * Test day and night
2. **Verify success rate**:
   * Should succeed 95%+ of time
   * Note any failure conditions
3. **Document**:
   * Add comments explaining path
   * Note any special requirements
4. **Follow conventions**:
   * Use standard file naming
   * Place in correct directory
   * Keep code clean and simple

### Submission Template

```python
"""
Path: [Path Name]
Type: [cannon_to_field / collect / mob_run / etc.]
Description: [What this path does]
Start Position: [Where path begins]
End Position: [Where path ends]
Requirements: [Any special requirements]
Tested: [Yes/No and conditions]
Author: [Your Name]
Date: [Creation Date]
"""

# Path code here
```

## Additional Resources

* **Existing Paths**: Browse `paths/` directory for examples
* **Discord Community**: Share patterns and get help at [https://discord.gg/c4XM7XJjrP](https://discord.gg/c4XM7XJjrP)
* **Documentation**: [https://fuzzy-team.gitbook.io/fuzzy-macro](https://fuzzy-team.gitbook.io/fuzzy-macro)

See [Credits and notes](../about/credits-and-notes.md).
