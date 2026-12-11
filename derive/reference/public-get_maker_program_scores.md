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

# public/get_maker_program_scores

> Returns the wallet-level score breakdown for one maker-program epoch, including square-rooted coverage and quality components, traded-volume multiplier, holder boost, volume, and epoch totals.



## OpenAPI

````yaml /openapi.json post /public/get_maker_program_scores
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
  /public/get_maker_program_scores:
    post:
      tags:
        - Maker Scoring
      summary: public/get_maker_program_scores
      description: >-
        Returns the wallet-level score breakdown for one maker-program epoch,
        including square-rooted coverage and quality components, traded-volume
        multiplier, holder boost, volume, and epoch totals.
      operationId: public_get_maker_program_scores
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetMakerProgramScoresParams'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetMakerProgramScoresResponse'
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
    GetMakerProgramScoresParams:
      type: object
      required:
        - epoch_start_timestamp
        - program_name
      properties:
        epoch_start_timestamp:
          type: integer
          format: int64
        program_name:
          type: string
    GetMakerProgramScoresResponse:
      type: object
      required:
        - program
        - scores
        - total_score
        - total_volume
      properties:
        program:
          $ref: '#/components/schemas/ProgramResponse'
        scores:
          type: array
          items:
            $ref: '#/components/schemas/ScoreBreakdown'
        total_score:
          type: string
        total_volume:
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
    ProgramResponse:
      type: object
      required:
        - asset_types
        - currencies
        - end_timestamp
        - min_notional
        - name
        - rewards
        - start_timestamp
      properties:
        asset_types:
          type: array
          items:
            type: string
        currencies:
          type: array
          items:
            type: string
        end_timestamp:
          type: integer
          format: int64
        min_notional:
          type: string
        name:
          type: string
        rewards:
          type: object
          additionalProperties:
            type: string
        start_timestamp:
          type: integer
          format: int64
    ScoreBreakdown:
      type: object
      required:
        - coverage_score
        - holder_boost
        - quality_score
        - total_score
        - volume
        - volume_multiplier
        - wallet
      properties:
        coverage_score:
          type: string
        holder_boost:
          type: string
        quality_score:
          type: string
        total_score:
          type: string
        volume:
          type: string
        volume_multiplier:
          type: string
        wallet:
          type: string

````

## Related topics

- [public/get_maker_programs](https://docs.derive.xyz/api-reference/maker-scoring/publicget_maker_programs.md)
- [public/get_instrument](https://docs.derive.xyz/api-reference/market-data/publicget_instrument.md)
- [Rate Limits for Integrators and Market Makers](https://docs.derive.xyz/integrators/trading/rate-limits.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.