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

# private/get_withdrawal_history

> Returns settled withdrawals for a single subaccount or an entire wallet (specify exactly one), optionally bounded by a start/end timestamp window. Each entry reports the withdrawn amount as a decimal, the fee routed to the security module (the net amount sent to the recipient is amount minus fee), and the resolved settlement batch and status.



## OpenAPI

````yaml /openapi.json post /private/get_withdrawal_history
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
  /private/get_withdrawal_history:
    post:
      tags:
        - History
      summary: private/get_withdrawal_history
      description: >-
        Returns settled withdrawals for a single subaccount or an entire wallet
        (specify exactly one), optionally bounded by a start/end timestamp
        window. Each entry reports the withdrawn amount as a decimal, the fee
        routed to the security module (the net amount sent to the recipient is
        amount minus fee), and the resolved settlement batch and status.
      operationId: private_get_withdrawal_history
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GetWithdrawalHistoryRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/WithdrawalHistoryResult'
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
    GetWithdrawalHistoryRequest:
      description: >-
        Parameters for `private/get_withdrawal_history`. Matches
        `get_deposit_history`: `subaccount_id` plus an optional
        `[start_timestamp, end_timestamp]` window in unix milliseconds.
        `wallet`, when set, takes precedence over `subaccount_id` and returns
        the whole wallet's withdrawals. Results are capped at 1000 rows.
      type: object
      properties:
        end_timestamp:
          description: 'End of the window, unix milliseconds (default: unbounded / now).'
          default: null
          type:
            - integer
            - 'null'
          format: uint64
          minimum: 0
        start_timestamp:
          description: Start of the window, unix milliseconds (default 0).
          default: null
          type:
            - integer
            - 'null'
          format: uint64
          minimum: 0
        subaccount_id:
          default: null
          type:
            - integer
            - 'null'
          format: int64
        wallet:
          default: null
          type:
            - string
            - 'null'
    WithdrawalHistoryResult:
      type: object
      required:
        - withdrawals
      properties:
        withdrawals:
          type: array
          items:
            $ref: '#/components/schemas/WithdrawalEntry'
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
    WithdrawalEntry:
      description: >-
        `amount` and `fee` are decimal strings (e.g. `"1.1"`); the net sent to
        the recipient is `amount - fee`. `wallet` is the account owner;
        `recipient` is the L1 destination. `asset` is the currency name (e.g.
        `"USDC"`); `erc20_address` is the on-chain ERC20 the funds settle
        against (WETH for native ETH). `operation_id`/`batch_uuid` are the
        stable uuids.
      type: object
      required:
        - amount
        - asset
        - batch_status
        - batch_uuid
        - erc20_address
        - fee
        - operation_id
        - recipient
        - subaccount_id
        - timestamp
        - wallet
      properties:
        amount:
          description: >-
            Non-negative decimal string of the human value (e.g. `"1.5"`), up to
            12 fractional digits; a string or JSON number is accepted
          type: string
          format: decimal
        asset:
          type: string
        batch_status:
          $ref: '#/components/schemas/BatchStatus'
        batch_uuid:
          type: string
        erc20_address:
          type: string
        fee:
          description: >-
            Non-negative decimal string of the human value (e.g. `"1.5"`), up to
            12 fractional digits; a string or JSON number is accepted
          type: string
          format: decimal
        forward:
          description: >-
            Present when `recipient` is a withdraw address: the forward to its
            home chain.
          anyOf:
            - $ref: '#/components/schemas/WithdrawalForward'
            - type: 'null'
        operation_id:
          type: string
        recipient:
          type: string
        subaccount_id:
          type: integer
          format: uint64
          minimum: 0
        timestamp:
          description: Unix milliseconds.
          type: integer
          format: uint64
          minimum: 0
        tx_hash:
          type:
            - string
            - 'null'
        wallet:
          type: string
    BatchStatus:
      description: >-
        Batch lifecycle status — the single source of lifecycle truth for every
        operation in the batch (individual ops carry no status of their own).
        Each stage has a healthy variant and a corresponding `...Error` variant
        meaning that stage failed. Serialized as the variant name (string) in
        API responses.
      type: string
      enum:
        - Batching
        - Executing
        - Da
        - Proving
        - Settling
        - Settled
        - BatchingError
        - ExecutingError
        - DaError
        - ProvingError
        - SettlingError
        - SettledError
    WithdrawalForward:
      type: object
      required:
        - amount_forwarded
        - chain_id
        - recipient
        - status
      properties:
        amount_forwarded:
          description: >-
            This withdrawal's share of what sent forwards carried. OFT dust
            stays at the withdraw address for the next forward, so slightly less
            may arrive.
          type:
            - string
            - 'null'
          format: decimal
        chain_id:
          description: The destination chain. Solana is 101 (devnet 103).
          type: integer
          format: uint64
          minimum: 0
        destination_tx:
          type:
            - string
            - 'null'
        forward_tx:
          description: >-
            The latest Ethereum `processWithdrawal` (or owner `recover`) tx that
            carried it.
          type:
            - string
            - 'null'
        hold_reason:
          description: '`no_route`, `route_unavailable` or `dust`; set only when `held`.'
          type:
            - string
            - 'null'
        message_id:
          description: LayerZero guid or CCIP message id.
          type:
            - string
            - 'null'
        rail:
          description: >-
            `layerzero` or `ccip`; none before a forward is sent and for a
            recovery.
          type:
            - string
            - 'null'
        recipient:
          description: 'Who it forwards to: base58 on Solana, checksummed on EVM.'
          type: string
        status:
          $ref: '#/components/schemas/WithdrawalForwardStatus'
    WithdrawalForwardStatus:
      description: >-
        Where a forward is, in lifecycle order. A withdrawal paid in parts shows
        its least advanced part.
      oneOf:
        - type: string
          enum:
            - delivered
        - description: >-
            The outbox has not paid all of it yet: batching, queued or
            throttled.
          type: string
          enum:
            - awaiting_payout
        - description: Paid to the withdraw address; the forward is not sent yet.
          type: string
          enum:
            - pending
        - description: >-
            Not forwarding; see `hold_reason`. Show `route_unavailable` as
            delayed.
          type: string
          enum:
            - held
        - description: Bridge message sent, not yet delivered.
          type: string
          enum:
            - in_flight
        - description: The bridge reported a failure. An ops retry can still deliver it.
          type: string
          enum:
            - failed
        - description: Pulled back by the owner for a manual refund.
          type: string
          enum:
            - recovered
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

- [Changelog](https://docs.derive.xyz/changelog.md)
- [Transfers & Withdrawals](https://docs.derive.xyz/trading/transfers-withdrawals.md)
- [private/get_vault_request_history](https://docs.derive.xyz/api-reference/vault-shareholders/privateget_vault_request_history.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.