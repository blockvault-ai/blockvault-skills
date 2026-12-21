---
name: agent-shopping
description: Shop on any website for the user in two phases. 1) The assistant's browser builds the cart and returns the item list (name, variant, quantity, price, product URL, subtotal). 2) That list is sent to a Crossmint Agent Checkout, which rebuilds the cart and pays with the user's saved card only after the user approves the total. Use when the user asks to add products to a cart, buy, order or purchase on a website, or wants the final price with shipping and tax.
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

1. Call `browser_open` with the product link the user gave, or the store's search results page for the first item when the store has one (a search URL with the query, e.g. `https://<store>/s?k=<words>`); otherwise the store home.
2. For each item:
   - Pick the product that best fits the user's words. "Cheap" / "barato" / "precio bajo" means the lowest price among results that match exactly; "good rating" means 4 stars or more with a meaningful number of reviews. Skip sponsored results that do not match, and products for other models or sizes.
   - Open the product page, set the variant (size, color, model) and quantity, and add it to the cart.
   - Note from that page: the product URL (`page.url`), exact name, variant, quantity and price.
   - Ask the user only when two options fit equally well and differ in something they care about (model, size, color).
3. Open the cart page and check every line against the request: item, variant, quantity, price, subtotal. Remove or fix anything that does not match.
4. Call `browser_close`.

Keep it short: one search per item, no browsing of unrelated pages, no re-reading pages that did not change.

### Step 2: Show the items and confirm

Show the cart as a short list (name, variant, quantity, price) and the subtotal. This list is the handover to Crossmint.

- If the user asked only to fill the cart or see prices, stop here and offer to buy it.
- To buy, you need: a yes to this exact list, the delivery preference and the maximum spend including shipping and tax. Ask in one message only for what the user has not already said. With all three, go to Step 3 without asking again.

### Step 3: Hand the cart to Crossmint

Build `task` from the confirmed list of Step 2, one line per item with its product URL, then the rule for the rest:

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
