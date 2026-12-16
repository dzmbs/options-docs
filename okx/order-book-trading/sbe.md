## SBE

### Integration

OKX Simple Binary Encoding (SBE) services cover market data, order entry, and private data in both production and demo trading. All three WebSocket services share the login, heartbeat, notice event, and message framing mechanisms below. Each service uses its own connection URL and XML schema.

Existing REST and JSON WebSocket APIs remain unaffected.

**WebSocket URLs and XML schemas**

| Service | WebSocket URLs | XML schema |
| --- | --- | --- |
| Market data | Production: `wss://ws.okx.com/ws/v5/public-sbe`Demo trading: `wss://wspap.okx.com/ws/v5/public-sbe` | okx_sbe_1_0.xml |
| Order entry | Production: `wss://ws.okx.com/ws/v5/trade-sbe`Demo trading: `wss://wspap.okx.com/ws/v5/trade-sbe` | okx_sbe_trade_order_entry_standard_3_0.xml |
| Private data | Production: `wss://ws.okx.com/ws/v5/private-sbe`Demo trading: `wss://wspap.okx.com/ws/v5/private-sbe` | okx_sbe_trade_private_orders_2_0.xmlokx_sbe_trade_private_fills_1_1.xml |

**Authentication**

- To log in, transmit your API key and signature in the WebSocket connection header.**The connection requests must contain the following headers:

`OK-ACCESS-KEY` The API key as a String.
`OK-ACCESS-SIGN` The Base64-encoded signature.
`OK-ACCESS-TIMESTAMP` Unix Epoch time in seconds. e.g : `1751335333`
`OK-ACCESS-PASSPHRASE` The passphrase you specified when creating the API key.

The `OK-ACCESS-SIGN` header is generated as follows:

Create a pre-hash string of timestamp + method + requestPath
Prepare the SecretKey.
Sign the pre-hash string with the SecretKey using the HMAC SHA256.
Encode the signature in the Base64 format. Example: sign=CryptoJS.enc.Base64.stringify(CryptoJS.HmacSHA256(timestamp + 'GET' + '/users/self/verify', SecretKey))
Example of timestamp: const timestamp = '' + Date.now() / 1,000, e.g. 1704876947
Method: always 'GET'.
RequestPath : always '/users/self/verify'

The response HTTP code of `101` indicates the successful login.
The response HTTP code `401`, along with an error message in the response body, indicates a failed login. The error message will be in JSON fromat.

```
Login error message example
{
 "msg": "Invalid apiKey",
 "code": "60005",
 "connId":"24a2aea3"
}
```

Heartbeat**

The WebSocket server will send a ping frame with opcode `9` every 20 seconds after receiving a pong frame.**If the WebSocket server does not receive a pong frame back from the connection within 60 secondes, the connection will be disconnected.
Upon receiving a ping, you must respond with a pong frame using opcode `10`, along with a copy of the ping‘s payload as soon as possible (payload will be a random numerical text like 11446744073709551615).
Unsolicited pong frames are permitted but will not prevent disconnection. It is advisable that the payload for these pong frames be empty.

Notice event**

The market data, order entry, and private data WebSocket services all support JSON notice events (`event: notice`), sent as text frames with opcode `1`.

```
Notice event example
{
 "event": "notice",
 "code": "64008",
 "msg": "The connection will soon be closed for a service upgrade. Please reconnect.",
 "connId": "a4d3ae55"
}
```

**Message format and encoding**

JSON control messages use text frames with opcode `1`, while SBE messages use binary frames with opcode `2`. Market and private data subscription requests and responses use JSON, while channel data uses SBE. Order entry requests and responses are encoded according to the order entry XML schema.

