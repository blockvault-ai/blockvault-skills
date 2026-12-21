---
name: buy-tokenized-stock
description: Buy tokenized US stocks (Ondo Finance) on-chain — resolve a ticker, check US market hours, and swap USDC for the tokenized stock via BlockSwap (Li.FI). Use when the user asks to buy, purchase, or invest in a tokenized stock (e.g. "buy $100 of Apple", "compra acciones de Tesla"). For research/analysis only use stock-market-analyst.
metadata:
  tool: bash
  category: rwa
  enabled: true
---

Today's date: {{DATE}}

# Buy Tokenized Stock

Buy tokenized US stocks (Ondo Finance) on BSC by swapping USDC for the stock token through BlockSwap (Li.FI). Resolves the ticker to its on-chain token, gates on US market hours, and executes the swap end to end.

## Instructions

- **Help the user choose.** When the user names a company, map it to the ticker yourself; ask only when two tickers fit equally (share classes). Explain the price, the premium over the reference price and the market hours in plain words.
- **Never re-ask what the user already said** (ticker, amount, shares, funding token). Take it from the conversation.
- **Use `bash` for API calls** (curl) — never invent responses.
- Detect the user's language and reply in that language.
- Render results as Markdown, never raw JSON.
- **Do lookups in the same turn**; end the turn only to ask a decision or report a result.
- **Never auto-execute** — always confirm the quote with the user before approving/executing (it moves real funds).


## Reference files

Discover the full reference for this skill in the `reference` folder. Load a file with `run_js` → `read_skill_reference`.

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"buy-tokenized-stock","file":"<name>"}`

To list all files, omit `file`.

Determine which reference to load by step:
- resolving the ticker, searching, checking market hours, or getting the buy quote → load `rwa-api`
- quoting, executing, or tracking the swap → load `endpoints`

## Workflow

### Step 1: Read the wallet

Call `run_js` with:
- **function**: "supported_blockchains"
- **data**: `{}`

Call `run_js` with:
- **function**: "get_assets"
- **data**: `{ "hasBalance": true }`

Stop if BSC (chainId 56) is not in `supported_blockchains`. Otherwise note:
- **Funding stablecoin** — USDC on BSC (or USDT/BUSD if the user holds those instead).
- **Native gas** — BNB on BSC (needed to pay the swap fee).
- **Wallet address** — the `address` field of an asset on BSC.
- **Funds elsewhere** — stablecoins or other assets on other chains, in case BSC needs funding.

### Step 2: Resolve the stock and quote it

Load `rwa-api` and, in this order, follow its sections "Company name → ticker" (when the user named a company), "Resolve a ticker" (map the ticker to `symbol`, `chain_id`, `contract_address`, `multiplier`), "Market status" and "Buy quote" (convert the user's USD amount OR number of shares into the exact USDC spend and token count; the server does the multiplier math).

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"buy-tokenized-stock","file":"rwa-api"}`

Use `total_usd` as the blockswap `amount` and `contract_address` as `token_out`.

### Step 3: Show the quote and the plan

Show one short summary and ask for one confirmation:

- Stock, token price, reference price and the premium between them, shares or tokens received, total USD spend.
- Market hours: if closed, say the reference price is stale and the DEX price may carry a premium.
- Funding: what the wallet already has on BSC. If the stablecoin or BNB on BSC is missing or short, propose funding it from the user's funds on another chain (bridge or swap to USDC and a little BNB on BSC) with the amounts, instead of stopping.

Continue only after an explicit "yes". Stop only when the user has no usable funds on any chain, and say how much they need.

### Step 4: Fund BSC (only if needed)

Load the `blockswap` skill and follow it to bring the missing stablecoin and BNB gas to BSC:

Call `load_skill` with:
- **skill_names**: `["blockswap"]`

Wait until the funding transfer is done before Step 5.

### Step 5: Quote (estimate)

Load `endpoints` and follow its "Estimate" section to quote the swap with `sign:false` (stablecoin → the stock token). Render the estimate as a card. If it matches the confirmed plan (amount within 1%), continue without asking again; otherwise show the difference and ask.

### Step 6: Approve (if needed)

If the quote's `approval_address` is non-null, call `run_js` with (the app asks the user to approve it):
- **function**: "approve_token"
- **data**: `{"token":"<from_token>","spender":"<approval_address>","blockchain":"bsc"}`

### Step 7: Execute

Load `endpoints` and follow its "Execute" section to re-quote with `sign:true`. The `transaction_request` is auto-signed and broadcast.

### Step 8: Track

Load `endpoints` and follow its "Track" section to poll `/status` until `DONE`. Report the final status and the tokens received. Never invent a tx hash or amount.

## Constraints

- **No state file.** Keep the resolved token, quote, and tx id in memory.
- **Never invent prices or amounts.** Ask if missing.
- **Payment requires explicit user intent** — confirm before `sign:true` (it moves real USDC).
- **Market closed** → warn, don't silently proceed.
- **No funds on BSC** → propose funding from another chain (Step 3); never end with only "deposit funds" when the wallet holds value elsewhere.
- 402 → credit top-up. 4xx with `detail` → read it, fix the request and tell the user what changed.
- This skill is ONLY for tokenized US stocks (Ondo Finance). Do NOT use it for crypto tokens like BTC, ETH, SOL.
