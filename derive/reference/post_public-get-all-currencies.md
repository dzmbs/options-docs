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

# public/get_all_currencies

> Returns detailed metadata for every configured currency, including supported instrument types, risk managers, spot price and 24h-ago price, SRM/portfolio margin collateral discounts, lending borrow/supply APYs, open-interest caps and utilization per manager, and protocol asset addresses. Currencies that exist but have no configured assets are omitted. Public endpoint, no authentication required.



## OpenAPI

````yaml /openapi.json post /public/get_all_currencies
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
  /public/get_all_currencies:
    post:
      tags:
        - Market Data
      summary: public/get_all_currencies
      description: >-
        Returns detailed metadata for every configured currency, including
        supported instrument types, risk managers, spot price and 24h-ago price,
        SRM/portfolio margin collateral discounts, lending borrow/supply APYs,
        open-interest caps and utilization per manager, and protocol asset
        addresses. Currencies that exist but have no configured assets are
        omitted. Public endpoint, no authentication required.
      operationId: public_get_all_currencies
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EmptyRequest'
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Currency'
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
    EmptyRequest:
      description: >-
        This method takes no parameters; send an empty object `{}`.


        Braced rather than a unit struct so schemars emits `{"type": "object"}`:
        a unit struct emits `null`, which contradicts the line above and forced
        every generated client to cast around the params type.
      type: object
    Currency:
      description: >-
        A currency's spot price and its assets grouped by type. Managers risking
        the currency are listed per universe under `managers`; asset-level risk
        — OI, lending, and discounts — lives under each asset's `universes`.
      type: object
      required:
        - currency
        - managers
        - market_type
        - spot
        - spot_price
      properties:
        currency:
          type: string
        managers:
          description: >-
            Managers risk-pricing this currency, one entry per universe where at
            least one manager covers it.
          type: array
          items:
            $ref: '#/components/schemas/UniverseManagers'
        market_type:
          $ref: '#/components/schemas/MarketType'
          description: Which instrument/collateral classes the currency is enabled for.
        option:
          description: The option asset for this currency, if one is registered.
          anyOf:
            - $ref: '#/components/schemas/AssetEntry'
            - type: 'null'
        perp:
          description: The perp asset for this currency, if one is registered.
          anyOf:
            - $ref: '#/components/schemas/AssetEntry'
            - type: 'null'
        spot:
          description: >-
            Every spot asset registered to this currency (e.g. lending "USDC"
            and non-lending "USDC-NL").
          type: array
          items:
            $ref: '#/components/schemas/SpotAssetEntry'
        spot_price:
          type: string
        spot_price_24h:
          type:
            - string
            - 'null'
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
    UniverseManagers:
      description: The managers risk-pricing a currency within one universe.
      type: object
      required:
        - risk_universe_id
      properties:
        pm:
          description: PMRM2 manager id risking this currency in the universe.
          type:
            - integer
            - 'null'
          format: uint32
          minimum: 0
        risk_universe_id:
          type: integer
          format: uint32
          minimum: 0
        risk_universe_name:
          description: >-
            Display name of the universe (uppercase, e.g. "PRIME"); absent until
            set by the exchange.
          type:
            - string
            - 'null'
        sm:
          description: SRM manager id risking this currency in the universe.
          type:
            - integer
            - 'null'
          format: uint32
          minimum: 0
    MarketType:
      type: string
      enum:
        - ALL
        - SRM_BASE_ONLY
        - SRM_OPTION_ONLY
        - SRM_PERP_ONLY
        - CASH
    AssetEntry:
      description: A non-spot asset (option or perp) and its per-universe risk.
      type: object
      required:
        - address
        - name
        - universes
      properties:
        address:
          description: EIP-55 checksummed protocol asset address.
          type: string
        name:
          description: Registered asset name (e.g. "ETH-OPTION", "ETH-PERP").
          type: string
        universes:
          type: array
          items:
            $ref: '#/components/schemas/AssetUniverse'
    SpotAssetEntry:
      description: >-
        A spot asset and its per-universe risk: collateral discounts, lending,
        OI.
      type: object
      required:
        - address
        - erc20
        - min_deposit_usd
        - name
        - universes
      properties:
        address:
          description: EIP-55 checksummed protocol asset address.
          type: string
        erc20:
          $ref: '#/components/schemas/Erc20Details'
        min_deposit_usd:
          type: string
        name:
          description: Registered asset name (e.g. "USDC", "USDC-NL").
          type: string
        universes:
          type: array
          items:
            $ref: '#/components/schemas/SpotUniverse'
    AssetUniverse:
      description: >-
        Per-`(asset, universe)` risk for an option/perp asset: open interest,
        plus the SRM's perp margin rates on a perp.
      type: object
      required:
        - oi
        - risk_universe_id
      properties:
        oi:
          $ref: '#/components/schemas/OpenInterestStats'
        risk_universe_id:
          type: integer
          format: uint32
          minimum: 0
        risk_universe_name:
          description: >-
            Display name of the universe (uppercase, e.g. "PRIME"); absent until
            set by the exchange.
          type:
            - string
            - 'null'
        srm_perp_margin_requirements:
          description: >-
            Absent on an option asset, and where no SRM in this universe prices
            the currency.
          anyOf:
            - $ref: '#/components/schemas/SrmPerpMarginRequirements'
            - type: 'null'
    Erc20Details:
      type: object
      required:
        - decimals
      properties:
        decimals:
          type: integer
          format: uint8
          minimum: 0
        underlying_erc20:
          description: On-chain ERC20 token deposited into the spot asset (informational).
          type:
            - string
            - 'null'
    SpotUniverse:
      description: Risk details for a single `(spot_asset, universe)` pair.
      type: object
      required:
        - oi
        - pm2_im_discount
        - pm2_mm_discount
        - risk_universe_id
        - srm_im_discount
        - srm_mm_discount
      properties:
        lending:
          description: Lending stats; null if the asset has no pool in this universe.
          anyOf:
            - $ref: '#/components/schemas/LendingDetails'
            - type: 'null'
        oi:
          $ref: '#/components/schemas/OpenInterestStats'
          description: >-
            Spot supply OI cap + current supply (for a lending asset, the
            current supply is the pool's total supplied collateral).
        pm2_im_discount:
          description: PMRM2 collateral haircut ("0" if not collateralized).
          type: string
        pm2_mm_discount:
          type: string
        risk_universe_id:
          type: integer
          format: uint32
          minimum: 0
        srm_im_discount:
          description: SRM collateral discount (cash asset "1"; non-collateral "0").
          type: string
        srm_mm_discount:
          type: string
    OpenInterestStats:
      type: object
      required:
        - current_open_interest
        - interest_cap
      properties:
        current_open_interest:
          type: string
        interest_cap:
          type: string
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
    LendingDetails:
      description: >-
        Lending pool stats for a `(spot_asset, universe)` pair. The pool's total
        supply is reported in the `current_open_interest` field.
      type: object
      required:
        - borrow_apy
        - supply_apy
        - total_borrow
        - total_borrow_cap
      properties:
        borrow_apy:
          type: string
        supply_apy:
          type: string
        total_borrow:
          type: string
        total_borrow_cap:
          description: Borrow ceiling for this lending asset in this universe.
          type: string

````

## Related topics

- [Changelog](https://docs.derive.xyz/changelog.md)
- [Managers & Risk Universes](https://docs.derive.xyz/trading/managers-and-risk-universes.md)
- [Migration skill for your coding agent](https://docs.derive.xyz/migrating/breaking-changes.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.