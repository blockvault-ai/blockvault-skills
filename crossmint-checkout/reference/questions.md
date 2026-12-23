# Checkout decisions and forms

Write the whole task, including the exact prompt, placeholder and button labels, in the customer's language. The sub-agent returns only the answer and cannot start or approve a checkout.

Call `spawn_subagents` with:
- **tasks**: Array, Required. One task, `id` "checkout_gather", `objective` containing the user's language and the single decision or missing fields, `instructions` from the applicable section, `output_format` "Decision or requested fields only; cancelled if dismissed". Never delegate the checkout, browser, order or payment itself.

## Proposal

Use `ask_choice` once. In the localized `prompt` include seller, selected item(s), quantity, variant, subtotal, delivery, proposed all-in maximum and currency. Say that this checks the total, not that it pays. Offer “Check total”, “Change limit”, “Change selection” and “Cancel”. For a changed limit use `ask_input` with `input_type: "number"` and the currency. Reject a cap below the known subtotal; offer a cheaper selection. A changed proposal needs confirmation. If dismissed, stop. If interactive tools are unavailable, ask the same concise question in chat.

## Merchant form

Only when an active checkout requests it, collect missing delivery/contact fields one at a time with `ask_input` or the merchant's exact choices with `ask_choice`. Reuse previously confirmed answers. Explain why each is needed. Skip optional fields. Confirm sharing the completed details with the named merchant before submitting. If sign-in is mandatory, offer guest checkout if available or a different seller; never collect a password, one-time code, card number or login credentials. Do not pretend a login in the shopping browser authenticates the checkout. Cancelled input means stop, not consent.