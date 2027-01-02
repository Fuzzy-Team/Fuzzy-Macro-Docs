---
description: Use Mixed AI, Blue AI, Red AI, White AI and BloomsAI, pick token priorities and see what the model detects.
---

# AI Gathering

AI Gathering follows tokens on screen instead of walking a fixed shape.

## Turn it on

On the **Gather** tab, set **Shape** to **Mixed AI**. **Preferred Tokens** appears. Choose the tokens to chase and drag them into priority order.

Before 1.5.2, Mixed AI was called **Fuzzy AI Gather**. If you already used it, your fields, presets and token orders carry over.

## Pick an AI pattern (1.5.2)

| Pattern | Made for | Fields |
| --- | --- | --- |
| **Mixed AI** | Any hive | All |
| **Blue AI** | Blue hives | Blue Flower, Bamboo, Pine Tree, Stump, Clover, Cactus, Mountain Top |
| **Red AI** | Red hives | Mushroom, Strawberry, Rose, Pepper |
| **White AI** | White hives | Sunflower, Dandelion, Spider, Pineapple, Pumpkin, Coconut |

**Shape** only lists Blue AI, Red AI and White AI in their own fields. In any other field, the macro runs Mixed AI instead.

* **Mixed AI** collects tokens in your order.
* **Blue AI** stays under your balloons and takes the tokens near them first. During a Pop Star it pops bubbles until Bubble Bloat reaches **Bubble Bloat to Keep**. That setting is per field and starts at x3. **Off** never walks to bubbles.
* **Red AI** hits Precise Bee's targets first and picks up tokens in between.
* **White AI** plays the targets like Red AI, but ignores Scorching Star. After it takes a Triangulate token near a mark, it walks across the mark so the triangle covers it. Gummy Bee's Glob and Gumdrop Barrage come right after the targets in its starting token order.

## Hive colors (1.5.0)

In the token list, pick **All**, **Red**, **Blue** or **White**.

* Picking a color hides the other colors' tokens and stops the macro collecting them, for every field and sprout. The choice is saved in your profile.
* Red, Blue and White each keep their own order for each field, starting from a preset. Click the selected color again to restore its preset, then **Save Tokens**.
* **All** uses the field's normal ranking and labels tokens that only some hive colors use.
* From 1.5.2, Blue AI saves its own color, which starts on **Blue**. Red AI always uses the red order, and White AI the white one.

Related tokens, such as the bear morphs, share one row. Hover over its icon to see what's in it.

## Sprout tokens (1.5.0)

Sprouts have their own list under **Collect → Sprouts**, with the same hive colors. Press **Customize Tokens** to open it. It has three buttons:

* **Loot Only**: the field's own drop, then other loot.
* **Loot Then Abilities**: the same, then Token Link and ability tokens.
* **Clear**: unticks everything.

A list you've already saved doesn't change until you press one of these.

## Models

Under **Config → Display & AI → AI Models**:

* **BloomsAI Model**: Standard is the most accurate. Light and Mini are faster.
* **Find Sprinklers With AI** finds your sprinkler with AI instead of by color.

If a model is missing, open **Model Downloads** on the same page and press **Download Missing Models**.

**Config → Display & AI → Show AI Detections Over Roblox** (1.5.0) draws what the model sees. From 1.5.2, Blue AI also shows balloons, and bubbles while it is popping them.

## Patterns tied to a field

Some patterns only work in certain fields, such as the pine, bamboo, pepper, rose and strawberry patterns made for them. [Gather patterns](gather-patterns.md) lists them. From 1.5.0, bambe also works on Spider, and **Config → Appearance → Show Disabled Patterns** lets you run any pattern in any field. It's off by default, and a pattern may drift off a field it wasn't made for.

Spider and Coconut use the lines pattern by default from 1.5.0. Fields you've already saved keep their settings.
