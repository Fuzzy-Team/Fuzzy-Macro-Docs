---
description: Use hotbar items, field boosters, Guiding Star taps, Auto Field Boost and Sticker Stack.
---

# Boosts and hotbar

{% hint style="info" %}
Some settings here are newer than the stable release, 1.4.0. Each one says which version added it. See [Updates and betas](../using-the-macro/updates.md).
{% endhint %}

## Hotbar

On **Boost → Hotbar**, pick a slot from 1 to 7 and set **Use When** and **Use Every**. **Use When** starts at **Never**, so a slot does nothing until you change it.

| Use When | The slot is used |
| --- | --- |
| Always, Gathering, Converting, Attacking | While that's happening |
| Tap, Tap + Gather | With Guiding Star taps |
| In Field | While gathering in the field you choose. 1.4.1d |
| Boost Start | Once, when a booster or Auto Field Boost starts while you gather in that field |
| Main: Gummyball, Main: Field Boost | On an alt, when the main account has that buff |

## Field boosters

On **Boost → Buffs**, turn on **Blue Booster**, **Red Booster** or **Mountain Booster**.

* **Gather in boosted fields** goes to whatever gets boosted.
* **Seperate boosts by X mins** spaces out the boosters.
* **Glitter Extending** uses Glitter at 14:30 to extend a boost.

## Guiding Star taps

**Stump Tap** and **Pine Tap** visit those fields. Their **Gather Multiplier** makes later gathers longer and fades over 15 minutes. **Pine Tap** needs **Gather in boosted fields** and **Glitter Extending**.

## Automatic Field Boost

**AFB** keeps a field boosted with dice and Glitter. Turn off other tasks while you use it.

* **Field**, **Field Dice** and **Dice Slot**. Slot 0 searches the inventory.
* **Dice Attempts** is the most rolls it makes.
* **Re-Buff** is the minutes between rebuffs. Don't set it to 0.
* **Enable Time Limit** stops AFB after the hours in **Time Limit Length**.
* **Reset Dice and Glitter timings** clears what the macro remembers.

## Sticker Stack

Choose **Sticker**, **Ticket** or **Sticker/Ticket** as the **Item**. **Sticker Stack Interrupts gathering** activates it as soon as it's ready.

### Keep stickers out of the stack (1.4.1)

**Keep These Stickers** lists stickers, hive skins, cub skins and vouchers. Selected ones are never stacked. Search the list and click to select or deselect.

Hive skins, cub skins, star signs, vouchers, the Cyan Decorative Border and the Sideways Spirit Bear are selected to begin with. To stack a hive skin, deselect it. This replaces the old **Use Hive Skins** switch. If you had that switch on, your hive skins start deselected.

{% hint style="warning" %}
If you deselect everything, the macro can stack any sticker, including hive skins.
{% endhint %}

When the game asks to add a sticker you're keeping, the macro answers **No** and tries the next one. If it can't read the question, it also answers **No** and tries again in 15 minutes.

Before 1.4.1, the macro stacks the first sticker it finds. Trade away any you want to keep.
