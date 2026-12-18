## A cast stopped

| What you see | What to check |
| --- | --- |
| **Deposit … more for this spell** | Open **Spell savings**, fund the shortfall for this exact spell and cast again. Savings on a different copy cannot cover it. |
| **This spell already has committed funds** | The GM can open **Spell savings → Review** and confirm whether the previous casting has ended. |
| **Unclear component price** | Compare the cost field and materials text in **Spell costs**. The GM can save a source ruling or set an override. |
| **GM approval timed out** | The 60-second request expired. No coins or spell slots were spent. Check the active GM and Query User permission, then retry. |
| **Spell details changed** | Reopen the spell to check for an edit or new ruling. Start a new cast so it uses the current price. |
| **This activity already spends coins** | Check for separate currency consumption on the activity. Choose one automation to handle that cost. |

## The amount looks wrong

- **The character has money but cannot pay.** Move coins out of containers and into the actor’s purse. Check that the gold you expect to spend is available outside savings.
- **A spell with no material component costs money.** Check the minimums for cantrips and leveled spells. A value of 100 cp means 1 gp.
- **A spell is free.** Check Midi workflow automation, payment mode, the enabled Material property, ownership, thresholds and GM waivers. Scrolls and spells cast through items are generally exempt.
- **A saved price stopped applying.** Check the spell’s source, rules edition, identifier and material text. Review changed materials after an import. An identifier shared by unrelated spell names can block an identifier override.
- **A payment went through but the attack missed.** Payment occurs when the system consumes resources. The outcome does not trigger a refund.

## Controls are missing

Check ownership and the **Spellbook button** preference, then reopen the sheet. The header control also opens the account. NPC accounts are disabled by default.

**Assess equipment** appears for GMs after enabling **Enable Equipment Upkeep** and saving settings. Players only see outstanding bills when upkeep is on. **Send money** requires **Player transfers** and an eligible owned world character.

## Recover savings or remove the module

1. If a spell has already been deleted, look for **Spell removed** in the original character’s **Spell savings**. The deposit follows the old item ID.
2. Ask the GM to review any commitments. **Release** makes the money available for withdrawal. **Consume** permanently spends it.
3. Choose **Withdraw** or **Request**. Confirm that the coins returned to the purse. If you replaced a spell, fund the new copy separately.
4. Before uninstalling, repeat this check for every funded actor and review outstanding invoices with upkeep enabled. Back up the world after confirming balances.

## A transfer timed out

Check both characters’ purses before retrying. The recipient can be offline, but the transaction needs an active GM. Keep other clients from editing either balance during the transfer. Arcane Express has no persistent transaction history.

## Report a problem

[Open an issue](https://github.com/MotoMoto1234/Arcane-Express/issues/new) with the Foundry, D&D 5e, Midi-QOL and Arcane Express versions, sheet type, spell source and edition, steps to reproduce, expected charge and observed balance. Include the material fields and payment mode if relevant. Redact private campaign details.
