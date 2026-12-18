## Find your account

Use the emerald credit-card button beside the spell filters in the core Spells tab or Tidy 5e’s Spellbook tab. It opens **Spell costs** for that actor. The original sheet header button opens **Spell savings**. Switch views inside the account window. Each user can hide the spellbook button in Arcane Express settings and reopen the sheet.

The spellbook button supports the core sheet and Tidy 5e 12.5.5 (Classic and Quadrone) with or without Carolingian UI 4.6.10. Hover over the button or focus it with the keyboard to see a gold outline.

**Spell costs** shows what each priced spell requires. Expand a row to see its material description, identifier and the source of the price. **Spell savings** shows how much is available to withdraw and how much is committed to ongoing casts.

## Pay for a spell

- **Revivify** costs 300 gp per cast. Approval reserves no funds. D&D 5e posts the charge with the spell’s resource consumption. Canceling before that step costs nothing. A missed attack or failed outcome after casting does not refund the charge. The system's resource refund includes the coin changes.
- **Chromatic Orb** requires its own 50 gp deposit. Open the credit-card button on the actor sheet, choose **Deposit 50 gp**, then cast as often as needed. Trying to cast without coverage opens the account and stops that cast. The deposit stays out of the purse until withdrawn. It cannot cover a second spell.
- **Withdraw** returns the available portion of a spell’s deposit. Each entry follows its owned item ID. If you replace or delete a spell, resolve its commitments, withdraw the old deposit and fund the new copy. Withdraw balances before uninstalling the module.

Your GM chooses the payment mode. If you see an approval prompt, read the amount before accepting it. If a GM request expires after 60 seconds, check that the GM is available before trying again. Payment receipts are private and can be switched off under **Configure Settings → Arcane Express → Payment receipts**.

## Read the savings labels

| Label | What to do |
| --- | --- |
| Unfunded | Choose **Deposit** to move the missing amount from your purse. |
| Covered | Cast normally. Ordinary reusable deposits stay available. |
| Next casting | A previous cast has committed some of the savings. Fund the next cast separately. |
| Committed | Ask the GM to review the active casting before trying to withdraw those coins. |
| Spell removed | Resolve any commitments, then withdraw the remaining funds from the old entry. |

A **Request** button means the GM must approve the withdrawal. For variable costs, choose **Set coverage** and enter the quantity. Lowering the quantity leaves any surplus in savings until withdrawn.

## Your card

Savings and payment dialogs show the same emerald card with the character’s name and a fictional 16-digit number. The number follows the world actor’s ID through renames, reloads and token changes. A copy or a new import with a different actor ID receives its own number. Coins and deposits still belong to the actor casting the spell.

The first four digits are always `0020`. The remaining digits come from the actor ID. If two IDs generate the same number in a world, the active GM’s client saves an alternate number on the later actor under `flags.arcane-express.card`. The embossed “Member Since 1492 DR” is decorative.

The account counts the five standard denominations and makes change. It cannot spend money inside containers. If another player is editing the same purse, finish one transaction before starting the next.
