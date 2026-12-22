---
description: Run Fuzzy Macro on an alt in a second macOS account, inside a window, using RmacDP on an Apple silicon Mac.
---

# Run an alt in a second macOS account

You can macro on an alt in a second macOS account while you use your Mac normally. [RmacDP](https://github.com/LaganYT/RmacDP) shows the second account's desktop in a window, and Fuzzy Macro runs inside it.

This guide uses a changed version of RmacDP. It adds **View Only**, shows the second account's mouse pointer, and works around some macOS bugs. The [original RmacDP](https://github.com/Emanboiee/RmacDP) doesn't have these changes. RmacDP is separate from Fuzzy Macro.

{% hint style="danger" %}
**Read this before you connect.** RmacDP uses Apple's Screen Sharing, and macOS has bugs that can affect your whole Mac.

* **Your screen can freeze or go black.** The known freeze happens when the second account signs out. Finish **Set Up Logout** below, because it avoids the known cause. If it still happens, RmacDP tries to unfreeze your screen within a few seconds. If it's frozen for more than a minute, hold the power button until your Mac turns off, then turn it back on.
* **Your screen may flicker** within about 20 seconds of disconnecting. RmacDP is fixing a bug that leaves new windows stuck at the top left. You don't need to do anything.
* **Signing the second account out can leave your Mac busy until you restart it.** A macOS audio service called `audiomxd` keeps looking for the closed account and uses most of a CPU core. One Mac crashed and restarted while this was happening. We don't know if it caused the crash, so restart your Mac after you sign the second account out.

Save your work in both accounts before you connect or disconnect.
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

1. Download the `.dmg` from the [RmacDP releases](https://github.com/LaganYT/RmacDP/releases) and drag RmacDP into Applications.
2. If you already use the original RmacDP, quit it before you replace it.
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
* Leave **Log the account out when the viewer closes** off. Signing out is what sets off the worst of the bugs above.

![RmacDP's Settings tab with idle sleep prevented and automatic logout off](../.gitbook/assets/second-account-rmacdp-settings.png)
{% endstep %}

{% step %}
### Set Up Logout

Don't skip this. It installs a small background app in the second account that prevents the known freeze and reports where that account's mouse pointer is.

1. On the **Connect** tab, pick the second account and press **Set Up Logout**. Enter your admin password when macOS asks.
2. Save your work, then log out of your main account and sign in to the second account from the login screen. Don't use the RmacDP window for this.
3. Press **Check Permission** and allow **RmacDP Logout Agent** to control System Events. If you pressed **Later**, use **Finish Setup** in the menu bar.
4. Restart your Mac and sign in to your main account.

RmacDP should now say **Logout Off**. That means setup is finished and automatic logout is off, which is what you want. If it says **Check Logout** or **Allow Logout**, do steps 2 to 4 again.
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

If you want to save memory, use **Pause Video** in RmacDP. It stops drawing the window but keeps the second account running. Don't close the window to hide it.

## Stop and disconnect

1. Press **Take Control** and stop the macro with F3.
2. Save your work in both accounts.
3. Press **Disconnect** at the top of the RmacDP window. The second account stays signed in. Don't log out from its Apple menu while you're connected, because that can freeze your screen.
4. When you're done for the day, restart your Mac. That signs the second account out safely.

Your screen may flicker for a moment in the 20 seconds after you disconnect.

To connect again without restarting, RmacDP has to sign the second account out first. It asks before it does, and it closes everything open there, including the macro.

## Roblox in both accounts at once

{% hint style="warning" %}
This part is experimental. RmacDP's own notes say macOS blocks Roblox from opening in both accounts. Fuzzy Macro tries to get around that by starting Roblox a different way, and that worked in one short test on macOS 27.3. A long run hasn't been tested.
{% endhint %}

1. Open Roblox in your main account first.
2. Start Fuzzy Macro in the second account and let it open Roblox for you. Opening Roblox by hand there won't work while your main account has it open.

If you also macro on your main account, use a separate copy of Fuzzy Macro there. Each account gets its own stream and report.

## Common problems

**Your screen freezes after the second account signs out.** Wait a minute, because RmacDP tries to fix it. If it doesn't, hold the power button to restart. Turning the display off and on doesn't help. Before you connect again, check that **Set Up Logout** is finished.

**Your Mac is hot or slow after the second account signs out.** Open Activity Monitor and look for `audiomxd` or `launchd` using a lot of CPU. Restart your Mac to clear it. Restarting the audio service doesn't help.

**New windows open at the top left and won't stay where you put them.** RmacDP fixes this by itself within about 20 seconds of disconnecting. If it doesn't, go to **System Settings > Displays**, pick another resolution and switch back.

**Your screen goes black.** RmacDP tries to disconnect by itself if macOS turns off your built-in display. If the picture doesn't come back, hold the power button to force a restart. This has been reported when macroing on both accounts, so go back to one account if it happens to you.

**Your clicks do nothing in the RmacDP window.** **View Only** is on. Press **Take Control**.

**The pointer in the window doesn't follow the macro.** Finish **Set Up Logout**. If you set it up with an older RmacDP, sign the second account out, press **Repair Setup**, then allow the permission again.

**Clicks and keys go to your main desktop, or do nothing.** Check that Fuzzy Macro in the second account is newer than 1.4.1d, and that it has its permissions. See [Troubleshooting](../common-fixes/troubleshooting.md).

**RmacDP says "Failed to connect to server".** Turn Screen Sharing off and on again in **System Settings > General > Sharing**, then reconnect.

**RmacDP says the account is already signed in.** Choose **Log Out & Reconnect** to get the 1920x1080 screen. It closes any apps open in that account, so stop the macro first.

**The macro stopped when you closed the window.** Check that **Log the account out when the viewer closes** is off in RmacDP's settings. To hide the picture during a run, use **Pause Video** instead of closing the window.
