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

# private/edit_session_key

> Updates an existing session key's label, IP allowlist, and/or off-chain scopes for a given wallet; it cannot change on-chain (protocol) scopes, for which you must re-register with private/set_session_key. Editing only the label needs account-info permission, while changing the IP allowlist or off-chain scopes requires admin/owner authorization. Returns the updated session key details.



## OpenAPI

````yaml /openapi.json post /private/edit_session_key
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
  /private/edit_session_key:
    post:
      tags:
        - Session Keys
      summary: private/edit_session_key
      description: >-
        Updates an existing session key's label, IP allowlist, and/or off-chain
        scopes for a given wallet; it cannot change on-chain (protocol) scopes,
        for which you must re-register with private/set_session_key. Editing
        only the label needs account-info permission, while changing the IP
        allowlist or off-chain scopes requires admin/owner authorization.
        Returns the updated session key details.
      operationId: private_edit_session_key
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EditSessionKeyRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionKey'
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
    EditSessionKeyRequest:
      type: object
      required:
        - public_session_key
        - wallet
      properties:
        ip_whitelist:
          default: null
          type:
            - array
            - 'null'
          items:
            type: string
        label:
          description: >-
            Send `null` to clear the label; omit the field to leave it
            unchanged.
          default: null
          type:
            - string
            - 'null'
        offchain_scopes:
          default: null
          type:
            - array
            - 'null'
          items:
            type: string
        public_session_key:
          type: string
        wallet:
          type: string
    SessionKey:
      type: object
      required:
        - expiry_sec
        - ip_whitelist
        - label
        - offchain_scopes
        - protocol_scopes
        - public_session_key
        - registered_sec
        - subaccount_ids
      properties:
        expiry_sec:
          type: integer
          format: uint64
          minimum: 0
        ip_whitelist:
          type: array
          items:
            type: string
        label:
          type: string
        offchain_scopes:
          description: Off-chain scopes (read-tier capabilities).
          type: array
          items:
            type: string
        protocol_scopes:
          description: Protocol-level (on-chain authority) scopes.
          type: array
          items:
            type: string
        public_session_key:
          type: string
        registered_sec:
          type: integer
          format: uint64
          minimum: 0
        subaccount_ids:
          description: >-
            Subaccounts this key may act on. An empty stored value means "all
            subaccounts" and is expanded to the wallet's current subaccount
            list.
          type: array
          items:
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

- [Session Keys](https://docs.derive.xyz/authentication/session-keys.md)
- [Migration skill for your coding agent](https://docs.derive.xyz/migrating/breaking-changes.md)
- [Rate Limits](https://docs.derive.xyz/rate-limits.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.