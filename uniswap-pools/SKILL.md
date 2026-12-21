---
name: uniswap-pools
description: Discovers and ranks the best Uniswap liquidity pools, then opens and manages V2/V3/V4 LP positions. Use when the user wants to provide/add liquidity, earn yield from LP, open/manage a position, claim fees, or invest in pools. Finds top pools autonomously (no token/chain needed from the user) and funds both sides of the pair before minting.
metadata:
  category: defi
  enabled: true
---

# Uniswap Liquidity Pools

Discover and rank pools, then open and manage V2/V3/V4 LP positions non-custodial through BlockVault.

## Instructions

- **Help the user choose.** Compare pools by APY, impermanent-loss risk, fee tier and chain cost, and give a clear recommendation for their amount — don't just dump a list.
- Detect the user's language and reply in that language.
- **Never re-ask what the user already said** (amount, chain, pair, protocol). Take it from the conversation.
- **Answer the user's questions first**, then continue the workflow.
- **Do lookups in the same turn.** Resolve addresses, decimals, balances and quotes yourself; end the turn only to ask the user a decision or to report a result, never to announce the next lookup.
- **Never auto-execute.** Every approval, swap, mint, withdraw and claim moves real funds: confirm it with the user first.
- Show numbers rounded for people: APY and percentages with 2 decimals, USD with 2 decimals, token amounts with up to 6 significant digits.


## Reference files

Discover the full reference for this skill in the `reference` folder. Each file is a self-contained reference for a specific topic. Load it with `run_js` → `read_skill_reference` (see below).

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"uniswap-pools","file":"<name>"}`

To list all available files, omit `file`:

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"uniswap-pools"}`


Determine which reference files to load based on the workflow step:
- is related to discovering pools → load `endpoints` + `fields`
- is related to opening a position → load `endpoints` + `fields` + the protocol-specific file (`v2` / `v3` / `v4`)
- is related to managing positions → load `endpoints` + `fields` + the protocol-specific file (`v2` / `v3` / `v4`)
- is related to claiming fees → load `endpoints` + `fields` + the protocol-specific file (`v3` / `v4`)

## Workflow

### Step 1: Read the wallet

Call `run_js` with:
- **function**: "supported_blockchains"
- **data**: `{}`

Note the usable chains (only these can hold a position).

Call `run_js` with:
- **function**: "get_assets"
- **data**: `{"hasBalance": true}`

The `symbol`, `blockchain`, and `balance` of each asset with a non-zero balance is used to fund the LP position. Stop if the user has no assets on any supported chain.

Checklist:
- **Wallet address** — the `address` field of an asset on the target chain.
- **Native gas** — the `symbol` of the native token on each chain and its `balance`. 

Stop if the user has no native gas on any supported chain.

**Pick the chain** (unless the user named one). Add up the USD value the user holds on each supported chain, then:

1. Keep the chains that hold at least the investment amount plus some native gas.
2. Among them, prefer an L2 (Base, Arbitrum, Optimism, Polygon, Unichain) over Ethereum mainnet for amounts under about 500 USD: opening a position costs several transactions (approvals, swaps, mint).
3. If no chain holds enough, pick a cheap L2 and plan to bridge the funds from the chain that holds the most (Step 3).

Say which chain you picked and why in one sentence, with the balance it holds.

### Step 2: Discover pools

Call the endpoint with `chainId` = the chain picked in Step 1 and `limit` = 50. 
The API returns a ranked list of pools with

```bash
curl -sS "https://402.blockvault.ai/api/v1/uniswap/pools/recommend?chainId=<CHAIN_ID>&limit=<N>" -o pools.json
```

Emit this exact artifact fence: 

````markdown
  ```artifact
  {"artifact":"<artifact_path>","template":"uniswap-pools:pool-list"}
  ```
````
Do not re-list the pools in Markdown — the card deck is the list. Then recommend one pool for the user's amount and risk in one or two sentences: name, score, APY, risk, and the trade-off (a high APY on a volatile pair carries impermanent-loss risk; a stable pair earns less but holds its value). Ask the user which pool they want (by number) and wait for the answer.

### Step 3: Plan and confirm

From the chosen pool, the wallet and the amount, build the plan and show it in one short message:

- Pool, chain, protocol and amount in USD.
- What the wallet already holds on that chain, and the swaps needed to fund the missing side and gas. If it holds less than the amount, say so and include the bridge from the chain that has the funds (source chain, token, amount).
- Rough cost: the number of transactions and the estimated gas in USD. When gas is more than 10% of the amount, say so plainly and suggest a larger amount or a pair the wallet already holds.

If the user has not chosen the protocol, ask for it in this message, with the trade-off (V3/V4 = concentrated, higher APY, out-of-range risk; V2 = full-range, simpler, no range risk); never assume one. If the pool is V2-only, use V2 without asking. Ask for the missing amount here too. Continue only after an explicit "yes".

### Step 4: Fund both sides

**3a. Resolve the pool.** From the chosen pool object, note `token0Address`, `token1Address`, `token0Decimals`, `token1Decimals`, `poolReferenceIdentifier`, `fee`, and `protocol`.

**3b. Decide the amounts.** Ask the user how much they want to invest in USD. The `independentToken.amount` is in decimal units of that token (not USD) — for a stablecoin side, "X USD" = `"X"`. The API computes the other side's amount from the pool ratio; it does NOT auto-swap.

**3c. Fund what's missing.** Check which of the two tokens the wallet holds:

- **Both tokens present** → done, continue to Step 4.
- **One token missing** → swap half of the *investment amount* into the missing token with `blockswap`, then continue to Step 4.
- **Neither token present** → fund both sides with `blockswap`, then continue to Step 4.
- **Not enough native gas** → fund gas first with `blockswap`.

To fund or swap, load the `blockswap` skill first:

Call `load_skill` with:
- **skill_names**: `["blockswap"]`

Then follow its instructions to swap/bridge the missing side or top up native gas.

If a token is not yet registered in `get_assets`, register it first:

Call `run_js` with:
- **function**: "add_asset"
- **data**: `{"symbol":"<TOKEN_SYMBOL>","address":"<token0Address|token1Address>","decimals":<token0Decimals|token1Decimals>,"blockchain":"<chain>"}`

Do not proceed to Step 5 until both sides are funded and the wallet has enough gas.

### Step 5: Open the position

Load the reference for the confirmed protocol:

Call `run_js` with:
- **function**: "read_skill_reference"
- **data**: `{"skill":"uniswap-pools","file":"<v2|v3|v4>"}`

Follow its workflow. Report the result with the transaction hash and the position id from the tool output; never invent them.

## Manage positions
Based on  the protocol, follow the appropriate workflow.

### Withdraw / exit
Based on  the protocol, follow the appropriate workflow.

## Follow-up questions

When the user asks about the rendered pools ("which one is safest", "only stablecoins"), answer from the artifact with one `text_editor` query; do not call the API again unless they ask for another chain.

## Constraints

- **Never invent** pool data, prices, amounts, addresses or transaction hashes.
- **No state file.** Keep the chosen pool, plan and quotes in memory.
- **Every transaction requires explicit user intent** — confirm before approvals, swaps, mints, withdrawals and fee claims.
- 402 → credit top-up. 4xx with `detail` → read it, fix the request and tell the user what changed.