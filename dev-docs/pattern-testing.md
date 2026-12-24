---
description: Best practices for Fuzzy Macro patterns, and how to test, debug and share them.
---

# Testing and sharing patterns

## Best Practices

### 1. Always Include Size Handling

Every pattern must convert the size setting:

```python
if sizeword.lower() == "xs":
    size = 0.5
elif sizeword.lower() == "s":
    size = 1
elif sizeword.lower() == "l":
    size = 2
elif sizeword.lower() == "xl":
    size = 2.5
else:
    size = 1.5  # Medium (default)
```

You can customize the multipliers for your pattern's needs:

```python
# Tighter pattern
if sizeword.lower() == "xs":
    size = 0.25
elif sizeword.lower() == "s":
    size = 0.5
# ... 

# Or add additional scaling
size = size / 5.5  # Make pattern much tighter
```

### 2. Scale All Movements by Size

```python
# ✅ GOOD - Scales with size
self.keyboard.walk(tcfbkey, 0.5 * size)  

# ❌ BAD - Ignores user's size setting
self.keyboard.walk(tcfbkey, 0.5)
```

### 3. Use Width for Repetitions

```python
# ✅ GOOD - Respects width setting
for _ in range(width):
    self.keyboard.walk(tcfbkey, 1.0 * size)
    self.keyboard.walk(tclrkey, 0.5 * size)

# ❌ BAD - Hardcoded repetitions
for _ in range(5):
    self.keyboard.walk(tcfbkey, 1.0 * size)
```

### 4. Use Inverted Keys for Pattern Logic

```python
# ✅ GOOD - Respects invert settings
self.keyboard.walk(tcfbkey, 1.0)   # Forward (respects Invert F/B)
self.keyboard.walk(tclrkey, 0.5)   # Left (respects Invert L/R)

# ❌ BAD - Ignores invert settings
self.keyboard.walk(fwdkey, 1.0)    # Always forward
self.keyboard.walk(leftkey, 0.5)   # Always left
```

### 5. Test Multiple Sizes

Always test your pattern with different size settings:

* **XS**: Very tight, small areas
* **S**: Small fields or dense gathering
* **M**: Default, balanced coverage
* **L**: Large fields, spread out
* **XL**: Very large fields, maximum coverage

### 6. Add Clear Comments

```python
# Position character at pattern start point
self.keyboard.walk(afcfbkey, 0.5 * size)

# Top horizontal line of E shape
for _ in range(width):
    self.keyboard.walk(tclrkey, 0.17)
    
# Downward vertical sweep with lateral movement
for _ in range(width):
    self.keyboard.walk(tcfbkey, 0.5 * size)
    self.keyboard.walk(afclrkey, 0.17)
```

### 7. Handle Special Cases

```python
# For Digital Bee users - add pause after camera rotations
digistops = False  # User can change this at top of pattern

if digistops:  
    sleep(0.8)

# Field-specific adjustments
passivefdc = 0.3  # Passive field drift compensation

# Adjust for different field shapes
if "bamboo" in field_name:   # Would need to pass field name
    size *= 1.2  # Bamboo is larger
```

### 8. Keep Patterns Efficient

```python
# ✅ GOOD - Continuous movement
self.keyboard.walk("w", 2.0)
self.keyboard.walk("a", 1.0)

# ❌ BAD - Unnecessary stops
self.keyboard.walk("w", 1.0)
sleep(0.5)
self.keyboard.walk("w", 1.0)
sleep(0.5)
```

### 9. Consider Field Coverage

Good patterns should:

* Cover most of the field area
* Avoid revisiting the same spots too much
* Work in fields of different shapes
* Adapt to size/width settings

```python
# Balanced coverage example
for _ in range(width):
    # Forward sweep
    self.keyboard.walk(tcfbkey, 2.0 * size)
    # Lateral shift
    self.keyboard.walk(tclrkey, 0.3 * size)
    # Backward sweep
    self.keyboard.walk(afcfbkey, 2.0 * size)
    # Lateral shift
    self.keyboard.walk(tclrkey, 0.3 * size)
```

### 10. Document Pattern Behavior

Add a header comment explaining your pattern:

