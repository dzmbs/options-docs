## Global Liquidity Program

### Introduction

The OKX Global Liquidity Program (GLP) offers fee benefits to eligible market makers based on trading or quoting performance.

- **GLP-A**: Type A (top) pairs. Assessed weekly on unadjusted trading market share, separately for Maker and Taker. Benefit: VIP 9 + Colo.

- **GLP-B**: Type B pairs (most other pairs). Assessed weekly on adjusted trading market share, separately for Maker and Taker. Benefit: VIP 6–9, with Colo at VIP 9. Expiry Futures & Nitro Spreads are assessed across all pairs on unadjusted share.

- **GLP-C**: Liquidity-incentive pairs (Spot and Perpetuals). Assessed hourly on bilateral weighted quoting share. Benefit: VIP 6–9 Maker fees from the next hour.

Participants must meet AUM and organic VIP tier requirements; see the [OKX Liquidity Program page](https://www.okx.com/fees/liquidity-program) for details. Where more than one program applies, the most favorable fee applies. Program participants are not eligible for other VIP-related or volume-related promotions or rebates.

Only enrolled accounts can access the user endpoints in this section. A sub-account API key returns the master account's data.

[Program details](https://www.okx.com/help/introducing-the-okx-global-liquidity-program) · [GLP Workspace](https://www.okx.com/glp-workspace) · To apply, contact your Relationship Manager or email `institutional@okx.com`.

**Common error codes**

| Error code | HTTP status code | Error message |
| --- | --- | --- |
| 50001 | 503 | Service temporarily unavailable. Please try again later. |
| 50014 | 200 | Parameter {param0} can not be empty |
| 50016 | 200 | Parameter {param0} does not match parameter {param1} |
| 50026 | 500 | System error. Try again later |
| 50030 | 200 | You don't have permission to use this API endpoint |
| 51000 | 200 | Parameter error |

### GLP-A / GLP-B

#### Get GLP instrument types

Retrieve the GLP-A / GLP-B classification of SPOT and SWAP instruments. Use this endpoint to check which program and pool an instrument is assessed under. Expiry Futures & Nitro Spreads are not classified by pair type; all pairs are assessed together. GLP-C instruments are listed by [Get GLP-C eligible instruments](#overview-global-liquidity-program-glp-c-get-glp-c-eligible-instruments). Classifications and volume weights are for reference only; the OKX website and the program brochure prevail.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: IP

##### HTTP Request

`GET /api/v5/public/mm-instrument-types`

**Request Example

```
GET /api/v5/public/mm-instrument-types?instType=SWAP
```

```
import okx.PublicData as PublicData

flag = "0" # Production trading: 0, Demo trading: 1

publicDataAPI = PublicData.PublicAPI(flag=flag)

# Retrieve the list of GLP-A / GLP-B instrument classifications
result = publicDataAPI.get_mm_instrument_types(
 instType="SWAP"
)
print(result)
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instType | String | No | Instrument type.`SPOT``SWAP`When not specified, returns all types. |
| instId | String | No | Instrument ID, e.g. `BTC-USDT`, `BTC-USDT-SWAP`.When specified, returns at most one record. |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "instId": "BTC-USDT-SWAP",
 "instType": "SWAP",
 "pairType": "A"
 },
 {
 "instId": "ETH-USDT-SWAP",
 "instType": "SWAP",
 "pairType": "A"
 },
 {
 "instId": "XAU-USDT-SWAP",
 "instType": "SWAP",
 "pairType": "B-TradFi"
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| instId | String | Instrument ID, e.g. `BTC-USDT-SWAP` |
| instType | String | Instrument type.`SPOT``SWAP` |
| pairType | String | GLP-A / GLP-B classification.`A`: Type A pair. Assessed under GLP-A (unadjusted share)`B-Crypto`: Type B crypto pair. Assessed under GLP-B; volume weight 1×`B-TradFi`: Type B TradFi pair (Spot and Perpetuals). Assessed under GLP-B; volume weight 2×`Type Special`: GLP Special Pair. Assessed under GLP-B; volume weight 4× |

#### Get GLP v2 overview

Retrieve active GLP-A / GLP-B enrollments, current tiers, estimated next tiers, tier requirements, and week-to-date performance for the authenticated account. A sub-account API key retrieves the master account's data.

Weekly assessment: upgrades take effect on Tuesday 00:00 (UTC+8) and downgrades on Wednesday 00:00 (UTC+8). `gracePeriodEndTime` is the earliest time a downgrade can take effect.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp/v2/overview`

Request Example

```
GET /api/v5/users/glp/v2/overview
```

##### Request Parameters

No request parameters.

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "programs": [
 {
 "bizId": "16",
 "program": "GLP_B",
 "side": "MAKER",
 "instrument": "PERP",
 "currentTier": "Tier 2",
 "estNextTier": "Tier 2",
 "estNextStatus": "qualify",
 "gracePeriodEndTime": "",
 "requirement": [
 {
 "tier": "Tier 1",
 "share": "0.005"
 },
 {
 "tier": "Tier 2",
 "share": "0.003"
 }
 ],
 "performance": [
 {
 "date": "1726531200000",
 "assessPeriod": "PREVIOUS",
 "share": "0.0035",
 "vol": "140000"
 },
 {
 "date": "1726876800000",
 "assessPeriod": "CURRENT",
 "share": "0.004",
 "vol": "200"
 }
 ]
 }
 ]
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| programs | Array of objects | Active GLP enrollments. Empty array when none available. |
| > bizId | String | Product and trading-side identifier.`14`: SPOT MAKER`15`: FUT_NTO MAKER`16`: PERP MAKER`17`: SPOT TAKER`18`: FUT_NTO TAKER`19`: PERP TAKER |
| > program | String | GLP program name.`GLP_A``GLP_B` |
| > side | String | Trading side.`MAKER``TAKER` |
| > instrument | String | GLP product category.`SPOT`: Spot trading`PERP`: Perpetuals`FUT_NTO`: Expiry Futures and Nitro |
| > currentTier | String | GLP tier currently in effect. Empty string when unavailable. |
| > estNextTier | String | Estimated GLP tier based on latest assessment. Empty string when unavailable. |
| > estNextStatus | String | Estimated tier outcome.`disqualify``downgrade``qualify``upgrade`Empty string when unavailable. |
| > gracePeriodEndTime | String | Earliest date on which a downgrade can take effect. Unix timestamp in milliseconds. Empty string when not applicable. |
| > requirement | Array of objects | Market-share thresholds for GLP tiers. |
| >> tier | String | GLP tier name. |
| >> share | String | Required market share as a decimal fraction. GLP-A thresholds are unadjusted share; GLP-B Spot / Perpetual thresholds are adjusted share. `"0.007"` = 0.7%. `null` when unavailable. |
| > performance | Array of objects | Week-to-date performance by trading date. |
| >> date | String | Trading date. Unix timestamp in milliseconds. |
| >> assessPeriod | String | Assessment period containing this trading date.`PREVIOUS``CURRENT` |
| >> share | String | Week-to-date market share as a decimal fraction. `null` when unavailable. |
| >> vol | String | Week-to-date trading volume. `null` when unavailable. |

#### Get GLP v2 assessment details

Retrieve daily and week-to-date GLP-A / GLP-B performance for the selected product and trading side within the current assessment week. A sub-account API key retrieves the master account's data.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp/v2/details`

Request Example

```
GET /api/v5/users/glp/v2/details?bizId=16
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| bizId | String | Yes | Product and trading-side identifier.`14`: SPOT MAKER`15`: FUT_NTO MAKER`16`: PERP MAKER`17`: SPOT TAKER`18`: FUT_NTO TAKER`19`: PERP TAKER |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "assessStartTime": "1726790400000",
 "assessEndTime": "1727308800000",
 "performance": [
 {
 "date": "1726790400000",
 "origVol": "100",
 "origShare": "0.004",
 "adjVol": "200",
 "adjShare": "0.004",
 "accOrigVol": "100",
 "accOrigShare": "0.004",
 "accAdjVol": "200",
 "accAdjShare": "0.004"
 },
 {
 "date": "1726876800000",
 "origVol": "200",
 "origShare": "0.004",
 "adjVol": "400",
 "adjShare": "0.004",
 "accOrigVol": "300",
 "accOrigShare": "0.004",
 "accAdjVol": "600",
 "accAdjShare": "0.004"
 }
 ]
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| assessStartTime | String | Start of the assessment period. Unix timestamp in milliseconds. |
| assessEndTime | String | End of the assessment period. Unix timestamp in milliseconds. |
| performance | Array of objects | Daily and week-to-date performance. Empty array when no data available. |
| > date | String | Trading date. Unix timestamp in milliseconds. |
| > origVol | String | Daily unadjusted trading volume. Used for GLP-A and for Expiry Futures & Nitro. `null` when unavailable. |
| > origShare | String | Daily unadjusted market share as a decimal fraction. Used for GLP-A and for Expiry Futures & Nitro. `null` when unavailable. |
| > adjVol | String | Daily weighted Type B trading volume. Used for GLP-B Spot / Perpetuals. `null` when unavailable. |
| > adjShare | String | Daily adjusted share as a decimal fraction. Used for GLP-B Spot / Perpetuals. Adjusted share = weighted Type B volume ÷ (platform Type B pool volume − GLP-A Tier 1 participants' volume in that pool). `null` when unavailable. |
| > accOrigVol | String | Week-to-date trading volume before weighting. `null` when unavailable. |
| > accOrigShare | String | Week-to-date market share as a decimal fraction. `null` when unavailable. |
| > accAdjVol | String | Adjusted week-to-date trading volume. `null` when unavailable. |
| > accAdjShare | String | Adjusted week-to-date market share as a decimal fraction. `null` when unavailable. |

#### Get GLP v2 performance history

Retrieve weekly GLP-A / GLP-B assessment results, tier outcomes and performance for the selected product and trading side. A sub-account API key retrieves the master account's data.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp/v2/history/performance`

Request Example

```
GET /api/v5/users/glp/v2/history/performance?bizId=16
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| bizId | String | Yes | Product and trading-side identifier.`14`: SPOT MAKER`15`: FUT_NTO MAKER`16`: PERP MAKER`17`: SPOT TAKER`18`: FUT_NTO TAKER`19`: PERP TAKER |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "performance": [
 {
 "assessStartTime": "1726185600000",
 "assessEndTime": "1726704000000",
 "tier": "Tier 3",
 "nextTier": "Tier 2",
 "accOrigVol": "100000",
 "accOrigShare": "0.004",
 "accAdjVol": "200000",
 "accAdjShare": "0.004",
 "assessResult": "upgrade"
 }
 ]
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| performance | Array of objects | Weekly assessment results. Empty array when no history available. |
| > assessStartTime | String | Start of the assessment period. Unix timestamp in milliseconds. |
| > assessEndTime | String | End of the assessment period. Unix timestamp in milliseconds. |
| > tier | String | GLP tier used for this assessment. |
| > nextTier | String | Tier determined by this assessment. Empty string when unavailable. |
| > accOrigVol | String | Trading volume for the assessment period before weighting. `null` when unavailable. |
| > accOrigShare | String | Market share for the assessment period as a decimal fraction. `null` when unavailable. |
| > accAdjVol | String | Adjusted trading volume for the assessment period. `null` when unavailable. |
| > accAdjShare | String | Adjusted market share for the assessment period as a decimal fraction. `null` when unavailable. |
| > assessResult | String | Tier outcome.`disqualify``downgrade``qualify``upgrade`Empty string when unavailable. |

### GLP-C

#### GLP-C API

GLP-C (Global Liquidity Program - C) APIs let eligible market makers discover and enroll instruments, and query their quote assessment results.

| Category | Endpoint |
| --- | --- |
| Enrollment | Get eligible instruments · Enroll instruments · Get enrollment statistics |
| Quote assessment | Get minute assessment · Get hourly instrument assessment · Get hourly assessment summary |

Program rules**

Instruments are grouped into G1 / G2 / G3 with required bilateral weighted quoting share of 5% / 10% / 15%. Top 3 price levels are weighted 2 / 1 / 0.5. An instrument qualifies for an hour when it qualifies in at least 70% of minutes. Spot and Perpetuals are assessed separately. The tier is based directly on the number of qualified instruments, without a multiplier: Tier 1 ≥ 40 → VIP 9 Maker; Tier 2 30–39 → VIP 8; Tier 3 20–29 → VIP 7; Tier 4 10–19 → VIP 6. Taker fees follow the organic VIP tier.

During the public beta (24 Nov – 1 Dec 2026), the hourly uptime requirement is 50%, and `requiredUptime` / `requiredHourlyUptime` return `"0.5"`. From 1 Dec 2026, the requirement is 70% (`"0.7"`).

**General notes**

- In requests, use `PERP` for perpetuals (including X-Perp). The hourly assessment summary returns `SWAP` for the same category.

- Only accounts whitelisted for GLP-C can call these endpoints. Results are returned for the participant of the authenticated account. No user ID parameter is accepted.

- An instrument is identified by `instType` + `instId`. The same `instId` can exist under different `instType`.

- Timestamps use Unix timestamp format in milliseconds (UTC), e.g. `1795154400000`. Query ranges are inclusive. Assessment data is available for the last 72 hours.

- Quote assessment endpoints return all values as strings. Unavailable values are returned as `""`. Empty results are returned as `[]`.

##### Assessment reason codes

| Reason code | Description |
| --- | --- |
| QUALIFIED | The minute meets the qualification requirements |
| BELOW_THRESHOLD | Share is below the threshold |
| NO_CUSTOMER_QUOTE | No quotes from the account in this minute |
| MARKET_DENOMINATOR_ZERO | No market quotes in this minute |
| SOURCE_DATA_MISSING | Market snapshot is missing |
| SOURCE_DATA_INVALID | Market snapshot is unusable |

#### Get GLP-C eligible instruments

Retrieve GLP-C instruments eligible for the current account, with registration counts and qualification requirements.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/instruments`

**Request Example

```
GET /api/v5/users/glp-c/instruments?instType=SPOT&page=1&pageSize=10&filterType=1
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instType | String | Yes | Instrument type`SPOT`: Spot`PERP`: Perpetual |
| page | Integer | Yes | Page number, starting from `1` |
| pageSize | Integer | Yes | Number of results per page. The maximum is `100` |
| filterType | Integer | Yes | `1`: All eligible instruments`2`: Registered`3`: Open for registration |
| instId | String | No | Instrument ID, e.g. `BTC-USDT` |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": {
 "page": 1,
 "pageSize": 10,
 "total": 1,
 "startIndex": 0,
 "hasNextPage": false,
 "rows": [
 {
 "instType": "SPOT",
 "instId": "BTC-USDT",
 "instGroup": "G1",
 "registeredClientCount": 0,
 "dailyAvgPlatTv7d": "0",
 "b3PriceLevel": "5",
 "b3PriceQuoteSize": "25",
 "requiredMarketShare": "0.05",
 "requiredUptime": "0.7"
 }
 ]
 }
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| page | Integer | Current page number |
| pageSize | Integer | Number of results per page |
| total | Integer | Total number of results before pagination |
| startIndex | Integer | Zero-based offset of the current page: (page − 1) × pageSize |
| hasNextPage | Boolean | Whether there is a next page |
| rows | Array of objects | Instrument list. `[]` if there are no results |
| > instType | String | Instrument type |
| > instId | String | Instrument ID |
| > instGroup | String | Instrument group`G1``G2``G3` |
| > registeredClientCount | Integer | Number of clients registered for the instrument |
| > dailyAvgPlatTv7d | String | 7-day daily average platform trading volume |
| > b3PriceLevel | String | Average spread between the third-best ask and bid over the past 7 days, calculated as (ask₃ − bid₃) ÷ their midpoint × 10,000, in bp. Lower values indicate a tighter order book. |
| > b3PriceQuoteSize | String | Average combined bid and ask quote size across order book levels 1–3 over the past 7 days, in USD. For example, `25` means 25 USD. |
| > requiredMarketShare | String | Required minute market share. e.g. `0.05` means 5%. |
| > requiredUptime | String | Required hourly uptime. e.g. `0.7` means 70% |

Only instruments tradable by the current account are returned.

#### POST / Enroll GLP-C instruments

Enroll one or more instruments in GLP-C. Enrollment applies to the whole participant and is assessed from the current minute.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Trade

##### HTTP Request

`POST /api/v5/users/glp-c/enroll-instruments`

Request Example

```
POST /api/v5/users/glp-c/enroll-instruments
body
{
 "instsToEnroll": [
 {"instType": "SPOT", "instId": "BTC-USDT"},
 {"instType": "PERP", "instId": "BTC-USDT"}
 ]
}
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instsToEnroll | Array of objects | Yes | Instruments to enroll |
| > instType | String | Yes | Instrument type`SPOT``PERP` |
| > instId | String | Yes | Instrument ID, e.g. `BTC-USDT` |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": {
 "enrolledInsts": [
 {"instType": "SPOT", "instId": "BTC-USDT"}
 ],
 "failedInsts": [
 {"instType": "PERP", "instId": "BTC-USDT"}
 ]
 }
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| enrolledInsts | Array of objects | Instruments enrolled successfully |
| > instType | String | Instrument type |
| > instId | String | Instrument ID |
| failedInsts | Array of objects | Instruments that failed to enroll, because they are invalid or not eligible for the account |
| > instType | String | Instrument type |
| > instId | String | Instrument ID |

Enrolling an instrument that is already enrolled returns it in `enrolledInsts`. Withdrawal is not supported in this phase.

#### Get GLP-C enrollment statistics

Retrieve the total, registered and open-for-registration instrument counts.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/enroll/stats`

Request Example

```
GET /api/v5/users/glp-c/enroll/stats?instType=SPOT
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instType | String | Yes | Instrument type`SPOT``PERP` |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": {
 "totalInstCount": 500,
 "registeredInstCount": 40,
 "availableInstCount": 460
 }
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| totalInstCount | Integer | Total number of instruments |
| registeredInstCount | Integer | Number of registered instruments |
| availableInstCount | Integer | Number of instruments open for registration |

`availableInstCount` is not necessarily equal to `totalInstCount` − `registeredInstCount`.

#### Get GLP-C minute assessment

Retrieve minute-level assessment results of one instrument, including the share against the threshold and quote sizes by price level.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/minute`

Request Example

```
GET /api/v5/users/glp-c/quote-assessment/minute?instType=PERP&instIdCode=10459&beginTs=1795154460000&endTs=1795154519999
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instType | String | No | Instrument type`SPOT``PERP` (including X-Perp) |
| instId | String | Conditional | Instrument ID, e.g. `BTC-USDT-SWAP`. Either `instId` or `instIdCode` is required |
| instIdCode | String | Conditional | Instrument ID code, e.g. `10459`. If both are passed, `instIdCode` is used |
| beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours |
| endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "instIdCode": "10459",
 "instType": "PERP",
 "instId": "BTC-USDT-SWAP",
 "minuteTs": "1795154460000",
 "bilateralWeightedShare": "0.0600000000",
 "threshold": "0.05",
 "minuteStatus": "QUALIFIED",
 "reasonCode": "QUALIFIED",
 "participantBidOriginalQuoteSizeUsd": "2300",
 "participantAskOriginalQuoteSizeUsd": "2300",
 "participantBidWeightedQuoteSizeUsd": "3050",
 "participantAskWeightedQuoteSizeUsd": "3250",
 "levels": [
 {"level": "1", "multiplier": "2", "bidQuoteSizeUsd": "1000", "askQuoteSizeUsd": "1200", "bidMultipliedSizeUsd": "2000", "askMultipliedSizeUsd": "2400"},
 {"level": "2", "multiplier": "1", "bidQuoteSizeUsd": "800", "askQuoteSizeUsd": "600", "bidMultipliedSizeUsd": "800", "askMultipliedSizeUsd": "600"},
 {"level": "3", "multiplier": "0.5", "bidQuoteSizeUsd": "500", "askQuoteSizeUsd": "500", "bidMultipliedSizeUsd": "250", "askMultipliedSizeUsd": "250"}
 ]
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| instIdCode | String | Instrument ID code |
| instType | String | Instrument type |
| instId | String | Instrument ID |
| minuteTs | String | Start of the minute, Unix timestamp in milliseconds |
| bilateralWeightedShare | String | Bilateral weighted share, 10 decimal places. e.g. `0.0600000000` means 6% |
| threshold | String | Share threshold for this minute |
| minuteStatus | String | `QUALIFIED``NOT_QUALIFIED` |
| reasonCode | String | Assessment reason. See Assessment reason codes in GLP-C API |
| participantBidOriginalQuoteSizeUsd | String | Total bid quote size, in USD |
| participantAskOriginalQuoteSizeUsd | String | Total ask quote size, in USD |
| participantBidWeightedQuoteSizeUsd | String | Total weighted bid quote size, in USD |
| participantAskWeightedQuoteSizeUsd | String | Total weighted ask quote size, in USD |
| levels | Array of objects | Details by price level. `[]` if there are no details |
| > level | String | Price level, starting from `1` |
| > multiplier | String | Weight of the price level |
| > bidQuoteSizeUsd | String | Bid quote size, in USD |
| > askQuoteSizeUsd | String | Ask quote size, in USD |
| > bidMultipliedSizeUsd | String | bidQuoteSizeUsd × multiplier, in USD |
| > askMultipliedSizeUsd | String | askQuoteSizeUsd × multiplier, in USD |

Results are sorted by `minuteTs` in ascending order. Minutes without results are not filled in.

#### Get GLP-C hourly instrument assessment

Retrieve hourly qualification results of one instrument for ended hours.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/hour/instrument`

Request Example

```
GET /api/v5/users/glp-c/quote-assessment/hour/instrument?instType=PERP&instIdCode=10459&beginTs=1795154400000&endTs=1795157999999
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instType | String | No | Instrument type`SPOT``PERP` (including X-Perp) |
| instId | String | Conditional | Instrument ID, e.g. `BTC-USDT-SWAP`. Either `instId` or `instIdCode` is required |
| instIdCode | String | Conditional | Instrument ID code, e.g. `10459`. If both are passed, `instIdCode` is used |
| beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours |
| endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "instIdCode": "10459",
 "instType": "PERP",
 "instId": "BTC-USDT-SWAP",
 "assessmentHour": "1795154400000",
 "instGroup": "G1",
 "threshold": "0.05",
 "requiredHourlyUptime": "0.7",
 "qualifiedMinutes": "1",
 "notQualifiedMinutes": "1",
 "hourlyUptime": "0.0166666667",
 "hourStatus": "DELAYED",
 "intendedEffectiveHour": "1795158000000",
 "finalizedAt": "",
 "minuteStatusDetail": [
 {"minuteTs": "1795154400000", "minuteStatus": "NOT_QUALIFIED", "reasonCode": "BELOW_THRESHOLD"},
 {"minuteTs": "1795154460000", "minuteStatus": "QUALIFIED", "reasonCode": "QUALIFIED"}
 ]
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| instIdCode | String | Instrument ID code |
| instType | String | Instrument type |
| instId | String | Instrument ID |
| assessmentHour | String | Start of the assessment hour, Unix timestamp in milliseconds |
| instGroup | String | Instrument group for this hour |
| threshold | String | Minute share threshold for this hour |
| requiredHourlyUptime | String | Required hourly uptime. e.g. `0.7` means 70% |
| qualifiedMinutes | String | Number of qualified minutes |
| notQualifiedMinutes | String | Number of not-qualified minutes |
| hourlyUptime | String | qualifiedMinutes ÷ 60, 10 decimal places |
| hourStatus | String | `QUALIFIED``NOT_QUALIFIED``DELAYED`: the hour has ended but is not finalized |
| intendedEffectiveHour | String | Hour in which the result is intended to take effect, Unix timestamp in milliseconds |
| finalizedAt | String | Finalization time, Unix timestamp in milliseconds. `""` if `DELAYED` |
| minuteStatusDetail | Array of objects | Result of each minute |
| > minuteTs | String | Start of the minute, Unix timestamp in milliseconds |
| > minuteStatus | String | `QUALIFIED``NOT_QUALIFIED` |
| > reasonCode | String | Assessment reason |

An hour is qualified when `qualifiedMinutes` ≥ ceil(`requiredHourlyUptime` × 60). For example, 70% requires at least 42 qualified minutes. The current hour is not returned.

#### Get GLP-C hourly assessment summary

Retrieve hourly qualified instrument counts and the calculated GLP-C tier.

##### Rate Limit: 5 requests per second

##### Rate limit rule: User ID

##### Permission: Read

##### HTTP Request

`GET /api/v5/users/glp-c/quote-assessment/hour/summary`

Request Example

```
GET /api/v5/users/glp-c/quote-assessment/hour/summary?instType=PERP&beginTs=1795150800000&endTs=1795158000000
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instType | String | No | Instrument type`SPOT``PERP` (including X-Perp)If not passed, both are returned |
| beginTs | Integer | Yes | Start time, Unix timestamp in milliseconds. Within the last 72 hours |
| endTs | Integer | Yes | End time, Unix timestamp in milliseconds. Not later than the request time. The current hour can be included |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "assessmentHour": "1795150800000",
 "instType": "SWAP",
 "state": "finalized",
 "registeredInstCount": "47",
 "qualifiedInstCount": "23",
 "qualifiedInstRatio": "0.4893617021",
 "tier": "3",
 "intendedEffectiveHour": "1795154400000"
 },
 {
 "assessmentHour": "1795158000000",
 "instType": "SWAP",
 "state": "in_progress",
 "registeredInstCount": "47",
 "qualifiedInstCount": "0",
 "qualifiedInstRatio": "0.0000000000",
 "tier": "",
 "intendedEffectiveHour": "1795161600000"
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| assessmentHour | String | Start of the assessment hour, Unix timestamp in milliseconds |
| instType | String | Instrument type`SPOT``SWAP` (including X-Perp) |
| state | String | `in_progress`: current hour, provisional`finalized``delayed`: ended but not finalized |
| registeredInstCount | String | Number of registered instruments assessed in this hour |
| qualifiedInstCount | String | Number of qualified instruments |
| qualifiedInstRatio | String | qualifiedInstCount ÷ registeredInstCount, 10 decimal places |
| tier | String | Calculated GLP-C tier, based directly on the number of qualified instruments in the hour. `1`: ≥ 40 (VIP 9 Maker); `2`: 30–39 (VIP 8); `3`: 20–29 (VIP 7); `4`: 10–19 (VIP 6). `""` if fewer than 10 or unknown. For the current hour, this is the estimated tier for the next hour. |
| intendedEffectiveHour | String | Hour in which the result is intended to take effect, Unix timestamp in milliseconds |

Results are sorted by `assessmentHour` in ascending order, with `SPOT` before `SWAP` in the same hour. `tier` and `intendedEffectiveHour` do not confirm the fee tier actually applied.

### Deprecated

#### Get GLP today performance

Deprecated.** This endpoint returns results of the previous monthly GLP assessment and is no longer maintained. Data covers assessments before September 2026 only. Use Get GLP v2 overview / assessment details / performance history for current GLP-A / GLP-B weekly assessment results.

Retrieve the current day and month-to-date (MTD) GLP performance snapshot for the authenticated account, covering all enrolled programs (Spot / Perp / Expiry & Nitro). No request parameters; the account is resolved from the API key. Only enrolled GLP market maker accounts can access this endpoint; sub-accounts resolve to their master account.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### HTTP Request

`GET /api/v5/users/glp/todayperformance`

**Request Example

```
GET /api/v5/users/glp/todayperformance
```

##### Request Parameters

None. The account is resolved from the authenticated session.

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "dataReady": true,
 "dataDate": "2026-07-13",
 "account": {
 "masterAccountId": "832545488879789797",
 "combinedAccountIds": ["832545488879789798"]
 },
 "programs": [
 {
 "program": "SPOT",
 "marketMakerBusinessId": "1",
 "enrollmentStatus": "ENROLLED",
 "marketMakerLevelId": "42",
 "enrolledTierDisplay": "Tier 1 Class A",
 "qualifyingPool": "TYPE_A",
 "qualifyingRows": ["TOTAL"],
 "daily": {
 "volume": {
 "typeA": {"maker": "1000000.00", "taker": "1000000.00"},
 "typeBTotal": {"maker": "1000000.00", "taker": "1000000.00"},
 "tradfiX2": {"maker": "1000000.00", "taker": "1000000.00"},
 "total": {"maker": "2000000.00", "taker": "2000000.00"}
 },
 "share": {
 "typeA": {"maker": "0.0000", "taker": "0.0000"},
 "typeBAdj": {"maker": "0.0000", "taker": "0.0000"},
 "total": {"maker": "0.0000", "taker": "0.0000"}
 }
 },
 "mtd": {
 "volume": {
 "typeA": {"maker": "30000000.00", "taker": "30000000.00"},
 "typeBTotal": {"maker": "30000000.00", "taker": "30000000.00"},
 "tradfiX2": {"maker": "30000000.00", "taker": "30000000.00"},
 "total": {"maker": "60000000.00", "taker": "60000000.00"}
 },
 "share": {
 "typeA": {"maker": "0.0000", "taker": "0.0000"},
 "typeBAdj": {"maker": "0.0000", "taker": "0.0000"},
 "total": {"maker": "0.0000", "taker": "0.0000"}
 },
 "mtdStatus": "QUALIFIED",
 "qualifyingShare": {"maker": "0.0000", "taker": "0.0000"}
 }
 }
 ]
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| dataReady | Boolean | Whether data is available for the `dataDate`. When `false`, `programs` is an empty array |
| dataDate | String | Data snapshot date in `yyyy-MM-dd` format (UTC+8). Typically T-1; falls back to T-2 when T-1 computation is incomplete |
| account | Object | Account identity block |
| > masterAccountId | String | Master account ID |
| > combinedAccountIds | Array of strings | Sibling account IDs in the same institutional group (excludes self). Empty array if no group |
| programs | Array of objects | Performance data for each enrolled GLP program. Empty when `dataReady` is `false` |
| > program | String | GLP business line identifier.`SPOT``PERP``FUT_NTO`: Expiry & Nitro |
| > marketMakerBusinessId | String | Market maker business ID for this program |
| > enrollmentStatus | String | Enrollment status. Currently always `ENROLLED` |
| > marketMakerLevelId | String | Current tier level ID |
| > enrolledTierDisplay | String | Current tier display name, e.g. `Tier 1 Class A` |
| > qualifyingPool | String | Pool that determines current tier.`TYPE_A``TYPE_B_ADJ``TYPE_A_AND_B` |
| > qualifyingRows | Array of strings | Keys of qualifying rows for UI highlighting, e.g. `["TOTAL"]` |
| > daily | Object | Today's performance metrics. Contains `volume` and `share` (see structure below) |
| > mtd | Object | Month-to-date performance metrics. Contains `volume`, `share` (same structure as `daily`), plus the additional fields below |
| >> mtdStatus | String | MTD qualification status.`QUALIFIED``UPGRADE``DOWNGRADE` |
| >> qualifyingShare | Object | Share in the qualifying pool. Contains `maker` (String) and `taker` (String) |

Volume and share structure**

Both `daily` and `mtd` contain a `volume` Object and a `share` Object. Each Object holds category keys, and each category is itself an Object with `maker` (String) and `taker` (String) fields.

| Category | In `volume` | In `share` | Description |
| --- | --- | --- | --- |
| typeA | Yes | Yes | Type A. `null` for `FUT_NTO` |
| typeBTotal | Yes | No | Type B total. `null` for `FUT_NTO` |
| typeBAdj | No | Yes | Type B adjusted. `null` for `FUT_NTO` |
| tradfiX2 | Yes | No | TradFi volume doubled. `null` for `FUT_NTO` |
| total | Yes | Yes | Total across all types. Always present |

- **`volume`** values: USD notional as String with 2 decimal places (e.g. `"1000000.00"`)

- **`share`** values: decimal string with 4 decimal places, no `%` suffix (e.g. `"0.0012"`)

#### Get GLP historical performance

**Deprecated.** This endpoint returns results of the previous monthly GLP assessment and is no longer maintained. Data covers assessments before September 2026 only. Use Get GLP v2 overview / assessment details / performance history for current GLP-A / GLP-B weekly assessment results.

Retrieve daily GLP performance history for a single program. Results are sorted newest-first (descending by date). Only enrolled GLP market maker accounts can access this endpoint; sub-accounts resolve to their master account.

##### Rate Limit: 5 requests per 2 seconds

##### Rate limit rule: User ID

##### HTTP Request

`GET /api/v5/users/glp/historicalperformance`

Request Example

```
GET /api/v5/users/glp/historicalperformance?program=SPOT
GET /api/v5/users/glp/historicalperformance?program=SPOT&begin=1751299200000&end=1753804800000&limit=31
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| program | String | Yes | GLP business line identifier.`SPOT``PERP``FUT_NTO` |
| begin | String | No | Begin date filter (inclusive). Unix ms String, e.g. `"1751299200000"`. Default: first day of current month (UTC+8) |
| end | String | No | End date filter (inclusive). Unix ms String. Default: today (UTC+8) |
| limit | String | No | Max records per page. Default `"31"`, max `"100"` |

Response Example

```
{
 "code": "0",
 "msg": "",
 "data": [
 {
 "date": "2026-07-13",
 "volume": {
 "typeA": {"maker": "1000000.00", "taker": "1000000.00"},
 "typeBTotal": {"maker": "1000000.00", "taker": "1000000.00"},
 "tradfiX2": {"maker": "1000000.00", "taker": "1000000.00"},
 "total": {"maker": "2000000.00", "taker": "2000000.00"}
 },
 "share": {
 "typeA": {"maker": "0.0012", "taker": "0.0010"},
 "typeBAdj": {"maker": "0.0008", "taker": "0.0007"},
 "total": {"maker": "0.0010", "taker": "0.0009"}
 }
 },
 {
 "date": "2026-07-12",
 "volume": {
 "typeA": {"maker": "950000.00", "taker": "980000.00"},
 "typeBTotal": {"maker": "850000.00", "taker": "900000.00"},
 "tradfiX2": {"maker": "800000.00", "taker": "820000.00"},
 "total": {"maker": "1800000.00", "taker": "1880000.00"}
 },
 "share": {
 "typeA": {"maker": "0.0011", "taker": "0.0009"},
 "typeBAdj": {"maker": "0.0007", "taker": "0.0006"},
 "total": {"maker": "0.0009", "taker": "0.0008"}
 }
 }
 ]
}

```

##### Response Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| date | String | Date in `yyyy-MM-dd` format (UTC+8) |
| volume | Object | Trading volume by pool type (USD notional, 2 decimal places). Same structure as the today performance endpoint's `daily.volume` |
| share | Object | Market share by pool type (decimal string, 4 decimal places, no `%` suffix). Same structure as the today performance endpoint's `daily.share` |
