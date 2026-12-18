## Choose who approves payments

Open **Configure Settings → Arcane Express → Payment authorization**.

| Mode | What happens |
| --- | --- |
| Ask the caster | The person casting the spell confirms the payment. This is the default. |
| Automatic debit | The cast proceeds without a payment prompt if the character has enough funds. |
| Request GM approval | A GM authorizes the payment. A GM casting directly sees the prompt locally. |
| Suspend service | Bypass spell charges and deposit checks. Existing savings stay on the actor. |

GM authorization uses Foundry’s Query User permission and an active GM. A denial, closed prompt, unavailable GM, or expired request stops the cast. If the GM leaves a player’s request unanswered for 60 seconds, the prompt closes and the player sees “GM approval timed out. No coins or spell slots were spent.” Deposits and withdrawals are separate owner actions.

**Offer accounts to NPCs** starts off. **Savings withdrawals** defaults to owner control. Change it to **Request GM approval** to review withdrawals or specify an exception in a spell ruling. Deposits remain owner actions.

## Review imported spells

On the first world load the active GM can choose the compendiums players use for spells. **Remind me later** leaves setup pending. **Skip setup** dismisses it for this world. Return through **Configure Settings → Arcane Express → Review spell costs**. The scanner reads pack indexes and saves decisions in world settings. It never edits a compendium or a character.

The picker recognizes the configured D&D Beyond Importer spell compendium, the system’s two SRD spell packs, the official Player’s Handbook spell pack and recognized premium D&D 5e spell packs. Automation compendiums from Chris’s Premades, MMM, Gambit’s Premades, Midi-QOL and Midi Item Showcase Community are excluded, even if selected in the importer.

- **Pricing reviews** shows questionable amounts. Compare the material description, imported field and recommendation. Change either the payment type or amounts before saving. Each accepted ruling takes effect immediately. **Decide later** leaves the spell pending.
- **Spells checked** lets the GM search for any spell in the audit and create a ruling. **Saved rulings** lets the GM modify or remove decisions. Selecting different sources for a scan preserves previous rulings. Select the original source again to manage its decisions.
- **Advisories** identifies unrelated spells sharing an identifier, disabled materials with prices, missing details and special circumstances. No identifier edits are necessary. Disabling Material removes automatic material charges. A casting minimum can still apply.
- **Check for new pricing issues** is enabled by default. The active GM checks selected packs at startup and after compendium updates. Changes are grouped into a single notice after activity settles. DDB Importer’s spell completion event shortens the delay. Reopen the audit to review issues or disable the setting for manual checks.

## Fix one price

Use **Review spell costs** for a particular source or edition, especially for a spell that needs both a charge and a deposit. Use **Manage spell costs** when the same fixed rule should apply across matching spells.

**Spell costs** lists directly owned spells with charges, deposits, waived costs or a price that needs review. Expand a row to see the material description and spell identifier. The GM can select **Set override** there or go to **Configure Settings → Arcane Express → Manage spell costs**.

1. Select **+ Add override** and match a spell identifier such as `chromatic-orb` or its full name such as `Chromatic Orb`. Matching ignores case, extra spaces and apostrophe style.
2. Enter the total in gp with up to two decimal places. A zero waives the cost. Choose the spell’s **Consumed** setting, **Charge per cast**, or **Reusable deposit**.
3. Select **Save overrides** to apply the changes across the world. Cancel discards edits. Remove an entry and save to restore the next applicable price. Previously deposited funds remain withdrawable.

## How Arcane Express chooses a price

Only direct spells with the effective **Material** property qualify for material prices. Removing Material by edit or enchantment exempts the spell from material charges even with a saved price. The optional casting minimum still applies. Existing commitments remain available for GM review. Native item-linked Cast activities, scrolls, riders and triggered sub-activities are exempt. A secondary slot-disabled activity alongside a slot-consuming activity does not start a new charge. A direct slot-free spell can still require materials.

An underwriting ruling has priority for its exact source and material details. For copies without source links, Arcane Express checks an unambiguous DDB definition or matching spell name and identifier with the same material details and rules edition. Changed materials require a fresh review. Next come identifier overrides and then name overrides. Identifiers shared by unrelated names in the latest audit are skipped for identifier overrides. Legacy editions with the same name can share an identifier. Use source rulings for different prices.

When Cost is blank or zero, the module looks for a single fixed price in the materials text. It accepts standard coin abbreviations and English coin names, including `50+ GP`, `1,000 gold pieces` and `2 copper pieces`. Unpriced materials carry no component charge. The breakdown shows the source of each price. This lookup does not search the spell’s full description.

When the automatic price is ambiguous, the cast stops until the GM sets a price. Legacy Revivify with a 100 gp field and 300 gp material text uses 300 gp. A recommendation is never applied automatically. Disable separate material-consuming macros or activity expenses for the same component.

**Ignore component prices below (cp)** starts at 1. A threshold of 100 ignores prices below 1 gp and includes prices of exactly 1 gp. Explicit GM prices take priority. See [special spell rules](https://github.com/MotoMoto1234/Arcane-Express/wiki/Special-Spell-Rules) for variable deposits and spells that keep funds committed.

## Open a tool from a macro

The GM can open Underwriting with `game.modules.get("arcane-express").api.underwrite()`. An owner with an actor in scope can open savings with `game.modules.get("arcane-express").api.openAccount(actor)`.
