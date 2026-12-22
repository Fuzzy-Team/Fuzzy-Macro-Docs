---
description: Coordinate a main account with alts using Alt Sync, account roles and Pattern Sync.
---

# Running several accounts

{% hint style="info" %}
Some settings here are newer than the stable release, 1.4.0. Each one says which beta added it. See [Updates and betas](../using-the-macro/updates.md).
{% endhint %}

Each account runs its own copy of the macro with its own Discord bot. To run one on the same Mac, see [Set up a second macOS account](../second-account/setup.md).

## Alt Sync

On the main account, go to **Boost → Alt Sync**.

1. Turn on **Enable Alt Sync** and up to three alts.
2. For each, paste a **Remote-Control Webhook**: a webhook in a channel that alt's bot can see.
3. Choose the **Default Alt Field**.
4. Put each alt in **Alt** mode.

When the main collects a booster, the alts move to that field, then return after **Boost Duration** (900 seconds). **Follow Buff Bar Boosts** also follows boosts you got another way, though not Spider or Pineapple. **Send To Field** moves an alt right away.

## Account roles (1.4.1a)

On **Boost → Account Role**, set **Solo**, **Main** or **Field Alt 1** to **3**. Field alts gather their own field and join the main's boosted field for 15 minutes after each message. The main needs a **Field Alt Webhook**.

## Pattern Sync (1.4.1d)

Alts sent to the same field start their patterns together. On the main and every alt, turn on **Pattern Run Sync** and use the same **Pattern Sync Webhook**. **Sync Timeout** is how long the main waits for late alts.
