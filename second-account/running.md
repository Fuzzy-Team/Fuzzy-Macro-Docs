---
description: Start, watch and safely stop Fuzzy Macro in a second macOS account with macRDP.
---

# Run the macro in the second account

Running the macro this way is experimental. [Set up the second account](setup.md) first, and read the warnings there.

## Start the macro

Click inside the macRDP window, then start Fuzzy Macro as usual. If your top row controls brightness and volume, hold **Fn** when you press F1 or F3.

For the first run, macro on the alt only. Watch it rejoin and do one full field trip before you leave it alone.

Once it's running, press **View Only** at the top of the macRDP window. Your clicks and keys then stay out of the second account, and the macro keeps running. The pointer you see in the window is the second account's, so you can watch what the macro does. Press **Take Control** when you want to use the window again.

You can close the macRDP window while the macro runs with either the **Close** button at the top right of its title bar or the red close button at the top left. Both do the same thing and only hide the window. The second account keeps going in the background, and your Mac does less work because the picture stops. Leave macRDP itself open, and press **Show** followed by the account name, or **Show** if the name is long, to see the window again.

## Stop and disconnect

1. Press **Take Control** and stop the macro with F3.
2. Press **Disconnect**. The second account stays signed in and its apps stay open. Leaving macRDP open lets it restart its helper if that stops.
3. To macro again, press **Connect** in macRDP. You don't need to restart.

Always stop the macro first. After macRDP quits, the macro's clicks and keys may land on your own desktop. To hide the window while the macro runs, close it instead.

To sign the second account out, save your work in both accounts and restart your Mac. Don't log out from the second account's Apple menu, because that can freeze your screen.

## Roblox in both accounts at once

{% hint style="warning" %}
This part is even less tested than the rest. macRDP's own notes say macOS blocks Roblox from opening in both accounts. Fuzzy Macro tries to get around that by starting Roblox a different way, and that worked in one short test on macOS 27.3. A long run hasn't been tested.
{% endhint %}

1. Open Roblox in your main account first.
2. Start Fuzzy Macro in the second account and let it open Roblox for you. Opening Roblox by hand there won't work while your main account has it open.

To have the two accounts work together, see [Running several accounts](../using-the-macro/multiple-accounts.md).

If you also macro on your main account, use a separate copy of Fuzzy Macro there. Each account gets its own stream and report.

If something goes wrong, see [Second account problems](common-problems.md).
