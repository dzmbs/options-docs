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

# public/get_instrument

> Returns the full public definition of one instrument named by `instrument_name`: type, activation window and active status, tick size, min/max/step amounts, maker/taker/base fee rates, pro-rata matching parameters, base/quote currencies, and type-specific details (option, perp, or spot). Expired options remain queryable by `instrument_name`. Public endpoint.



## OpenAPI

````yaml /openapi.json post /public/get_instrument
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
  /public/get_instrument:
    post:
      tags:
        - Market Data
      summary: public/get_instrument
      description: >-
        Returns the full public definition of one instrument named by
        `instrument_name`: type, activation window and active status, tick size,
        min/max/step amounts, maker/taker/base fee rates, pro-rata matching
        parameters, base/quote currencies, and type-specific details (option,
        perp, or spot). Expired options remain queryable by `instrument_name`.
        Public endpoint.
      operationId: public_get_instrument
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetInstrumentRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Instrument'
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
    GetInstrumentRequest:
      type: object
      required:
        - instrument_name
      properties:
        instrument_name:
          type: string
    Instrument:
      type: object
      required:
        - amount_step
        - base_asset_address
        - base_asset_sub_id
        - base_currency
        - base_fee
        - fifo_min_allocation
        - instrument_name
        - instrument_type
        - is_active
        - maker_fee_rate
        - maximum_amount
        - minimum_amount
        - pro_rata_amount_step
        - pro_rata_fraction
        - quote_currency
        - risk_universe_id
        - scheduled_activation
        - scheduled_deactivation
        - taker_fee_rate
        - tick_size
      properties:
        amount_step:
          type: string
        base_asset_address:
          description: >-
            The traded asset's contract address — word 0 (`asset`) of the order
            action `data`. Use this (not `erc20_details`) when signing an order.
          type: string
        base_asset_sub_id:
          description: >-
            The traded asset's sub-id — word 1 (`subId`) of the order action
            `data`. Decimal string; `"0"` for perps and spot.
          type: string
        base_currency:
          type: string
        base_fee:
          type: string
        erc20_details:
          anyOf:
            - $ref: '#/components/schemas/SpotPublicDetails'
            - type: 'null'
        fifo_min_allocation:
          type: string
        instrument_name:
          type: string
        instrument_type:
          $ref: '#/components/schemas/AssetType'
        is_active:
          type: boolean
        maker_fee_rate:
          type: string
        mark_price_fee_rate_cap:
          type:
            - string
            - 'null'
        maximum_amount:
          type: string
        minimum_amount:
          type: string
        option_details:
          anyOf:
            - $ref: '#/components/schemas/OptionDetails'
            - type: 'null'
        perp_details:
          anyOf:
            - $ref: '#/components/schemas/PerpDetails'
            - type: 'null'
        pro_rata_amount_step:
          type: string
        pro_rata_fraction:
          type: string
        quote_currency:
          type: string
        risk_universe_id:
          description: Only subaccounts in this risk universe can trade the instrument.
          type: integer
          format: uint32
          minimum: 0
        scheduled_activation:
          type: integer
          format: int64
        scheduled_deactivation:
          type: integer
          format: int64
        taker_fee_rate:
          type: string
        tick_size:
          type: string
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
    SpotPublicDetails:
      type: object
      required:
        - borrow_index
        - decimals
        - supply_index
        - underlying_erc20_address
      properties:
        borrow_index:
          type: string
        decimals:
          type: integer
          format: uint8
          minimum: 0
        supply_index:
          type: string
        underlying_erc20_address:
          type: string
    AssetType:
      description: 'Asset type of the instrument: `"option"`, `"perp"`, or `"erc20"`.'
      type: string
      enum:
        - option
        - perp
        - erc20
    OptionDetails:
      type: object
      required:
        - expiry
        - index
        - option_type
        - strike
      properties:
        expiry:
          type: integer
          format: uint64
          minimum: 0
        index:
          type: string
        option_type:
          type: string
        settlement_price:
          type:
            - string
            - 'null'
        strike:
          type: string
    PerpDetails:
      type: object
      required:
        - aggregate_funding
        - funding_rate
        - index
        - max_rate_per_hour
        - min_rate_per_hour
      properties:
        aggregate_funding:
          type: string
        funding_rate:
          type: string
        index:
          type: string
        max_rate_per_hour:
          type: string
        min_rate_per_hour:
          type: string
        srm_perp_margin_requirements:
          description: >-
            Null when no SRM in the instrument's risk universe prices its
            currency.
          anyOf:
            - $ref: '#/components/schemas/SrmPerpMarginRequirements'
            - type: 'null'
    SrmPerpMarginRequirements:
      description: >-
        The SRM's perp margin rates for one `(currency, risk universe)`, and the
        leverage they imply.


        PMRM purposefully does not have a mirror struct as the leverage depends
        heavily on the composition of the portfolio.
      type: object
      required:
        - im_perp_req
        - max_leverage
        - mm_perp_req
      properties:
        im_perp_req:
          description: Initial margin rate, as a fraction of perp notional.
          type: string
        max_leverage:
          description: >-
            `1 / im_perp_req`, rounded to 2 decimals. A zero `im_perp_req`
            scales the perp market out. It reports `"0"` here, not unbounded
            leverage.
          type: string
        mm_perp_req:
          description: Maintenance margin rate, as a fraction of perp notional.
          type: string

````

## Related topics

- [public/get_all_instruments](https://docs.derive.xyz/api-reference/market-data/publicget_all_instruments.md)
- [Instrument Names](https://docs.derive.xyz/trading/instrument-names.md)
- [Changelog](https://docs.derive.xyz/changelog.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.