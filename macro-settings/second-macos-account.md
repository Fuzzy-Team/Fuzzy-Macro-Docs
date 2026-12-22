---
description: Run Fuzzy Macro on an alt in a second macOS account, inside a window, using RmacDP on an Apple silicon Mac.
---

# Run an alt in a second macOS account

You can macro on an alt in a second macOS account while you use your Mac normally. [RmacDP](https://github.com/LaganYT/RmacDP) shows the second account's desktop in a window, and Fuzzy Macro runs inside it.

This guide uses a changed version of RmacDP. It adds **View Only**, shows the second account's mouse pointer, keeps the macro running when you close the window, and works around some macOS bugs. You need version 0.4.0 or later. The [original RmacDP](https://github.com/Emanboiee/RmacDP) doesn't have these changes. RmacDP is separate from Fuzzy Macro.

{% hint style="danger" %}
**Read this before you connect.** RmacDP uses Apple's Screen Sharing, and macOS has bugs that can affect your whole Mac.

* **Don't sign the second account out. Restart your Mac instead.** Signing it out can freeze your screen. It can also leave a macOS audio service called `audiomxd` using most of a CPU core until you restart. One Mac crashed and restarted while this was happening. We don't know if it caused the crash.
* **Restart your Mac before you connect again.** After you disconnect, macOS won't give the second account its own screen back. If you reconnect without restarting, the picture mixes parts of both desktops.
* **Your screen may flicker** within about 20 seconds of disconnecting. RmacDP is fixing a bug that leaves new windows stuck at the top left. You don't need to do anything.
* **Your screen can go black or freeze.** RmacDP tries to fix this within a few seconds. If it lasts more than a minute, hold the power button until your Mac turns off, then turn it back on.

Save your work in both accounts before you connect, disconnect or restart.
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

You don't need to sign in to it yet. If you do, restart your Mac before you connect with RmacDP.
{% endstep %}

{% step %}
### Install RmacDP

Stay in your main account.

1. Download the `.dmg` from the [RmacDP releases](https://github.com/LaganYT/RmacDP/releases) and drag RmacDP into Applications.
2. If you already use RmacDP, save your work in both accounts, quit it and restart your Mac before you replace it. Don't sign in to the second account until you've finished the steps below.
3. Open the new one. If macOS blocks it, press **Done**, go to **System Settings > Privacy & Security**, scroll to **Security** and press **Open Anyway**.
4. Press **Grant Access** and allow RmacDP under Accessibility. On macOS 27.3, that setting is **System Settings > Privacy & Security > System & App Protection Override**. Use the **+** menu there to add RmacDP. If it asks you to relaunch, press **Relaunch**. After an update you may have to remove RmacDP from that list and add it again.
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
* Leave **Close the account's apps when I close its viewer** off. With it on, closing the window also closes the macro and Roblox.

![RmacDP's Settings tab with idle sleep prevented and closing the account's apps turned off](../.gitbook/assets/second-account-rmacdp-settings.png)
{% endstep %}

{% step %}
### Set up the agent

Don't skip this. The agent is a small background app in the second account. It prevents the known freeze and reports where that account's mouse pointer is.

1. On the **Connect** tab, pick the second account and press **Set Up Agent**. If you used an older version, the button says **Update Agent**.
2. Confirm, then enter your admin password when macOS asks.

RmacDP should now say **Agent Ready**. The agent starts the next time the second account signs in. If setup says that account is signed in, restart your Mac and try again before you connect.
{% endstep %}

{% step %}
### Connect

On the **Connect** tab:

1. Pick the second account and enter its password.
2. Leave **Displays** on **1 virtual display**.
3. Check that **Display 1** says **1920x1080**.
4. Press **Connect**. The first time, RmacDP shows the same warnings as the top of this page.

![RmacDP's Connect tab set to one 1920x1080 display, ready to connect](../.gitbook/assets/second-account-rmacdp-connect.png)

The second account's desktop opens in a window. If **Connect** is greyed out and you see **Shield Required**, go back and allow RmacDP's access.
{% endstep %}

{% step %}
### Set up Fuzzy Macro in the second account

Do all of this inside the RmacDP window.

1. [Install Fuzzy Macro](../getting-started/how-to-install.md) again. Don't share one macro folder between the two accounts.
2. Allow the permissions it asks for. macOS may want your admin password.
3. Go through [Keyboard Settings](../system-settings/keyboard-settings.md) and [Roblox Settings](../roblox-settings/roblox-settings.md) again. Your main account's settings don't carry over.
4. Open Roblox and sign in to your alt. If Roblox won't open, close it in your main account first.
5. Turn off Game Mode. While Roblox is open, click the Game Mode icon in the menu bar and turn it off. With it on, the macro can land in the wrong field.
6. Leave **Config > App Settings > Display > Use 1080p virtual display** off. RmacDP already gives you a 1920x1080 screen.
{% endstep %}
{% endstepper %}

## Start the macro

Click inside the RmacDP window, then start Fuzzy Macro as usual. If your top row controls brightness and volume, hold **Fn** when you press F1 or F3.

For the first run, macro on the alt only. Watch it rejoin and do one full field trip before you leave it alone.

Once it's running, press **View Only** at the top of the RmacDP window. Your clicks and keys then stay out of the second account, and the macro keeps running. The pointer you see in the window is the second account's, so you can watch what the macro does. Press **Take Control** when you want to use the window again.

You can close the RmacDP window while the macro runs. The second account keeps going in the background, and your Mac does less work because the picture stops. Leave RmacDP itself open, and press **Show** to see the window again.

## Stop and disconnect

1. Press **Take Control** and stop the macro with F3.
2. If you'll macro again later, close the window and leave RmacDP open. You can press **Show** whenever you want it back.
3. When you're done for the day, save your work in both accounts and restart your Mac. That signs the second account out safely.

Pressing **Disconnect** or quitting RmacDP ends the connection. The second account stays signed in, but it loses its screen, so the macro may stop working. Your screen may flicker for a moment in the next 20 seconds. Restart your Mac before you connect again.

Don't log out from the second account's Apple menu, because that can freeze your screen.

## Roblox in both accounts at once

{% hint style="warning" %}
This part is experimental. RmacDP's own notes say macOS blocks Roblox from opening in both accounts. Fuzzy Macro tries to get around that by starting Roblox a different way, and that worked in one short test on macOS 27.3. A long run hasn't been tested.
{% endhint %}

1. Open Roblox in your main account first.
2. Start Fuzzy Macro in the second account and let it open Roblox for you. Opening Roblox by hand there won't work while your main account has it open.

If you also macro on your main account, use a separate copy of Fuzzy Macro there. Each account gets its own stream and report.

## Common problems

**Your screen freezes after the second account signs out.** Wait a minute, because RmacDP tries to fix it. If it doesn't, hold the power button to restart. Turning the display off and on doesn't help. Before you connect again, check that RmacDP says **Agent Ready**.

**Your Mac is hot or slow after the second account signs out.** Open Activity Monitor and look for `audiomxd` or `launchd` using a lot of CPU. Restart your Mac to clear it. Restarting the audio service doesn't help.

**New windows open at the top left and won't stay where you put them.** RmacDP fixes this by itself within about 20 seconds of disconnecting. If it doesn't, go to **System Settings > Displays**, pick another resolution and switch back.

**Your screen goes black.** RmacDP tries to disconnect by itself if macOS turns off your built-in display. If the picture doesn't come back, hold the power button to force a restart. This has been reported when macroing on both accounts, so go back to one account if it happens to you.

**Your clicks do nothing in the RmacDP window.** **View Only** is on. Press **Take Control**.

**The pointer in the window doesn't follow the macro.** Check that RmacDP says **Agent Ready**. If it says **Set Up Agent** or **Update Agent**, save your work, restart your Mac and press it before you connect.

**Clicks and keys go to your main desktop, or do nothing.** Check that Fuzzy Macro in the second account is newer than 1.4.1d, and that it has its permissions. See [Troubleshooting](../common-fixes/troubleshooting.md).

**RmacDP says "Failed to connect to server".** Turn Screen Sharing off and on again in **System Settings > General > Sharing**, then reconnect.

**RmacDP says the account is already signed in, or the picture shows parts of your own desktop.** The second account lost its own screen when you disconnected. Press **Cancel** if RmacDP asks, save your work in both accounts, restart your Mac and connect again.

**The macro stopped when you closed the window.** Check that **Close the account's apps when I close its viewer** is off in RmacDP's settings, and that RmacDP is still open.
