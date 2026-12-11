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

# Introduction

> How to interact with the Derive Exchange.

The Derive Exchange is a fully-featured, low-latency exchange that settles trades and manages risk on-chain via Zero Knowledge proofs.

* Margining, settlement and permissioning are defined in the protocol, compiled into a RISC-V binary, and proven off-chain with the SP1 Hypercube zkVM.
* Protocol operations are batched and submitted to Ethereum L1, where each batch is verified with a PLONK SNARK proof.
* Withdrawals pay out as soon as their batch is verified on L1, subject to withdrawal rate limits.

This gives sub-millisecond matching and a smooth, CEX-like experience, while every operation still follows the on-chain protocol rules.

![Diagram of the two ways users can interact with the exchange.](https://mintcdn.com/derive-a0490cef/BhszcT-bQHpTuFnc/getting-started/interaction-methods-light.png?fit=max\&auto=format\&n=BhszcT-bQHpTuFnc\&q=85\&s=b62a9d49610d6ca3161e57ee0c4486be)

There are two ways users and builders can interact with the exchange:

* HTTP & WebSocket JSON-RPC API: send state-changing requests with self-custodial signed actions or non-sensitive market-data requests.
* L1 Transactions: deposit to the exchange via on-chain contract calls or interact with the exchange with a multi-sig. This method also allows users to withdraw funds using the "escape hatch".

## Agents

* Point your agent at our SKILL.MD at `https://docs.derive.xyz/skill.md`
* Install the skill with `npx skills add https://docs.derive.xyz`

## SDKs

> [card] [TypeScript](https://github.com/derivexyz/derive-ts)
>
> `derive-ts`

> [card] [Rust](https://github.com/derivexyz/derive-rs)
>
> `derive-rs`

> [card] [Python](https://github.com/derivexyz/derive-py)
>
> `derive-py`

## OpenAPI / AsyncAPI

Detailed API specifications can be downloaded here:

* OpenAPI: `https://docs.derive.xyz/openapi.json` (applies to both WS and HTTP)
* AsyncAPI for WS-only routes: `https://docs.derive.xyz/websocket.asyncapi.json`
* AsyncAPI for WS subscriptions: `https://docs.derive.xyz/subscriptions.asyncapi.json`

## Endpoints

| Environment | UI | WebSocket | REST |
| - | - | - | - |
| Mainnet | `https://app.derive.xyz` | `wss://api.derive.xyz/v3/ws` | `https://api.derive.xyz/v3` |
| Testnet | `https://testnet.app.derive.xyz` | `wss://testnet.api.derive.xyz/v3/ws` | `https://testnet.api.derive.xyz/v3` |

## Next steps

> [card] [Quickstart](https://docs.derive.xyz/getting-started/quickstart.md)
>
> Connect, log in, and place your first order end-to-end.

> [card] [Authentication](https://docs.derive.xyz/authentication/session-login.md)
>
> Session login and per-action EIP-712 signing, step by step.

> [card] [Subscriptions](https://docs.derive.xyz/subscriptions.md)
>
> WebSocket channels for order books, tickers, trades, and account updates.

> [card] [Action signing](https://docs.derive.xyz/authentication/action-signing.md)
>
> Typehashes, modules, and per-deployment signing parameters.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.