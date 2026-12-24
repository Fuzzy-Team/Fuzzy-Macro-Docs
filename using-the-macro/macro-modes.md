---
description: What each Fuzzy Macro mode runs, the order tasks run in, and why an enabled task may be skipped.
---

# Macro modes and task order

## Changing the mode

Use the **Macro Mode** dropdown on the Home tab. You can also use the `/macromode` command in Discord (see [Bot commands and permissions](../discord-setup/bot-commands.md)). The mode is saved in your profile.

## What each mode runs

| Mode          | What it does                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| **Normal**    | Runs every enabled task in your task order: gathering, collecting, killing, planters, quests, and the rest.    |
| **Alt**       | For an account that follows a main account. It waits until it is sent a field, then gathers only that field. It ignores your task list. |
| **Field**     | Gathers only. It runs the enabled gather fields in your task order and skips everything else.                  |
| **Quest**     | Hands in finished quests, then works on quest objectives.                                                      |
| **Bug Run**   | Runs only kill tasks (mobs and bosses), Ant Challenge, and Stinger Hunt.                                       |
| **Boost**     | Runs only gather fields, Auto Field Boost, the blue, red and mountain boosters, and Guiding Star taps.         |
| **Resources** | Runs only kill and collect tasks, plus Ant Challenge, Stinger Hunt, and the Mondo Buff.                        |
| **Vic Hop**   | Runs the Vicious Bee hunt over and over.                                                                       |

To set up the tasks themselves, see:

* [Gathering and converting settings](gathering-and-converting.md)
* [Collecting](collect.md)
* [Mobs and bosses](mobs-and-bosses.md) and [Vic Hop](vic-hop.md)
* [Quests](quests.md)
* [Planters](planters.md)
* [Boosts and hotbar](boosts-and-hotbar.md)
* [Running several accounts](multiple-accounts.md), for Alt mode

## Task order

Your task order is under **Config → Task Priorities**. Drag tasks to change which one the macro tries first.

### Change tasks from the Home tab (1.5.0)

The Home tab lists your enabled tasks.

* **Reorder:** drag a task, or select its grip and press the up or down arrow key. This changes your Task Priorities order.
* **Turn off:** hover over a task and press the **X**. It's the same switch as on the task's own tab.

Some rows behave a little differently:

* Gather entries for the same field share one place in the order, so they move together.
* In **Field** mode each field is one row, and its **X** turns off every gather entry for that field.
* The **X** on Planters sets **Planter mode** to **Off**. To turn planters back on, choose **Manual** or **Auto** on the Planters tab.

A task only runs when both of these are true:

* It is switched on in its own tab (for example, a gather field is enabled on the Gather tab, or a mob is enabled on the Kill tab).
* The current mode includes that kind of task.

If a task you enabled never runs, check the mode first. For example, a planter or a quest will not run in Field, Bug Run, Boost, or Resources mode, and a gather field will not run in Bug Run or Resources mode. From 1.5.0, a [task rule](#task-rules) can also hold a task back.

{% hint style="info" %}
In Bug Run mode only the tasks that appear in your task order run. A mob that is enabled but missing from Task Priorities is skipped.
{% endhint %}

## Task rules

From 1.5.0, **Config → Task Rules** limits when a task runs and how often. A task without rules follows your task order as usual.

1. Pick a task under **Choose a task to add rules to**.
2. Fill in the rules you want. Leave the rest blank.
3. Press **Save rules**. **Edit** and **Remove** change it later.

| Rule | What it does |
| --- | --- |
| Day or night | Runs the task only by day or only at night, as the macro detects it in game |
| Not before, Not after | Runs it only between these times on your computer's clock. The window can cross midnight, such as 22:00 to 06:00. |
| Minutes between runs | Waits this long after a run |
| Most runs an hour, Most runs a session | Stops running it once it reaches the limit |
| Minutes before a retry | Waits this long after a failed try |
| Retries before giving up | Stops trying after this many retries fail in a row |
| Run right before the next gather | Holds the task until the macro is about to gather |
| Only right after converting | Holds the task until the macro has converted |

You only see the rules a task can use:

| Task | Rules it can use |
| --- | --- |
| Collect tasks, except sprouts | All of them |
| Gather fields | All except the two retry rules and **Run right before the next gather** |
| Planters and quests | **Day or night**, **Not before** and **Not after** |
| Stinger Hunt, Mondo Buff and Auto Field Boost | None |
| Everything else, such as mobs, bosses and sprouts | All except the two retry rules |

Anything a quest needs ignores these rules.

{% hint style="info" %}
A task set to **Run right before the next gather** never runs if nothing gathers.
{% endhint %}

### Share rules with a group

Under **Groups**, type a name, press **Add group** and set its rules. Then edit each task and choose the group under **Group**.

* A task's own rule wins over its group's. A blank rule uses the group's value.
* Enter 0 to lift the group's wait or run limit for one task.
* Deleting a group leaves each task's own rules in place.
