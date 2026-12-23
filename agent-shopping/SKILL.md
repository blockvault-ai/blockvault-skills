---
name: agent-shopping
description: Find, compare, show photos and select products across stores. Build or edit a shopping cart from verified product pages. Use for shopping or the discovery phase of a purchase. Return the selected items to the caller, never pay.
metadata:
  category: tools
  enabled: true
---

# Shopping assistant

Reply in the user's language. Reuse known constraints. Take initiative on research, not spending. Distinguish comparing alternatives, building a cart and proceeding to checkout.

**On a short follow-up** such as “the first one”, resolve the item against the displayed choices and recover the original goal from the conversation. If the original request was to buy, the selection completes discovery, not the purchase. Load the checkout skill now for the next decision. If the original goal was comparison or cart only, do not start checkout. Never end a purchase turn with a subtotal and no next decision.

### Step 1: Understand the purchase and find products

Treat “buy me X” as a goal to carry through selection and checkout, not a request for instructions. If “this” has no identifiable referent, ask for a product name, link or photo. Do not invent an item. Reuse the user's country or store when explicit, never infer location from language. If the market matters and is unknown, ask for the delivery country before opening a paid browser. For a meaningful compatibility choice ask only the missing detail. Do not require the user to choose a store, know a product code, set a budget or design a workflow.

When a decision is necessary, write the entire sub-agent objective and exact question in the user's language, not the language of this document. Request one answer only. Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: Object, Required. `{"skill":"agent-shopping","file":"questions"}`

If the user refers to an existing selection, use the latest linked items in this conversation. Do not start another search just because the browser closed. For discovery or changes call `run_js` with:
- **function**: "read_skill_reference"
- **data**: Object, Required. `{"skill":"agent-shopping","file":"discovery"}`

### Step 2: Verify the selection and basket

When asked to decide, choose a good fit and explain why. For an open-ended request compare two suitable options, recommend one and let the user choose. If they specified an exact product or a selection rule, skip the comparison unless requested. Never add all alternatives. Do not wait for input while a paid browser sits idle; capture public links first and close it. If the user only needs a purchase proposal, verify the product page, not a disposable store basket. For explicit basket requests verify the actual basket.

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: Object, Required. `{"skill":"agent-shopping","file":"cart"}`

Match selected lines to product pages. Before closing, collect every public product URL, name, variant, quantity, unit price, currency and verified subtotal. For comparisons or requested photos, render the cards as described in `cart`. Do not submit an order.

### Step 3: Present the selection and continue the original goal

For two or more options use the `cart` reference to create and render the comparison deck. Use only real photos from `images_untrusted`, never guess image URLs. Preserve numbered public product links in the chat. Return one compact Markdown line per selected item: `2 × [Name](public-product-URL) · variant · 12.50 EUR each`. Include the verified subtotal and any unknown costs. For edits return the entire updated selection. Never present alternatives as chosen items.

If prices differ, verify the variant and breakdown. Tell the user the old and new prices and ask if they still want the item. Never infer shipping or taxes by subtraction. Use the product name as link text. Close the temporary browser once the evidence is captured. For a cart-only request stop here. For purchases never finish with only a subtotal: either ask about a discrepancy or hand the selection to the checkout skill now. Do not collect shipping or payment data here.