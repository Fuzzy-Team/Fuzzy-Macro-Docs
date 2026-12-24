---
description: Convert Natro Macro AHK patterns to Fuzzy Macro Python patterns, automatically or by hand.
---

# Converting AHK patterns

The macro includes an automatic AHK-to-Python converter for Natro Macro patterns.

## Automatic Conversion

Place `.ahk` pattern files in `settings/patterns/`. On macro startup:

```python
# Macro automatically converts .ahk files to .py
ahkPatterns = [x for x in os.listdir(patterns_dir) if ".ahk" in x]
for pattern in ahkPatterns: 
    python = ahkPatternToPython(ahk)
    # Saves as .py file with same name
```

You can also use **Import Patterns** on the Gather tab and pick `.py` or `.ahk` files. An `.ahk` file is converted right away, so you see an error immediately if it cannot be converted. At startup the macro only converts `.ahk` files that changed since the last conversion.

{% hint style="warning" %}
## Not all AHK patterns can be converted properly, manual conversion may be needed to fix some bugs.
{% endhint %}

## Manual Conversion

If automatic conversion fails, convert manually using these equivalents:

**Basic Movement**

**AHK:**

```ahk
Send {w down}
Sleep 1000
Send {w up}
```

**Python:**

```python
self.keyboard.walk("w", 1.0)
```

**Loops**

**AHK:**

```ahk
Loop %reps%
{
    ; Movement commands
}
```

**Python:**

```python
for i in range(width):
    # Movement commands
```

**Natro's nm\_Walk Function**

**AHK:**

```ahk
nm_Walk(2, FwdKey)
nm_Walk(1.5, LeftKey)
```

**Python:**

```python
self.keyboard.walk(tcfbkey, 2)
self.keyboard.walk(tclrkey, 1.5)
```

**Common Replacements**

| AHK           | Python        |
| ------------- | ------------- |
| `reps`        | `width`       |
| `a_index`     | `i`           |
| `&&`          | `and`         |
| \`            |               |
| `;` (comment) | `#` (comment) |
| `:=`          | `=`           |
| `sqrt`        | `math.sqrt`   |
| `Sleep 500`   | `sleep(0.5)`  |

## Full Conversion Example

**Before (AHK):**

```ahk
; Simple zigzag pattern
Loop %reps%
{
    Send {w down}
    Sleep 500
    Send {w up}
    
    Send {a down}
    Sleep 200
    Send {a up}
    
    Send {s down}
    Sleep 500
    Send {s up}
    
    Send {a down}
    Sleep 200
    Send {a up}
}
```

**After (Python):**

```python
# Simple zigzag pattern
for i in range(width):
    self.keyboard.walk("w", 0.5)
    self.keyboard.walk("a", 0.2)
    self.keyboard.walk("s", 0.5)
    self.keyboard.walk("a", 0.2)
```

**Better (Python with proper keys):**

```python
# Simple zigzag pattern (respects inversions)
for i in range(width):
    self.keyboard.walk(tcfbkey, 0.5 * size)
    self.keyboard.walk(tclrkey, 0.2 * size)
    self.keyboard.walk(afcfbkey, 0.5 * size)
    self.keyboard.walk(tclrkey, 0.2 * size)
```

See the [Pattern Creation Guide](pattern-creation-guide.md) for every variable, and [Testing and sharing patterns](pattern-testing.md) to check the result.
