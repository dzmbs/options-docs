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

# public/margin_watch

> Calculates the mark-to-market value and initial/maintenance margin for a given subaccount, with per-position and per-collateral breakdowns, computed from live feed data at request time. Margins use the subaccount's manager's params. Set is_delayed_liquidation to get them under the subaccount's delayed-liquidation override instead; the request is rejected for a subaccount without one. has_delayed_liquidation reports whether the subaccount has one. A maintenance margin below zero means the subaccount is flagged for liquidation.



## OpenAPI

````yaml /openapi.json post /public/margin_watch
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
  /public/margin_watch:
    post:
      tags:
        - Liquidations
      summary: public/margin_watch
      description: >-
        Calculates the mark-to-market value and initial/maintenance margin for a
        given subaccount, with per-position and per-collateral breakdowns,
        computed from live feed data at request time. Margins use the
        subaccount's manager's params. Set is_delayed_liquidation to get them
        under the subaccount's delayed-liquidation override instead; the request
        is rejected for a subaccount without one. has_delayed_liquidation
        reports whether the subaccount has one. A maintenance margin below zero
        means the subaccount is flagged for liquidation.
      operationId: public_margin_watch
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/MarginWatchRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PublicMarginWatchResponse'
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
    MarginWatchRequest:
      type: object
      required:
        - subaccount_id
      properties:
        is_delayed_liquidation:
          description: >-
            `true` returns margins under the subaccount's delayed-liquidation
            override. Rejected for a subaccount without one.
          default: false
          type: boolean
        subaccount_id:
          type: integer
          format: uint64
          minimum: 0
      additionalProperties: false
    PublicMarginWatchResponse:
      description: >-
        Result of `public/margin_watch`: the margin state a liquidation watcher
        needs, under the subaccount's manager's params, or its
        delayed-liquidation override when the request asks for it.
      type: object
      required:
        - collaterals
        - currency
        - has_delayed_liquidation
        - initial_margin
        - is_delayed_liquidation
        - maintenance_margin
        - margin_type
        - positions
        - risk_universe_id
        - subaccount_id
        - subaccount_value
        - valuation_timestamp
      properties:
        collaterals:
          type: array
          items:
            $ref: '#/components/schemas/Collateral'
        currency:
          type: array
          items:
            type: string
        has_delayed_liquidation:
          description: '`true` when the subaccount has a delayed-liquidation override.'
          type: boolean
        initial_margin:
          type: string
        is_delayed_liquidation:
          description: '`true` when the margins above use the delayed-liquidation override.'
          type: boolean
        maintenance_margin:
          description: Below zero the subaccount is flagged for liquidation.
          type: string
        margin_type:
          type: string
        positions:
          type: array
          items:
            $ref: '#/components/schemas/Position'
        regular_margin_flagged_sec:
          description: >-
            Unix seconds at which a subaccount with a delayed-liquidation
            override was first seen below its manager's maintenance margin. Its
            grace period before liquidation counts from here. Null otherwise.
          type:
            - integer
            - 'null'
          format: uint64
          minimum: 0
        risk_universe_id:
          type: integer
          format: uint32
          minimum: 0
        subaccount_id:
          type: integer
          format: uint64
          minimum: 0
        subaccount_value:
          type: string
        valuation_timestamp:
          description: Unix seconds at which margin and MtM were computed.
          type: integer
          format: int64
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
    Collateral:
      type: object
      required:
        - amount
        - amount_step
        - asset_name
        - asset_type
        - average_price
        - average_price_excl_fees
        - creation_timestamp
        - cumulative_interest
        - currency
        - delta
        - delta_currency
        - initial_margin
        - maintenance_margin
        - mark_price
        - mark_value
        - open_orders_margin
        - pending_interest
        - realized_pnl
        - realized_pnl_excl_fees
        - total_fees
        - unrealized_pnl
        - unrealized_pnl_excl_fees
      properties:
        amount:
          type: string
        amount_step:
          type: string
        asset_name:
          type: string
        asset_type:
          type: string
        average_price:
          type: string
        average_price_excl_fees:
          type: string
        creation_timestamp:
          type: integer
          format: int64
        cumulative_interest:
          type: string
        currency:
          type: string
        delta:
          type: string
        delta_currency:
          type: string
        initial_margin:
          type: string
        maintenance_margin:
          type: string
        mark_price:
          type: string
        mark_value:
          type: string
        open_orders_margin:
          type: string
        pending_interest:
          type: string
        realized_pnl:
          type: string
        realized_pnl_excl_fees:
          type: string
        total_fees:
          type: string
        unrealized_pnl:
          type: string
        unrealized_pnl_excl_fees:
          type: string
    Position:
      type: object
      required:
        - amount
        - amount_step
        - average_price
        - average_price_excl_fees
        - creation_timestamp
        - cumulative_funding
        - delta
        - gamma
        - index_price
        - initial_margin
        - instrument_name
        - instrument_type
        - maintenance_margin
        - mark_price
        - mark_value
        - net_settlements
        - open_orders_margin
        - pending_funding
        - realized_pnl
        - realized_pnl_excl_fees
        - theta
        - total_fees
        - unrealized_pnl
        - unrealized_pnl_excl_fees
        - vega
      properties:
        amount:
          type: string
        amount_step:
          type: string
        average_price:
          type: string
        average_price_excl_fees:
          type: string
        creation_timestamp:
          type: integer
          format: int64
        cumulative_funding:
          type: string
        delta:
          type: string
        gamma:
          type: string
        index_price:
          type: string
        initial_margin:
          type: string
        instrument_name:
          type: string
        instrument_type:
          $ref: '#/components/schemas/AssetType'
        leverage:
          type:
            - string
            - 'null'
        liquidation_price:
          type:
            - string
            - 'null'
        maintenance_margin:
          type: string
        mark_price:
          type: string
        mark_value:
          type: string
        net_settlements:
          type: string
        open_orders_margin:
          description: >-
            Uses the same params as `initial_margin`: the manager's, even for a
            subaccount with a delayed-liquidation override, unless
            `public/margin_watch` asks for the override.
          type: string
        pending_funding:
          type: string
        realized_pnl:
          type: string
        realized_pnl_excl_fees:
          type: string
        theta:
          type: string
        total_fees:
          type: string
        unrealized_pnl:
          type: string
        unrealized_pnl_excl_fees:
          type: string
        vega:
          type: string
    AssetType:
      description: 'Asset type of the instrument: `"option"`, `"perp"`, or `"erc20"`.'
      type: string
      enum:
        - option
        - perp
        - erc20

````

## Related topics

- [Changelog](https://docs.derive.xyz/changelog.md)
- [Error Codes](https://docs.derive.xyz/error-codes.md)
- [private/get_positions](https://docs.derive.xyz/api-reference/subaccounts/privateget_positions.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.