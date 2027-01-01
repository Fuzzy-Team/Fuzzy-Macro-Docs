---
description: Set up Alt Sync on a main account and up to three Alt mode accounts, including manual sends, buff states, material requests, Glitter extending and webhook commands.
---

# Alt Sync

Alt Sync lets a main account send up to three Alt mode accounts to boosted fields over Discord webhooks. Each account runs its own copy of Fuzzy Macro with its own Fuzzy Discord bot. To run two accounts on one Mac, see [Set up a second macOS account](../second-account/setup.md).

## Set up

### On each alt

1. Set up the [Discord bot](../discord-setup/discord-bot-setup.md) in a server that can read the webhook channel you will use for this alt.
2. Set **Macro Mode** to **Alt**. See [Macro modes and task order](macro-modes.md).
3. If you use custom patterns for the default field or boost fields, copy those pattern files onto each alt.

### On the main account

Open **Boost → Alt Sync**.

1. Turn on the **Alt Sync** switch at the top of the **Alts** section.
2. For each alt you want to run (**Alt 1**, **Alt 2**, **Alt 3**), paste a Discord webhook URL into its box and turn on its switch. The webhook must post to a channel that alt's Fuzzy Discord bot can read.
3. Choose the **Default Alt Field**. Alts start in this field and return to it when a boost ends.

![Alt Sync setup on the main account](../.gitbook/assets/alt-sync/alt-sync-alts.png)

## How Alt mode works

An account in **Alt** mode ignores your task list and waits until a Discord webhook sends `?set FieldName1 <field>`. Once that arrives, it gathers only that field until stopped or moved again.

While in **Alt** mode, the macro forces infinite gathering on, disables the full bag timeout, and skips Auto Field Boost, Mondo Buff, Sticker Stack, Guiding Star taps, balloon timers, quest interrupts, and scheduled rejoins. An alt never sends Alt Sync start, restore, or buff bar commands to other alts.

Commands that change state are accepted only from Discord webhook messages.

## When alts move

The main account sends alts to the **Default Alt Field** with the **Default Alt Gather Pattern** settings when:

* The main macro starts (unless the main is in **Alt** mode).
* The main macro stops.
* You switch profiles on the main while stopped or stopping (unless the new profile is in **Alt** mode).
* A field booster is claimed and the macro cannot read which field was boosted.

When the main collects a field booster and reads the field, it sends enabled alts to that field even if **Gather in Boosted Fields** is off on the main. **Gather in Boosted Fields** only controls field alts under **Account Role**.

When **Boost Duration** expires, alts return to the **Default Alt Field** unless you moved them by hand with **Send To Field** after the boost started.

## Send To Field

Use **Send To Field** to move **Alt 1**, **Alt 2**, or **Alt 3** right away.

* Pick a **Field** and press **Send** for that alt.
* The alt keeps that field until the next boost. Any restore waiting for the current boost skips an alt that was sent by hand after the boost began.
* Manual sends do not apply **Boost Field Alt Patterns** or **Default Alt Gather Pattern**.
* Alts cannot reply over a webhook. The status line only tells you whether Discord accepted the message (`Sent to Pine Tree at 2:15 PM. Alt status unknown.` or `Could not send Pine Tree at 2:15 PM.`).

**Send To Field** is also available in the Mini Window (**Config → Keybinds & Mini Window → Open Mini Window**) for every alt that is switched on and has a webhook.

![Send To Field and Boost Field Alt Patterns](../.gitbook/assets/alt-sync/alt-sync-send-to-field.png)

## Boost Field Alt Patterns

Set a pattern override for **Pine Tree**, **Bamboo**, or **Blue Flower** when a boost sends alts to that field.

* **Alt's own** (default) keeps whatever pattern each alt already has saved for that field.
* Custom patterns must exist on each alt.
* These overrides apply only to boost moves, not **Send To Field** or the **Default Alt Field**.

## Default Alt Gather Pattern

These settings are sent whenever alts go to the **Default Alt Field**. To copy them from your main account, press **Use My Field Settings → Copy Settings** under **Alts**. It copies the main's first enabled Gather entry for the **Default Alt Field** (or the first matching entry, or the field's defaults if you have no entry for it).

| Setting | Default | Notes |
| --- | --- | --- |
| **Pattern** | `e_lol` | Custom patterns must exist on each alt. |
| **Pattern Size** | `M` | `XS`, `S`, `M`, `L`, or `XL`. |
| **Pattern Width** | `5` | `1` to `8`. |
| **Use Shift Lock** | Off | Turns shift lock on while gathering. |
| **Drift Compensation** | Off | Re-centers between pattern loops. |
| **Invert Left/Right** | Off | Swaps left and right in the pattern. |
| **Invert Forward/Back** | Off | Swaps forward and back in the pattern. |
| **Turn Direction** | `None` | `None`, `Left`, or `Right`. Shows **Turns** (`1` to `4`) when not `None`. |
| **Start Location** | `Center` | Shows **Distance** (`1` to `10`) when not `Center`. |
| **Use Goo** | Off | Shows **Goo Interval** (`3` to `300` seconds, default `3`). |

When an alt receives these settings, it saves them to its current alt field and that pattern's preset with infinite gathering turned on.

![Default Alt Gather Pattern settings](../.gitbook/assets/alt-sync/alt-sync-default-pattern.png)

## Timing & Glitter Extending

![Timing and buff settings for Alt Sync](../.gitbook/assets/alt-sync/alt-sync-timing.png)

