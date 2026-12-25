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

# Rate Limits

> The two-tier rate-limit model: per-wallet request-budget classes and the per-instrument order-rate limit.

Rate limiting is **two-tier**. Every request first passes a **per-wallet (or per-IP) request budget**, and order-flow requests additionally pass a **per-instrument order-rate limit**. A request that exceeds either tier is rejected with a JSON-RPC error — nothing is queued.

Read your live budgets at any time with [`public/getRateLimits`](#runtime-introspection).

## Tier 1 — Request budget (per wallet)

Every method carries a rate-limit **class** (shown on each method's page in the **API Reference** tab). The class selects which per-wallet budget the request decrements. Authenticated traffic is keyed by **wallet**; unauthenticated/public traffic is keyed by **IP**.

| Class | Applies to | Budget it decrements |
| - | - | - |
| `non_matching` | Read/query methods and non-order mutations (the default) | Per-wallet non-matching budget |
| `matching` | Order-placing / matching methods | Per-wallet matching budget |
| `proven` | Methods that change account state outside order matching (transfers, withdrawals, session keys, vault ops, liquidations, MMP and label settings) | Per-wallet proven budget, shared by every `proven` method |
| `endpoint` | A method with its own dedicated per-method budget | Per-`(wallet, method)` budget |
| `custom` | Methods that apply their own limiting logic | Method-specific |

Across the 143 JSON-RPC methods the classes are distributed:

> [card] non\_matching
>
> **106** methods

> [card] matching
>
> **6** methods

> [card] proven
>
> **20** methods

> [card] endpoint
>
> **10** methods

> [card] custom
>
> **1** method

> [accordion] matching (6)
>
> `order`, `replace`, `batch_order`, `cancel`, `cancel_by_instrument`,
> `cancel_by_nonce`. All
> order-flow writes share one per-wallet matching budget, regardless of how
> many connections or session keys the wallet has open.

> [accordion] proven (20)
>
> `private/transfer_spot`, `private/transfer_spot_external`,
> `private/transfer_positions`, `private/withdraw`, `private/liquidate`,
> `private/set_session_key`, `private/edit_session_key`,
> `private/delete_subaccount`, `private/update_whitelisted_recipients`,
> `private/change_subaccount_label`, `private/set_mmp_config`,
> `private/reset_mmp`, `private/create_vault`, `private/update_vault_info`,
> `private/mint_vault_shares`, `private/burn_vault_shares`,
> `private/request_vault_deposit`, `private/request_vault_withdraw`,
> `private/cancel_all_vault_requests`, `private/force_burn`. Each call
> changes account state, so all of them share one small per-wallet budget
> (`proven` in
> `remaining_per_endpoint`), independent of the matching and non-matching
> budgets.

> [accordion] endpoint (10)
>
> `cancel_all`, `private/send_quote`, `private/replace_quote`,
> `private/cancel_quote`, `public/register_deposit_address`,
> `private/register_bridge_deposit`, `private/register_withdraw_address`,
> `private/send_block_proposal`, `private/accept_block_proposal`,
> `private/cancel_block_proposal`. Each decrements
> its own per-`(wallet, method)` budget instead of a shared one, so a bulk
> cancel or a market maker's quoting doesn't consume the matching or
> non-matching budget.

> [accordion] custom (1)
>
> `cancel_by_label` decrements the matching budget when `instrument_name` is set, and its own per-method budget otherwise.

> [!NOTE]
>
> Budgets are wallet-scoped, **not** per-subaccount or per-session-key. All
> concurrent connections and session keys belonging to one wallet share a single
> budget. Public, pre-authentication traffic is limited per source IP, along
> with a cap on simultaneous WebSocket connections per IP.

### Budget & window semantics

A request budget is a **fixed window**. The number of points available in each window is:

```text theme={null}
points_per_window = TPS × window_seconds
```

Every request costs **one point**, except `private/batch_order`. A batch costs **50 matching
points**, whatever its size, and only if the window still has 50 points left. A batch refused
for lack of points costs nothing, and its error `data` gives the points needed and remaining.
When the window elapses the budget resets. Because it is a fixed window (not a sliding one), a client can
briefly emit up to two windows' worth of requests across a window boundary.

## Tier 2 — Per-instrument order-rate limit

Order-flow requests (`order`, `replace`, `cancel`, …) pass a second limiter: a
**per-instrument token bucket**, keyed by `(wallet, instrument)`.

* The **refill rate** is a per-second TPS chosen by asset type — one value for perps and
  spot, another for options.
* The bucket's **capacity** (its burst allowance) is `refill_rate × burst_multiplier`.
* Unlike the request budget's fixed window, the bucket **refills continuously**, so it does not
  permit a window-boundary double-burst.

> [!WARNING]
>
> An order-placement request is limited **twice**: once by the `matching`
> request budget and once by the per-instrument bucket. A rejection can come
> from either tier, and both surface the same error code (see below), so a
> rejection alone does not tell you which tier tripped. The per-instrument
> limits are **not** reported by `public/getRateLimits`.

## Daily RFQ limit

`private/send_rfq` also has a daily limit per wallet. All subaccounts of a wallet share it.

* A wallet can send a set number of RFQs per UTC day (20 in the mainnet reference below).
* Each RFQ of yours that fills adds more RFQs to that day's limit (5 in the mainnet reference). An RFQ counts
  once, even if it fills in parts.
* The count resets at 00:00 UTC. A rejected RFQ does not count.

At the limit, `private/send_rfq` returns `-32000`. Its `data` field is a JSON string with `daily_rfq_limit`,
`rfqs_sent_today` and `reset_timestamp` (the next reset, in milliseconds).

Read the RFQs that remain today with `private/get_rfq_limit`. This limit is **not** reported by
`public/getRateLimits`.

## Open block proposal limit

A wallet can have a set number of open [block proposals](https://docs.derive.xyz/trading/rfq.md#block-proposals) at the same time (3 in the
mainnet reference below). A proposal counts until it ends: it executes, is cancelled or declined, or expires.

At the limit, `private/send_block_proposal` returns `-32000`. Its `data` field is a JSON string with
`max_open_block_proposals`. Cancel a proposal or wait for one to end, then send again. This limit is **not** reported
by `public/getRateLimits`.

## Concrete limits

> [!NOTE]
>
> All limits are **deployment-specific** and read from configuration at startup
> — code defaults, testnet, and mainnet differ. Treat the values below as a
> **mainnet reference snapshot**, not a contract, and always read your live
> budget with [`public/getRateLimits`](#runtime-introspection) — the
> authoritative, live source for your budget.

| Limiter | Scope | Mainnet reference |
| - | - | - |
| Non-matching budget | Per wallet | 5 TPS → 25 points / 5s window |
| Matching budget | Per wallet | 1 TPS → 5 points / 5s window |
| Proven budget | Per wallet | 1 TPS → 5 points / 5s window |
| `cancel_all` budget | Per `(wallet, method)` | 1 TPS → 5 points / 5s window |
| `send_quote` / `replace_quote` / `cancel_quote` budget | Per `(wallet, method)` | 25 TPS → 125 points / 5s window |
| `register_deposit_address` budget | Per `(wallet, method)`, or per IP before login | 3 TPS → 15 points / 5s window |
| `send_block_proposal` / `accept_block_proposal` budget | Per `(wallet, method)` | 1 TPS → 5 points / 5s window |
| `cancel_block_proposal` budget | Per `(wallet, method)` | 2 TPS → 10 points / 5s window |
| Public request budget | Per IP | 5 TPS → 25 points / 5s window |
| Concurrent WebSocket clients | Per IP | 4 |
| Per-instrument bucket — perps / spot | Per `(wallet, instrument)` | refill 1 token/s, capacity 5 |
| Per-instrument bucket — options | Per `(wallet, instrument)` | refill 1 token/s, capacity 5 |
| [Daily RFQ limit](#daily-rfq-limit) | Per wallet | 20 RFQs per UTC day, plus 5 per filled RFQ |
| [Open block proposal limit](#open-block-proposal-limit) | Per wallet | 3 open proposals |

## Runtime introspection

`public/getRateLimits` returns your live request budgets. It is itself a `non_matching`
method, so calling it costs one non-matching point. It takes no parameters.

```typescript TypeScript (SDK) theme={null}
import { DeriveClient } from '@derivexyz/derive-ts';
const client = new DeriveClient({ network: 'mainnet' });

// No SDK wrapper: use the typed send() escape hatch. Takes no params.
const limits = await client.send('public/getRateLimits', {});
console.log(limits.remaining_matching, limits.remaining_non_matching);

```

```python Python (SDK) theme={null}
import asyncio

from derive_py import WebSocketClient


async def main():
    client = WebSocketClient.from_env()
    await client.connect()

    limits = await client.system.get_rate_limits()
    print(limits)

    await client.disconnect()


asyncio.run(main())
```

```rust Rust (SDK) theme={null}
use derive_rs::{Environment, WsClient};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = WsClient::new_public(Environment::Mainnet).await?;

    let limits = client.rpc().system().get_rate_limits().await?;
    println!("{:?}", limits);
    Ok(())
}
```

```bash cURL theme={null}
curl -X POST https://api.derive.xyz/v3/public/getRateLimits \
  -H "Content-Type: application/json" \
  -d '{}'
```

```json Request theme={null}
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "public/getRateLimits",
  "params": {}
}
```

```json Response theme={null}
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "remaining_matching": {
      "remainingPoints": 5,
      "msBeforeNext": 0,
      "consumedPoints": 0,
      "isFirstInDuration": true
    },
    "remaining_non_matching": {
      "remainingPoints": 24,
      "msBeforeNext": 3120,
      "consumedPoints": 1,
      "isFirstInDuration": false
    },
    "remaining_per_endpoint": {
      "cancel_all": {
        "remainingPoints": 5,
        "msBeforeNext": 0,
        "consumedPoints": 0,
        "isFirstInDuration": true
      },
      "proven": {
        "remainingPoints": 4,
        "msBeforeNext": 1870,
        "consumedPoints": 1,
        "isFirstInDuration": false
      }
    },
    "remaining_connections": {
      "remainingPoints": 3,
      "msBeforeNext": 0,
      "consumedPoints": 1,
      "isFirstInDuration": false
    }
  }
}
```

**remaining\_matching** `object` *required*

Live state of the per-wallet matching budget.

**remaining\_non\_matching** `object` *required*

Live state of the per-wallet non-matching budget.

**remaining\_per\_endpoint** `map\<string, object\>` *required*

Per-method budgets, keyed by method name (e.g. `cancel_all`), plus the
shared `proven` budget. A budget appears once the wallet has used it.

**remaining\_connections** `object`

Live state of the per-IP concurrent-connection limiter. Present on WebSocket
only.

Each budget object carries:

**remainingPoints** `integer` *required*

Points (tokens) left in the current window.

**msBeforeNext** `integer` *required*

Milliseconds until the next request is allowed; `0` when a request may go
through now.

**consumedPoints** `integer` *required*

Points consumed in the current window.

**isFirstInDuration** `boolean` *required*

Whether this is the first request in the current window.

> [!NOTE]
>
> `getRateLimits` exposes only the **request-budget** tier. The per-instrument
> token buckets are not reported, so perp/option instrument limits cannot be
> discovered at runtime.

## Rejection error codes

When a request exceeds a limit it is rejected — never queued — with a JSON-RPC error.
Codes `-32000` through `-32099` are reserved for rate-limit errors. See
[Error codes](https://docs.derive.xyz/error-codes.md) for the full catalogue.

| Code | Message | Raised by |
| - | - | - |
| `-32000` | `Rate limit exceeded` | Per-wallet / per-IP request budget **or** the per-instrument bucket. The `data` field carries a `Retry after {ms} ms` hint. Also raised by the [daily RFQ limit](#daily-rfq-limit) and the [open block proposal limit](#open-block-proposal-limit), each with its own `data`. |
| `-32100` | `Number of concurrent websocket clients limit exceeded` | Per-IP connection-count limiter. The WebSocket receives a `connectionLimitExceeded:` text frame and is then closed. |

```json Rejection theme={null}
{
  "jsonrpc": "2.0",
  "id": 42,
  "error": {
    "code": -32000,
    "message": "Rate limit exceeded",
    "data": "Retry after 3120 ms"
  }
}
```

> [!TIP]
>
> Back off using `msBeforeNext` from `getRateLimits` or the `Retry after {ms}{" "}
>     ms` hint on a `-32000` rejection. Because order flow is limited by both the
> `matching` request budget and the per-instrument bucket, spread order flow
> across instruments and keep a margin below your reported budget.


## Related topics

- [Rate Limits for Integrators and Market Makers](https://docs.derive.xyz/integrators/trading/rate-limits.md)
- [public/getRateLimits](https://docs.derive.xyz/api-reference/system/publicgetratelimits.md)
- [Institutional Trading Rewards Program](https://docs.derive.xyz/integrators/programs/institutional-trading-rewards.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.