Prices and quantities will be encoded as exponential decimals, using a signed integer mantissa and signed exponent. For example, a mantissa of 123456 and a exponent of -4 represents 12.3456 (actual value = mantissa * 10 ^ exponent).**The SBE protocol uses `instIdCode` , an integer is provided by [Get instruments](/docs-v5/en/#public-data-rest-api-get-instruments) to represent trading instruments. Users must map `instIdCode` to `instId`, noting that `instIdCode` will change if a trading symbol is relisted, but `instIdCode` remains unchanged when `instId` is renamed.

Refer to the XML schema for each service for complete message layouts and field definitions.

Connection rate limit**

The `/ws/v5/trade-sbe` and `/ws/v5/private-sbe` WebSocket services share a connection rate limit of **500 connection requests per 5 minutes per IP**.

**Upgrade**

The following XML schema upgrade rules apply to the market data, order entry, and private data services.

In general, only compatible upgrades are made, such as adding a new field. In these cases, the XML schema ID remains unchanged, while the schema version is incremented.

- If a breaking change is needed, a new XML schema with a new schema ID will be released at least 1–2 months in advance. Before the end of the transition period, you’ll need to support both the old and new schemas, based on their schema ID and version.

### Market data

OKX supports Simple Binary Encoding (SBE) for data returned from the following WebSocket channels:

- [WS / Trades channel](/docs-v5/en/#order-book-trading-market-data-ws-trades-channel): `trades`

- [WS / Order book channel](/docs-v5/en/#order-book-trading-market-data-ws-order-book-channel): `bbo-tbt` and `books-l2-tbt`

- The `bbo-tbt` channel is **available to users of any trading fee tier** but requires login. The `trades` and `books-l2-tbt` channels are restricted to users with a trading fee tier of **VIP4** or above in the live trading environment. Other users will receive error code 64003. In the demo trading environment, these channels require **VIP1** or above.**`tsUs` and `outTime` come from different servers, so their relative order is not guaranteed.
`tsUs` is in microseconds format but only accurate to milliseconds. The microseconds-format timestamp is obtained by appending 000 to the millisecond timestamp. For example, if the millisecond timestamp is 1726233600001, the related microseconds-format timestamp (tsUs) will be 1726233600001000.

#### Subscription

Subscription request must be sent in JSON format. The response will also be in JSON format, and can be identified by opcode `1`.

The protocol is similar to existing JSON-formatted subscription requests/response.
The difference is that `instIdCode` should be used instead of instId.

```
Subscription request example
{
 "op": "subscribe",
 "args": [
 {
 "channel": "trades",
 "instIdCode": 211874
 }
 ]
}

Subscription response example
{
 "event": "subscribe",
 "arg": {
 "channel": "trades",
 "instIdCode": 211874
 },
 "connId": "accb8e21"
}
```

#### Channel data and local order book

For `trades` `bbo-tbt` and `books-l2-tbt` channels, data will be returned in binary format and can be identified by opcode `2`, distinguishable by template ID. Key differences compared to existing JSON-formatted connections include:

For the `trades` channel, the `seqId` will be returned.
For the `bbo-tbt` channel, it usually provides real-time data, but under system overload, data loss can occur, varying by different connection.
For the `books-l2-tbt`:

When prices and quantities decimals change, a exponent update (template ID: 1002) will occur with previous sequence ID and sequence ID, identifiable by template ID. This must be processed to maintain the sequence ID consistence.
The checksum will no longer be included.
There will be no initial order book snapshot after subscription. Instead, OKX will provide a REST API endpoint that returns SBE binary data for the initial 400 levels snapshot. This endpoint will buffer requests and return data only when a new snapshot is generated, approximately every 500 ms.

The relationship between the channel and event is not one-to-one. The books-l2-tbt contains two types of events. The mapping is outlined below.

| Channel | XML Template ID and message name |
| --- | --- |
| bbo-tbt | 1000: BboTbtChannelEvent |
| books-l2-tbt | 1001: BooksL2TbtChannelEvent1002: BooksL2TbtExponentUpdateEvent |
| trades | 1005: TradesChannelEvent |

How to manage a local order book correctly

Open a SBE WebSocket connection and subscribe to `books-l2-tbt`.
Buffer the events received from the stream. Record the prevSeqId of the first event you received. Note: For template ID 1002, the event is an exponent update, containing only exponent update information without ask or bid data. For template ID 1001, the data includes both asks and bids.
Get a depth snapshot from `/books-sbe`, e.g. `https://openapi.okx.com/api/v5/market/books-sbe?instIdCode=12345&source=0`
If the `seqId` from the snapshot is strictly less than the `prevSeqId` from step 2, go back to step 3.
In the buffered events, discard any event where stream `seqId` is <= snapshot `seqId` of the snapshot.
The first buffered event should satisfy the condition: stream `prevSeqId` <= snapshot `seqId` < stream `seqId`.
Set your local order book to the snapshot. Its sequence ID is snapshot `seqId`.
Apply the update procedure below to all buffered events, and then to all subsequent events received.

If the template ID is 1002 (BooksL2TbtExponentUpdateEvent), only update the exponents without bid and ask data. If the template ID is 1001 (BooksL2TbtChannelEvent), follow the process outlined below.
For each price level in bids and asks, set the new quantity in the order book:

If the price level does not exist in the order book, insert it with new quantity.
If the quantity is zero, remove the price level from the order book.

Set the order book sequence ID to the latest sequence ID (`seqId`) in the processed event.
Note: Not all snapshot `seqId` will appear in the `books-l2-tbt` channels.

Sequence ID

`seqId` is the sequence ID of the market data published. The set of sequence ID received by users is the same if users are connecting to the same channel through multiple websocket connections. Each `instIdCode` has an unique set of sequence ID. Users can use `prevSeqId` and `seqId` to build the message sequencing for incremental order book updates. Generally the value of seqId is larger than prevSeqId. The `prevSeqId` in the new message matches with `seqId` of the previous message. The smallest possible sequence ID value is 0, except in snapshot messages where the prevSeqId is always -1.

Exceptions:
1. If there are no updates to the depth for an extended period(Around 60 seconds), for the channel that always updates snapshot data, OKX will send the latest snapshot, for the channel that has incremental data, OKX will send a message with numInGroup: 0 to inform users that the connection is still active. `seqId` is the same as the last sent message and `prevSeqId` equals to `seqId`.
2. The sequence number may be reset due to maintenance, and in this case, users will receive an incremental message with `seqId` smaller than `prevSeqId`. However, subsequent messages will follow the regular sequencing rule.

###### Example

Incremental message 1 (normal update): prevSeqId = 10, seqId = 15
Incremental message 2 (no update): prevSeqId = 15, seqId = 15
Incremental message 3 (sequence reset): prevSeqId = 15, seqId = 3
Incremental message 4 (normal update): prevSeqId = 3, seqId = 5

#### SBE Order book

It is a public endpoint, returning SBE binary data for the initial 400 levels snapshot. This endpoint will buffer requests and return data only when a new snapshot is generated, approximately every 500 ms.

Note: If the request fails, the error message will be provided in JSON format.

For the HTTP request header, it doesn't need to be set to `application/sbe`; however, the response header will be `Content-Type`: `application/sbe` if the request is successful, and `Content-Type`: `application/json` if the request fails.

##### Rate Limit: 10 requests per 10 seconds

##### Rate limit rule: IP + instIdCode

##### HTTP Request

`GET /api/v5/market/books-sbe`

Request Example

```
GET /api/v5/market/books-sbe?instIdCode=12345&source=0
```

##### Request Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| instIdCode | Integer | Yes | Instruement ID code |
| source | Integer | Yes | The source of order book.`0`: normal |

Response Example

```
Error message example

Response header:
Content-Type: application/json

Response body:
{
 "code": "51000",
 "msg": "Parameter instIdCode error",
 "data": []
}
```

##### Response Parameters

Please refer to the `SnapshotDepthResponseEvent` with ID `1006` in the XML schema.

#### New error code

| Error Code | HTTP Status | Error Message |
| --- | --- | --- |
| 60034 | 401 | Only users who are {0} and above in trading fee tier are allowed to use this URL. |

### Order entry and private data

Order entry**

The order entry service supports the following operations in production and demo trading:

Place order and place multiple orders

- Amend order and amend multiple orders

- Cancel order and cancel multiple orders

Batch operations support up to 20 orders. SBE order entry supports `CASH` and `CROSS` trading modes. Clients that require another trading mode should continue to use the JSON WebSocket trading API.

**Private data**

The private data service supports the following channels in production and demo trading:

- `orders`: Publishes an update when an order is created or its state changes.

- `fills`: Publishes order-book fill events and is available to VIP4 and above users.

Neither channel publishes an initial snapshot. Subscription requests and responses remain in JSON format, while channel data is encoded in SBE. The `orders` channel supports filtering by `instType`; `instIdCode` is not required. For the `fills` channel, `instIdCode` is also not required.

**Order entry and private data encoding**

- In batch place/amend/cancel responses, `inTime` and `outTime` are in the root response block and are encoded once per response, in microseconds.

- In single and batch place-order requests and responses, and in the orders channel, `tag` uses `char16`, a fixed-length 16-byte ASCII character array padded with NUL bytes. An unset or empty tag is encoded as 16 NUL bytes (`0x00`).

- In the orders channel, decode `fillPx`, `fillSz`, `fillFee`, `accFillSz`, and `avgPx` using `fillPxExponent`, `fillSzExponent`, `fillFeeExponent`, `accFillSzExponent`, and `avgPxExponent`, respectively. Each mantissa has its own exponent.

- Order and fill prices and sizes remain exact. `avgPx`, `fillFee`, and `fee` are truncated to at most 18 significant digits, which may cause minor differences during reconciliation.
