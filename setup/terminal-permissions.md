---
description: Give Terminal the macOS permissions Fuzzy Macro needs. Try this first if the macro can't see what's on screen.
---

# Terminal Permissions

{% hint style="info" %}
This page is for the command-line installer. If you use the [Fuzzy Macro Launcher](../getting-started/how-to-install.md#allow-permissions-macos), manage permissions there instead (**Settings > Setup > Open Setup**).
{% endhint %}

{% hint style="info" %}
If you don't see Terminal in the list of apps, you can add it by clicking the "+" button under the list and selecting Terminal from Applications -> Utilities.
{% endhint %}

{% hint style="info" %}
If there's no "+" button, you might have to skip this for now. You can revisit this after you run the macro, as Terminal might show up.

Note that Automation doesn't have the "+" button — if you don't see Terminal in that category, add it after you run the macro.
{% endhint %}

Enable Terminal for these categories:

* Full Disk Access (lets macro access other macro files)
* Accessibility (lets macro send keypresses)
* Screen Recording (lets macro read the screen)
* Input Monitoring (lets macro detect keypresses)

If Terminal does not show up there, it should appear after running the macro.

When you start the macro, it checks Accessibility and Screen & System Audio Recording (called Screen Recording on older macOS) and asks macOS for any that are missing. After you allow them, start the macro again.

{% hint style="info" %}
macOS 10.12 to 10.14 has no Screen Recording category. If the macro still can't see the screen there, update to the latest beta.
{% endhint %}

{% hint style="warning" %}
NOTE: On older macOS versions, some of these categories may not show up, which is normal.
{% endhint %}

<details>

<summary>Sample for older macOS versions</summary>

![](../.gitbook/assets/setup/accessibility-older-macos.jpg)

</details>

<details>

<summary>Sample for newer macOS versions</summary>

![](../.gitbook/assets/setup/accessibility-newer-macos.jpg)

</details>
