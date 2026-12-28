---
description: The Roblox camera, movement and display settings to use when running Fuzzy Macro in Bee Swarm Simulator.
---

# Roblox Settings

Make sure your Roblox settings are set as follows:

* Camera Mode: **Classic**
* Camera Sensitivity: **1** when using Vic Hop or Stinger Hunt
* Movement Mode: **Default (Keyboard)**
* Fullscreen: **On**
* Performance Stats: **Off**
* Micro Profiler: **Off**
* Camera Inverted: **Off**
* UI Navigation Toggle: **On**
* Experience Language: **English**
* Background Transparency: **0**

Vic Hop and Stinger Hunt use mouse camera movements that require sensitivity 1. This also changes how fast the camera turns when you play manually. Fuzzy does not change this Roblox setting for you.

## Warnings when you press Start (1.5.1)

The macro reads Roblox's saved settings when you press **Start**, without changing them, and tells you about ones that will break the run:

* **Performance Stats** or **Micro Profiler** is on.
* **Camera Mode** is not Classic.
* **Movement Mode** is Click to Move.
* **Camera Inverted** is on.
* **Shift Lock Switch** is off while the profile uses Shift Lock.
* **Camera Sensitivity** doesn't suit Vic Hop or Stinger Hunt.

On Windows it also warns when the display scale isn't 100%. It only warns: the macro still starts. No warning doesn't guarantee that every setting is right, so check the list above.

{% hint style="info" %}
NOTE: If you are using fast flags, ensure that "DFIntDebugFRMQualityLevelOverride" is set to 4 or above. (If you don't know what that is you can ignore it)
{% endhint %}

Next: [Enable Roblox scaling](enable-roblox-scaling.md) on macOS, or [Important settings](../first-run/important-settings.md) on Windows.
