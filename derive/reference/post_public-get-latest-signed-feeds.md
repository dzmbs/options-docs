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

# public/get_latest_signed_feeds

> Returns the most recent oracle-signed feed data — spot, forward, volatility (SVI), rate, perp, and perpetual funding-rate feeds — each with signer addresses and signatures for on-chain submission. Optional `currency` and `expiry` filters narrow the result (use `expiry` 0 for the non-expiry feeds: spot, perp and funding); both default to all. Public endpoint.



## OpenAPI

````yaml /openapi.json post /public/get_latest_signed_feeds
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
  /public/get_latest_signed_feeds:
    post:
      tags:
        - Market Data
      summary: public/get_latest_signed_feeds
      description: >-
        Returns the most recent oracle-signed feed data — spot, forward,
        volatility (SVI), rate, perp, and perpetual funding-rate feeds — each
        with signer addresses and signatures for on-chain submission. Optional
        `currency` and `expiry` filters narrow the result (use `expiry` 0 for
        the non-expiry feeds: spot, perp and funding); both default to all.
        Public endpoint.
      operationId: public_get_latest_signed_feeds
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetLatestSignedFeedsRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetLatestSignedFeedsResponse'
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
    GetLatestSignedFeedsRequest:
      type: object
      properties:
        currency:
          description: Currency filter, (defaults to all currencies)
          type:
            - string
            - 'null'
        expiry:
          description: >-
            Expiry filter for options and forward data (defaults to all
            expiries). Use `0` to get data only for spot and perpetuals.
          type:
            - integer
            - 'null'
          format: uint64
          minimum: 0
    GetLatestSignedFeedsResponse:
      type: object
      required:
        - funding_data
        - fwd_data
        - perp_data
        - rate_data
        - spot_data
        - vol_data
      properties:
        funding_data:
          description: currency -> latest funding-rate feed data
          type: object
          additionalProperties:
            $ref: '#/components/schemas/FundingFeedDataResponse'
        fwd_data:
          description: currency -> expiry -> latest forward feed data
          type: object
          additionalProperties:
            type: object
            additionalProperties:
              $ref: '#/components/schemas/ForwardFeedDataResponse'
        perp_data:
          description: currency -> feed type -> latest perp feed data
          type: object
          additionalProperties:
            type: object
            additionalProperties:
              $ref: '#/components/schemas/PerpFeedDataResponse'
        rate_data:
          description: currency -> expiry -> latest rate feed data
          type: object
          additionalProperties:
            type: object
            additionalProperties:
              $ref: '#/components/schemas/RateFeedDataResponse'
        spot_data:
          description: currency -> latest spot feed data
          type: object
          additionalProperties:
            $ref: '#/components/schemas/SpotFeedDataResponse'
        vol_data:
          description: currency -> expiry -> latest vol feed data
          type: object
          additionalProperties:
            type: object
            additionalProperties:
              $ref: '#/components/schemas/VolFeedDataResponse'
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
    FundingFeedDataResponse:
      type: object
      required:
        - confidence
        - currency
        - deadline
        - funding_rate
        - signatures
        - timestamp
      properties:
        confidence:
          type: string
        currency:
          type: string
        deadline:
          type: integer
          format: uint64
          minimum: 0
        funding_rate:
          description: Per-hour funding rate as a decimal string.
          type: string
        signatures:
          $ref: '#/components/schemas/OracleSignatureDataResponse'
        timestamp:
          type: integer
          format: uint64
          minimum: 0
    ForwardFeedDataResponse:
      type: object
      required:
        - confidence
        - currency
        - deadline
        - expiry
        - fwd_diff
        - signatures
        - spot_aggregate_latest
        - spot_aggregate_start
        - timestamp
      properties:
        confidence:
          type: string
        currency:
          type: string
        deadline:
          type: integer
          format: uint64
          minimum: 0
        expiry:
          type: integer
          format: uint64
          minimum: 0
        fwd_diff:
          type: string
        signatures:
          $ref: '#/components/schemas/OracleSignatureDataResponse'
        spot_aggregate_latest:
          type: string
        spot_aggregate_start:
          type: string
        timestamp:
          type: integer
          format: uint64
          minimum: 0
    PerpFeedDataResponse:
      type: object
      required:
        - confidence
        - currency
        - deadline
        - signatures
        - spot_diff_value
        - timestamp
        - type
      properties:
        confidence:
          type: string
        currency:
          type: string
        deadline:
          type: integer
          format: uint64
          minimum: 0
        signatures:
          $ref: '#/components/schemas/OracleSignatureDataResponse'
        spot_diff_value:
          type: string
        timestamp:
          type: integer
          format: uint64
          minimum: 0
        type:
          type: string
    RateFeedDataResponse:
      type: object
      required:
        - confidence
        - currency
        - deadline
        - expiry
        - rate
        - signatures
        - timestamp
      properties:
        confidence:
          type: string
        currency:
          type: string
        deadline:
          type: integer
          format: uint64
          minimum: 0
        expiry:
          type: integer
          format: uint64
          minimum: 0
        rate:
          type: string
        signatures:
          $ref: '#/components/schemas/OracleSignatureDataResponse'
        timestamp:
          type: integer
          format: uint64
          minimum: 0
    SpotFeedDataResponse:
      type: object
      required:
        - confidence
        - currency
        - deadline
        - price
        - signatures
        - timestamp
      properties:
        confidence:
          type: string
        currency:
          type: string
        deadline:
          type: integer
          format: uint64
          minimum: 0
        feed_source_type:
          type:
            - string
            - 'null'
        price:
          type: string
        signatures:
          $ref: '#/components/schemas/OracleSignatureDataResponse'
        timestamp:
          type: integer
          format: uint64
          minimum: 0
    VolFeedDataResponse:
      type: object
      required:
        - confidence
        - currency
        - deadline
        - expiry
        - signatures
        - timestamp
        - vol_data
      properties:
        confidence:
          type: string
        currency:
          type: string
        deadline:
          type: integer
          format: uint64
          minimum: 0
        expiry:
          type: integer
          format: uint64
          minimum: 0
        signatures:
          $ref: '#/components/schemas/OracleSignatureDataResponse'
        timestamp:
          type: integer
          format: uint64
          minimum: 0
        vol_data:
          $ref: '#/components/schemas/VolSVIParamDataResponse'
    OracleSignatureDataResponse:
      type: object
      required:
        - signatures
        - signers
      properties:
        signatures:
          type: array
          items:
            type: string
        signers:
          type: array
          items:
            $ref: '#/components/schemas/Address'
    VolSVIParamDataResponse:
      type: object
      required:
        - SVI_a
        - SVI_b
        - SVI_fwd
        - SVI_m
        - SVI_refTau
        - SVI_rho
        - SVI_sigma
      properties:
        SVI_a:
          type: string
        SVI_b:
          type: string
        SVI_fwd:
          type: string
        SVI_m:
          type: string
        SVI_refTau:
          type: string
        SVI_rho:
          type: string
        SVI_sigma:
          type: string
    Address:
      description: 20-byte Ethereum address as a 0x-prefixed lowercase hex string.
      type: string
      maxLength: 42
      minLength: 42
      pattern: ^0x[0-9a-fA-F]{40}$

````

## Related topics

- [public/get_vault](https://docs.derive.xyz/api-reference/vault-shareholders/publicget_vault.md)
- [public/get_time](https://docs.derive.xyz/api-reference/system/publicget_time.md)
- [public/get_vaults](https://docs.derive.xyz/api-reference/vault-shareholders/publicget_vaults.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.