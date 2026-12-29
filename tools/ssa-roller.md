---
description: Roll the Supreme Star Amulet generator until it matches the passives and stats you want.
---

# SSA Roller (BETA)

Rolls the Supreme Star Amulet generator until a roll matches what you want, then stops with the result open so you can choose Keep or Replace in the game.

1. Stand at the generator with its E prompt showing, or leave an SSA result open.
2. Choose the **Main Passive**. Turn on **Double Passive** if you roll with two (500b per roll) and pick the side passives.
3. Add up to five stats. Leave **Min %** blank to accept any value.
4. Set **Honey Limit** in trillions (0 means no limit). It counts only what this tool spends.
5. Click **Start**.

Three options change how it behaves:

* **Wait for Discord Command** shows what it sees, then waits for `/ssa go` before it clicks anything. This is on by default.
* **Manual Review** sends each match to Discord so you can approve (stop) or deny (keep rolling). You can also use `/ssa approve` and `/ssa deny`. These need the [Discord bot](../discord-setup/discord-bot-setup.md).
* **Safety** stops the tool if it cannot read a full roll in time.

The tool reads each roll with OCR, so watch the first few rolls.

Stop the main macro first. The tool stops with the macro stop keybind (F3 by default).

For the other tools, see [Standalone tools](standalone-tools.md).
