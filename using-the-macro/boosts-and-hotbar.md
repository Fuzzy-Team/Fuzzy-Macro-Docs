---
description: Use hotbar items, field boosters, Guiding Star taps, Auto Field Boost and Sticker Stack.
---

# Boosts and hotbar

## Hotbar

On **Boost → Hotbar**, pick a slot from 1 to 7 and set **Use When** and **Use Every**. **Use When** starts at **Never**, so a slot does nothing until you change it.

| Use When | The slot is used |
| --- | --- |
| Always, Gathering, Converting, Attacking | While that's happening |
| Converting Balloon | Once your bag is empty and the bees are converting the hive balloon. 1.5.1 |
| Tap, Tap + Gather | With Guiding Star taps |
| In Field | While gathering in the field you choose. 1.5.0 |
| Boost Start | Once, when a booster or Auto Field Boost starts while you gather in that field |
| Main: Gummyball, Main: Field Boost | On an alt, when the main account has that buff |
| Main: Materials | On an alt, for 30 seconds after a request from the main account. 1.5.1 |

Four more settings need 1.5.0:

* **Item** is what's in the slot. Picking one fills in **Use Every** with its usual interval. **Sprinkler Builder** and **Other** don't fill it in. From 1.5.1, whenever the macro needs that item, such as a Whirligig to get home, it presses the slot instead of searching the inventory. That works with **Use When** on **Never** too.
* **Timers by Activity** gives the slot a different **Use Every** for **Gathering**, **Converting**, **Travelling**, **Returning to Hive**, **Full Bag** and **Fighting Mondo**. A blank box keeps the normal **Use Every**. **Use When** still decides whether the slot can be used.
* **From Inventory** is for an item that isn't on your hotbar. See below.
* **Only When Buffs Are Active** waits until every buff you pick is on the buff bar. You can pick **Scorching Star**, **Gummy Star** and **Pop Star**. Roblox has to be in front.

**Travelling** is the trip to a field for a gather or tap visit. **Full Bag** is a full backpack in the field or on the way back.

### Daily Limit (1.5.1)

Set **Daily Limit** on a slot to save a limited item. It is the most times the slot is used in a day, and **0** means no limit.

* Each key press is one use. A timed press presses twice, so it counts as two. With one use left, it presses once.
* Uses by timers, quests, boosts, `/usehotbar` and the Hotbar Buff tool all count. Sprinklers don't.
* Uses are only counted while a limit is set.
* The count resets at midnight on your computer.
* At the limit, the macro leaves the slot alone. A planter set to that slot is placed from the inventory instead.

### Use an item from your inventory (1.5.0)

Choose the **Item**, then turn on **From Inventory**. The option is hidden when **Item** is **None**, **Other** or **Sprinkler Builder**.

* The macro looks for the item while gathering or converting, at most once a minute. If it can't find it, it waits 10 minutes before looking again.
* **Tap** and **Attacking** don't trigger it.
* Only the **Gathering** and **Converting** activity timers apply.

### Alts and manual play

For the Main options, see [Running several accounts](multiple-accounts.md). To press hotbar slots while you play by hand, use the [Hotbar Buff](../tools/standalone-tools.md#hotbar-buff) tool.

## Field boosters

On **Boost → Field Boosters**, turn on **Blue Booster**, **Red Booster** or **Mountain Booster**.

* **Gather in Boosted Fields** goes to whatever gets boosted.
* **Separate Boosts By** spaces out the boosters.
* **Glitter Extending** uses Glitter at 14:30 to extend a boost.

## Guiding Star taps

On **Boost → Guiding Stars**, **Stump Tap** and **Pine Tap** visit those fields. Their **Gather Multiplier** makes later gathers longer and fades over 15 minutes. **Pine Tap** needs **Gather in Boosted Fields** and **Glitter Extending**.

## Automatic Field Boost

**Boost → Auto Field Boost** keeps a field boosted with dice and Glitter. Turn off other tasks while you use it.

* **Field**, **Field Dice** and **Dice Slot**. **Find it for me** searches the inventory. From 1.5.1 it first uses the hotbar slot you set that item in.
* **Dice Attempts** is the most rolls it makes.
* **Re-Buff Every** is the minutes between boosts. Before 1.5.2, don't set it to 0. From 1.5.2 it starts at 15, and 0 or blank counts as 15.
* **Glitter** extends the boost from the dice. From 1.5.2 it is due 13 minutes after the dice, or sooner with a shorter **Re-Buff Every**, so the boost is still active.
* **Time Limit** stops it after the number of **Hours** you set.
* **Reset Dice and Glitter Timers** clears what the macro remembers.

## Sticker Stack

Choose **Sticker**, **Ticket** or **Sticker/Ticket** as the **Item**. **Interrupt Gathering** activates it as soon as it's ready. [Hive and routine tips](../guides/hive-tips.md#sticker-stack) explains how the stack works.

### Keep stickers out of the stack (1.5.0)

**Keep These Stickers** lists stickers, hive skins, cub skins and vouchers. Selected ones are never stacked. Search the list and click to select or deselect.

Hive skins, cub skins, star signs, vouchers, the Cyan Decorative Border and the Sideways Spirit Bear are selected to begin with. To stack a hive skin, deselect it. This replaces the old **Use Hive Skins** switch. If you had that switch on, your hive skins start deselected.

{% hint style="warning" %}
If you deselect everything, the macro can stack any sticker, including hive skins.
{% endhint %}

When the game asks to add a sticker you're keeping, the macro answers **No** and tries the next one. If it can't read the question, it also answers **No** and tries again in 15 minutes.

Before 1.5.0, the macro stacks the first sticker it finds. Trade away any you want to keep.
