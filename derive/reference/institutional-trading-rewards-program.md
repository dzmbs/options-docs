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

# Institutional Trading Rewards Program

> Market maker rewards on Derive: up to $500K USDC and 1M DRV per 28-day epoch, allocated by score, volume, and stDRV holdings.

The Institutional Trading Rewards Program supports the development of options, spot, and perpetual futures trading on the Derive Exchange by increasing liquidity and volume in the central limit order book and RFQ platform, benefiting all participants in the market.

Rewards are distributed in 28-day epochs across a USDC rebate pool and a DRV pool. Fee tier and rebate are determined by a combination of market maker ranking, 28-day trading volume, and stDRV holdings.

> [!NOTE]
>
> The program outlined below and all numbers provided are subject to change.

## Eligibility

The program is open to any firm or individual completing the application and meeting program requirements. All applicants are subject to review and approval by the Exchange. The program is opt-in, so all firms must provide the relevant information to be considered for rewards.

If a participant meets the conditions of different fee tiers through market making or total trading volume, they receive their highest eligible fee tier. Wash trading is strictly prohibited and results in disqualification from all reward programs.

## Partner incentives

### Market maker rewards

* Up to **\$500,000 USDC exchange rebates per 28-day epoch**.

### DRV rewards pool

Effective 16 December 2026 (00:00 UTC), the rewards pool of **1,000,000 DRV** per epoch will be allocated as follows:

| **Asset** | **Options RFQ** | **Options OB** | **Perps** | **Asset Total** |
| - | - | - | - | - |
| **BTC** | 42,750 | 42,750 | 57,000 | 142,500 |
| **ETH** | 42,750 | 42,750 | 57,000 | 142,500 |
| **HYPE** | 34,500 | 34,500 | 46,000 | 115,000 |
| **US 100** | 15,000 | 15,000 | 20,000 | 50,000 |
| **US 500** | 15,000 | 15,000 | 20,000 | 50,000 |
| **WTI Crude (CL)** | 15,000 | 15,000 | 20,000 | 50,000 |
| **XAUT** | 15,000 | 15,000 | 20,000 | 50,000 |
| **NVDA** | 15,000 | 15,000 | 20,000 | 50,000 |
| **DRV** | 15,000 | 15,000 | 20,000 | 50,000 |
| **TSLA** *New* | 7,500 | 7,500 | 10,000 | 25,000 |
| **SNDK** *New* | 7,500 | 7,500 | 10,000 | 25,000 |
| **GOOGL** *New* | 7,500 | 7,500 | 10,000 | 25,000 |
| **SOL** | 7,500 | 7,500 | 10,000 | 25,000 |
| **ZEC** | 7,500 | 7,500 | 10,000 | 25,000 |
| **XRP** | 7,500 | 7,500 | 10,000 | 25,000 |
| **LIT** | 7,500 | 7,500 | 10,000 | 25,000 |
| **PUMP** | 7,500 | 7,500 | 10,000 | 25,000 |
| **VVV** | 7,500 | 7,500 | 10,000 | 25,000 |
| **ANT** *New* | 7,500 | 7,500 | 10,000 | 25,000 |
| **New-markets reserve** | - | - | - | 50,000 |
| **TOTAL POOL** | **285,000 DRV** | **285,000 DRV** | **380,000 DRV** | **1,000,000 DRV** |

*All figures in DRV per epoch. Each asset is split 30% Options RFQ, 30% Options OB, and 40% Perps.*

#### Mechanics

Scoring, qualification, and payout mechanics follow the existing program. LINK, DOGE, ADA, BNB, and CC are no longer incentivized.

## Trading fees

Derive's fee structure combines a maker/taker fee model with a fee-based rebate program for market makers and volume program participants.

| Fees | Perp maker | Perp taker | Spot maker | Spot taker | Options maker | Options taker |
| :- | :- | :- | :- | :- | :- | :- |
| ETH | 1 bps | 3 bps | 15 bps | 15 bps | 1 bps | 3 bps |
| BTC | 1 bps | 3 bps | 15 bps | 15 bps | 1 bps | 3 bps |
| ALT | 1 bps | 3 bps | 15 bps | 15 bps | 1 bps | 3 bps |

