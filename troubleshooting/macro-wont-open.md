---
description: Fix a macro that is blocked by macOS, shows no window, or ignores the start key.
---

# The macro won't open

## Blocked by macOS

There are mainly two different errors:

**Error: Unidentified Developer**

![](../.gitbook/assets/troubleshooting/unidentified-developer.jpg)

_The screenshot shows the old file name, `e_macro.command`. The file is now called `run_macro.command`._

To fix this, right-click `run_macro.command` and press Open.

**Error: Could not verify it is free of malware**

![](../.gitbook/assets/troubleshooting/not-opened.png)

{% stepper %}
{% step %}
### Open anyway

Go to System Settings -> Privacy and Security -> scroll all the way down -> click "Open Anyway" for `run_macro.command`.
{% endstep %}
{% endstepper %}

## No window appears

The first start can take a while. Keep Terminal open. The window opens in Google Chrome, another Chromium browser, or your default browser. If nothing appears, go to `http://localhost:8000`. If something else is using that port, the macro takes the next free one, so try `8001`.

If you turned on the [launcher window](../launcher/managing-instances.md#launcher-window), Fuzzy Macro opens there instead. The first launch takes longer because it downloads Chromium.

## F1 does nothing

* Press **Fn + F1** if your top row controls brightness and volume.
* Check that Terminal has **Input Monitoring** and **Accessibility**. See [Terminal Permissions](../setup/terminal-permissions.md).
* Look in Terminal for a crash message. If there is one, see [Getting support](getting-support.md).

## Python or library errors

See [Install and Python errors](install-errors.md).
