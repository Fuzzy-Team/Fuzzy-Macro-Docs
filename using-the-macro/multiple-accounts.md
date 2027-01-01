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

On the main account, go to **Boost → Alt Sync**. Turn on the switch at the top of the page, enable up to three alts with remote-control webhooks, pick a **Default Alt Field**, and put each alt in **Alt** mode.

For all settings, **Send To Field**, **Default Alt Gather Pattern**, **Follow Buff Bar Boosts**, **Send Buff States**, **Request Alt Materials**, **Glitter Extending**, and the webhook command reference, see [Alt Sync](alt-sync.md).

## Account roles (1.5.0)

On **Boost → Account Role**, set **Solo**, **Main** or **Field Alt 1** to **3**. Field alts gather their own field and join the main's boosted field for 15 minutes after each message. The main needs a **Field Alt Webhook**.

## Pattern Sync (1.5.0)

Alts sent to the same field start their patterns together. On the main and every alt, open **Boost → Pattern Sync**, turn it on and use the same **Webhook**. **Sync Timeout** is how long the main waits for late alts.
