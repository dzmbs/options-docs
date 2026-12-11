---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.derive.xyz/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.derive.xyz/llms.txt
> Use this file to discover all available pages before exploring further.

# public/get_tickers

> Returns a map of instrument name to latest ticker snapshot for an `instrument_type`. Options require both `currency` and an 8-digit `expiry_date` (YYYYMMDD); perps and spot accept an optional `currency` (omit to fetch all currencies) and reject `expiry_date`. Public endpoint.



## OpenAPI

````yaml /openapi.json post /public/get_tickers
openapi: 3.1.0
info:
  title: Derive v3 API
  version: 0.2.0
  description: JSON-RPC 2.0 methods, served over WebSocket and HTTP POST.
servers:
  - url: https://api.derive.xyz/v3
    description: Production (HTTP POST base)
  - url: https://testnet.api.derive.xyz/v3
    description: Testnet (HTTP POST base)
security: []
tags:
  - name: Subaccounts
    description: >-
      List, inspect, and label subaccounts, portfolios, positions, and
      collateral.
  - name: Session Keys
    description: Register, edit, and list delegated signing keys.
  - name: Account
    description: Wallet-level account information and settings.
  - name: Orderbook
    description: Place, replace, cancel, and query orders, trigger orders, and algos.
  - name: RFQ
    description: 'Request-for-quote: send RFQs, quote, and execute block trades.'
  - name: Liquidations
    description: >-
      Open a Dutch auction against a breaching subaccount, quote the auctions
      running right now, bid on them, and review past ones.
  - name: Vault Shareholders
    description: >-
      Deposit into and withdraw from vaults, and track shares, requests, and
      performance.
  - name: Vault Curators
    description: >-
      Create and operate curated vaults: settle deposit and withdrawal requests,
      and manage vault metadata.
  - name: History
    description: >-
      Per-account historical records: orders, trades, transfers, and
      settlements.
  - name: Market Maker Protection
    description: Configure, read, and reset market-maker protection.
  - name: Transfers & Withdrawals
    description: Move collateral between subaccounts, to other wallets, and on-chain.
  - name: Onchain Actions
    description: >-
      L1 onchain actions submitted via OnchainActionManager: register deposit
      addresses, list pending deposits, and inspect onchain action history.
  - name: System
    description: Rate limits, transaction lookups, and live incidents.
  - name: Market Data
    description: Instruments, currencies, tickers, and market-wide feeds.
  - name: Maker Scoring
    description: Maker programs, score breakdowns, and detailed scoring snapshots.
  - name: Referrals
    description: Referral codes and program performance.
  - name: Other
    description: Uncategorized.
paths:
  /public/get_tickers:
    post:
      tags:
        - Market Data
      summary: public/get_tickers
      description: >-
        Returns a map of instrument name to latest ticker snapshot for an
        `instrument_type`. Options require both `currency` and an 8-digit
        `expiry_date` (YYYYMMDD); perps and spot accept an optional `currency`
        (omit to fetch all currencies) and reject `expiry_date`. Public
        endpoint.
      operationId: public_get_tickers
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetTickersRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetTickersResponse'
        default:
          description: JSON-RPC error (see Error Codes)
          content:
            application/json:
              schema:
                type: object
                required:
                  - error
                properties:
                  error:
                    $ref: '#/components/schemas/RPCError'
