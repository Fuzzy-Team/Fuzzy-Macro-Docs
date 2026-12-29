---
description: Set up planters in Fuzzy Macro. Pick manual or auto mode, set harvest timing and keep your nectars up.
---

# Set up and maintain planters

Planters are set up on the **Planters** tab. Pick one of three modes with the **Off**, **Manual** and **Auto** buttons:

* **Off**: the macro does not plant or harvest anything.
* **Manual**: you choose the planters and fields.
* **Auto**: the macro chooses planters and fields to keep your nectars up.

Planters only run in macro modes that include them (see [Macro modes and task order](macro-modes.md)).

Running a blue hive? Start with one of the [recommended blue hive setups](blue-hive-planter-setups.md). For growth times and what each planter drops, see [Planter bonuses and drops](../guides/planters-and-nectar.md).

## Settings in both modes

These are on the **Harvest** page, except the hotbar slots.

* **Harvest Every**: how often to collect planters. 2 to 3 is recommended.
* **Harvest When Full**: collect planters when they are fully grown. This overrides **Harvest Every**. From 1.5.0, manual planters use the same per-field grow times as auto mode, so they no longer harvest early.
* **Collect Planter Loot**: collect the tokens a planter drops when harvested. Turn it off to harvest without sweeping up the loot.
* **Planter Check**: after looting, check your inventory to make sure the planter was collected.
* **Hold Planter Timers** (1.5.0): stop the timers while the macro is paused, stopped or closed. Off by default. Real planters only stop growing while you are out of the game, so turn this on only if you leave Bee Swarm whenever the macro isn't running and don't use an Offline Voucher.
* **Clear Planter Timers**: click **Reset** to clear the macro's tracking of your planters. Use it if the macro thinks a planter is still growing when it is not.
* **Hotbar slots**: set the slot for each planter, on the **Hotbar Slots** page in Manual mode, or by clicking the planter on the **Planters** page in Auto mode. **Inventory** searches for it instead.

## Manual planters

The macro places and collects up to 3 planters each cycle. On the **Cycles** page, click a slot and pick its planter and field. Set the field or planter to **None** to skip it.

## Rules and schedule (1.5.0)

In Manual and Auto mode, the **Rules & Schedule** page sets when each of the 3 planter slots is used and harvested. If you leave it alone, planters work as before.

**Place and harvest** picks when a slot is used:

* **Always**: the default.
* **Protect nectar only**: waits until the field's nectar is under **Protect Nectar Below (%)**, which is 70 by default.
* **Spare time only**: waits until no other task is ready.

**Harvest schedule** picks when a slot is harvested:

* **Harvest settings**: the default. Uses the harvest settings above.
* **Every X hours**: turn off **Restart Timers on Harvest** if a late harvest should keep the original rhythm.
* **At set times**: times of day, separated by commas. Use 24-hour (20:30) or AM/PM (8:30pm). The note under the box shows which times the macro read.

A schedule sets the harvest time when the planter is placed, so changes apply from the next planter. Bonus Loot planters ignore schedules and always grow fully.

**Nectar Forecast** shows each nectar now and after the coming harvests. It appears once the macro has read your nectars while running planters.

## Planters not being placed

* In Auto mode, check the **Fields** page. If every field is off, nothing happens and there's no warning. Pick another preset and then yours again, or tick the fields.
* If the macro keeps placing planters that are already out, pick them all up and press **Reset** next to **Clear Planter Timers**.
* Collect your planters before you reinstall.

See [Planter problems](../troubleshooting/planters.md) for more.

## Auto planters

Auto mode decides what to plant based on your nectar targets. **Auto Harvest**, **Max Planters** and **Gather in Planter Fields** are on the **Harvest** page, and **Nectars to Upkeep** is on the **Nectars** page.

* **Presets** (on the **Nectars** page): recommended nectar priority and field settings for **Blue**, **Red**, and **White** hives, or **Custom**.
* **Nectar Priority**: the macro keeps nectars above their minimum percentage. A nectar higher in the list has higher priority.
* **Nectars to Upkeep**: how many nectars from the top of the list get planters (1 to 5). Lower it if you cannot keep all five up.
* **Auto Harvest**: the macro decides when to harvest. This overrides **Harvest Every**.
* **Max Planters**: the most planters that can be out at once.
* **Gather in Planter Fields**: gathers in the planter's field right after placing it, so you collect while it grows.
* **Degradation Weight**: raise it to spread planters across more fields for more loot. It does not change how long planters grow.
* The **Planters** and **Fields** pages: limit which planters and fields Auto can use.

### Wax and bonus loot drops

Two options on the **Bonus Loot** page plant the planter and field pairs that drop extra items when their cooldown is up. These go before the other planters and grow fully. They use the planters and fields you allowed.

* **Monthly Waxes**: Caustic and Swirled Wax.
* **Bonus Loot**: other loot such as Glue, Oil, Blue Extract and Neonberries. From 1.5.0 it also gets a daily Loaded Dice, from a Heat-Treated Planter in Mushroom and a Hydroponic Planter in Blue Flower.

If an option is greyed out with a hint, enable a planter that gives that drop on the **Planters** page. The **Wax from planters** chart on the **Bonus Loot** page shows which planters drop which wax.

**Drop ranking** (1.5.0): add the drops you want and put the most important first. Both options then plant only for the drops on the list. Leave it empty to plant for every drop they cover.

**Drop Cooldowns** (1.5.1): if you already collected some of these drops yourself, press **Set** and enter how many days are left on each one. The macro waits that long before it plants for it. Enter 0 if a drop is ready.

**Drop Cooldowns** (1.5.1): if you already collected some of these drops yourself, press **Set** and enter how many days are left on each one. The macro waits that long before it plants for it. Enter 0 if a drop is ready.

## Share your settings

**Export**, under the list of pages, copies your planter setup to the clipboard. **Import** opens a box where you paste it to load it.
