---
description: Write custom gathering patterns for Fuzzy Macro to control how your character moves in a field.
---

# Pattern Creation Guide

## What are Patterns?

Patterns define the movement your character performs while gathering in fields. They determine how efficiently you collect pollen from flowers. Patterns are Python scripts located in `settings/patterns/`.

When gathering is active, the macro:

1. Navigates to your selected field
2. Positions at the start location
3. Executes your pattern repeatedly
4. Collects pollen while moving

## Pattern File Structure

Patterns are `.py` files that execute within the macro's gather function context. Basic structure:

```python
# Optional: override the default size scaling (size is already set from sizeword)
if sizeword.lower() == "xs":
    size = 0.5
elif sizeword.lower() == "s":
    size = 1
elif sizeword.lower() == "l":
    size = 2
elif sizeword.lower() == "xl":
    size = 2.5
else:
    size = 1.5  # Default: M

# Pattern movement logic
self.keyboard.walk(tcfbkey, 0.5 * size)
for _ in range(width):
    self.keyboard.walk(tclrkey, 0.17)
    self.keyboard.walk(afcfbkey, 0.5 * size)
```

**File Naming:**

* Use lowercase with underscores: `my_pattern.py`
* Avoid spaces or special characters
* Name should be descriptive: `zigzag_tight.py`, `circle_large.py`

## Available Variables

When your pattern executes, these variables are available in the namespace:

### Movement Keys

```python
tcfbkey     # True camera forward/backward key (affected by invert_fb)
afcfbkey    # Alternate forward/backward key (opposite of tcfbkey)
tclrkey     # True camera left/right key (affected by invert_lr)
afclrkey    # Alternate left/right key (opposite of tclrkey)

# Base keys (unaffected by inversions)
fwdkey      # "w" - forward
backkey     # "s" - backward
leftkey     # "a" - left
rightkey    # "d" - right
```

**Why use inverted keys?**

* Using `tcfbkey` instead of `fwdkey` respects user's "Invert Forward/Back" setting
* Using `tclrkey` instead of `leftkey` respects user's "Invert Left/Right" setting
* This makes your pattern work correctly regardless of user preferences

### Camera Controls

```python
rotleft     # "," - rotate camera left
rotright    # "." - rotate camera right
rotup       # "pageup" - rotate camera up
rotdown     # "pagedown" - rotate camera down
zoomin      # "i" - zoom in
zoomout     # "o" - zoom out
sc_space    # "space" - space key
```

### Pattern Settings

```python
size        # Float:  preset from sizeword (XS=0.25, S=0.5, M=1, L=1.5, XL=2). Many patterns set their own
alignment   # Integer: Alignment from GUI (1.5.0)
repetitions # Integer: Repetitions from GUI (1.5.0)
facingcorner # 0 by default
sizeword    # String: "XS", "S", "M", "L", or "XL" from GUI
width       # Integer: 1-8, number of pattern repetitions from GUI
```

### Macro Methods

```python
self.keyboard.walk(key, duration)        # Walk in direction for duration seconds
self.keyboard.multiWalk([keys], duration) # Walk multiple directions simultaneously
self.keyboard.press(key)                 # Press key once
sleep(seconds)                           # Sleep for specified time
```

**Walk Method Details:**

```python
# Walk forward for 1.5 seconds
self.keyboard.walk("w", 1.5)

# Walk diagonally (forward + left) for 2 seconds
self.keyboard.multiWalk(["w", "a"], 2.0)

# Press rotate right (single tap)
self.keyboard.press(".")
```

## More on patterns

* [Pattern examples](pattern-examples.md)
* [Best practices, testing and sharing](pattern-testing.md)
* [Converting AHK patterns](converting-ahk-patterns.md)
