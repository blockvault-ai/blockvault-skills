# Buy Tokenized Stock — RWA API (opendata)

Base URL: `https://402.blockvault.ai/api/v1/rwa`

## Contents
- List tickers (browse by category)
- Resolve a ticker
- Market status
- Current price

## List tickers

```bash
curl -s "https://402.blockvault.ai/api/v1/rwa/tickers"
```

Returns `{items: [{ticker, symbol, chainId, contractAddress, multiplier, assetType, category, chains}], total}`. One entry per underlying stock (deduplicated across chains, BSC Ondo preferred). `category` is `stock` | `etf` | `other`; `chains` lists every chain the ticker is listed on.

Filters (all optional, combinable):
- `?search=<TERM>` — case-insensitive substring on `ticker`/`symbol`.
- `?category=etf` — filter by category (`stock`, `etf`, `other`).
- `?chain_id=56` — only tickers listed on that chain.
- `?page=1&page_size=50` — pagination (default 50, max 200).

Use this to browse the catalog or answer "what stocks/ETFs can I buy".

## Resolve a ticker

```bash
curl -s "https://402.blockvault.ai/api/v1/rwa/stocks?ticker=<TICKER>"
```

Returns `{items: [{ticker, symbol, chain_id, contract_address, multiplier, asset_type, category, name}], total}`. `chain_id` is a string ("56" = BSC, "1" = Ethereum). `name` is usually null.

Pick the Ondo token: prefer `chain_id == "56"` (BSC) and `symbol` ending in `on` (e.g. `AAPLon`). Record `symbol`, `chain_id`, `contract_address`.

## Company name → ticker

The catalog has tickers and symbols only, no company names: `search=apple` returns nothing. When the user names a company, use its US ticker from your knowledge (Apple → `AAPL`, Tesla → `TSLA`, Nvidia → `NVDA`, Microsoft → `MSFT`, Alphabet/Google → `GOOGL`, Amazon → `AMZN`, Meta → `META`) and resolve it with `?ticker=`. Only when you do not know the ticker, ask the user.

## Search stocks

To browse by partial ticker or symbol:

```bash
curl -s "https://402.blockvault.ai/api/v1/rwa/stocks?search=<TERM>"
```

`search` is a case-insensitive substring match on `ticker` or `symbol` only (e.g. `search=AAP` matches `AAPL`/`AAPLon`). Combine with `chain_id` to narrow to BSC: `?search=<TERM>&chain_id=56`. Paginate with `page`/`page_size`.

## Market status

```bash
curl -s "https://402.blockvault.ai/api/v1/rwa/stocks/<TICKER>/market-status"
```

Returns `{ticker, open_state, market_status, reason_code, reason_msg, next_open_time, next_close_time}` (times in ms). `open_state: false` / `market_status: "closed"` means the US market is closed (weekend/holiday) — the reference price is stale and the DEX price may carry a premium. `market_status: "overnight"` or `"pre-market"`/`"after-hours"` with `open_state: true` is extended-hours trading: buying works, prices can move more.

## Current price

```bash
curl -s "https://402.blockvault.ai/api/v1/rwa/stocks/<TICKER>/price"
```

Returns the token and its prices (`token_price`, `reference_price`, `stock_price`, 24h change, holders, market cap).

- `token_price` = token price (USD).
- `reference_price` = per-share price (already computed).
- `stock_price` = underlying stock price (may be absent when the market is closed).

## Buy quote (shares ↔ USD)

```bash
curl -s "https://402.blockvault.ai/api/v1/rwa/stocks/<TICKER>/quote?usd=<AMOUNT>"
# or
curl -s "https://402.blockvault.ai/api/v1/rwa/stocks/<TICKER>/quote?shares=<N>"
```

Returns `{ticker, symbol, chain_id, contract_address, multiplier, token_price, reference_price, requested_usd|requested_shares, tokens, total_usd, total_shares}`. The server does the multiplier math — use `total_usd` as the blockswap `amount` (USDC) and `contract_address` as `token_out`. The premium is `token_price / reference_price - 1`.
