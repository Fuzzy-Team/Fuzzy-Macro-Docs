---
description: Test, debug, fix and share your Fuzzy Macro paths.
---

# Testing and sharing paths

## Testing & Debugging

Enable the matching task in the macro (for example, the field, collectible or quest), run the macro, and watch the route.

### Check End Position

After running path:

1. **For collect paths**: Check if player is beside dispenser (`self.isBesideE(["wealth", "clock"])`)
2. **For field paths**: Check if player is near the center of the field
3. **For quest paths**: Check if E prompt appears (`self.isBesideE(["talk", "polar", "bear"])`)

### Adjust Timings

If the path overshoots or undershoots, adjust the walk duration in small steps (0.1-0.3 seconds) and re-test.

### Use Screen Recording

1. Record your screen, or watch the stream
2. Run the path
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

## Path Troubleshooting

### Path Not Executing

**Check file name:**

```python
# File must match field/collectible name exactly
sunflower.py        # ✅ Correct
Sunflower.py        # ❌ Wrong case
sun_flower.py       # ❌ Wrong format
```

**Check file location:**

```python
paths/cannon_to_field/sunflower.py  # ✅ Correct location
paths/sunflower.py                   # ❌ Wrong location
```

## Contributing Paths

### Before Submitting

1. **Test thoroughly**: 10+ times, from a full stop, with different move speeds, day and night
2. **Verify success rate**: should succeed 95%+ of the time; note any failure conditions
3. **Document**: add comments explaining the path and any special requirements
4. **Follow conventions**: standard file naming, correct directory, clean code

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
* **Discord Community**: Share paths and get help at [https://discord.gg/rGRVG8Rpsb](https://discord.gg/rGRVG8Rpsb)
* **Path Creation Guide**: Methods and folders in the [Path Creation Guide](path-creation-guide.md)
