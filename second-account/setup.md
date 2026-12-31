---
description: Experimental. Run Fuzzy Macro on an alt in a second macOS account, inside a window, using macRDP on an Apple silicon Mac.
---

# Set up a second macOS account

{% hint style="warning" %}
**This setup is experimental.** We've only tested it on one Mac, a MacBook Air with an M5 chip on macOS 27.3. Runs of several hours are untested, and one person reported a crash after a few hours. Don't leave it unattended until it has worked for you.
{% endhint %}

You can macro on an alt in a second macOS account while you use your Mac normally. [macRDP](https://github.com/LaganYT/macRDP) shows the second account's desktop in a window, and Fuzzy Macro runs inside it.

macRDP is a changed version of RmacDP, and had the same name before 0.6.0. It adds **View Only**, shows the second account's mouse pointer, keeps the macro running when you close the window, lets you disconnect and connect again without restarting, and works around some macOS bugs. You need version 0.6.1 or later. The [original RmacDP](https://github.com/Emanboiee/RmacDP) doesn't have these changes. macRDP is separate from Fuzzy Macro.

{% hint style="danger" %}
**Read this before you connect.** macRDP uses Apple's Screen Sharing, and macOS has bugs that can affect your whole Mac.

* **Don't sign the second account out. Restart your Mac instead.** Signing it out can freeze your screen. It can also leave a macOS audio service called `audiomxd` using most of a CPU core until you restart. One Mac crashed and restarted while this was happening. We don't know if it caused the crash.
* **Stop the macro before you disconnect or quit macRDP.** macRDP sends the macro's clicks and keys to the second account. After you quit, they may land on your own desktop.
* **A small helper keeps running after you disconnect or quit.** It holds on to the second account's screen so you can connect again without restarting. It never clicks, types or shows a picture. macOS says the second account is being viewed while it runs, and it ends when you restart your Mac. If its connection drops, it connects again by itself within seconds.
* **Leave macRDP open after you disconnect if you can.** If the helper stops, macRDP starts a new one before you lose the second account's screen. It can't do that after you quit.
* **If macRDP warns you that the account is already signed in, restart your Mac before you connect.** That means the helper isn't running, and the picture would mix parts of both desktops. Your screen may also flicker for a moment when the helper stops.
* **Your screen can go black or freeze.** macRDP tries to fix this within a few seconds. If it lasts more than a minute, hold the power button until your Mac turns off, then turn it back on.

Save your work in both accounts before you connect, disconnect or restart.
{% endhint %}

## What you need

* An Apple silicon Mac on macOS 13.5 or later
* Fuzzy Macro 1.5.0 or later
* A second Roblox account
* An admin password for your Mac

## Set it up

{% stepper %}
{% step %}
### Make the second account

Open **System Settings > Users & Groups** and press **Add User...**. Pick **Standard** as the account type. The screenshots here use an account called `macro`.

![The Add User button in Users & Groups](../.gitbook/assets/second-account/add-user.png)

You don't need to sign in to it yet. If you do, restart your Mac before you connect with macRDP.
{% endstep %}

{% step %}
### Install macRDP

Stay in your main account.

1. Download the `.dmg` from the [macRDP releases](https://github.com/LaganYT/macRDP/releases) and drag macRDP into Applications.
2. If you already use macRDP 0.6.0 or later, stop the macro, press **Disconnect**, quit macRDP and replace the app. You don't need to restart unless macRDP warns you that the account is already signed in. If you use RmacDP, save your work in both accounts, quit it, restart your Mac and move the old app to the Trash. Don't sign in to the second account until you've finished the steps below. Your settings and saved password carry over either way.
3. Open the new one. If macOS blocks it, press **Done**, go to **System Settings > Privacy & Security**, scroll to **Security** and press **Open Anyway**.
4. Press **Grant Access** and allow macRDP under Accessibility. On macOS 27.3, that setting is **System Settings > Privacy & Security > System & App Protection Override**. Use the **+** menu there to add macRDP. If it asks you to relaunch, press **Relaunch**. After an update you may have to remove macRDP, or the old RmacDP, from that list and add it again.
{% endstep %}

{% step %}
### Turn on Screen Sharing

Press **Open Sharing** in macRDP, or go to **System Settings > General > Sharing**. Turn on **Screen Sharing**, then **press the i button next to it and allow the second account**. If you skip that, the window shows noVNC and "New connection has been rejected".

To limit which accounts can sign in over Screen Sharing, set **Allow access for** to **Only these users** and add the second account instead of leaving it on **All users**.

Turn it on here, not with a Terminal command. Turning it on from Terminal can leave it unable to show or control the screen, and macRDP then can't connect.

![Screen Sharing in the Sharing settings](../.gitbook/assets/second-account/screen-sharing.png)

This also lets other devices on your network try to sign in to your Mac's screen, so use a strong password on both accounts.
{% endstep %}

{% step %}
### Check macRDP's settings

Open the **Settings** tab.

* Turn on **Prevent idle sleep while macRDP is open**, so your Mac doesn't fall asleep while the macro runs.
* Keep **Forward system shortcuts in viewer** on, so F1 and F3 reach the second account.
* Leave **Close the account's apps when I close its viewer** off. With it on, closing the window also closes the macro and Roblox.

![macRDP's Settings tab with idle sleep prevented and closing the account's apps turned off](../.gitbook/assets/second-account/macrdp-settings.png)
{% endstep %}

{% step %}
### Set up the agent

Don't skip this. The agent is a small background app in the second account. It prevents the known freeze and reports where that account's mouse pointer is.

1. On the **Connect** tab, pick the second account and press **Set Up Agent**. If you used an older version, the button says **Update Agent**.
2. Confirm, then enter your admin password when macOS asks.

macRDP should now say **Agent Ready**. The agent starts the next time the second account signs in. If setup says that account is signed in, restart your Mac and try again before you connect.
{% endstep %}

{% step %}
### Connect

On the **Connect** tab:

1. Pick the second account and enter its password.
2. Check that **Resolution** says **1920x1080**. To change it after the second account has signed in, you need to restart your Mac.
3. Press **Connect**. The first time, macRDP shows most of the warnings from the top of this page.

![macRDP's Connect tab with the resolution set to 1920x1080, connected to the second account](../.gitbook/assets/second-account/macrdp-connect.png)

The second account's desktop opens in a window. Enter the password in macRDP itself, not in that window, or the helper won't start. If **Connect** is greyed out and you see **Shield Required**, go back and allow macRDP's access.
{% endstep %}

{% step %}
### Set up Fuzzy Macro in the second account

Do all of this inside the macRDP window.

1. [Install Fuzzy Macro](../getting-started/how-to-install.md) again. Don't share one macro folder between the two accounts.
2. Allow the permissions it asks for. macOS may want your admin password.
3. Go through [Keyboard Settings](../setup/keyboard-settings.md) and [Roblox Settings](../setup/roblox-settings.md) again. Your main account's macOS and Roblox settings don't carry over. For your Fuzzy Macro settings, export your profile in your main account and import it under **Config > Profiles**, then set your private server link, webhook links, notification route URLs and bot token again. See [Profiles](../using-the-macro/importing-a-profile.md).
4. Open Roblox and sign in to your alt. If Roblox won't open, close it in your main account first.
5. Turn off [Game Mode](../setup/disable-game-mode.md). While Roblox is open, click the Game Mode icon in the menu bar and turn it off. With it on, the macro can land in the wrong field.
6. Leave **Config > Display & AI > Use Virtual Display** off. macRDP already gives you a 1920x1080 screen.
{% endstep %}
{% endstepper %}

Next: [run the macro in the second account](running.md).

If something goes wrong, see [Second account problems](common-problems.md).
