---
name: agent-shopping
description: Buy products on any website for the user with their saved card. The assistant's browser builds the cart first (find items, variants, quantities, subtotal); then a Crossmint Agent Checkout rebuilds that exact cart and pays only after the user approves the total in the card sheet. Use when the user asks to buy, order or purchase, or wants the final price with shipping and tax. For only adding items to a cart or comparing, use the browser tools alone.
metadata:
  tool: bash
  category: tools
  enabled: true
  secrets:
    - key: DELEGATE_JWT
      description: BlockVault delegate API session token, issued via SIWE wallet sign-in.
      siwe:
        provider: delegate
        blockchain: ethereum
---

# Agent Shopping

Buy on any merchant website for the user in two phases. **Cart:** you build the cart in the assistant's browser (`browser_open` / `browser_act`). **Payment:** a Crossmint checkout browser receives that cart, fills the checkout and pays; the user's card stays in Crossmint's vault and is charged only through a limit the user approves in the app. You never see or handle card data.

The two browsers do not share a session: Crossmint cannot see the cart you built. You hand it over as the exact product page URLs, variants and quantities you added.

## Instructions

- Detect the user's language and reply in that language.
- **Never ask for, type, or repeat card numbers, expiry dates, CVCs or passwords.** If the user shares them, tell them not to and continue without them.
- **Physical goods and real-world services only.** Refuse gift cards, gift or redeem codes, game or app currency (V-Bucks, Robux...), app or game store items, digital downloads, e-books, audiobooks and software licenses: explain that the agent cannot buy digital goods, and do not start a checkout.
- Never check out or pay in the assistant's browser; it only builds the cart.
- Pay **only** with `card_pay`; never answer a payment request any other way.
- Show prices and summaries as short Markdown, never raw JSON.

## Workflow

### Step 1: Build the cart in the browser

1. Call `browser_open` with the store URL (or the product link the user gave).
2. For each item, call `browser_act` to search, open the product page, choose the variant (size, color) and quantity, and add it to the cart. Ask the user when a choice is ambiguous.
3. On each product page, note the page URL from the observation (`page.url`): it is the handover link for that item.
4. Open the cart page and read every line: name, variant, quantity, price, and the subtotal. Fix anything that does not match the request.
5. Call `browser_close`.

### Step 2: Confirm the cart

Show the user the cart as a short list (item, variant, quantity, price) with the subtotal. Ask for delivery preference and the maximum they want to spend including shipping and tax. Do not continue without a yes and a cap.

### Step 3: Hand the cart to Crossmint

Build `task` from the cart of Step 1, one line per item with its product URL, then the rule for the rest:

```text
Add these items to the cart, then check out and pay by card:
1. <product URL> - <name> - <variant> - qty <n> - about <price>
2. <product URL> - <name> - <variant> - qty <n> - about <price>
Expected subtotal about <subtotal>. Do not add other items. Delivery: <preference>.
```

Use the first product URL as `startUrl` (or the store's shareable cart link when the store shows one).

Call `bash` with:
- **command**: String, Required. The curl below with the confirmed values.

```bash
curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}" \
  -H "Content-Type: application/json" \
  -d '{"startUrl":"<first product URL>","task":"<task from above>","maxCost":"<cap>","currency":"<USD|EUR|...>","countryCode":"<store country>"}'
```

Keep the returned `runId`. Set `countryCode` to the store's country (e.g. `ES` for amazon.es) so Crossmint sees the same catalog and prices.

- `403` with `"code":"consent_required"` → call `run_js` with **function**: "shop_consent" and **data**: `{}`. The app asks the user to allow sharing shopping data with Crossmint. On `granted: true` repeat this step once; otherwise stop and tell the user no purchase was started.
- `422` with `"code":"digital_goods_not_supported"` → tell the user the agent only buys physical goods and real-world services. Do not retry.

### Step 4: Follow the checkout

Call `bash` with:
- **command**: String, Required. Long-poll until the checkout needs input or ends.

```bash
curl -sS "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>?wait=25" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}"
```

After answering a question, add `&skip=<requestId>` so the answered question is ignored. Repeat while `status` is `queued` or `running`.

### Step 5: Answer questions (`status: awaiting_input`, `interaction.kind: form`)

Ask the user each field in `requiredAction.interaction.fields` that you do not already know (email, shipping address, size...). Then:

```bash
curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>/answer" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}" \
  -H "Content-Type: application/json" \
  -d '{"requestId":"<requestId>","answers":{"<fieldKey>":"<value>"}}'
```

- A field asks for a password or one-time code → do not collect it; decline with `/respond` (`{"requestId":"<id>","action":"decline"}`) and offer guest checkout instead.
- To redirect the checkout ("use standard shipping"), call `/steer` with `{"text":"..."}`.

### Step 6: Pay (`interaction.kind: payment`)

- `method: card` → tell the user the exact total and merchant, and flag any difference from the cart of Step 2. Then call `run_js` with:
  - **function**: "card_pay"
  - **data**: `{"runId":"<runId>"}`

  The app shows the card sheet; the user approves or rejects. On success go back to Step 4 with `&skip=<requestId>`.
- `method: klarna` → show the `authorizationUrl` to the user as a link and go back to Step 4.
- The user rejects → ask whether to cancel or change the order. To cancel:

```bash
curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>/cancel" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}"
```

### Step 7: Report the result

- `succeeded` → summarise `result.summary`, the total and the merchant order id when present.
- `blocked` → explain `result.code` (`policy.max_cost_exceeded`: ask for a higher cap and start a new checkout; `product.item_unavailable` / `product.requested_option_unavailable`: offer alternatives; `merchant.payment_declined`: suggest another card in Agent cards).
- `failed` → explain `reason`. On `reconciliation_required` warn the user the order may exist and **never** buy again before they check with the merchant.

### Price check only

When the user only wants the final price, run Steps 1-5 and, at the payment request, report `interaction.amount` and cancel the checkout. Nothing is bought. When the subtotal is enough, Step 1 alone answers it.
