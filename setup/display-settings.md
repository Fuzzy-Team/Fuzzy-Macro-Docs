---
description: Screen resolutions and color settings Fuzzy Macro needs to detect what's on screen in Bee Swarm Simulator.
---

# Display Settings

## Display Resolutions

Your screen resolution should be one of the following options for optimal performance. If your screen resolution isn't one of these, it can mess up certain features like planter in inventory detection. (This list is not guaranteed to work.)

```
5120x2880
4480x2520
3840x2486
4096x2304
3600x2338
3840x2160
3584x2240
3456x2234
3420x2224
3420x2214
3360x2100
3024x1964
2940x1912
2880x1800
3440x1440
2560x1600
2560x1440
1920x1080
1366x768
1280x800
```

## Display scale (Windows)

Set **Windows Settings → System → Display → Scale** to **100%**, then restart Roblox. From 1.5.1 the macro warns about any other scale when you press **Start**.

## 1080p virtual display (macOS 13 or later)

If your screen is not one of the resolutions above, turn on **Config → Display & AI → Use Virtual Display** and pick a **Resolution** of 1920x1080, 1600x900 or 1366x768. Before 1.5.1 it is under **Config → App Settings → Display**, and before 1.5.0 it only does 1080p. The macro runs Roblox at that size so detection stays consistent on Retina screens. The change applies the next time you start the macro.

## Color settings (macOS)

From launcher 0.8.0, the [Fuzzy Macro Launcher](../launcher/fuzzy-macro-launcher.md) sets your main display to sRGB each time you launch the macro. It stays that way after the macro closes. If you use an older launcher or the command-line installer, set it yourself.

Set your color profile to "sRGB IEC61966-2.1"\
Alternatively, set your preset to "Internet & Web (sRGB)"

![](../.gitbook/assets/setup/display-settings.png)

![](../.gitbook/assets/setup/color-profile.jpg)

![](../.gitbook/assets/setup/color-preset.jpg)

Next: [Keyboard Settings](keyboard-settings.md) on macOS, or [Roblox Settings](roblox-settings.md) on Windows.
