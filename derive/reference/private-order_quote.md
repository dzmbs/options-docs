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

# private/order_quote

> Dry-run pricing helper that estimates the outcome of a prospective order without placing it, returning projected fill price and amount, fees, pre/post initial margin, realized PnL, resulting order status and (where relevant) liquidation price and max tradable amount. All monetary values are returned as decimal strings. The private variant requires account-level authentication.



## OpenAPI

````yaml /openapi.json post /private/order_quote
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
  /private/order_quote:
    post:
      tags:
        - Orderbook
      summary: private/order_quote
      description: >-
        Dry-run pricing helper that estimates the outcome of a prospective order
        without placing it, returning projected fill price and amount, fees,
        pre/post initial margin, realized PnL, resulting order status and (where
        relevant) liquidation price and max tradable amount. All monetary values
        are returned as decimal strings. The private variant requires
        account-level authentication.
      operationId: private_order_quote
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrderQuoteRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderQuoteResponse'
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
      security:
        - DeriveWallet: []
          DeriveTimestamp: []
          DeriveSignature: []
components:
  schemas:
    OrderQuoteRequest:
      description: Parameters for `public/order_quote` and `private/order_quote`.
      type: object
      required:
        - amount
        - direction
        - instrument_name
        - limit_price
        - max_fee
        - nonce
        - signature
        - signature_expiry_sec
        - signer
        - subaccount_id
      properties:
        amount:
          description: >-
            Order amount in units of the base, as a decimal string (e.g.
            `"1.5"`) or a JSON number.
          type: string
          format: decimal
        client:
          default: ''
          type: string
        direction:
          $ref: '#/components/schemas/Direction'
          description: Order direction
        extra_fee:
          description: >-
            Optional builder fee for the whole order, in USDC, as a decimal
            string or JSON number. Each fill pays its pro-rata share. Defaults
            to zero.
          default: null
          type:
            - string
            - 'null'
          format: decimal
        instrument_name:
          description: Instrument name
          type: string
        is_atomic_signing:
          default: false
          type: boolean
        label:
          default: ''
          type: string
        limit_price:
          description: Limit price in quote currency, as a decimal string or a JSON number.
          type: string
          format: decimal
        max_fee:
          description: >-
            Max fee per unit of volume in quote currency, as a decimal string or
            a JSON number.
          type: string
          format: decimal
        mmp:
          default: false
          type: boolean
        nonce:
          description: Nonce.
          type: string
        order_type:
          $ref: '#/components/schemas/OrderType'
          default: limit
        reduce_only:
          default: false
          type: boolean
        referral_code:
          default: ''
          type: string
        reject_post_only:
          default: true
          type: boolean
        reject_timestamp:
          default: 9223372036854776000
          type: integer
          format: int64
        signature:
          description: Ethereum signature of the order.
          type: string
        signature_expiry_sec:
          description: Signature expiry (unix seconds).
          type: integer
          format: int64
        signer:
          description: Owner wallet or session key that signed the order.
          type: string
        subaccount_id:
          description: Subaccount ID
          type: integer
          format: int64
        time_in_force:
          $ref: '#/components/schemas/TimeInForce'
          default: gtc
        trigger_price:
          description: >-
            Trigger price as a decimal string or JSON number; omit for
            non-trigger orders.
          default: null
          type:
            - string
            - 'null'
          format: decimal
        trigger_price_type:
          anyOf:
            - $ref: '#/components/schemas/TriggerPriceType'
            - type: 'null'
        trigger_type:
          anyOf:
            - $ref: '#/components/schemas/TriggerType'
            - type: 'null'
    OrderQuoteResponse:
      description: >-
        Estimated fill price, fees, and resulting margin for a proposed order —
        a non-binding dry-run. All price, fee, and margin fields are decimal
        strings.
      type: object
      required:
        - estimated_fee
        - estimated_fill_amount
        - estimated_fill_price
        - estimated_order_status
        - estimated_realized_pnl
        - estimated_realized_pnl_excl_fees
        - is_valid
        - post_initial_margin
        - pre_initial_margin
        - suggested_max_fee
      properties:
        estimated_fee:
          type: string
        estimated_fill_amount:
          type: string
        estimated_fill_price:
          type: string
        estimated_order_status:
          $ref: '#/components/schemas/OrderStatus'
        estimated_realized_pnl:
          type: string
        estimated_realized_pnl_excl_fees:
          type: string
        invalid_reason:
          type:
            - string
            - 'null'
        is_valid:
          type: boolean
        max_amount:
          type:
            - string
            - 'null'
        post_initial_margin:
          type: string
        post_liquidation_price:
          type:
            - string
            - 'null'
        pre_initial_margin:
          type: string
        suggested_max_fee:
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
    Direction:
      type: string
      enum:
        - buy
        - sell
    OrderType:
      type: string
      enum:
        - limit
        - market
    TimeInForce:
      type: string
      enum:
        - gtc
        - post_only
        - fok
        - ioc
    TriggerPriceType:
      type: string
      enum:
        - mark
        - index
    TriggerType:
      type: string
      enum:
        - stoploss
        - takeprofit
    OrderStatus:
      type: string
      enum:
        - open
        - filled
        - rejected
        - cancelled
        - expired
        - untriggered
        - algo_active
  securitySchemes:
    DeriveWallet:
      type: apiKey
      in: header
      name: X-DeriveWallet
      description: The wallet the request acts for.
    DeriveTimestamp:
      type: apiKey
      in: header
      name: X-DeriveTimestamp
      description: The current time in milliseconds, as a decimal string.
    DeriveSignature:
      type: apiKey
      in: header
      name: X-DeriveSignature
      description: >-
        EIP-191 signature of the timestamp, by the wallet or one of its session
        keys.

````

## Related topics

- [public/order_quote](https://docs.derive.xyz/api-reference/orderbook/publicorder_quote.md)
- [Orderbook Trading](https://docs.derive.xyz/trading/order-types.md)
- [Instrument Names](https://docs.derive.xyz/trading/instrument-names.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.