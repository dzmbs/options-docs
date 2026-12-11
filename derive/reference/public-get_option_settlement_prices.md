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

# public/get_option_settlement_prices

> Returns the settlement price for each settled option expiry of a `currency`, with the expiry date (YYYYMMDD), unix expiry timestamp, and price. Only already-settled expiries are returned. Unknown currencies return a not-found error. Public endpoint.



## OpenAPI

````yaml /openapi.json post /public/get_option_settlement_prices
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
  /public/get_option_settlement_prices:
    post:
      tags:
        - Market Data
      summary: public/get_option_settlement_prices
      description: >-
        Returns the settlement price for each settled option expiry of a
        `currency`, with the expiry date (YYYYMMDD), unix expiry timestamp, and
        price. Only already-settled expiries are returned. Unknown currencies
        return a not-found error. Public endpoint.
      operationId: public_get_option_settlement_prices
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetOptionSettlementPricesRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OptionSettlementPricesResult'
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
    GetOptionSettlementPricesRequest:
      description: Parameters for `public/get_option_settlement_prices`.
      type: object
      required:
        - currency
      properties:
        currency:
          type: string
    OptionSettlementPricesResult:
      type: object
      required:
        - expiries
      properties:
        expiries:
          type: array
          items:
            $ref: '#/components/schemas/ExpirySettlementPrice'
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
    ExpirySettlementPrice:
      description: One settled expiry and its settlement price.
      type: object
      required:
        - expiry_date
        - utc_expiry_sec
      properties:
        expiry_date:
          description: Expiry date in `YYYYMMDD` format.
          type: string
        price:
          description: Settlement price. Only settled expiries are returned, so never null.
          type:
            - string
            - 'null'
        utc_expiry_sec:
          description: UTC timestamp of expiry, unix seconds.
          type: integer
          format: uint64
          minimum: 0

````

## Related topics

- [private/get_option_settlement_history](https://docs.derive.xyz/api-reference/history/privateget_option_settlement_history.md)
- [public/get_all_instruments](https://docs.derive.xyz/api-reference/market-data/publicget_all_instruments.md)
- [public/get_ticker](https://docs.derive.xyz/api-reference/market-data/publicget_ticker.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.