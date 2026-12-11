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

# private/get_mmp_config

> Returns the market maker protection (MMP) settings for a subaccount, optionally filtered to a single currency. Each entry reports the amount and delta limits (as decimal strings), the rolling interval and freeze duration (in milliseconds), and the current freeze state, including whether MMP is currently frozen and the timestamp at which it unfreezes.



## OpenAPI

````yaml /openapi.json post /private/get_mmp_config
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
  /private/get_mmp_config:
    post:
      tags:
        - Market Maker Protection
      summary: private/get_mmp_config
      description: >-
        Returns the market maker protection (MMP) settings for a subaccount,
        optionally filtered to a single currency. Each entry reports the amount
        and delta limits (as decimal strings), the rolling interval and freeze
        duration (in milliseconds), and the current freeze state, including
        whether MMP is currently frozen and the timestamp at which it unfreezes.
      operationId: private_get_mmp_config
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/MmpScopeRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/MmpConfigResult'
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
    MmpScopeRequest:
      type: object
      required:
        - subaccount_id
      properties:
        currency:
          default: null
          type:
            - string
            - 'null'
        subaccount_id:
          type: integer
          format: uint64
          minimum: 0
    MmpConfigResult:
      type: object
      required:
        - currency
        - is_frozen
        - mmp_amount_limit
        - mmp_delta_limit
        - mmp_frozen_time
        - mmp_interval
        - mmp_unfreeze_time
        - subaccount_id
      properties:
        currency:
          type: string
        is_frozen:
          type: boolean
        mmp_amount_limit:
          type: string
        mmp_delta_limit:
          type: string
        mmp_frozen_time:
          type: integer
          format: uint64
          minimum: 0
        mmp_interval:
          type: integer
          format: uint64
          minimum: 0
        mmp_unfreeze_time:
          type: integer
          format: int64
        subaccount_id:
          type: integer
          format: uint64
          minimum: 0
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

- [Market Maker Protection](https://docs.derive.xyz/trading/market-maker-protection.md)
- [private/set_mmp_config](https://docs.derive.xyz/api-reference/market-maker-protection/privateset_mmp_config.md)
- [private/get_vault_shares](https://docs.derive.xyz/api-reference/vault-shareholders/privateget_vault_shares.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.