---
description: Fix screen freezes, black screens, ignored clicks and connection errors with macRDP.
---

# Second account problems

macRDP and this setup are experimental, so you may run into problems that aren't listed here. See [Set up the account](setup.md) and [Run the macro](running.md) for the normal steps.

**Your screen freezes after the second account signs out.** Wait a minute, because macRDP tries to fix it. If it doesn't, hold the power button to restart. Turning the display off and on doesn't help. Before you connect again, check that macRDP says **Agent Ready**.

**Your Mac is hot or slow after the second account signs out.** Open Activity Monitor and look for `audiomxd` or `launchd` using a lot of CPU. Restart your Mac to clear it. Restarting the audio service doesn't help.

**New windows open at the top left and won't stay where you put them.** This can happen when the second account loses its screen. macRDP fixes it by itself within about 20 seconds. If it doesn't, go to **System Settings > Displays**, pick another resolution and switch back.

**Your screen goes black.** macRDP tries to disconnect by itself if macOS turns off your built-in display. If the picture doesn't come back, hold the power button to force a restart. This has been reported when macroing on both accounts, so go back to one account if it happens to you.

**Your clicks do nothing in the macRDP window.** **View Only** is on. Press **Take Control**.

**The pointer in the window doesn't follow the macro.** Check that macRDP says **Agent Ready**. If it says **Set Up Agent** or **Update Agent**, save your work, restart your Mac and press it before you connect.

**Clicks and keys go to your main desktop, or do nothing.** Check that Fuzzy Macro in the second account is version 1.5.0 or later, and that it has its permissions. See [Troubleshooting](../troubleshooting/getting-support.md).

**macRDP says "Failed to connect to server".** Turn Screen Sharing off and on again in **System Settings > General > Sharing**, then reconnect.

**The window shows noVNC and "New connection has been rejected".** Open **System Settings > General > Sharing**, press the **i** button next to **Screen Sharing**, and make sure the second account is allowed.

**macRDP says the account is already signed in, or the picture shows parts of your own desktop.** The second account lost its own screen. That happens if you signed in to it without macRDP, or if macRDP's helper stopped while macRDP was closed. Press **Cancel** if macRDP asks, save your work in both accounts, restart your Mac and connect again. Enter the password in macRDP itself, not in the window that opens, or the helper won't start.

**The resolution doesn't change.** The second account keeps the size it signed in with. Restart your Mac, pick the size you want and connect.

**The macro stopped when you closed the window.** Check that **Close the account's apps when I close its viewer** is off in macRDP's settings, and that macRDP is still open.
