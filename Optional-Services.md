Equipment upkeep, transfers and casting minimums start disabled. A GM can enable them separately in **Configure Settings → Arcane Express**. Casting rates are in whole copper pieces. A rate of 100 equals 1 gp.

## Equipment assessment

Check **Enable Equipment Upkeep** and save the world settings to show the assessment controls. Turning it off closes equipment windows and hides outstanding invoices for everyone. Re-enabling it restores saved rates and unpaid invoices. Spell costs and savings work either way.

After an adventure, open **Configure Settings → Arcane Express → Assess equipment** or use **Assess equipment** in a character’s account. The GM can also call `game.modules.get("arcane-express").api.assessEquipment()`.

1. Use the pencil beside the date to name the event. **Choose adventurers** lists world characters. The initial selection includes assigned player characters, primary party characters and the character whose account opened the assessment.
2. Review weapons and equipment, including carried gear. Each inventory entry starts at **None** and counts once regardless of stack size. Natural and unarmed entries are excluded. Select **Low**, **Medium** or **Heavy**, or use **Set all** for the selected character.
3. **Rate card** sets world prices in gp. Missing rarity uses Common. For artifacts and unknown rarities, enter a price with the pencil after selecting usage. Selecting usage again resets an individual price adjustment.
4. **Preview statement** shows the selected character’s bill. **Review statements** lists everyone with a positive total. **Issue statements** saves a separate invoice on each character and opens it for online owners. Issuing a statement does not spend coins or change item stats.

| Rarity | Low | Medium | Heavy |
| --- | ---: | ---: | ---: |
| Common | 1 gp | 2.5 gp | 5 gp |
| Uncommon | 2 gp | 5 gp | 10 gp |
| Rare | 4 gp | 10 gp | 20 gp |
| Very rare | 8 gp | 20 gp | 40 gp |
| Legendary | 16 gp | 40 gp | 80 gp |

**Later** and closing the statement leave it in **Outstanding invoices** on both account tabs. Each invoice keeps its original amounts, usage and equipment names through reloads, gear edits and price changes. Paying requires enough coins in the character’s purse. Confirmation deducts the amount and clears the selected invoice in one actor update. Spell savings stay separate. Unpaid invoices live in `flags.arcane-express.invoices`. Arcane Express keeps no paid invoice history.

## Send money

Enable **Player transfers**. Open an owned world character’s account, choose **Send money**, select a recipient and enter an amount in gp. Review the recipient, last four card digits and remaining balance before sending. One copper piece is 0.01 gp. The payment uses only the sender’s purse. The recipient may be offline.

Assigned player characters appear first, followed by the primary party if configured, then other player-owned characters and NPCs under **Minions**. You can pay your own other characters. The sender, GM-only creatures and other groups are excluded.

An active GM and Query User permission are required. The GM client verifies the sender’s ownership and asks their client to confirm the exact pending request automatically. The sender and recipient are updated together. If another module blocks just one side, Arcane Express attempts to restore the other purse. Check both balances before retrying a timed-out or unconfirmed payment. Avoid concurrent purse edits on different clients.

## Casting minimums

Set **Leveled spells · minimum per cast (cp)** and **Cantrips · minimum per cast (cp)** independently. Zero disables that rate. The minimum applies once per direct spell cast, including spells without materials. Consumed components count toward the minimum after quantity is calculated. A reusable deposit stays in savings. With a 100 cp minimum, Magic Missile costs 1 gp, Revivify costs 300 gp, and Chromatic Orb costs 1 gp per cast while its 50 gp deposit remains held.

Explicit 0 gp waivers, scrolls, item casts, Recall Object and free reassertion remain exempt. The usual approval settings apply. **Ignore component prices below (cp)** filters material prices independently.

## Keep sessions predictable

Save world settings before looking for **Assess equipment**. Turning off upkeep also closes previews and payment confirmations on connected clients. Finish any assessment you want to keep before disabling it. Only issued invoices are saved.

Use **Payment authorization** to control spell payments. Transfers and equipment upkeep have their own switches. For component costs alone, leave both switches off and both casting minimums at zero.
