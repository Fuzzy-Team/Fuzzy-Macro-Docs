---
description: Install the Fuzzy Macro Launcher on macOS or Windows and grant its permissions.
---

# Fuzzy Macro Launcher

The launcher installs, updates and runs Fuzzy Macro. Think of it as a Minecraft launcher for Fuzzy Macro. Each copy of the macro on your computer shows up as an instance, and you can launch, schedule, update, repair or back up each one from the same window.

These pages describe launcher 0.7.8.

## Download

1. Open the [Fuzzy Macro Launcher releases](https://github.com/Fuzzy-Team/Fuzzy-Macro-Launcher/releases).
2. **macOS:** download `Fuzzy-Macro-Launcher-<version>-macOS.dmg`, open it and drag Fuzzy Macro Launcher onto Applications.
3. **Windows:** download `Fuzzy-Macro-Launcher-<version>-Windows-Setup.exe` and run it. It installs for your user account. If SmartScreen warns you, press **More info**, then **Run anyway**.

The `.zip` files on the same page are what the launcher uses to update itself.

## Open it the first time (macOS)

macOS blocks the launcher the first time you open it. This is expected. Press **Done**.

![macOS says Fuzzy Macro Launcher.app was not opened](../.gitbook/assets/launcher/gatekeeper.png)

1. Open **System Settings > Privacy & Security**.
2. Scroll down to **Security**. Next to "Fuzzy Macro Launcher.app was blocked to protect your Mac", press **Open Anyway**.
3. Press **Open Anyway** again in the prompt and enter your password.

![Open Anyway in Privacy & Security](../.gitbook/assets/launcher/open-anyway.png)

## Set up permissions

On first launch the launcher walks you through the permissions Fuzzy Macro needs. Allow each one until it shows **Allowed**, then press **Done**.

| Permission | Required | What it's for |
| --- | --- | --- |
| Accessibility (see below for its name on macOS 27) | Yes | Pressing keys and clicking in Roblox |
| Screen & System Audio Recording | Yes | Seeing what's on screen |
| Input Monitoring | No | Hotkeys while Roblox is in front |
| Files & Folders | No | Opening the Fuzzy Macro window in Google Chrome. Only listed if you have Chrome. |

macOS 27.0 to 27.2 calls the first one **Device Control and Data Access**.

![The Set up screen with every permission allowed](../.gitbook/assets/launcher/setup.png)

### macOS 27.3 and later

Here the first permission is **System & App Protection Override**, and you add it by hand:

1. In System Settings, scroll down and press **System & App Protection Override**.
2. Press **+** and choose Fuzzy Macro Launcher in Applications.
3. Press **Choose Apps**, then **+**, and choose Roblox.
4. Go back to Fuzzy Macro Launcher and change **Ask First** to **Always**.

The launcher can't tell whether it's set to **Always**. If macOS keeps asking you to **Allow Until Tomorrow**, change it in System Settings.

{% hint style="warning" %}
Fuzzy Macro 1.4.0 and older can't press keys or click on macOS 27.3 and later. Use 1.4.1 or newer.
{% endhint %}

The launcher then looks for copies of Fuzzy Macro on your computer and lists them under **Instances**. If you don't have one yet, press **New Instance** to install Fuzzy Macro, or add a copy you already have from the **+** menu.

![No instances yet, with the New Instance button](../.gitbook/assets/launcher/no-instances.png)

You can reopen this screen any time from **Settings > Setup > Open Setup**.

Next: [manage your instances](managing-instances.md).