> [!NOTE]
>
> Derive's matching fees are subject to change.

## USDC rewards pool

Market makers add value to the protocol by lowering the cost to trade. The Derive Exchange pays program participants on their maker volume and offers discounts to high-volume takers through a rebate program. Trading rebates are distributed in 28-day epochs.

**\$500,000 USDC rewards pool per 28-day epoch**

* \$250K (50%) options.
* \$250K (50%) perpetual futures (50% to majors, 50% to alt markets).
* Participants receive discounted fees atomically.
* Negative fees are processed as a rebate at the end of each epoch.
* New market makers are eligible to receive the introductory top fee tier for the first full epoch of quoting.
* Fee tier and rebate are determined by market maker ranking, volume, and stDRV holdings.

### Option fee tiers

| MM % Score Share | | 28-day Volume | | 28-day Volume Share | | stDRV Holdings | Option Maker | Option Taker | Spot Maker | Spot Taker | RFQ Maker Discount | RFQ Taker Discount |
| :- | :- | :- | :- | :- | :- | :- | :- | :- | :- | :- | :- | :- |
| 10% | OR | ≥ 500M | OR | ≥ 7.5% | AND | ≥ 1,000,000 stDRV | -0.005% | 0.0075% | -0.01% | 0.05% | 100% | 75% |
| 10% | OR | ≥ 500M | OR | ≥ 7.5% | OR | ≥ 1,000,000 stDRV | -0.0025% | 0.01% | 0% | 0.05% | 75% | 50% |
| 5% | OR | ≥ 250M | OR | ≥ 5% | OR | ≥ 500,000 stDRV | -0.0013% | 0.0125% | 0.05% | 0.07% | 25% | 25% |
| 1% | OR | ≥ 50M | OR | ≥ 2% | OR | ≥ 200,000 stDRV | 0% | 0.015% | 0.1% | 0.09% | 10% | 10% |
| All traders | | | | | | | 0.01% | 0.03% | 0.15% | 0.15% | 0% | 0% |

### Perp fee tiers

| MM % Score Share | | 28-Day Volume | | 28-Day Volume Share | | Staked DRV | Perp Maker | Perp Taker |
| :- | :- | :- | :- | :- | :- | :- | :- | :- |
| 10% | OR | ≥ 500M | OR | ≥ 7.5% | AND | ≥ 1,000,000 | -0.01% | 0.015% |
| 10% | OR | ≥ 500M | OR | ≥ 7.5% | OR | ≥ 1,000,000 | -0.005% | 0.02% |
| 5% | OR | ≥ 250M | OR | ≥ 5% | OR | ≥ 500,000 | -0.0025% | 0.025% |
| 1% | OR | ≥ 50M | OR | ≥ 2% | OR | ≥ 200,000 | 0% | 0.03% |
| All traders | | | | | | | 0.01% | 0.03% |

