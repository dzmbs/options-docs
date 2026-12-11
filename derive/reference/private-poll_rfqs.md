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

# private/poll_rfqs

> Maker-side call that lists the RFQs a subaccount is eligible to quote, i.e. RFQs that are open to all makers or that name the maker's wallet as a counterparty. Supports filtering by rfq_id, status, an originating RFQ subaccount, and a timestamp window, with pagination. Returns public RFQ views without taker-private signing material.



## OpenAPI

````yaml /openapi.json post /private/poll_rfqs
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
  /private/poll_rfqs:
    post:
      tags:
        - RFQ
      summary: private/poll_rfqs
      description: >-
        Maker-side call that lists the RFQs a subaccount is eligible to quote,
        i.e. RFQs that are open to all makers or that name the maker's wallet as
        a counterparty. Supports filtering by rfq_id, status, an originating RFQ
        subaccount, and a timestamp window, with pagination. Returns public RFQ
        views without taker-private signing material.
      operationId: private_poll_rfqs
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PollRfqsRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RFQPollResponse'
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
    PollRfqsRequest:
      type: object
      required:
        - subaccount_id
      properties:
        from_timestamp:
          default: 0
          type: integer
          format: int64
        page:
          default: 1
          type: integer
          format: uint64
          minimum: 0
        page_size:
          default: 20
          type: integer
          format: uint64
          minimum: 0
        rfq_id:
          default: null
          type:
            - string
            - 'null'
        rfq_subaccount_id:
          default: null
          type:
            - integer
            - 'null'
          format: int64
        status:
          default: null
          type:
            - string
            - 'null'
        subaccount_id:
          type: integer
          format: int64
        to_timestamp:
          default: 9223372036854776000
          type: integer
          format: int64
    RFQPollResponse:
      type: object
      required:
        - pagination
        - rfqs
      properties:
        pagination:
          $ref: '#/components/schemas/Pagination'
        rfqs:
          type: array
          items:
            $ref: '#/components/schemas/PublicRfq'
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
    Pagination:
      description: Response envelope for paginated RPCs.
      type: object
      required:
        - count
        - num_pages
      properties:
        count:
          type: integer
          format: uint64
          minimum: 0
        num_pages:
          type: integer
          format: uint64
          minimum: 0
    PublicRfq:
      type: object
      required:
        - cancel_reason
        - creation_timestamp
        - fill_rate
        - filled_pct
        - last_update_timestamp
        - legs
        - partial_fill_step
        - recent_fill_rate
        - rfq_id
        - status
        - subaccount_id
        - total_cost
        - valid_until
        - wallet
      properties:
        cancel_reason:
          $ref: '#/components/schemas/RFQCancelReason'
        creation_timestamp:
          type: integer
          format: int64
        fill_rate:
          description: >-
            Lifetime taker fill rate as a decimal string; null until the wallet
            has enough lifetime RFQs for the rate to be meaningful.
          type:
            - string
            - 'null'
          format: decimal
        filled_direction:
          anyOf:
            - $ref: '#/components/schemas/Direction'
            - type: 'null'
        filled_pct:
          description: >-
            Non-negative decimal string of the human value (e.g. `"1.5"`), up to
            12 fractional digits; a string or JSON number is accepted
          type: string
          format: decimal
        last_update_timestamp:
          type: integer
          format: int64
        legs:
          type: array
          items:
            $ref: '#/components/schemas/LegUnpricedParams'
        partial_fill_step:
          description: >-
            Non-negative decimal string of the human value (e.g. `"1.5"`), up to
            12 fractional digits; a string or JSON number is accepted
          type: string
          format: decimal
        recent_fill_rate:
          description: >-
            Decayed-recent taker fill rate as a decimal string; null until
            enough recent RFQ activity has accumulated for the rate to be
            meaningful.
          type:
            - string
            - 'null'
          format: decimal
        rfq_id:
          description: UUID v4 string
          type: string
          format: uuid
        status:
          $ref: '#/components/schemas/RFQStatus'
        subaccount_id:
          type: integer
          format: int64
        total_cost:
          description: >-
            Optional decimal string of the human value (e.g. `"1.5"`), up to 12
            fractional digits, or null; a string or JSON number is accepted
          type:
            - string
            - 'null'
          format: decimal
        valid_until:
          type: integer
          format: int64
        wallet:
          $ref: '#/components/schemas/Address'
    RFQCancelReason:
      type: string
      enum:
        - ''
        - user_request
        - insufficient_margin
        - signed_max_fee_too_low
        - mmp_trigger
        - cancel_on_disconnect
        - session_key_deregistered
        - subaccount_withdrawn
        - rfq_no_longer_open
        - compliance
        - validation_failed
    Direction:
      type: string
      enum:
        - buy
        - sell
    LegUnpricedParams:
      type: object
      required:
        - amount
        - direction
        - instrument_name
      properties:
        amount:
          description: >-
            Non-negative decimal string of the human value (e.g. `"1.5"`), up to
            12 fractional digits; a string or JSON number is accepted
          type: string
          format: decimal
        direction:
          $ref: '#/components/schemas/Direction'
        instrument_name:
          type: string
    RFQStatus:
      type: string
      enum:
        - open
        - filled
        - cancelled
        - expired
    Address:
      description: 20-byte Ethereum address as a 0x-prefixed lowercase hex string.
      type: string
      maxLength: 42
      minLength: 42
      pattern: ^0x[0-9a-fA-F]{40}$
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

- [private/get_maker_rfq_history](https://docs.derive.xyz/api-reference/rfq/privateget_maker_rfq_history.md)
- [RFQ Trading](https://docs.derive.xyz/trading/rfq.md)
- [Changelog](https://docs.derive.xyz/changelog.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.