---
description: Fix planters that are never placed, can't be confirmed, or can't be found in your inventory.
---

# Planter problems

## Auto mode never places anything

Nothing is ticked on the **Fields** page of the **Planters** tab. The macro doesn't warn you, and the preset box can show **Blue** while every field is still off.

Pick another preset and then yours again, or tick the fields yourself. When it works, the log says `Auto-planter chose <planter> in <field> for <nectar>`.

## "Couldn't confirm … was placed"

The planter may be on the ground even though the macro couldn't tell. It then searches your inventory for it, doesn't find it, and can repeat this.

* Put your planters on the hotbar and set each one's slot, on the **Hotbar Slots** page in Manual mode or by clicking the planter on the **Planters** page in Auto mode. **Inventory** searches for it instead.
* Update to 1.5.0 or later, which waits longer when your Mac reads text slowly. See [Updates and betas](../using-the-macro/updates.md).

## "Could not find … planter in inventory"

* Check that the planter isn't already placed. If it is, pick it up and press **Reset** next to **Clear Planter Timers** on the **Harvest** page.
* Set a hotbar slot for it.
* Use one of the listed [screen resolutions](../setup/display-settings.md).

## Still not working

See [Set up and maintain planters](../using-the-macro/planters.md), then [ask for help](getting-support.md) with a debug folder.