> [!NOTE]
>
> MM ranking, volume share, and stDRV holding requirements are by market: spot, options, and perps are counted separately. To achieve the best fee tiers across programs, 1M stDRV is required per program, i.e. 2M for both options and perps. Discounts apply on a percentage basis to fees on spreads and other complex fee logic, and are calculated pro-rata if the \$500K rewards pool is exceeded. Fees are subject to change. See the [Trading Fees](https://docs.derive.xyz/integrators/trading/trading-fees.md) page for the base schedule.

## Obligations

The central limit order book is evaluated continuously: a market maker's score reflects its quotes at every moment of the epoch, weighted by how long they rested. To qualify for rewards, traders must meet:

* **Minimum quote size:** \$1K notional per side
* **Delta range:** only options with a delta from 2 to 90 are scored
* **Minimum premium (options):** an order counts only if its premium (price × size) is at least \$10 with less than 7 days to expiry, or \$20 with 7 days or more. A smaller order is ignored, including when setting the best bid and offer that distances are measured from
* **Two-sided quoting:** a market maker that scores on only one side of an instrument earns half the score for it
* **28-day notional trading volume:** > \$50M OR **Trading volume share:** > 2%

> [!NOTE]
>
> The obligations above apply from the epoch starting 16 December 2026 (00:00 UTC). Earlier epochs sampled the book at random times in 15-minute windows, scored options with a delta above 1 and below 98, and had no minimum premium or one-sided reduction.

## Additional incentives

### Increased rate limits

Rate limits on matching-engine requests safeguard the exchange's order-processing capacity. Program participants qualify for the highest matching-engine rate-limit tier. Initially there are two tiers based on market maker and taker status; the exchange reserves the right to add tiers assigned by a combination of volume share and market maker rankings.

![Rate limit tiers for market makers and taker program participants.](https://files.readme.io/3b8ed9789693cda59222a4bdcb7e1ead4c08c17e8159f70acda60846c3385580-image.png)

For the V3 API rate-limit model, see [Rate Limits](https://docs.derive.xyz/integrators/trading/rate-limits.md).

### Advanced market maker protections

Participants in the program may enable:

* Cancel on disconnect
* Trade limit — max number of trades per time interval
* Quantity limit — max number of instruments per time interval
* Delta limit — max delta per time interval
* Post-only — order rejects if it would execute on post
* Frozen time — auto-reset of MMPs
* Manual reset (if desired)

See [Market Maker Protections](https://docs.derive.xyz/integrators/trading/market-maker-protections.md) for the V3 configuration API.

### How to participate

* **Minimum \$2k deposit required** to participate.
* **No commitments required.**
* Contact information: [Google form](https://forms.gle/ivDyhdSUGGWPJsJh7).

### Monitoring and termination of status

The Exchange reserves the right to remove any participant from the program if the Exchange has determined, in good faith, that the participant consistently and egregiously underperforms the obligations, as determined by the Exchange in its sole discretion. The Exchange also reserves the right to prohibit the participant and any affiliated entities or individuals from trading, accessing, or participating in any Exchange products and programs for an indefinite period of time, including a prohibition that extends for several years, if the Exchange determines the participant is found to have engaged in willful misconduct of Exchange Rules.

## Market making scoring calculations

Market makers are scored on:

* **Market coverage**
* **Market quality**

Market coverage and market quality scores are boosted by:

* Distance-from-best-market multiplier
* Market scaling factor

RFQ scores are boosted by:

* Distance from winning quote
* Time score
* Market scaling factors

MM scores are then weighted by:

* Volume share

### Distance from best market multipliers

MM scores for market coverage and market quality include multipliers based on an order's price distance from the best market price. The further quotes are away from the BBO, the lower the multiplier. The closer to the BBO, the higher. Low-quality markets have a multiplier of 0.

| Distance from BBO — Options | Multiplier |
| :- | :- |
| \< 0.10% | 3 |
| 0.10% \< Order Price \< 0.50% | 1.5 |
| 0.50% \< Order Price \< 1.0% | 1 |
| 1.0% \< Order Price \< 2.0% | 0.5 |
| > 2% | 0 |

| Distance from BBO — Perps | Multiplier |
| :- | :- |
| \< 0.0050% | 5 |
| 0.005% \< Order Price \< 0.01% | 1.5 |
| 0.01% \< Order Price \< 0.05% | 1 |
| 0.05% \< Order Price \< 0.10% | 0.5 |
| > 0.1% | 0 |

From the epoch starting 16 December 2026, the top options multiplier is 3 (previously 5). Perps are unchanged.

> [!NOTE]
>
> Weightings and categories are subject to change; the docs carry the latest.

### Distance from winning quote

An MM's RFQ score includes a multiplier based on how far its quote was from the quote that won the RFQ. The closer to the winning price, the higher the multiplier. See [RFQ score](#rfq-score) for the full definition.

| Distance from winning quote | Multiplier |
| :- | :- |
| \< 0.5% (includes the winning quote) | 1 |
| 0.5% – 1% | 0.75 |
| > 1% – 5% | 0.5 |
| > 5% – 10% | 0.1 |
| > 10% | 0 |

### Market scaling factor

Each market, set of expiries, or group of strikes can have a unique Market Scaling Factor to encourage liquidity. As markets mature, MSF can be set to 0 and new markets are incentivised. Initially all market scaling factors are set to 1.

| Market | Market Scaling Factor |
| :- | :- |
| ETH Perps | 1 |
| ETH Weekly Options \< 7 DTE | 3 |
| ETH Long-Dated Options > 7 DTE | 1 |
| BTC Perps | 1 |
| BTC Weekly Options \< 7 DTE | 3 |
| BTC Long-Dated Options > 7 DTE | 1 |
| SOL Perps | 1 |
| DOGE Perps | 1 |

| Alt markets | Market Scaling Factor |
| :- | :- |
| BNB | 1 |
| XRP | 1 |
| LINK | 1 |
| AVAX | 1 |
| UNI | 1 |
| TAO | 1 |
| WIF | 1 |
| OP | 1 |
| NEAR | 1 |
| ARB | 1 |
| Aave | 1 |
| INJ | 1 |
| BONK | 1 |
| TIA | 1 |
| SUI | 1 |
| ENA | 1 |
| PEPE | 1 |
| Worldcoin | 1 |
| SEI | 1 |
| EIG | 1 |

### Option and perpetual futures scoring

#### Market coverage

**Time in market:** the share of the epoch an MM's quotes are on for specified strikes and expiries, weighted by how close they are to the best market. An MM is considered "on" while they are meeting the minimum quoting obligations.

Scoring is continuous. The epoch is divided into 15-minute intervals, and within each interval every moment counts in proportion to how long it lasted.

$\text{MarketCoverage} = \sqrt{\sum_{i} \left( \overline{Db}_i + \overline{Da}_i \right) \times F}$

Where:

* `i` = each 15-minute interval of the epoch
* `Db` = Distance from Best Market Multiplier on the bid side, 0 while the MM is not on
* `Da` = Distance from Best Market Multiplier on the ask side, 0 while the MM is not on
* a bar = the time-weighted average over the interval
* `F` = Market Scaling Factor

A quote that rests for 5 minutes of an interval at the top multiplier earns a third of what it would earn resting for all 15.

#### Market quality

**Book size:**

* `Vb` = MM quantity bid volume, scaled by its multiplier
* `Va` = MM scaled quantity ask volume
* `Ta` = Total scaled quantity ask volume
* `Tb` = Total scaled quantity bid volume
* `Dmax` = Maximum Distance from BBO Multiplier (5x for perps, 3x for options)

Total MM bid/ask volume relative to the exchange's total bid/ask volume, measured continuously and averaged over each 15-minute interval by time. `Sqrt` is applied to smooth results. Scaled volumes are volumes scaled by the distance-from-BBO multipliers (a \$1,000 notional at the top of a perp book counts as \$5,000).

$\text{MarketQuality} = \sqrt{\sum_{i} \overline{\left( \frac{Vb}{Tb} + \frac{Va}{Ta} \right)}_i \times F \times Dmax}$

### Trading volume multiplier

MM score is boosted by percentage volume traded. Volume Weight = 0.

![Trading volume multiplier formula.](https://files.readme.io/9d3d061a3e8ee639b09cf328992a0b06ef4494c7033309c25b92ecee75a0eacc-Schermafbeelding_2024-11-27_om_01.19.26.png)

### Final score

From the epoch starting 16 December 2026, Market Quality carries 60% of the score and Market Coverage 40% (previously 50% each):

$\text{MMScore} = 0.8 \times \text{MarketCoverage} + 1.2 \times \text{MarketQuality}$

![Final score formula.](https://files.readme.io/325f9dfd5b7d64149f62b2395efa5a6b4b43c4cc8c1260c830f41c7bcdac272a-Schermafbeelding_2025-02-25_om_00.07.11.png)

### Example (Options)

| | Market Coverage | Market Quality | Quote Efficiency | Initial Score | Initial Rank | Volume Boost | Final Score | Final Rank |
| :- | :- | :- | :- | :- | :- | :- | :- | :- |
| Metrics | Time in Market | Book Size | Msg-Volume Ratio | Score | | | | |
| Weight | 50% | 40% | 10% | 100% | | | | |
| Score | 0.8 | 0.9 | 0.001 | | | | | |
| Results | 0.40 | 0.36 | 0.0001 | 0.761 | 5 | 1.2 | 1.09 | 3 |

## RFQ score

RFQ quoting is scored independently of the order-book Market Coverage and Market Quality components and is paid from its own **RFQ reward pool**. Since 17 November 2026, **each asset is its own competition**: an asset's RFQ pool is its **Options RFQ** allocation in the [DRV rewards pool](#drv-rewards-pool) table, scored and paid out pro-rata among the market makers quoting that asset's option RFQs.

A market maker's share of an asset's RFQ pool equals its RFQ score divided by the sum of all market makers' RFQ scores for that asset.

Scores are kept per wallet: quotes from every subaccount of a wallet count toward one score.

Only **filled RFQs** with at least one option leg are scored. An RFQ that is requested but never filled contributes nothing to any market maker's score. On a filled RFQ, every market maker that submitted a maker quote is scored, not only the one that filled. An RFQ counts toward the epoch in which it was created.

### What is measured

Each maker quote on a filled RFQ is evaluated on two dimensions, **price competitiveness** and **responsiveness**, combined with a per-market weight, the **Market Scaling Factor**.

#### 1. Distance from winning quote multiplier

The *winning quote* is the maker quote that filled the RFQ. A maker quote's **distance from the winning quote** is the gap between its total price across all legs and the winning quote's total price, as a percentage of the winning price:

```text theme={null}
Distance from winning quote (%) =  | QuoteTotal − WinningTotal | / | WinningTotal | × 100
```

The closer a quote was to the price that traded, the higher its multiplier:

| Distance from winning quote | Multiplier |
| :- | :- |
| \< 0.5% (includes the winning quote) | 1 |
| 0.5% – 1% | 0.75 |
| > 1% – 5% | 0.5 |
| > 5% – 10% | 0.1 |
| > 10% | 0 |

Each band from 0.75 down includes its upper bound: a distance of exactly 1% earns 0.75 and exactly 10% earns 0.1. Only quotes on the same side as the fill are measured. A quote on the opposite side of the RFQ earns 0.

**Example.** The winning quote fills at a total of \$1,330.

* A maker that quoted \$1,335 is (1,335 − 1,330) / 1,330 × 100 = **0.38%** away → **multiplier = 1**.
* A maker that quoted \$1,386 is (1,386 − 1,330) / 1,330 × 100 = **4.2%** away → 1%–5% band → **multiplier = 0.5**.
* A maker that quoted \$1,500 is **12.8%** away → **multiplier = 0**.

> [!NOTE]
>
> This applies to RFQs created from 16 December 2026 (00:00 UTC). Earlier RFQs were scored on price improvement against the taker's Max Cost (multipliers 0 / 1 / 2 / 4), and that multiplier was added to the Time Score instead of multiplying it.

#### 2. Time Score

Measures how quickly a market maker first engages with an RFQ, based on the elapsed time between the RFQ's creation and the market maker's **first** quote. Only the first quote counts; submitting further quotes does not reset the timer.

| Time to first quote | Time Score |
| :- | :- |
| ≤ 2 seconds | 2 |
| > 2 seconds, ≤ 30 seconds | 1 |
| > 30 seconds, ≤ 5 minutes | 0.5 |
| > 5 minutes | 0 |

#### 3. Market Scaling Factor (F)

For RFQ scoring, `F` is the sum of the scaling factors of the RFQ's individual **option legs**. Each leg is weighted by its market and its tenor at the time the RFQ was created: a leg expiring in 7 days or less uses that market's short-dated weight; a leg expiring in more than 7 days uses its long-dated weight. Each leg counts once regardless of its size. Non-option legs (perpetual or spot) carry no RFQ weight.

**Current option-market weights:**

| Options market | Short-dated (≤ 7 days) | Long-dated (> 7 days) |
| :- | :- | :- |
| BTC | 5.0 | 1.0 |
| ETH | 5.0 | 1.0 |
| HYPE | 5.0 | 1.0 |
| US 100 | 5.0 | 1.0 |
| US 500 | 5.0 | 1.0 |
| WTI Crude (CL) | 5.0 | 1.0 |
| XAUT | 5.0 | 1.0 |
| NVDA | 5.0 | 1.0 |
| DRV | 5.0 | 1.0 |
| SOL | 5.0 | 1.0 |
| ZEC | 5.0 | 1.0 |
| XRP | 5.0 | 1.0 |
| LIT | 5.0 | 1.0 |
| PUMP | 5.0 | 1.0 |
| VVV | 5.0 | 1.0 |

Every incentivised options market currently carries the same weighting: short-dated legs (7 days or less to expiry) are weighted **5.0** and longer-dated legs **1.0**, reflecting the program's emphasis on near-term liquidity. Markets that trade only perpetuals do not list options and therefore contribute no RFQ weight.

### The fill boost

On every filled RFQ, one market maker's quote is the one that transacts with the taker. That market maker receives a **fill boost of 1.2×**. Every other market maker that submitted a quote on the same filled RFQ still scores, but its contribution is scaled by **0.5×**. This rewards winning the trade while still crediting competitive quotes that did not fill.

### Putting it together

For each filled RFQ, and for each market maker that quoted it:

1. Take the market maker's **best distance-from-winning-quote multiplier** across all of its quotes on that RFQ.
2. Take the market maker's **Time Score** from its **first** quote on that RFQ.
3. Multiply the two and weight by the **Market Scaling Factor** `F`: `F × DistanceMultiplier × TimeScore`.
4. Apply the **fill boost**: ×1.2 for the market maker that filled the RFQ, ×0.5 for every other market maker that quoted it.

A market maker's contributions are summed across every filled RFQ in the epoch. That single total is then divided by the asset's total RFQ fees and square-rooted (the square root smooths the distribution across market makers):

```text theme={null}
contribution(MM, RFQ) = fillBoost × F × DistanceMultiplier × TimeScore

                       (  Σ  contribution(MM, RFQ)  )
RFQScore(MM) = sqrt    ( ─────────────────────────── )
                       (         TotalRFQFees        )

where the sum Σ runs over all filled RFQs the Market Maker quoted.
```

Where `fillBoost = 1.2` if the market maker filled the RFQ, else `0.5`. The sum in the numerator runs over every filled RFQ the market maker quoted, and `TotalRFQFees` divides that whole sum once (not each term).

### Variables

* **DistanceMultiplier** — distance-from-winning-quote multiplier (1 / 0.75 / 0.5 / 0.1 / 0) for the market maker's best quote on the RFQ.
* **TimeScore** — Time Score (2 / 1 / 0.5 / 0) from the market maker's first quote.
* **F** — Market Scaling Factor, summed over the RFQ's option legs.
* **fillBoost** — 1.2 for the filling market maker, 0.5 for all other quoters on that filled RFQ.
* **TotalRFQFees** — the normalisation denominator: the sum of the fees paid on **every filled RFQ scored for that asset** over the epoch, across all market makers. It is the same value for every market maker competing for the asset's pool, so it does not change the ranking; it puts each asset's scores on a comparable, fee-weighted scale. Because it divides the summed contributions, a market maker earns more when its competitive, well-timed quotes represent a larger share of the fees actually transacted in that asset.

### Example

Alice sends an RFQ to **buy 100 ETH weekly call options** (a single leg, expiring in 7 days or less). The short-dated ETH scaling factor is **F = 5**. Two market makers respond:

**ABC** submits one quote at **t = 1 s** for a total cost of **\$1,386**.

**XYZ** submits two quotes — **\$1,360 at t = 24 s**, then **\$1,330 at t = 34 s**, which fills. The winning price is \$1,330.

For ABC:

* Distance from winning quote = (1,386 − 1,330) / 1,330 = **4.2%** → DistanceMultiplier = **0.5**
* First quote at 1 s (≤ 2 seconds) → TimeScore = **2**
* ABC does not fill → fillBoost = **0.5**
* contribution = 0.5 × 5 × 0.5 × 2 = **2.5**

For XYZ:

* Its best quote is the winning quote → DistanceMultiplier = **1**
* First quote at 24 s (≤ 30 seconds) → TimeScore = **1**
* XYZ fills → fillBoost = **1.2**
* contribution = 1.2 × 5 × 1 × 1 = **6.0**

Suppose the ETH pool's total RFQ fees for the epoch are **\$6**. Then:

* RFQScore(XYZ) = √(6.0 / 6) = **1.00**
* RFQScore(ABC) = √(2.5 / 6) = **0.65**

XYZ ranks above ABC: it filled (1.2× vs 0.5×) and set the winning price, even though ABC responded faster.

### Notes

* **Filled RFQs only.** Unfilled RFQs are not scored; quoting close to the winning price without filling still earns (via the 0.5× quoter boost on RFQs that other market makers fill), but filling is worth substantially more.
* **A slow or distant quote earns nothing.** Because the two are multiplied, a Time Score of 0 or a distance multiplier of 0 gives a contribution of 0.
* **Self-trades are excluded.** A wallet's quotes on an RFQ that the same wallet created as the taker are not scored, even when the RFQ and the quote come from different subaccounts.
* **Multi-currency RFQs** are split across assets in proportion to the Market Scaling Factor that each currency's option legs contribute, so a single RFQ can feed more than one asset's pool. The RFQ's fee is split across those assets' `TotalRFQFees` in the same proportion.
* **Anti-spam floor.** Each currency on an RFQ needs at least **\$1,000** of option notional, measured as contract amount × index price at fill, summed over that currency's option legs. A currency below the floor is dropped from that RFQ: its legs add nothing to `F`, and its share of the RFQ's fee is left out of `TotalRFQFees`. Other currencies on the same RFQ that clear the floor still score.
* **Minimum premium.** From the epoch starting 16 December 2026 (00:00 UTC), each currency on an RFQ also needs a minimum premium at the winning quote's prices: at least **\$10** when its shortest-dated option leg has less than 7 days to expiry, or **\$20** otherwise. Premium is gross: price × contract amount for every option leg, added together whether the leg is bought or sold, so a spread counts both legs. A currency below the minimum is dropped from that RFQ in the same way as one below the anti-spam floor.
* Only **option** legs carry RFQ weight; perp/spot legs add nothing to `F`, and an RFQ with no option legs is not scored.

## Related

> [card] [Trading Fees](https://docs.derive.xyz/integrators/trading/trading-fees.md)
>
> Base maker/taker fees that the tier discounts apply to.

> [card] [Rate Limits](https://docs.derive.xyz/integrators/trading/rate-limits.md)
>
> How program participants qualify for higher matching-engine rate limits.

> [card] [Market Maker Protections](https://docs.derive.xyz/integrators/trading/market-maker-protections.md)
>
> Advanced MMPs, cancel-on-disconnect, and open-orders margin.

> [card] [RFQ Trading](https://docs.derive.xyz/trading/rfq.md)
>
> How to send and quote RFQs on V3.


## Related topics

- [Trading Fees on Derive: Maker, Taker, RFQ, and Liquidation](https://docs.derive.xyz/integrators/trading/trading-fees.md)
- [Rate Limits for Integrators and Market Makers](https://docs.derive.xyz/integrators/trading/rate-limits.md)
- [Integrators and Market Makers](https://docs.derive.xyz/integrators/introduction.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.