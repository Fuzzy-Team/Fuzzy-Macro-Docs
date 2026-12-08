---
description: Switch from Existance Macro to Fuzzy Macro on macOS with one Terminal command that reads your old macro folder.
---

# Migrating from Existance Macro

**Moving from Existance Macro:**

To do so, open Terminal and paste this command.

Command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/migrate_from_existance.command)"
```

{% hint style="warning" %}
**PLEASE make sure you select the folder of your old macro folder when prompted by Finder.**
{% endhint %}
