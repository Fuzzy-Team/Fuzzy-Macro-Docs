---
description: Turn off macOS Game Mode for Roblox on macOS 14 Sonoma or later, and what to do if it keeps turning back on.
---

# Disable game mode

{% hint style="warning" %}
For macOS 14.0+ (Sonoma) only
{% endhint %}

{% stepper %}
{% step %}
### Disable Game Mode in Roblox (quick)

* Launch Roblox and make it fullscreen.
* Click the controller icon in the menu bar and disable Game Mode.

_Sometimes it turns on by itself, so check regularly to make sure it's off. If you are unable to turn it off, try restarting your Mac._

![](../.gitbook/assets/setup/game-mode-menu.jpg)
{% endstep %}

{% step %}
### If Game Mode Won't Turn Off (pause/auto-reenable issues)

Follow these steps to kill the gamepolicyd process in Activity Monitor:

* Open Activity Monitor (Applications > Utilities).

![](../.gitbook/assets/setup/open-activity-monitor.jpg)

*   Press the magnifying-glass icon and search:

    Copy:

    ```
    gamepolicyd
    ```

![](../.gitbook/assets/setup/search-gamepolicyd.jpg)

* Double-click the process (the only one shown) and ensure the process window appears as below:

![](../.gitbook/assets/setup/gamepolicyd-process.jpg)

* Press the Quit button and choose Force Quit.

![](../.gitbook/assets/setup/gamepolicyd-force-quit.jpg)

Alternatively:

* Back on the search results, select gamepolicyd (click ONCE) and press the "x" in a hexagon in the upper-left to quit.

![](../.gitbook/assets/setup/gamepolicyd-stop-button.jpg)

Note: gamepolicyd will start to back up after being force-quit (this is normal).

* After force-quitting, you should be able to turn off Game Mode. Go to the upper-right and press the game controller icon.

![](../.gitbook/assets/setup/game-mode-off.jpg)
{% endstep %}
{% endstepper %}

Next: [Important settings](../first-run/important-settings.md).
