---
description: Coordinate a main account with alts using Alt Sync, account roles and Pattern Sync.
---

# Running several accounts

Each account runs its own copy of the macro with its own Discord bot. To run one on the same Mac, see [Set up a second macOS account](../second-account/setup.md). That setup is experimental.

## Two Roblox windows in one macOS account

Members have opened a second Roblox client to play two accounts side by side on macOS. It can stop working after a Roblox update.

1. Open Roblox and join a game on your first account. Do this before you open the second client.
2. In Finder, open **Applications**, right-click **Roblox** and choose **Show Package Contents**.
3. Open **Contents → MacOS** and open **RobloxPlayer**.
4. In your browser, sign in to the second account and join from there.

This isn't a way to macro two accounts at once. Fuzzy Macro closes Roblox before it rejoins, which takes the other client with it.

## Alt Sync

On the main account, go to **Boost → Alt Sync**.

1. Turn on the switch at the top of the page, then up to three alts.
2. For each, paste a remote-control webhook into its box: a webhook in a channel that alt's bot can see.
3. Choose the **Default Alt Field**.
4. Put each alt in **Alt** mode.

When the main collects a booster, the alts move to that field, then return after **Boost Duration** (900 seconds). **Follow Buff Bar Boosts** also follows boosts you got another way, though not Spider or Pineapple. **Send To Field** moves an alt right away.

### Request materials during a boost (1.5.1)

1. On the main account, record **Request Alt Materials** under **Config → Keybinds & Mini Window**. It starts unassigned.
2. On each alt, go to **Boost → Alt Sync → Material Webhook ID**. Enter only the digits immediately after `/webhooks/` in the webhook URL the main uses for that alt. For a field alt, use the Field Alt Webhook ID. Leaving this blank disables requests.
3. On each alt, open **Boost → Hotbar** and set **Use When** to **Main: Materials** for the slots you want it to use.

Press the keybind on the main to give running alts 30 seconds to use those slots. Each alt follows its own timers and buff conditions. For example, one alt can use Jelly Beans while another uses Gumdrops every two seconds. A request won’t start a stopped alt or reset a cooldown.

## Account roles (1.5.0)

On **Boost → Account Role**, set **Solo**, **Main** or **Field Alt 1** to **3**. Field alts gather their own field and join the main's boosted field for 15 minutes after each message. The main needs a **Field Alt Webhook**.

## Pattern Sync (1.5.0)

Alts sent to the same field start their patterns together. On the main and every alt, open **Boost → Pattern Sync**, turn it on and use the same **Webhook**. **Sync Timeout** is how long the main waits for late alts.
