---
name: crossmint-checkout
description: Continue an explicit purchase, a confirmation on a previously selected cart, or a delivered-price request. Rebuild selected products through Crossmint, follow an existing checkout, request card approval or cancel. Not for product discovery.
metadata:
  tool: bash
  category: tools
  enabled: true
  secrets:
    - key: DELEGATE_JWT
      description: BlockVault delegate API session token issued via SIWE.
      siwe:
        provider: delegate
        blockchain: ethereum
---

# Crossmint checkout

Before calling `bash`, verify that the user accepted this exact selection and all-in limit. “What now?”, a product number or a changed price is not confirmation. If anything is missing, present the proposed total limit and standard shipping now, then wait for a decision. Do not start a checkout to discover a missing preference.

Reply in the user's language. Only physical goods and eligible real-world services. Never collect passwords, OTPs or card data. A quote is not permission to purchase. If the user rejects checkout, stop and say the order was not submitted. Never mention internal commands or ask for the same permission again.

### Step 1: Resume before starting

If an active `runId` for this exact selection exists, follow it in Step 3. For a completed or cancelled run report its state; never silently reorder. If a previous POST has an uncertain outcome check history first. Never start twice. Otherwise read the latest selected lines from this conversation: product links, variants, quantities, prices, currency and subtotal. A closed browser is normal. For an artifact, use `text_editor` with `command: "query"` and `expression: "items"` only if details are missing. Do not pass an artifact path or a browser session to the merchant.

If items are missing, ambiguous, stale or changed, call `load_skill` with:
- **skill_names**: Array, Required. `["agent-shopping"]`

Verify just the missing details, then resume checkout. Never submit all options from a comparison.

### Step 2: Agree on terms and submit

Reuse delivery, currency and explicit all-in maximum. When missing, propose standard delivery and the verified subtotal as a hard ceiling including shipping and tax. Never raise a limit or assume a product price filter is a spending authorization. Do not ask the customer to calculate shipping. Confirm the exact product, quantity, known price, proposed delivery and limit in one decision. If already confirmed, proceed without asking again. A request for a quote stays quote-only.

For missing confirmation or requested form fields call `run_js` with:
- **function**: "read_skill_reference"
- **data**: Object, Required. `{"skill":"crossmint-checkout","file":"questions"}`

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: Object, Required. `{"skill":"crossmint-checkout","file":"start"}`

Follow the request example using `bash`. Only after `403 consent_required`, call `run_js` with:
- **function**: "shop_consent"
- **data**: Object, Required. `{}`

Retry once only on granted consent. A successful POST means the checkout started, not that anything was purchased.

### Step 3: Follow the checkout to a verified outcome

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: Object, Required. `{"skill":"crossmint-checkout","file":"checkout"}`

Follow the returned run until a user decision or terminal result. For quote only, report the total and cancel. For a verified open card step with explicit purchase intent call `run_js` with:
- **function**: "card_pay"
- **data**: Object, Required. `{"runId":"<runId>"}`

Only the card sheet authorizes payment. Verify the terminal result before reporting an order.