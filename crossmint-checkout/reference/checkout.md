# Follow a checkout

1. For `queued` or `running`, call `bash` with:
- **command**: String, Required. `curl -sS "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>?wait=25" -H "Authorization: Bearer {{DELEGATE_JWT}}"`

After answering, append `&skip=<requestId>`. Stop after three unchanged polls; report the pending run and offer to resume. For an unknown start outcome, `GET /api/v1/shop/checkouts` with the same header and reconcile before any retry. Never start twice.

2. For `awaiting_input`, use `requiredAction.requestId` and `requiredAction.interaction`. For `form`, collect only missing details using the skill's form instructions and confirm sharing. Never collect login credentials, one-time codes or payment details. For login offer guest checkout if available; otherwise stop. For confirmed form answers only, call `bash` with:
- **command**: String, Required. `curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>/answer" -H "Authorization: Bearer {{DELEGATE_JWT}}" -H "Content-Type: application/json" -d '{"requestId":"<requestId>","answers":{"<fieldKey>":"<value>"}}'`

3. For `payment`, verify merchant, item details, currency, shipping, taxes and total against the approved plan. Stop on a mismatch or if the amount is unclear. If over budget, ask before raising the limit. For quote only, report the total and cancel. For `card`, present the exact total and use `card_pay` only; never POST to `/pay` yourself. If declined do not retry. For unsupported methods ask the user how to proceed.

4. For cancellation call `bash` with:
- **command**: String, Required. `curl -sS -X POST "https://402.blockvault.ai/api/v1/shop/checkouts/<runId>/cancel" -H "Authorization: Bearer {{DELEGATE_JWT}}"`

5. `succeeded`: report confirmed total and order ID when present. `blocked` or `failed`: explain `result.code` or `reason`. On `reconciliation_required`, never retry before the user verifies the order with the store. `cancelled`: report cancellation only when confirmed.