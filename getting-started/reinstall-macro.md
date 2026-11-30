---
description: >-
  This will keep your settings and patterns; this is mostly used to undo beta
  updates that were buggy.
---

# Reinstall macro (macOS)

Running the installer again reinstalls the macro. Your profiles, patterns and data are kept, and the old folder goes to the Trash.

Open Terminal and paste this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)"
```

This installs the newest stable release. To install a test build instead, add `beta` (newest release, including pre-releases) or `main` (latest commit) after the closing quote:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)" _ beta
```

## Macro is not in Downloads

The installer reinstalls the macro in your Downloads folder. If your Fuzzy Macro folder is somewhere else, use the migrate command instead. It asks you to pick your macro folder, and takes the same `beta` and `main` options.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/migrate_from_existance.command)"
```

{% hint style="warning" %}
**PLEASE make sure you select the folder of your old macro folder when prompted by Finder.**
{% endhint %}

## Reinstall old version

If you need to, for whatever reason, reinstall an old version, you can run this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/update_from_commit.command)"
```

And then provide a commit ID/beta tester ID to roll back your macro to that version. You can get a tester ID from the Discord server.

## Windows

Run the Windows install command from [How to Install](how-to-install.md) again. It keeps your profiles, patterns and data, and sends the old folder to the Recycle Bin.
