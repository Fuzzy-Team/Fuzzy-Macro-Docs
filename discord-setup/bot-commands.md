---
description: Fuzzy Macro Discord slash commands, and how to restrict who can use them.
---

# Bot commands and permissions

Set up the [Discord bot](discord-bot-setup.md) first.

## Keep remote control private

By default, a blank command-permission category lets anyone who can use the bot in the server run that category’s commands. For a private server with only you, that may be fine. For any shared server, restrict the categories.

1. With Developer Mode still enabled, right-click your Discord user and choose **Copy User ID**.
2. In **Config → Routes & Permissions → Bot Command Permissions**, paste your user ID into each category you want to protect. Separate multiple user IDs with commas.
3. At minimum, restrict **Macro Control**, **Task Interrupts**, **Configuration**, **System Actions**, **Profile Access**, and **Streaming**.

The permission categories are designed around risk: observation commands include `/status` and `/screenshot`; control and configuration categories can start, stop, rejoin, or change macro settings. Public Info (`/help`, `/ping`), Observation, and Reports are the low-risk categories.

{% hint style="warning" %}
A category you leave blank is open to everyone who can use the bot.
{% endhint %}

## Slash or prefix commands

Older macOS installs can't use slash commands. Type `fuzz!` instead of `/`, as in `fuzz!ping`. From 1.5.0 you can choose this with **Command Style**.

## Useful commands

Type `/help` in Discord for the command list that matches the current macro version. Common commands include:

* Monitoring: `/status`, `/screenshot`, `/players`, `/logs`, `/tasklist`, `/cooldowns`, `/plantertimers`, `/nectar`, `/battery`, `/performance`
* Control: `/panel`, `/start`, `/stop`, `/standby`, `/pause`, `/resume`, `/rejoin`, `/skipserver`, `/reset`, `/skip`, `/reroll`
* Configuration: `/settings`, `/setting`, `/fields`, `/field`, `/swapfield`, `/quests`, `/quest`, `/collectibles`, `/collectible`, `/mobs`, `/mob`, `/hiveslot`, `/macromode`
* Do something now: `/runtask`, `/gather`, `/cooldownreset`
* Planters and items: `/planterreset`, `/collectplanter`, `/usehotbar`, `/finditem`
* Reports and stream: `/hourlyreport`, `/session`, `/stream`, `/streamurl` (see [Stream setup](stream-setup.md))

`/macromode` can switch between normal, alt, quests, field, bug runs, boost, and resources. See [Macro modes](../using-the-macro/macro-modes.md). `/standby` stops the macro, quits Roblox, and keeps the Mac awake, optionally for a set time such as `30m`.

`/movetask` (1.5.1) moves a task to another place in the task list. Pick the task and its new number, as shown in `/tasklist`.

`/backupserver` (1.5.1) shows, sets or clears your three backup private servers. Only you see its replies. It's in the **Profile Access** permission category.

More commands: `/privateserver`, `/shiftlock`, `/swapprofile`, `/amulet`, `/ssa`, `/close`, `/enablegoo`, `/disablegoo`, `/goostatus`, `/mute` and `/unmute` (macOS), and `/interactivereport` (1.5.0, needs cloudflared).

From 1.5.1, the alerts that say the macro has stopped have two buttons if you use slash commands. **Start again** does the same as `/start`, and **Dismiss** removes the buttons. They also go away after an hour.

### Control the macro with buttons

`/panel` posts a message with **Start**, **Pause**, **Resume**, **Stop**, **Skip task**, **Rejoin**, **Screenshot** and **Refresh** buttons, and shows what the macro is doing. Pin it to keep it at hand. Its buttons keep working after the bot restarts. Each button needs the same permission as its command, and **Refresh** needs **Observation**. It needs slash commands: with prefix commands you only get the status.

### Run a task or gather now

* `/runtask <task>` leaves the current task and runs one task right away, even if it is turned off. It covers collectibles, boosters, bugs, bosses and the Ant Challenge, but not Honey Wreath. Beesmas collectibles only run during Beesmas, or with **Force Beesmas On**. A bug or boss that hasn't respawned yet is refused, with the time it should be back.
* `/gather <field> [minutes]` gathers in any field, for up to 180 minutes or `infinite`. Without minutes it gathers once with the field's own settings. `/skip` or a new `/gather` ends it. `infinite` keeps repeating the field's own gather and still converts, but the other tasks in the list wait until you end it.
* `/cooldownreset <item>` clears the macro's own timer for that item, so it tries again. The game's cooldown and the wait between field boosters still apply.

If the game disconnects during a request, the macro goes back to its normal tasks. `/runtask` and `/gather` don't work in Alt mode or while the macro hops servers. All three need the **Task Interrupts** permission.

### Change any switch or number

`/setting <name> [value]` shows or changes one on/off or number setting. Type part of its name, such as `rejoin`, and pick it from the suggestions. With prefix commands, type the whole name, as in `fuzz!setting rejoin every 3`. Leave out the value to see what it is now. Hotbar slots, the stream, the bot itself and text settings can't be changed this way. It needs the **Configuration** permission.

### Switch profiles

`/swapprofile` works while the macro is stopped. It refuses a profile that has no Discord bot set up, because you couldn't switch back from Discord. The bot's owner can switch to any other profile. Everyone else has to be listed under **Profile Access** in the profile they switch to.

### See who is in your server

`/players` (`fuzz!players` with prefix commands) sends a picture of the People page in Roblox's menu, so you can see who is in your server while you're away. It needs the Observation permission, and Roblox has to be open.

The macro opens the menu with Esc, takes the picture and closes the menu again. If the menu is already open on another page, it sends no picture.

* **While the macro is running:** the picture arrives between tasks or gather patterns, which can take a few minutes. If the macro is stopped or paused first, the bot tells you, and you can use the command again.
* **While it is stopped or paused:** the picture arrives right away, and Roblox is brought to the front.
* **With the virtual display on:** the command only works while the macro is running.
