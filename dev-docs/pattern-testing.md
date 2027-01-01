---
description: Best practices for Fuzzy Macro patterns, and how to test, debug and share them.
---

# Testing and sharing patterns

## Best Practices

* **Scale movements by `size` and repeat with `width`**, so the GUI controls keep working. See [Pattern Creation Guide](pattern-creation-guide.md) for the injected `size` defaults and `sizeword` if you want custom scaling.
* **Use `tcfbkey`, `afcfbkey`, `tclrkey` and `afclrkey`** so your pattern respects the user's invert settings.
* **Test multiple sizes (XS–XL) and widths (1–8)** across small, medium and large fields.
* **Cover the field cleanly** without excessive overlap, drift, or getting stuck.
* **Add a header comment** describing what the pattern does, which fields suit it, and what `size` and `width` change.

## Testing & Debugging

1. Select a test field on the **Gather** tab using your pattern.
2. Set gathering time to 1–2 minutes and disable other tasks.
3. Start the macro and watch for missed areas, overlapping paths, drift, or getting stuck.
4. Test across different sizes (XS–XL), widths (1–8), and field sizes (for example Sunflower, Bamboo and Pepper).

If your pattern is too large or small, multiply `size` at the top of the file (or scale horizontal and vertical movements separately).

### Check Pattern Output

Pattern errors appear in:

* Terminal/console output
* Discord (if set up): **Gather Pattern Failed**. The macro then uses `e_lol` for the rest of that gather.

## Additional Resources

* **Pattern Inspiration**: Check existing patterns in `settings/patterns/`
* **Natro Macro Patterns**: Many patterns are compatible with [conversion](converting-ahk-patterns.md)
* **Discord Community**: Share patterns and get help at [https://discord.gg/rGRVG8Rpsb](https://discord.gg/rGRVG8Rpsb)
* **Pattern Creation Guide**: Variables and methods in the [Pattern Creation Guide](pattern-creation-guide.md)

## Contributing Patterns

1. Test across different fields, sizes, and widths.
2. Add a header comment explaining what the pattern does and what `size` and `width` control.
3. Share in the Discord community or open a PR.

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

# Optional custom size scaling (size is already set from sizeword)
# Pattern logic
```
