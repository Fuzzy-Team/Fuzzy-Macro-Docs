---
description: Switch from Existance Macro to Fuzzy Macro on macOS and keep your profiles, patterns and settings.
---

# Migrating from Existance Macro

These steps are for macOS. For how the two macros differ, see [Fuzzy Macro vs Existance Macro](../about/fuzzy-vs-existance.md).

## Fuzzy Macro Launcher (recommended)

You need launcher 0.8.0 or newer.

1. [Install the launcher](how-to-install.md#install-the-launcher) and [allow its permissions](how-to-install.md#allow-permissions-macos).
2. If the launcher found your old folder, press **Migrate Existance Macro**, then **Continue**. Otherwise press **+**, choose **Migrate Existance Macro…** and pick the folder that holds `e_macro.command`.
3. Choose a version and press **Migrate**.

The launcher makes a new instance and copies your profiles, patterns, settings, user data and AI models into it. Your Existance Macro folder isn't changed.

Afterwards it offers to move `bss-macro-env`, the old Python environment, to the Trash. Keep it if you still want to run Existance Macro.

## Terminal (alternative)

This turns your Existance Macro folder into Fuzzy Macro instead of making a new copy. Open Terminal and paste this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/migrate_from_existance.command)"
```

{% hint style="warning" %}
**PLEASE make sure you select the folder of your old macro folder when prompted by Finder.**
{% endhint %}

Then check your [Terminal Permissions](../setup/terminal-permissions.md).

## Next steps

Check your [Important settings](../first-run/important-settings.md), then follow [Running the Macro](../first-run/running-the-macro.md).
