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

# public/get_live_incidents

> Returns every incident the exchange operators have declared and not yet resolved, each with its label, message, severity (low, medium or high), whether it was raised manually or by an automated monitor, and when it was raised. Takes no parameters. A resolved incident disappears from this list.



## OpenAPI

````yaml /openapi.json post /public/get_live_incidents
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
  /public/get_live_incidents:
    post:
      tags:
        - System
      summary: public/get_live_incidents
      description: >-
        Returns every incident the exchange operators have declared and not yet
        resolved, each with its label, message, severity (low, medium or high),
        whether it was raised manually or by an automated monitor, and when it
        was raised. Takes no parameters. A resolved incident disappears from
        this list.
      operationId: public_get_live_incidents
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetLiveIncidentsParams'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GetLiveIncidentsResponse'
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
    GetLiveIncidentsParams:
      type: object
    GetLiveIncidentsResponse:
      type: object
      required:
        - incidents
      properties:
        incidents:
          description: List of ongoing incidents
          type: array
          items:
            $ref: '#/components/schemas/IncidentResponse'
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
    IncidentResponse:
      type: object
      required:
        - creation_timestamp_sec
        - label
        - message
        - monitor_type
        - severity
      properties:
        creation_timestamp_sec:
          description: Timestamp of incident in UTC sec
          type: integer
          format: int64
        label:
          description: Incident label
          type: string
        message:
          description: Incident message
          type: string
        monitor_type:
          $ref: '#/components/schemas/MonitorType'
          description: Incident trigger type
        severity:
          $ref: '#/components/schemas/Severity'
          description: Incident severity
    MonitorType:
      type: string
      enum:
        - manual
        - auto
    Severity:
      type: string
      enum:
        - low
        - medium
        - high

````

## Related topics

- [public/get_live_auctions](https://docs.derive.xyz/api-reference/liquidations/publicget_live_auctions.md)
- [public/get_all_live_instruments](https://docs.derive.xyz/api-reference/market-data/publicget_all_live_instruments.md)
- [public/get_vault](https://docs.derive.xyz/api-reference/vault-shareholders/publicget_vault.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.