---
description: Set up quest givers, quest order, objective gather settings and which items quests may use.
---

# Quests

## Pick quest givers

Turn them on under **Quests → Quest Givers**: Polar, Brown, Black, Honey Bee, Bucko Bee, Riley Bee, Panda, Science, Mother Bear, Onett, Spirit Bear and Bee Bear (1.5.2).

Some need a hive size, read from **Bees** under **Config → Hive & Travel**: Panda 5, Science 10, Onett 30, Spirit 35.

Quests only run in **Normal** and **Quest** modes. See [Macro modes and task order](macro-modes.md).

### Beesmas quests

**Do Beesmas Quests** (1.5.1), at the top of **Quest Givers**, is on by default. During Beesmas, the macro also does the Beesmas quests of the quest givers you turn on. Turn it off to do those yourself.

**Only Beesmas Quests**, under it, leaves normal quests alone during Beesmas. Polar Bear's normal quests are still done.

**Beesmas Tasks**, also under it, chooses which tasks of each Beesmas quest the macro does. Press **Choose Tasks**, pick a quest giver and untick the tasks you want to do yourself. For Bee Bear, pick the quest first. The quest is still handed in once every task is complete. A note under a task says what it needs before the macro can do it.

**Bee Bear** (1.5.2) only has Beesmas quests, so they only show up in the app during Beesmas or with **Force Beesmas On**. They also need **Do Beesmas Quests** on. They give ten quests, one after another. Some tasks are left for you, such as buying from their catalog, decorating and using stickers. The macro hands the quest in once you've done those and takes the next one.

While **Do Beesmas Quests** is off, the macro answers No when a bear asks to take items during Beesmas, even with **Give Items to Bears** on. It can't tell which quest is asking.

## Scheduling

**Scheduling Mode**, under **Quests → Scheduling**, decides which quest field the macro gathers in next.

* **Quest Giver Priority** (the default) works through your quest givers in order. It gathers for the first one, then moves on to the next. Change the order in the **Tasks** list on the **Home** tab.
* **Optimize Completion** goes to the field that helps the most quests at once, whichever quest giver asked for it. It also finishes what it can in the field it's already in before moving. Your order only breaks ties.

For example, Polar Bear is first in your order and wants Rose, then Clover. Black Bear and Brown Bear both want Clover too. **Quest Giver Priority** starts in Rose. **Optimize Completion** starts in Clover, because it counts for all three.

Pick **Quest Giver Priority** if you want one quest giver done first. Pick **Optimize Completion** if you have several on and want fewer trips. With only one quest giver on, you won't notice much difference.

**Cooldown Field**, in the same section, is where to gather while you wait.

**Keep Quest Menu Open**, under **Quests → Live Progress**, ends a gather once the objective is done.

## Objective gather settings

Under **Quests → Objectives**, click an objective to set its field, pattern and gather settings. A field named by the quest always wins.

## Items quests may use

Jelly Beans, Magic Beans, Field Dice, Cloud Vials, Red and Blue Extracts, Wind Shrine Donations, Memory Match and Blender Crafts are under **Quest Items**. They're off until you turn them on, and you get a ping for anything left to you. Wind Shrine Donations can spend eggs, Royal Jelly and thousands of Treats.

**Vicious Bees** is in the same section and is on by default (1.5.1). When a quest asks for vicious bee kills, the macro hunts at night in the fields you leave on under Stinger Hunt, even if Stinger Hunt itself is off. It works in Normal and Quest modes. See [Stinger Hunt](mobs-and-bosses.md#stinger-hunt).

**Goo** and **Feed Bees** (1.5.1) are on by default. Turn them off to stop quests from using Gumdrops for goo, or treats and berries for feeding.

## Petal quests

They use BloomsAI. See [AI Gathering](ai-gathering.md). **Ignore Petal Quests**, on the **Petal Quests** page, skips them.

## When quests stall

* Set the gumdrop slot if a Bucko or Riley quest needs gumdrops.
* If a petal objective drifts, lower **Size** in its gather settings.
