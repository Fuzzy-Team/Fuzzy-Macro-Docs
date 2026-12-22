---
description: Start, watch and safely stop Fuzzy Macro in a second macOS account with RmacDP.
---

# Run the macro in the second account

[Set up the second account](setup.md) first, and read the warnings there.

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

To have the two accounts work together, see [Running several accounts](../using-the-macro/multiple-accounts.md).

If you also macro on your main account, use a separate copy of Fuzzy Macro there. Each account gets its own stream and report.
