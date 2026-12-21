---
description: Run Fuzzy Macro on an alt in a second macOS account, inside a window, using RmacDP on an Apple silicon Mac.
---

# Run an alt in a second macOS account

You can macro on an alt in a second macOS account while you use your Mac normally. [RmacDP](https://github.com/Emanboiee/RmacDP) shows the second account's desktop in a window, and Fuzzy Macro runs inside it.

RmacDP is a separate app that the Fuzzy team doesn't make or maintain.

{% hint style="danger" %}
**Your screen can go black.** RmacDP warns that macOS can black out your physical display while the second desktop is open. Save your work before you connect, and be ready to force restart your Mac by holding the power button.
{% endhint %}

## What you need

* An Apple silicon Mac on macOS 13.5 or later
* A Fuzzy Macro version newer than 1.4.1d
* A second Roblox account
* An admin password for your Mac

## Set it up

{% stepper %}
{% step %}
### Make the second account

Open **System Settings > Users & Groups** and press **Add User...**. Pick **Standard** as the account type. The screenshots here use an account called `macro`.

![The Add User button in Users & Groups](../.gitbook/assets/second-account-add-user.png)

If you sign in to the new account to look around, log out of it completely afterwards. Switching users leaves it running, and RmacDP needs it logged out.
{% endstep %}

{% step %}
### Install RmacDP

Stay in your main account.

1. Download the `.dmg` from the [RmacDP releases](https://github.com/Emanboiee/RmacDP/releases) and drag RmacDP into Applications.
2. Open it. If macOS blocks it, press **Done**, go to **System Settings > Privacy & Security**, scroll to **Security** and press **Open Anyway**.
3. Press **Grant Access** and allow RmacDP under Accessibility. On macOS 27.3, that setting is **System Settings > Privacy & Security > System & App Protection Override**. Use the **+** menu there to add RmacDP. If it asks you to relaunch, press **Relaunch**.
{% endstep %}

{% step %}
### Turn on Screen Sharing

Press **Open Sharing** in RmacDP, or go to **System Settings > General > Sharing**. Turn on **Screen Sharing**, then press the **i** next to it and make sure the second account is allowed.

Turn it on here, not with a Terminal command. Turning it on from Terminal can leave it unable to show or control the screen, and RmacDP then can't connect.

![Screen Sharing in the Sharing settings](../.gitbook/assets/second-account-screen-sharing.png)

This also lets other devices on your network try to sign in to your Mac's screen, so use a strong password on both accounts.
{% endstep %}

{% step %}
### Check RmacDP's settings

Open the **Settings** tab.

* Turn on **Prevent idle sleep while RmacDP is open**, so your Mac doesn't fall asleep while the macro runs.
* Keep **Forward system shortcuts in viewer** on, so F1 and F3 reach the second account.
* **Log the account out when the viewer closes** is on by default. With it on, closing the viewer stops the macro.

![RmacDP's Settings tab with its default settings](../.gitbook/assets/second-account-rmacdp-settings.png)
{% endstep %}

{% step %}
### Connect

On the **Connect** tab:

1. Pick the second account and enter its password.
2. Leave **Displays** on **1 virtual display**.
3. Set **Display 1** to **1920x1080**.
4. Press **Connect**.

![RmacDP's Connect tab set to one 1920x1080 display, before Accessibility is allowed](../.gitbook/assets/second-account-rmacdp-connect.png)

The second account's desktop opens in a window. If **Connect** is greyed out and you see **Shield Required**, go back and allow RmacDP's access.
{% endstep %}

{% step %}
### Set up Fuzzy Macro in the second account

Do all of this inside the RmacDP window.

1. [Install Fuzzy Macro](../getting-started/how-to-install.md) again. Don't share one macro folder between the two accounts.
2. Allow the permissions it asks for. macOS may want your admin password.
3. Go through [Keyboard Settings](../system-settings/keyboard-settings.md) and [Roblox Settings](../roblox-settings/roblox-settings.md) again. Your main account's settings don't carry over.
4. Open Roblox and sign in to your alt. If Roblox won't open, close it in your main account first.
5. Leave **Config > App Settings > Display > Use 1080p virtual display** off. RmacDP already gives you a 1920x1080 screen.
{% endstep %}
{% endstepper %}

## Start the macro

Click inside the RmacDP window, then start Fuzzy Macro as usual. If your top row controls brightness and volume, hold **Fn** when you press F1 or F3.

For the first run, macro on the alt only. Watch it rejoin and do one full field trip before you leave it alone.

If you want to save memory, use **Pause Video** in RmacDP. It stops drawing the window but keeps the second account running. Don't close the window to hide it.

## Roblox in both accounts at once

{% hint style="warning" %}
This part is experimental. RmacDP's own notes say macOS blocks Roblox from opening in both accounts. Fuzzy Macro tries to get around that by starting Roblox a different way, and that worked in one short test on macOS 27.3. A long run hasn't been tested.
{% endhint %}

1. Open Roblox in your main account first.
2. Start Fuzzy Macro in the second account and let it open Roblox for you. Opening Roblox by hand there won't work while your main account has it open.

If you also macro on your main account, use a separate copy of Fuzzy Macro there. Each account gets its own stream and report.

## Common problems

**Your screen goes black.** RmacDP tries to disconnect by itself if macOS turns off your built-in display. If the picture doesn't come back, hold the power button to force a restart. This has been reported when macroing on both accounts, so go back to one account if it happens to you.

**Clicks and keys go to your main desktop, or do nothing.** Check that Fuzzy Macro in the second account is newer than 1.4.1d, and that it has its permissions. See [Troubleshooting](../common-fixes/troubleshooting.md).

**RmacDP says "Failed to connect to server".** Turn Screen Sharing off and on again in **System Settings > General > Sharing**, then reconnect.

**RmacDP says the account is already signed in.** Choose **Log Out & Reconnect** to get the 1920x1080 screen. It closes any apps open in that account.

**The macro stopped when you closed the window.** Closing the viewer logs the second account out by default. Leave it open, or pause the video instead.
