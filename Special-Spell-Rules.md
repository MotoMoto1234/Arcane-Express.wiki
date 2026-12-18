## Pick the right payment type

Go to **Configure Settings → Arcane Express → Review spell costs**. Select the source spell and save a ruling. The following choices depend on that ruling.

**Charge and deposit** enforces both parts independently. For example, Legend Lore requires 200 gp held for its strips and spends 250 gp on incense each cast. The deposit is checked before payment authorization and again at consumption. **Variable charge** and **Variable deposit** prompt for a positive whole quantity. Confirm the actual quantity, including the caster if applicable. **Two deposit rates** allows a route choice for Deep Roots of the Moon. Use **Set coverage** in savings to fund the difference for a chosen quantity. Decreasing the quantity leaves surplus funds on deposit until withdrawal.

## Manage committed savings

**Savings withdrawals** defaults to owner control. The GM can require withdrawal approval across the world or set a different policy in a spell’s ruling. Requests expire after 60 seconds. Deposits are always owner actions.

| Underwriting option | What happens after a successful cast |
|---|---|
| Reuse the deposit | The same savings cover future casts. Available funds can be withdrawn. |
| Lock until GM review | The deposit stays committed to one ongoing casting. The GM must resolve it before another cast. |
| Commit per casting | Each concurrent cast locks its own deposit. Fund the next casting separately. |
| Named sapphires | Each casting asks which object to bind. The 2024 SRD **Recall Object** activity prompts for the sapphire to crush. If the imported spell lacks this activity, use **Crush sapphire** in **Spell savings** instead. This spends only the selected deposit. Object movement is handled separately. |

All entries remain in the character’s total savings while committed. **Release** returns funds to available savings. **Consume** permanently spends the commitment. Neither operation credits the purse. Ending an effect never automatically spends coins.

When an actor effect is disabled or deleted, the active GM gets a prompt if its originating spell or activity matches a commitment made in the two minutes before effect creation. This is a best-effort match. Check the object and casting time before confirming. If no matching effect exists, no GM was present or the association is uncertain, the GM can open **Spell savings → Review** for the individual commitment. Closing the prompt leaves funds locked.

**Example.** An adventurer funds two concurrent casts at 100 gp each. While both are committed, the account shows 200 gp in savings and 0 gp available. Releasing one commitment makes 100 gp available. The owner must still withdraw it to move those coins back to the purse.

## Special casting choices

Accept the relevant recommendation in Underwriting to enable these choices for that source spell.

- **Forbiddance** keeps its deposit for a standard cast. Choose **Complete permanent ritual** for the last casting. The existing deposit is spent once at consumption, using the normal payment authorization setting. The GM and player track the 30 days and location.
- **Greater Animate Dead** prompts for new creatures or free reassertion of control. For new animation, confirm total CR. **Astral Projection** suggests selected travelers plus the caster, counting the caster once. The caster can edit the quantity before the payment approval step.
- **Magic Jar** and **Secret Chest** suggest a single locked deposit. **Clone** and **Warding Bond** suggest separate commitments for concurrent casts. **Instant Summons** suggests named sapphires.
- **Ignore component prices below (cp)** defaults to 1 cp. **Exempt required equipment** defaults on for ordinary equipment requirements. Specialized priced objects, such as a miniature sword, still count. These settings affect automatic prices. Explicit GM prices take precedence when Material is enabled.
