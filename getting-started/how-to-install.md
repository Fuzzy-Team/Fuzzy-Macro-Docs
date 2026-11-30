---
description: This is how to install the macro on macOS or Windows.
---

# How to Install

{% hint style="danger" %}
Guide for migrating from Existance macro (macOS) has been moved to here: [https://fuzzy-team.gitbook.io/fuzzy-macro/getting-started/migrating-from-existance-macro](https://fuzzy-team.gitbook.io/fuzzy-macro/getting-started/migrating-from-existance-macro)
{% endhint %}

## **Installing on macOS:**

The installer works on macOS 10.12 and newer, on both Apple silicon and Intel Macs.

To install, open Terminal and paste this command.

Command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/macos/install.command)"
```

## Installing on Windows (beta):

Open up PowerShell (as Administrator) and paste this command:

```ps1
& ([ScriptBlock]::Create((irm "https://raw.githubusercontent.com/Fuzzy-Team/macro-auto-install/refs/heads/main/windows/install.ps1"))) main
```

The `main` at the end installs the latest commit, which is the only version with Windows support so far.

{% hint style="warning" %}
Windows is not yet 100% working or supported. More info here: [https://discord.gg/c4XM7XJjrP](https://discord.gg/c4XM7XJjrP)
{% endhint %}

## Test builds

Both installers take an optional version after the command:

* `stable` (default): the newest release marked Latest
* `beta`: the newest release, including pre-releases
* `main`: the latest commit

On macOS, add it after the closing quote, for example `_ beta`. On Windows, add it at the very end, as in the command above.

{% hint style="success" %}
After running the installer, go through the remaining pages; all pages before the Discord setup section are mandatory. If the installer stops with an error, fix the error it shows and run the command again. **The rest of the pages do not need to be done if you have used Existance Macro previously.**
{% endhint %}