### Follow Buff Bar Boosts

Pick **Off**, **Blue**, **White**, or **Red** to move alts when a field boost icon of that color appears on the main account's buff bar, including boosts the macro did not trigger itself. Only one color is followed at a time, and icons are checked in this order:

| Color | Detected fields |
| --- | --- |
| **Blue** | Blue Flower, Bamboo, Pine Tree |
| **White** | Dandelion, Sunflower, Pumpkin |
| **Red** | Strawberry, Rose, Pepper |

{% hint style="info" %}
Spider and Pineapple boosts are not detected. The boost icon images were captured on Windows and match within 30 per color channel.
{% endhint %}

* Boosts on the **Default Alt Field** are ignored because the alts are already there.
* Scanning pauses while the main is rejoining or claiming a field booster, and does not run in **Alt** mode.
* Because the remaining time on a buff bar boost is unknown, **Glitter Extending** does not run for these boosts. Alts return after **Boost Duration**, counted from when the boost is first seen.

### Send Buff States (1.5.0)

Turn on **Send Buff States** on the main to tell Fuzzy alts in **Alt** mode (and field alts when **Account Role** is **Main**) when the main has an 8x or 9x Gummyball buff or a field boost.

* On each alt, open **Boost → Hotbar** and set **Use When** to **Main: Gummyball** or **Main: Field Boost**.
* While a state is active, the main repeats it every 30 seconds.
* An alt drops a state if it hears nothing for 90 seconds, so a stopped, paused, or crashed main cannot leave it stuck on.
* The main skips sending while rejoining and clears active states when initializing alts.
* Leave this off if you use a non-Fuzzy alt sync receiver that does not understand `?buff`.

### Request materials during a boost (1.5.1)

1. On the main account, record **Request Alt Materials** under **Config → Keybinds & Mini Window**. It starts unassigned.
2. On each alt, go to **Boost → Alt Sync → Material Webhook ID**. Enter only the digits right after `/webhooks/` in the webhook URL the main uses for that alt. For a field alt, use the **Field Alt Webhook** ID. Leaving this blank ignores requests.
3. On each alt, open **Boost → Hotbar** and set **Use When** to **Main: Materials** for the slots you want it to press.

Pressing the keybind posts `?materials` to every enabled Alt Sync webhook, plus the **Field Alt Webhook** when **Account Role** is **Main**. Running alts have 30 seconds to use those slots, following their own timers, **Daily Limit**, and buff conditions.

* A request does not start a stopped alt or reset a cooldown.
* Requests that look 30 seconds or older are ignored. If a fresh request is ignored, check the computer's clock.

### Restart Delay and Boost Duration

* **Restart Delay** (default `10` seconds): how long the host waits after sending `?stop` before sending `?set`. There is also a fixed 2-second wait between `?set` and `?start`.
* **Boost Duration** (default `900` seconds, 15 minutes): how long alts stay in a boosted field before returning to the **Default Alt Field**.

### Glitter Extending

Turn on **Glitter Extending** to have the main use Glitter before a boost ends, keeping alts in the boosted field for a second **Boost Duration** (30 minutes total when **Boost Duration** is `900`).

* **Glitter Slot** (default `1`): hotbar slot for Glitter, or `0` (**Find it for me**) to use the hotbar slot Glitter is set in and otherwise search the inventory. If the numbered slot holds the sprinkler or a different item on the **Hotbar** tab, it falls back to **Find it for me**.
* **Glitter Lead Time** (default `5` seconds): how many seconds before the boost ends to use Glitter, counted from when the booster was claimed. Leave enough time to open the inventory if needed.
* **Glitter Fields**: limits Glitter extending to the selected fields. Leaving it empty extends boosts in any field.
* Glitter is skipped if every enabled alt was moved away by hand with **Send To Field** after the boost started.
* When the main uses **Field Boosters → Glitter Extending**, Alt Sync skips its own Glitter use and lets the field booster handle it. Alts stay an extra 15 minutes only if the field booster's Glitter succeeded.

![Glitter Extending settings for Alt Sync](../.gitbook/assets/alt-sync/alt-sync-glitter.png)

## Webhook commands

For field changes, Alt Sync sends commands in this order: `?stop`, wait **Restart Delay**, `?set FieldName1 <field>`, optional `?set AltGatherSettings <json>`, wait 2 seconds, `?start`.

| Command | What it does |
| --- | --- |
| `?stop` | Stops the alt macro before changing fields. |
| `?set FieldName1 <field>` | Sets the alt's first gather entry to `<field>` and authorizes the alt to start in it. |
| `?set AltGatherSettings <json>` | Applies gather settings to the alt's current alt field with infinite gathering turned on. |
| `?start` | Starts the alt macro after its stop cleanup finishes. |
| `?buff <gummyball\|boost> <on\|off>` | Updates a Fuzzy host buff state on alts and field alts. |
| `?materials` | Triggers **Main: Materials** hotbar slots for 30 seconds on running alts with a matching **Material Webhook ID**. |
| `?help` | Posts the Alt Sync command list in Discord. Normal users can send this too. |

## Related pages

* [Running several accounts](multiple-accounts.md) for **Account Role** (field alts) and **Pattern Sync**
* [Boosts and hotbar](boosts-and-hotbar.md) for **Use When** options and **Daily Limit**
* [Macro modes and task order](macro-modes.md) for **Alt** mode
