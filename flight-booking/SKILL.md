---
name: flight-booking
description: Search and book flights (airfare) via the BlockVault travel API (Nuitee/LiteAPI). Pay by card through a hosted payment page, or charge USDT on-chain (Arbitrum) through x402. Use when the user asks to find flights, book airfare, or plan a trip that includes flights — origin, destination, dates, budget, or a specific airline route. For hotel stays and room reservations use hotel-booking instead.
metadata:
  tool: bash
  category: travel
  enabled: true
  secrets:
    - key: DELEGATE_JWT
      description: BlockVault delegate API session token, issued via SIWE wallet sign-in.
      siwe:
        provider: delegate
        blockchain: ethereum
---

Today's date: {{DATE}}

# Flight Booking

Help the user find and choose the best flight, then book it end to end: search journeys (paginated), freeze a priced quote, and charge USDT on-chain (Arbitrum) via x402 to finalise the booking. Card payment is also available through a hosted payment page.

## Instructions

- **Help the user choose.** Compare options, explain tradeoffs (price, duration, stops, carrier, refundability), and give a clear recommendation — don't just dump a list.
- Detect the user's language and reply in that language.
- **Never auto-pick** — let the user choose, but always recommend the best fit for their stated needs.

## Reference files

Discover the full reference for this skill in the `reference` folder. Each file is a self-contained reference for a specific topic. Load it with `run_js` → `read_skill_reference` (see below).

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"flight-booking","file":"<name>"}`

To list all available files, omit `file`:

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"flight-booking"}`

Determine which reference files to load based on the workflow step:
- is related to searching flights, freezing a quote, or paying → load `booking`
- is related to collecting trip details or answering follow-ups → load `subagents`

## Workflow

### Step 1: Gather trip details (sub-agent)

Do not ask the user for trip details directly. Load the `subagents` reference and spawn the `flight_gather` sub-agent to collect them interactively — but **write the `objective` yourself, from the user's message**, so the sub-agent never re-asks for details the user already gave.

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"flight-booking","file":"subagents"}`

### Step 2: Search flights

Based on the user's origin, destination, dates, and budget, search flights. Load the `booking` reference and follow its instructions.

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"flight-booking","file":"booking"}`

Render the result emitting:
  ````markdown
    ```artifact
    {"artifact":"<artifact_path>","template":"flight-booking:flight-list","context":{"origin":"<ORIGIN>","destination":"<DEST>","outbound_date":"<YYYY-MM-DD>"}}
    ```
  ````

After rendering, **ask the user** which flight they want (by number). Do not re-list the flights in Markdown — the card deck is the list. Wait for their answer before quoting.

### Step 3: Book the chosen flight

Load the `booking` reference (if not already loaded) and follow the
matching section. The payment method the user chose is final for this
booking: never switch it on your own, also after collecting the details.

- **Card** → collect contact + passenger details (`flight_freeze`; reuse what
  is already in memory, `<user_context>`), confirm them with the user ("Confirm details before payment" in the `booking`
  reference), then `POST /travel/flights/book` → give the returned
  `payment_url` to the user as a clickable markdown link. The hosted page
  finalises the booking.
- **USDT** →
  1. Ask once for a promo code (skip if the user already declined).
  2. **Spawn the `flight_freeze` sub-agent** (`subagents` reference) to collect
     contact + passenger details. Never ask for them in the main conversation,
     and never call `/flights/quote` without them. Then confirm them with the
     user ("Confirm details before payment" in the `booking` reference) and
     quote only after an explicit "yes".
  3. Freeze the quote (`/flights/quote`), optionally add seats/bags
     (`/flights/quote/{quote_id}/services`), then confirm (`/flights/confirm`,
     charges on-chain via x402) only after an explicit "yes".

Use the `highlights` of the search response (cheapest / fastest / fewest stops)
to back your recommendation, and map preferences like "with checked bag",
"no Ryanair" or "fastest" to the filters and sorting in the `booking` reference.

## Follow-up questions (sub-agent reader)

When the user asks a follow-up about flights result do not re-read the whole artifact in the main conversation. Spawn the `flight_filter` sub-agent to answer from the artifact.
**USDT quotes require USD prices** — search with `currency: "USD"` when the user will pay in USDT.
- 401 → ask the user to re-authenticate. 402 on `/search` → credit top-up. 402 on `/confirm` → payment declined/incomplete. 409 on `/confirm` → the promo code ran out; quote again without it. 422 on `/quote` → read `detail` and fix the request
## Constraints

- **No state file during search/quote.** Keep `offerId`, quotes, and tokens in memory; only the confirmed booking is persisted server-side.
- **Never invent dates or prices.** Ask if missing.
- **Pagination**: always respect `has_more`/`total`; never assume the first page is complete.
- **Payment requires explicit user intent** — confirm before calling `/flights/confirm` (it charges real USDT) or opening the card payment page.
- 401 → ask the user to re-authenticate. 402 on `/search` → credit top-up. 402 on `/confirm` → payment declined/incomplete.