components:
  schemas:
    GetTickersRequest:
      description: >-
        Parameters for `public/get_tickers`. `expiry_date` accepts either a JSON
        number or a string-encoded 8-digit date (e.g. `20260511`).
      type: object
      required:
        - instrument_type
      properties:
        currency:
          default: null
          type:
            - string
            - 'null'
        expiry_date:
          default: null
          type:
            - integer
            - 'null'
          format: int64
        instrument_type:
          $ref: '#/components/schemas/AssetType'
    GetTickersResponse:
      description: >-
        A map of instrument name to ticker: `{"tickers": {<instrument_name>:
        <ticker_data>}}`. Each ticker value matches the payload of a
        `ticker_slim.{instrument_name}.{interval}` subscription update.
      type: object
      required:
        - tickers
      properties:
        tickers:
          type: object
          additionalProperties:
            $ref: '#/components/schemas/TickerSlimSnapshot'
    RPCError:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: integer
          format: int64
        data:
          type:
            - string
            - 'null'
        message:
          type: string
    AssetType:
      description: 'Asset type of the instrument: `"option"`, `"perp"`, or `"erc20"`.'
      type: string
      enum:
        - option
        - perp
        - erc20
    TickerSlimSnapshot:
      type: object
      required:
        - A
        - B
        - I
        - M
        - a
        - b
        - maxp
        - minp
        - stats
        - t
      properties:
        A:
          description: Amount of contracts / tokens available at the best ask price.
          type: string
        B:
          description: Amount of contracts / tokens available at the best bid price.
          type: string
        I:
          description: Index price.
          type: string
        M:
          description: Mark price.
          type: string
        a:
          description: Best ask price.
          type: string
        b:
          description: Best bid price.
          type: string
        f:
          description: Current hourly funding rate (perpetuals only; `null` otherwise).
          type:
            - string
            - 'null'
        maxp:
          description: >-
            Maximum price at which an aggressive buyer can be matched. Any
            portion of a market order that would execute above this price is
            cancelled. A limit buy order with limit price above this value is
            treated as post only (i.e. it is rejected if it would cross any
            existing resting order).
          type: string
        minp:
          description: >-
            Minimum price at which an aggressive seller can be matched. Any
            portion of a market order that would execute below this price is
            cancelled. A limit sell order with limit price below this value is
            treated as post only (i.e. it is rejected if it would cross any
            existing resting order).
          type: string
        option_pricing:
          description: Option greeks and implied vols (options only; `null` otherwise).
          anyOf:
            - $ref: '#/components/schemas/OptionPricing'
            - type: 'null'
        stats:
          $ref: '#/components/schemas/DailyTradingStatistics'
          description: Trailing 24-hour trading statistics.
        t:
          description: Snapshot creation timestamp, in milliseconds since the Unix epoch.
          type: integer
          format: int64
    OptionPricing:
      type: object
      required:
        - ai
        - bi
        - d
        - df
        - f
        - g
        - i
        - m
        - r
        - t
        - v
      properties:
        ai:
          description: Implied volatility of the current best ask.
          type: string
        bi:
          description: Implied volatility of the current best bid.
          type: string
        d:
          description: Delta of the option.
          type: string
        df:
          description: Discount factor used to calculate the option premium.
          type: string
        f:
          description: Forward price used to calculate the option premium.
          type: string
        g:
          description: Gamma of the option.
          type: string
        i:
          description: Implied volatility of the option.
          type: string
        m:
          description: Mark price of the option.
          type: string
        r:
          description: Rho of the option.
          type: string
        t:
          description: Theta of the option.
          type: string
        v:
          description: Vega of the option.
          type: string
    DailyTradingStatistics:
      type: object
      required:
        - c
        - h
        - l
        - 'n'
        - oi
        - p
        - pr
        - v
      properties:
        c:
          description: Number of contracts traded during last 24 hours
          type: string
          format: decimal
        h:
          description: Highest trade price during last 24h
          type: string
          format: decimal
        l:
          description: Lowest trade price during last 24h
          type: string
          format: decimal
        'n':
          description: Number of trades during last 24h
          type: integer
          format: uint64
          minimum: 0
        oi:
          description: Current total open interest
          type: string
          format: decimal
        p:
          description: >-
            Options: 24hr percent change in premium; Perps: 24hr percent change
            in mark price
          type: string
          format: decimal
        pr:
          description: Premium volume traded during last 24 hours
          type: string
          format: decimal
        v:
          description: Notional volume traded during last 24 hours
          type: string
          format: decimal

````

## Related topics

- [public/get_ticker](https://docs.derive.xyz/api-reference/market-data/publicget_ticker.md)
- [Migration skill for your coding agent](https://docs.derive.xyz/migrating/breaking-changes.md)
- [Subscriptions](https://docs.derive.xyz/subscriptions.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.