```python
"""
Pattern:  Spiral Outward
Description: Starts at center and spirals outward in expanding squares
Best for: Square fields (Clover, Dandelion, Sunflower)
Width: Controls number of spiral loops
Size: Controls distance between spiral rings
Author: YourName
"""

# Pattern code here... 
```

## Testing & Debugging

### Testing Patterns

**1. Enable a Test Field**

In the macro GUI:

* Select a field to use your pattern
* Set gathering time to 1-2 minutes (quick tests)
* Enable only that field
* Disable other tasks

**2. Watch the Pattern Execute**

* Start the macro
* Observe if the pattern covers the field well
* Look for:
  * Missed areas
  * Overlapping paths
  * Drift over time
  * Getting stuck

**3. Adjust Size Scaling**

If pattern is too large/small, adjust size multipliers:

```python
# Pattern is too large
size = size * 0.8  # Make pattern 20% smaller

# Pattern is too small
size = size * 1.2  # Make pattern 20% larger

# Pattern needs different proportions
size_horizontal = size * 1.0
size_vertical = size * 0.7  # Make vertical movements shorter
```

**4. Test All Size Settings**

Test each size from the GUI:

```
XS → Should work in very tight spaces
S  → Should work in small areas
M  → Should be balanced (most common)
L  → Should cover large areas
XL → Should maximize coverage
```

**5. Test All Width Settings**

Test width values 1-8:

```
Width 1 → Minimal repetitions
Width 4 → Moderate coverage
Width 8 → Maximum repetitions
```

### Check Pattern Output

**View Logs**

Pattern errors appear in:

* Terminal/console output
* Discord (if set up): "Gather Pattern Failed". The macro then uses `e_lol` for the rest of that gather

**Common Errors**

```python
# Error: NameError: name 'tcfbkey' is not defined
# Fix: Check spelling, use correct variable names

# Error: TypeError: unsupported operand type(s)
# Fix:  Ensure size is defined, check math operations

# Error: SyntaxError
# Fix: Check for missing colons, parentheses, quotes
```

### Debug with Print Statements

```python
# Add debug prints to see what's happening
print(f"Size: {size}, Width: {width}")
print(f"Moving forward for {1.0 * size} seconds")

self.keyboard.walk(tcfbkey, 1.0 * size)
print("Forward movement complete")
```

### Test in Different Fields

Your pattern should work reasonably well in:

* Small fields (Sunflower, Dandelion, Mushroom)
* Medium fields (Blue Flower, Bamboo, Rose)
* Large fields (Pepper, Pumpkin, Cactus)

### Record and Review

* Record your screen with QuickTime or Xbox Game Bar
* Record a full pattern cycle
* Review footage to identify issues
* Make adjustments based on observations

## Additional Resources

* **Pattern Inspiration**: Check existing patterns in `settings/patterns/`
* **Natro Macro Patterns**: Many patterns are compatible with [conversion](converting-ahk-patterns.md)
* **Discord Community**: Share patterns and get help at [https://discord.gg/rGRVG8Rpsb](https://discord.gg/rGRVG8Rpsb)
* **Pattern Creation Guide**: Variables and methods in the [Pattern Creation Guide](pattern-creation-guide.md)

## Contributing Patterns

If you create useful patterns:

1. **Test thoroughly** across different fields and scenarios
2. **Add clear comments** explaining the pattern logic
3. **Include size handling** and width support
4. **Test all size/width combinations**
5. **Share in Discord** community
6. **Consider submitting a PR** to the repository

### Pattern Template

```python
"""
Pattern Name: [Your Pattern Name]
Description: [What the pattern does]
Best For: [Which fields work best]
Width: [What width controls]
Size: [What size controls]
Author: [Your Name]
Date: [Creation Date]
"""

# Size conversion
if sizeword.lower() == "xs":
    size = 0.5
elif sizeword.lower() == "s":
    size = 1
elif sizeword.lower() == "l":
    size = 2
elif sizeword.lower() == "xl":
    size = 2.5
else:
    size = 1.5

# Configuration (optional)
# Add any user-configurable variables here

# Pattern logic
# Your pattern movement code here
```

See [Credits and notes](../about/credits-and-notes.md).
