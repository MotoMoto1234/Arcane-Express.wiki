## Install Arcane Express

Tested with **Foundry VTT 13.351**, **D&D 5e 5.2.5** and **Midi-QOL 13.0.74**. This build targets Foundry V13. Midi-QOL and its dependencies are required. Core character sheets and Tidy 5e Classic and Quadrone are supported.

1. Back up your world before testing. In Foundry Setup, go to **Add-on Modules → Install Module**.
2. Paste this version-specific link into **Manifest URL** and choose **Install**.

   ```text
   https://github.com/MotoMoto1234/Arcane-Express/releases/download/v0.6.1/module.json
   ```

3. Launch your world and enable **Arcane Express**, **Midi-QOL** and its dependencies under **Manage Modules**. Keep Midi workflow automation enabled.
4. In **Configure Settings → Arcane Express**, leave **Payment authorization** on **Ask the caster** for your first game. Select the spell compendiums your group uses when the Underwriting Department opens, or choose **Remind me later**.

This manifest stays on v0.6.1. For a different build, use its [release manifest](https://github.com/MotoMoto1234/Arcane-Express/releases). For a manual install, extract [the module ZIP](https://github.com/MotoMoto1234/Arcane-Express/releases/download/v0.6.1/arcane-express-v0.6.1.zip) so the manifest sits at `Data/modules/arcane-express/module.json`.

## Choose your table rules

For a spell-only game, keep **Player transfers** and **Enable Equipment Upkeep** unchecked. Both minimum rates should be **0**. The separate **Exempt required equipment** checkbox concerns spell materials such as a weapon. Leave it checked if you want ordinary equipment requirements exempt from automatic component pricing.

An active GM and **Query User** permission are needed for remote approval requests and transfers. A group using the default caster approval mode can get started without configuring those features.

**Item Delete Check** is an optional companion for deletion prompts. Review any macros or activity expenses that already consume coins or components. Disable overlapping charges before testing.

## Try two spells on a test character

Use a character that owns both spells, has suitable slots and targets, and has at least 400 gp in the sheet’s currency fields. Use the standard material prices with no casting minimums or custom overrides.

| Action | Purse | Spell savings |
| --- | ---: | ---: |
| Begin with exactly 400 gp | 400 gp | 0 gp |
| Deposit 50 gp for *Chromatic Orb* | 350 gp | 50 gp |
| Cast *Chromatic Orb* twice | 350 gp | 50 gp |
| Decline the payment for *Revivify* | 350 gp | 50 gp |
| Approve *Revivify* and finish resource consumption | 50 gp | 50 gp |
| Withdraw the available *Chromatic Orb* deposit | 100 gp | 0 gp |

If you see **Needs review**, open the [GM guide](https://github.com/MotoMoto1234/Arcane-Express/wiki/GM-Guide) before continuing. The most common cause is a conflict between an imported cost and the material description.

## Before the first session

Open a character as a player and check both account tabs. If you chose GM approval, run one cast with the player and GM connected separately. After an import, check the Underwriting Department for unresolved spell costs.
