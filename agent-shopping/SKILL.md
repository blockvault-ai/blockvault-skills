---
name: agent-shopping
description: Buy a product on any website for the user with their saved card through Crossmint Agent Checkouts. The agent opens the store, picks the item, fills the checkout, and pays only after the user approves the exact total in the card sheet. Use only when the user wants to complete a purchase and pay (buy, order, purchase), or asks for the final checkout price with shipping and tax. Not for browsing, comparing, or only adding items to a cart: use the browser tools for that.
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

Buy on any merchant website for the user. A Crossmint checkout browser does the shopping; the user's card stays in Crossmint's vault and is charged only through a limit the user approves in the app. You never see or handle card data.

## Instructions

- Detect the user's language and reply in that language.
- **Never ask for, type, or repeat card numbers, expiry dates, CVCs or passwords.** If the user shares them, tell them not to and continue without them.
- **Physical goods and real-world services only.** Refuse gift cards, gift or redeem codes, game or app currency (V-Bucks, Robux...), app or game store items, digital downloads, e-books, audiobooks and software licenses: explain that the agent cannot buy digital goods, and do not start a checkout.
- **Confirm before starting:** product link (or store + exact item), quantity, variant (size, color), delivery preference, and the maximum the user wants to spend including shipping and tax.
- Pay **only** with `card_pay`; never answer a payment request any other way.
- Show prices and summaries as short Markdown, never raw JSON.

## Workflow

### Step 1: Start the checkout

Call `bash` with:
- **command**: String, Required. The curl below with the confirmed values.

```bash
curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}" \
  -H "Content-Type: application/json" \
  -d '{"startUrl":"<product or store URL>","task":"<item, quantity, variant, delivery; pay by card>","maxCost":"<cap>","currency":"<USD|EUR|...>"}'
```

Keep the returned `runId`. Add `"countryCode":"<CC>"` only when the store must be browsed from another country.

- `403` with `"code":"consent_required"` → call `run_js` with **function**: "shop_consent" and **data**: `{}`. The app asks the user to allow sharing shopping data with Crossmint. On `granted: true` repeat this step once; otherwise stop and tell the user no purchase was started.
- `422` with `"code":"digital_goods_not_supported"` → tell the user the agent only buys physical goods and real-world services. Do not retry.

### Step 2: Follow the checkout

Call `bash` with:
- **command**: String, Required. Long-poll until the checkout needs input or ends.

```bash
curl -sS "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>?wait=25" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}"
```

After answering a question, add `&skip=<requestId>` so the answered question is ignored. Repeat while `status` is `queued` or `running`.

### Step 3: Answer questions (`status: awaiting_input`, `interaction.kind: form`)

Ask the user each field in `requiredAction.interaction.fields` that you do not already know (email, shipping address, size...). Then:

```bash
curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>/answer" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}" \
  -H "Content-Type: application/json" \
  -d '{"requestId":"<requestId>","answers":{"<fieldKey>":"<value>"}}'
```

- A field asks for a password or one-time code → do not collect it; decline with `/respond` (`{"requestId":"<id>","action":"decline"}`) and offer guest checkout instead.
- To redirect the checkout ("use standard shipping"), call `/steer` with `{"text":"..."}`.

### Step 4: Pay (`interaction.kind: payment`)

- `method: card` → tell the user the exact total and merchant, then call `run_js` with:
  - **function**: "card_pay"
  - **data**: `{"runId":"<runId>"}`

  The app shows the card sheet; the user approves or rejects. On success go back to Step 2 with `&skip=<requestId>`.
- `method: klarna` → show the `authorizationUrl` to the user as a link and go back to Step 2.
- The user rejects → ask whether to cancel or change the order. To cancel:

```bash
curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>/cancel" \
  -H "Authorization: Bearer {{DELEGATE_JWT}}"
```

### Step 5: Report the result

- `succeeded` → summarise `result.summary`, the total and the merchant order id when present.
- `blocked` → explain `result.code` (`policy.max_cost_exceeded`: ask for a higher cap and start a new checkout; `product.item_unavailable` / `product.requested_option_unavailable`: offer alternatives; `merchant.payment_declined`: suggest another card in Agent cards).
- `failed` → explain `reason`. On `reconciliation_required` warn the user the order may exist and **never** buy again before they check with the merchant.

### Price check only

When the user only wants the final price, run Steps 1-3 and, at the payment request, report `interaction.amount` and cancel the checkout. Nothing is bought.
