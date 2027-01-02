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
* Control: `/start`, `/stop`, `/standby`, `/pause`, `/resume`, `/rejoin`, `/skipserver`, `/reset`, `/skip`, `/reroll`
* Configuration: `/settings`, `/fields`, `/field`, `/swapfield`, `/quests`, `/quest`, `/collectibles`, `/collectible`, `/mobs`, `/mob`, `/hiveslot`, `/macromode`
* Planters and items: `/planterreset`, `/collectplanter`, `/usehotbar`, `/finditem`
* Reports and stream: `/hourlyreport`, `/session`, `/stream`, `/streamurl` (see [Stream setup](stream-setup.md))

`/macromode` can switch between normal, alt, quests, field, bug runs, boost, and resources. See [Macro modes](../using-the-macro/macro-modes.md). `/standby` stops the macro, quits Roblox, and keeps the Mac awake, optionally for a set time such as `30m`.

`/movetask` (1.5.1) moves a task to another place in the task list. Pick the task and its new number, as shown in `/tasklist`.

`/enabletask` and `/disabletask` (after 1.5.1) turn a task on or off. The suggestions only show tasks you can change. If a name fits more than one task, such as `spider`, the reply lists the choices and nothing changes. Turning Planters back on uses the mode you had last, Manual or Auto, or Manual if none was saved.

`/backupserver` (1.5.1) shows, sets or clears your three backup private servers. Only you see its replies. It's in the **Profile Access** permission category.

More commands: `/privateserver`, `/shiftlock`, `/swapprofile`, `/amulet`, `/ssa`, `/close`, `/enablegoo`, `/disablegoo`, `/goostatus`, `/mute` and `/unmute` (macOS), and `/interactivereport` (1.5.0, needs cloudflared).

From 1.5.1, the alerts that say the macro has stopped have two buttons if you use slash commands. **Start again** does the same as `/start`, and **Dismiss** removes the buttons. They also go away after an hour.

### See who is in your server

`/players` (`fuzz!players`) presses Esc to capture Roblox's People page while Roblox is open, and sends nothing if the menu is already open on another page.

While the macro is running, it waits for a gap between tasks or gather patterns. When stopped or paused, it answers right away, except with the virtual display on, where it works only while running.
