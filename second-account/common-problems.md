---
description: Fix screen freezes, black screens, ignored clicks and connection errors with RmacDP.
---

# Second account problems

**Your screen freezes after the second account signs out.** Wait a minute, because RmacDP tries to fix it. If it doesn't, hold the power button to restart. Turning the display off and on doesn't help. Before you connect again, check that RmacDP says **Agent Ready**.

**Your Mac is hot or slow after the second account signs out.** Open Activity Monitor and look for `audiomxd` or `launchd` using a lot of CPU. Restart your Mac to clear it. Restarting the audio service doesn't help.

**New windows open at the top left and won't stay where you put them.** This can happen when the second account loses its screen. RmacDP fixes it by itself within about 20 seconds. If it doesn't, go to **System Settings > Displays**, pick another resolution and switch back.

**Your screen goes black.** RmacDP tries to disconnect by itself if macOS turns off your built-in display. If the picture doesn't come back, hold the power button to force a restart. This has been reported when macroing on both accounts, so go back to one account if it happens to you.

**Your clicks do nothing in the RmacDP window.** **View Only** is on. Press **Take Control**.

**The pointer in the window doesn't follow the macro.** Check that RmacDP says **Agent Ready**. If it says **Set Up Agent** or **Update Agent**, save your work, restart your Mac and press it before you connect.

**Clicks and keys go to your main desktop, or do nothing.** Check that Fuzzy Macro in the second account is version 1.5.0 or later, and that it has its permissions. See [Troubleshooting](../troubleshooting/getting-support.md).

**RmacDP says "Failed to connect to server".** Turn Screen Sharing off and on again in **System Settings > General > Sharing**, then reconnect.

**RmacDP says the account is already signed in, or the picture shows parts of your own desktop.** The second account lost its own screen. That happens if you signed in to it without RmacDP, or if RmacDP's helper stopped. Press **Cancel** if RmacDP asks, save your work in both accounts, restart your Mac and connect again. Enter the password in RmacDP itself, not in the window that opens, or the helper won't start.

**The resolution doesn't change.** The second account keeps the size it signed in with. Restart your Mac, pick the size you want and connect.

**The macro stopped when you closed the window.** Check that **Close the account's apps when I close its viewer** is off in RmacDP's settings, and that RmacDP is still open.
