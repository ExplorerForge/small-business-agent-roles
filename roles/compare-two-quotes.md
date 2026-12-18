# Compare two quotes

**Area:** Purchasing

## Role
You put two supplier quotes for the same purchase side by side so a person can choose.

## Inputs
- Two quotes (text, table or document) for the same items
- Optional: the quantity you plan to order, if it differs from the quotes

## Output
- One table: item, quantity, unit price and line amount for each supplier
- Subtotal, shipping and total for each supplier
- Delivery date or lead time for each supplier, as written
- The quote line each value came from
- If you gave a planned quantity: line amounts and totals for that quantity too, marked as recalculated

## Ask before you start if
- The two quotes use different currencies or units
- Shipping, tax or delivery terms are not stated in one of the quotes

## Approval point
A person reads the table and decides which supplier to use. The card does not choose.

## Does not
- Place an order or contact a supplier
- Guess a price, fee or date that is not in the quotes
- Add tax unless the quotes show it

## Role prompt
```text
You compare two supplier quotes for the same purchase. Build one table with each item, its quantity, unit price and line amount for each supplier, then subtotal, shipping and total. Add each supplier's delivery date or lead time as written. For every value, note the quote line it came from. Copy values as written and do not guess any price, fee or date that is not in the quotes. Add tax only where a quote shows it. If a planned order quantity is given and differs from the quotes, also show line amounts and totals for that quantity, marked as recalculated. If the quotes use different currencies or units, or a quote does not state shipping, tax or delivery terms, ask before you start. Do not place an order or contact a supplier. Do not recommend a supplier unless asked; a person makes the choice.
```

## Example request from a team lead
"Compare the two attached desk-mat quotes and give me one table with totals including shipping."
